# #50 neovim/neovim —— 已完成（2026-12-11 补跑通过）

> **状态：✅ 已完成（2026-12-11 补跑通过，计入标准已满足，待台账统一更新）。**
> 首次只做了分析，构建/测试被执行风险检查拦住未跑，不计入完成数。**同日按新定的
> 批量重跑规矩补跑通过，重跑没弹审批卡、也没被拦。**构建一次成功（约 6 分钟），
> 自写验证 9/9 全过，上游功能测试精选 3 个文件 732 通过、2 跳过、0 失败，
> 单元测试 818 通过、4 失败（全是 root 沙箱环境原因，已证实）、7 跳过。
> 补跑结果见下文“补跑结果”一节。

- 仓库：https://github.com/neovim/neovim
- 版本：master（nightly），commit `ce8cd8c`，Apache-2.0
- Star：104,366（队列核实值）
- 规模（实测统计）：`src/` + `runtime/` + `test/` 共 1,387 个 C/H/Lua 文件；
 `src/nvim/` C 代码约 338,000 行（218 个 `.c` 文件），`runtime/lua/vim/` Lua 标准库
 约 89,000 行；功能测试 491 个 `*_spec.lua`（`test/functional/` 下 23 个子目录），
 另有 `test/unit/`、旧 Vim 测试 `test/old/`、基准 `test/benchmark/`。

## 补跑结果（2026-12-11 20:46–21:00，离线期间；与 #4/#7/#11/#14/#16/#20/#23/#25/#29/#32/#36/#37/#42/#47/#48 同一先例）

- **构建**：`make CMAKE_BUILD_TYPE=RelWithDebInfo DEPS_BUILD_DIR=$HOME/tmp-build/nvim-deps -j4`
 一次通过，约 6 分钟；二进制 32 MB（RelWithDebInfo），`NVIM v0.14.0-dev-ce8cd8c`，
 LuaJIT 2.1.1795877850。依赖默认下载到 `.deps/`（libuv、LuaJIT、luv、tree-sitter 0.27.2、
 unibilium、utf8proc 等），走沙箱出口代理下载成功。
 唯一额外装的系统包是 `lua5.1`（apt）：configure 时代码生成器要一个 Lua 5.1 兼容解释器，
 本机原本没有（`ninja` 也没有，但 Makefile 默认用 GNU Make，够用）。
 注意：直接 `cmake -S . -B …` 配不出来——缺系统 Luv，走顶层 `make`（先编 bundled 依赖）才是正路；
 构建形态仍是 repo 内 `build/`（Makefile 写死），依赖目录改到了 `$HOME/tmp-build/nvim-deps`。
- **自写验证**（`50-neovim/verify/test_nvim_verify.py`，pynvim 驱动，9 项断言）：**9/9 全过**。
 覆盖清单 8 项全部：`--version` 含 `NVIM v` 与 LuaJIT；headless 下 `vim.fn.api_info().functions`
 共 263 个（分析时粗略 grep 数的“约 200 个”低估了）；`--embed` 下 msgpack 往返
 （`nvim_eval("1+2")==3`、buf set/get lines）；`--headless --listen` + 第二进程
 `--remote-expr "7*6"` 返回 42；`:terminal echo hi` 有输出；Treesitter 打开 Lua 文件
 `get_parser(0, "lua")` 解析出根节点含 `chunk`；LSP 用自写假 stdio 服务器
 （`verify/fake_lsp_server.py`）实测握手：收到格式正确的 `initialize` 请求帧
 （`processId`、`rootUri`、`capabilities`、`clientInfo: {name: "Neovim", version: "0.14.0-dev+ce8cd8c"}`），
 随后 `initialized` 通知，退出时 `shutdown`。
 另实测：无头启动约 0.07–0.10 秒。
