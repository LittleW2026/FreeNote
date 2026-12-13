# #58 memcached/memcached —— 已完成（2026-12-11 分析，2026-12-12 补跑计入）

- **状态**：已完成并计入。2026-12-11 只做分析（验证被执行风险检查拦住未计入）；2026-12-12 统一批准 21 个补跑项目都跑后补跑通过，进度 **90/100 → 91/100**。
- **仓库**：memcached/memcached，BSD-3-Clause，Star 14,322（队列 2026-12-11 核实）。
- **版本**：1.6.46，master 快照 commit `9169bca`（"proto: incr on all-space value leaks old mem"）；版本号由 `autogen.sh` 从 git tag 生成，`memcached -h` 实测输出 1.6.46。
- **规模**：`.c` 约 41,199 行；`memcached.c` 6,273 行、`items.c` 1,774 行、`thread.c` 1,158 行、`slabs.c` 836 行、`assoc.c` 369 行。
- **克隆**：`github-lab/memcached/`（`--depth 1`，commit `9169bca`；补跑构建产物在克隆内，未推送任何东西）。

## 一句话定位

分布式系统里的内存键值缓存。注意“分布式”不在 memcached 自己手里：**它不管分片、不管复制、不做持久化**，分片靠客户端（一致性哈希），一个 memcached 进程就是一台独立的、无状态的（重启即丢数据）键值服务器。它的全部本事是：用尽可能少的锁、尽可能少的内存拷贝，在多线程下把 get/set 做得足够快。

## 进程与线程模型

- **main 线程**：解析参数、初始化（`assoc_init` → `slabs_init` → `memcached_thread_init` → 各后台线程），建监听 socket，然后跑主 libevent `event_base`（`event_base_loop(main_base, EVLOOP_ONCE)`）。监听 socket 只 accept，不处理业务。
- **N 个 worker 线程**（`-t`，默认 4）：每人一个独立的 libevent base。监听线程 accept 到新连接后，把 fd 装进 `conn_queue_item`，经 notify pipe/eventfd 唤醒某个 worker 的 `conn_queue`（`STAILQ` + 互斥锁），worker 再把连接挂到自己的 base 上。UDP 每个端口单独一个 worker。
- **每连接一个 `conn` 对象 + 一个状态机**：`drive_machine(conn *c)` 是核心循环，状态见 `memcached.h` 的 `conn_states` 枚举：`conn_listening` → `conn_new_cmd` → `conn_waiting` → `conn_read` → `conn_parse_cmd` → `conn_write` / `conn_nread`（读定长 value）/ `conn_swallow`（丢弃不需要的字节）/ `conn_mwrite`（多 item 顺序写出）→ `conn_closing` → `conn_closed`；另有 `conn_watch`（日志订阅者）、`conn_io_queue` / `conn_io_resume` / `conn_io_pending`（等 extstore/proxy 异步 IO）。
- **后台线程**：assoc 维护线程（哈希表扩容迁移）、LRU maintainer 线程（分段 LRU 整理）、LRU crawler 线程（定期扫过期）、slab mover 线程（`slab_reassign` 时在 slab class 间搬页）、logger 线程、连接超时线程。可全部用 `pause_threads(PAUSE_ALL_THREADS)` 一起挂起（哈希表扩容换表时用）。

## 存储三件套：slabs + assoc + items

### slabs：幂次分级分配器（`slabs.c`）

