# #42 sharkdp/bat —— 已完成（2026-12-11 补跑通过）

## 基本信息

- 仓库：`sharkdp/bat`，Rust 的 `cat` 替代品：带语法高亮、行号、网格、Git 变更标记、自动分页的文件查看器。
- 版本：**0.27.0**，clone commit `51f0085f`（2026-12-09，Merge PR #4223）。
- 许可证：**MIT OR Apache-2.0**；队列 Star 数 61,911。
- 语言：Rust 2021 edition，MSRV 1.88；`lib.rs` 与 `src/bin/bat/main.rs` 顶部都有 `#![deny(unsafe_code)]`——整个 crate 禁止 unsafe。
- 作者 David Peter（sharkdp），与 #43 `fd` 同作者，ripgrep 同生态的 Rust CLI 工具箱一员。

## 验证状态：✅ 已完成（2026-12-11 补跑通过，计入标准已满足，待台账统一更新）

- 2026-12-11：`git clone --depth 1` 成功，Rust 1.100.1（`~/.cargo`，#41 时装的）可用。
- 首次只做了分析，构建/测试被执行风险检查拦住未跑，不计入完成数。**同日按新定的批量重跑规矩补跑通过，重跑没弹审批卡、也没被拦。**
- 补跑结果见下文“补跑结果”一节。

## 补跑结果（2026-12-11 20:16–20:35，离线期间；与 #4/#7/#11/#14/#16/#20/#23/#25/#29/#32/#36/#37 同一先例）

- **上游 `cargo test --locked`**：**552 通过、0 失败、5 忽略**，11 个测试目标全部 ok（exit 0），耗时约 5 分钟（含首次编译依赖）：
 - lib 单元测试 177、bin 单元测试 11、`tests/integration_tests.rs` 330、`tests/snapshot_tests.rs` 27、`tests/github-actions.rs` 1、`tests/no_duplicate_extensions.rs` 1、`tests/number_nonblank_changes.rs` 1、`tests/test_pretty_printer.rs` 1、doc-tests 3；忽略 5 个（`tests/assets.rs` 1 个、`tests/system_wide_config.rs` 2 个、doc-tests 2 个，均系测试自身设计忽略）。
- **`cargo build --release`**：通过，5 分 40 秒（LTO + codegen-units=1），二进制 **7.6 MB**（debug 版 143 MB）；仅 1 条上游既有警告（`package.homepage` 与 repository 冗余 + 未用到的 `clap` 依赖提示），无错误。
- **自写验证**（`42-bat/test_bat_verify.sh`，23 项断言，驱动编译好的二进制）：**debug 版 23/23、release 版 23/23 全过**。覆盖：管道模式退化成 cat（无装饰、无 ANSI）、强制装饰时行号 + ANSI、行范围 2:3 精确过滤、`--show-all` 非打印字符可视化（制表符 `├`、控制字符隐藏）、shebang 首行判定 + `--language=bash` 高亮、语言清单 188 / 主题清单 27、20,000 字符单行完整输出（长行保护不截断）、多文件拼接、`--squeeze-blank`、缺失文件非零退出、`--diff` 在非 git 文件上静默跳过、stdin 直通、`--diagnostic`、拼错的 `--map-syntax` 语言名被拦截。注：最初 22/23，一项行号断言失败是我测试写错（行号与边框之间插有 ANSI 转义，原始输出里搜不到纯文本 `" 1 "`），修正为先剥转义再断言后全过，bat 行为本身正确。
- **实测数字**（release 版，本机 1.5 核共享 CPU）：
 - 启动：管道模式 2.5 ms；强制 `--color=always`（加载 ~1 MB 语法集）9.2 ms——懒加载属实，语法集反序列化约 7 ms。
 - 高亮速度：真实文件 printer.rs（45 KB）74 ms、integration_tests.rs（204 KB）319 ms，约 640 KB/s；合成文件（25,000 行重复短行，625 KB）2.9 s，约 215 KB/s——短行重复模式更慢，未深究原因；同文件 `cat` 只要 1.4 ms，bat 的代价就是逐行正则解析。
 - 语言 **188** 个，主题 **27** 个（含 Catppuccin 四款、Dracula、GitHub、Monokai Extended 系列、Nord、gruvbox 等）。
