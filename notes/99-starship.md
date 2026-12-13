# #99 starship/starship — 已完成（2026-12-12 补跑计入）

- 版本：1.28.0，master 快照 commit `c00f8dc5`（2026-12-09，chore: enable renovate for v1 branch），ISC，队列记录 Star 61,282。克隆在 `github-lab/starship/`（34 MB，`--depth 1`）。
- **状态：2026-12-12 补跑完成并计入，进度 82/100 → 83/100。** 11:09 统一批准 21 个补跑都跑，本项目是轻到重顺序第四个。cargo debug 构建 3 分 43 秒（2 并行，target 在 `~/tmp-build/starship-target`），未弹审批卡。
- 自写验证 `test_starship_verify.sh` 实测 26 项（初版记录写 25 项，实际脚本 26 项），**26/26 全过、两次一致**。初版 1 项失败是脚本自己的错：rust 模块 format 写成 `RUST[$version] `，格式串里 `[...]` 是文本组、后面必须跟 `(style)`，裸写解析报错、模块整体不渲染（stderr 有带位置的解析错误提示）；改转义括号 `RUST\[$version\] ` 后通过。这正好实证分析阶段的判断：format 串是门正经小语言，不是占位符替换。
- 上游 `cargo test --lib -- --test-threads=2`：**1,328 通过、85 失败、40 忽略**（65–72 秒）。85 个失败全部同因、已定位为环境问题：git_status 41 + git_branch 25 + git_metrics 16 + vcs/custom/context 各 1，全部走 `COMMON_GIT_PROVIDERS` 的 reftable 夹具；系统 git 2.43.0 不认识 `--ref-format=reftable`（手动复现 exit 129 unknown option），夹具克隆静默失败（`.output()?` 不查状态）留下空目录，gix 发现报 "Could not find a git repository ... within device limits below /home"。手动验证：普通与 sha256 两种夹具克隆均正常、二进制在手动夹具仓库里 git_branch 正常显示 master，非库 bug；上游 CI 显然假设更新的 git。
- 顺带实测（debug 构建）：本仓库目录 prompt 约 644–694 ms，`timings` 显示 git_status 565 ms 独大、directory 149 ms（overlay 文件系统 + debug 构建；注意 gix 进程内 status 不受 command_timeout=500 ms 约束，超时预算只管外部命令）；家目录 prompt 61 ms。坏 TOML 不 panic、TERM=dumb 降级、条件组消失、git_status 的 `?`/`!` 符号、character 成功/失败符号切换，均实测如分析所述。

## 这是什么 / 意义

跨 shell 的提示符（prompt）生成器：一个 Rust 单二进制，bash/zsh/fish/PowerShell/nushell/elvish/ion/tcsh/xonsh/cmd 共 10 种 shell 共用同一份 `~/.config/starship.toml` 配置与同一套模块逻辑。它解决的是老问题——每个 shell 的 prompt 主题各写一套脚本（oh-my-zsh 主题、powerlevel10k、spaceship 等），换 shell 就重来，且 shell 脚本里做 git 状态、语言版本探测又慢又难维护。starship 把「采集上下文 → 按格式串拼装 → 上色输出」全部收进原生二进制，shell 侧只剩一层薄钩子：每次画 prompt 前调一次 `starship prompt` 并把退出码、管道状态、后台任务数、命令耗时、终端宽度作为参数喂进去（`Properties`）。代价是每次回车都要 fork 一个进程，所以整个工程的第一性原理是**延迟预算**：默认 `scan_timeout = 30`（ms，目录扫描）、`command_timeout = 500`（ms，外部命令），超时就宁可少显示一块也不许拖住 prompt。`src/` 共约 5.78 万行 Rust。

## 工程实现

### 入口与子命令（src/main.rs，324 行）

clap derive 定义子命令：`prompt`（`--right`/`--profile`/`--continuation` 三种目标）、`module <name>|--list`、`init <shell> [--print-full-init]`、`explain`（解释当前显示了哪些模块）、`timings`（各模块耗时排行——把性能问题做成一等公民命令）、`config`/`print-config`/`toggle`（改配置）、`preset`（12 个内置预设 TOML 打进二进制）、`completions`、`bug-report`、`session`（16 字符随机日志会话键）、隐藏的 `time`（给 shell 脚本取毫秒时间戳，避免各 shell 自己算时间）、`statusline`（给 Claude Code 状态栏复用同一管线，profile 机制的实际用途）、feature 门控的 `config-schema`（schemars 生成 JSON Schema）。启动时建全局 rayon 线程池，并 spawn 一个后台任务清理旧日志文件——连日志清理都不许挡 prompt。

