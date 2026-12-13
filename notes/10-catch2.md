# #10 catchorg/Catch2 —— 实验记录

- **仓库**：https://github.com/catchorg/Catch2
- **版本**：v3.16.1（commit `35d9807`，2026-11-23）
- **Star**：21,735（队列 2026-12-11 API 核实）｜**许可证**：BSL-1.0
- **语言**：C++（要求 C++14，实测用 C++17）
- **完成日期**：2026-12-11

## 一句话收获

Catch2 是“一个测试函数 + SECTION 树重跑”的框架：注册靠静态 `AutoReg`、
断言靠分解器把表达式拆成左右两边、SECTION 靠 tracker 树把一个函数
多次从头执行、每次只进一个叶 section；表达力介于 Unity（极简 C）
和 gtest（全套 xUnit + Mock）之间，另带内置微基准和拼合版单文件分发。

## 测试结果（全部实测）

### 上游测试套件

| 步骤 | 结果 |
| --- | --- |
| `cmake -B build -DCATCH_DEVELOPMENT_BUILD=ON && cmake --build build` | 通过（SelfTest 等全部编出，约 146 秒） |
| `ctest --test-dir build` | **82/82 通过**（7.5 秒） |
| `./build/tests/SelfTest` 直接跑 | 531 个测试用例：508 通过、7 跳过、16 个预期失败；84,927 个断言：84,904 通过、23 个预期失败 |

**队列命令的坑（已实测）**：队列里写的
`cmake -B build -DCATCH_BUILD_TESTING=ON` 单独用是不够的——
`CATCH_BUILD_TESTING` 是 `cmake_dependent_option`，依赖
`CATCH_DEVELOPMENT_BUILD`（见顶层 CMakeLists.txt 第 19 行）；
只传前者时 `CATCH_DEVELOPMENT_BUILD` 仍为 OFF，**没有 SelfTest 目标**，
ctest 是空的。正确做法是 `-DCATCH_DEVELOPMENT_BUILD=ON`
（它会连带打开测试、例子、Werror 等）。队列 #10 条目已按此修正。

### 自写验证（`test_catch2_verify.cpp`，248 行）

| 步骤 | 结果 |
| --- | --- |
| `./test_catch2_verify --order decl` | **13 个测试用例、68 个断言，全部通过** |
| 默认顺序（`--order rand`，随机） | 同样 68/68 通过——SECTION 计数器只依赖用例内的声明顺序，与用例间顺序无关 |
| `./test_catch2_verify "[cjson]"` | 6 个用例、46 个断言，全过（标签过滤） |
| `./test_catch2_verify "[lax]"` | 1 个用例、9 个断言，全过 |
| `./test_catch2_verify "[bench]"` | 微基准跑通：解析 48 字节配置约 **507 ns/次**（100 样本，-O2） |
| `./test_catch2_verify --list-tests` | 列出 13 个用例（含模板展开的 3 个 `Twice`） |
| 拼合版冒烟（`extras/catch_amalgamated.hpp/.cpp`，/tmp） | 1 用例、2 断言，全过（约 30 秒编译） |

### 失败演示（`test_failure_demo.cpp`，预期失败，输出录在 `failure_demo_output.txt`）

退出码 **42**（非 0，符合预期），实测确认：

- `CHECK(1+1 == 3)` 失败后**继续跑**，同一测试里 `CHECK(2+2 == 5)` 也被报告；
- `REQUIRE(1 == 2)` 失败后抛异常，**后面的 `CHECK(9 == 9)` 永不执行**；
- 分解打印两边的值：`9600 (0x2580) == 115200 (0x1c200)`（整数还附十六进制）、
 `"USART2" == "USART1"`、`3.14000000000000012 == Approx( 3.14158999999999988 )`。

## 核心理解（读完核心源码）

### 1. 注册：静态 `AutoReg`，和 gtest 同构、比 Unity 省事

`TEST_CASE("名字", "[标签]")` 展开成 `INTERNAL_CATCH_TESTCASE`（见
`src/catch2/internal/catch_test_registry.hpp`）：