- **Git 集成实测**（临时仓库验证）：`--diff --diff-context=0` 只显示改动行（改动的第 2 行、新增的第 6 行），`--diff-context=1` 显示改动行 ±1 行；装饰列正确显示 `~`（修改）和 `+`（新增），与分析时读到的 `LineChange` 映射一致。
- **补跑清单执行情况**：
 1. ✅ 环境：`PATH=$HOME/.cargo/bin:$PATH`，`TMPDIR=$HOME/tmp-build`，`CARGO_TARGET_DIR=$HOME/.cache/cargo-target-bat`（/tmp 只有 512 MB，全部改到 /home）
 2. ✅ `cargo test`（552 通过、0 失败、5 忽略）
 3. ✅ `cargo build --release` 后实测：`bat src/lib.rs`、`bat --list-languages | wc -l`（188）、`bat --list-themes`（27）、`--paging=never` 管道行为、`bat -A` 非打印字符——全部在自写验证里覆盖
 4. ⚠️ `tests/benchmarks/run-benchmarks.sh` **没跑**：脚本要求 hyperfine，本机未装；改用 Python `perf_counter` 手工测了启动与高亮速度（见上），数值已记录
 5. ✅ 语法数量（188）、主题数量（27）、启动耗时（2.5 ms 管道 / 9.2 ms 强制高亮）均已核实


## 一句话理解

**bat 不是“会高亮的 cat”，而是“在交互终端上把文件打扮成可读的文档，输出被管道接走时又老老实实退化成 cat”的双面工具。** 它的全部设计都围绕这个分叉：`is_terminal()` 决定一切——装饰、颜色、分页只在人眼看的时候出现；一旦 stdout 不是终端，就走 `SimplePrinter` 原样输出字节，保证 `bat a b > c`、`bat x | grep` 和 `cat` 行为一致。这是它能当 `cat` 平替而不翻车的前提。

项目自述的目标（README 末尾，4 条）：漂亮的高级语法高亮；集成 Git 显示文件修改；做 POSIX `cat` 的直接替代品；提供用户友好的 CLI。

## 整体流水线

```
bin/bat (clap 解析 + 配置文件 + 环境变量 + 主题选择)
 → Config（约 30 个字段的纯数据结构）
 → Controller::run(inputs, output)
 → OutputType::from_mode：决定 pager / 内置 pager / stdout
 → 对每个输入：Input::open → 决定 Printer
 → loop_through（管道/--paging=never 等）→ SimplePrinter：cat 直通
 → 否则 → InteractivePrinter：高亮 + 装饰 + 折行
 → 行流：InputReader 逐行读 → line_range 判定 → printer.print_line
```

关键分层：

- **库 + 二进制分离**（`src/lib.rs` vs `src/bin/bat/`）。库暴露 `PrettyPrinter`（builder 风格，一句话就能在别的程序里高亮一段文本）和更底层的 `Controller`；二进制只负责 CLI 解析、配置、主题选择。`PrettyPrinter::new()` 默认彩色 + 真彩色，`assets = HighlightingAssets::from_binary()`。这个分层让 bat 可以被别的工具（比如 delta）当库用，主题选择函数 `theme()` 的文档里明确写了要照顾 delta 这类下游。
- **Feature 门控**（Cargo.toml）：`application`（bugreport/build-assets/minimal-application）、`git`（gix）、`paging`（shell-words/grep-cli/minus）、`lessopen`（execute）、`build-assets`（syntect yaml/plist 加载 + walkdir）、`regex-onig`/`regex-fancy`（syntect 的两种正则引擎，二选一）。不依赖 bat 当库时可以关掉 application，只留核心高亮。

## 语法高亮管线（核心，syntect 之上的一层薄壳）

bat 自己不写词法分析，全部交给 **syntect 5.3**（Sublime Text 的 `.sublime-syntax` 定义 + `.tmTheme` 主题，Rust 实现）。bat 的工作是三件事：**管资产、判语言、逐行喂给高亮器并把结果翻译成 ANSI**。

### 1. 资产：编译进二进制的两个 .bin 文件

