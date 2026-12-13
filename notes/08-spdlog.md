# #8 gabime/spdlog —— C++ 高速日志库

- 仓库：https://github.com/gabime/spdlog
- 版本：**1.17.0**，commit `e6a32f3`（Fix repeated logger evaluation in rate-limit macros, #3719）
- 许可证：**MIT**（LICENSE 原文确认）｜ Star：**29,981**（队列核实数，2026-12-11）
- 语言：C++（C++11 起可用；头文件模式默认，编译库模式可选）
- 完成日期：2026-12-11

## 一句话收获

日志库的本质是“一条流水线 + 两种时间”：同步是调用线程直接走 `logger → sink → formatter`，异步是把消息先拷贝进队列、让后台线程慢慢写；三种溢出策略（block / overrun_oldest / discard_new）就是在队列满时对“丢谁、等谁”做的三种不同承诺——选哪种，取决于你更怕丢日志还是更怕卡业务线程。

## 测试结果（全部实测）

### 自写验证：62 项检查，0 失败

`test_spdlog_verify.cpp`（C++17，头文件模式，`-I../spdlog/include`，`make run` 重跑已验证），覆盖 17 组：

| 组 | 内容 | 结果 |
|---|---|---|
| 0 | 版本宏：`SPDLOG_VER_*` = 1.17.0；内嵌 fmt `FMT_VERSION` = 120201（fmt 12.2.1） | 全过 |
| 1 | 级别过滤：level=info 时 trace/debug 被丢、info 以上全过；运行时 `set_level(trace)` 后 trace 立刻出现；`should_log` 与之一致 | 全过 |
| 2 | fmt 格式化后端：`{:>5}`、`{:#x}`、`{:.2f}` 输出与预期逐字一致 | 全过 |
| 3 | pattern：同一 logger 挂两个 sink，各自 `%n\|%l\|%v` 与 `[%L] %v`；`%@` 文件:行号、`%s` 短文件名、`%#` 行号、`%!` 函数名、`%%` 字面百分号 | 全过 |
| 4 | dist_sink：两个子 sink 都收到；`remove_sink` 后只剩一个收到 | 全过 |
| 5 | dup_filter_sink：5 秒窗口内同一消息只发一次（3 次 same → 1 次，中间 other 正常，第 2 轮 same 再发 1 次） | 全过 |
| 6 | ringbuffer_sink：写 10 条取最后 3 条，`last_formatted` 与 `last_raw` 的 payload 一致 | 全过 |
| 7 | callback_sink：回调被调 1 次，收到的 level 是 warn | 全过 |
| 8 | backtrace：level=err 时 debug/info 不直接输出但进了环形缓冲；`dump_backtrace()` 后三条全出现，带 Start/End 标记 | 全过 |
| 9 | registry：重名创建抛 `spdlog_ex`；`get` 不存在的返回 nullptr；`drop` 后查不到；全局 `set_level` 生效 | 全过 |
| 10 | flush_on：`flush_on(err)` 时 info 不触发 flush，error 触发；计数 sink 确认 | 全过 |
| 11 | 错误处理：sink 里抛异常不炸调用方，`set_error_handler` 收到异常文本 | 全过 |
| 12 | rotating_file_sink：max_size=1024、max_files=3，写 200 条（每条约 100 字节）：base + .1/.2/.3 存在、.4 不存在、单文件有上限、最新一条在 base 文件里、旧文件被删 | 全过 |
| 13 | daily_file_sink：写出带日期的文件名 `daily_YYYY-MM-DD.log`，内容正确 | 全过 |
| 14 | 同步多线程：4 线程 × 2500 条 = 10000 条，一条不丢、最后一条完整 | 全过 |
| 15 | 异步 block 策略：4 线程 × 2500 条，10000 条零丢失，overrun=0 | 全过 |
| 16 | 异步溢出策略：队列 8 + 阻塞 sink，discard_new 丢弃 >100 条、只交付 ≤9 条；overrun_oldest 覆盖 >100 条、只交付 ≤9 条且最新一条一定在 | 全过 |