```cpp
static void TestName(); // 测试体是一个普通静态函数
namespace{ const Catch::AutoReg autoRegistrar(
 &TestName, CATCH_INTERNAL_LINEINFO, Catch::StringRef(),
 Catch::NameAndTags{ __VA_ARGS__ } ); } // 静态初始化时登记
static void TestName() // 函数体跟在后面
```

`AutoReg` 的构造把（函数指针、行号、名字+标签）交给全局注册中心
（`TestRegistry`，`catch_test_case_registry_impl.cpp`）。
和 gtest 的 `TEST` 宏（静态 `test_info_` + `MakeAndRegisterTestInfo`）
是同一思想；Unity（#1）是纯 C，没有静态初始化，只能手写
`RUN_TEST(...)` 逐个登记或靠 Ruby 生成 runner。

用例的元数据是 `TestCaseInfo`：名字、标签（内部去括号、排序后存放）、
行号，以及由标签推导的属性（`[.]` 隐藏、`[!shouldfail]` 预期失败、
`[!mayfail]`、`[!throws]`、`[!nonportable]`、`[!benchmark]`）。

### 2. 运行：`Session::run` → `TestGroup::execute` → `RunContext::runTest`

- `Session::runInternal`（`catch_session.cpp`）：解析命令行（自带 Clara
 解析器）、建 reporter、处理 `--list-tests` 等查询，最后
 `TestGroup::execute()` 按排序后的用例逐个跑。
- 用例顺序：`sortTests` 支持声明顺序（`--order decl`）、字典序
 （`--order lex`）、随机（`--order rand`，**默认**，种子可由
 `--rng-seed` 固定；不固定时每次运行种子不同，输出里会打印
 `Randomness seeded to: ...`）。
- 每个用例跑在 `RunContext::runTest` 里；断言计数是原子的
 （`m_atomicAssertionCount`），所以多线程断言也能汇总；通过断言
 默认走快路径（`assertionPassedFastPath`：只加计数、不调 reporter），
 只有失败或 `--success` 才走完整上报——这是它敢默认统计 8 万断言
 还很快的原因之一。

### 3. SECTION：一个函数，多次从头执行，每次只进一个叶 section

这是 Catch2 最有代表性的机制，和 gtest/Unity 都不一样：

- `SECTION("名")` 展开成 `if (const Section& s = Section(...))`，即一个
 RAII 对象；构造时调 `RunContext::sectionStarted`，析构时调
 `sectionEnded`（`catch_section.cpp`）。
- `RunContext::runTest` 里有个 `do { ... } while` 循环：整个测试函数
 **从头重跑**，直到 `m_testCaseTracker->isSuccessfullyCompleted()`。
- 每次进入哪个 section，由 `SectionTracker` 树决定
 （`catch_test_case_tracker.hpp`）：每个 section 是一个 tracker 节点，
 状态机是 `NotStarted → Executing → ExecutingChildren →
 NeedsAnotherRun → CompletedSuccessfully/Failed`；已完成的 section
 在后续轮次里 `sectionStarted` 返回 false，函数体直接跳过。
- 所以 `SECTION` 不是“条件分支”，而是“把一个测试函数展开成
 一棵叶 section 树，每个叶跑一轮，共享的 setup 代码每轮重跑一次”。

自写验证里用计数器钉死了这个行为（`[section]` 用例）：
setup 在函数体顶部 `++g_section_setup_runs`，4 个叶 section
（first/second/nested-A/nested-B）依次断言 `run == 1/2/3/4`，
声明顺序、深度优先，**全部通过**。这也意味着：SECTION 里的
setup 代码不能假设只跑一次；有副作用的 setup（比如计数、分配）
每轮都会重来——写测试时要当心。

### 4. 断言：分解器（Decomposer）把表达式拆成左右两边

`CHECK(a == b)` 展开后核心是（`catch_test_macro_impl.hpp` 第 61 行）：

```cpp
catchAssertionHandler.handleExpr( Catch::Decomposer() <= __VA_ARGS__ );
```

`Decomposer{} <= a` 先把左操作数包成 `ExprLhs<T&>`，再用它自己的
`operator==` 接右操作数，得到 `BinaryExpr<T&, U&>`——于是框架
同时拿到：布尔结果、左值、右值、运算符。失败时 reporter 才能打印
`9600 (0x2580) == 115200 (0x1c200)` 这种“带展开的表达式”。

