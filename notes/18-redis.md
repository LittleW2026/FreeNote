# #18 redis/redis —— 内存数据库 / 缓存的事实标准

- 仓库：https://github.com/redis/redis
- 版本：**8.0.4**（tag，commit `0ebb338`），Star 77,992（队列核实）
- 语言：C（111 个 `.c` 文件，`src/` 约 48k 行核心代码）
- 许可证：**RSALv2 / SSPLv1 / AGPLv3 三选一**（Redis 8 起；7.2 及以前是 BSD-3-Clause）。只学不抄；商用分发要留意，学到的思想（事件循环、编码、过期、持久化）可以自己重写。
- 完成日期：2026-12-11，进度 **13/100**（下一个 #19 yt-dlp/yt-dlp）
- 实验记录：`18-redis/test_redis_verify.py`（自写，71 项全过）；克隆在 `redis/`（浅克隆后切到 8.0.4 标签）

## 一句话

Redis 不是“一个内存里的字典”，而是一套**单线程事件循环 + 分层内存编码 + 双通道过期 + 双模式持久化**的组合：命令执行永远是单线程的（所以不用锁、命令天然原子），高并发靠 epoll 非阻塞 I/O + 流水线扛，内存效率靠“小对象用紧凑编码、大对象才上通用结构”这条分水岭。

## 测试结果

### 自写验证：71 项，0 失败（`test_redis_verify.py`，约 5 秒）

纯 socket RESP 客户端（零依赖），起本地服务（127.0.0.1:16379）实测：

| 组 | 内容 | 结果 |
| --- | --- | --- |
| 字符串 | SET/GET、NX、INCR/INCRBY、MSET/MGET、APPEND、GETDEL、SET GET | 全过 |
| 编码 | 小整数 → `int`（0–9999 共享对象）、短串 → `embstr`、长串 → `raw` | 全过 |
| 哈希 | HSET/HGET/HINCRBY；≤512 项 → `listpack`，600 项 → `hashtable` | 全过 |
| 列表 | LPUSH/RPUSH/LRANGE/LINSERT/LREM；小列表 → `listpack`，2000×20B → `quicklist` | 全过 |
| 集合 | 小整数集 → `intset`；小混合集 → `listpack`；200 串 → `hashtable`；600 整数 → `hashtable` | 全过 |
| 有序集 | ZRANGE/ZSCORE/ZRANK/ZINCRBY；≤128 项 → `listpack`，200 项 → `skiplist` | 全过 |
| 过期 | SETEX/TTL、PX 毫秒过期、PERSIST、EXPIREAT 过期时间；懒删除（访问时删）+ 主动删除（1.5 秒后未触碰的键自己消失） | 全过 |
| 事务 | MULTI/EXEC、WATCH 被改后 EXEC 返回 nil（CAS 失败） | 全过 |
| 发布订阅 | SUBSCRIBE 后 PUBLISH 返回 1，订阅端收到 message | 全过 |
| 键空间 | SCAN、KEYS、TYPE、DBSIZE、DEL | 全过 |
| 其他类型 | HyperLogLog、位图、GEO（Palermo–Catania 约 166.3km） | 全过 |
| RDB | BGSAVE 落盘，重启后 key 与 hash 都恢复 | 全过 |
| AOF | `CONFIG SET appendonly yes` + BGREWRITEAOF，重启后 AOF 的 key 恢复，且 RDB 时期的 key 也在（运行时开 AOF 会先把当前数据写成 base RDB） | 全过 |
| 淘汰 | maxmemory 1MB + allkeys-lru，写 5000×200B 后发生淘汰，`evicted_keys > 0` | 全过 |
| 吞吐 | 流水线 10,000 次 SET 用 0.65 秒（约 15k/s，含 Python 客户端开销） | 全过 |
| INFO | `redis_version 8.0.4`，`multiplexing_api epoll` | 全过 |

修测试时钉死的三个实测边角（全是我测试写错，查实测纠正的）：

