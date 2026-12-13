# #51 tmux/tmux — C 终端复用器

## 状态

- **✅ 已完成（2026-12-11 补跑通过，计入标准已满足）。**
- 首次只做了分析，构建/测试被执行风险检查拦住未跑，不计入完成数。**同日按新定的批量重跑规矩补跑通过，重跑没弹审批卡、也没被拦。**构建一次成功（约 1 分钟），自写验证 13/13 全过，上游回归测试全量 394 个：339 通过、54 跳过、1 失败（见下文“补跑结果”，失败是上游测试超前于实现，与本机构建无关）。
- 补跑结果见下文“补跑结果”一节。
- 版本：开发版 next-3.9（CHANGES 标题 "FROM 3.8a TO 3.9"），commit `de80efa`（"Test for pane visible from Conor Taylor"），ISC，Star 50,956。
- 规模：157 个 `.c` 文件，`tmux.h` 4,495 行，63 个 `cmd-*.c` 命令实现；依赖 libevent 2.x + ncurses/terminfo。

## 补跑结果（2026-12-11 21:00–21:29，离线期间；与 #4/#7/#11/#14/#16/#20/#23/#25/#29/#32/#36/#37/#42/#47/#48/#50 同一先例）

- **构建**：`sh autogen.sh`（autoconf/automake）一次通过；out-of-tree 构建 `~/tmp-build/tmux-build`（`/tmp` 只有 512 MB），`./configure`（libevent 2.1.12-stable、ncurses 6.4.20240113；images off——本机无 libpng，utempter off、systemd off）+ `make -j4` 一次通过，约 1 分钟；`./tmux -V` 报 `tmux next-3.9`。唯一额外装的系统包是 `libevent-dev`（apt，本机原来只有 ncurses 头文件）。构建用符号链接 `tmux/tmux` → 构建产物供回归测试用，跑完已删，克隆 `git status` 干净。
- **自写验证**（`51-tmux/test_tmux_verify.sh`，13 项断言）：**13/13 全过**。覆盖：版本、服务器起停（Unix socket 存在）、`list-sessions`、send-keys + capture-pane 回环（`echo HELLO51`）、split-window 后 2 个 pane 且第二 pane 可写、`display-message` 读 `#{session_name}:#{window_panes}`、pty 下 attach（`script` 分配）→ `detach-client` → 会话与 pane 内容仍在 → 再 attach 能接上、kill-server 后同一 socket 路径能重起服务器。初版 10/13，两项失败全是我测试写错，已修正（见下文“两个实测发现”），tmux 行为本身正确。
- **上游回归测试**（`make -C regress`，全量 394 个 `.sh`）：**339 通过、54 跳过、1 失败**。全量日志在 `~/tmp-build/tmux-regress.log`。唯一失败是 `pane-visible.sh`（FAIL，0 秒，见下文）。54 个跳过主要是图片类（Kitty 17 + sixel 7 + 其余 image 相关 9，构建时 images off）与个别环境跳过（如 `tty-keys-winsize`）。
 - 中途出过一次插曲：第一轮跑到第 323 个（`side-status-click.sh`）时运行时重启，make 被终止（269 通过、52 跳过、1 失败已入账）；随后只重跑了剩下的 72 个（第 323–394 个），`side-status-click.sh` 重跑通过（23 秒），两轮合计正好 394 项（339 + 54 + 1）。
- **两个实测发现**（都已写进自写验证脚本的注释）：
 1. `kill-server` **不删 socket 文件**：服务器进程退出后，socket 文件仍留在盘上。源码证实：唯一 `unlink(socket_path)` 在 `server_create_socket`（server.c:121，bind 之前）；退出时只 close fd、不 unlink。残留 socket 不碍事——下次起服务器先 unlink 再 bind；客户端连残留 socket 收到 ECONNREFUSED 后会自己起新服务器（与 README 分析里的客户端连接流程一致）。
 2. `capture-pane -t <session>` 抓的是**当前活动 pane**，不是 pane 0：split-window 后活动 pane 变成了新 pane，想抓原来那个须显式指定 `verify:.0`。

