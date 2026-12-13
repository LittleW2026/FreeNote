# #24 pytest-dev/pytest —— Python 测试框架本身

- **仓库**：https://github.com/pytest-dev/pytest
- **版本**：main 分支，commit `29fb1db`（`git describe` 为 `10.0.0.dev0-125-g29fb1dbcb`；安装后版本 `10.0.0.dev125+g29fb1dbcb`），MIT，Star **14,951**
- **规模**：`src/_pytest/` 约 27,738 行（不含 `src/pytest/` 公共 API 薄壳）；`testing/` 上游测试 67 个文件/目录
- **完成日期**：2026-12-11，进度 **17/100**

## 一句话理解

pytest 不是“跑测试函数的脚本”，而是一套**插件化的测试操作系统**：`Config` 解析配置 → `Session` 建收集树 → `pluggy` 钩子把收集、运行、报告的每一步都变成可插拔的调用点；测试用例是树上的 `Item` 节点，fixture 是按名字依赖注入的带作用域缓存，`assert` 在导入时被 AST 重写成带中间值的详细断言。整个框架的哲学是“约定优于配置”——不用注册宏、不用继承基类，写个 `test_` 开头的函数就是用例。

## 测试结果（全部实测，全过）

### 上游测试（3 批，共 1,472 通过）

用仓库自带的 venv（`.venv`，可编辑安装）跑：

| 批次 | 文件 | 结果 |
| --- | --- | --- |
| 1 | `testing/test_assertrewrite.py`、`test_collection.py`、`test_runner.py`、`test_mark.py` | 449 passed，4 skipped，3 xfailed |
| 2 | `testing/python/fixtures.py`、`testing/python/collect.py`、`testing/test_config.py` | 646 passed，4 xfailed |
| 3 | `testing/test_terminal.py`、`testing/python/metafunc.py` | 377 passed，1 skipped |

合计 **1,472 passed，5 skipped，7 xfailed，0 failed**。完整 `testing/` 没跑（太大，含大量 `pytester` 子进程用例）。

### 自写验证：18 项，0 失败

`24-pytest/test_pytest_verify.py`（18 个测试函数，约 40 个 `check` 断言），用仓库 pytest 以子进程方式跑生成的临时测试套件，零联网。覆盖：收集（函数/类/nodeid、`-q`、收集错误 rc=2、无用例 rc=5）、fixture 作用域顺序与缓存、参数化 fixture、`indirect`、autouse、依赖链、笛卡尔积参数化与 id 生成顺序、断言重写（`==` 列表差分、链式比较、`--assert=plain`）、skip/xfail/`-m` 选择、`raises`/`warns`/`approx`、conftest 钩子（`pytest_collection_modifyitems` 改标记、`pytest_runtest_setup`）、`request.addfinalizer`。

### 修测试时钉死的实测边角（全是我测试写错，查源码纠正的）

1. **参数化 id 的拼接顺序**：多个 `@parametrize` 装饰器是**最内层先生效**，id 按调用顺序拼。`@parametrize("x")` 在上、`@parametrize("y")` 在下时，nodeid 是 `test_xy[a-1]`（y 在前），不是 `test_xy[1-a]`。
2. **autouse fixture 也会跑在“检查用例”自己身上**：`test_check` 里断言 log 时，fixture 的 setup 已经又追加了一项 `"setup"`，期望列表要多算这一项。
3. **第一次跑上游时 13 个失败是环境问题，不是库 bug**：venv 里 `pytest-xdist` 顺带装了 PyPI 的 pytest 9.2.0，盖掉了可编辑安装，`CallInfo` 签名对不上。重新 `--force-reinstall --no-deps -e .` 恢复后全过。
4. **浅克隆导致版本号是 `0.1.dev1`**：`_version.py` 由 vcs-versioning 按 git tag 生成，浅克隆没有 tag，`minversion` 校验和 hypothesis 插件都拒绝加载。`git fetch --unshallow --tags` 后重装，版本恢复为 `10.0.0.dev125`，问题消失。教训：做版本敏感的项目，先把克隆补全。

