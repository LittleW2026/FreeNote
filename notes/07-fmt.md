# #7 fmtlib/fmt —— 已完成（2026-12-11 补跑通过，现已计入）

- 仓库：https://github.com/fmtlib/fmt
- 版本：FMT_VERSION 120202（12.2.2，ChangeLog 已在写 12.3.0），commit `07b7f32`
- Star：26,092（队列 2026-12-11 核实）｜许可证：MIT｜语言：C++
- 克隆：`github-lab/fmt/`（`--depth 1`）
- 完成日期：2026-12-11（分析部分）；**2026-12-11 17:40 按新定的批量重跑规矩补跑验证通过，现已计入。**
- **状态：自写对照测试 39 项全过，上游 ctest 22/22 全过（616 个 gtest 用例）。**
 此前因安全检查未跑验证，分析时留下的“未跑”记录已全部以实测替换。

## 测试结果（2026-12-11 补跑，全部实测）

- 自写对照测试：`07-fmt/test_fmt_compare.cpp`，**39 项断言，0 失败**。
 编译：`g++ -std=c++20 -O2 -I../fmt/include test_fmt_compare.cpp ../fmt/src/format.cc`
 （注意：须用 C++20，`std::chrono::sys_days` 是 C++20 类型；原文件头写的 C++17
 命令已过时）。覆盖基本替换/命名参数、整数进制与对齐、浮点最短往返、`format_to`/
 内存缓冲、`FMT_COMPILE`、`fmt::sprintf`（含 POSIX 位置参数）、ranges、自定义
 formatter、chrono、运行时缺参数抛 `format_error`。
- 上游测试套件：`cmake -B build -DFMT_TEST=ON && cmake --build build &&
 ctest --test-dir build`，**22/22 全过，总用时 0.60 秒**。22 个目标：
 args、core、assert、chrono、color、enum、gtest-extra、format、format-impl、
 ostream、compile、printf、ranges、no-builtin-types、scan、std、unicode、xchar、
 enforce-checks、posix-mock、os、c。`--gtest_list_tests` 计数共 **616 个用例**
 （format-test 155、core-test 59、os-test 50、chrono/printf/xchar 各 43 等）。
- 构建环境：g++ 13.3.0、CMake 3.28.3；构建目录放 `/home/tmp-build/fmt-build`
 （`/tmp` 只有 512 MB tmpfs，构建须绕开）。
- 补跑中修掉的 3 处自写测试错误（均是测试本身的错，库的行为是对的）：
 1. `fmt::sys_days` 在 fmt 12 里不存在，改用 `std::chrono::sys_days`。
 2. `fmt::make_format_args(1)` 绑不上右值，改成先定义 `int one = 1` 再传左值——
 这正好验证了 `make_format_args(T&...)` 只接受左值的签名。
 3. `{:.{}}` 精度 2 的期望值：原测试写 `"3.14"` 是错的。`{:.2}` 是**有效数字
 2 位**（通用格式），正确结果是 `"3.1"`；要两位小数得写 `{:.{}f}`。
 Python 里 `format(3.14159, ".2")` 同样是 `"3.1"`，fmt 与 Python 一致。
 补了一条 `{:.{}f}` 断言（→ `"3.14"`），总断言数从 38 变 39。
 原 README 警告过的“按文档写的预期未经实测”就这三处，实测后已全部纠正，
 其余断言（`{:L}` 无 locale 不加分隔符、`{}` 印 `1.0` 得 `"1"` 等）一次通过。

## 核心理解（通读源码所得）

### 1. 三层架构：core / format / format-inl

- `core.h`（3000 行）：与格式化引擎无关的“地基”——类型枚举、参数存储、
 编译期格式字符串检查、`formatter` 扩展点。
- `format.h`（5540 行）：格式化引擎——规约解析、整数/浮点/字符串写入、
 `vformat`/`format_to`/`print` 入口。
- `format-inl.h`（2615 行）：重型实现——vendored 的 **zmij** 浮点转十进制
 （`support/import-zmij.py` 从 zmij.cc 生成）、SIMD 数字写入、locale 相关实现。
- `src/format.cc`（69 行）只做显式实例化：`zmij::detail::write`、`to_decimal`、
 locale 的千分位/小数点、buffer 的 append——编译成库时才需要；
 `FMT_HEADER_ONLY` 时这部分由头文件兜底。
- 最小配置官方自称只需三个文件：`core.h`、`format.h`、`format-inl.h`。

### 2. 类型擦除的参数存储：一个 union + 一个 enum

- `detail::type`（core.h:1006）：`int/uint/long_long/ulong_long/int128/uint128/
 bool/char/float/double/long_double/cstring/string/pointer/custom`，
 整数在前、浮点在后，`is_integral_type` / `is_arithmetic_type` 用区间判断。
- `basic_format_arg` = `detail::value<Context>`（union：int_value、double_value、
 string{data,size}、pointer、custom…）+ `type_`。`visit()` 按 enum 分发。