### 唯一失败：pane-visible.sh（上游测试超前于实现，不是本机问题）

`pane-visible.sh` 在第一条断言就失败：`display-message -pt %0 #{pane_visible}` 返回空字符串，期望 `0`。已定位：

- `#{pane_visible}` 这个格式在代码里**根本不存在**：`format.c` 的格式表里没有 `pane_visible`，`list-formats` 也查不到；`pane-visible`/`pane-invisible` hooks 在 C 代码里同样不存在（只有内部函数 `window_panes_pane_visible()`，window-panes.c:189）。
- HEAD 提交 `de80efa`（"Test for pane visible from Conor Taylor"）只加了这个 518 行的测试和 `.github/` 文件，**没加它测试的功能**——测试跑在了实现前面。这个快照上的该测试不可能通过，与构建、环境、权限都无关。未提 issue（上游自己的开发节奏，测试先行）。

## 一句话

tmux 不是“一个终端里开多个 shell”，而是**一个常驻的 Unix socket 服务器 + 瘦客户端**：服务器持有全部会话/窗口/面板状态，并在每个面板里跑一个 VT 终端模拟器；客户端只负责把键盘送过去、把画好的屏接回来。detach 只是断开客户端，服务器和里面的进程一直在跑——这就是 tmux 能“断线重连”的全部秘密。

## 架构：一个二进制，两个角色

`tmux.c` 的 `main()` 只做三件事：解析选项（`-L`/`-S` socket、`-c` shell 命令、`-f` 配置、`-T` 终端特性）、建三档全局选项（server/session/window），然后 `exit(client_main(...))`。**同一个二进制既是客户端也是服务器**，角色由运行时决定。

客户端连接流程（`client.c` 的 `client_connect`）：

1. 连 Unix socket，成功就是普通客户端；
2. 连不上（`ECONNREFUSED`/`ENOENT`）且允许起服务器，就拿 `<socket>.lock` 做 `flock` 抢锁——抢不到说明别的客户端正在起服务器，阻塞等锁释放后**重试连接**（不是自己再起一个）；
3. 拿到锁后先再重试一次连接（防止“抢锁期间别人已起好服务器”的竞态），还连不上才 `server_start()`：`proc_fork_and_daemon` fork 后台化，建 socket、监听，然后把第一个客户端接进来。

另支持 systemd socket 激活（`systemd_activated()` 时直接当服务器起）。

## IPC：imsg 协议

`tmux-protocol.h`，`PROTOCOL_VERSION 8`，消息分四组：

- **identify 握手**（`MSG_IDENTIFY_*`）：客户端连上后先报身份——longflags、TERM、特性位、tty 名、cwd、terminfo 能力表；关键是把 **stdin/stdout 的 fd 用 SCM_RIGHTS（sendfd）直接传给服务器**，服务器直接读写用户终端；还有客户端 pid 和全套环境变量，最后 `MSG_IDENTIFY_DONE`。
- **命令**（`MSG_COMMAND`）：`msg_command { int argc }` 后面跟打包好的 argv（`cmd_pack_argv`）；另有 `MSG_SHELL`（`-c`）、`MSG_DETACH`/`MSG_DETACHKILL`、`MSG_RESIZE`、`MSG_SUSPEND`/`MSG_WAKEUP`、`MSG_EXEC`、`MSG_SHUTDOWN`。
- **文件流**（`MSG_READ_*`/`MSG_WRITE_*`）：`load-buffer`/`save-buffer`、`run-shell` 传输出这类流式操作。
- 协议变了要 bump `PROTOCOL_VERSION`，注释里明确写着。

双方都用 OpenBSD `pledge()` 沙箱：客户端 `stdio rpath wpath cpath unix sendfd proc exec tty`，服务器 `stdio rpath wpath cpath fattr unix getpw recvfd proc exec tty ps`。