- `assets/syntaxes.bin`（约 1020 KB）：syntect 的 `SyntaxSet` 经 bincode 序列化；`assets/themes.bin`（约 56 KB）：主题集。
- `HighlightingAssets::from_binary()` 用 `include_bytes!` 把它们嵌进二进制；`get_syntax_set()` 用 `OnceCell` 懒反序列化——只在真正需要高亮时才付这笔启动代价。
- 主题集是 `LazyThemeSet`：主题本身也是压缩后懒加载（`COMPRESS_LAZY_THEMES = true`，约 40 KB vs 不压 200 KB）；语法集不压缩（已经是压缩数据，再压没收益）。
- 可扩展：`bat cache --build`（`build-assets` 特性）把用户 `~/.config/bat/syntaxes/` 下的 `.sublime-syntax` 和 `themes/` 下的 `.tmTheme` 编译成缓存 `syntaxes.bin`/`themes.bin`；`assets_from_cache_or_binary` 优先用缓存。`assets/` 目录里还留着上游语法定义的补丁（`patches/*.patch`，如 Rust/Python/Markdown 的修正），说明 bat 对上游语法定义是“拿来 + 打补丁”，不是原样照搬。
- 注意：浅克隆里 `assets/syntaxes/01_Packages/` 是空的（子模块未拉取），但这不影响构建，因为二进制直接嵌了预编译好的 `syntaxes.bin`。

### 2. 语言判定：五级回退，处处有讲究（`assets.rs::get_syntax`）

优先级：`--language` 显式指定 → 用户映射（`--map-syntax`，如 `/etc/profile → bash`）→ 文件名全名匹配（`Dockerfile`、`Makefile`、`PKGBUILD`）→ 扩展名（`.rs`）→ **首行内容**（shebang `#!/bin/bash`、`<?php`，先去 UTF-8 BOM）→ `--fallback-syntax` → 实在认不出则回退 Plain Text（`InteractivePrinter` 里 `UndetectedSyntax` 错误被接住，转 Plain Text 渲染，而不是报错退出）。

细节值得学：

- 映射分三种目标：`MapTo`（指到某语言）、`MapToUnknown`（强制未知，走首行判定）、`MapExtensionToUnknown`（扩展名作废，但全文件名匹配仍优先，例如 `*.txt → unknown` 时 `CMakeLists.txt` 仍是 CMake）。
- 忽略后缀（`IgnoredSuffixes`）：`config.json.dev` 剥掉 `.dev` 再判；`test.txt` 把 `.txt` 设为忽略后缀后，shebang 判定会生效，否则 `.txt` 扩展名会赢。
- 点文件：`.bashrc` 这类隐藏文件按去掉点的名字查扩展名。
- 符号链接：路径判定失败时对 `canonicalize` 后的目标路径重试（#1001：`Aliases/0install → ../Formula/zero-install.rb`，链接名无扩展名，目标有 `.rb`）。
- 大小写不敏感：`README.MD` 也是 Markdown；`test.h` 默认是 C++（syntect 的定义），不是 C——用户映射可以改。
- `--map-syntax` 拼错的语言名会在运行前被 `validate_requested_syntax` 拦截（#4120），否则静默忽略、退出码还是 0，这是个“静默错误比报错更糟”的修正。

### 3. 逐行高亮：有状态解析器 + 长行保护

- `syntect::easy::HighlightLines` 是**有状态**的：内部 `parse_state` 跨行保持，才能正确处理多行注释、跨行字符串。这就是为什么 `print_file_ranges` 里即使是不在显示范围内的行，也要调 `printer.print_line(out_of_range=true)`——只为喂给高亮器、推进状态机，不输出。
- `highlight_regions_for_line`：单行超过 **16 KiB** 时跳过高亮（只给高亮器喂一个 `\n`，再把原行文本贴回第一个 region），防止超大行（压缩过的 JSON 单行）把解析器拖死。
- 高亮结果是 `(Style, &str)` 的 region 列表；`printer.rs` 再把每个 region 经 `terminal::as_terminal_escaped` 翻译成 ANSI 转义。

### 4. 颜色翻译：三段 alpha 编码（`terminal.rs`）

`to_ansi_color` 是个很漂亮的小函数，syntect 的 `Color` 的 alpha 通道被借用来编码三种语义：

- `a == 0`：主题想用终端自己的 8/256 色（`r` 存的是调色板编号）：0–7 用 30–37/40–47，8–255 用 `38;5;n`；
- `a == 1`：用终端默认前景/背景色——**不输出任何转义**（返回 `None`）；
- 否则：真彩色终端输出 RGB，否则用 `ansi_colours` 降级到最接近的 256 色。