- `type_mapper` 在编译期把 C++ 类型映射到 enum：`signed char/short → int`、
 `char* → cstring`、有 `to_string_view` 的 → string、指针 → pointer、
 类/枚举 → `formatter<T>`（custom）。映射不到的（如裸函数指针）映射成 `void`，
 编译期就报错——这就是类型安全的根。
- `named_arg`（`fmt::arg("name", v)`）只存名字 + 引用，运行时查名；
 另有 `args.h` 的 `dynamic_format_arg_store`，运行时动态攒参数列表。

### 3. 编译期格式字符串检查：错在编译期，不在运行期

- `fmt::format(format_string<T...>, args...)`：C++20 下 `format_string` 是 consteval
 构造，解析格式字符串、对照参数类型——参数个数不够、类型与规约冲突
 （如 `{:d}` 配了字符串）都是**编译错误**。
- 运行时字符串走 `vformat(string_view, format_args)`，类型擦除后无检查，
 缺参数抛 `format_error`。
- `FMT_COMPILE("{...}")`（compile.h）：把格式字符串编译成 `compiled_string`，
 格式化调用大部分在编译期折叠掉，是“编译期格式化”路径。
- `compile_parse_context`（core.h）：编译期专用的 parse context，带 `num_args_` 和
 `types_`，`check_arg_id` 越界就 `report_error`。

### 4. 规约解析：Python 风格，一次解析、处处复用

- 语法 `[[fill]align][sign][#][0][width][.precision][type]`，
 与 Python `str.format` 同源；宽度/精度可嵌套 `{}` 动态传入。
- 解析产物 `format_specs`：fill、align、sign、alt（`#`）、zero、width、precision、type
 （`presentation_type`：dec/hex/oct/bin/chr/float…）。
- `formatter<T>::parse(ctx)` 是扩展点：自定义类型先解析自己的规约，
 再 `format(value, ctx)` 输出。`formatter` 默认是 `delete` 的——
 没特化的类型直接编译失败，不会悄悄退化成别的输出。

### 5. 输出抽象：一个引擎 + 迭代器（与 #3 printf 同构，不同取舍）

- 入口分层：`format()` → `vformat()` → `detail::vformat_to()`，
 最终写进 `basic_appender` / 任意输出迭代器。
- `basic_memory_buffer`（format.h:2234）：栈上 500 字节内联缓冲，
 不够再用分配器增长——`fmt::format` 返回 `std::string` 就是先写进它再搬走。
 对照 #3 printf：`_vsnprintf` 的输出抽象是 `_putchar`/内存缓冲/回调，
 fmt 是 C++ 迭代器 + 可增长缓冲，理念一样，fmt 更通用、printf 更小。
- `format_to` 直接写目标（文件、字符串、缓冲），避免中间 string。

### 6. 整数写入：先数位数，再成对查表

- `write_int`：先 `count_digits(value)` 算位数（为了先算宽度填充），
 再 `format_decimal` 写数字；十六/八/二进制走 `format_base2e`（移位分块）。
- `digits2` 查表：一次取两位数字（`value % 100` → 查 `"00".."99"` 表），
 `write2digits` 用 `memcpy` 两字节两字节地写。这是 fmt 号称
 “一亿整数每秒”的关键手法之一——与 #3 printf 倒序写进 32 字节栈缓冲
 再倒回来输出是同一家族，只是 fmt 先数位数、再正向填表。
- 128 位整数在 12.3 开发版里优化：先化成 64 位块再算，约 5 倍提速
 （ChangeLog）。

### 7. 浮点：zmij 最短往返（与 #3 printf 的手写 ftoa 对照）

- 12.x 用 **zmij**（vitaut/zmij，format-inl.h 内嵌）替代早期的 Grisu2/Dragonbox；
 `src/format.cc` 还留着 Dragonbox 的兼容垫片（`dragonbox::to_decimal` 转调 zmij），
 为的是旧版头文件的 ABI 兼容。
- 目标是最短 + 正确舍入 + 往返无损：`0.1` 就印 `0.1`，不像 printf 的 `%f`
 默认 6 位小数；`write_float_simd` 用 SIMD 一次写多个数字字符。
- 对照 #3 printf：mpaland 手写 ftoa、向偶舍入、精度上限 9 位、体积优先；
 fmt 是正确性 + 速度优先，代价是代码量（format-inl.h 2600 多行里大半是浮点）。

### 8. printf 族：同一引擎上的类型安全 printf

- `printf.h`：`fmt::printf/sprintf/fprintf`，含 POSIX 位置参数（`%2$d`），
 但走同样的 `format_args` + `formatter` 机制——参数类型错配是编译错误，
 不是未定义行为。
- `printf.h` 源码里**没有 `%n` 的处理分支**：与 #3 printf 一样，
 `%n`（格式化字符串攻击的写原语）被故意不支持。