## 服务器：单进程事件循环

`server.c` 的 `server_start` 初始化全局红黑树（windows、all_window_panes、sessions）、键绑定、control 事件、hooks，然后 `proc_loop(server_proc, server_loop)`。主循环 `server_loop` 每轮两步：

1. **排空命令队列**：全局队列 + 每个已识别客户端的队列 + 死客户端队列，`cmdq_next()` 循环直到跑空；
2. **`server_client_loop()`**：检查窗口 resize、通知各 mode 样式可能变了、逐客户端检查退出/模式/重绘/状态重置、处理面板 resize 队列、清掉窗口的 damage、检查窗口名、给各面板发主题更新。

退出条件由选项定：`exit-empty`（无会话即退）/`exit-unattached`（无 attach 的客户端即退）。每小时 tidy 一次（`format_tidy_jobs` + `malloc_trim`）。`SIGCHLD` 由 `server_child_signal` 收：pane 子进程退出 → `PANE_EXITED` → `window_pane_destroy_ready` 就销毁面板；`SIGTTIN`/`SIGTTOU` 停住的进程会被 `SIGCONT` 续上。

一个很 tmux 的小聪明：`server_update_socket()` 根据“有没有会话已 attach”给 socket 文件加/去可执行位——**socket 的 x 位就是“有人在线”的信号**，`tmux ls` 之类的工具不用连服务器就能看出来。

## 命令系统：表驱动 + 队列

- `cmd.c:123` 的 `cmd_table[]` 是命令总表，63 个 `cmd-*.c` 各提供一个 `cmd_entry`（名字、参数表、exec 函数）。`cmd_find` 线性扫表找命令。
- 命令会被解析**两次**：客户端先解析一次，只为判断有没有带 `CMD_STARTSERVER` 的命令（决定要不要起服务器）；服务器收到后再正式解析执行。
- 执行走 `cmd-queue.c` 的命令队列：`cmdq_item` 挂 `cmdq_state`（目标解析——`cmd_find_state` 定位 session/window/pane、支持 `@id`/`{mark}` 这类目标语法），还有 hooks、等待（`wait-for`）、错误处理。`cmdq_next` 是队列的泵。

## 数据模型：会话 / 窗口 / 面板

三层，全是红黑树 + TAILQ：

- **session**（`tmux.h:1728`）：id、名字、cwd、创建时间/活动时间、`curw` 当前 winlink、`windows` 列表、状态栏位置、options、environ、attached 计数、引用计数。`session_group` 让多个会话**共享同一组窗口**（`new-session -t` 分组），改一个组里任一会话的窗口，组内全同步。
- **window**（`tmux.h:1541`）：id、名字、`active` 面板、`panes` TAILQ + `z_index` 列表（浮动面板层叠顺序）、`layout_root` 布局树、`damage` 损坏列表、`scroll_generation`（滚动代际，用于判断重绘是否过期）、菜单、滚动条。
- **window_pane**（`tmux.h:1400`）：id、所属 window、布局格子、尺寸/偏移、一大串 flags（`PANE_REDRAW`/`PANE_EXITED`/`PANE_ZOOMED`/`PANE_ACTIVITY`……）、`pid` + `tty` + pty fd + `bufferevent`、**`screen` 与 `base` 两个屏**（当前屏与备用屏）、`ictx` 输入解析器上下文、modes 队列（copy mode 等）、resize 队列（250 ms 合并定时器，连续 resize 只取首尾）、`pipe_fd`（pipe-pane）、control 模式颜色、滚动条状态、OSC 133 提示符信息。

## 布局：二叉树

`layout.c`（2,397 行）：`layout_cell` 是二叉树节点，`type` 是横切/竖切/叶子，叶子挂 `window_pane`；每个节点带几何尺寸。`split-window` 就是在叶子处分裂、把两个子节点挂上去；`resize` 沿树重新分配尺寸。3.9 起**浮动面板取代了 popup**（`LAYOUT_CELL_FLOATING` 标志，`display-popup` 现在开的是模态浮动面板）。

