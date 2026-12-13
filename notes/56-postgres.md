# #56 postgres/postgres — C 关系数据库

## 状态

- **已完成计入（2026-12-13 补跑）。进度 98/100 → 99/100。**
- 初版克隆成功（`--depth 1`）但拉取内容没通过执行风险检查，只做了分析、未计入；2026-12-12 统一批准 21 个补跑后，于 2026-12-13 凌晨补跑完成（21 个的最后一个；#75 qemu 等批 gitlab.com 拉取，先跑了它）。补跑实测见文末“补跑结果”。
- 版本：**20devel**（下一代大版本 20 的开发快照），commit `ae32e880`（"Fix docs claim about REPACK's MVCC-unsafety"，2026-12-11），PostgreSQL License，Star 23,146。
- 规模：C 为主；`src/backend/` 下 30 余个子系统（parser、optimizer、executor、access、storage、catalog、replication、postmaster……）；`src/bin/` 下 20 余个工具（initdb、psql、pg_ctl、pg_dump、pg_basebackup、pgbench……）；`contrib/` 下 60 余个扩展；`src/test/regress/` 下数百个 sql/expected 回归测试配对。

## 一句话

PostgreSQL 不是“一个能存表的程序”，而是**一台以进程为隔离单位、以 WAL 为唯一真相来源、以代价优化器为大脑的关系数据库服务器**：postmaster 只负责接生和善后，每个连接一个 backend 进程，数据先写 WAL 再落盘，读用 MVCC 快照、不见锁、不阻塞写。

## 进程模型：一个 postmaster，一堆进程

`src/backend/postmaster/postmaster.c` 开头的注释把分工说得很直白：postmaster 是“clearing house”（总机），只接连接、fork backend、管理启停和崩溃善后；**它自己几乎不碰共享内存**，甚至不是 PGPROC 数组的一员——这样单个 backend 崩了，postmaster 还能收拾残局、重置共享内存；反过来它要是常碰共享内存，backend 一崩它也容易跟着崩。

- **postmaster**：建共享内存与信号量池；收到连接立即 fork，子进程自己做认证（认证代码可以写成单线程风格，SSL/PAM 这类非线程安全库卡住了也不会拖垮其他连接）；backend 异常退出后清理。
- **backend**：每个连接一个进程，跑完一条 SQL 的全流程（解析→规划→执行→回结果），见下节。进程之间只通过共享内存 + 信号量 + 锁管理器协作。
- **辅助进程**（`postmaster/` 目录）：`startup`（恢复/重放 WAL）、`checkpointer`（写检查点）、`bgwriter`（后台刷脏页）、`walwriter`（刷 WAL）、`autovacuum`（launcher + worker，自动清理死元组）、`pgarch`（归档 WAL）、`walreceiver`（流复制收 WAL）、`syslogger`、`walsummarizer`，外加可插拔的 `bgworker`（后台工作进程，扩展用）。

这个模型和 #54 mosquitto（单线程 epoll）、#55 nginx（master + worker 进程）对照很有意思：三者都是“主进程不管业务、只管进程”，但 Postgres 选了**每连接一进程**而不是线程池——代价是连接数上千后进程切换和内存开销大（后来才有连接池、线程化讨论），换来的是隔离性：一个 backend 段错误只死一个连接，共享内存里的页不会被野指针写坏。

## 一条 SQL 的旅程

`src/backend/tcop/postgres.c` 是 backend 的“traffic cop”（交警），主循环 `PostgresMain` → `exec_simple_query` / `exec_parse_message`：

1. **解析**（`parser/`）：`scan.l` 词法 + `gram.y`（bison 语法，Postgres 自己的 SQL 方言）→ 原始解析树；`analyze.c` 做语义分析（表/列/函数名解析、类型推导）→ Query 树。
2. **重写**（`rewrite/`）：`rewriteHandler` 展开视图、应用规则（RULE）、行级安全策略（`rowsecurity.c`），把 Query 改写成真正要执行的样子。
3. **规划**（`optimizer/`，见下节）：`planner()` → `subquery_planner()` → `grouping_planner()` → `query_planner()` → `make_one_rel()`，产出 Plan 树。
4. **执行**（`executor/`）：`ExecutorStart`（建执行器状态树）→ `ExecutorRun`（`ExecProcNode` 需求拉取）→ `ExecutorFinish`/`ExecutorEnd`。结果经 `tcop/dest.c` 发回客户端。
5. **工具命令**（CREATE TABLE、VACUUM、COPY……）不走规划器，走 `ProcessUtility`（`tcop/utility.c`）直接分发到 `commands/` 下的实现。

