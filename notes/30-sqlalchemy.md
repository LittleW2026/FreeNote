# #30 sqlalchemy/sqlalchemy —— Python SQL 工具包与 ORM

- **版本**：2.1.11（main 分支，commit `c3c8a1f`），MIT，Star 12,343
- **语言**：Python 3.12（核心约 15.3 万行，`lib/sqlalchemy/`；另有可选 Cython 扩展，本次可编辑安装时已编译出 8 个 `.so`）
- **日期**：2026-12-11
- **记录**：`30-sqlalchemy/test_sqlalchemy_verify.py`（自写验证，53/53）
- **克隆**：`github-lab/sqlalchemy/`（`--depth 1`）
- **venv**：`github-lab/30-sqlalchemy/.venv`（可编辑安装 + pytest 9.2.0）

## 测试结果（全部实测，全过）

**自写验证：53 项，0 失败**（`test_sqlalchemy_verify.py`，本地 SQLite，零联网），分四组：

- **Core（约 22 项）**：DDL 建表、insert/select/update/delete、表达式（`and_`/`like`/`in_`/`between`）、join、聚合 + `group by`/`having`、标量子查询、CTE、`case`、`text()`、编译后 SQL 字符串（默认方言 `:name_1` 占位符、SQLite 方言 `?` 占位符）、`insert().returning()` 取主键、结果形态（`mappings()`/`first()`/`one()` 抛 `NoResultFound`）。
- **Engine（约 9 项）**：显式事务 rollback 丢弃、SAVEPOINT 提交/只回滚内层、连接池 checkout/checkin 事件、唯一约束冲突后连接仍可用、跨方言编译（同一条 select 在 PostgreSQL 方言下渲染 `%()` 占位符）。
- **ORM（约 17 项）**：DeclarativeBase + `Mapped`/`mapped_column` 声明、flush 时主键回填、级联插入、`back_populates` 双向、`delete-orphan`、多对多（secondary 表）、`joinedload`/`selectinload` 预加载、关系 join 查询、`expire`/`refresh`、rollback 恢复、批量 insert/update、`session.delete` 级联。
- **类型（约 5 项）**：自定义 `TypeDecorator`（写时转大写、读时转小写）、JSON 嵌套往返、Enum。

**上游测试（精选子集）：1,529 passed，96 skipped，0 failed**

| 子集 | 结果 |
| --- | --- |
| `test/engine/test_execute.py` + `test_transaction.py` + `test_pool.py` | 390 passed，70 skipped |
| `test/orm/test_unitofwork.py` + `test/orm/test_session.py` | 313 passed，16 skipped |
| `test/sql/test_compiler.py` + `test_select.py` + `test_insert.py` + `test_update.py` + `test_delete.py` | 826 passed，10 skipped |

跳过全是“该数据库/方言不支持该特性”（如 SQLite 不支持两阶段提交、多表 UPDATE），不是失败。完整套件（`test/` 全量，数万用例）未跑，只跑了与学习目标相关的子集。

## 核心理解

**一句话：SQLAlchemy 不是“一个 ORM”，而是三层可独立使用的栈——Core 表达式语言（把 SQL 写成可组合的 Python 对象树）→ 编译器（访问者模式把对象树翻译成各方言 SQL）→ Engine/Connection（DBAPI 抽象 + 连接池 + 事务）；ORM 只是架在这三层之上的第四层（Mapper + Session + Unit of Work），而且 Core 完全可以脱离 ORM 单独用。**

### 1. Core：SQL 是对象树，不是字符串

- 一切 SQL 构件都是 `ClauseElement`（`sql/elements.py`，6,148 行）：
  `ColumnElement`（列/表达式）→ `BinaryExpression`（`a == 1` 生成 `=` 表达式对象，不是立即求值）、`BindParameter`（占位符）、`Select`/`Insert`/`Update`/`Delete`（`sql/selectable.py` 7,737 行、`sql/dml.py`）。
- 运算符重载是关键：`users.c.name == "ed"` 返回 `BinaryExpression`，`&`/`|`/`~` 拼布尔表达式；`select()` 是 `Generative`（链式调用返回新对象），`where()` 等方法只改副本。
- 表达式树带**缓存键**（`cache_key`）：同一条语句编译一次后可复用编译结果，只换绑定参数——这是 SQLAlchemy 2.x 性能的重要来源。

### 2. 编译器：访问者模式 + 方言分层