- 内存按 **1MB 页（slab page）** 切，每页再切成等大的 **chunk**；chunk 尺寸从 `sizeof(item) + chunk_size` 起，按 `factor`（默认 1.25）逐级放大，最大到 `slab_chunk_size_max`。一个 chunk 尺寸就是一个 **slab class**，最多 64 个 class（`MAX_NUMBER_OF_SLAB_CLASSES=64`，`POWER_SMALLEST=1`）。
- `slabclass_t`：`size`（chunk 尺寸）、`perslab`（每页几个 chunk）、`slots`（空闲 chunk 双向链表头）、`sl_curr`（空闲数）、`slabs`（已分配页数）、`slab_list`（页指针数组）。
- **class 0 是全局页池**（`SLAB_GLOBAL_PAGE_POOL=0`）：新页先从池里取，池空了才 `malloc`/`mmap`；slab reassign 时页也是先回池再分给别的 class。`slabs_preallocate` 会在启动时给每个 class 预分 1MB，免得用户一上来就看到意义不明的 "out of memory"。
- 分配（`do_slabs_alloc`）：先看本 class freelist，没有就 `do_slabs_newslab` 开新页（整页 `memset` 清零后拆成 chunk 挂上 freelist）。内存到上限（`mem_limit`）且本 class 已有页、全局池也空了，就拒绝分配。
- **内存满了怎么办**：`do_item_alloc_pull` 最多试 10 次——每次先 `lru_pull_tail` 从 COLD 尾部回收过期项或驱逐，驱逐不动就返回 NULL → set 收到 `SERVER_ERROR out of memory`（`evict_to_free=0` 时不驱逐、直接 OOM）。`memory_allocate` 支持一次 `mmap` 整块内存（`-L` 预分配）+ 透明大页（`MADV_HUGEPAGE`）。
- 大 item（总尺寸超过 `slab_chunk_size_max`）走 **chunked 链**：先在小 class 里拿一个 header，再按需链多个 `item_chunk`（`do_item_alloc_chunk`），每块记 `orig_clsid`，释放时按块归还各自的 class。

### assoc：可增量扩容的哈希表（`assoc.c`）

- 默认 `hashpower=16`（65,536 个桶），桶是 `item*` 单链表，冲突只比 `nkey` + `memcmp`。
- **扩容是增量的，不是 stop-the-world 重哈希**：负载超过桶数 1.5 倍时（`assoc_start_expand`，`curr_items > hashsize * 3/2`），`assoc_expand` 先 `calloc` 一个 2 倍大的新表、把旧表指针存到 `old_hashtable`、置 `expanding=true`，然后由 **assoc 维护线程逐桶迁移**（`hash_bulk_move`，默认每次 1 桶）：迁移期间读写按 `expand_bucket` 分界——已迁移的桶查新表、未迁移的查旧表；新插入也按同一分界落表。扩容瞬间（换表那一刻）要 `pause_threads(PAUSE_ALL_THREADS)` 停所有 worker，避免有人拿着旧表指针。
- 哈希函数可选三种（`hash.c`）：**jenkins**（默认，Bob Jenkins 1996）、**murmur3**、**xxh3**（`XXH3_64bits` 截 32 位）。
- `assoc` 另有迭代器（`assoc_get_iterator` / `assoc_iterate`，给 `cachedump` / crawler 用），迭代时拿 `maintenance_lock` 挡住扩容。

### items：item 结构与 LRU（`items.c`、`memcached.h`）