整个流程里，解析树、规划树、执行树都是同一套 **Node 系统**（`nodes/`）：所有能进树的结构第一个字段都是 `NodeTag`，靠“首字段继承”在 C 里模拟多态；`copyObject` / `equal` / `outNode` / `nodeRead` 由 `gen_node_support.pl` 按 `pg_node_attr` 注解自动生成。计划树要能序列化发给并行 worker，所以 Plan 节点也得有这套支持。

## 优化器：穷举 + 代价，不猜

`optimizer/README` 是全仓库写得最透的文档之一，核心就三句话：

- **Path 是“怎么做”，Plan 是“定下来怎么做”**。对每个基表（RelOptInfo）枚举可行的访问路径（顺序扫描、各索引扫描、位图扫描……），对连接枚举 nestloop / mergejoin / hashjoin；每个 RelOptInfo 只保留“每种排序下最便宜”的 Path，其余的在 `add_path()` 里就丢掉。
- **连接顺序用动态规划穷举**：先算两表连接的最优，再算三表、四表……直到全表；显式 JOIN 会被打平（`join_collapse_limit` / `from_collapse_limit` 封顶），FULL JOIN 和带限制的外连接不打平；超过 `geqo_threshold`（默认 12 张表）改用 GEQO 遗传算法半随机搜。
- **等价类（EquivalenceClass）是灵魂**：`a.x = b.y`、`b.y = 42` 会被归并成“都等于 42”这一组，于是优化器能凭空推导出 `a.x = 42` 下推到扫描层；外连接会把等价类切进不同的“连接域”（join domain），防止把外连接可空侧的值错误地等同起来。`varnullingrels` 标记让同一个列在外连接内外被当成两个不同的值——这是外连接优化不出错的关键。

代价模型靠统计信息（`statistics/`：直方图、MCV 最常见值、多列相关性）估算选择率；`EXPLAIN` 看到的 cost 就是这么来的。执行器还会在运行时做两件事：并行查询（Gather/GatherMerge + 并行 worker）和 JIT 编译表达式（`jit/`，LLVM，可选）。

## 存储：8KB 页 + 行版本链

- **页**：默认 `BLCKSZ` 8KB（`pg_config.h.in` 里可配，改了要重新 initdb）。页头 + 行指针数组（line pointer，从页首往下长）+ 元组数据（从页尾往上长），中间空闲空间——经典 slotted page。关系超过 1GB（`RELSEG_SIZE` × `BLCKSZ`）就分段成多个文件。
- **元组头**（`include/access/htup_details.h`）：`xmin`（插入者事务号）、`xmax`（删除/锁定者）、`cmin`/`cmax`（命令号，与 xmin/xmax 复用一个物理字段）、`t_ctid`（指向本行最新版本的 TID）。UPDATE 不是原地改，而是**插一个新版本、把旧版本的 `t_ctid` 指过去**；DELETE 只是打标记。旧版本由 VACUUM 回收。
- **TOAST**（`heaptoast.c`）：超大字段拆成多行存到 TOAST 表，主表只留指针——单行塞不进一页时自动发生。
- **FSM**（空闲空间映射）+ **visibility map**：前者记每页还剩多少空位（INSERT 找地方），后者记每页是否“全可见”（index-only scan 和 VACUUM 跳过已确认干净的页，全靠它）。
- **smgr**（`storage/smgr/`）：存储管理器抽象，`md.c` 是默认的“每关系一堆文件”实现；临时表走本地缓冲（`localbuf.c`），不记 WAL。
- **内存上下文**（`utils/mmgr/`）：Postgres 不直接 malloc 满天飞，而是按“查询级 / 元组级 / 事务级”上下文批量分配、批量释放——执行器每处理完一个元组就 reset 一次 per-tuple 上下文，基本杜绝查询内泄漏。

## MVCC 与事务：不锁读

`access/transam/README` 把事务系统讲成三层：底层是 `xact.c` 的 Start/Commit/AbortTransaction（+ 子事务栈，SAVEPOINT 就是子事务），中层是每个查询前后跑的 Start/CommitTransactionCommand，顶层是用户看得见的 BEGIN/COMMIT/ROLLBACK。