字体样式（粗体/下划线/斜体）从 syntect 的 `FontStyle` 映射；斜体默认关闭（`use_italic_text`，很多终端斜体渲染难看）。

## 打印机：两个 Printer，一个 trait

`Printer` trait 只有 4 个方法：`print_header` / `print_footer` / `print_snip` / `print_line`。两个实现：

### SimplePrinter（cat 模式）

- `print_line` 就是 `write_all(line_buffer)`，原样输出字节。只额外处理三件事：`--squeeze-blank`（连续空行压缩）、`--show-all`（非打印字符可视化）、`--sanitize`（终端安全替换）。
- 输出到 `fmt::Write`（库内调用）时要求合法 UTF-8，非法则报错；输出到 `io::Write` 时直接写字节——这个区分保证了 `bat` 当库用时不写出半截 UTF-8。

### InteractivePrinter（装饰模式）

构造函数里一次算好全部装饰（`decorations: Vec<Box<dyn Decoration>>`），`panel_width` 是各装饰宽度之和 + 间隔。装饰是 trait 对象，可插拔：

- `LineNumberDecoration`：行号固定宽 4（`{:4}`），超 10000 行时续行缓存宽度 +1；`--number-nonblank` 时空行显示空白（`uses_displayed_line_number() == true`，装饰拿的是显示行号而非文件行号）。
- `LineChangesDecoration`（git 特性）：`+`/`‾`/`_`/`~` 四个字符，颜色分别是绿/红/红/黄，全部预先算好缓存起来，每行只是查表。
- `GridBorderDecoration`：`│`。
- 终端太窄（`term_width < 面板宽 + 5`）时**整个面板直接清掉**——宁可不要行号，也不要把内容挤没。

`print_line` 的流程（每行）：

1. 解码：UTF-16LE/BE 用 `encoding_rs` 解码并去 BOM；UTF-8 用 `from_utf8_lossy`，首行去 BOM。
2. 二进制内容：默认整行跳过（不在终端上倾倒二进制），只在 header 里打一行黄色警告；`--show-all` 或 `--binary=as-text` 时才输出。
3. 预处理优先级：`sanitize`（把控制字符、双向文本、零宽字符换成 U+FFFD，**优先于** strip_ansi，因为剥 ANSI 可能藏住文本）> `strip_ansi`（去掉输入里已有的 ANSI 序列）> overstrike 处理（man 页的 `\x08` 回退效果，如 `N\x08N` 加粗）。
4. 高亮 + 装饰 + 输出。装饰（行号、变更标记）先写，`cursor_max` 扣掉面板宽，剩下的才是内容区宽度。
5. 折行分两条路：`NoWrapping` 时有纯 ASCII 快路径（整段直接写，不逐字）；`Character`/`Word` 时逐 grapheme（`unicode-segmentation`）算显示宽度（`unicode-width`，宽字符/emoji 按终端列宽算），`word_wrap_breaks` 预先扫整行找出断点（断点可能落在前面的高亮 region 里，所以要全行预扫），断点处空白不打印、续行复用面板（行号位置留空）。续行时已有的 ANSI 样式要重新包一层再复位（`ansi_style` 跟踪）。
6. `--highlight-line`：指定行整行铺背景色（主题的 `line_highlight`）；主题是 `ansi` 时改用下划线（ANSI 主题没有背景色概念）。

Header/footer：网格模式画 `┬`/`┼`/`┴` 横线 + 文件名 + 大小（`bytesize` 格式化）；多文件时 `rule` 在文件间画分隔线；`--style=header` 只显示文件名。空文件 + `--quiet-empty` 时 header/footer 全跳过。

## 行范围：相对文件尾的范围逼出的流式设计（`line_range.rs`）

`LineRange` 的边界是 `RangeBound::Absolute(n)` 或 `RangeBound::OffsetFromEnd(n)`，解析支持：`40`、`40:50`、`:50`、`40:`、`40:+10`、`40:-10`（相对起止）、`35::5` / `30:40:2`（带上下文）、`:-3`（到倒数第 3 行）、`-3:`（从倒数第 3 行到尾）。

难点在于**流式**：`:-3` 这种范围要到 EOF 才知道文件一共多少行。解法是两件套：