- `struct _stritem` 布局（`memcached.h`）：`next` / `prev`（LRU 双链）、`h_next`（hash 链）、`time`（最后访问）、`exptime`、`nbytes`、`refcount`、`it_flags`、`slabs_clsid`、`nkey`，然后 `data[]` 里依次是：CAS（8 字节，仅 `use_cas` 时）、key（NUL 结尾）、client flags 后缀（仅有 flags 时）、value + `\r\n`。`ITEM_clsid` / `ITEM_lruid` 两个宏从 `slabs_clsid` 里拆出 class id 和 LRU 段（高 2 位）。
- **分段 LRU**（`settings.lru_segmented`，默认开）：每个 slab class 有 4 条 LRU 链——HOT / WARM / COLD / TEMP。`lru_type_map[4] = {HOT, WARM, COLD, TEMP}`。新 item 进 HOT；命中两次变 `ITEM_ACTIVE`；COLD 里的 item 被命中变 ACTIVE 后，**不直接动 LRU 链**——worker 把它推进 `lru_bump_buf`（`bipbuffer` 异步队列），由 LRU maintainer 线程统一移到 WARM，避免 worker 在热路径上抢 LRU 锁。`ITEM_UPDATE_INTERVAL=60`：60 秒内不重复搬 LRU，防高频 key 反复 churn。
- **回收/驱逐**（`lru_pull_tail`）：从指定 class + 指定 LRU 段的**尾部**往上走（最多试 5 个）：先看过期（`exptime < current_time`）或被 `flush_all` 冲掉的 → 直接回收；HOT/WARM 超配额（`hot_lru_pct` / `warm_lru_pct`，默认 20% / 40%，2026-12-12 核对 `settings_init`）或超龄 → 往 COLD 推；COLD 尾部在 `LRU_PULL_EVICT` 下才真正驱逐（`evicted++`）。被锁住（refcount>0）的 item 跳过；`tail_repair_time` 可强行修 refcount 泄漏（注释自认 "can cause terrible corruption"，默认 0 关掉）。
- **LRU maintainer 线程**（`lru_maintainer_thread`）：死循环 + 自适应睡眠（1ms～1s，有活干就缩短、无活干指数退避）：每轮对每个 slab class 做 `lru_maintainer_juggle`（HOT/WARM 各最多推 500 次，COLD 尾部也 poke 一下），顺带处理异步 bump 队列；每秒最多一次检查 crawler（按过期直方图预测：预期可回收超过期 item 总数的 1% 才触发重扫，最长 1 小时扫一次）。
- **LRU crawler 线程**：沿 LRU 链从尾到头扫，把过期 item 摘掉（`do_item_crawl_q` 用一个假的 `it_flags==1` 的 crawler item 当游标，占住尾部位置）；也服务 `lru_crawler metadump` 这类管理命令。
- **过期是懒的**：`do_item_get` 查到 item 先看 `item_is_flushed`（`flush_all` 的 `oldest_live`）和 `exptime <= current_time`，过期就地 unlink + 释放，返回 miss。crawler 只是提前清场、省得尾部回收时才发现。
- **CAS**：`use_cas` 时每个 item 带全局递增的 64 位 CAS id（`get_cas_id`，一把小锁保护）；`gets` 返回 CAS，`cas` 命令带 CAS 比对，错了回 `EXISTS`。这就是 memcached 的乐观并发——没有事务，只有这一个原子比对。

## 锁与并发：锁分得细，但顺序是死的

- 三类锁：**item 锁**（`item_locks` 数组，按 hash 低位分桶，一个 hash 值对应一把锁，保护单个 item 和它所在的 hash 桶）、**LRU 锁**（`lru_locks[class]`，每 slab class 一把，保护该 class 的 4 条 LRU 链）、**slabs 锁**（`slabs_lock`，保护分配器全局状态）。
- 锁顺序是 `item 锁 → LRU 锁`，`lru_pull_tail` 里先 `item_trylock` 拿不到就跳过，绝不阻塞——这是 memcached 能扛并发的关键：**宁可跳过一个 item，也不在锁上排队**。
- 统计分两层：全局 `stats`（`stats_lock`）+ 每线程 `thread_stats`（`stats.mutex`），读 stats 时聚合。
- `refcount` 是 item 的生命线：`do_item_remove` 把 refcount 减到 0 才 `item_free` 回 slab freelist；`do_item_get` 找到就先 `refcount_incr`，用完再减。

## 协议：文本、meta、二进制、UDP

- **文本协议**（`proto_text.c`）：`set/add/replace/append/prepend/cas`（先读命令行、再读定长 value，`complete_nread_ascii` 校验末尾 `\r\n` 后入库）、`get/gets`（`conn_mwrite` 多 item 顺序写出）、`delete/incr/decr/touch/gat/gats/flush_all/stats/version/quit`。`noreply` 可省回包。
- **meta 协议**（`ms/mg/md/ma`）：新一代文本协议，返回值是两字母码（`_finalize_mset`：`HD` 已存 / `EX` 已存在 / `NF` 未找到 / `NS` 未存），支持按需回字段（`c` CAS、`s` 尺寸、`k` key、`O` opaque）和 `viv`（append/prepend 的变体）。
- **二进制协议**（`proto_bin.c`）：`bin_substates` 状态机（读 set header → 读 value 等），SASL 认证只走二进制。
- **协商协议**（`negotiating_prot`）：首字节判断文本还是二进制。
- **UDP**：`conn_read` 的 UDP 分支，`UDP_MAX_PAYLOAD_SIZE=1400`，请求要能装进单个包；本机沙箱禁 UDP，相关测试（`udp.t`）在补跑时预计会失败，属环境原因。
- 另有 **watcher**：`watch` 命令可订阅日志流（`conn_watch` 状态），logger 线程推给订阅者。