吞吐量粗测（本机共享 CPU，仅作量级参考，不作结论）：同步 10 万条 109ms，异步 10 万条（含排空）133ms；`make run` 重跑一次是 18ms / 62ms，波动极大——本机异步并不比同步快，因为调用方仍要格式化、且单工作线程还要写同一个 `ostringstream`；不要拿这个数去引用上游的 benchmark 宣称。

### 上游测试套件：ctest 3/3 通过

```
cmake -B build -DSPDLOG_BUILD_TESTS=ON -DSPDLOG_BUILD_TESTS_HO=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build -j4 && ctest --test-dir build
    spdlog-utests ............ Passed 6.10s
    spdlog-utests-ho ......... Passed 6.01s
    spdlog-cmake-tweakme ..... Passed 121.88s
100% tests passed, 0 tests failed out of 3
```

直接跑两个测试二进制（用 ctest 同款调用方式 `--order decl`）：**807 个断言、220 个用例，两个二进制全部通过**。

### 发现的边角：上游 cfg 测试有顺序依赖（不是库的 bug，是测试套件的脆弱点）

- 不带 `--order decl` 直接跑 `./build/tests/spdlog-utests`，会在 `test_cfg.cpp` 里崩掉（SIGSEGV），崩溃点每次不同（第 40 / 106 / 153 行附近来回漂移），有时只跑 6 个用例就崩，有时跑 57 个。
- 根因：cfg 用例（`env`、`level-not-set-test*`）在全局 registry 上做手脚——`setenv("SPDLOG_LEVEL", ...)` 之后从不 unset、替换 default logger、改全局级别；换个顺序跑，`spdlog::default_logger()->level()` 的期望值就对不上，极端情况下空指针解引用。
- ctest 的调用方式是 `./spdlog-utests --order decl`（见 `build/tests/CTestTestfile.cmake`），按声明顺序跑就全过。这是上游测试写法的问题，库本身 807 个断言全过；以后跑 spdlog 上游测试必须加 `--order decl`。

## 核心理解

### 1. 一条流水线：logger → sink → formatter

- `logger` 只有名字、一个 `std::atomic<int>` 级别、一组 `shared_ptr<sink>`、一个 backtracer。`log()` 先做级别判断（`should_log`，relaxed 原子读），够级别才格式化、才进 sink。
- 每个 sink 有**自己的一份 formatter 副本**（`base_sink::formatter_`），所以同一个 logger 可以挂“控制台看简写、文件看全量”两种格式；formatter 还能缓存已格式化片段。
- `sink` 接口极小：`log(msg)` / `flush()` / `should_log(lvl)` / `set_pattern` / `set_formatter`。新输出目标只要实现 `sink_it_()` + `flush_()`，锁由 `base_sink<Mutex>` 模板统一加——`_mt` 传 `std::mutex`，`_st` 传 `null_mutex`（空操作，单线程省掉锁）。

### 2. 同步路径：异常不炸调用方

`logger::sink_it_` 里每个 sink 都包在 `SPDLOG_TRY { sink->log(msg); } SPDLOG_LOGGER_CATCH(...)` 里：某个 sink 抛异常会走 `err_handler_`（默认每秒最多往 stderr 印一条），其他 sink 照常写，调用方看不到异常。自写测试第 11 组实测确认。

### 3. 异步路径：生产者只入队，消费者慢慢写