## 核心理解

### 1. 入口与会话流水线（`config/__init__.py`、`main.py`）

```
console_main() → Config._preparse() → parse(args) → wrap_session(config, _main)
_main: hook.pytest_collection(session) → hook.pytest_runtestloop(session)
```

- `wrap_session` 负责 `pytest_sessionstart` / `pytest_sessionfinish` 钩子与退出码（`ExitCode`：0 通过、1 测试失败、2 中断、5 无用例）。
- `_main` 本身只有两行：收集、跑循环。所有行为都由钩子实现分发。
- `pytest_runtestloop` 默认实现：按顺序对每个 item 调 `pytest_runtest_protocol`；`shouldfail`/`shouldstop`（`-x`/`--maxfail`）时抛 `Failed`/`Interrupted` 中断。

### 2. 钩子系统：pluggy 是骨架（`config/__init__.py`、`hookspec.py`）

- `PytestPluginManager(PluginManager)`：`register(plugin, name)` 注册插件，`parse_hookimpl_opts` 解析 `@hookimpl` 的 `tryfirst`/`trylast`/`wrapper` 选项。
- `hookspec.py` 定义约 25 个钩子规约，分三类：
 - `firstresult=True`：只取第一个非 None 返回值（如 `pytest_collection`、`pytest_runtestloop`、`pytest_pycollect_makeitem`、`pytest_runtest_makereport`）——“谁先接手谁说了算”，是扩展点；
 - `historic=True`：后来注册的插件也能收到已发过的调用（如 `pytest_addoption`、`pytest_configure`）——配置类钩子必须能迟到；
 - 普通钩子：所有实现按注册顺序依次调用（如 `pytest_collection_modifyitems`、`pytest_runtest_logreport`）。
- 每个内置模块自己就是插件：`main.py`、`runner.py`、`terminal.py` 等都用 `pytest_addoption` / 钩子函数注册进同一张表。**框架与插件没有本质区别**，这是 pytest 能被无限扩展的根因。
- `Config` 是中央对象：`config.hook`（钩子调用器）、`config.pluginmanager`、`config.option`（命令行）、`config.getini`（ini 配置）。`findpaths` 从 `pyproject.toml` / `pytest.ini` / `setup.cfg` / `tox.ini` 向上找 rootdir。

### 3. 收集：树 + nodeid（`nodes.py`、`python.py`、`main.py`）

```
Session
 └─ Directory / Package (pytest_collect_directory)
 └─ Module (pytest_pycollect_makemodule, importtestmodule)
 ├─ Class (pytest_pycollect_makeitem)
 │ └─ Function
 └─ Function (pytest_pycollect_makeitem)
```

- 每个节点有 `nodeid`：`path::Class::test_name[param-id]`，`SEP = "/"`，跨平台统一用正斜杠。
- `PyCollector.collect()`：直接读对象 `__dict__`（定义顺序），类按反 MRO 合并；`istestfunction` 要求名字匹配 `python_functions`（默认 `test*`）且可调用、不是 fixture；`istestclass` 要求名字匹配 `python_classes`（默认 `Test*`）且非抽象类；`__test__ = False` 可关掉整个模块/类；模块级默认不收集 import 来的函数/类（`collect_imported_tests`）。
- 收集本身也是钩子驱动：`Session.perform_collect` → `pytest_make_collect_report`（firstresult）→ `collect_one_node` 递归；`pytest_collection_modifyitems` 在收集完、运行前给插件最后一次改 item 列表的机会（deselect、`-m`、重排都发生在这里）。
- `FunctionDefinition` 与 `Function` 分离（9.x 引入）：定义节点管参数化展开，`Function` 是真正可运行的 item；参数化在收集期由 `pytest_generate_tests(metafunc)` 完成。

### 4. 参数化：Metafunc 是“生成器”（`python.py`，`Metafunc.parametrize`）