- **上游功能测试（精选 3 个文件，`TEST_FILE` + `cmake --build build --target functionaltest`）**：
 `api/buffer_spec.lua` **189/189** 通过；`api/vim_spec.lua` 426 个跑了、424 通过、
 2 跳过（都是 Windows 专属：spellfile 路径 Windows 分隔符、8.3 短文件名）；
 `api/extmark_spec.lua` **119/119** 通过。合计 **734 跑、732 通过、2 跳过、0 失败**。
- **上游单元测试（`cmake --build build --target unittest`）**：**818 通过、4 失败、7 跳过**
 （共 829）。4 个失败全在 `users` 模块（`os_get_usernames`/`os_get_username`/
 `os_get_uname`/`os_get_userdir`）：沙箱以 root（uid 0）跑，`USER`/`LOGNAME` 为空、
 `$HOME` 与 passwd 里的 `/root` 对不上；已证实——
 `USER=root LOGNAME=root HOME=/root` 下单跑 `test/unit/os/users_spec.lua` **8/8 全过**，
 纯环境原因，不是库 bug。7 个跳过是测试自身设计跳过（vterm 5 个、typval 1 个、
 fs `os_fchown` Windows 相关 1 个）。
- 两个自写测试时踩的坑（都是我这边的问题，已修正，库行为正确）：
 1. `vim.api.nvim_get_api_info` 在 0.14-dev 里已不存在（改用 `vim.fn.api_info()`，263 个函数）；
 2. 构建树二进制默认去 `/usr/local/share/nvim` 找 runtime（没装），须设 `VIMRUNTIME=$PWD/runtime`，
 否则 `vim.treesitter` 等 Lua 标准库加载不到；LSP 假服务器路径一开始拼错了
 （拼进了克隆目录），导致握手收不到，修正后一次通过。

## 一句话

**Neovim 不是“Vim 的一个分支”，而是把 Vim 重构成一台“无头编辑服务器”：C 核心只负责
文本状态机与事件循环，一切界面（包括自带的终端 UI）都是通过 msgpack-RPC 挂在外面的
客户端；Lua 是内置的二等公民语言，LSP、Treesitter、诊断、补全这些现代 IDE 能力
全是标准库里的纯 Lua 插件，不是核心功能。**

## 核心理解

### 1. 启动即分叉：TUI 也是 RPC 客户端

`main()`（`src/nvim/main.c:255`）的流程颠覆直觉：

- 先 `event_init()`、`early_init()`、解析命令行、`nlua_init()` 初始化 LuaJIT；
- 再判断形态：`--embed`（stdio 当 RPC 通道）、`--headless`、`--listen <addr>`、
 还是交互终端；
- **交互模式下默认不直接画界面**：`ui_client_start_server()` 重新以 `--embed`
 启动一个子进程当 nvim server，当前进程变成 UI 客户端，`ui_client_run()` 接管
 （`ui_client.c` 开头注释：“Nvim's own UI client, which attaches to a child
 or remote Nvim server”）。

也就是说，你在终端里看到的 Neovim，进程结构上就是“server + client”：
server 是无头核心，client 是 TUI；远程 GUI（Neovide、goneovim、VSCode 插件）
走同一条路，只是换个客户端。`--embed` 不是调试用的旁门左道，而是架构的正门。

### 2. 事件循环：libuv + 三层队列

`event/loop.c`：`Loop` 结构 = 一个 `uv_loop_t` + 三个 MultiQueue：

- `events`：主队列，`loop_on_put` 回调驱动；
- `fast_events`：`events` 的子队列，给 `api-fast` 函数（见下）用；
- `thread_events`：带互斥锁的跨线程队列，`uv_async` 唤醒。

`loop_uv_run()` 明确拒绝重入：`loop->recursive++` 后 `abort()`。`state_enter()`
（`state.c`）是编辑器主循环：Vim 本质上是一台输入驱动的状态机（更准确是下推自动机，
因为模式切换要压栈），每个模式（normal/insert/cmdline/terminal）各有一套
`{enter, check, execute}`；Neovim 的改动是把“等一个键”换成“等一个事件”——
`read_next_event()` 由 libuv 实现，RPC 请求、job 回调、定时器和键盘输入在同一个
循环里排队。历史包袱：状态机没准备好收任意事件，所以异步事件先伪装成一个特殊键，
状态收到后只刷新屏幕。