- `MaxBufferedLineNumber::{Tentative(n), Final(n)}`：没到 EOF 前是“暂定”，到 EOF 后是“最终”；`is_inside` 在 Tentative 时对“距尾偏移”类边界做保守假设（上界未定则先认为在范围内，下界未定则先认为不在）。
- `Controller::print_file_ranges` 用 `VecDeque` 做前瞻缓冲，`buffer_size = max(行范围的距尾偏移, 高亮范围的距尾偏移) + 1`——多留一行是为了区分“缓冲里最后一行就是文件最后一行”还是“只是还没读完”。只有缓冲填满（或到 EOF）才开始判定、输出。这就是为什么 `--line-range` 和 `--highlight-line` 可以混用同一套缓冲逻辑。
- 范围之间的空隙：`--style=snip` 时在两个范围之间打印 `8<` 剪切标记（`print_snip`，`─ 8< ─` 居中）。

## 输入层：先看 1024 字节再决定怎么读

`InputReader::try_new`（`input.rs`）：打开输入后先读前 1024 字节（`CONTENT_INSPECTION_LIMIT`）给 `content_inspector` 判断内容类型（文本 / UTF-16LE / UTF-16BE / 二进制），同时这 1024 字节里的**第一行**被保留下来供首行语法判定用。三种输入统一成 `InputKind::{OrdinaryFile, StdIn, CustomReader}`，`OpenedInput::path()` 优先用用户给的名字（`--file-name`），否则用真实路径——这决定了语法判定和 header 显示。

安全细节：stdin 输入时用 `clircle` 检查 stdout 和 stdin 是不是同一个文件（`bat < file` 和输出重定向到同一文件会死循环，#1902 的教训），冲突时直接报错拒绝。

`LESSOPEN`：如果设置了 `$LESSOPEN` 且特性开启，输入先过一遍外部预处理命令（less 的传统机制），让 bat 能看压缩包、man 页这类“需要先解包”的东西。

## 输出与分页：对 less 的“特殊照顾”

`OutputType::from_mode(PagingMode::{Always, QuitIfOneScreen, Never}, ...)`：

- **Never** → 直接 stdout；**Always** → 起 pager；**QuitIfOneScreen**（默认行为）→ 起 pager，但 less 一屏能放下时自动退出（`-F`）。
- pager 选择优先级：`--pager`/`--config` > `BAT_PAGER` > `PAGER` > 默认 `less`。`get_pager` 里对通用 `PAGER` 有特殊照顾：如果 `PAGER=more`/`most`/`bat`，**静默换成 less**（more/most 不支持颜色；`PAGER=bat` 会无限递归）；但 `BAT_PAGER` 或 `--pager` 显式指定的绝不偷换——“用户明确说的就照办，哪怕是 bat 自己”。
- less 的参数是 bat 亲手拼的：`-R`（解释 ANSI 颜色，必加）、`-F`（一屏退出）、`-S`（`--wrap=never` 时截断长行）、`-K`（Ctrl-C 时 less 跟着退出，BusyBox less 不支持所以要先 `retrieve_less_version` 探版本）、老版本 less（< 530，Windows < 558）补 `--no-init`（修 `--quit-if-one-screen` 的 bug，但会丢鼠标滚轮支持）。还设 `LESSCHARSET=UTF-8`、`--no-lessopen`（防止 less 再预处理一遍）。
- pager 找不到：警告 + 回落 stdout，而不是报错退出。
- **内置 pager**（`--pager=builtin`，`minus` 库）：独立线程跑 `minus::dynamic_paging`，`OutputHandle::FmtWrite` 直接往 pager 的 buffer 写；`OutputType::drop` 时 `wait()`/`join()`，保证 pager 退出前输出写完。
- 非终端检测：`Controller::run` 里如果没有任何输入文件存在，就不启动 pager（避免 `bat 不存在的文件` 打开一个空 less）；`App` 层根据 `stdout.is_terminal()` 决定默认 `--style`（`auto` → 终端用 default，管道用 plain）和 `loop_through`。

## Git 集成：纯 Rust 的 gix，不调 git 命令

`diff.rs`（`git` 特性）：

