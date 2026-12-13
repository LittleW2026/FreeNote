# #17 lua/lua —— C 语言嵌入式脚本语言

- 仓库：https://github.com/lua/lua
- 版本：**5.5.1**（开发版快照，commit `bd1578b`，"Checking errors when closing file in 'io.lines'"）
- 许可证：**MIT**（Lua 官方 MIT）
- Star：**10,506**（队列核实数）
- 规模：核心约 16,764 行 C（不含 10 个标准库约 7,000 行）；单文件合并版 `onelua.c`
- 完成日期：2026-12-11
- 克隆：`github-lab/lua/`（`--depth 1`）

## 测试结果（全部实测，全过）

### 上游测试套件：28 个测试文件，全过

```
cd lua/testes && ../lua all.lua
EXIT=0，total time: 8.50s，final OK !!!
```

跑了 28 个文件：main、gc、db、calls、tpack、attrib、gengc、locals、
constructs、code、big、cstack、nextvar、pm、utf8、api、memerr、events、
vararg、closure、coroutine、goto、errors、math、sort、bitwise、verybig、files。

**两个环境前置（都不是库的 bug，已解决并记录）：**

1. `main.lua:214` readline 测试失败：`-E` 下仍出现警告。
   根因是本机只有 `libreadline.so.8`，没有开发版符号链接
   `libreadline.so`，`dlopen("libreadline.so")` 失败。装
   `libreadline-dev` 后通过。测试本身在断言：`-E` 应忽略
   `LUA_READLINELIB`（5.5.1 新引入的环境变量），回落默认库且
   不警告——本机缺开发库时默认库也加载失败，警告照常出现。
2. `main.lua:253` 找不到 `lib2-v2` 模块：`testes/libs/` 里的 C
   测试模块（lib1/lib11/lib2/lib21/lib2-v2.so）需要先用其自带
   makefile 编译。`cd testes/libs && make` 后通过。

注意：本仓库是开发版 makefile（小写 `makefile`），没有发布版
的 `make linux` / `make test` 目标；构建是 `make all`
（出 `lua` + `liblua.a`），测试是 `lua testes/all.lua`。
`luac.c` 也不在仓库里（只在发布包里），所以字节码 CLI
验证用 `string.dump` 做（见下）。

### 自写 C 宿主验证：61 项检查，0 失败

`test_lua_host.c`（`make run` 重跑已验证），13 组：

| 组 | 内容 | 项数要点 |
|---|---|---|
| 1 | C→Lua 多返回值 + 栈平衡 | 5 个返回值类型全对，调用前后 top 不变 |
| 2 | Lua→C：普通函数、带 upvalue 的闭包计数器、注册表计数 | c_add=42，counter 42/43/44，tick 1/2 |
| 3 | 回调：C 调 Lua 函数，Lua 函数再调回 C | wrap(5)=105 |
| 4 | 错误：语法错误 + 运行时错误，栈恢复 | 错误串含 "boom from C (x)"，栈回到基线 |
| 5 | 字符串驻留 | 短串同指针；长串 `lua_pushlstring` 不同指针、内容相等；**同一 C 缓冲经 `lua_pushstring` 两次会命中 strcache，返回同一 TString**（见下） |
| 6 | 数字：整数/浮点是不同类型 | 1 是 integer、1.0 是 float，`1//2==0`，`5/2==2.5` |
| 7 | 表 API：字段、rawseti、rawlen、lua_next | 3 个条目遍历全 |
| 8 | 协程：yield/resume | yield 1、2，返回 3 |
| 9 | GC：count、collect、停/启、增量↔分代切换 | collect 后内存下降；**`lua_gc` 模式切换返回的是之前模式**（见下） |
| 10 | 元表：`__index` 链 + `__add` | greet="hi"，40+2=42 |
| 11 | 字节码：`lua_dump` 写文件 + `luaL_loadfile` 加载运行 | 20*2+1=41 |
| 12 | `<close>` 变量 | 作用域退出时 `__close` 被调 |
| 13 | 注册表 | tick_count==2，与第 2 组一致 |

### 字节码 CLI 往返

