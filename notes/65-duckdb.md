# #65 duckdb/duckdb —— 已完成（2026-12-12 补跑计入，进度 95/100）

- **状态**：分析 + 实测全部完成，**已计入完成数**（21 个补跑的第十六个，重量档第二个；2026-12-12 11:09 CST 统一批准 21 个都跑）。
- **版本**：v2.1.0-dev1（shell 自报 `v2.1.0-dev1 (Development Version) c6715210e0`），commit `c6715210e093fd065360017c63d88cff93439a52`，MIT，Star 43,975。
- **规模（只读统计）**：`src/` 下 1,747 个 `.cpp`；`test/` 下 7,173 个 sqllogictest `.test` 文件 + 947 个 `.test_slow`；公开 C API 头 `src/include/duckdb.h` 共 10,411 行；测试运行器 `--list-tests` 共列出 10,762 个测试。
- **实验记录**：`65-duckdb/test_duckdb_verify.sql`（自写 SQL 验证 32 项）、`65-duckdb/test_duckdb_verify.cpp`（自写 C++ API 验证 21 项）、`65-duckdb/test_duckdb_kill9.py`（kill -9 WAL 重放检查，补跑时新增）、`65-duckdb/test_duckdb_mvcc.cpp`（多连接 MVCC 41 项，2026-12-13 缺口补测，链接已有构建的 `libduckdb.so`）；克隆在 `duckdb/`（未改动）；构建目录 `~/tmp-build/duckdb-build`。

## 理解总结：它是什么

DuckDB 是一个**嵌入式分析型数据库（OLAP）**：没有服务器、没有守护进程，数据库就是一个文件（或一段内存），SQL 引擎以库的形式嵌进宿主进程。定位上它是“分析方向的 SQLite”——和 #13 SQLite 同样单文件、零部署、无服务器，但存储与执行完全按分析查询优化：列式存储、向量化执行、并行聚合连接。

一句话商业逻辑：数据分析最常见的形态不是“搭一个数据库服务”，而是“手头有一堆 CSV/Parquet 文件，想立刻用 SQL 算点东西”——DuckDB 把这个场景做成一个 `pip install duckdb` 就能用的进程内引擎，查询 Parquet/CSV 可以不落库直接读，分析结果可以再写回 Parquet。它吃掉的是原来要起 Spark、搭数仓、或把数据倒进 pandas 才能做的那部分活。

## 核心货币：DataChunk 与 Vector

执行引擎的中间表示是 `DataChunk`（`src/include/duckdb/common/types/data_chunk.hpp`）：一组等长的 `Vector`，每批固定 **`STANDARD_VECTOR_SIZE = 2048` 行**（`src/include/duckdb/common/vector_size.hpp`，`DEFAULT_STANDARD_VECTOR_SIZE 2048U`，且要求是 2 的幂）。2048 这个数是刻意选的：够大可以摊薄函数调用开销、喂饱 SIMD，够小可以常驻 L1/L2 缓存。

`Vector` 本身是“类型 + 数据 + 有效性掩码（validity mask）”的三件套；算子之间传 DataChunk 时经常只换一个 selection vector（选择向量）而不拷贝数据——比如 Filter 算子只是在原数据上挂一个“第 3、7、9 行通过”的索引，零拷贝。这是它快的第一个来源：**批处理 + 延迟物化**。

## 查询管线：五段式

`src/` 的顶层目录就是管线本身：

1. **Parser**（`src/parser/`）：SQL 文本 → 解析树。DuckDB 用的是 PostgreSQL 语法的解析器（SQL 方言兼容 Postgres 是刻意选择：生态最大、用户迁移成本最低）。
2. **Binder**（`src/planner/` 内 binder 部分）：名字解析、类型推导、把“表名/列名”绑到 catalog 里的真实对象；`src/catalog/` 管表、视图、schema、函数注册。
3. **Planner**：生成逻辑计划（LogicalOperator 树）。
4. **Optimizer**（`src/optimizer/`，规则数量惊人）：filter pushdown/pullup、filter combiner、constant propagation、CSE（公共子表达式消除）、aggregate rewrite/reuse、CTE inlining、join filter pushdown、compressed materialization（压缩物化：中间结果保持压缩形态传给下游）、deliminator（去相关化）、statistics propagation（用统计信息剪枝）、build/probe side optimizer。优化器是规则重写式的：逻辑计划树被一轮轮规则改写，直到不动点。
5. **PhysicalPlanGenerator + PipelineExecutor**（`src/execution/`、`src/parallel/`）：逻辑计划 → 物理算子 → 流水线。执行是 **morsel 驱动的并行**：数据被切成小块（morsel），TaskScheduler 把任务分给线程池；`PipelineExecutor` 按流水线推进，算子之间用 DataChunk 交接。物理算子在 `src/execution/operator/`：scan、filter、projection、hash join（`join_hashtable.cpp`，含 perfect hash join）、aggregate、order、set、persistent（写盘）等。