### 两阶段 init（src/init/）

`eval "$(starship init bash)"` 先拿到一段 stub，再用 `source` + 进程替换求值完整脚本。源码注释把理由写得很直白：直接 eval 多行脚本会被压成一行，注释会吞掉后面所有内容、还得满屏分号；两阶段让 init 脚本可读可调试。10 份 shell 脚本以 `::STARSHIP::` 占位符模板内嵌，二进制路径按各 shell 的引用规则转义后替换（PowerShell 单引号翻倍、elvish 加 `e:` 前缀、Windows 下 cygpath 转 POSIX 路径等）。以 bash 版为例，钩子层要处理的全是 shell 的历史包袱：DEBUG trap 在管道每个命令都触发导致计时错位（用 `STARSHIP_PREEXEC_READY` 标志只计整条管道）、`$?` 不能直接赋值（`_starship_set_return` 绕）、PROMPT_COMMAND 前插破坏退出码/后插破坏耗时统计（拆成 pre/post 两半夹住用户原有命令）、`jobs` 在 PROMPT_COMMAND 里误报后台任务（先空跑一次清掉）、ble.sh/bash-preexec 框架探测、bash ≥4.4 用 PS0 替代 DEBUG trap。这一层是「跨 shell」真正的成本所在——核心逻辑一份，适配层十份且全是边角。

### 渲染管线（src/print.rs，946 行）

`get_prompt`：TERM=dumb 直接降级成一句提示；解析根 format 串得到模块清单；`StringFormatter::map_variables_to_segments` 把 `$module` 变量映射为各模块产出的 `Segment` 列表；`Painted` 把 segment 序列上色并合并冗余 ANSI 序列；再按 shell 包装颜色转义（bash/zsh 需要把非打印序列包进 `\[ \]`/`%{ %}` 否则光标定位算错宽度）；右 prompt 剥换行、tcsh 转义 `!`。细节密度很高：连 grapheme 宽度都自己算（ZWJ 家庭 emoji 宽 2、组合字符宽 1、超链接/窗口标题 OSC 序列只算可见文本），因为宽度算错一位，fill 模块和右对齐就全错位。

并行策略值得注意：只有 `$all` 分支（默认 format 用 `$all` 展开全部未显式引用模块）走 `par_iter` 并行算模块，显式写在 format 里的模块是顺序求值的——默认配置靠 `$all` 吃满并行，自定义 format 的用户自己承担顺序成本。custom/env_var 的子模块展开也并行。

### 模块系统（src/modules/ 114 个文件，ALL_MODULES 约 110 个模块）

没有插件 ABI、没有 trait 注册表：`modules::handle` 就是一个按名字分发的大 `match`，每个模块是 `fn module(context) -> Option<Module>`，返回 None 即不显示。新增模块要改三处（modules/mod.rs 的 mod 声明与 match、module.rs 的 ALL_MODULES、configs/ 下的配置结构体），还有一个测试 `all_modules_have_description` 兜底保证每个模块都有描述。粗暴但有效：编译期全量链接、零动态加载，换来的是启动即全部就绪、没有插件版本兼容问题；代价是二进制体积和「加模块必须进上游仓库」——custom 模块（用户在配置里写任意命令 + when 条件）就是为这个代价留的逃生口。