- **快照**：读事务在 `GetSnapshotData()` 里取“当前正在跑的事务号集合 + xmin/xmax 水位”；某行版本可见当且仅当：插入者已提交且在快照 xmin 之前、删除者未提交或在快照之后。读从来不加行锁，所以读不阻塞写、写不阻塞读。
- **提交顺序的互锁**：快照拍摄与事务退出要串行化（`ProcArrayLock` 共享 vs 独占），否则会出现“看到 A 的提交却看不到 B 的提交、而 A 的快照又见过 B”的不一致。`ComputeXidHorizons` 算全局最老 xmin，决定哪些死元组可以回收。
- **pg_xact（clog）**：每个事务号 2 bit 的提交状态，SLRU 缓存；子事务提交是两阶段（先标 sub-committed 再标 committed），保证跨页原子性；`pg_subtrans` 记子事务的父事务。
- **EvalPlanQual**（READ COMMITTED 下 UPDATE/DELETE 的重查）：要改的行被并发事务改了，就等对方提交、拿新版本重新跑一遍 WHERE，过了才改，不过就跳过——这就是 RC 级别“写冲突不报错、而是重查”的实现。
- **HOT**（`access/heap/README.HOT`）：UPDATE 没改索引列时，新版本可以不建索引项（HEAP_ONLY_TUPLE，索引只指向链头，顺着 `t_ctid` 往下找），同一页内还能做“页内清理”（pruning）而不必等 VACUUM。这是 Postgres 对抗“UPDATE 频繁导致索引膨胀”的招牌优化。
- **VACUUM / autovacuum**：回收死元组、更新统计信息、推进 XID 水位（防 XID 回卷——32 位事务号用完会回卷，必须定期冻结老元组，这是 Postgres 运维上最著名的坑）。

## WAL：先记日志，再改数据

`access/transam/README` 的 WAL 一节是全仓库最值得精读的设计文档：

- **铁律**：日志先于数据落盘。每个数据页都记着“最后一次改它的 WAL 位置”（page LSN）；刷脏页之前，WAL 必须先刷到至少那个 LSN。崩溃后重放 WAL 到末尾，就回到一致状态。
- **写一条 WAL 的标准动作**（7 步）：锁住缓冲页 → `START_CRIT_SECTION()`（这三步里出错只能 PANIC，因为共享内存里已有未记日志的改动）→ 改页 → `MarkBufferDirty()` → `XLogBeginInsert` / `XLogRegisterBuffer` / `XLogRegisterData` / `XLogInsert` → 页 LSN 设为新记录位置 → `END_CRIT_SECTION()` → 解锁。
- **防 torn page**：检查点之后第一次改某页时，WAL 里附整页镜像（full-page image），否则半页写入会让重放无从下手；WAL 记录自带 CRC 校验。
- **异步提交**：`synchronous_commit = off` 时提交只记 LSN 不等 fsync，由 walwriter 定期刷——延迟最多约 3 个 `wal_writer_delay` 周期；但删表、改文件系统这类不可回滚的操作强制同步提交。
- **恢复与复制**：`startup` 进程重放 WAL；归档 + 时间线（timeline）支持 PITR（任意时间点恢复）；`walsender`/`walreceiver` 做物理流复制（热备），`pgoutput` + 逻辑解码做逻辑复制（publication/subscription，可跨版本、可 selective）。

## 缓冲区与锁：pin 和锁是两回事

`storage/buffer/README` 强调：pin（引用计数）和内容锁是两套机制。pin 住才不被淘汰，锁分共享/共享独占/独占三档；读页要 pin + 共享锁，改 xmin/xmax 要 pin + 独占锁。淘汰用 clock sweep（`freelist.c`）；脏页由 bgwriter 和 checkpointer 分批写回。锁管理器在 `storage/lmgr/`（表锁、行锁、谓词锁、advisory lock 都在这里）。

## 索引：不止 B 树

- **nbtree**（`access/nbtree/README`）：Lehman & Yao 高并发 B 树——每页带右兄弟指针 + high key，搜索时不用持读锁也能发现并发分裂、顺着右链追过去；后缀截断让 pivot 元组变短、扇出变大；去重（deduplication）+ bottom-up 删除对抗版本 churn 导致的页分裂；页删除是两阶段（先 half-dead 断父链，再断兄弟链），删掉的页要等所有快照消失才能进 FSM 回收。
- **其他**：hash、GiST（通用搜索树，PostGIS 的空间索引就靠它）、SP-GiST、GIN（倒排，全文检索/JSONB 的主力）、BRIN（块范围索引，大表顺序数据几乎零成本）。
- **访问方法抽象**：表访问方法（`heapam_handler.c`，heap 只是默认实现）和索引访问方法都是可插拔接口——这就是为什么 Postgres 能长出列存、TimescaleDB 这类扩展而不动内核。

## 目录即数据，扩展即插件

