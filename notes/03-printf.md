# GitHub 实战 03：mpaland/printf（给单片机用的 tiny printf）

- 日期：2026-12-11
- 仓库：https://github.com/mpaland/printf.git ，commit `2b2507f`（`chore(master): release 4.2.2`，2026-11-30）
- 协议：MIT（Marco Paland，2014–2026）
- 版本：4.2.2（CMakeLists 里的 `project(... VERSION 4.2.2)`）
- Star：3,086 / Fork：571（2026-12-11 查 GitHub 公开 API 验证过，符合“Star > 1000、有用且热门”）
- 本地路径：`~/github-lab/printf/`（`--depth 1` 浅克隆）
- 我的实验：`~/github-lab/03-printf/`（`test_printf_compare.c` + `Makefile`）

## 这项目是干什么的（业务逻辑）

一句话：**在没有 libc（或不想链接臃肿 libc）的地方，提供一个完整可用的 printf**。

单片机上想打一句日志，标准库的 `printf` 有三个毛病：

1. **大**：newlib 的 printf 会把一堆库函数拖进来，作者说能撑大代码约 20KB；
2. **要堆**：newlib 的 printf 内部用 `malloc`，在裸机/RTOS 上既危险又不确定；
3. **不一定线程安全**：取决于具体 libc 实现。

所以这个库只做一件事：把“格式化字符串”这个纯计算工作，用一个 C 文件重写一遍，
不依赖任何库、不 malloc、不用任何静态变量/全局缓冲。用法和标准库 1:1：

```c
int printf_(const char* format, ...); // 需要你自己写 _putchar()，比如发串口
int sprintf_(char* buffer, const char* format, ...);
int snprintf_(char* buffer, size_t count, const char* format, ...);
int fctprintf(void (*out)(char, void*), void* arg, const char* format, ...); // 流式输出
```

对 目标 F103 仓库来说，它最直接的用处就是**串口日志**：写一个 `_putchar()` 把字符
丢进 UART（或 DMA 环形缓冲），`printf_("temp=%d.%02d\r\n", ...)` 就能直接打日志；
`snprintf_` 则用来拼协议帧、拼 JSON 配置（配合 #2 cJSON）而不必担心溢出。

## 工程实现（我读到的关键设计）

我把 `printf.c`（1148 行）和 `printf.h`（137 行）从头读到尾，关键设计如下：

### 1. 一个函数就是整个引擎：`_vsnprintf()`

所有公开 API 都是它的薄壳，区别只在“字符往哪写”：

| 公开 API | 输出目标 | 备注 |
| --- | --- | --- |
| `printf_` / `vprintf_` | `_out_char` → 你的 `_putchar()` | 字符一个一个发出去 |
| `sprintf_` / `snprintf_` | `_out_buffer` → 内存缓冲 | `snprintf` 带 `maxlen` 上限 |
| `fctprintf` / `vfctprintf` | `_out_fct` → 你的回调函数 | 流式，可接 UART DMA、文件、网络 |
| `vsnprintf` 的 buffer 为 NULL 时 | `_out_null` → 丢弃 | 只算长度，不写 |

输出抽象是一个函数指针 `out_fct_type(char, void* buffer, size_t idx, size_t maxlen)`：
`idx` 是“已经输出的字符数”，`maxlen` 是缓冲上限。`_out_buffer` 只在 `idx < maxlen`
时写，但 `idx` 照样递增——**这就是 `snprintf` 返回“本应写入的长度”的机关**，
截断时返回值照样正确，和 glibc 的语义一致。

### 2. 数字先倒着写进栈上小缓冲，再整体倒回来输出

整数转换 `_ntoa_long()` / `_ntoa_long_long()` 的套路：

- 数字按“除 10 取余”逐位算出来，**先倒序**存进 32 字节栈缓冲 `buf`；
- 2/8/16 进制是 2 的幂，用掩码 + 移位代替除法，十进制用一次除法同时拿商和余数
 （注释写明了：常数除数会被编译器换成乘法）；