为什么是这个架构：分析查询的特点是“扫大量数据、算少量结果”，瓶颈在内存带宽和 CPU 流水线；向量化批处理 + 列式存储 + 并行分片，三者合起来就是把“每次处理一行”的开销摊到 2048 行上，再把工作分到所有核上。

## 存储：单文件、列式、WAL + checkpoint

`src/storage/` 是第二大块，关键数字与机制：

- **块大小 256 KiB**（`DEFAULT_BLOCK_ALLOC_SIZE 262144`，`storage_info.hpp`）；**行组 122,880 行**（`DEFAULT_ROW_GROUP_SIZE 122880`）：表按行组切分，每个行组内按列存成若干列段（column segment），每个列段独立压缩。
- **压缩编码**（`src/storage/compression/`）：ALP/ALPRD（浮点专用，ALP 是 DuckDB 论文里那套）、bitpacking（位打包）、Chimp（浮点时间序列）、dictionary + FSST（字典+快速字符串压缩）、RLE、Patas、Roaring（位图）、zstd，以及不压缩。编码按列的数据特征自动选；统计信息（min/max、zonemap）存在段元数据里，查询时先剪枝、再解压。
- **持久化**：`SingleFileBlockManager` 管文件内的块分配；`BufferManager`（`standard_buffer_manager.cpp`）管内存中的页缓存与淘汰；写路径是 **WAL + checkpoint**：写操作先记 WAL（`write_ahead_log.cpp`、`wal_replay.cpp`），定期 checkpoint 把 WAL 里的变更合并进主文件。崩溃后重放 WAL 恢复。
- **MVCC**：`DuckTransactionManager` + `UndoBuffer` + 版本链（`src/storage/table/chunk_info.hpp`：insert/delete/update info）。读事务看到的是快照，写事务的修改先记在 undo buffer 里。**更正（2026-12-13 多连接实测，见下文补测节）**：原稿写"同一时刻只允许一个写事务（单写者多读者）"不准确——进程内多连接可以并发写事务，冲突按行乐观检测；真正的"单写者"是进程级文件锁，第二个进程连只读打开都被拒。

## 扩展：核心小、可插拔

`extension/` 下默认静态链接进核心的只有 **core_functions、parquet、json、icu**（`extension/extension_config.cmake` 的 `duckdb_extension_load`）；其余如 autocomplete、delta、tpch、tpcds、demo_capi 按需加载。扩展机制（`INSTALL`/`LOAD`，`src/main/extension/`）让核心保持小而稳定，重功能（HTTP/S3 读取、空间、全文检索等）以扩展形式存在——这是它能“一个二进制到处跑”又不臃肿的原因。注意：需要联网下载的扩展（httpfs 等）在这个沙箱里装不了，补跑时不要指望。

## API 表面

- **C++ API**（`src/include/duckdb.hpp` 及 `src/include/duckdb/main/`）：`DuckDB db(nullptr)` 开内存库 / `DuckDB db("file.db")` 开文件库；`Connection con(db)`；`con.Query(sql)` 返回 `QueryResult`（`HasError()`/`GetError()`/`RowCount()`/`Fetch()` 取 DataChunk）；`con.Prepare(sql)` + `PreparedStatement::Execute(args...)` 做参数化；`Appender` + `AppendRow(...)` 做批量写；`ClientContext::Query` 是底层入口。
- **C API**（`src/include/duckdb.h`，10,411 行）：`duckdb_open`/`duckdb_connect`/`duckdb_query` 等，Python/R 等语言绑定都走这层。
- **Shell**（`tools/shell/`，基于 linenoise）：`duckdb` 命令行就是 `BUILD_SHELL` 编出来的可执行文件，交互查询 + `.mode`/`.read` 等点命令。
- **测试**：`test/` 下分 api、appender、arrow、binder、catalog、common、optimizer、parquet、persistence、planner 等目录；SQL 语义测试是 sqllogictest（`.test` 文件，7,173 个）；C++ 侧由 `test/CMakeLists.txt` 的 `duckdb_add_test_bundle` 编成 `unittest` 二进制；`BUILD_UNITTESTS` 选项控制是否构建测试。