- `Metafunc.parametrize(argnames, argvalues, indirect, ids, scope)` 把参数值转成 `ParameterSet`，多次调用做**笛卡尔积**（每次调用把已有调用列表乘一遍）。
- `indirect=True` 的参数不直接传值，而是把值交给同名 fixture 的 `request.param`，在 setup 期才求值——“收集期便宜、运行期贵”的分工。
- id 生成：显式 `ids` 优先，否则按值自动生成（`pytest_make_parametrize_id` 钩子可自定义）；多参数时按**参数化调用顺序**用 `-` 连接。
- 作用域推断：`_infer_parametrize_scope` 按参数对应的 fixture 作用域取最大值；显式 `scope=` 可覆盖。

### 5. fixture：按名字依赖注入 + 作用域缓存（`fixtures.py`，2,632 行，最大模块）

- **发现**：`FixtureManager.parsefactories` 扫描 conftest / 模块 / 类的 `__dict__`，把带 `@fixture` 标记的函数注册成 `FixtureDef`；`baseid`（现为 `node`）决定 fixture 对哪些节点可见——conftest 的 fixture 只对它所在目录下的节点可见，插件的对所有节点可见。
- **作用域**：`Scope` 枚举 `Function < Class < Module < Package < Session`（`scope.py`，带 `total_ordering`）；高作用域 fixture 在低作用域用例间共享。
- **`FixtureDef.execute(request)`**：先递归求值自己依赖的 fixture（`argnames`），再查 `cached_result`（按 `cache_key(request)` 比对参数化值，命中直接返回；参数变了先 `finish()` 拆掉旧的）；没命中才真正调用 fixture 函数。
- **yield fixture**：生成器 fixture 在 `yield` 处暂停，`yield` 之后的代码注册成 finalizer；`finish()` 按 LIFO 依次跑 finalizer，多个失败聚合成 `BaseExceptionGroup`。
- **teardown 顺序**：`SetupState`（`runner.py`）维护一棵节点栈；`teardown_exact(nextitem)` 只拆那些下一个 item 不再共用的祖先节点——同一个模块的两个用例之间，模块级 fixture 不会被反复拆建。
- **xunit 风格是语法糖**：`setup_module` / `setup_function` / `setup_method` 在收集期被注册成 autouse fixture（`Module._register_setup_module_fixture`），与 fixture 体系共用同一套 teardown 机制。

### 6. 运行：三段式 + 报告（`runner.py`）

- 每个 item 跑 `runtestprotocol`：`setup` → `call` → `teardown`，每段都经 `CallInfo.from_call` 包一层，产出 `TestReport`（`reports.py`）。
- 控制流靠异常：`Skipped`、`Failed`、`Exit` 都是 `OutcomeException`；`pytest_runtest_call` 里 `item.runtest()` 抛什么，`pytest_runtest_makereport` 就按什么分类（setup 失败记 `error`，call 失败记 `failed`）。
- `PYTEST_CURRENT_TEST` 环境变量在三段切换时更新（`setup`/`call`/`teardown`），方便被测代码自查。
- `CallInfo` 含计时（`timing.Duration`，`start`/`stop` 可写属性）——`--durations` 的数据来源。

### 7. 断言重写：AST 级的“错误信息生成器”（`assertion/rewrite.py`）

- 测试模块导入时走 `AssertionRewritingHook`（PEP 302 import hook）：`_rewrite_test` 把源码 parse 成 AST，`AssertionRewriter`（`ast.NodeVisitor`）把每个 `assert` 改写成：
 ```
 if not <test>: raise AssertionError(<拼好的解释>)
 ```
 其中 `<test>` 里的每个子表达式先存进 `@py_assert0` 这类临时变量，解释字符串用 `saferepr` 把中间值拼进去——这就是 `assert a == b` 失败时能打出“At index 2 diff: 3 != 4”的原因。
- 比较运算符有专门的解释器（`assertion/util.py`、`_compare_*`）：`==` 对 list/dict/set/str 各有差分算法；`in`、`is`、`bool` 运算、`assert x, msg` 都有对应分支。
- 缓存：重写后的 code object 以 hash-based pyc（PEP 552，`_write_pyc`）存进 `__pycache__`，用 `source_hash` 校验过期；类体内的 assert **不重写**（类命名空间可能有特殊语义，#9582）。
- `--assert=plain` 关掉重写；已导入的模块无法重写（会发 `PytestAssertRewriteWarning`）。

