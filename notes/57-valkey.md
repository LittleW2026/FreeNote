# #57 valkey-io/valkey —— Redis 的社区分叉，BSD-3-Clause 的续命者

- 仓库：https://github.com/valkey-io/valkey
- 版本：**unstable 分支开发快照（Valkey 9.2-dev）**，commit `3c9aec1`（2026-12-10），Star 28,094（队列核实）
- 语言：C（139 个 `.c` 文件，`src/` 约 208k 行）+ 单元测试用 C++（gtest）
- 许可证：**BSD-3-Clause**（COPYING：Copyright (c) 2024-present, Valkey contributors；2006-2020 Redis Ltd.）。这是本项目最值得先说的点：2024 年 3 月 Redis 把 7.4 起的许可证改成 RSALv2/SSPLv1（源码可用、非开源），Linux 基金会随即把最后一个 BSD 版本分叉出来，就是 Valkey。分叉不是复制粘贴——两年下来它已经长出了自己的东西（见下文）。
- 完成日期：2026-12-11，进度 **56/100**（下一个 #58 memcached/memcached）
- 实验记录：`57-valkey/test_valkey_verify.py`（自写，108 项全过）、`57-valkey/test_valkey_iothreads.py`（io-threads 4 缺口补测，35 项全过，2026-12-13）；克隆在 `valkey/`（`--depth 1`，commit `3c9aec1`）

## 一句话

Valkey 就是“如果 Redis 一直保持 BSD-3-Clause、由社区接着往下写，会长成什么样”：**单线程事件循环 + 分层内存编码 + 双通道过期 + 双模式持久化**这个底子一点没变（#18 redis 的理解全数适用），变的是三处筋骨——字典换成了缓存行友好的 `hashtable`、大有序集的跳表换成了 B+ 树、哈希字段也能单独过期；再加一个 9.2 的新类型 path hash。以及，RDB 版本号跳到了 81，魔数从 `REDIS` 改成 `VALKEY`——分叉在文件格式上正式分家了。

## 测试结果

### 自写验证：108 项，0 失败（`test_valkey_verify.py`，约 10 秒）

纯 socket RESP 客户端（零依赖），起本地服务（127.0.0.1:16399）实测：

| 组 | 内容 | 结果 |
| --- | --- | --- |
| 字符串 | SET/GET、INCR、APPEND、GETRANGE、MSET/MGET、SET NX/GET、GETDEL | 全过 |
| 编码 | 小整数 → `int`；短串 → `embstr`；**200 字节串 → `raw`（100 字节还是 `embstr`——9.2 的内嵌规则改成“总和 ≤128 字节就嵌”，Redis 8 的 44 字节线作废了）** | 全过 |
| 新命令 | DELIFEQ、DELEX（`IFEQ`/`IFNE`）、MSETEX（返回 1 表示全设好）、INCREX（返回 `[新值, 实际加量]`） | 全过 |
| 哈希 | HSET/HGET/HGETALL；≤512 项 → `listpack`，600 项 → `hashtable` | 全过 |
| 字段过期 | HEXPIRE/HPTTL/HEXPIRETIME；1 秒字段过期后 `HGET` 为空；HSETEX/HGETEX 带过期 | 全过 |
| Path Hash（新类型） | PHSET/PHGET/PHGETALL/PHDEL；`TYPE` 报 `pathhash` | 全过 |
| 列表/集合/有序集 | LPUSH/LRANGE/LPOP、SADD/SMEMBERS/SINTER、ZADD/ZRANGE/ZSCORE/ZRANK/ZRANGEBYSCORE；小有序集 → `listpack`，**200 项 → `btree`（跳表没了，见下文）** | 全过 |
| Stream/HLL/位图/GEO | XADD/XLEN/XRANGE、PFADD/PFCOUNT、SETBIT/GETBIT/BITCOUNT、GEOADD/GEODIST（Palermo–Catania 约 166km） | 全过 |
| 过期 | PX 300ms 的键 0.5 秒后不用访问也消失（主动过期）；PERSIST 后 TTL -1 | 全过 |
| 事务/订阅 | MULTI/EXEC、WATCH 被改后 EXEC 返回 nil；SUBSCRIBE/PUBLISH 收到 message | 全过 |
| 键空间 | SCAN（循环到 cursor 0）、KEYS、TYPE、DBSIZE、DEL | 全过 |
| 可观测性 | `INFO server` 含 `valkey_version`、`multiplexing_api:epoll`；COMMANDLOG LEN/GET（SLOW）；HOTKEYS GET | 全过 |
| 吞吐 | 流水线 5000 次 SET 用 0.11 秒（约 44k/s，含 Python 客户端开销） | 全过 |
| RDB | BGSAVE 落盘，重启后 key 与 hash 都恢复 | 全过 |
| AOF | 运行时 `CONFIG SET appendonly yes` + BGREWRITEAOF，重启后 AOF 的 key 恢复，且 RDB 时期的 key 也在 | 全过 |
| 淘汰 | maxmemory 1MB + allkeys-lru，写 5000×200B 后 `evicted_keys > 0` | 全过 |
| 复制 | 本地起从库（16400），REPLICAOF 后主写从读、第二笔写也同步 | 全过 |