头文件注释（`catch_decomposer.hpp`）坦白写了这套东西为什么复杂：

- 有的类型只能和字面量 0 比较（靠“魔术类型 + 已删除构造”），要用
 SFINAE 重载兜底；
- C++20 的三路比较会让编译器同时尝试 `b == ExprLhs<T>`，SFINAE
 必须放在返回类型里；
- 没有链接的类型、位域等不能按引用捕获，要按值捕获
 （`capture_by_value` 特征，算术/枚举类型默认按值）。

`CHECK` 与 `REQUIRE` 的区别只在 `ResultDisposition`：
`CHECK` 是 `ContinueOnFailure`，失败后继续；`REQUIRE` 是 `Normal`，
失败后 `populateReaction` 置 `shouldThrow`，`AssertionHandler::complete`
抛 `TestFailureException`（空结构体，见
`catch_test_failure_exception.hpp`），`runCurrentTest` 捕获后
结束本轮。Unity 的 `TEST_ASSERT_*` 也是失败即中止（longjmp），
但 Unity **没有** CHECK 这种“失败继续”的等价物；gtest 的
EXPECT/ASSERT 分工和 CHECK/REQUIRE 完全对应。

### 5. GENERATE：生成器也是 tracker 树上的一类节点

`GENERATE(...)` 生成一个 `GeneratorTracker`（和 SectionTracker
共用 `TrackerBase`），每次循环推进一个值；`GENERATE_COPY/REF`
区别只在捕获方式。多个 `GENERATE` 会笛卡尔积展开；`GENERATE`
放在两个 SECTION 之间时，框架会等子 section 先启动再推进
（`run_context.cpp` 里 `should_wait_for_child` 的注释写明了
这个坑）。数据驱动写法上它比 gtest 的 `TEST_P +
INSTANTIATE_TEST_SUITE_P` 更轻：不用另建 fixture 类，失败时
报告里直接带生成器当前值。

### 6. 模板与 fixture

- `TEMPLATE_TEST_CASE("...", "[tag]", int, long, double)`：
 每个类型展开成一个独立用例（`--list-tests` 里能看到
 `Twice doubles any arithmetic type - int/long/double` 三个），
 测试体里用 `TestType` 指代当前类型。对照 gtest 的 `TYPED_TEST`；
 Unity 是纯 C，只能靠宏复制。
- `TEST_CASE_METHOD(Fixture, ...)`：测试体是 fixture 类的方法，
 每次 invoke 都新建对象（`TestInvokerAsMethod::invoke` 里
 `C obj; (obj.*m_testAsMethod)()`），构造/析构代替 setUp/tearDown。
 自写验证钉死：fixture 构造计数在两个 SECTION 轮次里是 1、2，
 即**每个 section 轮次都会重建 fixture**（`[fixture]` 用例通过）。
 另有 `TEST_CASE_PERSISTENT_FIXTURE`：一个 fixture 对象活过
 整个用例的所有轮次（`TestInvokerFixture::prepareTestCase` 只建一次），
 适合“建一次很贵”的场景。

### 7. 匹配器、Approx、BDD、Benchmark：都是“语法糖层”

- **匹配器**：`CHECK_THAT(x, Matcher)` 复用同一套断言管道；
 字符串（`ContainsSubstring/StartsWith/EndsWith`）、向量
 （`VectorContains` 是“含某元素”，`Contains` 是“含某子序列”，
 名字容易混——自写验证第一次就写错过）、容器属性
 （`SizeIs` 在 `catch_matchers_container_properties.hpp` 里；
 用 `catch_matchers_all.hpp` 一把梭会全带上，我这里是按需 include
 才需要单独加）、
 浮点（`WithinAbs/WithinRel`）。对照 gtest 的 `::testing::HasSubstr`
 等；Unity 没有匹配器。
- **Approx**：`x == Approx(y)`，默认相对误差 epsilon（可设 margin、
 scale）；`0.1 + 0.2 == Approx(0.3)` 通过。注意 Approx 比较
 只在 `==`/`!=` 上重载，`CHECK(a == Approx(b))` 里的 `Approx(b)`
 会打进失败输出（见失败演示）。