### 8. 报告与终端（`terminal.py`、`reports.py`）

- `TerminalReporter` 订阅 `pytest_runtest_logreport`，按 `report.when`（setup/call/teardown）和 `report.outcome` 累计 `stats`；结束时按固定顺序打短摘要（`failed, passed, skipped, deselected, xfailed, xpassed, warnings, errors`）。
- `TestReport`/`CollectReport` 是纯数据对象（`BaseReport`），`--junitxml`、`--tb` 等都只是不同的消费者。

## 与 Unity / gtest / Catch2 的取舍对照

| 维度 | Unity（#1） | gtest（#9） | Catch2（#10） | pytest（#24） |
| --- | --- | --- | --- | --- |
| 语言 | C | C++ | C++ | Python |
| 用例注册 | 手写 `RUN_TEST` 列表 / Ruby 生成 runner | `TEST()` 宏静态自注册 | `TEST_CASE` 宏静态自注册 | 约定：`test_` 前缀 + import 内省，零样板 |
| 组织 | 函数列表 | Suite / Test 继承 | SECTION 树重跑 | 节点树 Session→Module→Class→Function |
| 共享准备 | 手动 `setUp/tearDown` | `SetUp/TestFixture` 继承 | SECTION 共享前缀 | fixture：按名字依赖注入 + 5 级作用域 + 缓存 |
| 参数化 | 无（手写循环） | `TEST_P` + 生成器 | `GENERATE` | `parametrize` 笛卡尔积 + indirect |
| 断言 | `TEST_ASSERT_*` 宏族 | `EXPECT_*` / `ASSERT_*`，失败继续/返回 | 分解器 `REQUIRE`，表达式重组 | AST 重写：原生 `assert` + 中间值解释 |
| 扩展 | 改源码 | 监听器 / 自定义 main | 监听器 / 自定义 main | pluggy 钩子：框架自身就是插件集合 |
| 适用 | 嵌入式、资源受限 | 大型 C++ 工程、Mock | 表达力优先的 C++ | Python 生态、快速迭代、插件丰富 |

一句话：**C/C++ 三家靠编译期宏 + 静态注册换确定性；pytest 靠运行期反射 + 依赖注入 + AST 改写换表达力。** 前者适合“一次编译、处处运行”的固件与系统软件，后者适合“写测试比写代码还快”的纯软件迭代。自研下载器（Python）如果要测，pytest 的 fixture + parametrize 是现成的形状。

## 对纯软件方向的价值

- **测试框架本身就是“宿主程序”的范本**：配置中心（`Config`）+ 插件总线（pluggy）+ 节点树 + 三段式运行，这套骨架可以直接套用到下载器/工具的“任务调度 + 插件扩展”上。
- **fixture 模型可直接照抄**：自研工具要给用户留扩展点时，“按名字注入 + 作用域缓存 + finalizer 拆建”比继承基类干净得多。
- **断言重写是“好错误信息”的范本**：不改变用户写法（原生 `assert`），在导入时改 AST 补信息——工具类软件的错误提示也可以用“编译期/加载期增强”而不是“运行时堆检查”。

## 诚实缺口

- 只读了核心链路（入口/收集/参数化/fixture/运行/断言重写/报告）；`capture.py`、`logging.py`、`junitxml.py`、`cacheprovider.py`、`tmpdir.py`、`monkeypatch.py`、`doctest.py`、`unittest.py`、`warnings.py`、`subtests.py`、`stepwise.py`、`debugging.py`、`pastebin.py` 等插件只扫了结构或没读。
- 上游只跑了 9 个测试文件（1,472 通过），完整 `testing/` 没跑；`pytester` 内部机制只用到表面。
- `pyproject.toml` 里 `minversion` 校验、`_version.py` 生成这类构建细节是顺手摸到的，没深究。
- 没测 `-n` 并行（pytest-xdist 是插件，不是核心）、没测 `--lf/--ff` 缓存联动细节。