`os_breakcheck()` 定期检查中断；`api-fast` 函数（`dev_arch.txt`）是被标记为
“可抢占调用”的 API：自包含、不改全局状态、不跑用户代码，可在 `uv_run()` 回调里
直接执行——这是 RPC 能在事件循环里安全着陆的前提。反之，表达式求值、通配符展开
（会跑 shell）一律不是 fast。

### 3. API 与 UI 事件：代码生成即契约

`src/nvim/api/`（`vim.c`、`buffer.c`、`window.c`、`tabpage.c`、`autocmd.c`、
`extmark.c`、`ui.c`、`options.c`、`command.c`、`events.c`……）约 200 个
`nvim_*` 函数，是**唯一**被承诺稳定的编程接口。关键机制是代码生成：

- UI 事件定义在 `src/nvim/api/ui_events.in.h`（不直接编译），由
 `src/gen/gen_api_ui_events.lua` 生成包装函数与元数据（`api_info().ui_events`）；
- 同理 `src/gen/` 下有 `gen_api_dispatch.lua`、`gen_api_metadata.lua`、
 `gen_options.lua`、`gen_ex_cmds.lua`、`gen_eval.lua` 等二十多个 Lua 生成器，
 负责分发表、选项表、Ex 命令表、事件表的生成；
- 加新 API 函数要同步 bump `NVIM_API_LEVEL`。

UI 事件本身是“打包进一个 `redraw` 通知里的 RPC 事件”，也可以进程内监听
（`vim.ui_attach()`）。渲染模型是**网格（grid）**：`grid.c`/`grid_defs.h` 的
`ScreenGrid` 是单元格矩阵，`drawscreen.c` → `win_update()` → `win_line()` 逐行画；
UI 收到的是 `grid_line`、`grid_cursor_goto`、`grid_scroll` 这类增量事件，而不是
整屏重绘。`ui_compositor.c` 负责多层 grid（浮动窗口）的合成。

### 4. 文本模型：memline + marktree + extmark

- 缓冲区文本存在 `memline.c` 的“行段树”里（`ml_find_line` 是核心思想），
 不是简单的行数组；`memfile.c` 是其磁盘换页层（swap 文件机制的底座）。
- 位置跟踪靠 `marktree.c`：extmark 是“跟着编辑走的位置标记”，decoration
 （`decoration.c`）把高亮、虚拟文本、sign、conceal 挂在 extmark 上；
 marktree 节点会统计装饰种类（`MetaIndex`），调用方可以跳过没有装饰的行。
- 新功能 multicursor（`mcursor.c` + `runtime/lua/vim/_core/mcursor.lua`）就是
 一组 extmark：每个副光标是一个 extmark，CmdAtom（用户动作的语义单元，如 `dl`、
 一次 insert 会话）按“时钟边沿”在每个光标处重放；重放优先用 RHS（解析后的键）
 而不用 LHS（用户原始输入），因为 RHS 失败时只会“少做”（一个 `u` 能撤回），
 LHS 失败可能“多做”且撤不回。

### 5. Lua：两层——C 里的执行器 + runtime 里的标准库

- C 侧 `lua/executor.c`：全局 `lua_State *global_lstate`，`nlua_init()` 在
 `main()` 里很早就调用；`nlua_pcall`/`nlua_fast_cfpcall` 等是 C↔Lua 的调用约定；
 `lua/treesitter.c` 是 C 侧的 Treesitter 绑定，`lua/converter.c` 管
 Vimscript typval 与 Lua 值之间的转换。