模块的典型形状（以 rust.rs 为例）：先用 `context.try_begin_scan().set_files(&config.detect_files).set_extensions(...).set_folders(...)` 做廉价探测（目录里有没有 Cargo.toml/*.rs），不匹配直接 None，匹配才去跑 `rustc --version` 这类外部命令。**先探测、后执行**是全仓的性能纪律：110 个模块每画一次 prompt 都要过一遍，绝大多数必须在「看一眼目录清单」这一步就退出。

### Context：一次 prompt 的全部共享状态（src/context/mod.rs，1,477 行）

`Context` 持有配置（`StarshipConfig` 原始 TOML + 反序列化好的根配置）、当前目录、shell 类型、Properties，以及两个惰性缓存：`dir_contents: OnceLock`（目录扫描结果全模块共享，只扫一次，带 scan_timeout，超时返回已扫到的部分并打日志提示调大 scan_timeout）和 git/jj 仓库句柄。`exec_cmd` 统一走 command_timeout 限时执行（process_control 杀超时进程），`exec_cmds_return_first` 支持多候选命令依次试。探测 API 支持 `!` 前缀的否定匹配（has_file_name/has_extension/has_folder + is_match 的正负两组）。配置路径：`STARSHIP_CONFIG` 环境变量优先，否则 `~/.config/starship.toml`。

### 配置（src/config.rs 1,075 行 + src/configs/ 每模块一个文件）

每模块一个 serde 配置结构体，`#[serde(default)]` 全字段有默认值，用户 TOML 只写要改的。`ModuleConfig` trait 的默认实现有个很实际的细节：反序列化遇到 Unknown key 时不整体失败，而是告警后以「允许未知键」重试——用户配置里一个拼错的键不该让整个 prompt 塌掉。根配置含 format/right_format/continuation_prompt、两个超时、add_newline、follow_symlinks、palette 调色板、profiles（命名 format 串，claude-code 状态栏就是内置 profile）。默认顺序 PROMPT_ORDER 在 starship_root.rs 里写死（username→hostname→directory→git 一组→package→各语言版本字母序→……→character 收尾）。

### 格式串小语言（src/formatter/，pest 文法 spec.pest）

format 串不是简单的占位符替换，是个正经的小语言：`$var` 与 `${scoped}` 变量、`[format](style)` 文本组（样式可含变量）、`(format)` 条件组（内部变量全空则整组不渲染——这是「有 git 才显示括号」这类需求的解法）、`\[ \] \( \) \\ \$` 转义。pest 生成解析器，StringFormatter 提供 map_meta/map_style/map 三段映射（元变量如 symbol、样式变量、普通变量分开喂）。每个模块内部也用同一套格式串，所以用户改任何模块的长相都是同一门语言。Segment 是中间表示：带样式的文本段或换行，另有 Untrusted 变体对外部命令输出做 sanitize——分支名、目录名这类不可信文本不能把转义序列注入 prompt。

### git_status：最贵模块的两种实现（src/modules/git_status.rs，2,409 行）

默认用 gix（纯 Rust git 实现，Cargo.toml 里特意关 default-features 并注明是为某个 issue）进程内算 status，避免 fork git；配置 `use_git_executable` 时改走外部 `git status` 解析输出。结果用 `OnceLock<Option<Arc<RepoStatus>>>` + 进程级 `parking_lot::Mutex` 静态缓存，让 git_status 与 git_metrics 并行时共享同一份 status 计算而不是各算一遍（Cargo.toml 注释明说 parking_lot 就是为这个无毒锁共享状态引入的）。这是「延迟预算」思想的极端样本：最慢的模块要么进程内算、要么只算一次。

### 依赖与构建

edition 2024，MSRV 1.95（注释说只是提示、只支持最新版）。关键依赖：clap 4.6（与 #44 学的是同一代）、gix 0.91、rayon、pest、serde/toml、nu-ansi-term、jiff（时间）、shadow-rs（构建期注入版本信息）；battery/notify/config-schema 三个可选 feature（battery 因 Termux、notify 因 nixpkgs darwin 构建问题而可选，注释都写明了出处）。release profile：codegen-units=1 + lto + strip，拿编译时间换二进制体积与速度。dev-dependencies 只有 mockall + proptest。

### 测试形态（补跑实测）

`src/` 内 `#[test]` 共 1,478 处（补跑时 grep 复核一致），根目录确认**没有** tests/ 集成目录，全部是模块内嵌单测。测试基建在 src/test/mod.rs：default_context 构造隔离 Context、Env 注入而非改真实环境变量、battery 用 NoBattery mock 保证不依赖跑测试机器的电量、git/hg 仓库用 bundle fixture（git-repo.bundle / git-repo-sha256.bundle / hg-repo.bundle）现场克隆、测试 git 配置强制 fsync 防 I/O 竞态假失败、commit.gpgsign 关掉。print.rs 里甚至有 grapheme 宽度的一组专门测试。

补跑实测 `cargo test --lib`：1,328 通过、85 失败、40 忽略。85 个失败全部是 reftable 夹具在系统 git 2.43 上克隆失败的环境问题（详见文首），其余模块（formatter/print/context 非 git 部分/各语言模块等）全过。一个值得记的测试基建粗糙点：`fixture_repo` 克隆用 `.output()?` 不查退出状态，克隆失败时不报错、留空目录，后续失败信息变成误导性的「找不到 git 仓库」——本机 git 太旧才暴露，CI 上 git 新所以一直没事。

## 为什么这样做 / 取舍

- **进程模型选「每次画 prompt fork 一次」而非守护进程**：无状态、永不 stale、崩了不影响 shell、配置改完下一次回车即生效；代价是启动开销必须压到毫秒级，于是有了超时预算、先探测后执行、目录扫描共享、gix 进程内算 git 这一整套纪律。powerlevel10k 走的是 zsh 内常驻 + gitstatusd 守护进程的另一条路，快但绑死 zsh。
- **模块静态全量链接而非插件**：分发简单、行为一致；扩展性靠 custom 模块和 format 语言补。
- **配置即 TOML + 格式串小语言**：把「长相」完全数据化，preset 就是一份 TOML，用户分享主题=分享文件；代价是用户要学一门小语言，条件组/文本组的心智负担不低。
- **失败一律降级**：TERM=dumb、坏配置键、扫描超时、命令超时、模块不匹配——全部是「少显示」而非报错，prompt 是基础设施，绝不能因为一个模块挂掉让用户没法打字。

### 缺口补测（2026-12-13）：release 延迟 + bash/zsh init 真 source

`cargo build --release -j2` 8 分 35 秒成功（lto+codegen-units=1，产物 12 MB vs debug 341 MB）。自写 `test_starship_release_init.sh`（隔离 HOME、空配置、清代理）**5/5 全过**，延迟部分连跑两次数字稳定：

| 场景（prompt，warmup 5 + N=30） | release 中位 | debug 中位 |
|---|---|---|
| 空目录 | **5.3–6.2 ms**（min 5.0） | 10.4–10.6 ms |
| starship 仓库目录 | **62.9–66.3 ms**（min 32.2、均值约 58） | 604–610 ms |

- 仓库目录 release 约为 debug 的 1/10，兑现了此前“release 应小一个量级”的预期；空目录只快约 2 倍——进程启动 + 模块探测的固定成本占大头，优化空间不在代码生成。仓库目录 release 的 `timings`：git_status 31 ms（debug 时 565 ms）、directory 11 ms（debug 时 149 ms），仍是 git_status 独大；中位数（约 63）明显高于 min（32），overlay 文件系统上 gix status 抖动不小。注意与此前 debug 数字（仓库 644–694 ms、家目录 61 ms）口径不同：本次是隔离 HOME + 空配置的同条件 A/B，家目录场景未复测。
- **bash init 真 source**：非交互 `eval "$(starship init bash)"` 后 PROMPT_COMMAND 含 starship、`starship_precmd` 已定义、手动 precmd 后 PS1 非空且含目录；交互 `bash -i` 经隔离 HOME 的 `.bashrc` source 后 PS1 展开含目录名。注意 `-c` 模式下 PROMPT_COMMAND 不会在命令前自动跑，须手动调 precmd 才有 PS1——这是 shell 语义不是 starship 的问题。
- **zsh init 真 source**：`eval "$(starship init zsh)"` 后 `precmd_functions` 含 **`prompt_starship_precmd`**（zsh prompt 主题命名，不是 bash 的 `starship_precmd`，初版脚本按后者查而误报 FAIL）、PROMPT 为 `$(starship prompt --terminal-width="$COLUMNS" ...)` 命令替换；交互 `zsh -i` 经 `.zshrc` source 后 PROMPT 展开含目录名。

## 诚实缺口

- ~~只测了 debug 构建：release 构建的真实启动延迟未测~~（2026-12-13 已补测，见上：空目录约 5–6 ms、仓库目录约 63–66 ms 中位；家目录场景未在同口径下复测）。
- 上游 85 个 reftable 夹具测试因系统 git 2.43 太旧没跑成（环境问题已定位），reftable 仓库下 git_branch/git_status/git_metrics 的行为未实测；`use_git_executable` 路径与 gix 路径的一致性也未对比。
- ~~10 种 shell 的 init 只实测了 bash/zsh 脚本内容含钩子关键字，未真正在各 shell 里 source 跑~~（2026-12-13 bash/zsh 已真 source，含交互 shell 经 rc 文件加载；其余 8 种 shell——fish/PowerShell/nushell/elvish/ion/tcsh/xonsh/cmd——仍未实测）。
- 只细读了 main/print/context/config/formatter 文法/init bash/rust 模块开头/git_status 关键段；110 个模块只看了清单与分发方式，directory（2,005 行）、rust（2,350 行）等大模块内部逻辑未展开。
- Star 数为队列 2026-12-11 记录值，未复核。