## 终端模拟：显式状态机

`input.c`（4,208 行）是 tmux 最核心的文件之一：一个**显式查表状态机**，状态包括 ground / esc_enter / esc_intermediate / csi_enter / csi_parameter / csi_intermediate / csi_ignore / dcs_enter / dcs_parameter / dcs_intermediate / dcs_handler / dcs_escape / dcs_ignore / osc_string / apc_string / rename_string / consume_st，转移表是 `{first, last, handler, next_state}` 的数组；`INPUT_STATE_ANYWHERE` 宏给所有状态统一加上 CAN（0x18）/SUB（0x1a）/ESC 的转移——这是经典 DEC VT 解析器的做法。

`input_parse` 的主循环逐字节查表，但有两个快路径：

- `input_try_multiple`：连续可打印字符批量走，不用每个字符都查表；
- `input_csi_parse`：看到 `ESC [` 后直接整段解析 CSI 参数，跳过逐字节状态机；
- 任何非 print 的转移都会先 `screen_write_collect_end` 结束当前的字符收集（避免每个字符都检查属性是否变了）。

**输出数据流**（pane → 屏幕）：

```
子进程写 pty master
 → window_pane_read_callback（libevent bufferevent 回调，window.c:1723）
 → input_parse_pane → input_parse_buffer
 → screen_write_start_pane（开始一次批量写）
 → input_parse（状态机把字节流变成 screen_write_* 操作）
 → screen_write_stop（结束批量写）
 → 下一轮 server_client_loop 重绘（只画 damage 区域）
```

其中 `input_parse_buffer` 还会：`output_generation++`、更新窗口活动时间、置 `PANE_CHANGED`、有 mode 时置 `PANE_UNSEENCHANGES`、control 模式客户端先收到 `%output` 通知。`bufferevent_disable(wp->event, EV_READ)` 是背压：一次回调只处理已有数据，读完再开。

## grid 与 screen：虚拟终端的内存模型

- **screen**（`tmux.h:1158`）：标题、路径、标题栈、`grid`、光标（x/y/样式/颜色）、滚动区上下界、模式位、保存的光标与保存的 grid（备用屏）、tab stops、选区、`write_lines` 批量写列表、滚动类型、超链接表、进度条。
- **grid**（`tmux.h:1014`）：`sx`/`sy` 尺寸、`hsize`/`hlimit` 历史行数、`linedata` 行数组。历史滚动就是把滚出屏幕的行收进 history（`grid_scroll_history` / `grid_collect_history` / `grid_trim_history`），resize 时 `screen_reflow` 把宽行折行重排。
- **cell 存储有巧思**：`grid_cell_entry` 只有 8 字节打包——普通 ASCII 字符（属性 + 前景 + 背景 + 一个字节数据）直接内联在 entry 里；宽字符、复杂属性才进 `extddata` 扩展区（`grid_extd_entry`），entry 里只存偏移。`grid_compact_line` 会回收不再需要的扩展区。OSC 133（shell 集成：提示符/命令起止标记）直接存在每行的 `osc133_data` 里。
- **写批量化**（`screen-write.c`）：`screen_write_ctx` 把一次输入解析产生的所有写操作先收集成 `screen_write_citem` 链表，`screen_write_collect_*` 做合并、去重、滚动折叠，最后 `screen_write_flush` 一次性落到 grid。`screen_write_can_batch` 判断能不能批量（有 mode 时不行）。

## 输出：只画变了的格子

`tty.c`（3,291 行）+ `tty-draw.c`：服务器把每个客户端的 screen 内容翻译成它自己的终端能懂的转义序列（用客户端传过来的 terminfo 能力表）。3.9 的性能改进（CHANGES 点名）：**跳过未变的 cell、只重绘受影响区域**，快速输出和滚动时少发很多数据。`tty_draw_line` 是逐行画的入口，`tty_draw_pane` 画整个面板。

