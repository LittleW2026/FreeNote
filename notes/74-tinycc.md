# #74 TinyCC/tinycc —— 已完成（2026-12-12）

- **状态**：✅ **已完成**。自写验证 41 项全过（两遍稳定）；上游 `make test` 全部通过（`------- ALL TESTS PASSED --------`，exit 0）。进度 **65/100 → 66/100**。
- **版本**：0.9.28rc，master，commit `79ba990`（"2 reverts & 1 small fix"，2026-11-28），LGPL-2.1，3,125 stars。
- **实验记录**：`74-tinycc/test_tinycc_verify.py`（自写验证，41 项）；克隆在 `tinycc/`；构建在 `~/tmp-build/tinycc-build`（in-tree 构建，`-j1`），安装到 `~/tmp-build/tinycc-install`；上游测试完整日志在 `/tmp/tcc-test.log`（已重跑两遍，均全过）。
- **构建**：`./configure --prefix=$HOME/tmp-build/tinycc-install && make -j1 && make install` 一次通过，约 13 秒；`make test` 约 14 秒。内存紧张，全程 `-j1`。

## 这是什么

TinyCC（tcc）是**最小的 ANSI C 编译器**：整个编译器约 69,000 行 C 代码（根目录 `.c`/`.h` 合计），一个 377 KB 的可执行文件 `tcc` 就能完成预处理、编译、汇编、链接、执行全套。它的卖点写在 README 第一行：SMALL（能塞进救援盘）、FAST（比 `gcc -O0` 快约 10 倍）、UNLIMITED（能编译自己、任意动态库直接用）、SAFE（可选的内存/越界检查器 `-b`）。

它被用在需要**把 C 当脚本语言**的地方：`tcc -run` 直接编译执行源码（`#!/usr/local/bin/tcc -run` 可当 shebang），以及 **libtcc**——把编译器嵌进宿主程序，运行时编译字符串代码、取函数指针调用（游戏、科学计算、JIT 场景的常见用法）。

## 理解总结

### 核心设计：单遍编译，无中间表示

GCC/Clang 的管线是 前端 → IR → 优化 → 后端；tcc 只有一遍：**边解析边直接生成机器码**，没有 IR、没有优化遍、没有独立的汇编器和链接器。

- **值栈 `SValue`**（`tcc.h:482`）：表达式求值的结果不是存在 AST 节点里，而是压在一个栈 `vtop` 上。每个 `SValue` 记录类型 `CType`、所在寄存器 `r`（或 `VT_CONST` 表示常量）、常量值 `CValue`、符号 `Sym`。解析器读到 `a + b` 就：左操作数进栈、右操作数进栈、`gen_op` 直接发一条加法指令、结果留在栈顶。语句结束栈就空了——编译器本身的状态机就是这个栈。
- **后端直接发指令**：`x86_64-gen.c`（2,276 行）等后端文件把 `gen_op`/`load`/`store` 翻成机器码字节；`tccasm.c`（1,529 行）处理内联汇编和 `.S` 文件。没有汇编文本中间态。
- **预处理一体**（`tccpp.c`，3,962 行）：`#include`/宏展开/条件编译和词法分析是同一套 `next()` 驱动的，宏在 token 流层面展开。
- **输出格式一体**：`tccelf.c`（4,223 行，ELF）、`tccpe.c`（2,300 行，PE/COFF）、`tccmacho.c`（2,477 行，Mach-O）直接写目标文件；`tccgen.c`（9,118 行）是代码生成主干。链接就是重定位 + 符号解析，也在进程内完成。

代价就是 README 自己承认的：只"heading toward full ISOC99"（趋近完整 C99），且几乎不做优化——`tcc.h:746` 的 `optimize` 字段注释写明"only to #define __OPTIMIZE__"，是个摆设。换来的就是速度：自测 3,000 个函数的编译，tcc 0.01 秒、gcc -O0 0.09–0.89 秒（随负载波动，约 10–100 倍）；编它自己（tcc.c）只要 0.06 秒。

### 五个子系统