- `async_logger::sink_it_` 只做一件事：把消息包进 `async_msg`（`log_msg_buffer` + 目标 logger 的 `shared_ptr`）推给全局 thread_pool。消息里带着 `shared_ptr`，所以 logger 删了、队列里还有它的消息时也不会悬空——析构会等到消息处理完。
- `log_msg_buffer` 是异步的关键：`log_msg` 里全是 `string_view`（指向调用方栈上的格式化缓冲），入队前必须把 payload 拷贝进自有 `memory_buf_t`，否则调用方一返回就悬空。
- thread_pool = `mpmc_blocking_queue<async_msg>` + N 个工作线程；队列底层是 `circular_q`——和 #4 lwrb 一模一样的技巧：容量 `max_items + 1`，牺牲 1 个槽位换 `head == tail` 判空、`tail+1 == head` 判满，不用额外维护计数器。
- 队列满时三种策略（`async_overflow_policy`），自写测试第 16 组实测：
  - `block`：生产者阻塞等空位——不丢消息，但会卡业务线程；
  - `overrun_oldest`：`enqueue_nowait`，新消息顶掉最老的——保最新，丢最旧；
  - `discard_new`：`enqueue_if_have_room`，满了直接丢新消息并记 `discard_counter_`。
- **注意：`flush()` 只是往队列里再塞一个 flush 消息，不等后端处理完。** 真正“等排空”的办法是释放 thread_pool（析构时发 terminate 消息并 join 工作线程）或 `spdlog::shutdown()`。上游测试也是这么等的（`tp.reset()` 那个用例就叫 `tp->wait_empty()`）。

### 4. 注册表：全局单例，名字唯一

`details::registry`（单例）管三件事：名字 → logger 的 map（重名创建抛 `spdlog_ex`）、default logger（`spdlog::info()` 这类全局函数走它）、全局 thread_pool。还管全局级别、全局 formatter、定时 flush（`flush_every` 起一个 `periodic_worker` 线程）、环境变量级别（`SPDLOG_LEVEL=l1=warn,trace` 这种写法，见 `cfg/env.h`、`cfg/argv.h`）。

### 5. pattern_formatter：一张 flag 表

`%@` 文件:行号、`%s` 短文件名、`%g` 全文件名、`%#` 行号、`%!` **函数名**（不是文件行，别记错）、`%n` logger 名、`%l` 级别、`%L` 短级别、`%t` 线程 id、`%v` 消息、`%^`/`%$` 颜色起止、`%%` 字面百分号；`%5!` 这类写法支持左右/居中填充与截断。每个 flag 是一个 `flag_formatter` 子类，编译 pattern 时拼成 `formatters_` 向量，格式化就是按顺序跑一遍。

### 6. 轮转文件 sink：先算大小，再决定转不转

`rotating_file_sink::sink_it_` 先把消息格式化出来，算 `new_size = current_size_ + formatted.size()`；超了才 `flush` + 查真实文件大小，真实 size > 0 才 `rotate_()`（满盘时 size 为 0 就不转，见 issue #2261）。rotate 是 rename 链：`log.txt → log.1.txt → log.2.txt → … → 超出 max_files 的删掉`。`MaxFiles` 上限 200000。

### 7. backtrace：环形缓冲里的“黑匣子”

`logger::enable_backtrace(n)` 开一个 `circular_q<log_msg_buffer>`；低于级别的消息不输出但照样进缓冲，`dump_backtrace()` 时把缓冲里的消息原样再走一遍 sink，前后加 Start/End 标记。调试“出事前到底发生了什么”用的，代价是一份消息拷贝。

### 8. fmt 后端：内嵌 fmt 12.2.1

默认用内嵌的 fmt（`include/spdlog/fmt/bundled`，`FMT_VERSION` 120201，即 fmt 12.2.1——和 #7 的 fmt 12.2.2 是同一代）；`SPDLOG_USE_STD_FORMAT` 可换 C++20 `std::format`，`SPDLOG_FMT_EXTERNAL` 可换外部 fmt。spdlog 是 fmt 最大的下游用户之一，#7 里的类型擦除参数、编译期格式检查，在这里就是 `logger::log(format_string_t<Args...>)` 那个模板。

### 9. 两种交付形态