- **BDD**：`SCENARIO/GIVEN/WHEN/THEN` 只是 `TEST_CASE/SECTION`
 的换皮宏（`catch_test_macros.hpp`），`GIVEN` 等是
 `DYNAMIC_SECTION`（名字可运行时拼接）。零新机制，纯可读性。
- **BENCHMARK**：内置微基准（`catch_benchmark.hpp`），
 `BENCHMARK("名") { ... }` 自动跑多样本、算均值/标准差/置信区间；
 gtest、Unity 都没有内置基准。这是 Catch2 独有的卖点。

### 8. 分发与工程形态

- 两种消费方式：CMake 库（`Catch2` + `Catch2WithMain`，后者只含
 main 入口，见 `src/CMakeLists.txt:389`）或**拼合版单文件**
 （`extras/catch_amalgamated.hpp` + `catch_amalgamated.cpp`，
 共 27,656 行，由 `tools/scripts/generateAmalgamatedFiles.py`
 生成，实测版本与源码一致 3.16.1，冒烟通过）。
- `catch_user_config.hpp` 是构建时生成的（`build/generated-includes/`），
 直接用源码头文件要补这个 include 路径。
- 测试发现机制：`extras/Catch.cmake` 提供 `catch_discover_tests`
 （CTest 集成，逐个用例注册）；另有 `CatchShardTests.cmake`
 做分片。`--list-tests`、`--list-tags`、`--list-reporters`
 都是内置查询命令。
- Reporter 是插件：console（默认）、compact、XML、JUnit、JSON、
 TAP、TeamCity、SonarQube、Automake 等，可 `--reporter` 切换，
 也可自定义 `IEventListener`。

## 三方对照：同一组 cJSON 契约，三个框架怎么写

被测契约（#2 已发现、#9 再钉一次）：`"1e"` 解析成 1、
`"01"` 照收、`"+1"` 拒绝、严格模式 `ParseWithOpts(..., 1)`
拒绝尾巴垃圾且 `end` 停在第一个垃圾字符、非法输入拒绝、
数字表解析。三个版本：

| 维度 | Unity（#1/#2，`02-cjson/test_cjson.c`，649 行） | gtest（#9，`09-googletest/test_gtest_verify.cpp`，295 行） | Catch2（本实验，248 行） |
| --- | --- | --- | --- |
| 注册 | 手写 runner，`RUN_TEST(...)` 逐个登记 | 静态自注册，`TEST` 宏 | 静态自注册，`TEST_CASE` 宏 |
| 共享 setup | 全局 `setUp/tearDown` 函数 | `TEST_F` + 类方法 | `SECTION` 共享代码 / `TEST_CASE_METHOD` |
| 致命/非致命断言 | 只有致命（`TEST_ASSERT_*` 失败即 longjmp 中止） | `EXPECT_*` 继续 / `ASSERT_*` 中止 | `CHECK` 继续 / `REQUIRE` 中止 |
| 失败信息 | `Expected 3 Was 2`（只给期望/实际两个数） | `Expected equality of these values: 115200 / 9600` | `2 == 3` / `9600 (0x2580) == 115200 (0x1c200)`（带表达式原文 + 十六进制） |
| 数据驱动 | 无（宏复制） | `TEST_P + INSTANTIATE_TEST_SUITE_P`（另建类） | `GENERATE(...)`（行内，无新类） |
| 类型参数化 | 无（宏复制） | `TYPED_TEST` | `TEMPLATE_TEST_CASE` |
| 断言里表达“约等于” | `TEST_ASSERT_EQUAL_DOUBLE`（固定 epsilon） | `EXPECT_DOUBLE_EQ` / `EXPECT_NEAR` | `Approx`（epsilon/margin/scale 可调）+ `WithinAbs` 匹配器 |
| 匹配器 | 无 | `EXPECT_THAT + ::testing::HasSubstr` 等 | `CHECK_THAT + Catch::Matchers::…` |
| Mock | 无 | gmock（`MOCK_METHOD/EXPECT_CALL`） | 无（需另配 trompeloeil/fakeit） |
| 内置基准 | 无 | 无 | `BENCHMARK` |
| 分发形态 | 单个 `unity.c` + 头文件 | CMake 库 / Bazel | CMake 库 / 拼合版单文件对 |
| 适用 | 嵌入式宿主机测试、资源极紧 | C++ 大项目、需要 Mock | C++ 项目、想要轻量表达 + 基准 |