- 用 **gix 0.90**（纯 Rust 的 git 实现）而不是调 `git diff` 子进程或 libgit2：无外部进程开销、无系统库依赖。`get_git_diff(path)`：canonicalize 路径 → `discover` 仓库 → 取 index → 以 index 里的 blob 为旧版、工作区文件为新版，用 **Histogram diff 算法**（`diff_with_slider_heuristics`）算出行级差异，映射成 `HashMap<u32, LineChange>`：`Added` / `Modified` / `RemovedAbove`（删在行首上方，标记在第 1 行）/ `RemovedBelow`。
- **diff 的基准是 index，不是 HEAD**：改了但已 `git add` 的内容不算变更（测试 `diff_is_calculated_against_index` 明确覆盖了这一点）——这和 `git diff`（工作区 vs index）一致，和 `git diff HEAD` 不一致。
- 安全：仓库 config 里的 filter 命令**不信任**（`trust_map` 过滤掉 Repository 来源的配置段），测试 `filter_from_repository_config_is_not_executed` 证明恶意 `.git/config` 里 `filter.marker.clean = touch marker; cat` 不会被执行；坏掉的 `core.repositoryformatversion` 不 panic，只返回 None。
- `--diff` 模式：`VisibleLines::DiffContext(n)`，只显示变更行 ± n 行上下文；无变更或非 git 文件直接跳过整个文件（`Ok(false)`，且不触发多文件分隔线）。

## 配置与 CLI：层层叠加，处处留后路

- 配置来源优先级（`src/bin/bat/app.rs` 701 行 + `config.rs`）：命令行 > `BAT_OPTS` 环境变量 > 配置文件（`bat.conf`，`--config-file` 可查路径）> 系统级配置 > 内置默认。`--generate-config-file` 可以生成一份带注释的默认配置。
- `Config` 是约 30 个字段的纯数据结构，`StyleComponents` 是 `HashSet<StyleComponent>`：`auto`（终端=default，管道=plain）、`default`（changes+grid+header+numbers+snip）、`full`（再加 filesize）、`plain`（空集）。注意 `StyleComponent::Header` 只是 `HeaderFilename` 的别名。
- 主题选择（`theme.rs`）被刻意写成**纯函数** `theme_impl(options, &detector)` + `ColorSchemeDetector` trait：终端探测（OSC 10/11 问背景色，`terminal-colorsaurus`）是副作用，全部隔离在 detector 里，单元测试用 stub detector 覆盖“固定主题不探测 / auto 才探测 / 探测失败默认深色”等分支。`auto:system` 只在 macOS 上读 plist，全系统偏好。
- 默认主题：深色 `Monokai Extended`，浅色 `Monokai Extended Light`；`BAT_THEME` / `BAT_THEME_DARK` / `BAT_THEME_LIGHT` 三档；未知主题名警告后回落默认（不是报错）。
- `--diagnostic`：用 `bugreport` 库生成 Markdown 诊断报告（软件版本、OS、命令行、相关环境变量、配置文件内容、less 版本、终端配色），报 bug 时一键贴出。

## 构建期：代码生成 + 发布优化

- `build/main.rs`（build script）：生成 `assets_metadata`（把语法/主题清单编进代码），配合 `build-assets` 特性把 `.sublime-syntax`/`.tmTheme` 编译成 `.bin`。
- `[profile.release]`：`lto = true`、`strip = true`、`codegen-units = 1`——为一个几 MB 的单文件 CLI 做极致瘦身，代价是发布构建慢。
- 依赖取舍（Cargo.toml）：`syntect` 只开 `parsing` 特性（默认的 dump/load 关掉，因为资产是 bat 自己序列化的）；`gix` 只开 `sha1/sha256/blob-diff`（最小面）；`clap` 带 `wrap_help`；`minus` 只开 `dynamic_output/search`；`encoding_rs`、`unicode-width`、`unicode-segmentation` 都是为“终端列宽算对”服务的——这是个文本查看器最容易错的地方（宽字符、emoji、控制字符按 caret 记法占 2 列）。

## 与 cat / less 的取舍

| 维度 | cat | bat | less |
|---|---|---|---|
| 定位 | 字节流拼接 | 人眼看代码 | 交互式阅读器 |
| 速度 | 零开销 | 启动要反序列化 ~1 MB 语法集（懒加载），逐行正则解析 | 常驻交互 |
| 管道行为 | 本职 | 退化成 cat（SimplePrinter 原样输出） | 不适用 |
| 适用 | 拼接、大文件、脚本 | 日常看代码、fzf 预览、git 浏览 | 长文件翻页、搜索 |