- 头文件模式（默认）：所有实现都在 `*-inl.h` 里，`#include <spdlog/spdlog.h>` 即用，编译慢、部署零成本；
- 编译库模式：`SPDLOG_COMPILED_LIB`，`src/*.cpp` 做显式实例化，编译快。`tweakme.h` 是裁剪开关（关异常、关多线程、关回溯等）。

## 与 #3 printf / #7 fmt 的对照

| 维度 | #3 mpaland/printf | #7 fmtlib/fmt | #8 spdlog |
|---|---|---|---|
| 解决的问题 | 把数字格式化成字符 | 类型安全地格式化 | 日志写到哪、什么时候写、丢不丢 |
| 格式化引擎 | 手写 ftoa + 倒序写栈缓冲 | 类型擦除参数 + zmij 最短浮点 | 直接复用 fmt（内嵌 12.2.1） |
| 线程安全 | 零堆零静态，天然可重入 | 无全局状态（除 locale） | sink 各自加锁；异步靠队列解耦 |
| 体积/依赖 | 单文件、零依赖 | 三个核心头文件 | 头文件模式约 1.1 万行核心 + fmt |

## 对 F103 固件的价值

- **能直接借的**：日志分级思想（trace/debug/info/warn/error/critical + 运行时改级别）、backtrace 的环形缓冲黑匣子、轮转文件的“先算大小再转”思路、`dist_sink` 的多路分发。
- **异步模型在单片机上的对应物**：中断里只做“入队”（对应 `async_logger::sink_it_`），主循环慢慢写串口（对应 thread_pool 工作线程），队列满时的三种策略在裸机上就是“阻塞等 / 顶掉最旧 / 丢新数据”三种取舍——这正是 #4 lwrb 的 SPSC 环形缓冲要解决的场景。
- **不能直接搬的**：spdlog 是 C++、用异常、用 `shared_ptr` 和堆分配，F103 固件（静态分配、不用 malloc）只能学它的结构，不能直接用它的代码。

## 发现的边角（已实测，不是猜测）

1. `flush()` 不等后端处理完，只入队一个 flush 请求；等排空要靠释放 thread_pool 或 `shutdown()`。
2. 上游 cfg 测试有顺序依赖：不带 `--order decl` 跑会 SIGSEGV；带上则 807 断言全过（见上）。
3. `%!` 是函数名，文件:行号是 `%@`——一开始记错了，查源码后改过来的。
4. `dup_filter_sink` 的窗口是“同一条消息 + 时间窗口内只发一次”，不同消息不受影响；窗口一过，同一消息会再发。
5. `dist_sink::add_sink/remove_sink` 是线程安全的（自己加锁），但 `logger` 的 sinks 向量本身不是——换 sink 要走 `logger` 的接口。

## 没做成的事（诚实缺口）

- 没跑官方 benchmark（需 google/benchmark，未装），吞吐量只做了本机粗测，不作结论。
- TCP/UDP sink、Kafka/Mongo/Loki sink、systemd sink、Android/MSVC sink 没测（缺环境或缺依赖）。
- `SPDLOG_USE_STD_FORMAT`（std::format 后端）和编译库模式下的自写测试没跑；自写测试是头文件模式，上游测试两种模式都跑了。
- `tweakme.h` 的裁剪开关、MDC（`%&`，需 TLS）没细测。

## 文件

- 实验记录：`github-lab/08-spdlog/README.md`（本文件）
- 自写验证：`github-lab/08-spdlog/test_spdlog_verify.cpp` + `Makefile`（`make run`：编译 + 运行，62 项检查）
- 克隆：`github-lab/spdlog/`（`--depth 1`，commit `e6a32f3`，v1.17.0；上游测试构建在 `spdlog/build/`，Catch2 由 CMake 自动拉取）
- 台账：`github-lab/PROGRESS.md`，进度 **6 / 100**，下一步是 **#9 google/googletest**