- `Compiled.process(obj)` → `obj._compiler_dispatch(compiler)`，按 `__visit_name__` 分发到 `SQLCompiler.visit_*`（`sql/compiler.py` 8,635 行）：
  `visit_select` / `visit_insert` / `visit_update` / `visit_delete` / `visit_column` / `visit_binary` 等。
- 方言只覆盖差异：`SQLCompiler` 是通用实现，`SQLiteDialect` 等方言子类重写个别 `visit_*`；
  类型渲染另有一套 `TypeCompiler`；DDL 另有 `DDLCompiler`；标识符引用由 `IdentifierPreparer` 管。
- 占位符风格由方言定：默认方言 `:name_1`，SQLite 是 `?`，PostgreSQL 是 `%(name)s`——
  同一条表达式树可以在不同方言下编译，验证时实测过。

### 3. Engine：三层执行链

- `create_engine(url)` → `Engine`（`engine/base.py` 3,376 行）：只做配置与入口，不持连接。
- `Connection`：一次 DBAPI 连接的代理；`Connection.execute()` →
  `_execute_clauseelement()`（编译 + 参数处理）→ `_execute_context()` →
  `CursorResult`（`engine/cursor.py` 2,425 行，行缓冲与结果解析）。
- **事务**：`Connection.begin()` 返回 `Transaction`；`begin_nested()` 是 SAVEPOINT；
  关键实测：SELECT 也会 autobegin 一个事务——显式 `begin()` 之前必须先把自动开始的事务 commit/rollback 掉，
  否则报 `InvalidRequestError`。`flush()` 只把 SQL 写进当前事务，不提交；`rollback()` 会把已 flush 未 commit 的改动也撤销。
- **连接池**（`pool/impl.py`）：默认 `QueuePool`（`pool_size=5`，`max_overflow=10`）；
  内存 SQLite 例外，用 `SingletonThreadPool`（每线程一个连接）；
  另有 `NullPool`（不池化）、`StaticPool`（单连接复用）。checkout/checkin 有事件钩子，验证时实测触发。
- **方言与驱动**：`Dialect` 抽象（`engine/default.py`，`DefaultDialect`）+ 各数据库驱动
  （`dialects/sqlite/pysqlite.py` 的 `SQLiteDialect_pysqlite`，`create_connect_args` 把 URL 翻成 `sqlite3.connect` 参数）。

### 4. ORM：Mapper + Session + Unit of Work

- **声明**：`DeclarativeBase`（`orm/decl_api.py`）+ `Mapped`/`mapped_column` 注解；
  类创建时 `ModelMetaclass`（`decl_base.py`）收集字段、`registry` 建 `Mapper`；
  `Mapper._configure_properties` 把 relationship/column 变成 `InstrumentedAttribute`（描述符协议，属性访问即加载/追踪）。
- **Session**（`orm/session.py` 5,583 行）：不是连接，是一次工作单元的上下文。
  内部三件套：`identity_map`（主键 → 对象，同一主键全程同一 Python 对象）、
  `new`/`dirty`/`deleted` 集合、`SessionTransaction`。
- **Unit of Work**（`orm/unitofwork.py`）：`flush()` 时 `UOWTransaction.execute()` 把脏对象按依赖拓扑排序
  （`topological.sort`，循环依赖时按子集分批），分 `_SaveUpdateAll` / `_DeleteAll` / `_PostUpdateAll` 等动作执行，
  保证外键顺序正确；`finalize_flush_changes` 把对象标记为 persistent/clean。
- **加载策略**：默认懒加载（属性访问时发 SELECT）；`joinedload`（JOIN 一次取回）、
  `selectinload`（第二条 `WHERE id IN (...)`）是显式预加载，治 N+1。
- **状态机**：transient → pending（`add()` 后）→ persistent（flush 后）→ detached（session 关闭后）；
  `expire` 把属性打回未加载，下次访问自动重查；`refresh` 立即重查。

### 5. 类型系统

- `TypeEngine`（`sql/type_api.py`）是列类型的抽象：`String`/`Integer`/`JSON`/`Enum` 等；
  `TypeDecorator` 包装任意类型，只需实现 `process_bind_param` / `process_result_value` 做进出转换（实测：写时大写、读时小写，数据库里存的是大写）。
- 类型还负责 Python 值 ↔ DBAPI 值的编解码（`bind_processor` / `result_processor`），以及 DDL 里的类型名渲染。

### 与 Django ORM（#23）对照

