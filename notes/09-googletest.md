# #9 google/googletest —— C++ 测试与 Mock 的事实标准

## 仓库信息

| 项 | 值 |
|---|---|
| 仓库 | https://github.com/google/googletest |
| 版本 | **1.18.0**（`GOOGLETEST_VERSION`），commit `fcf5529`（2026-12-10） |
| 许可证 | BSD-3-Clause（根目录 `LICENSE` 原文确认） |
| Star | 39,862（队列核实，2026-12-11） |
| 语言 | C++17（本机构建用 g++ 13.3.0） |
| 规模 | 核心源码约 1.7 万行（`googletest/src` + `googlemock/src` + 公开头文件）；`gtest.cc` 单文件 7,150 行 |
| 结构 | 两部分：**googletest**（断言/运行器）+ **googlemock**（Mock/匹配器），都可单独用 |

## 测试结果（全部实测）

### 上游测试套件

- 构建命令：`cmake -B build -DCMAKE_BUILD_TYPE=Debug -Dgtest_build_tests=ON -Dgmock_build_tests=ON -Dgtest_build_samples=ON && cmake --build build -j4`
- **ctest：63/63 通过**，总耗时 8.22 秒。
- 另直接跑了 9 个主要测试二进制（`gtest_unittest` 等），共 **1,211 个测试全过**：

  | 二进制 | 通过数 |
  |---|---|
  | gtest_unittest | 436 |
  | googletest-death-test-test | 75 |
  | googletest-param-test-test | 93 |
  | gtest-typed-test_test | 51 |
  | gtest_main_unittest | 1 |
  | gmock_test | 13 |
  | gmock-actions_test | 123 |
  | gmock-matchers-containers_test | 281 |
  | gmock-spec-builders_test | 138 |

### 自写验证：`test_gtest_verify.cpp`（`make run`）

**29 个测试、47 项断言，全部通过。** 覆盖：

- **Fixture**（`CJsonTest`）：用 gtest 的写法重写 #2 的 cJSON 契约——解析/打印往返、宽松数字解析（`"1e"` → 1、`"01"` → 1、`"+1"` 拒绝、对象后跟垃圾默认照收、严格模式拒绝并停在正确位置）。
- **参数化**（`TEST_P` + `INSTANTIATE_TEST_SUITE_P`）：9 个非法 JSON 输入、6 组数字解析。
- **类型参数化**（`TYPED_TEST`）：`int` / `long` / `double` 三种类型跑同一逻辑。
- **死亡测试**：`EXPECT_DEATH`（abort + stderr 匹配）、`EXPECT_EXIT`（exit code 3 / 0）。
- **Mock**（`MockUart` + `FrameSender`，F103“UART 驱动 + 协议层”分层的宿主机版）：`HasSubstr`/`StrEq`/`_`/`AllOf` 匹配器、`Exactly`/`AtLeast` 基数、`WillOnce(Return)`/`WillRepeatedly(Invoke)` 动作、`InSequence` 顺序约束、`NiceMock` 静默忽略未声明调用。
- **AssertionResult 当值用**：`AssertionSuccess` / `AssertionFailure() << "reason"`。

另验证了 `--gtest_list_tests`（输出见 `gtest_list_tests.txt`）和 `--gtest_output=xml`（29 个 testcase，见 `verify_gtest_output.xml`）。

### 失败演示：`test_failure_demo.cpp`（`make demo`，预期失败）

故意写 3 个失败、1 个通过，只为录下 gtest 的失败输出格式（见 `failure_demo_output.txt`）：

```
test_failure_demo.cpp:12: Failure
Expected equality of these values:
  115200
  9600
```

- `EXPECT_EQ` 失败会把两边的值都打印出来（靠 UniversalPrinter），并继续跑本用例后面的断言。
- `ASSERT_EQ` 失败后，同一测试里后面的代码**不跑**（计数器验证通过：`AssertCodeAfterFailureNeverRan` 通过）。
- `StrictMock` 的未声明调用失败，信息是 `Uninteresting mock function call - returning default value.`，并打印函数签名和参数。

### 构建插曲（已如实记录）

1. **默认不建测试**：第一次 `cmake -B build` 后 `ctest` 报 `No tests were found!!!`——`gtest_build_tests` / `gmock_build_tests` 默认是 `OFF`，必须显式打开。这是上游“库优先、测试另算”的默认策略，不算 bug，但第一次上手必踩。
2. **构建中途 runtime 重启**：第一次带测试的构建跑了约 5 分钟后被运行时重启打断；恢复后增量构建续跑完成（exit 0），没有从头重建。最终构建产物完整。

## 核心理解

### 1. 自注册：TEST 宏的全部工作在静态初始化时完成