```
./lua /tmp/fib.lua            # fib(20) = 6765
./lua -e 'string.dump(loadfile(...))'   # 导出 234 字节
./lua /tmp/fib.luac          # 同样 6765
# 文件头：0x1B 'L' 'u' 'a'（\27Lua）
```

### 写测试时踩的三个坑（全是我测试写错，查源码后纠正）

1. `lua_resume(co, L, 0, NULL)` 直接段错误：`ldo.c:950` 的
   `lua_resume` 末尾无条件写 `*nresults`，**nres 不能传 NULL**，
   必须传真实 `int` 变量地址。
2. `lua_dump` 不弹栈（`lapi.c:1151`：保存 top、dump、恢复 top），
   且 dump 出来的就是函数本身——加载回来后直接调它，不要再
   像调 chunk 那样先 `pcall(0,1)` 一次，否则等于无参调
   `function(x)`，x 是 nil。
3. `lua_pushstring` 与 `lua_pushlstring` 不一样：前者走
   `luaS_new`，按 C 字符串**地址**查 strcache（`lstring.c:269`），
   同一缓冲两次压栈返回同一 TString——长串也不例外；后者走
   `luaS_newlstr`，长串每次新建对象。想验证“长串不驻留”必须
   用两个不同缓冲 + `lua_pushlstring`。

## 核心理解（精读源码）

### 值模型：16 字节 tagged value，不用 NaN-tagging

`lobject.h`：`TValue = union Value（8 字节）+ lu_byte tt_`，
tag 的 bit 0–3 是类型、bit 4–5 是变体、bit 6 是“可收集”标志。
变体区分了：nil 的四种（VNIL/VEMPTY/VABSTKEY/VNOTABLE）、
false/true、整数/浮点、短串/长串。`setobj` 就是一次 8 字节
复制 + 1 字节 tag 复制，外加 `checkliveness` 断言。

可收集对象统一 `CommonHeader`：`next` 链表指针 + `tt` + `marked`
（颜色 + 年龄位）。所有 GC 对象（字符串、表、函数、线程、
userdata、原型、upvalue）都挂在 `global_State.allgc` 一条链表上。

### 状态：线程 + 全局状态分离

`lua_State`（per-thread）：栈（`stack`/`top`/`stack_last`）、
当前 CallInfo、open upvalue 链表、to-be-closed 链表、错误跳转点
`errorJmp`、hook 状态。`global_State`（共享）：分配器、字符串
表、注册表、GC 全部状态（颜色、灰链表、弱表/暂元表链表、
分代三代链表 survival/old1/reallyold）、各基础类型的元表。

### 虚拟机：基于寄存器的字节码，85 条操作码

`lopcodes.h`：85 条操作码（`NUM_OPCODES`）。指令是 32 位，
分 ABC / ABx / sBx / sJ 几种格式。`luaV_execute`（`lvm.c:1205`）
是 `switch` 分发（`LUA_USE_JUMPTABLE` 时可用跳转表）：
取指 → `vmfetch()`（trap 时处理 hook）→ 执行。关键宏：

- `Protect`/`halfProtect`：可能抛错的代码先 `savestate`
  （保存 pc 和 top），因为错误处理要靠它们定位。
- `checkGC`：在分配点插 GC 步进 + 线程让出点。
- `dojump`：跳转后刷新 trap，让调试 hook 能打断死循环。

代表性指令：`OP_LOADI`（立即数进寄存器）、`OP_GETTABUP`/
`OP_GETTABLE`/`OP_GETI`/`OP_GETFIELD`（四种取表，分工是
“全局变量 / 通用键 / 整数键 / 字符串常量键”，后三者是
编译期按 key 形态特化的快路径）、`OP_MMBIN`/`OP_MMBINI`/
`OP_MMBINK`（算术元方法单独成指令，不在算术指令里分支）、
`OP_CLOSE`/`OP_TBC`（to-be-closed）、`OP_CALL`/`OP_TAILCALL`/
`OP_RETURN`。

**没有内联缓存**：表访问每次都走哈希查找，快路径靠的是
操作码特化（GETI/GETFIELD）和数组部分，不是像 V8 那种
隐藏类/IC。这是“小而够用”的取舍。

### 编译器：递归下降 + 跳转列表回填