- **系统目录本身就是表**：`pg_class`、`pg_attribute`、`pg_proc`、`pg_type`……建库时 `bootstrap` 模式（`bootstrap/bootparse.y`）先用一个极简解析器把目录表搭起来，再由 `genbki.pl` 从 `.dat` 描述生成 SQL。改目录结构要 bump catalog version。
- **扩展**：`CREATE EXTENSION` 装 `contrib/` 或第三方扩展（PostGIS、pg_stat_statements、pgcrypto、postgres_fdw……）；FDW 让外部数据源（文件、远端 Postgres、MySQL）当成本地表查；`bgworker` 让扩展跑自己的后台进程；GUC 参数 + hooks 遍布执行路径。

## 构建与测试（补跑已实测，见文末）

- 构建系统双轨：**Meson 为主**（`meson.build`、`meson_options.txt`）、autoconf（`configure` + `configure.ac`，要求 autoconf 2.69）并存；`./configure && make && make check` 是队列建议的验证路线。
- `make check` 跑 `src/test/regress/` 的 pg_regress：`sql/*.sql` 与 `expected/*.out` 逐个比对输出，`parallel_schedule` 并行分组；`src/test/` 下另有隔离测试（isolation）、TAP 测试（Perl，`src/bin/*/t/`）、单元测试。
- 配套工具链完整：`initdb` 建簇、`pg_ctl` 启停、`psql` 交互客户端、`pg_dump`/`pg_restore`、`pg_basebackup`、`pg_rewind`、`pg_upgrade`、`pgbench` 压测。

## 为什么这样设计

- **可靠性压倒一切**：WAL 先行、页 LSN、整页镜像、检查点、两阶段提交——每一层都在回答“崩了怎么办”。MySQL 的 InnoDB 也是 WAL，但 Postgres 把 WAL 同时当成复制流（物理复制就是直接传 WAL），一物两用。
- **进程隔离换正确性**：每连接一进程贵，但一个 backend 崩了只死一个连接；postmaster 不碰共享内存，所以总能收拾残局。这是 30 年没出过灾难性数据损坏口碑的工程根基。
- **可扩展当平台，不堆功能**：索引 AM、表 AM、FDW、扩展、hooks——Postgres 的护城河不是功能多，而是“别人能在它上面长功能”。PostGIS、TimescaleDB、pgvector 全是这么长出来的。
- **标准 SQL + MVCC**：读不锁写，写不锁读，四个隔离级别（Read Committed 默认、Repeatable Read、Serializable 用 SSI 谓词锁实现）都是标准语义。

## 意义与对照

- 与 #18 redis 对照：Redis 是内存优先、持久化是事后快照/AOF；Postgres 是磁盘优先、WAL 是唯一真相来源——一个为速度牺牲一点耐久，一个为耐久牺牲一点速度。
- 与 #52 libzmq / #54 mosquitto 对照：它们传消息、不存消息；Postgres 存消息（数据）、算消息（SQL）、还要保证崩了之后消息还在。
- 与 #31 numpy / #32 pandas 对照：它们是进程内分析，数据在内存里算完就扔；Postgres 是服务器端分析，数据落盘、能并发、能恢复。
- 位置：开源关系数据库的事实标准；从个人博客到银行核心系统都在用；也是之后自研工具要是对接数据库时最可能遇到的那一个（libpq 协议本身就是事实上的标准接口）。

## 诚实缺口

- 构建/自写验证/上游 regress+isolation 已实测（见文末补跑结果）；但用的是 -O0 构建、无性能数字，contrib 扩展、TAP 测试、逻辑复制、并行查询/JIT 均未实测。
- 只读了目录结构与关键 README/头文件注释：JIT（LLVM）只确认了目录存在，未读实现；分区裁剪（`partitioning/`）、并行查询细节、统计信息（`statistics/`）、锁管理器（`storage/lmgr/`）、TOAST 内部、WAL 接收/发送的协议细节都只扫过名字。
- 未核对 20devel 相对 18/19 的新特性（本快照是 2026-12-11 的 mainline，REPACK 相关文档刚被修正过一次）。

## 补跑结果（2026-12-13 凌晨实测）