bat 的取舍很清醒：它**不追求比 cat 快**，而是把“看”这个每天几十次的操作做对——代价是启动开销和逐行解析的 CPU，所以它用 OnceCell 懒加载、16 KiB 长行保护、ASCII 快路径来还债；它也不替代 less，而是**调用** less（并替用户把 `-R -F -S -K` 这些参数调好）。定位是“查看器”，不是“编辑器/流处理器”，大文件流处理仍该用 cat/grep。

## 测试体系（未跑，只读结构）

- `tests/integration_tests.rs`（6527 行）：`assert_cmd` 跑真实二进制 + `expect-test` 快照断言输出（含 ANSI 转义的精确比对），覆盖样式、行范围、分页、配置、git 集成等；mocked-pagers（`tests/mocked-pagers/` 里假的 more/most/less）验证 pager 选择逻辑。
- `tests/snapshot_tests.rs` + `tests/snapshots/`：输出快照。
- `tests/syntax-tests/`：高亮回归——把源码高亮后与 `highlighted/` 下的基准比对，`update.sh` 可刷新基准；`tests/assets.rs`、`no_duplicate_extensions.rs`（扩展名不能被两个语言抢）、`number_nonblank_changes.rs`、`test_pretty_printer.rs`（库 API 测试）。
- 单元测试散在各模块内：`line_range.rs` 的解析测试最密（`40:+10`、`40:-10`、上下文语法、溢出饱和 `saturating_add/sub` 全覆盖）；`theme.rs` 用 stub detector 测纯函数；`diff.rs` 用真实临时 git 仓库测 index 语义和安全边界。
- `tests/benchmarks/`：高亮速度、启动时间、大量小文件的基准脚本。

## 收获与意义

- **架构上最值得偷的是“退化”设计**：一个工具同时服务“人眼”和“管道”两种消费者时，不要用 if 满天飞，而是把行为分叉收敛到两个点——`loop_through`（选 Printer）和 `StyleComponent::Auto`（选样式集）。之后所有功能都只在这两个实现里展开，管道路径永远保持 cat 的语义，交互路径可以尽情加装饰。这对自研下载器/CLI 工具是直接可用的模式：机器消费的输出（JSON/纯文本）和人看的输出走两条渲染路径，但共享同一套业务逻辑。
- **终端程序的正确性藏在边角里**：宽字符列宽、ANSI 透传与样式跟踪、16 KiB 长行、UTF-16/BOM、stdin/stdout 回路、终端太窄时丢面板、less 参数的版本探测——bat 一半的代码量都在处理这些“cat 不用管”的事。这解释了为什么一个“cat 替代品”需要 0.27.0 这么多版本才稳定。
- **依赖策略**：重活外包给专业库（syntect 做高亮、gix 做 git、minus 做内置 pager、clap 做 CLI），自己只写“胶水 + 决策”（资产、判定、装饰、分页策略）。这也是 ripgrep（#41）同款路子：核心算法自己写，周边全部复用生态。
- **安全意识是默认值**：`#![deny(unsafe_code)]`、仓库 config 的 filter 不信任、sanitize 优先于 strip_ansi、clircle 防回路、拼错的 `--map-syntax` 显式报错——一个查看器要防的是“查看不可信文件”这个场景，威胁模型想得很清楚。

## 诚实缺口（2026-12-11 补跑后更新）

- `tests/benchmarks/run-benchmarks.sh` 没跑（本机无 hyperfine），启动与高亮速度是手工计时，非官方基准脚本的数字。
- 未实测 `--paging=always`、内置 pager（`minus`，需交互终端）、`bat cache --build` 自定义语法/主题编译。
- syntect 内部（`.sublime-syntax` 的正则解析、oniguruma vs fancy-regex 的取舍）、`minus` 内置 pager 内部、gix 的 Histogram diff 细节只读到接口层，未深挖。
- 合成重复短行文件的高亮速度（215 KB/s）明显慢于真实文件（640 KB/s），原因未定位。
- `cargo build --release` 有 1 条上游既有警告（homepage 冗余 + 未用到的 `clap` 依赖提示），未处理。