## 扩展与外围

- **extstore**（`-o ext_path`）：冷数据落盘。item 只留 header 在内存（`ITEM_HDR`），value 写闪存页；后台有 compact 线程（碎片整理）和 write 线程；`storage.c` / `extstore.c`。`t/` 里 extstore 相关测试占了约 10 个文件。
- **proxy**（`--enable-proxy`）：内置 Lua 代理，可做路由、限流、改写请求；`proxy_*.c` 约 20 个文件；构建前要先跑 `vendor/fetch.sh` 拉依赖。
- **TLS**（`--enable-tls`，需 OpenSSL + pkg-config）、**SASL**（`-S`，只走二进制协议）、**seccomp**（`-o drop_privileges`，Linux x86-64 实验性）。
- **暖重启**（`-e memory_file`）：slab 内存 mmap 到文件，重启后 `restart_fixup` 修正指针、恢复 item 和 hash 表；`restart.c`。注意：extstore 下不支持暖重启。
- **slab automove**：后台按“最年轻 slab 的年龄 vs 最老 slab 的年龄”自动在 class 间搬页，防某一类 key 占满内存而别的 class 空闲。
- **启动即降权**：`main()` 里 `getuid()==0` 时必须给 `-u <用户>`，否则直接退出（"must add '-u root' to start as root"），随后 `setgid/setuid` 降权；`daemonize`、`mlockall -k`、`RLIMIT_NOFILE` 按 `maxconns` 调整都在 `main()` 里。

## 对照：和已经做过的项目比

- **vs #18 redis / #57 valkey**：redis/valkey 是**单线程事件循环 + 丰富数据结构 + 持久化/复制**的“数据结构服务器”；memcached 是**多线程 worker + 只有字符串键值 + 无持久化**的“纯缓存”。memcached 把分布式、持久化、数据结构全部推给客户端和别的地方，自己只把一件事做到极致：并发 get/set。代价是功能少（没有 list/hash/zset，没有事务，只有 CAS 这一个原子操作）。
- **vs #54 mosquitto**：同为 C 写的网络服务，但 mosquitto 是**单线程 epoll + 协议状态机在 broker**，memcached 是**多线程 libevent + 每连接一个状态机**。两者都把“连接”做成显式状态机（`drive_machine` vs mosquitto 的 context 状态），这是 C 网络服务的通用套路。
- **vs #52 libzmq**：libzmq 是**库**，把消息模式嵌进调用方进程；memcached 是**独立进程服务**，客户端只剩 socket + 文本协议。memcached 的“简单协议就是接口”比 libzmq 的“模式就是接口”更糙、也更通用。
- **vs #16 curl**：curl 是客户端的协议栈，memcached 是服务端的协议栈；两者都靠状态机驱动连接，但 memcached 的状态机还要管内存分配和锁，复杂度高一个量级。

## 实测结果（2026-12-12 补跑）

构建：`./autogen.sh && ./configure && make -j2` 一次成功（libevent-dev 2.1.12 已装；
未开 `--enable-proxy` / TLS / SASL）。测试脚手架 `t/lib/MemcachedTest.pm` 自带
`-u root`，root 启动无障碍，不需要建用户。跑测试前清掉代理环境变量。

**自写验证 52/52 全过、两次一致**（`test_memcached_verify.py`，Python socket 直连
11299/11298 端口）：version、set/get/add/replace/append/prepend/multi-get、
gets/cas 三种回包（STORED/EXISTS/NOT_FOUND）、incr/decr（含 decr 触底 0、
非数字 CLIENT_ERROR）、delete/touch/gat、noreply、未知命令 ERROR、超长 key、
TTL 过期与绝对时间过期、flush_all、900KB value（chunked 链）sha256 往返、
1.2MB 超 `item_size_max` 被 `SERVER_ERROR` 拒绝且未入库、meta 协议
ms/mg/md、stats/stats slabs/stats items 自洽（curr_items 与 items 求和一致）、
8 线程并发 incr 同一计数器精确得到 1600 且各自 set/get 无错、
`-m 2` 小内存实例写 300 个 20KB 后 `evictions` > 0 且服务仍正常。