修测试时钉死的四个实测边角（全是我测试写错，查实测纠正的）：

1. **不要按 Redis 8 的记忆写 embstr 预期**。Valkey 9.2 的 `shouldEmbedStringObject` 规则是“对象头 + 键 + 值 + 元数据总和 ≤128 字节（两条缓存行）就内嵌”，100 字节的值还是 `embstr`，200 字节才是 `raw`。Redis 8 的 44 字节线已经作废。
2. **TYPE/PHSET 这类回复是 simple string，不是 bulk string**。`TYPE` 回 `+pathhash`、`PHSET` 回 `+OK`，按 `b"pathhash"` 比对会错——RESP 解析器要分清 `+` 和 `$`。
3. **INCREX/MSETEX 的返回值不是想当然的形状**。INCREX 回 `[新值, 实际加量]` 两个元素的数组；MSETEX 回整数 1（0 = 一个都没设上，1 = 全设好了），不是 `OK`。
4. **AOF 重启前要把 conf 写对，而且是“最后一次写”的才算**。`start_server()` 会重写 conf，我把 `appendonly yes` 写在默认的 `appendonly no` 之前，结果后者覆盖了前者，重启读的是 dump.rdb 而不是 AOF——改成写在最后才通过。另外运行时开 AOF 会自动触发一次重写，紧接着再调 BGREWRITEAOF 会撞上“already in progress”，要先等 `aof_rewrite_in_progress:0`。

### 上游测试：18 个套件，2,056 通过、0 失败

`./runtest --single unit/keyspace unit/expire unit/type/string unit/type/hash unit/type/list unit/type/set unit/type/zset unit/scan unit/multi unit/pubsub unit/protocol unit/other unit/hashexpire unit/type/path_hash unit/commandlog unit/hotkeys`，约 7 分钟，退出码 0，`\o/ All tests passed without errors!`（Test Summary: 2056 passed, 0 failed）。各套件耗时：hashexpire 231 秒（大量 1.1 秒的主动过期定时测试）、zset 59 秒、scan 42 秒、其余 2–34 秒。
（完整 `make test` 含集群/哨兵/模块等，没跑；上面 18 个套件覆盖了本次学习的全部核心面，外加 Valkey 特有的字段过期、path hash、commandlog、hotkeys 四个套件。）

### 上游 C++ 单元测试：991/991 通过

`make -C src test-unit`（系统已装 gtest，`pkg-config` 直接找到），约 5 分钟编译 + 运行，退出码 0，`All UNIT TESTS PASSED!`。覆盖 hashtable、fbtree、kvstore、listpack、quicklist、rax、sds、zmalloc、ae、cluster slot stats 等底层结构。

### 构建

`make -j4` 一次通过（gcc 13，jemalloc 5.3.0，约 10 分钟，中间服务重启打断一次，用 `setsid nohup` 重跑后通关；产物 `src/valkey-server` 23.7 MB）。`tclsh` 本机只有 `tclsh8.6`（#13 sqlite 时装的），`~/bin/tclsh` 软链补上后 `runtest` 直接能跑。构建踩坑：`/tmp` 只有 512 MB，`TMPDIR=$HOME/tmp-build`。