- 再由 `_ntoa_format()` 统一处理符号（`+`/空格/`-`）、`#` 前缀（`0x`/`0b`/八进制 `0`）、
 精度补零、宽度补零/补空格，最后 `_out_rev()` / `_out_rev_zeros()` 把缓冲倒序输出。

为什么这么绕？因为**数字的位数是算完才知道的，而宽度填充要在数字前面**。
先把数字倒着攒在小缓冲里，长度已知了，再决定前面补几个空格/零。32 字节缓冲装不下
的零（比如 `%.50d`）也不用大缓冲：`_out_rev_zeros` 用 `zeros` 计数单独输出，
所以超长精度也不会溢出栈——这是个很干净的“小缓冲 + 计数”组合。

### 3. 浮点自己写 ftoa，不用 libc

`_ftoa()` 是手写的定点浮点转换，核心就三步：

1. 整数部分 `(unsigned long)value`，小数部分 `(value - whole) * 10^prec`，都用整数算；
2. 舍入是**向偶舍入（round half to even）**：`diff > 0.5` 进位，`diff == 0.5` 时看末位奇偶
 ——和 IEEE 754 默认舍入模式一致，这就是它能和 glibc 在绝大多数情况下对上号的原因；
3. 特殊值 `inf`/`nan` 直接按 glibc 的写法输出（大小写随 `%F`/`%E`/`%G`），
 负零用符号位判断（`_is_negative` 用 union 读 double 的符号位，所以 `-0.0` 能正确打 `-`）。

指数记法 `_etoa()` 更讲究：用 `1e1, 1e2, 1e4, 1e8, …` 二分缩放，把尾数缩到 `[1,10)`，
再对尾数做“在未缩放域里舍入”的处理——注释明确说这是为了让 `92523.5` 精度 4 这类
精确十进制 ties 舍入正确。`%g` 的自适应逻辑（`FLAGS_ADAPT_EXP`）按 C11 规则：
指数在 `[-4, 精度)` 内用定点，否则用指数。

精度上限是 9 位小数（`PRINTF_FTOA_BUFFER_SIZE` 32 字节），超过的部分印 0。
这不是 bug，是作者在 README 的 Caveats 里写明的取舍：**体积优先于最后一位的正确性**。

### 4. 零堆、零静态变量，所以天然可重入

- 所有转换缓冲都是函数内的栈数组（32 字节）；
- 没有任何全局/静态可写状态；
- 唯一“外部依赖”是你自己提供的 `_putchar()`，重入安全性由你的实现决定。

这就是它敢写“thread-safe, reentrant, automotive ready”的底气：库本身不持有任何状态。

### 5. 用编译开关做“体积旋钮”

`printf_config_template.h` + 一组 `PRINTF_DISABLE_SUPPORT_*` 宏：

- `PRINTF_DISABLE_SUPPORT_FLOAT`：去掉 `%f`（`%f` 改印字母 `f`，参数照样消耗）；
- `PRINTF_DISABLE_SUPPORT_EXPONENTIAL`：去掉 `%e/%g`，超大数改印 `ovf`；
- `PRINTF_DISABLE_SUPPORT_LONG_LONG`：`long long` 按 `long` 截断打印；
- `PRINTF_DISABLE_SUPPORT_PUTCHAR`：连 `printf_`/`vprintf_` 都不提供，不用写 `_putchar()`。

这是嵌入式库的典型做法：**功能不是删代码，而是编译时裁剪**，一个旋钮对应一段 `#if`，
不用维护多个版本。

### 6. 宏别名 + 编译器格式检查

头文件用宏把标准名字映射到带下划线的实现：

```c
#define printf printf_
#define snprintf snprintf_
```

同时用 `__attribute__((format(__gnu_printf__, ...)))` 让 GCC/Clang 对调用做 `-Wformat`
检查——我的测试里故意写的坏格式（`%q`、末尾 `%`）就是被这个属性在编译期拦下来的，
这说明**它在“看起来像标准库”的同时，还把标准库的编译期检查也继承了过来**。
这也是为什么它坚持函数签名和 glibc 一致：调用者零改动就能换库。

### 7. 故意不支持的东西，都是安全取舍

- `%n` 不支持：它是格式化字符串攻击的写原语，作者明确说“出于安全原因永远不会实现”，
 但参数照样消耗掉，保证后面的参数不错位；