`TEST(suite, name)`（`gtest.h:2206`）展开成 `GTEST_TEST_`（`gtest-internal.h:1525`）：

1. 生成一个类 `suite_name_Test : public ::testing::Test`，测试体就是它的 `TestBody()`；
2. 生成一个静态成员 `test_info_`，初始化时调 `MakeAndRegisterTestInfo(...)`，把 `TestInfo` 登记进全局单例 `UnitTestImpl`；
3. `main()` 里只有 `RUN_ALL_TESTS()`，不需要枚举任何用例。

**对照 Unity（#1）**：C 没有静态初始化，Unity 只能靠手写 `RUN_TEST(...)` 逐个登记（01-unity 的 `test_drv_uart.c` 就是手写 main），或者靠 Ruby 脚本生成 runner。gtest 把“登记”这件事交给了 C++ 的静态初始化 + 工厂模式（`TestFactoryImpl<T>` 每次新建一个测试对象）。代价是：静态初始化顺序、以及每个 TEST 都是一次堆分配（`new TestInfo`，`factory_` 在 `TestInfo` 析构时释放）。

### 2. 运行层次：四层嵌套，每层职责单一

`UnitTest::Run()`（`gtest.cc:5540`）→ `TestSuite::Run()` → `TestInfo::Run()` → `Test::Run()`：

- **UnitTest**：解析 flags、处理分片（`--gtest_shuffle` / shard）、创建/删除 premature-exit 文件、汇总结果、调监听器。
- **TestSuite**：`SetUpTestSuite()` / `TearDownTestSuite()` 各跑一次（整个 suite 共享资源只付一次成本，primer 第 6 条的承诺）。
- **TestInfo**：按 factory **新建一个测试对象**，跑完删除——每个用例都是新对象，这就是“测试互相独立”的实现方式。
- **Test::Run**：`SetUp()` →（无致命失败且未 skip 才跑）`TestBody()` → **无论如何都跑** `TearDown()`。异常（若开 `catch_exceptions`）由 `HandleExceptionsInMethodIfSupported` 接住，变成失败而不是崩溃。

### 3. 断言机制：AssertionResult 是核心货币

- `AssertionResult`（`gtest-assertion-result.h`）：一个 `bool success_` + 可选的 `message_`（`unique_ptr<string>`，`<<` 追加）。它能隐式转 bool，所以 `EXPECT_TRUE(x)` 里 x 可以是布尔表达式，也可以是一个 `AssertionResult`。
- `EXPECT_TRUE(c)` 展开成 `GTEST_TEST_BOOLEAN_`：先构造 `AssertionResult(c)`，失败时才调 `fail(...)` 生成 `TestPartResult`（`kNonFatalFailure`），记进当前测试的 `TestPartResultArray`，**不中断**测试体。
- `ASSERT_*` 的 `fail` 是 `GTEST_FATAL_FAILURE_`，本质是 `return`——从 `TestBody()` 直接返回，效果等同于“致命失败后停止本用例”。和 Unity 的 `longjmp(Unity.AbortFrame, 1)`（`unity_internals.h:943`）是同一思想、不同实现：gtest 用 C++ 的 `return`，Unity 用 C 的 `setjmp/longjmp`。
- 失败消息里的两边值是 `UniversalPrinter` 打印的：优先找 `PrintTo()` / `operator<<`，否则按类型反射打印（容器逐个元素、指针打印地址、字符打印转义）。这就是为什么 `EXPECT_EQ(115200, 9600)` 能印出两个数字而不是只说“不相等”——**失败信息是框架的一等功能**，不是事后贴上去的。

### 4. 参数化与类型参数化：展开发生在运行前

- `TEST_P` + `INSTANTIATE_TEST_SUITE_P`：用例在 `UnitTestImpl::RegisterParameterizedTests()` 里才展开成普通 `TestInfo`（运行开始时一次）。所以 `--gtest_list_tests` 能看到 `InvalidInputs/JsonValidityTest.RejectsInvalidJson/0` 这种带 `/N` 后缀的名字。
- `TYPED_TEST`：纯模板实例化，每个类型一个独立的测试类；`--gtest_list_tests` 显示 `TwiceTest/0. # TypeParam = int` 这样的注释。

### 5. 死亡测试：fork + 管道状态字节

`EXPECT_DEATH` / `EXPECT_EXIT`（`gtest-death-test.cc`）：