1. **不要按 Redis 6 的记忆写编码预期**。Redis 8 的默认值变了：`hash-max-listpack-entries` 默认 **512**（不是 128），所以 200 项的 hash 还是 listpack；集合小对象是 `listpack`（7.2+ 引入，`set-max-listpack-entries` 128），不是 hashtable；小列表也是 `listpack`（单节点 quicklist 对外报 listpack），要超过 8KB/节点才报 `quicklist`。
2. **淘汰测试的量要算够**。2MB 上限 + 3000×200B（约 0.84MB）根本压不到上限，`evicted_keys` 是 0——不是 Redis 不淘汰，是我没写够。改成 1MB + 5000 条才触发。
3. **AOF 重启前要把 conf 文件也改掉**。运行时 `CONFIG SET appendonly yes` 只改内存，重启时读的还是 conf 文件里的 `appendonly no`，AOF 数据就丢了。

### 上游测试：12 个单元套件，1,241 个断言，0 错误

`./runtest --single unit/keyspace unit/expire unit/type/string unit/type/hash
unit/type/list unit/type/set unit/type/zset unit/scan unit/multi unit/pubsub
unit/protocol unit/other`，约 33 秒，退出码 0，`\o/ All tests passed without errors!`
（完整 `make test` 含集群/哨兵/模块等，没跑；上面 12 个套件覆盖了本次学习的全部核心面。）

### 构建

`make -j4` 一次通过（gcc 13.3.0，jemalloc 5.3.0，约 3 分钟）。`tclsh 8.6.14` 本机已装（#13 sqlite 时装的），上游测试直接能跑。

## 核心理解

### 1. 单线程事件循环怎么扛高并发（`ae.c` / `server.c`）

- 事件库 `ae` 只有 511 行：文件事件（读/写）+ 时间事件，`aeProcessEvents` 一次循环里先算最近定时器到期时间，再 `epoll_wait` 等那么久，超时或有事件就处理。Linux 上后端是 `ae_epoll.c`（119 行，epoll 的薄封装；另有 kqueue/evport/select 备选）。
- 主循环就是 `main()` 末尾的 `aeMain(server.el)`；每次循环前跑 `beforeSleep()`：刷 AOF、放行被阻塞的客户端、跑一次**快速过期循环**、处理待写回的客户端。
- `serverCron` 是 1 毫秒粒度的定时事件（`hz` 默认 10 次/秒，客户端多时动态提高到最高 500）：统计、内存采样、**慢速过期循环**、复制/集群心跳都在这里分摊。
- 关键取舍：**命令执行永远在主线程**，所以读写键空间不用锁、每条命令天然原子；I/O 读写可以分给 IO 线程（`iothread.c`，默认只主线程，`io-threads` 可开），但解析和执行不分。慢命令（KEYS、大的 SORT）会堵住所有人——这是单线程模型的代价，也是 `SLOWLOG` 存在的理由。
- 客户端 → `readQueryFromClient`（`networking.c`）读 socket 进查询缓冲 → `processInputBuffer` 解析 RESP：首字节 `*` 是 multibulk、`$` 是 bulk string，否则按行内命令解析 → `processCommand` 查命令表（`commands.def` 生成的 dict）→ `call()` 执行 → 回复先进客户端的**固定小缓冲**，大了才进链表，写回由 `sendReplyToClient` 在可写事件里做。

### 2. 数据模型：robj + 编码分水岭（`server.h` / `object.c`）