## 核心理解

### 0. 先说分叉：为什么有 Valkey（只讲事实，不站队）

- 2024 年 3 月，Redis Ltd. 把 Redis 7.4 起的许可证从 BSD-3-Clause 改成 RSALv2/SSPLv1 双选——源码还能看、还能改，但“云厂商拿去提供托管服务”这类用法被限制，不再是 OSI 意义上的开源。
- 同月，Linux 基金会牵头把最后一个 BSD 版本（7.2.4）分叉出来，起名 Valkey，许可证保持 BSD-3-Clause，社区治理（GOVERNANCE.md、MAINTAINERS.md 都在仓库里）。
- Valkey 8.0（2025 年 1 月）是第一个 GA 版；本快照是 9.2-dev。版本号的证据在 `src/rdb.h`：RDB 11 是最后一个开源 Redis 版本（Valkey 7.x/8.x 沿用），12–79 预留给非开源 Redis，Valkey 9.0 起用 80+（9.0 用 80，9.2 用 81），魔数也从 `REDIS` 改成 `VALKEY`——文件格式上正式分家，但 9.x 仍能读 RDB 11 的旧文件。
- 对照 #18：Redis 8.0.4 是 RSALv2/SSPLv1/AGPLv3 三选一，“只学不抄”；Valkey 是 BSD-3-Clause，学它的路子没有许可证上的顾虑。**这也是的纯软件方向里，Valkey 比 Redis 更适合当参考模型的原因。**

### 1. 底子没变：单线程事件循环（`ae.c` / `server.c`，与 #18 相同）

- 事件库 `ae` 还是文件事件 + 时间事件，`aeProcessEvents` 先算最近定时器到期时间，再 `epoll_wait` 等那么久。主循环就是 `main()` 末尾的 `aeMain(server.el)`（server.c:8314）；每次循环前跑 `beforeSleep()`：刷 AOF、放行被阻塞的客户端、跑一次快速过期循环。
- `serverCron` 还是 1 毫秒粒度的定时事件（`hz` 默认 10 次/秒，客户端多时动态提高到最高 500）：统计、内存采样、慢速过期循环、复制/集群心跳都在这里分摊。
- 客户端 → `readQueryFromClient`（`networking.c`）→ `processInputBuffer` 解析 RESP → `processCommandAndResetClient` 查命令表（`commands.def` 是 `src/commands/*.json` 生成的，452 个命令）→ `call()` 执行 → 回复先进固定小缓冲，大了才进链表。
- 关键取舍不变：**命令执行永远在主线程**，读写键空间不用锁、每条命令天然原子；慢命令照样会堵住所有人。

### 2. 第一处换血：字典没了，换成 `hashtable`（`hashtable.c` / `dict.h` / `kvstore.c`）

- Redis 的 `dict.c`（拉链法 + SipHash + 渐进 rehash）被整个换掉。Valkey 新写的 `hashtable.c` 是**缓存行大小的桶（Swiss Table 思路）+ 桶内链（Madelyn Olson 的主意）**，设计者 Viktor Söderqvist；渐进式 rehash（双表）和无状态 `scan` 的 API 是从 dict 继承的，哈希还是 SipHash（带随机种子，防哈希洪水）。
- `dict.h` 只剩一句：`typedef hashtable dict;`——dict 现在是 hashtable 的薄壳别名，老代码不用改名。
- 键空间还是 `kvstore`（每库多个 hashtable，按槽位分，以便并行扫描；Redis 8.0 引入，Valkey 沿用）：`serverDb` 里 `keys` / `expires` / `keys_with_volatile_items` 三个 kvstore；`blocking_keys` / `ready_keys` / `watched_keys` 还是 dict（即 hashtable）。
- 为什么换：拉链法每个节点一次指针跳转、缓存不友好；缓存行桶把一个桶的多个条目塞进同一条缓存行，查表时缓存未命中更少。代价是实现更复杂——这就是 9.x 敢动祖传代码的底气：有 2,056 个上游测试兜底。