| 部分 | 文件 | 作用 |
|---|---|---|
| 驱动 | `tcc.c`（432 行） | 命令行解析、`-run`/`-c`/`-o`/`-E`/`-shared` 等模式分发 |
| 预处理+词法 | `tccpp.c` | token 流、宏、`#include`、条件编译 |
| 代码生成 | `tccgen.c` | 表达式→值栈→机器码；类型检查、常量折叠（仅有的"优化"） |
| 后端 | `x86_64-gen.c`、`i386-gen.c`、`arm64-gen.c`、`arm-gen.c`、`riscv64-gen.c`、`c67-gen.c` | 各目标的指令发射；`il-gen.c` 是中间语言后端（IL） |
| 目标文件 | `tccelf.c`、`tccpe.c`、`tccmacho.c`、`tccasm.c` | ELF/PE/Mach-O 写出、汇编 |
| 执行 | `tccrun.c`（1,588 行） | `-run`：mmap 一块 RW 内存 + 一块 RX 内存（`mmap` 双映射，`tccrun.c:121-130`），重定位后直接调 `main` |
| 库 API | `libtcc.c`（2,253 行）、`libtcc.h`（116 行） | `tcc_new` / `tcc_compile_string` / `tcc_relocate` / `tcc_get_symbol` / `tcc_run` / `tcc_add_symbol` / 错误回调 |
| 运行时库 | `lib/libtcc1.c`、`lib/bcheck.c` | 编译产物依赖的辅助函数（`__divdi3` 等）；`-b` 越界检查的实现 |

### 关键机制

- **libtcc 嵌入**：宿主程序 `tcc_new()` → `tcc_set_output_type(TCC_OUTPUT_MEMORY)` → `tcc_compile_string()` → `tcc_relocate()` → `tcc_get_symbol()` 拿函数指针直接调用。`tcc_add_symbol()` 能把宿主自己的 C 函数名绑进 JIT 代码里。本次实测：`add(40,2)=42`、`fib(20)=6765`、宿主函数 `host_add` 被 JIT 代码回调成功。
- **-run 内存执行**：不落盘。`tccrun.c` 用 `mmap` 在固定距离映射两块内存（可写 + 可执行分离，W^X 友好），重定位后 `main` 直接在内存里跑。
- **-b 越界检查**：编译时给指针运算插桩（`gen_bounded_ptr_add`/`gen_bounded_ptr_deref`，`tccgen.c:1597` 起），运行时由 `lib/bcheck.c` 核对地址是否在分配区间内。实测：`a[5]=1`（数组长 3）被拦，报 `BCHECK: ... is outside of the region` + `RUNTIME ERROR: invalid memory access`，退出码 255；界内代码正常跑。
- **自举**：tcc 能编译自己。实测 `./tcc -I. tcc.c libtcc.a -o tcc2`，0.06 秒，产物可运行、报 `0.9.28rc`。上游 `libtest_mt` 里也有"编译 tcc.c 10 次（509 ms）"的用例。
- **多目标**：同一套前端，`x86_64`/`i386`/`arm`/`arm64`/`riscv64`/`c67` 六个后端；`make test` 里的 cross-test 会对十几个目标三元组（x86_64-FreeBSD/NetBSD/OpenBSD、arm、arm64-win32/osx、riscv64、c67……）做交叉编译冒烟。

## 实测结果

### 自写验证：41 项，0 失败（`test_tinycc_verify.py`，约 1.3 秒，两遍一致）

| 组 | 内容 | 结果 |
|---|---|---|
| CLI 基础 | 版本、hello、算术/循环、结构体+指针+递归、浮点+libm、VLA、函数指针+qsort、位域+联合+枚举+switch、static、字符串 | 全过 |
| 编译器模式 | `-run`（argv+退出码）、`-E` 预处理（stringify/paste/`#if`）、`-D`、-c 后链接两个目标文件、`-g`、多文件一次编译、`-I`、-o 自定义名、`-E` 展开系统头 | 全过 |
| 动态与检查 | `-shared` + dlopen/dlsym、`-b` 越界检查（越界 abort、界内正常）、`#warning`（出警告、exit 0）、非法代码被拒 | 全过 |
| C 脚本 | shebang `#!/.../tcc -run` 直接执行 | 全过 |
| 速度 | 3,000 个函数：tcc 0.01s vs gcc -O0 0.09–0.89s（约 10–100 倍，随负载波动） | 全过 |
| 自举 | tcc 编译 tcc.c → 产物可运行 | 全过（0.06s） |
| libtcc | compile_string+relocate+get_symbol、add_symbol 宿主回调、错误回调、tcc_run 跑 main 返回 7 | 全过 |
| 语言特性 | C11（_Bool/指定初始化/复合字面量/匿名联合）、变长参数、goto、内联汇编（`movl $42`）、typeof、语句表达式 | 全过 |
| 上游示例 | ex1、ex2（带参数）、ex3（`fib(20)=6765`）、ex5 可构建运行 | 全过 |

### 上游测试：`make test` 全部通过（exit 0，约 14 秒）