| 维度 | SQLAlchemy | Django ORM |
| --- | --- | --- |
| 分层 | Core 可独立用，ORM 是可选上层 | ORM 与框架一体，不可拆 |
| 查询写法 | 表达式树（`select(User).where(...)`），语句即对象 | 惰性 QuerySet，链式过滤后才求值 |
| 保存 | Unit of Work：改属性 → `flush()` 批量按依赖排序写库 | 每对象即时保存（`save()` 立刻发 SQL），无批量排序 |
| 身份 | identity map：同一主键全程同一对象 | 无 identity map，两次查询得两个对象 |
| 关系 | `relationship()` + 加载策略（lazy/joined/selectin） | related manager + `select_related`/`prefetch_related` |
| 迁移 | 不自带（用 Alembic，独立项目） | 自带 migrations（状态对比 + 依赖图） |
| 方言 | Dialect + DBAPI 抽象，驱动可插拔 | 后端抽象 + `settings.DATABASES` |
| 取舍 | 自由度高、学习成本高，适合“要自己控制 SQL”的场景 | 约定先行、开箱即用，适合“按规矩快速做站” |

两者共享的核心思想：**惰性求值 + 编译期把 Python 表达式翻成 SQL**，只是 SQLAlchemy 把这套东西拆成了三层可组合的积木，Django 把它藏进框架约定里。

### 对纯软件方向的价值

- 自研下载器要存任务/历史/配置时，SQLAlchemy 是现成答案：
  Core 层做“SQL 拼装器”（表达式树 + 方言编译，SQLite 本地库够用），ORM 层做“任务模型”（Session + Unit of Work 管事务），
  `TypeDecorator` 做自定义字段编解码（如把任务状态存成枚举、把 JSON 配置字段映射成 dict）。
- 可直接照抄的清单：表达式树 + 访问者编译器（方言差异只覆盖个别 visit 方法）、
  连接池 + 事件钩子、Unit of Work 的依赖拓扑排序、identity map、加载策略（懒加载默认 + 显式预加载治 N+1）、
  惰性求值 + 编译缓存。

## 修测试时钉死的实测边角（全是我测试写错，查源码纠正的）

1. **SQLite 占位符是 `?` 不是 `:name_1`**：`select(...).compile(engine)` 用 SQLite 方言渲染成 `?`；
   要看 `:name_1` 得用默认方言 `compile()`。占位符风格由方言定，不是全局的。
2. **`with conn.begin():` 退出即提交**：想测 rollback 必须用显式 `trans = conn.begin(); trans.rollback()`，
   上下文管理器退出时是 commit。
3. **SELECT 也会 autobegin**：查完一次再调 `conn.begin()` 会报 `InvalidRequestError`，
   必须先把自动开始的读事务 `commit()`/`rollback()` 掉。
4. **`flush()` 不等于提交**：flush 只把 UPDATE 写进当前事务；随后 `rollback()` 会把已 flush 未 commit 的改动也撤销。
   测“rollback 恢复”时，期望值必须先 `commit()` 落盘。
5. **`pool.size` 在两种池上类型不同**：`QueuePool.size` 是方法，`SingletonThreadPool.size` 是 int 属性；
   内存 SQLite 默认用后者（每线程单连接），文件 SQLite 才用 QueuePool。

## 诚实缺口

- 上游只跑了 9 个精选测试文件（1,529 通过），完整套件（数万用例，含 `test/dialect/` 各数据库）未跑；
  只在 SQLite + pysqlite 上跑过，其他方言只做了编译字符串对照，没连真实数据库。
- `orm/strategies.py`（加载策略实现）、`orm/context.py`（查询上下文）、`engine/cursor.py`（结果游标缓冲）、
  `sql/schema.py`（DDL 对象）、`pool/` 的 `QueuePool` 排队细节、异步（`ext/asyncio`）只扫了结构或确认了入口，没逐行读完。
- 没测 Alembic（迁移是独立项目，不在本体仓库里）、没测反射（`MetaData.reflect`）、没测事件系统全貌、没跑性能基准。
- 没测多线程/连接池并发行为、没测 `sessionmaker` 工厂与 scoped session。

## 记录位置

- 实验记录：`github-lab/30-sqlalchemy/README.md`（本文件）
- 自写验证：`github-lab/30-sqlalchemy/test_sqlalchemy_verify.py`（53/53）
- 克隆：`github-lab/sqlalchemy/`（commit `c3c8a1f`，2.1.11）
- 台账：`github-lab/PROGRESS.md`（已更新为 21/100，下一个 #31 numpy/numpy）
