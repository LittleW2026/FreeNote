# #13 sqlite/sqlite —— 世界上部署最广的数据库

- 仓库：https://github.com/sqlite/sqlite（GitHub 镜像，规范仓库是 Fossil：https://sqlite.org/src）
- 版本：**3.56.0**，SOURCE_ID `2026-12-10 21:04:41 7b05dbcbf2dfb5de02c7584b9b1f2946c6ec5641f0d01a0c3028ba0b50849378`
- Git 镜像 commit：`453b6df`（`--depth 1` 克隆）
- Star：**11,355**（队列核实数，2026-12-11）
- 许可证：**公有领域**（SQLite 官方声明；GitHub API 未识别）
- 语言：C（C89/C99 兼容，不用 C++、不用异常、不用变长数组）
- 完成日期：2026-12-11

## 一句话收获

一个 SQL 引擎就是一台寄存器虚拟机（VDBE，约 194 条操作码）+ 一棵 B 树 + 一个带
回滚日志/WAL 的页缓存；接口三十年不变的秘诀是“公共结构只暴露调用方必须填的字
段，内部状态藏在不透明指针后”——和 #12 zlib 的 `z_stream` 是同一套手艺。

## 构建（实测）

```bash
apt install tcl tcl-dev        # 本机原先没有 tclsh；上游完整测试需要它
./configure --dev              # autosetup，不是 GNU Autoconf；debug 构建
make sqlite3                   # CLI，3.56.0，sqlite3.c amalgamation 276,900 行 / 9.8 MB
make testfixture               # TCL 测试运行器
```

构建产物（`sqlite/` 克隆目录内）：`sqlite3`（CLI）、`testfixture`、`sqlite3.c`
（amalgamation，`tool/mksqlite3c.tcl` 生成）、`sqlite3.h`（14,527 行）、
`libsqlite3.a`。`src/` + `ext/` 共 149 个 `.c/.h`，约 225,886 行。

## 测试结果

### 上游测试

| 套件 | 结果 |
|---|---|
| `testfixture test/main.test` | **0 errors / 95 tests** |
| CLI 跑 `test/fkey08.sql` | **37 tests, 0 errors** |
| CLI 跑 `test/dump.sql` | **1 test, 0 errors**（脚本里有一行无关的 `.mode` 提示，不影响结果） |
| `test/testrunner.tcl`（veryquick，1,336 个测试文件） | **2 errors / 415,932 tests，8 分 03 秒**；唯一失败文件是 `test/oserror.test`（见下） |

veryquick 全套件跑完：**415,932 个测试里只错 2 个**，都在 `test/oserror.test`
（`oserror-1.4.1` / `oserror-1.4.2`）。原因已查清，是本机环境问题不是库的 bug：
这两个用例假定 `/root/test.db` 打不开（预期 `unable to open database file`），
但本机以 root 身份运行，root 绕过目录权限位，打开成功了（`rc=0`）。
其余 1,335 个测试文件全部通过。

注意：必须用 `./testfixture` 直接跑 testrunner；用 `tclsh test/testrunner.tcl`
会走到“Failed to find tcl package sqlite3. Restarting with ./testfixture..”
然后静默退出（重启的 exec 没接上），这是本机上踩到的坑。

### 自写验证：85 项检查，0 失败

`test_sqlite_verify.c`（`make run` 重跑已验证），用公共 C API 覆盖：

- CRUD + 预处理语句 + bind/reset 复用；`last_insert_rowid`
- 事务：`BEGIN/COMMIT`、`ROLLBACK`、`SAVEPOINT … ROLLBACK TO`
- 类型亲和性：REAL 列存 `'12.5'`→real、`'abc'`→text、整数 7→real（见下）
- 约束：UNIQUE / NOT NULL / CHECK / FOREIGN KEY（`PRAGMA foreign_keys=ON`）
- 索引 + `EXPLAIN QUERY PLAN`（确认走了 `idx_reading_ts`）
- 触发器、视图、UPSERT（`ON CONFLICT DO UPDATE`）
- 窗口函数、JSON1（`json_extract`/`json_object`）、FTS5 全文检索
- `ATTACH` 跨库、`PRAGMA user_version/page_size/page_count`
- WAL 模式 + `wal_checkpoint(TRUNCATE)`、备份 API（`sqlite3_backup_*`，备份文件行数与原库一致）
- 错误处理：坏 SQL → `SQLITE_ERROR`，`sqlite3_errmsg` 非空
- 文件格式：100 字节文件头逐字段核对（见下）
- 损坏检测：翻转 sensor 根页 cell 指针数组的一个字节，
  `integrity_check` 报 `Tree 2 page 2 cell 1: Offset 61665 out of range 3968..4092`

### 写测试时踩过的坑（都是我自己的错，查源码后纠正）

1. **`sqlite3_exec` 只返回主错误码**：约束违反一律是 `SQLITE_CONSTRAINT`（19），
   具体是哪种约束（UNIQUE / NOT NULL / CHECK / FK）要看
   `sqlite3_extended_errcode()`（如 `SQLITE_CONSTRAINT_UNIQUE`）。