- hello-exe / hello-run；libtest（libtcc：`fib(32) = 2178309`）；libtest_mt（多线程 libtcc，含编译 tcc.c 10 次 509 ms）
- test3（Auto Test3 OK）；abitest-cc + abitest-tcc：47 个 `... success`（返回值 ABI：int/long long/float/double/long double/结构体等）
- vla_test-run；tests2-dir：**137 个用例**全过；pp-dir：**24 个 PPTest**全过
- memtest OK；dlltest（含 PIC）OK；cross-test（十几个目标三元组交叉编译冒烟）
- btest / test1b / tccb：越界检查用例按预期成功/失败（`failed as expected`），Bound-Test OK
- 最终行：`------- ALL TESTS PASSED --------`

### 两个实测发现（已写进验证脚本，未提 issue）

1. **`__attribute__((packed))` 在包含 glibc 头文件后被静默丢弃**。根因已钉死：
   - tcc **不预定义 `__GNUC__`**（`tcc -E -dM` 共 44 个预定义宏，无 `__GNUC__`、`__clang__`，只有 `__TINYC__ 928` 等）。
   - glibc 的 `sys/cdefs.h:290` 有 `#if !(defined __GNUC__ || defined __clang__) / # define __attribute__(xyz) /* Ignore */ / #endif`。
   - 于是只要包含过任何一个 glibc 头文件（string.h/stdlib.h/stdio.h……，唯独极简的 stddef.h 不会），`__attribute__` 就变成一个吃掉参数的空宏，之后所有的 `__attribute__((packed))`（以及其它 attribute）在预处理阶段就被抹掉，解析器永远看不到——**无警告、无错误，结构体悄悄变成不对齐的**。已用二分法定位到 `sys/cdefs.h`，并用 `#ifdef __attribute__` + `#error` 验证了宏的存在。
   - 复现：`#include <stdio.h>` 后声明 `struct __attribute__((packed)) { char; int; long long; }`，`sizeof` 得 16 而不是 13；声明在 include 之前则得 13。临时规避：`-D__GNUC__=4` 可恢复（实测 13），但会引出 `__REDIRECT` 重定义的警告。
   - 影响面不只 packed：同一机制会抹掉所有 `__attribute__` 用法（aligned/noreturn 等）。这是 tcc 与现代 glibc 配合的真实坑。
2. **不支持嵌套函数**：GCC 扩展的局部函数定义被明确拒绝——`error: cannot use local functions`。不是未实现漏报，是编译器主动报错。

## 诚实缺口

- 全量 `make test` 就是上游的全部套件，已全跑；但 `tests2` 里 137 个用例只核对了通过数，未逐个读期望文件。
- 没测：ARM/ARM64/RISC-V 后端（本机 x86_64，cross-test 只做了交叉编译冒烟、没跑目标码）；Windows（PE 后端 `tccpe.c`）和 macOS（Mach-O 后端）未测；`-b` 只测了栈数组越界，没测堆、全局量；`-pthread`/`-fsanitize` 等未测；性能只做了编译速度，没做生成代码的运行速度对比（tcc 生成的代码不优化，预期明显慢于 gcc -O2，未量化）。
- ~~ex4（X11 示例）编不过：缺 `-lX11`（`unresolved reference to 'XOpenDisplay'`），沙箱无 X 环境，属环境原因。~~ **已补（2026-12-13）**：系统已有 `libx11-dev 2:1.8.7-1ubuntu0.1`（dpkg 核实，未重装）；`tcc examples/ex4.c -lX11 -o ex4` 编译链接成功（4,916 字节 ELF，`ldd` 显示 `libX11.so.6`）；无 DISPLAY 时运行按预期报 `Could not open X11 display` 退出 1；本机有 Xvfb，`xvfb-run -a -s "-screen 0 1024x768x24" ./ex4` 真跑通，输出 `X11 display opened. width=1024 height=768 depth=24` 退出 0；`tcc -lX11 -run ex4.c` 在 800x600 Xvfb 下同样跑通。注意 `-lX11` 须放在 `-run` 的源文件之前，`tcc -run ex4.c -lX11` 仍报 unresolved reference。
- 发现 1、2 未向 tinycc 提 issue（按 lab 规矩不提 issue/PR）。

## 补跑清单

1. 交叉后端：在有 qemu-user 的环境跑 `make test` 的 cross-test 产物，或直接用 `tcc -target=arm64` 等编小程序并用 qemu 跑。
2. `-b` 越界检查补测堆分配（malloc 的块）与全局数组。
3. 生成代码性能：同一段数值循环用 tcc 与 gcc -O2 各编一份，比运行时间。
4. 发现 1 的上游状态：查 tinycc 的 mob 分支/Changelog 是否已有人提过 `__GNUC__` 预定义问题（仓库是 mob 快照，0.9.28rc 未正式发布）；若提 issue，附最小复现（见上）。
5. ~~ex4：装 libx11-dev 后 `-lX11` 编译并跑（需 X server 或 Xvfb）。~~ 已于 2026-12-13 完成，见诚实缺口一节。