- 父进程 fork（默认 `clone`，`death_test_use_fork` 可改 fork）一个子进程跑 statement，父子之间用管道传一个**状态字节**：`'D'`（死了）、`'L'`（活着退出）、`'R'`（statement 正常返回了）、`'T'`（抛异常）。
- 父进程等子进程结束，按期望比对：`EXPECT_DEATH` 要求死于信号且 stderr 匹配正则；`EXPECT_EXIT` 要求以指定退出码退出。
- **我踩的坑**：第一次把 `EXPECT_EXIT(CrashOnNull(非空指针), ExitedWithCode(0), ".*")` 写进去，结果报 `failed to die`——statement 正常返回时子进程写 `'R'`，父进程判定为 RETURNED。`EXPECT_EXIT` 的 statement **必须真的退出**（`exit` / `_exit` / `abort` / 信号），正常返回不算数。改成 `ExitWithCode(3)` 后通过。

### 6. 监听器与输出：结果是事件流，不是 printf

`UnitTest::listeners().repeater()` 是 `TestEventListener` 的广播器：默认监听器打印 `[ RUN ]` / `[ OK ]` / `[ FAILED ]`，XML/JSON 输出是另外的监听器（`--gtest_output=xml:file`）。这意味着：想接 CI、想自定义报告格式，不用改框架，加一个监听器就行。Unity（#1）是直接 `UNITY_OUTPUT_CHAR` 往串口/标准输出写，没有这一层抽象——小而直接，但扩展要改源码。

常用 flags（都实测过其中两个，其余读文档确认）：`--gtest_filter`、`--gtest_list_tests`、`--gtest_shuffle`、`--gtest_repeat`、`--gtest_break_on_failure`、`--gtest_output=xml|json`、`--gtest_color`。

### 7. gmock：期望是“先声明、后核对”的契约

`MOCK_METHOD(int, Send, (const char*, size_t), (override))`（`gmock-function-mocker.h:113`）生成一个 `FunctionMocker` 成员：

- **声明期望**：`EXPECT_CALL(mock, Send(匹配器, ...))`，后面跟 `.Times(基数)`、`.WillOnce(动作)` / `.WillRepeatedly(动作)`、`.InSequence(...)`。期望按声明顺序匹配调用（除非声明了 `InSequence` 才强制顺序）。
- **匹配器**（`Matcher<T>` 接口：`Matches()` + `DescribeTo()`）：`_`（任意）、`Eq`、`StrEq`、`HasSubstr`、`AllOf`/`AnyOf`/`Not`、`ElementsAre`（容器）、`Field`/`Property`（成员）。匹配失败时 `DescribeTo` 会生成“期望是什么、实际是什么”的文字——Mock 的失败信息和 gtest 的断言失败信息是同一套打印机制。
- **基数**：`Times(n)` / `AtLeast(n)` / `AtMost(n)` / `Between(min,max)` / `Exactly(n)`；默认是“恰好 1 次”（`Times(1)`）——**没写 Times 的 EXPECT_CALL 默认期望被调一次**，这是新手最容易踩的点。
- **动作**：`Return(v)`、`ReturnArg<N>`、`Invoke(f)`（调 lambda/函数，可改 out 参数）、`DoAll`、`Throw`、`SaveArg`。`WillOnce` 用一次就失效，`WillRepeatedly` 兜底。
- **三种 Mock 的严格程度**：`NiceMock`（未声明调用：警告，返回默认值）、`NaggyMock`（默认，警告）、`StrictMock`（未声明调用：直接失败）。失败演示里 `StrictMock` 的输出已实录。
- **核对时机**：测试结束时（Mock 对象析构 / `Mock::VerifyAndClearExpectations`），未满足的期望（比如声明了 `Times(2)` 只调了 1 次）会报失败——期望不是“调用时检查”，而是“结束时结算”。这和契约测试的思想是一致的：先声明契约，跑完再对账。

### 8. 意义：为什么它成了事实标准

- **xUnit 架构 + C++ 模板/宏的结合**：测试组织（suite/case/fixture）抄 xUnit，但自注册、类型参数化、Mock 都是 C++ 才有的玩法。JUnit/PyUnit 没有 Mock 这一半——gmock 是 gtest 生态真正的护城河。
- **失败信息是产品**：从 `AssertionResult` 到 `UniversalPrinter` 再到 `DescribeTo`，整条链都在为“失败时告诉你到底哪不一样”服务。对比 Unity：`TEST_ASSERT_EQUAL(115200, 9600)` 只打印期望值和实际值两行，信息量差不多，但 gtest 的 `ElementsAre`、Mock 期望不满足时的“期望调用序列 vs 实际调用序列”要丰富得多。
- **对 F103 的价值**：gtest 本身上不了单片机（C++、异常、堆分配、fork、庞大体积），但**宿主机测试 harness 可以直接用 gtest 写契约测试**——参数化（多组波特率/帧格式）、Mock（模拟 UART 驱动）、死亡测试（断言驱动在非法参数时 abort）都比 Unity 表达力强。以后自研开源项目的宿主机测试，gtest 是 Unity 之外的另一个候选；选哪个取决于“要不要 Mock/参数化”。