- 注释里还写明了与 glibc 的差异：glibc 的 printf 不对小整数做符号扩展
 （`printf("%lld", -42)` 印 `4294967254`），fmt 会按类型正确处理。

### 9. 扩展点：formatter / format_as / ranges / chrono / std

- 自定义类型三条路：特化 `formatter<T>`（parse + format）、
 定义 `format_as(x)` 返回可格式化值、或走 `ostream_formatter`（`operator<<`）。
- `ranges.h`：容器/元组直接 `{}`（`[1, 2, 3]`，`:n` 去括号）；
 `chrono.h`：日期/时长按 strftime 式规约；`std.h`：optional/variant/filesystem 等；
 `color.h`：ANSI 颜色/样式；`os.h`：文件 I/O；`xchar.h`：wchar_t。
- C++20 模块：`fmt::fmt-module` 目标已支持（ChangeLog 12.3）。

### 10. 构建形态与测试

- CMake 选项：`FMT_TEST`（默认只在主项目时开）、`FMT_INSTALL`、`FMT_OS`、
 `FMT_MODULE`、`FMT_UNICODE`、`FMT_HEADER_ONLY`（纯头文件模式）、
 `FMT_FUZZ`、`FMT_PEDANTIC`、`FMT_WERROR`。
- 测试用 vendored gtest；oss-fuzz 持续 fuzz；OpenSSF Best Practices 徽章。
- 可移植性卖点：跨平台输出一致、默认 locale-independent（`{:L}` 需显式传 locale）。

## 与 #3 mpaland/printf 的对照

| 维度 | mpaland/printf（#3） | fmtlib/fmt（#7） |
| --- | --- | --- |
| 定位 | 单片机 tiny printf，零依赖 | 现代 C++ 通用格式化库，C++20 `std::format` 原型 |
| 规模 | 1148 行单文件 | 头文件约 19,580 行（core 3000 + format 5540 + format-inl 2615 等） |
| 类型安全 | 无（C 可变参数） | 编译期格式字符串检查 + 类型擦除参数存储 |
| 整数 | 倒序写 32 字节栈缓冲再倒回 | 先数位数，再 `digits2` 两位查表 |
| 浮点 | 手写 ftoa，向偶舍入，精度上限 9 位 | zmij 最短往返 + SIMD 写数字，正确舍入 |
| 输出抽象 | `_putchar`/缓冲/回调 | 迭代器 + `memory_buffer`（栈上 500B 可增长） |
| 内存 | 零堆、零静态，可重入 | 可增长缓冲，分配器可换 |
| `%n` | 故意不支持 | 同样不支持（printf.h 无处理分支） |
| 适用 | F103 串口日志、协议拼帧 | 宿主机工具链、日志、一切 C++ 格式化 |

## 业务与意义

- **一个社区库变成语言标准**：fmt 是 C++20 `std::format`（提案 P0645，
 作者 Victor Zverovich）的原型实现，C++23 `std::print` 也源于它。
 这是本队列里“项目意义”最直观的一个：先在社区证明设计，再进标准。
- 事实标准地位：spdlog（#8）、大量开源项目和游戏引擎的默认格式化后端；
 文档自称比 `(s)printf`、iostreams、`to_string`、`to_chars` 更快。
- 直接应用价值：F103 固件本身用不上 fmt（C++ 模板 + 体积），
 但 fmt 的设计——编译期检查、类型擦除参数、输出抽象、两位查表写整数——
 是宿主机工具链和以后自研开源项目（日志、配置打印）可直接借鉴的范式；
 与 #3 printf 对照，恰好是一条“小而够用”到“大而全”的光谱。

## 诚实缺口（补跑后剩余）

- 性能宣称（比 printf/iostreams 快）未在本机复测。
- fuzzing 目标、CUDA 测试、C++20 模块测试（module-test）未跑；`FMT_FUZZ`、
 `FMT_MODULE` 等可选配置未验证。
- 编译期检查的“错格式编译失败”分支只验证了能编译通过的正向用例，
 负向用例（`compile-error-test` 目录）未逐一编译确认——上游 compile-test
 目标本身已通过，其中包含部分编译期检查覆盖。
- 补跑记录：2026-12-11 17:40，批卡后重跑，一次通过，无安全检查拦截。

## 记录位置

- 本记录：`github-lab/07-fmt/README.md`
- 自写对照测试（已跑，39/39）：`github-lab/07-fmt/test_fmt_compare.cpp`
- 克隆：`github-lab/fmt/`（commit `07b7f32`，FMT_VERSION 120202）
- 上游构建目录：`~/tmp-build/fmt-build/`（CMake + ctest 22/22）
- 台账：`github-lab/PROGRESS.md` 由父代理统一改（#7 补跑通过，满足计入标准；
 注意：#4 已于 2026-12-11 17:39 补跑计入，#49 也已完成，当前进度以 PROGRESS.md 为准）