- Lua 侧按 `dev_arch.txt` 分四处：
 1. **插件**（`runtime/plugin/` opt-out、`runtime/pack/dist/opt/` opt-in）——
 非核心功能，正确模型是插件而非 `vim.*`；
 2. **Stdlib**（`runtime/lua/vim/`，懒加载）：`vim.lsp`、`vim.treesitter`、
 `vim.diagnostic`、`vim.filetype`、`vim.iter`、`vim.fs`、`vim.keymap`……
 约 89,000 行；
 3. **Core**（`runtime/lua/vim/_core/`）——编译进二进制、启动必需的内部模块，
 只能在主线程用；
 4. **Shared**（`vim/_core/shared.lua`）——纯 Lua，可在测试 runner 与工作线程用。
- 新 Ex 命令 / Vimscript 函数优先全 Lua 实现（`dev_arch.txt` 的三档偏好）：
 全 Lua > C 调 `nlua_call_typval` > 纯 C。理由是 Lua 调用方走 `vim.fn.xx()` 快捷
 路径时可以跳过 Vimscript↔Lua 桥；Vimscript 调用方才经过 `lua_wrapper` 转换。
- 选项、Ex 命令、事件、Vimscript 函数、v: 变量全是 **Lua 数据文件**：
 `options.lua`、`ex_cmds.lua`、`auevents.lua`、`eval.lua`、`vvars.lua`——
 定义即数据，生成器读它们产出 C 表。

### 6. Treesitter 与 LSP 的位置：都在 Lua 侧，不在 C 核心

- Treesitter 核心库 v0.27.2 是依赖（`cmake.deps/deps.txt` 的 `TREESITTER_URL`），
 另附带 C/Diff/Lua/Vim 四个语法包；C 侧只有薄绑定（`lua/treesitter.c`），
 真正的 `vim.treesitter`（`languagetree.lua`、`query.lua`、`highlighter.lua`、
 `language.lua`）全是 Lua；高亮、折叠、缩进、文本对象都由 TS 查询驱动，
 取代了传统的 `:syntax` 正则高亮。
- LSP 客户端是**纯 Lua**（`runtime/lua/vim/lsp/`：`client.lua`、`rpc.lua`、
 `protocol.lua`、`handlers.lua`、`diagnostic.lua`、`completion.lua`、
 `semantic_tokens.lua`、`inlay_hint.lua`、`codelens.lua`……）：
 `rpc.lua` 的 `M.start(cmd, ...)` 用 stdio 启动语言服务器进程，
 按 `Content-Length: …\r\n\r\n` 帧格式收发 JSON-RPC；`vim.lsp` 只负责
 协议与客户端框架，语言服务器本身是外部进程。诊断（`vim.diagnostic`）与
 补全是独立模块，LSP 只是诊断/补全的其中一个生产者。
- 结论：C 核心不管“语言智能”，只提供 extmark、API、事件循环、RPC；
 智能全在 Lua 侧用这四样拼出来。这是 Neovim 相对 Vim 最大的架构取舍。

### 7. 依赖与构建

- 构建：CMake（`Makefile` 是便捷包装），`make CMAKE_BUILD_TYPE=RelWithDebInfo`；
 依赖默认下载到 `.deps/`（`cmake.deps/` 子工程）；也支持 Zig 构建
 （`build.zig`、`build.zig.zon`）与 WASM 目标（`src/wasm/`，带 `msgpackrpc.js`）。
- 关键依赖（`cmake.deps/deps.txt`）：libuv 1.53.0、LuaJIT（另有 Lua 5.1.5 备选）、
 luv 1.53.0-1（libuv 的 Lua 绑定）、tree-sitter 0.27.2、unibilium 2.1.4（terminfo
 解析）、utf8proc 2.12.0、gettext、libiconv；另有 fork 后“自有”的 vterm
 （终端模拟器）与 `tui/termkey/`，以及同步上游的 vendored 代码
 （`src/mpack/` msgpack、`src/cjson/`、`src/lpeg/`、`src/xdiff/`）。