实测纠正/新发现：

- **meta `mg` 不带 `v` 标志只回 `HD`，不回值**——meta 协议字段全是 opt-in，
 分析时以为默认回 `VA` 是错的；`mg mk v` 才回 `VA 5` + 值。`mg` 未命中回
 `EN`，`md` 未命中回 `NF`，`ms`/`md` 成功回 `HD`，与分析一致。
- **超长 key（251 字节）的 `CLIENT_ERROR bad command line format` 后面还跟一个
 空行**（`\r\n\r\n`），客户端按行读回包会错位一位。已用裸 socket 复现。
- `settings_init` 默认值核对：`factor=1.25`、`chunk_size=48`、slab 页 1MB、
 `slab_chunk_size_max` = 页/2 = 512KB（所以 900KB 必然走 chunked 链）、
 `item_size_max=1MB`、`maxbytes=64MB`、`maxconns=1024`、`num_threads=4`、
 `hot_lru_pct=20`、`warm_lru_pct=40`（分析时写的“HOT+WARM 合计 ≤80%”不准）、
 `lru_segmented=true`、`use_cas=true`、`evict_to_free=1`、`hashpower_init=0`
 （assoc 侧落到默认 16）。UDP 端口默认 0（关）。

**上游范围验证**：`prove` 串行跑 59 个核心 `.t` 文件（00-startup、getset、cas、
incrdecr、expirations、evictions、flush-all、flags、getandtouch、touch、
bogus/malicious-commands、whitespace、quit、noreply、binary、binary-get、
chunked-items、item_size_max、line-lengths、metaget、lru、lru-maintainer、
lru-crawler、slabs_reassign、slabs-mover、stats、stats-detail、dyn-maxbytes、
maxconns、conn-limits、unixsocket、watcher、shutdown、restart、misbehave、
strtol-testing、multiversioning、idle-timeout、daemonize、dash-M、64bit、
ascii-auth、ascii-auth2、refhang、slabhang、issue_* 12 个、udp），共
**134,171 个测试，58 个文件全过**；唯一失败 `t/udp.t`（38 个子测试失败 34 个，
全部是 UDP 超时——沙箱禁 UDP 的环境原因，与补跑清单预期一致，不算库 bug）。
`evictions.t` 用 `-m 3` + 65KB value 验 `stats items` 驱逐计数，与自写驱逐
验证互相印证。

## 补跑（2026-12-13，缺口优先批）：extstore

extstore 代码已在现有二进制里，无需重建。清代理变量、`TMPDIR` 指到 /home 下，
串行 prove 跑全部 11 个 extstore 相关 .t：extstore.t（5 个子测试组，30 秒）
+ binary-extstore、chunked-extstore、error-extstore、extstore-buckets、
extstore-cas、extstore-jbod、extstore-overdel、extstore-start、
extstore-tiered、extstore-tiered2（10 文件 / 45,975 测试，131 秒），
合计 **11 文件 / 45,980 测试全部 PASS**。extstore-start 输出的
「supplied ext_path has zero size」等是该测试故意喂坏参数的预期报错，非失败。
与旧结论一致，无推翻。

## 诚实缺口

- proxy（Lua，`--enable-proxy`，约 25 个 proxy*.t）、TLS（ssl_*.t）、
 SASL（binary-sasl.t）未构建未测；~~extstore 相关约 10 个 .t 未跑~~
 （2026-12-13 已补跑 11 个文件全过，见上）。
- `drive_machine` 状态机主体、`proto_bin.c`、extstore/proxy/crawler/
 slabs_mover/restart 仍是结构级阅读，未逐行精读；二进制协议只靠上游
 binary.t/binary-get.t 覆盖，自写验证只走文本 + meta。
- 没做性能测量（多线程扩展性、slab 内碎片率）；分段 LRU 的 HOT/WARM/COLD
 迁移只靠上游 lru*.t 覆盖，自写未直接观测段间移动。
- `t/` 共 114 个 .t 文件，已跑 59 + extstore 11 = 70 个；issue_* 只挑了 12 个。
