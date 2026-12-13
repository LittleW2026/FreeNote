# GitHub 实战 01：ThrowTheSwitch/Unity（C 单元测试框架）

- 日期：2026-12-11 凌晨
- 仓库：https://github.com/ThrowTheSwitch/Unity.git ，commit 54f864c
- 协议：MIT（2007–2026，Mike Karlesky / Mark VanderVoord / Greg Williams）
- 版本：Unity v2（unity.h 里 UNITY_VERSION_MAJOR 为 2）
- 本地路径：`~/github-lab/unity/`（--depth 1 克隆）
- 我的实验：`~/github-lab/01-unity/`（drv_uart 复制件 + Unity 测试）

## 我实际做了什么

1. 克隆了 Unity，用它的 `src/unity.c` + `unity.h`（核心就这两个文件，
 共约 3585 行），把上次手写断言的 UART 契约测试改写成 Unity 测试
 `test_drv_uart.c`：7 个测试，覆盖空指针、越界波特率/停止位、未 init 调用、
 重复 init 应报 BUSY、发送计数、接收 stub 数据、deinit 后失效。
2. 编译运行：`gcc -std=c99 -Wall -Wextra -Werror`，结果 `7 Tests 0 Failures 0 Ignored，OK`。
3. 对照了官方 `examples/example_1` 和 Getting Started：setUp/tearDown、
 TEST_ASSERT_EQUAL_* 的用法与我的写法一致，不是野路子。

## 没做成的事（老实记下来）

- Unity 上游自己的测试套件没跑起来：它的 Makefile 靠 Ruby 脚本生成 Runner，
 这台机器没有 Ruby，我没装。核心库本身不依赖 Ruby，只有 Runner 生成器依赖。
 这是第一个教训：读 README 时要分清“库本身的依赖”和“开发/测试工具链的依赖”。

## 经验和教训（可直接用到 目标 F103 仓库）

1. 好框架的第一特征是“小”：Unity 核心 1 个 .c + 2 个 .h，零依赖，
 扔进任何工程都能编译。这正是 F103 驱动该学的样子。
2. 测试要测“契约”，不是测“运气”：这次最有价值的测试是
 “重复 init 必须报 BUSY 而不是静默覆盖”，这是手写断言时最容易漏的语义。
3. 每个测试前 setUp 重置状态：上次手写测试是顺序共享一个句柄，
 一个测试的副作用会漏到下一个；Unity 的 setUp/tearDown 把隔离做进了框架。
4. 失败信息要带位置：Unity 失败时打印 `文件名:行号:测试名`，
 比我上次只打印 PASS/FAIL 好定位得多。
5. 选项目先看三样东西再动手：LICENSE（能不能用）、核心文件数量（能不能读完）、
 测试能不能在宿主机跑（能不能验证）。Unity 三样都过关。
6. 别把“跑通上游全部测试”等同于“会用这个库”：上游套件没跑成，
 但用库写出 7 个通过的测试，同样算一次有效的尝试；反过来，
 只跑通上游测试、自己一行没写，也不算学会。

## 下一步（按顺序，一个一个来）

2. cJSON（DaveGamble/cJSON，MIT）：单文件 JSON 解析，宿主机可测，
 练“拿一个 C 库做配置解析 + 给它写测试”。
3. mpaland/printf（MIT）：给单片机用的 tiny printf，宿主机可测，
 练“无 libc 依赖的库怎么测试输出”。
4. 一个 ring buffer / 队列库（待定，选 MIT、单文件、有测试的）：
 练“并发/中断场景下的数据结构契约”。
5. 攒够 3–4 个之后，做自己的开源项目：把 目标 F103 外设契约模板 +
 Unity 宿主机测试 harness 打包成一个模板仓库（F103 驱动 + hal stub +
 Unity 测试，开箱即能在宿主机跑通），这是从“用别人的项目”到“给世界一个项目”的台阶。

## 待定

- 要不要给这个系列建 GitHub 账号/组织？用你现有的 GitHub 账号，还是另起一个？
 我现在没有 GitHub 账号，也没往任何仓库推过代码、没提过 issue/PR，
 这些动作都要用你的身份，你定了我再动。
- 自己的开源项目名字和协议：建议沿用 MIT（和你 F103 仓库一致），名字你定。