## 对照

- **vs #13 SQLite**：同构（嵌入式、单文件、无服务器），不同工：SQLite 是行式 OLTP（一次一行、事务小而频繁），DuckDB 是列式 OLAP（一次 2048 行、扫描聚合）。选哪个取决于查询形态，不是“谁更好”。
- **vs #31 numpy / pandas**：numpy/pandas 是内存里的数组/DataFrame，数据要先全量读进内存；DuckDB 是“可落盘、可并行、可 SQL”的 DataFrame 引擎，数据可以比内存大，查询可以下推到存储层（只读需要的列、只解压命中的行组）。
- **vs #57 valkey**：valkey 是内存 KV/数据结构服务器（快、易失、需运维），DuckDB 是进程内持久分析引擎（慢一点、数据在文件里、零运维）。一个管在线状态，一个管离线分析。
- **vs #18 redis 的持久化**：redis 靠 RDB 快照 + AOF 重放；DuckDB 靠 checkpoint + WAL 重放——同一思想在两种存储模型里的实现。

## 补跑实测（2026-12-12）

### 构建：三个坑

1. **绝不 amalgamation**：按清单 CMake 直接构建（`DISABLE_UNITY=ON`、`BUILD_SHELL=ON`、`BUILD_UNITTESTS=ON`、lld 链接器），构建目录放 `/home` 下。1.5 CPU 配额下 -O3 约 24 个目标/分钟，全量构建预计 2 小时以上。
2. **-O3 追加陷阱**：DuckDB 的 CMakeLists 把 `-O3` 追加在 `CMAKE_CXX_FLAGS_RELEASE` **之后**，传 `-DCMAKE_CXX_FLAGS_RELEASE=-O1` 也会被覆盖。只能用编译器包装脚本（剥掉所有 `-O*`、追加 `-O0`）强制 -O0。正确性验证不受影响，但**性能数字一律不测**（-O0 构建测性能没有意义）。-O0 后约 40–60 个目标/分钟，总构建约 1 小时 45 分（含多次重启调整并行度 -j1→-j2→-j3）。
3. **上游 bug（unity 掩盖的漏 include）**：`src/main/capi/v2/capi_v2_virtual_file_system.cpp` 只 include 了 `duckdb/logging/file_system_logger.hpp`，没 include `logger.hpp`/`log_type.hpp`，`DUCKDB_LOG` 与 `FileSystemLogType` 未声明——unity 构建把多个 .cpp 拼进一个翻译单元、别的 include 顺手补齐了，`DISABLE_UNITY=ON` 才暴露。绕过办法：g++ 包装脚本只对这一个文件 force-include 两个头，克隆一字未改。只记录，未提 issue。
4. **测试扩展符号解析**：这一版没有 `unittest` 二进制，测试运行器是 Python 包装 `build/test/run`，驱动 shell + `test.duckdb_extension` 等可加载扩展。静态链接的 shell 默认丢弃未引用符号，扩展加载时找不到 `duckdb_adbc::InitializeADBCError` 等符号；解法是 `cmake -DEXPORT_DYNAMIC_SYMBOLS=ON` 后手工用 `-Wl,--whole-archive libduckdb_static.a` + `-rdynamic` 重链 shell（282MB）。

### 自写验证结果

- **SQL 32/32 两遍全过**（`duckdb :memory: < test_duckdb_verify.sql`）。分析期写的两处测试 bug 实测暴露并已修正：`agg_group` 的 HAVING 期望值写错（a 组和 30、b 组和 120，原文写成 s=60）；`explain_runs` 原写法把 EXPLAIN 当子查询，2.1 版直接报 Parser Error，改成独立 EXPLAIN + 断言 `explain_output` 设置——实测 EXPLAIN 输出确认 filter pushdown 真的发生（谓词 `x > 10` 下推到 Seq Scan 的 `Filters:` 行）。
- **C++ 21/21 两遍全过**。静态链接配方是关键：必须把构建生成的 `duckdb_static_extension_loader.c` 和克隆里的 `extension/loader/static_extension_autoregister.cpp` 编进程序，扩展归档（core_functions/parquet/json/icu/httplib 等）排在 `libduckdb_static.a` 之前，再加 `libduckdb_cpp_api.a`、utf8proc、zstd 与 `--start-group/--end-group`；少了 loader，core_functions 不注册、`version()` 直接报错。
- **文件库持久化**：建库+checkpoint、重开计数 2、插入、再重开计数 3（`hello,world,again`），全过。
- **kill -9 WAL 重放两遍全过**（`test_duckdb_kill9.py`）：插入 10,000 行、WAL 约 160KB、SIGKILL、重开核对 `10000|49995000|row-0|row-9999` 一字不差。