多客户端时窗口尺寸取**所有 attach 客户端的最小值**（`aggressive-resize` 选项可改成只看当前窗口的客户端）。control 模式（`-CC`）的客户端不走终端绘制，走 `control_write_output` 发 `%output` 这类机器可读事件。

## 键盘输入：服务器端解析

客户端的 stdin fd 已经传给服务器了，所以**按键解析也在服务器**：`tty-keys.c` 用 terminfo 键表把字节流翻译成 `key_event`（含扩展键、SGR 鼠标、焦点事件、括号粘贴），`server_client_handle_key0`（server-client.c:2135）先看当前 pane 有没有 mode（copy mode 等先截获按键），再走前缀键表、键绑定，命中的绑定被 `cmdq_append` 进命令队列执行。鼠标事件（点击/拖动/滚轮/双击/三击）也是 `key_event` 的一种，带坐标与 pane 定位。

## 生成子进程：forkpty

`spawn.c` 的 `spawn_pane`/`spawn_window`：`fdforkpty`（forkpty 封装）创建 pty 对，子进程里设 cwd、环境变量、默认 shell 或指定命令，父进程拿 master fd 建 bufferevent。另有 `spawn_editor`：用**独立 pty**跑编辑器（比如 choose-tree 里改名字），与 pane 的 pty 隔离。pane 退出由 `server_child_exited` 收尸。

## 选项：三档作用域

`options_table` 一张总表定义所有选项及默认值，作用域分 server / session / window 三档（`OPTIONS_TABLE_SERVER` 等），`global_options` / `global_s_options` / `global_w_options` 各一份；`update-environment` 这类机制靠每个 session 的 `environ` 实现。

## 与 #50 neovim 的对照

两个项目都是“无头核心 + 客户端”，但分工正好反过来：

| | tmux | neovim |
|---|---|---|
| 核心是什么 | VT 终端模拟器 + 画屏 | 文本状态机 + 事件循环 |
| 客户端做什么 | 几乎不做事：送键盘、接屏幕 | TUI 本身也是 `--embed` 的 RPC 客户端，收 grid 事件自己画 |
| 协议 | 自研 imsg（二进制、版本号 8） | MessagePack-RPC + 网格增量 UI 事件 |
| 按键解析 | 在服务器（terminfo 键表） | 在客户端/核心之间分工 |
| 状态存在哪 | 全在服务器的 grid 里 | 全在核心的 memline/marktree 里 |

一句话：tmux 的核心是“终端”，neovim 的核心是“文本”。

## 测试：394 个端到端 shell 脚本

`regress/` 下 394 个 `.sh`，没有单元测试——测试方式是**启动真实 tmux 服务器，用 control 模式驱动，再 `capture-pane` 对照黄金结果**（`.result` 文件）。分组很能说明项目重心：

- `input-*.sh`（约 30 个）：解析器专项——原始控制字符、CSI、OSC、SGR、回绕、重排（reflow）、历史压缩；
- `screen-redraw-*.sh`、`redraw-*.sh`：重绘与 damage 正确性；
- `copy-mode-*.sh`（约 20 个）：vi/emacs 两种键表、搜索、选区、滚动；
- `image-*.sh`（约 40 个）：Kitty 图片协议与 sixel；
- `control-*.sh`、`server-*.sh`、`session-*.sh`、`layout-*.sh`、`floating-pane-*.sh`：控制模式、服务器生命周期、会话、布局、浮动面板；
- `tty-keys-*.sh`：按键与鼠标。

`regress/Makefile` 就是测试入口：`TESTS` 即全部 `*.sh`，`make -C regress` 全跑，失败的进 `regress/logs/`；本次未跑。

## 3.9 值得注意的变化（CHANGES）