### 3. 第二处换血：大有序集的跳表没了，换成 B+ 树（`fbtree.c` / `ordered_index.c` / `t_zset.c`）

- Redis 的大 zset 是**跳表 + dict 双份索引**（跳表管按分值排序，dict 管按成员 O(1) 查找）。Valkey 9.2 改成 **`fbtree`（B+ 树）+ hashtable**：`ordered_index.h` 把“按 (score, element) 排序的索引”抽象成 `OrderedIndex`，目前的后端就是 fbtree；`OBJ_ENCODING_BTREE` 是大 zset 的新编码，实测 200 项的 zset `OBJECT ENCODING` 报 `btree`。
- 为什么换：跳表是概率结构，层高随机、节点指针多、内存碎；B+ 树是确定性结构，叶子顺序排列，范围查询（ZRANGEBYSCORE）是顺序扫叶子，缓存友好得多。`ordered_index.h` 的注释写明了分工：OrderedIndex **不保证元素唯一**，唯一性由旁边的 hashtable 保证——和原来“跳表 + dict”的分工一模一样，只是把跳表换成了 B+ 树。
- 小有序集还是 `listpack`（≤128 项），分水岭没变。
- 附带：`fbtreeSetCompactionAllowed`——fork 出子进程期间要停掉叶子压缩（和 hashtable 的 rehash 暂停一个道理：写时复制的页面不能乱动）。

### 4. 第三处换血：哈希字段也能过期（`entry.c` / `t_hash.c` / `expire.c` / `vset.c`）

- 这是 Valkey 8.0 的招牌特性，Redis 没有：`HEXPIRE` / `HPEXPIRE` / `HEXPIREAT` / `HPEXPIREAT` / `HTTL` / `HPTTL` / `HEXPIRETIME` / `HPEXPIRETIME` / `HPERSIST`，外加 `HSETEX` / `HGETEX`（9.0+，建字段时顺手带过期）。
- 实现：哈希字段的值不再是裸 sds，而是 `entry`（`entry.h`）——字段 + 值 + 可选的过期毫秒时间戳；小哈希还是 listpack（过期时间存在字段旁边），大哈希是 hashtable 存 entry。
- 过期分两条线（`expire.c` 注释写得很透）：**键过期**扫 `db->keys` 随机采样；**字段过期**扫 `db->keys_with_volatile_items` 里每个哈希的 volatile set（`vset.c`，带过期语义的自适应集合）。两者迭代模型完全不同，所以各有游标；主动过期循环在两个机制之间**轮流优先**（这轮先键后字段，下轮先字段后键），防止一方饿死。实测：1 秒字段过期后 `HGET` 为空，`HPTTL` 正常递减。
- RDB/AOF 里字段过期怎么存：RDB 11 格式下字段过期写成什么，加载时已过期的字段直接跳过（上游测试名就叫 `Hash is skipped when all fields are expired during RDB load on primary`）。

### 5. 新类型：Path Hash（`t_path_hash.c`，9.2 新功能）

- 第 8 种对象类型（`OBJ_PATH_HASH`）：`PHSET key path [FNX|FXX] FIELDS n field value...`、`PHGET`、`PHGETALL`、`PHMSET`、`PHDEL`、`PHSCAN`。`TYPE` 报 `pathhash`。
- 内部是一棵 **rax（基数树）**：路径字符串是 key，payload 是挂在路径节点上的一组字段。用途是“按层级路径组织数据”——比如 `/users/1` 下挂 name/age，`/users/2` 下挂另一组；`PHSCAN` 可以按路径前缀扫。实测：两个路径互不干扰，删字段、删整条路径都符合预期。
- 对照：哈希是“一个 key 下一层字段”，path hash 是“一个 key 下一棵路径树，每个节点再挂字段”——多了一层寻址，适合配置树、层级元数据这类场景。不用它也能用 `user:1:name` 这种扁平 key 模拟，但 path hash 把“按前缀批量操作”做进了服务端。

### 6. IO 线程重做（`io_threads.c` / `queues.c`，`design-docs/io-threads.md`）