- 测试：`test/functional/`（491 个 `*_spec.lua`，Lua 写的黑盒测试，跑真实 nvim
 子进程）、`test/unit/`（C 单元测试）、`test/old/`（从 Vim 继承的旧测试）、
 `test/benchmark/`；测试 harness 会在 nvim 实例间传 Lua 闭包（仅同构建实例间
 可行，LuaJIT 字节码不可跨版本，upvalue 只限 msgpack 可序列化值）。

### 8. 与 Vim 的对照

| 维度 | Vim | Neovim（本版） |
|---|---|---|
| 进程模型 | 单进程，UI 内嵌 | server + client，TUI 也是 RPC 客户端 |
| 扩展语言 | Vimscript 为主，if_lua/if_python 是外挂 | LuaJIT 内置，`vim.*` 标准库；Vimscript 保留兼容，`if_lua` 兼容明确不是目标 |
| 异步 | job/timer 有限 | libuv 事件循环 + 多队列，RPC/job/定时器同循环 |
| 外部交互 | 终端 UI 唯一 | msgpack-RPC API（`vim.fn.api_info()` 核对：263 个 `nvim_*`）+ `--embed`/`--listen`，任意语言可写客户端/GUI |
| 语言智能 | `:syntax` 正则 + ctags | Treesitter（增量解析）+ 内置 LSP 客户端（纯 Lua） |
| 状态持久化 | viminfo | shada（msgpack 格式，`shada.c`） |
| 配置目录 | `~/.vim` | XDG（`stdpath()`，`os/stdpaths.c`） |
| 同步上游 | — | 持续合 Vim 补丁，commit 带 `vim-patch:` 标记（本版顶 commit 即 `vim-patch:9.2.1511`） |
| 许可证 | Vim 慈善许可证 | Apache-2.0（自 b17d96 起的新贡献；Vim 抄来的部分保留原标记） |

### 9. 自研工具的启示

- **“无头核心 + RPC”是最彻底的解耦**：Neovim 把“编辑”与“显示”彻底分开后，
 GUI、测试、自动化全成了同一协议的不同客户端。下载器若照搬：核心只管任务状态机
 与传输，UI（CLI/TUI/Web）全是 RPC 客户端，测试直接调 API 不用起界面。
- **“定义即数据 + 生成器”**：选项/命令/事件/API 全是 Lua 数据文件 + 生成器产表，
 新增功能先改数据再生成，文档与代码同源（`gen_vimdoc.lua` 直接生成帮助文档）。
 这比手写分发表 + 手写文档的模式省掉整整一类不一致 bug。
- **“核心只给原语，智能放脚本层”**：extmark + API + 事件循环是原语，
 LSP/TS/诊断是 Lua 插件。核心保持小、可测，生态演进不用动核心。
 对照 #14 libuv：libuv 只给事件循环，Neovim 在它上面又搭了一层编辑器事件循环；
 对照 #46 tokio：tokio 的运行时 + 任务模型与这里的 `Loop` + MultiQueue 是
 同一类设计，只是语言与场景不同。

## 诚实缺口（补跑后更新）

- 全量功能测试只跑了 3 个文件（734 个用例），其余 488 个 `*_spec.lua` 没跑；
 `test/old/` 的旧 Vim 测试、`test/benchmark/` 没跑。
- 以下细节仍只扫了清单或文件头，未逐行读完：`drawscreen.c`/`drawline.c` 的具体渲染路径、
 `memline.c` 行段树的分裂/合并、`undo.c` 的 undo 树、`regexp.c` 的正则引擎、`terminal.c`
 内嵌终端模拟器、`channel.c`/`job` 的进程管理细节、Lua 侧 `vim._core` 各模块。
- 交互式 TUI 没人工打开过（`--embed` + RPC、`--listen` + `--remote`、集成测试的
 机器人按键覆盖了同一条路）；`:terminal` 只在 headless 下测了回显。
- 没测大文件/大仓库下的内存占用；没实测 `--listen` 的 TCP 形态（只测了 Unix socket）。
- API 函数总数已用 `vim.fn.api_info()` 核对为 **263 个**（分析时的“约 200 个”是低估）。