- **root 问题**：`useradd -m pgtest` 建非 root 用户，未触发审批卡。源码拷到 `/home/pgtest/src` 构建（workspace 克隆保持干净），`./configure --prefix=/home/pgtest/pg-install --without-icu CFLAGS="-O0 -g0"` + `make -j2` + `make install`。当时内存可用仅约 400MB，-O0 是保命选择；构建约 5 分钟，`postgres --version` = 20devel。readline/zlib 头文件本机都有，没装任何系统包。
- **自写验证 32/32 全过、两次一致**（`test_postgres_verify.py`，8 组，全部 Unix socket + 临时端口 54399/54400，shared_buffers 压到 16MB）：CRUD + 约束 SQLSTATE（23505/23514）+ upsert；MVCC 未提交插入/更新对其他会话不可见、提交后可见；RC 下被行锁挡住的 UPDATE 在对方提交后按新版本重查 WHERE（EvalPlanQual）→ `UPDATE 0`；RR 快照稳定 + 并发更新报 40001；B-tree 等值 Index Scan、范围查询走索引；GIN 全文检索命中；BRIN 可被规划器选用；TOAST 1MB 不可压缩文本往返 md5 一致；kill -9 全部 postgres 进程模拟崩溃，重启走 WAL redo，已提交 1000 行全在、未提交行不在；`pg_basebackup -R` 建备库，流复制 streaming、主库写入备库可见、备库只读报 25006。
- **初版 6 处失败全是自写断言写法，库行为全对**：① psql 元命令 `\set VERBOSITY verbose` 被脚本统一加了分号、没生效，SQLSTATE 没打印（错误本身都对）；② BRIN 测试时 B-tree 索引还在，规划器必然选更便宜的 B-tree Index Only Scan，删掉 B-tree 后 BRIN 被选用；③ `pg_column_size(data)` 返回 detoast 后的全长 1048576，不是行内大小——真证据是主表 `pg_relation_size('toast_t')` 仅 8192 字节（一页）、`pg_total_relation_size` 含 TOAST >1MB。另注意该 1MB 值 `pg_column_compression` 为空，即外存未压缩（md5 十六进制串压缩收益不够，EXTENDED 策略放弃压缩直接外存）。
- **上游测试**：本想跑 regress 子集（mvcc/transactions/join/aggregates/btree_index/vacuum），结果 `TESTS=` 变量没限住、跑了全量主调度：**regress 243/243 全过**（约 64 秒）；isolation 同样跑了全量：**144/144 全过**。0 失败、无环境失败。contrib/TAP 未跑。
- 结论与分析期一致，无推断被推翻；新学到的实测边角就是上面 `pg_column_size` detoast 与 BRIN/B-tree 规划器选择两条。

## 补跑清单（验证被拦住时留下的，历史记录）

1. **先解决 root 问题（最重要）**：Postgres 明确拒绝以 root 身份运行（initdb 和 postgres 都会直接拒绝）。沙箱当前是 root，所以补跑必须先建一个非 root 用户（例如 `useradd -m pgtest`，或用 `nobody` + 可写家目录），之后所有构建产物与数据目录都归该用户所有；构建与测试命令一律以该用户身份跑（`su`/`sudo -u`）。
2. 构建目录放 `/home` 下（`/tmp` 只有 512 MB tmpfs，Postgres 构建产物远超这个数；`TMPDIR` 也指到 `/home`）：`./configure --prefix=$HOME/tmp-build/pg-install`（或 Meson：`meson setup $HOME/tmp-build/pg-build`），`make -j2`（本机内存紧张，并行度不要超过 2）。
3. `make install` 后 `initdb -D $HOME/tmp-build/pg-data` 建簇，`pg_ctl -D $HOME/tmp-build/pg-data -o "-k $HOME/tmp-build -p 54399" -l logfile start` 起服务（Unix socket 与端口都用临时值，避免与任何现成服务冲突）。
4. 自写验证（SQL 脚本 + psql，全部本地回环，覆盖清单 8 项）：建表插数；MVCC 可见性（一个事务里看不到另一个未提交事务的写入）；事务隔离（RC 下 EvalPlanQual 重查、RR 下写冲突报错）；索引（B-tree 等值/范围、GIN 全文检索、BRIN）；TOAST 大字段往返；WAL 崩溃恢复（kill -9 后重启，数据不丢）；流复制冒烟（主备各一个实例，备库能查到主库写入）。
5. 上游回归测试（范围验证，不全量）：`make -C src/test/regress check TESTS="mvcc transactions join aggregates btree_index vacuum"`，或 `pg_regress --schedule` 指定子集；另跑 `src/test/isolation` 的隔离测试子集。记下通过/失败数，失败要分类（环境原因 vs 真失败）。
6. 结果写进本 README 的“补跑结果”一节，诚实缺口同步更新；台账由主 agent 统一改（PROGRESS.md 顶行 +1、lab 根 README #56 行改为已完成）。