2. **REAL 亲和性会把整数转成浮点**：`7` 存进 REAL 列变成 `7.0`，`typeof` 是
   `real`。这是 REAL 与 NUMERIC 亲和性的唯一区别（NUMERIC 会保留整数）。
3. **CHECK 与类型序的交互**：`'abc'` 存进带 `CHECK(val BETWEEN -100 AND 100)`
   的列会失败，因为 SQLite 类型序里 TEXT 大于任何数字——不是亲和性没生效。
4. **`EXPLAIN QUERY PLAN` 的列**：返回 `(selectid, order, from, detail)`，
   计划文本在第 3 列，不是第 0 列。
5. **损坏测试的字节要选对地方**：第一次翻转文件偏移 5000（页内空闲区），
   `integrity_check` 仍报 `ok`；改翻 sensor 根页（第 2 页）cell 指针数组的
   第 2 个指针高字节（偏移 4106）后才被抓到。

## 核心理解

### 流水线：SQL 文本 → 字节码 → B 树 → 页缓存 → VFS

```
SQL 文本 → tokenizer (tokenize.c, sqlite3GetToken)
        → parser (parse.y, Lemon 生成器) → Parse 树
        → 代码生成器 (build.c / select.c / insert.c / update.c / delete.c / expr.c)
        → 优化器 (where*.c)
        → VDBE (vdbe.c, sqlite3VdbeExec) → B-Tree (btree.c)
        → Pager (pager.c) → WAL (wal.c) → VFS (os_unix.c / os_win.c)
```

实测一条 `SELECT * FROM t WHERE b='x'`（有索引 `ib`）的字节码：

```
Init → Transaction → OpenRead(ib) → SeekGE → IdxGT → IdxRowid
     → Column → ResultRow → Next → Halt
```

- **VDBE 是寄存器机**：约 194 条操作码（`opcodes.h`：`OP_Explain` 是 192 号），
  一个 `Op` 是 `{opcode, p1, p2, p3, p4, p5}`；`sqlite3VdbeExec()` 是
  `switch` 大循环，`aMem[]` 是寄存器数组。每个 `Mem` 单元格可同时缓存
  多种表示（int / real / text / blob），由 `flags`（`MEM_Null/MEM_Int/
  MEM_Str/MEM_Dyn…`）标记——和 #3 printf 的“先攒后写”一样，都是把“表示”
  与“值”分开。
- **解析器是 Lemon**：`parse.y` 是语法描述，`parse.c` 是生成的；改语法只改
  `parse.y`。`sqlite3RunParser` 循环 `sqlite3GetToken` 喂给 Lemon。
- **优化器（where.c）**：负责选索引、定连接顺序、定是否用临时 B 树排序；
  `EXPLAIN QUERY PLAN` 的 `SEARCH … USING COVERING INDEX` 就是它的输出。
  `OP_Sorter` / `vdbesort.c` 是多线程外排序，数据超内存时也能跑。

### 文件格式（`btreeInt.h` 头部注释 + 实测核对）

- 文件分页，页大小 512–65536 的 2 的幂（默认 4096）；页分 B 树页 / 空闲链表页 /
  溢出页 / 指针映射页。
- 第 1 页前 100 字节是文件头：`"SQLite format 3\0"`（16 字节）、页大小（2 字节
  大端）、读写版本号、页尾保留字节、最大/最小嵌入负载分数（64/32/32）、
  文件修改计数器、数据库页数、空闲链表、15 个 4 字节元值（schema cookie、
  编码 1=UTF-8、user_version、application-id…）、`SQLITE_VERSION_NUMBER`。
  自写测试逐字段核对过：magic、页大小 4096、编码 1、user_version 12345。
- B 树页结构：页头（叶 8 字节 / 内节点 12 字节：标志、首空闲块、cell 数、
  cell 内容区起始、碎片字节数、右孩子）+ cell 指针数组（每 cell 2 字节，
  有序、向下长）+ 未分配空间 + cell 内容区（从页尾向上长，内有空闲块链表）。
  页标志：1=intkey、2=zerodata、4=leafdata、8=leaf。
- **记录格式**：表记录 = 头部（各列 serial type 的 varint 序列）+ 数据区；
  serial type：0=NULL、1–6=1/2/3/4/6/8 字节有符号整数、7=IEEE 浮点、
  8/9=常量 0/1、≥12=blob（`(N-12)/2` 字节）、≥13=text（`(N-13)/2` 字节）。
  varint 是 1–9 字节，每字节低 7 位有效，最高位在前，第 9 字节用满 8 位。
- 大负载超页内上限（默认 64%）时溢出到溢出页链表；cell 指针有序、cell
  内容无序——和“指针数组 + 内容区”分离的设计一样，都是为插入/删除省搬运。

### 持久化：Pager + 日志（`pager.c` 头部注释）

- Pager 是页缓存子系统：原子提交与回滚靠**与数据库文件分离的日志文件**，
  并用文件锁防多进程同时写 / 读写冲突。
- 回滚日志模式的不变量：数据库页**只有**在“原内容已写入日志并同步”、
  “该页是事务开始时的空闲链表叶页”或“页号大于事务开始时最大页”三者之一
  成立时才可被覆盖。