- Redis 的 `iothread.c` 是“读解析分给 IO 线程、执行留主线程”的简单分工。Valkey 9.2 把它重构成一套通用基础设施：**主线程拥有全部状态，工作线程只执行预定义的任务种类**（socket 读、socket 写、accept、poll、延迟释放），结果通过队列交回主线程应用。
- 三条队列（都在 `src/queues.c`）：`io_shared_inbox`（SPMC，主 → 任一 worker，默认通道）、`io_private_inbox[i]`（SPSC，主 → 指定 worker，用于必须绑核的任务，比如 `FREE_ARGV` 要回当初建它的那个线程释放，避免跨线程 free 竞争）、`io_shared_outbox`（MPSC，任一 worker → 主，唯一回传通道）。
- 规则写在设计文档里：工作线程**绝不碰共享状态**，只能动任务自带的数据；`inMainThread()` 断言到处都是；线程数可在线改（`updateIOThreads`，先排空在途任务再改数）。
- 配置：`io-threads`（默认注释掉的示例是 4；设成 1 就是纯主线程）。注意：`io-threads-do-reads` 已废弃，无效果。
- **点火策略（2026-12-13 缺口补测实测，`test_valkey_iothreads.py` 35/35）**：配 `io-threads 4` 不等于立刻多线程。默认 ignition 策略（`io_threads.c`）：主线程活跃时间占比 >30% 才逐个点火 IO 线程，共享队列平均深度 >1 再逐个扩，队列空闲超 1 秒冷却逐个熄火。实测空闲/轻载下 `INFO server` 的 `io_threads_active:0`、`io_threaded_reads/writes/poll_processed` 全为 0（第一版脚本轻载跑完 31 项功能全过但计数为 0，就是没点火）；12 连接流水线 SET/GET 1KB 持续负载后 1 秒内点火，4 秒时三计数为 3384/3931/8977。激活状态下功能套件全过：基本类型、主动过期、8 连接并发 INCR 共享计数精确到 2000（命令原子性不变）、流水线 5000 SET、1MB value 往返 sha256 一致、WATCH 中止、pubsub；运行时 `CONFIG SET io-threads` 4→2→1→4 每步功能正常；隐藏调试配置 `io-threads-always-active yes` 可无负载强制激活（`io_threads_active:1`）。性能不下结论：流水线数字两次跑差异大（未点火 46k/s vs 点火后紧接着 7k/s，含 Python 客户端与本机 CPU 竞争），只证明功能与点火行为。

### 7. 集群：原子槽位迁移（`cluster_migrateslots.c`，`design-docs/atomic-slot-migration.md`）

- 替代 `CLUSTER SETSLOT IMPORTING/MIGRATING` + `MIGRATE` 的新机制：不再逐 key 迁，而是**按槽位迁**——先用主从复制的机制把槽位数据快照传过去，最后用类似手动故障转移的协调过程**原子地交接槽位所有权**；迁移期间源节点继续 serving，交接完成后才切流量。命令是 `CLUSTER MIGRATESLOTS` 系列（`cluster-migrateslots.json` 等）。
- 槽位还是 16384 个，`CRC16(key) % 16384`，MOVED/ASK 重定向的规矩没变。

### 8. 持久化与复制：底子是 Redis 7.0+ 的那套，版本号分家了

- RDB：`fork()` 子进程写快照（写时复制）；格式是自定义二进制，末尾 CRC64。**多部分 AOF**（manifest + base RDB + incr 文件）还是 7.0 那套：运行时开 AOF 会先把当前数据写成 base RDB，实测确认。
- 复制：`PSYNC2` 部分重同步靠复制积压缓冲区（repl backlog，环形缓冲）；写命令通过 `call()` 里的传播逻辑同时进 AOF 和复制流；从节点自己不主动删过期键，等主节点的 DEL 同步。实测：本地主从，REPLICAOF 后主写从读。
- 淘汰：还是采样池（每次随机采样 5 个键，挑进 16 项淘汰池），8 种策略；实测 `allkeys-lru` 在 1MB 上限下正常淘汰。

### 9. 新命令盘点（相对 Redis 8.0.4）