### 上游测试子集

`./test/run --workers 2 'test/sql/aggregate/aggregates/*' 'test/sql/join/*' 'test/sql/optimizer/*' 'test/sql/function/string/*' '[appender]'`（共 774 个，跑 1,618 秒）：**737 通过、3 失败、17 跳过（1 个部分跳过）、12 未跑**。3 个失败全是 `.test_slow` 的内存环境问题、非库 bug：`string_agg_fallible` 与 `test_translate_large` 的 worker 被 OOM killer 杀（信号 9），`approx_top_k_state_spilling` 超测试自设的 30.5MiB 内存上限（`could not allocate block of size 256.0 KiB`）。跳过含 `require tpch` 9 个、`require windows` 1 个、一个自述「分配 9GB、release 构建跑约 40 秒」的测试。12 未跑是被杀批次里的连带。

### 缺口补测：多连接 MVCC（2026-12-13，`test_duckdb_mvcc.cpp` 41/41）

复用已有 -O0 构建的 `libduckdb.so` 动态链接（`g++ -O0 -I../duckdb/src/include -L~/tmp-build/duckdb-build/src -lduckdb -Wl,-rpath,...`，比静态配方轻得多），文件库双连接 A/B 交错实测：

- **快照隔离**：A 事务内读 id1=100，B 自动提交改成 101 后 A 仍读 100，A 提交后才读到 101。
- **未提交不可见**：A 改 id2=201 未提交时 B 读 200；A 回滚后双方都是 200。A 删 id3 未提交时 B 仍能看到该行。
- **同行写-写冲突在写时报错**：A 改 id1 未提交，B 改同一行立刻 `TransactionContext Error: Conflict on update!`；删-改冲突同理。A 提交后 id1=111，先写者胜。
- **不同行并发写双双提交**：A 改 id1、B 改 id2，两个写事务同时开着、先后提交全成功（112/202）——**推翻原稿"同一时刻只允许一个写事务"的说法**，进程内是行级乐观并发，不是单写者。
- **PK 冲突在提交时才爆**：A 事务内插入 id=3 未提交，B 自动提交插入同 PK 先成功，A 提交时 `Failed to commit: PRIMARY KEY or UNIQUE constraint violation: duplicate key "3"`，最终只剩 B 的行。注意与同行 update 冲突的时机不同：update 冲突写时报、唯一键冲突提交时报。
- **只读事务**：`BEGIN TRANSACTION READ ONLY` 内写被拒（`transaction is launched in read-only mode`）。
- **并发冒烟**：4 读线程各一连接 ×200 次聚合 + 1 写线程 50 次更新，零错误；最终 id2=252（202+50）账对得上。
- **多进程是另一回事**：一个 shell 进程占着文件库时，第二个进程读写打开和 `-readonly` 打开都被文件锁拒绝（`Could not set lock on file ... Conflicting lock is held in ... (PID ...)`，退出码 1）；占用进程退出后恢复正常。所以"单写者"只在进程粒度成立，进程内多连接 MVCC 是真并发。

## 诚实缺口

- **-O0 构建，没有性能数字**：TPC-H/TPC-DS 没跑，向量化与并行加速比未实测；要测性能须 -O3 重构建（约 2 小时起），本次不做。
- 上游只跑了 774/10,762 的精选子集；`[api]` 868 个 C++ 测试没跑（appender 34 个跑了，自写 C++ 21 项覆盖了主要 API 面）。
- ~~没测多连接 MVCC~~ 已补（2026-12-13）：双连接快照/同行冲突/不同行双写/PK 提交时冲突/删-改冲突/只读事务/并发冒烟 41/41，多进程文件锁另测；kill -9 仍只测了单连接 WAL 重放。
- 没测扩展动态加载与联网扩展（httpfs、postgres 扫描器等，沙箱无外网）。
- EXPLAIN 只核对了 filter pushdown 一项计划形状，其余优化器改写未逐条核对。