`lparser.c`（2,193 行）：递归下降解析器，`expdesc` 描述
表达式（VLOCAL/VGLOBAL/VINDEXED/VK 等 10 余种），边解析边
经 `lcode.c` 生成字节码。控制流用**跳转列表**：`if`/`while`
的条件跳转先发占位指令、进列表，`luaK_patchlist` 在目标
确定后回填。常量折叠在 `luaK_exp2const`（常量表达式直接
进常量表，`OP_LOADI`/`OP_LOADK`）。

词法在 `llex.c`：单字符向前看 + 长字符串/长注释 `[[...]]`、
`--[[...]]`，数字字面量支持十六进制浮点。

### 表：数组部分 + 散列部分，Brent 变体

`ltable.c` 开头注释写明了设计：

- **数组部分**：存 1..n 的整数键，大小取“最大的 n，使得
  1..n 之间超过一半的槽被占用”——`computesizes`/`numusearray`
  按这个规则重算。
- **散列部分**：chained scatter table + Brent 变体；不变量是
  “不在主位置的元素，其冲突对象一定在自己的主位置”，
  所以满载（100% load factor）时性能仍可接受。
- 键的哈希：整数直接取模、浮点归一化、字符串用已算好的 hash、
  短串驻留后指针即身份。
- `luaH_resize`/`rehash` 在插入超载时重算两部分大小并重插；
  `luaH_next` 遍历按“数组部分先、散列部分后”的顺序。

### GC：三色增量为主，分代可选

`lgc.c`（1,805 行）。默认 **KGC_INC 增量式**（`lstate.c:372`），
状态机：`GCSpause → GCSpropagate → GCSatomic → GCSsweep →
GCSfinalize`，`singlestep` 单步推进，`luaC_step` 按
“分配债务”决定步数。写屏障两件套：

- `luaC_barrier_`：黑对象指向白对象时，把白对象标灰
  （增量模式）；分代模式下把对象年龄重置为 OLD0。
- `luaC_barrierback_`：黑对象被写回时变灰重扫。

**分代模式**（`collectgarbage("generational")` /
`lua_gc(LUA_GCGEN)`）：对象带年龄位（OLD0/OLD1/TOUCHED1/
TOUCHED2，`genlink`/`sweep2old`）；minor 收集只扫年轻对象，
major 收集走完整周期。`global_State` 里三代链表
survival/old1/reallyold 就是为此准备的。
`lua_gc` 切换模式返回**之前的模式**（`lapi.c:1227`），
不是 0——自写测试第 9 组一开始就按 0 断言，查源码后纠正。

弱表、暂元表（ephemeron，弱键表）、终结器（`__gc`）都在
atomic 阶段统一处理：`convergeephemerons` 迭代收敛、
`clearbykeys`/`clearbyvalues` 清理、`GCTM` 调终结器。

### 调用与错误：CallInfo 栈 + setjmp/longjmp

`ldo.c`：`luaD_precall` 准备调用（Lua 函数进 `luaV_execute`，
C 函数直接调），`luaD_poscall` 收尾移动结果。
`luaD_pcall`/`luaD_rawrunprotected` 用 `lua_longjmp` 链
（`LUAI_TRY`/`LUAI_THROW`，默认就是 C 的 setjmp/longjmp）：
错误时 `luaD_throw` 沿 `errorJmp` 链跳回最近的保护点；
没有保护点则调 panic 函数，panic 返回就 `abort()`。
栈错误预留 200 个槽（`STACKERRSPACE`），保证出错时还有
地方放错误对象。

### 闭包与上值：open → closed 两态

`OP_CLOSURE` 从父函数的原型表 `cl->p->p[Bx]` 取 Proto，
`pushclosure` 建闭包；上值来自父函数（`searchupvalue`/
`markupval` 在编译期决定）。`luaF_findupval` 按栈槽找
open upvalue（找不到就新建，挂进 `L->openupval` 链表）；
函数返回或作用域结束时 `luaF_close` 把值从栈槽**搬进
upvalue 自己的 slot**（`luaF_closeupval`），open 变 closed。
`<close>` 变量（`OP_TBC`）走同一条 `luaF_close`，顺带调
`__close` 元方法。