- 日志模式（`pager.h`）：DELETE（提交删日志）、PERSIST（清日志头）、
  OFF（无日志）、TRUNCATE、MEMORY、**WAL**。
- **WAL**（`wal.c`）：32 字节头（魔数 `0x377f0682/83`、格式版本、页大小、
  checkpoint 序列号、salt-1/salt-2、校验和）+ 帧（24 字节帧头：页号、提交
  时的数据库页数、salt、校验和 + 一页数据）。事务提交 = 写下带提交标记的帧；
  checkpoint 把 WAL 内容搬回数据库文件；salt 与校验和用于区分本轮 checkpoint
  的有效帧与上一轮残留。实测：切 WAL、插行、`wal_checkpoint(TRUNCATE)` 后
  数据仍在。
- 内存管理：核心用 `sqlite3Malloc()` 家族，不直接 `malloc()`；有 lookaside
  分配器（小块快速路径）和 `mem5.c`（`SQLITE_CONFIG_MEMSYS5` 用的定长块
  分配器）；每个分配都可能失败，必须处理，`db->mallocFailed` 做延迟检查。

### Amalgamation：大库也能单文件交付

`tool/mksqlite3c.tcl` 把 `src/` + `ext/` 拼成一个 `sqlite3.c`（276,900 行、
9.8 MB）+ `sqlite3.h`。这是 #5 stb 单头文件模式的“重型版”：分发零摩擦，
代价是生成文件不可手改（`sqlite3.h`、`parse.c`、`opcodes.h`、`pragma.h`、
`shell.c` 都有各自的生成器，见 AGENTS.md 的表）。`src/shell.c.in` 是 CLI
的源头，`tool/mkshellc.tcl` 再拼入其他代码。

### 扩展：不在核心 amalgamation 里

- `ext/fts5/` 全文检索 5（实测 `MATCH 'fast'` 命中 2 行）、`ext/rtree/`
  R 树、`ext/session/` 变更集、`ext/recover/` 文件恢复、`ext/misc/` 工具扩展。
- JSON1 是核心函数（`json.c`），实测 `json_extract`/`json_object` 正常。

### 100% 测试覆盖率的传说

SQLite 官方称其测试套件（TH3，TCL 驱动）达到 100% 分支覆盖（MC/DC）。
本仓库 `test/` 有 **1,212 个 `.test` 文件 + 26 个 `.sql` 文件**；我跑的是
其中由 testrunner 选出的 veryquick 子集。100% 这个数字本身是官方说法，
我没有独立复核——但光是“每个分支条件都要能取真和取假”（AGENTS.md 要求新
代码用 `ALWAYS()/NEVER()` 标注已知恒真/恒假的条件，用 `testcase()` 标记边
界值）这条规矩，就解释了为什么它的测试能写到这个量级。

## 对 F103 的价值

- **直接上 F103 不现实**：amalgamation 9.8 MB 源码、要 `malloc`、要线程/文件
  锁、要 WAL——单片机装不下。但宿主机工具链（配置管理、日志落盘、测试数据）
  可以直接用它。
- **能偷走的设计**：
  - 记录格式：varint + serial type 的自描述编码，适合串口协议 / Flash
    存储（比 JSON 省空间，比定长结构灵活）。
  - 页缓存 + 日志的原子提交模型：F103 的 Flash 参数区“先写日志再覆盖”
    就是 pager 不变量的缩小版。
  - VDBE 寄存器机：以后自研开源项目如果要做“小脚本/小规则引擎”，
    `Op{p1,p2,p3,p4,p5}` + `Mem` 寄存器数组是最省事的骨架。
  - “公共结构只暴露必须字段，内部状态藏指针后”的接口手艺（和 #12 zlib
    的 `z_stream` 同源）。
  - 测试规矩：每个分支都要能取真和取假，`ALWAYS()/NEVER()` 标注恒真/恒假
    的条件——F103 外设契约测试可以直接照搬。

## 诚实缺口

- veryquick 全套件仍在跑，结果待补；`make test`（devtest）完整版没跑。
- `infback` 式冷门路径：`ext/session`、`ext/recover`、`ext/rtree` 只读了
  目录结构，没做实验；`VACUUM`、增量 vacuum、在线备份的并发场景没测。
- 没跑 valgrind/ASan；没测多线程并发写（只在单连接上验证）。
- `sqlite3d`（debug 版 CLI）没单独用；`make sqlite3.c` 的 amalgamation
  生成过程只读了头部注释，没逐行读 `mksqlite3c.tcl`。
- 100% 分支覆盖是官方说法，未独立复核。

## 记录位置

- 实验记录与理解总结：本文件
- 自写验证 + Makefile：[test_sqlite_verify.c](sandbox://github-lab/13-sqlite/test_sqlite_verify.c)、[Makefile](sandbox://github-lab/13-sqlite/Makefile)（`make run`：85/85）
- 克隆：`github-lab/sqlite/`（`--depth 1`，commit `453b6df`）
- 台账：`github-lab/PROGRESS.md`（已更新为 10/100，下一个 #14 libuv/libuv）