- 字段过期：HEXPIRE 家族 + HSETEX/HGETEX。
- 条件写：DELEX（`DELEX key IFEQ|IFNE value`）、DELIFEQ、MSETEX、INCREX（`BYINT`/`BYFLOAT` + `LBOUND`/`UBOUND`/`SATURATE`）。
- Path Hash：PHSET/PHGET/PHGETALL/PHMSET/PHDEL/PHSCAN。
- 只读变体：EVAL_RO、EVALSHA_RO、FCALL_RO、SORT_RO。
- 可观测性：COMMANDLOG（`slow` / `large-request` / `large-reply` 三类日志）、HOTKEYS（采样统计热键）。
- 集群：CLUSTER MIGRATESLOTS 家族、CLUSTER SLOT-STATS 等。
- 452 个命令 JSON 文件（`src/commands/*.json`，含子命令），顶层命令 `COMMAND COUNT` 报 **274** 个——多出来的基本就是上面这些。

## 对纯软件方向的价值

- **分叉本身就是一课**：许可证一改，整个生态（发行版、云厂商、客户端）第二天就要找替代品；Valkey 证明了“BSD 底子 + 社区治理”能接住这种规模的迁移。自己做开源工具时，许可证不是法务细节，是生死线——MIT/BSD 这类宽松协议是护城河。
- **hashtable 和 fbtree 是“换祖传代码”的范本**：dict 和跳表都是 Redis 的标志性设计，Valkey 敢换，靠的是两点——新结构在纸面上有明确收益（缓存行、确定性），且有 2,056 个上游测试兜底。自己重构核心数据结构时，照这个标准：先有收益论证，再有测试兜底，缺一个都别动。
- **字段过期是“把过期做细”的思路**：以前过期只能到 key 一级，哈希里一个字段想过期只能整个 key 续命；Valkey 把过期下沉到字段，代价是多一套主动过期循环 + volatile set。自己的工具要做缓存/任务队列时，过期粒度该到哪一级，先想清楚再定——粒度越细，回收机制越复杂。
- **IO 线程的三队列拓扑可以直接抄**：主线程独占状态 + 工作线程只做定义好的任务 + SPMC/SPSC/MPSC 三条队列分流，是“多线程提速但不引入数据竞争”的干净形状，比锁满天飞的线程池好学得多。自研下载器要并行下载 + 进度回调时，这套形状比 curl 的单连接状态机更贴切。

## 诚实缺口

- 只通读了核心路径（事件循环、命令分发、五大类型 + path hash、hashtable、fbtree、字段过期、RDB/AOF、淘汰、复制冒烟）；集群（`cluster.c` 3000+ 行）、哨兵、模块系统、Lua/函数、Stream、ACL 只扫了结构，没逐行读。
- 上游完整 `make test`（含集群/哨兵/模块）没跑，只跑了 18 个核心 + Valkey 特有套件；C++ 单元测试已跑，991/991 全过。
- 没测多副本复制、没测故障转移、没跑集群模式、没跑性能基准（只有 10k 流水线的粗糙采样）、没跑 valgrind/ASan。
- ~~IO 线程没实测多线程下的行为~~ 已补（2026-12-13）：`io-threads 4` + 持续负载点火后功能套件 35/35，见上文第 6 节点火策略；仍没测的是多线程下的性能收益（本机 CPU 配额与 Python 客户端瓶颈下数字不可信）。
- 字段过期在 RDB/AOF 里的具体编码没逐字节对过，只确认了加载时跳过已过期字段的上游测试存在。

## 补跑清单

- `cd valkey && ./runtest --single unit/cluster` 之外的套件：`integration/aof`、`integration/rdb`、`integration/replication`；想补集群：`./runtest-cluster`；想补哨兵：`./runtest-sentinel`。
- 想验证原子槽位迁移：本地起 3 节点集群，`CLUSTER MIGRATESLOTS` 迁一个槽位，看 MOVED 与数据完整性。
- 想补 C++ 单元测试：`make -C src test-unit`（本次已跑，991/991 全过）。
- ~~验证 IO 线程~~ 已做（2026-12-13，`test_valkey_iothreads.py` 35/35）：注意轻载不点火，须持续负载或 `io-threads-always-active yes`；延迟/吞吐对比仍未做（环境瓶颈）。