## 三方对照：Unity（#1） vs gtest（#9） vs Catch2（#10 待做）

| 维度 | Unity（#1） | googletest（#9） | Catch2（#10，待验证） |
|---|---|---|---|
| 语言 | C | C++17 | C++ |
| 用例登记 | 手写 `RUN_TEST(...)` 或 Ruby 生成 runner | 静态初始化自注册，`RUN_ALL_TESTS()` | 静态初始化自注册 |
| 隔离性 | `setUp`/`tearDown` 全局函数 | 每个用例新建 fixture 对象 | `SECTION` 共享 setup |
| 致命断言 | `longjmp` 跳出 | `return` 出 `TestBody()` | `REQUIRE` 抛异常 |
| 非致命断言 | 无（只有 `TEST_ASSERT`，失败即跳出） | `EXPECT_*` 继续跑 | `CHECK` 继续跑 |
| 参数化 | 无（手写循环） | `TEST_P` + `INSTANTIATE_TEST_SUITE_P` | `TEST_CASE` + `SECTION` / 生成器 |
| Mock | 无 | gmock（期望/匹配器/基数/动作） | 无内置（需 trompeloeil 等） |
| 失败信息 | 期望值/实际值两行 | `UniversalPrinter` 全类型打印 + 匹配器描述 | 表达式分解打印 |
| 体积/依赖 | 极小（单文件 + 头文件），可上单片机 | 大（C++、异常、堆、fork），宿主机专用 | 单头文件，宿主机专用 |
| 死亡测试 | 无 | `EXPECT_DEATH` / `EXPECT_EXIT`（fork 子进程） | 无（需另写） |

## 发现的边角（已实测）

1. **默认不建测试**：`gtest_build_tests` / `gmock_build_tests` 默认 `OFF`，第一次 `ctest` 会报 `No tests were found!!!`。不是 bug，是“库优先”的默认策略。
2. **`EXPECT_EXIT` 必须真退出**：statement 正常返回会被记成 RETURNED，报 `failed to die`。我第一次就写错了，改成 `ExitWithCode(3)` 后通过。
3. **没写 `Times` 的 `EXPECT_CALL` 默认期望恰好 1 次**：多调一次或少调一次都会在测试结束结算时失败。
4. **Mock 匹配器里不能放临时对象的 `c_str()`**：`StrEq(std::string(...).c_str())` 会在临时析构后悬空。写测试时我第一版就这么写了，改成字符串字面量才对（见 `test_gtest_verify.cpp` 注释）。
5. **cJSON 宽松解析的 gtest 版复现**：`"1e"` → 1、`"01"` → 1、对象后跟垃圾默认照收、严格模式（`require_null_terminated`）才拒绝并停在正确位置——与 #2 的 Unity 版结论一致，换了框架结论不变。

## 诚实缺口

- 上游测试二进制没有逐个全跑：ctest 63/63 全过，另直接跑了 9 个主要二进制（1,211 个测试）；其余约 50 个小二进制只通过 ctest 间接覆盖。
- 没跑 valgrind / ASan / UBSan。
- Bazel 构建没试（只用 CMake）。
- Windows 专属的死亡测试实现（`WindowsDeathTest`，`CreateProcess`）只读了代码，没在 Windows 上跑。
- gmock 的容器匹配器（`ElementsAre` 等）只读了声明，没写对照测试；`gmock-more-actions` 的高级动作只读了部分。
- Catch2 三方对照的第三极待 #10 做完再补。

## 记录位置

- 实验记录与理解总结：本文件 `09-googletest/README.md`
- 自写验证 + Makefile：[test_gtest_verify.cpp](sandbox://github-lab/09-googletest/test_gtest_verify.cpp)、[Makefile](sandbox://github-lab/09-googletest/Makefile)
- 失败演示与实测输出：[test_failure_demo.cpp](sandbox://github-lab/09-googletest/test_failure_demo.cpp)、[failure_demo_output.txt](sandbox://github-lab/09-googletest/failure_demo_output.txt)
- `--gtest_list_tests` 输出：[gtest_list_tests.txt](sandbox://github-lab/09-googletest/gtest_list_tests.txt)；XML 输出：[verify_gtest_output.xml](sandbox://github-lab/09-googletest/verify_gtest_output.xml)
- 克隆：`github-lab/googletest/`（`--depth 1`，commit `fcf5529`，v1.18.0）
- 台账已更新：`github-lab/PROGRESS.md`，进度 **7 / 100**，下一步是 **#10 catchorg/Catch2**