- `%a`/`%A`（十六进制浮点）和宽字符 `%lc`/`%ls` 不支持，参数同样消耗掉；
- 格式串末尾的 `%`：直接结束输出（glibc 会输出一个 `%`），这是个已知差异；
- `%p` 的 NULL 打 `(nil)`、非 NULL 补零到指针全宽（`0x` + 16 位十六进制，64 位下），
 glibc 只打 `0x` + 最短十六进制——这是另一个已知差异。

这些“不支持”不是偷懒，而是**在嵌入式场景下把攻击面和体积都砍掉，同时保证参数
不错位**——格式字符串解析器最怕的就是“少消耗一个参数，后面全乱套”。

## 为什么这样做（设计取舍总结）

| 取舍 | 选了什么 | 放弃了什么 | 为什么 |
| --- | --- | --- | --- |
| 不用 libc | 自己写全套转换 | 最后一位浮点舍入可能与 glibc 差 1 | 体积、确定性、可移植 |
| 栈上小缓冲 + 计数 | 32 字节缓冲，超长零单独数 | 不能一次装下任意长数字 | 零堆、零静态、可重入 |
| 手写 ftoa/etoa | double 运算 + 向偶舍入 | 精度上限 9 位、长 double 按 double 打 | 够用且小，Caveats 里写明 |
| 编译开关裁剪 | 四个 `DISABLE` 宏 | 要改编译选项，不能运行时切换 | 嵌入式按需裁剪是常态 |
| `%n`/`%a` 不支持 | 拒绝实现、参数照消耗 | 100% 标准兼容 | 安全 > 兼容 |

## 这个项目的意义

1. **它是“单文件库”这个品类的标杆**：一个 `.c` + 一个 `.h`，零依赖，就能替代
 libc 里最难写的部分之一。#2 cJSON 是“单文件 + 自己管内存”，这个是“单文件 +
 零状态”，两个合起来就是嵌入式“无 libc 生存指南”的两块拼图。
2. **它证明了“小”不等于“简陋”**：800 行左右的核心代码覆盖了 glibc C99 范围的
 全部常用格式（作者称 4.2.1 起无已知 bug，测试套件 2000+ 检查），靠的是
 “一个引擎 + 输出抽象 + 编译开关”三层结构，而不是堆代码。
3. **对 F103 仓库的直接价值**：串口日志和协议拼帧可以直接用它，不用再手写
 `itoa`/`utoa` 之类的小轮子；`fctprintf` 的回调接口正好接 UART DMA 环形缓冲，
 和 #4 要做的 lwrb 是同一条链路上的两个零件。

## 我的验证（宿主机实测）

### 上游测试套件：3/3 通过

```sh
cmake -S . -B build && cmake --build build && cd build && ctest
# 1/3 test_suite: Passed（2141 个断言，77 个测试用例）
# 2/3 aliasing: Passed（C 程序用标准函数名链接）
# 3/3 no_putchar: Passed（禁用 _putchar 后仍能链接）
```

### 自写对照测试：172 项检查，0 失败

`03-printf/test_printf_compare.c`：把 `snprintf_` 的输出逐字节与 glibc `snprintf`
对比（字符串 + 返回值），覆盖整数（`%d/%u/%x/%X/%o/%b`、长短整型、`%zu/%jd/%td`、
标志/宽度/精度/`*`）、浮点（`%f/%e/%g`、inf/nan、-0.0、精度 0）、字符串/字符、
指针、截断与返回值、`printf_` 经 `_putchar`、`fctprintf` 回调。另有 3 项是
**按 README 的 Caveats 预期的已知差异**，已单独断言而非当作失败：

- `%f` 打印大于 `PRINTF_MAX_FLOAT`（1e9）的值时转指数记法：`12345678901.0` → `1.234568e+10`；
- `%.1f` 的 `0.95` 印 `1.0`（glibc 印 `0.9`，二进制 0.95 略小于 0.95，作者已写明）；
- `%p` 的非 NULL 指针补零到指针全宽（只验 `0x` 前缀与数值）。