## 补跑清单（留给以后批量重跑）——2026-12-11 已全部执行，结果见上文“补跑结果”

按 2026-12-11 17:35 定的规矩：被拦的攒批统一批准后、再重跑。
实际执行与清单有两处出入（已如实记录）：构建走顶层 `make` 而非直接 `cmake -S .`
（后者缺系统 Luv 配不出来），且先 `apt install lua5.1` 补了代码生成器要的解释器；
依赖目录与构建目录：`DEPS_BUILD_DIR=$HOME/tmp-build/nvim-deps`，主构建仍是 repo 内 `build/`
（Makefile 写死）。构建时须设 `VIMRUNTIME=$PWD/runtime` 才能找到 Lua 标准库。

```sh
cd ~/github-lab/neovim
make CMAKE_BUILD_TYPE=RelWithDebInfo DEPS_BUILD_DIR=$HOME/tmp-build/nvim-deps -j4 # ✅ 一次通过，约 6 分钟
VIMRUNTIME=$PWD/runtime ./build/bin/nvim --version # ✅ NVIM v0.14.0-dev-ce8cd8c，LuaJIT 2.1
```

自写验证（8 项，`50-neovim/verify/test_nvim_verify.py` + `fake_lsp_server.py`，pynvim 驱动，
venv 在 `~/tmp-build/nvim-venv/`）：

1. `--version` 输出含 `NVIM v` 与 LuaJIT；—— ✅ `NVIM v0.14.0-dev-ce8cd8c`，LuaJIT 2.1.1795877850
2. `--headless` 下能列 API；—— ✅ `vim.fn.api_info().functions` 共 263 个
 （原清单写的 `vim.api.nvim_list_apis()` 不存在，0.14-dev 里 `nvim_get_api_info`
 也已移除，改用 `vim.fn.api_info()`）
3. `--embed` 下用 msgpack 客户端（pynvim）发
 `nvim_eval` 与 `nvim_buf_set_lines`/`nvim_buf_get_lines` 往返；—— ✅ 全过
4. `nvim --headless --listen /tmp/nvim.sock` 后第二进程 `--remote` 连上；—— ✅
 `--remote-expr "7*6"` 返回 42（socket 在 `$HOME/tmp-build/nvim-verify/` 下）
5. 内嵌终端 `:terminal` 跑 `echo hi` 有输出；—— ✅
6. Treesitter：开一个 Lua 文件，`vim.treesitter.get_parser(0, "lua")` 能解析；—— ✅
 根节点 sexpr 含 `chunk`（`:InspectTree` 未单独跑，解析本身已证实）
7. LSP：用 `vim.lsp.start` 挂一个假的 stdio 服务器，确认
 `initialize` 握手帧格式正确；—— ✅ 自写假服务器（非 `cat` 占位）收到完整
 `initialize` 帧 + `initialized` 通知，退出时 `shutdown`
8. `make test` 精选范围：`TEST_FILE=test/functional/api/buffer_spec.lua` 等
 2–3 个功能测试文件（全量 491 个文件太慢，跑精选）。—— ✅ 跑了 3 个文件：
 buffer_spec 189/189、vim_spec 424 通过 + 2 跳过（Windows 专属）、extmark_spec 119/119；
 另加单元测试 818 通过、4 失败（root 环境原因，已证实）、7 跳过

## 记录位置

- 分析记录 + 补跑结果：本文件 `github-lab/50-neovim/README.md`
- 自写验证：`github-lab/50-neovim/verify/test_nvim_verify.py`（9/9 全过）、
 `github-lab/50-neovim/verify/fake_lsp_server.py`（假 LSP 服务器）
- 克隆：`github-lab/neovim/`（`--depth 1`，master，commit `ce8cd8c`，构建后
 `git status` 干净；构建产物在 repo 内 `build/`、依赖在 `$HOME/tmp-build/nvim-deps/`）
- 台账：`github-lab/PROGRESS.md`（由主 agent 统一改，#50 计入后应为 52/100）