- 每个值都是 `robj`：4 位类型 + 4 位编码 + 24 位 LRU/LFU + refcount + 指针，64 位下 16 字节。类型 7 种（string/list/set/zset/hash/stream/module），编码 11 种。
- **编码按大小自动升降级**，这是 Redis 内存优化的核心：
  - 字符串：整数（≤ 2^63-1）直接存指针里（`int` 编码）；≤44 字节短串和对象头一次分配（`embstr`）；长的才 `raw`。0–9999 的整数是**全局共享对象**（`shared.integers`，refcount = INT_MAX），`OBJECT REFCOUNT` 上能看到几千——实测确认。
  - 哈希：≤512 项且字段/值 ≤64B → `listpack`（紧凑连续内存）；超了 → `hashtable`。
  - 列表：单节点时报 `listpack`；超过 8KB/节点（`list-max-listpack-size -2`）分裂成多节点 → `quicklist`（双向链表 + 每节点一个 listpack）。
  - 集合：全整数且 ≤512 个 → `intset`（有序定长整数数组，二分查找）；否则 ≤128 个 → `listpack`；超了 → `hashtable`。
  - 有序集：≤128 项且成员 ≤64B → `listpack`；超了 → `skiplist` + `dict` 双份索引（跳表管按分值排序，dict 管按成员 O(1) 查找）。
- 背后的道理：小对象省指针、省分配次数、省缓存未命中；大对象才付得起指针结构的开销。**“小而紧凑、大而通用”这条线，就是 Redis 内存效率的来源。**

### 3. 字典：渐进式 rehash（`dict.c` / `dict.h`）

- 键空间就是两个 `dict`（`keys` 和 `expires`，8.0 起包在 `kvstore` 里，按槽位分多个 dict 以便并行扫描）：表大小永远是 2 的幂，冲突拉链，哈希用 **SipHash**（带随机种子，防哈希洪水攻击）。
- 扩容/缩容不一次性搬：建新表后 `rehashidx` 从 0 开始，**每次读写操作顺手搬一个桶**（`_dictRehashStep`），同时后台 cron 也推进。查找要同时查两张表。代价是实现复杂，好处是写操作永远不会因为一次大搬家而卡顿。
- 删除是**懒删除 + 异步释放**（`lazyfree.c`）：大键先从 dict 摘掉，实际释放在后台线程做，避免主线程卡在 `free()` 上。

### 4. 过期：懒删除 + 主动抽查（`expire.c` / `db.c`）

- 每个带 TTL 的键在 `expires` dict 里记一个绝对过期毫秒数。访问键时先 `expireIfNeeded`：过期了就删掉、返回“不存在”——这是**懒删除**。
- 光靠懒删除不够（没人访问的过期键永远占内存），所以有**主动过期循环**（`activeExpireCycle`）：
  - 慢循环：每轮 cron 抽查 16 个 DB，每库随机采样 20 个带 TTL 的键，过期比例 >25% 就继续采；每轮 CPU 占比上限默认 25%（`hz` 越低单轮预算越少）。
  - 快循环：`beforeSleep` 里跑，1 毫秒预算，只在“上轮超时退出、或过期键估计占比过高”时才启动。
  - 实测：PX 300ms 的键 1.5 秒后不用访问也消失了——主动过期在工作。
- 复制下过期是**主节点删、从节点等主节点的 DEL 同步**，从节点自己不主动删（避免主从不一致）；AOF 里过期写成 DEL。

### 5. 持久化：RDB 快照 + AOF 日志（`rdb.c` / `aof.c`）

- RDB：`fork()` 出子进程写快照（写时复制，所以父进程能继续服务；`bgsave` 期间的写靠页复制隔离）。格式是自定义二进制（`RDB_VERSION 12`）：魔数 `REDIS` + 版本 + 按类型编码的键值（`RDB_TYPE_STRING/LIST/SET/ZSET/HASH/..._LISTPACK` 等 20 多种），末尾 CRC64 校验。
- AOF：只追加写命令本身。三种 fsync 策略：`no`（靠 OS）、`everysec`（默认，每秒一次，后台线程刷）、`always`（每条命令都 fsync，最安全最慢）。`BGREWRITEAOF` 用子进程把当前数据集重写成最短命令序列。
- 7.0+ 是**多部分 AOF**：`appendonlydir/` 里有 manifest + base 文件（base 是 RDB 格式）+ incr 文件；启动时先加载 base 再重放 incr。实测确认：运行时开 AOF 会先把当前数据写成 base RDB，所以 RDB 时期的 key 在 AOF 重启后还在。
- 取舍：RDB 恢复快、文件小，但丢最近一次快照后的写；AOF 最多丢 1 秒，但文件大、恢复慢、重写有开销。生产一般两者都开。