**取舍结论**：

- Unity 赢在“小”：纯 C、零依赖、单文件、能跑在裸机思路里；
 输在表达力——没有非致命断言、没有数据驱动、没有匹配器，
 测试一多就得靠宏和手写 runner 顶着。
- gtest 赢在“全”：自注册、fixture、参数化、死亡测试、gmock
 一套齐；输在重——构建慢、概念多（TEST/TEST_F/TEST_P/
 TYPED_TEST 四套注册形态）。
- Catch2 赢在“顺”：一个 `TEST_CASE` + `SECTION` 就能把
 “共享 setup + 多分支断言”写成自然语言结构，`GENERATE`
 行内数据驱动，失败信息最直观，还自带基准；输在 Mock
 要外挂，且 SECTION 的“从头重跑”模型是隐式行为——
 不读源码很难想到 setup 会跑多遍，带副作用的 setup
 容易踩坑（本实验的计数器就是故意钉这个行为的）。

**对 目标 F103 仓库的建议**：宿主机契约测试继续用 Unity
（C、零依赖、和固件同语言）；如果以后自研开源项目是 C++，
Catch2 是比 gtest 更轻的候选，尤其 `SECTION` 很适合写
“同一外设契约、多种配置分支”的测试；gmock 那种 Mock 需求
出现时再考虑 gtest。

## 本次踩过的坑（都已实测、已修正）

1. **队列命令不完整**：`-DCATCH_BUILD_TESTING=ON` 单独用建不出测试，
 必须 `-DCATCH_DEVELOPMENT_BUILD=ON`（见上文，队列已修正）。
2. **`SizeIs` 的头文件要单独加**：我按需 include 时只加了
 `catch_matchers_vector.hpp`，`SizeIs` 在
 `catch_matchers_container_properties.hpp` 里，不在前者里；
 用 `catch_matchers_all.hpp` 一把梭就没这个问题。
3. **向量匹配器名字易混**：`Contains(vector)` 是“含子序列”，
 含单个元素要用 `VectorContains(x)`；第一次写错，编译器
 用模板推导失败报出来了。
4. **我自己抄错了 gtest 的结论**：`ParseWithOpts("1e", &end, 1)`
 在严格模式下返回的是 **nullptr**（拒绝尾巴垃圾），不是解析成功；
 第一次写成 `REQUIRE(r != nullptr)` 跑失败了，对照 gtest 版
 `LaxNumberParsing` 后修正（`r == nullptr` 且 `end - "1e" == 1`）。
 教训：跨框架“同一组测试”要逐行对齐断言，不能凭印象抄。

## 诚实缺口

- 上游 SelfTest 只跑了 ctest 的 82 个用例；ExtraTests、fuzzers、
 benchmarks 目标没单独跑（`CATCH_BUILD_EXTRA_TESTS` 等默认关）。
- 没跑 valgrind/ASan；没测 Windows 相关路径；没读 benchmark
 内部的统计实现（`catch_stats.cpp` 等只扫了一眼）。
- 匹配器只用了字符串/向量/浮点三类；`TEMPLATE_TEST_CASE_METHOD`
 等变体没试。
- 拼合版只做了冒烟（1 用例），没拿它跑完整验证。

## 记录位置

- 本记录：`github-lab/10-catch2/README.md`
- 自写验证：`github-lab/10-catch2/test_catch2_verify.cpp`（248 行）
- 失败演示：`github-lab/10-catch2/test_failure_demo.cpp`、
 输出 `github-lab/10-catch2/failure_demo_output.txt`
- 构建与运行：`github-lab/10-catch2/Makefile`（`make run`）
- 克隆：`github-lab/catch2/`（`--depth 1`，commit `35d9807`，
 v3.16.1）；上游构建目录 `github-lab/catch2/build/`
 （含 `libCatch2.a`、`libCatch2Main.a`、`tests/SelfTest`）
- 队列修正：`github-lab/queue.md` 的 #10 条目，
 验证命令改为 `-DCATCH_DEVELOPMENT_BUILD=ON`