```sh
cd 03-printf && make run
# checks=172 fails=0
```

### 随机对照：140,000 次比较，0 不匹配

```sh
cmake -S . -B build -DPRINTF_BUILD_AUTOTEST=ON && cmake --build build --target autotest
./autotest -a -n 20000 1>/dev/null # 只显示不匹配
# 140000 comparisons, 0 mismatches
```

### 编译开关变体：行为符合设计

- `PRINTF_DISABLE_SUPPORT_FLOAT` 下编译通过，自写测试里 49 项浮点检查按预期失败
 （`%f` 只印字母 `f`）；单独验证：`"a%fb %d"` → `[afb 7]`，`"%e|%g"` → `[e|g]`，
 参数都被正确消耗，后续参数不错位；
- `PRINTF_DISABLE_SUPPORT_PUTCHAR` 下 `printf_` 不存在，链接器会直接报错——
 这是设计的一部分：不用 `_putchar` 就不要调 `printf_`，只用 `snprintf_`/`fctprintf`。

### 体积（x86-64，`-Os`，仅作相对参考）

| 配置 | `.text` |
| --- | --- |
| 全功能 | 8,544 字节 |
| 去浮点 | 5,227 字节 |
| 去浮点 + 去指数 + 去 long long | 5,057 字节 |

浮点支持约占 40% 的体积——这就是为什么作者把它做成编译开关：不用浮点打印的固件
直接省掉三分之一还多。

## 经验教训（能直接用到 F103 仓库）

1. **“一个引擎 + 输出抽象”是格式化类库的正解**：`_vsnprintf` 只认一个
 `out_fct_type`，`printf`/`sprintf`/`snprintf`/`fctprintf` 只是换输出目标。
 以后 F103 的日志模块也可以这样写：一个格式化核心，输出目标换成 UART、RTT、环形缓冲。
2. **数字格式化先倒着攒、再倒序输出**：宽度填充在数字前面，但位数算完才知道，
 所以先倒序存小缓冲是标准解法；超长补零用计数代替大缓冲，栈永远只要 32 字节。
3. **浮点舍入要用“向偶舍入”**：`diff == 0.5` 时看末位奇偶，这是 IEEE 754 的默认模式，
 也是它能和 glibc 对上号的关键。自己写 ftoa 时如果简单 `+0.5` 再截断，会在
 `.5` 边界上系统性偏大。
4. **不支持也要把参数消耗掉**：`%n`/`%a` 不实现，但 `va_arg` 照样取一次，
 否则后面的参数全错位。格式解析器里“拒绝”不等于“跳过”。
5. **编译期格式检查是免费的**：头文件里的 `__attribute__((format(...)))` 让编译器
 帮你查格式串，换库的同时也继承了检查。自己写日志宏时也应该加上。
6. **README 的 Caveats 要当真**：`%.1f` 的 `0.95` 印 `1.0`、大数转指数、精度上限 9 位，
 这些在作者的文档里都写明了。读项目先读 Caveats，比读代码更能知道边界在哪。

## 没做成的事（老实记下来）

- 没上 F103 真机：`_putchar` 接 UART、DMA 环形缓冲的集成还没做，那是下一步
 （配合 #4 lwrb 做）；
- 没跑 valgrind：本机没有，库本身不 malloc，泄漏面本来就小，但没实测；
- autotest 只跑了默认精度档（`-a -n 20000`），更高精度档（`-ap14`）没跑；
- `%f` 的边界舍入只测了 README 点名的 `0.95` 一例，没做系统性边界扫描。

## 与 F103 仓库的接法（下一步可直接用）

```c
/* 1. 把 printf.c / printf.h 拷进工程，编译时加 -DPRINTF_DISABLE_SUPPORT_FLOAT
 * 可省约 40% 体积（如果不用浮点打印）；
 * 2. 写一个 _putchar()，把字符丢进 UART 发送缓冲；
 * 3. 日志用 printf_("...")，拼帧用 snprintf_(buf, sizeof(buf), "...")，
 * 流式输出用 fctprintf() 接 DMA 回调；
 * 4. 不要用 sprintf_（无长度上限），一律用 snprintf_。 */
```