### C API：栈是唯一的契约

`lapi.c`（1,479 行）：全部 API 都围绕 `lua_State` 的栈。
索引分三类：正数（栈底起）、负数（栈顶起）、伪索引
（`LUA_REGISTRYINDEX` 注册表、`lua_upvalueindex`）。
`lua_pcall` = `luaD_pcall` 的薄壳；`luaL_loadstring` =
`luaL_loadbuffer` + `luaD_pcall(f_parser)`。`lauxlib.c`
是辅助层（`luaL_checkinteger` 等带类型检查的取值、
`luaL_Buffer` 字符串拼接、`luaL_ref` 引用表）。

标准库 10 个（`linit.c`）：base、package、coroutine、debug、
io、math、os、string、table、utf8。

### 其他值得记的

- **字符串**：短串（≤40 字节，`LUAI_MAXSHORTLEN`）驻留，
  哈希一次算好存 `hash` 字段，比较就是指针比较；长串不驻留，
  但 `lua_pushstring` 会先查地址键的 strcache（见测试坑 3）。
- **数字**：整数 64 位（`lua_Integer`）、浮点 double，两套
  算术路径；`math.type` 可区分；`1` 和 `1.0` 是不同值，
  但 `1 == 1.0` 为真（比较时数值转换）。
- **字节码格式**：`ldump.c`/`lundump.c`，文件头 `\27Lua` +
  版本/格式/字节序/整数与浮点宽度；`string.dump` 可导出，
  `load`/`loadfile` 可加载；**字节码不保证跨版本兼容**。
- **`onelua.c`**：单文件合并版（core + libs + interpreter），
  一个 `gcc onelua.c -lm` 就出解释器——和 stb/sqlite 同款
  “零摩擦交付”思路。
- **5.5.1 新点**（测试里撞见的）：`LUA_READLINELIB`
  环境变量（REPL 的 readline 库名可配，`-E` 时忽略）；
  `io.lines` 关闭文件时报错检查（本次快照的 HEAD 提交
  主题）。
- **没有的**：没有 JIT、没有内联缓存、没有线程（协程是
  协作式，一个 `lua_State` 一个栈）；C 函数不能 yield
  跨 C 调用边界（除非用 continuation `lua_yieldk`）。

## 对纯软件方向 / 自研下载器的价值

- **嵌入脚本语言是最现成的“可编程”能力**：以后自研的
  下载器/工具想加规则、过滤、重命名脚本，Lua 是最小
  可行的嵌入方案（16k 行核心、MIT、零依赖、C89/C99）。
- **解释器写法可直接借鉴**：TValue tagged value、寄存器
  字节码、跳转列表回填、Brent 散列表、增量 GC 三色标记、
  setjmp 错误链——都是“小而完整”的范本，比读 CPython/
  V8 便宜得多。
- **C API 的栈契约**：宿主程序与脚本双向调用的干净范式
  （本实验的 C 宿主程序就是模板：注册 C 函数、回调、
  协程、注册表、字节码 dump/load）。
- **GC 的取舍**：增量默认 + 分代可选，说明“低延迟”和
  “吞吐”可以靠模式切换兼顾，不用二选一。

## 诚实缺口

- `ltests.c` 的内部测试库（`T` 表）没细读；`ldblib.c`
  调试库、`loadlib.c` 动态加载只扫了结构。
- `lparser.c` 的表达式解析细节（优先级表、goto 处理）
  只读了结构与关键函数，没逐行读完。
- 性能基准没测（没和 Python/Node 对比解释执行速度）。
- 没跑 valgrind/ASan；没测多线程（Lua 状态本身不是
  线程安全的，每个线程要独立 `lua_State`）。

## 记录位置

- 实验记录：`github-lab/17-lua/README.md`（本文件）
- 自写验证：`github-lab/17-lua/test_lua_host.c`、
  `github-lab/17-lua/Makefile`（`make run`：61/61）
- 克隆：`github-lab/lua/`（`--depth 1`，commit `bd1578b`）
- 上游测试日志：`/tmp/lua_upstream_test.log`（28 个文件，EXIT=0）
- 台账：`github-lab/PROGRESS.md`（进度 12/100）