### 6. 复制与集群（扫读）

- 复制：`PSYNC2` 部分重同步靠**复制积压缓冲区**（repl backlog，环形缓冲）；断开太久、积压里没有偏移量了才全量同步（传 RDB）。写命令通过 `call()` 里的传播逻辑同时进 AOF 和复制流。
- 集群：16384 个槽位，键的槽位 = `CRC16(key) % 16384`；节点间 gossip 交换槽位表，客户端拿 MOVED/ASK 重定向。单机模式下这些代码都在，只是不启用。

### 7. 淘汰：采样池，不是精确 LRU（`evict.c`）

- 内存超上限时 `freeMemoryIfNeeded` 在写命令前触发。LRU/LFU 不是精确排序：每次从键空间**随机采样 5 个键**（可配），挑最久未用/最不常用的进一个 16 项的**淘汰池**（按空闲时间排序），淘汰池头。采样的代价是 O(1)，代价是偶尔淘汰“错”键——Redis 认为这个误差可以接受。
- 策略 8 种：`noeviction`（默认，写直接报错）、`allkeys-lru/lfu/random`、`volatile-lru/lfu/random/ttl`。实测 `allkeys-lru` 在 1MB 上限下正常淘汰。

### 8. 为什么是 C、为什么能这么快

- 全内存、无锁单线程、紧凑编码、零拷贝解析（RESP 解析直接在查询缓冲上切，不复制 bulk 内容）、jemalloc 减少碎片。代价：没有 SQL、没有多机事务、慢命令会堵、内存即上限（数据必须能放进内存）。

## 对纯软件方向的价值

- **事件循环是下载器的标准形状**：curl（#16）是“一个连接一个状态机”，Redis 是“所有连接一个循环”——两种并发模型都见过了。自研下载器要同时管几十个连接、进度回调、超时重试，Redis 这套“文件事件 + 时间事件 + beforeSleep 扫尾”可以直接照抄清单。
- **编码分水岭是通用思想**：小对象紧凑、大对象通用——以后自己的工具存配置、缓存、索引时，同样要按规模选结构，而不是一上来就上哈希表。
- **持久化双模式**：快照 + 增量日志的组合，自己的工具要做“断点续传/任务恢复”时，RDB（定期全量）+ AOF（每步追加）就是现成答案。
- **协议即契约**：RESP 只有 6 种首字节类型，解析器 100 行不到，却扛住了整个数据库的交互——自研工具的控制接口（CLI/RPC）照这个简单程度做就够了。

## 诚实缺口

- 只通读了核心路径（事件循环、命令分发、五大类型、字典、过期、RDB/AOF、淘汰）；集群（`cluster.c` 1690 行）、复制（`replication.c` 5085 行）、哨兵、模块系统、Lua 脚本、Stream、ACL 只扫了结构，没逐行读。
- 上游完整 `make test`（含集群/哨兵/模块）没跑，只跑了 12 个核心单元套件。
- 没测多副本复制、没测故障转移、没跑性能基准（只有 10k 流水线的粗糙采样）、没跑 valgrind/ASan。
- IO 线程（`iothread.c`）只确认了“读解析在 IO 线程、执行在主线程”的分工，没实测多线程下的行为。

## 补跑清单

- `cd redis && ./runtest --single unit/expire` 之外的套件：`integration/aof`、`integration/rdb`、`unit/pubsub` 已覆盖部分；想补集群：`./runtest-cluster`。
- 想验证复制：本地起主从两个实例，`REPLICAOF` 后写主读从，断开重连看 PSYNC。