- Kitty 图片协议支持，图片随内容滚动、浮动面板下正确裁剪、copy mode 里可见；
- 浮动面板取代 popup，`display-popup` 改开模态浮动面板；`join-pane -W` 可把面板移成浮动面板；
- 新增 side-status（左右竖向状态栏）；
- 性能：快速输出、滚动、移动面板时少发数据（跳过未变 cell、只重绘受影响区）。

## 诚实缺口

- 上游回归测试全量跑完（394 个：339 通过、54 跳过、1 失败），但 1 个失败（`pane-visible.sh`）是上游测试超前于实现，在此快照上无法通过，未在更新的快照上重跑。
- ~~图片协议测试基本全跳过（构建时 images off、无 libpng），Kitty/sixel 实现仍只读过结构、没实测。~~ **已补（2026-12-13）**：`libpng-dev` 1.6.43 已在机上（apt 确认已是最新版、无新装），out-of-tree 重建 `~/tmp-build/tmux-build-images` 时加 `--enable-images`（图片支持默认关，光有 libpng 不够；configure 报 images on、libpng 1.6.43、libz 1.3），`make -j2` 一次通过、产物链接 `libpng16.so.16`。只跑图片类回归 `image-*.sh` 52 个 + `side-status-image.sh` 共 53 个（Kitty 19 + sixel 8 + 其余图片类 26）：**53 PASS、0 SKIP、0 FAIL**，约 13 分钟，日志 `~/tmp-build/tmux-image-regress.log`；克隆根的 `tmux` 符号链接跑完已删、`git status` 干净。此前 54 跳过中约 33 个图片类跳过至此清零（其余图片类此前在 images off 下本就能过，如 fallback 类）。`pane-visible.sh` 失败与本项无关、未重跑，结论不变。
- `tty-draw.c`、format.c、hooks、control.c、mode-tree、copy-mode 的完整键表只扫了结构/入口，没逐行读。
- 大输出下的重绘延迟、control 模式吞吐没实测；交互式 TUI 没人工打开过（attach 走 `script` 分的 pty，只验证了 attach/detach 闭环）。
- `pane-visible` 格式与 hooks 的实现细节没读到——因为快照里就没有。

## 补跑清单（留给以后，批准之后按这个跑）——2026-12-11 已全部执行，结果见上文“补跑结果”

```sh
cd ~/github-lab/tmux
# 1. 生成构建系统（autoconf/automake；configure.ac 里 AC_INIT 是 next-3.9）
sh autogen.sh # ✅ 一次通过
# 2. out-of-tree 构建（/tmp 只有 512 MB，构建目录放 /home）
mkdir -p ~/tmp-build/tmux-build
./configure --prefix=$HOME/tmp-build/tmux-install # 或直接在源码树外
make -C ~/tmp-build/tmux-build # ✅ 一次通过，约 1 分钟
# 注：本机须先 apt 装 libevent-dev（只有 ncurses 头文件）；configure 报
# images off（无 libpng）、utempter off、systemd off
# 2026-12-13 补：图片支持默认关，须显式 ./configure --enable-images
# （另需 libpng-dev + zlib），重建后图片类 53 个回归全过，见“诚实缺口”
# 3. 自写验证（建议）：control 模式起服务器、new-session、send-keys、
# capture-pane 对照、split-window 后 capture-pane、detach 再 attach
# 仍能看到同一会话
# ✅ 51-tmux/test_tmux_verify.sh，13/13 全过
# 4. 上游回归测试（regress/Makefile，TESTS 即全部 *.sh，`make -C regress` 全跑）
make -C regress # 在 regress/ 下跑，日志进 regress/logs/
# ✅ 全量 394 个：339 通过、54 跳过、1 失败（pane-visible.sh，上游测试超前于实现）
# 注：回归测试用 ../tmux 找二进制，out-of-tree 构建时须在克隆根目录放一个
# 指向构建产物的符号链接（tmux/tmux，gitignored），跑完删掉
```
