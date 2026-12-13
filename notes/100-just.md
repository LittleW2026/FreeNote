# #100 casey/just：命令运行器，不是缩小版 Make

- 仓库：`casey/just`
- 版本：1.59.0，master 快照 commit `c03e6340d3f31a789d3a7d7beb68a28130a35c26`（2026-12-10）
- 协议：CC0-1.0
- 队列 Star：37,132
- 结论：**已完成并计入，进度 78/100 → 79/100。** 这是队列第 100 个，也是最后一个；其余 21 个当时只做分析未计入，后于 2026-12-12 统一批准补跑，2026-12-13 全部完成。

## 一句话理解

`just` 把项目里散落在 README、shell history、CI YAML 和个人脚本中的命令收进一个可发现、可传参、可组合的 `justfile`。它借用了 Make 的 recipe 外形，却主动砍掉文件目标、时间戳增量判断、隐式规则等构建系统语义：**recipe 永远是动作，不是文件；依赖表达执行顺序，不表达产物新鲜度。** 这一个取舍决定了它为什么简单，也决定了它不能替代真正的构建系统。

## 它解决的业务问题

团队项目的真实问题通常不是“没有 shell”，而是命令没有稳定入口：新人不知道先跑什么，老手记不住一长串参数，同一命令在不同目录、不同机器、不同 shell 下行为漂移。`just` 给每条命令一个名字、参数签名、文档注释和依赖关系，再提供 `--list`、`--show`、补全、模块和别名，让命令集合成为可浏览的项目 API。

这也是它与 npm scripts、Make、Taskfile 的分界：

- 比 shell alias 强在随仓库分发、参数化、依赖、跨目录发现和自描述。
- 比 Make 弱在没有增量构建图和文件目标；需要判断“产物是否过期”时仍应交给 Make/Ninja/Bazel/语言构建器。
- 比把命令塞进 CI YAML 强在本地与 CI 可调用同一入口；但它不负责隔离环境、缓存工具链或远程执行。
- 表达式语言只服务于拼命令、选平台、读环境和做少量字符串处理，不试图成为通用编程语言。复杂逻辑应回到脚本或程序，recipe 只做编排。

## 工程流水线

主路径可以压缩成：

```text
argv
 -> Arguments / Config
 -> Search（定位 justfile 与工作目录）
 -> Compiler（递归加载 import/module，逐文件 Lexer -> Parser -> Ast）
 -> Analyzer（合并、查重复、解析变量/函数/recipe/alias/module）
 -> Justfile（不可变语义模型 + Settings）
 -> InvocationParser（把 argv 切成多个 recipe 调用）
 -> evaluate_scopes（dotenv + 变量作用域）
 -> run_recipe / run_dependencies（去重、并行、Semaphore）
 -> Recipe::run_shell 或 run_script
 -> 子进程状态、信号与退出码映射
```

源码约 154 个 Rust 文件、28,632 行 `src/*.rs`。它没有把所有逻辑塞进一个巨型模块，而是按 token、AST、analyzer、evaluator、executor、search、settings、error 等概念拆成大量小文件；`lib.rs` 再用一组 `pub(crate) use` 把内部类型汇到 crate 根部。公开 library API 明确不承诺 semver，产品形态就是单二进制，库只是实现组织方式和测试入口。

### 1. 发现 justfile：先决定“在哪儿执行”

`Search::search` 支持从调用目录向上找 `justfile`/`.justfile`、指定 search directory、指定 justfile、stdin、Markdown tangle、全局 justfile 等入口。普通模式下，从子目录调用会向上找到项目根，并默认切到 justfile 所在目录执行；`invocation_directory()` 保留原始调用目录，`[no-cd]`/`set no-cd` 可取消切换。

这个设计直击命令运行器的高频事故：在子目录里跑错相对路径。它把“命令定义位置”和“用户站的位置”显式分开，而不是让每条 recipe 自己 `cd ..` 猜层级。`fallback` 还允许 recipe 在当前 justfile 找不到时继续向父目录找，适合 monorepo 的分层命令；代价是同名 recipe 的来源更难一眼判断，所以它不是默认行为。

### 2. 编译：import 是合并，module 是命名空间

`Compiler::compile` 用显式栈递归加载文件，以 `(Modulepath, path)` 去重，并记录文件链检测循环 import/module。两种复用机制语义不同：

- `import 'x.just'` 把目标文件 item 合并进当前模块，适合拆分同一命名空间；重复定义仍受 duplicate 规则约束。
- `mod foo` 建立子 `Justfile` 命名空间，调用为 `foo::bar` 或 `foo bar`；每个模块有自己的 settings、assignments、recipes、dotenv 与 working directory。
- 可选 import/module 缺失时不立刻让整个文件不可用，而是形成 absent/disabled 状态；真正调用缺失目标时再报错。这样平台或环境专属模块可以缺席，但错误不会被静默吞掉。

Lexer 是“mildly context-sensitive”的：recipe body 不是普通表达式 token 流，缩进、行前缀、插值和 shell 文本需要特殊处理。`GRAMMAR.md` 明说 recursive descent、LL(k) 且 k 未知，这很诚实：语言表面像 Make，内部却要同时容纳 shell 原文、`{{...}}` 插值、字符串、条件和属性，上下文敏感不可避免。Parser 先产出 AST，Analyzer 再做语义检查，避免语法层背负全局名字解析。

### 3. Analyzer：尽量在运行前把错误说清

Analyzer 收集 assignments、functions、recipes、aliases、sets 和 modules，处理：

- recipe/variable/function/module/alias 的重定义与命名冲突；
- `allow-duplicate-recipes`、`allow-duplicate-variables` 下的覆盖顺序；
- settings 的常量求值与非法组合；
- 变量引用、函数调用、recipe dependency 的静态解析；
- OS 属性禁用、absent module 导致的 disabled recipe/alias；
- 默认 recipe、文档、group、private 等展示元数据。

变量和 recipe 都被编号（`Number`），表达式中的变量在解析后绑定到编号，运行时 scope 按编号取值，而不是每一步按字符串查表。Recipe 依赖也从 `UnresolvedDependency` 变成持有目标 `Arc<Recipe>` 的 `Dependency`。这相当于一个小型编译器前端：先把名字世界变成引用世界，执行器只处理已解析对象。

“未知 recipe、循环依赖在运行前报告”是核心体验。命令运行器一旦开始执行就可能产生副作用，所以能静态发现的错误绝不能等跑到一半才暴露。自测中循环 recipe、循环变量、重复 recipe、未知变量、缺失模块都被拒绝，且没有先执行 recipe body。

### 4. 表达式与 Value：字符串列表，而非动态类型系统

`Value` 的内部表示是 `Vec<String>`。普通字符串是单元素列表；空列表表示 false/无值；`set lists` 后列表成为一等值。拼接、路径 join、比较、逻辑、条件、函数调用都围绕这个模型展开。

这看似原始，实则贴合 shell 世界：最终产物几乎总是字符串或 argv 片段。避免引入 number/object/null 等完整类型系统，能让插值规则保持可预测。代价也明显：数值运算、结构化数据和复杂控制流不适合写在 justfile 里；内置函数主要覆盖环境、路径、字符串、平台、UUID、hash、日期、shell 等命令编排需求。用户自定义函数也只是表达式函数，不是可执行语句块。

求值分常量与运行时两路。Settings、属性参数等需要在分析期确定；普通 assignment 可在 scope 求值时运行 backtick/`shell()`。`lazy` 与变量引用图让未被目标 recipe 用到的 assignment 不必求值，避免一个无关的昂贵或失败命令拖垮 `--list`/简单 recipe。CLI 的 `name=value` override 在编译后按 assignment number 注入，未知 override 会报错，不会悄悄变成环境变量。

### 5. InvocationParser：argv 本身也是一门小语言

`just foo a bar b` 可能是一次带两个参数的调用，也可能是两次调用。`InvocationParser` 结合每个 recipe 的参数个数、默认值、variadic、flag/option 属性和模块路径，贪心切分 argv；`--`、长选项、重复选项、模块别名、默认 recipe 都要处理。未知 recipe 还用 Levenshtein 距离给建议。

这是 just 体验的关键难点：如果只把第一个参数当 recipe、其余全塞给它，多 recipe 调用和模块路径都会别扭；如果切分规则含糊，用户又无法预测参数归属。它用 recipe 签名反推调用边界，本质上把 justfile 当作动态生成的 CLI schema。`--one` 可禁止多调用，给脚本场景更严格的契约。

### 6. 依赖调度：顺序、去重、并行与后续动作

Recipe dependency 分 prior 与 subsequent（`&&` 后）：

```just
main: prep && cleanup
 echo main
```

执行顺序是 `prep -> main -> cleanup`。依赖可带表达式参数；mapped dependency 还可把列表逐项展开成多次调用。`Ran` 以 `(recipe_path, arguments)` 为键保存 `Arc<Mutex<bool>>`：同一 recipe 同一组参数只跑一次，不同参数则视为不同工作；mutex 同时承担并行场景下的等待与防重复。Subsequent dependencies 使用新的 `Ran`，所以清理动作不会被 prior 阶段的去重误伤。

`[parallel]` 让同一 recipe 的依赖并发，`--jobs` 用 Semaphore 限制同时运行的 recipe 数。默认仍串行，因为 shell 命令常有文件、端口、数据库等隐含共享状态；并行必须由作者显式声明。这个默认值很克制：命令运行器不像构建系统那样能从输入输出推导安全性，不能擅自并行。

失败语义也偏向可预测：普通行失败立即停止并传播退出码；`-` 前缀表示 infallible；`?` guard 在启用 `set guards` 后，退出 1 表示“条件不成立，整条 recipe 成功停下”，退出码 >1 被保留为错误，避免把真故障误判成 guard。`[confirm]`、`[continue]`、信号处理则补齐交互与中断场景。

### 7. Shell recipe 与 script recipe：两种状态模型

默认 shell recipe 的每一行都启动一次 shell（默认 `sh -cu`）。因此变量赋值、`cd`、函数定义不会跨行保留；好处是每行独立、回显和失败定位清楚，且与 Make 习惯一致。`@` 控制单行回显，`set quiet`/recipe 前缀 `@` 控制整条 recipe。

带 shebang 或 `[script]`/`set default-script` 的 recipe 则把所有行写成临时脚本，一次交给解释器，状态自然跨行保留，也能写 Python/Node 等任意语言。`Executor` 统一处理 shebang 解析、脚本文件名、扩展名、BOM、Windows 差异和错误映射。

这组双模型是 just 最重要的语义分界之一。很多初学者误以为 justfile 是 shell 脚本，实际上默认每行一个 shell；一旦需要多行状态，应显式切到 script，而不是用反斜杠把所有行粘成一坨。工程上它也没有自己实现 shell，而是把命令交给系统 shell/解释器，只负责发现、参数、环境、工作目录和进程状态。

### 8. 环境、dotenv 与平台差异

Assignment 默认只是 just 内部变量；`export` 或 `set export` 才进入子进程环境。`.env` 加载由 settings 控制，模块可继承父 dotenv 并覆盖。`Environment` 汇总 dotenv、exported assignments、recipe 参数环境和 unexport，再写入 `Command`。

Shell 选择优先级为 CLI > Windows shell/PowerShell 设置 > `set shell` > 默认 `sh -cu`。OS 属性如 `[linux]`、`[macos]`、`[windows]`、`[unix]` 可让同名 recipe 按平台启用，Analyzer 在编译期禁用不匹配项。跨平台不是靠在每条命令里写 `if`，而是把平台差异提升为 recipe/settings 层的一等概念。

### 9. Cache：有意不做成构建系统

新版本已有 `[cache]`，但它只缓存 script recipe，并要求显式声明 inputs/outputs/environment 等 key 组成。Cache key 序列化后哈希，`.justcache/<hash>.json` 保存输出状态；文件锁保护并发，命中时还核对 outputs 是否仍与记录一致，成功后才保存。

这与 Make 的隐式时间戳判断完全不同：just 不猜依赖，不扫描命令读写了什么；作者必须声明缓存契约。它补上重复执行昂贵脚本的痛点，又不把产品拖回完整构建系统。代价是声明错了就会得到错误命中，缓存正确性责任在 justfile 作者。

### 10. 自描述与工具链表面

除运行 recipe 外，just 还提供 `--list`、`--show`、`--summary`、`--groups`、`--variables`、`--evaluate`、`--dump`（含 JSON）、`--fmt`、`--init`、`--choose`、man page 和多 shell completions。`Justfile`、`Recipe`、`Settings` 等核心模型可序列化，dump JSON 让编辑器、文档生成器和 CI 能消费同一语义模型。

这说明它的定位不只是“执行器”，而是项目命令的注册表。命令一旦可枚举、可导出、可补全，就能被人和工具共同发现；这正是散落 shell 脚本最缺的部分。

## 为什么这样设计

1. **砍掉文件目标，换取心智简单。** 不需要 `.PHONY`，不会因同名文件存在而跳过 recipe，也不用解释时间戳、隐式规则和模式规则。
2. **静态分析优先。** 名字、依赖、参数和设置尽量在副作用发生前验证，错误带源码位置和上下文。
3. **shell 仍是执行语言。** just 不重造 shell，只做编排；已有命令可原样迁入，迁移成本低。
4. **默认串行、默认回显、默认切到 justfile 目录。** 这些默认值偏向可观察和可预测，危险或特殊行为用 attribute/setting 显式打开。
5. **模块与 import 分开。** 小项目一个文件，大项目按命名空间拆；不强迫所有人一开始就建目录结构。
6. **单二进制、少运行时依赖。** Rust 带来跨平台分发、启动速度和强类型内部模型；代价是源码规模和编译时间都不小。
7. **语言能力克制。** 表达式够拼命令，不够写应用；边界清楚反而让 justfile 长期可维护。

## 实测结果

### 自写验证

脚本：`100-just/test_just_verify.py`，黑盒调用本地构建的 `just 1.59.0`，共 **40 项，连续两次运行均 40/40 通过，输出逐字一致**。覆盖：

- 版本、默认 recipe、参数默认值、variadic、多 invocation；
- prior/subsequent dependency、共享依赖去重、依赖参数、alias；
- 变量、函数、条件、拼接、CLI override、export、dotenv、backtick、`shell()`、环境 fallback；
- `--list` 私有 recipe 隐藏与文档、`--show`、`--evaluate`、JSON dump、dry-run 无副作用；
- shell 每行独立、shebang 单脚本状态、`@` 回显、infallible、guard、失败退出码传播、positional arguments；
- 向上搜索 justfile、工作目录切换、`invocation_directory()`、`[no-cd]`；
- module 的 `::` 与空格路径、import；
- `[parallel]` 依赖真实重叠（两个 0.4 秒 sleep 总耗时 <0.75 秒）；
- 循环 recipe/变量、重复 recipe、未知 recipe 建议、缺参数、未知变量、缺失模块等错误路径。

初跑 39/40，唯一失败是我把循环变量错误文案预期写成含 `circular`，实际是更具体的 `variable x depends on its own value: x -> y -> x`；修正预期后两次 40/40。不是上游 bug。

### 上游测试

命令：

```bash
CARGO_TARGET_DIR=$HOME/tmp-build/just-target \
TMPDIR=$HOME/tmp-build/just-tmp \
CARGO_BUILD_JOBS=2 \
cargo test --locked -- --test-threads=2
```

首次全量结果：

- 单元测试：**589 passed，0 failed**。
- 集成测试：**1,906 passed，2 failed，18 ignored**。
- 两个失败都是本机环境缺变量，不是代码失败：
 - `directories::runtime_directory`：沙箱没有 `XDG_RUNTIME_DIR`，`runtime_directory()` 正确报错，但测试期望 Linux 上存在 runtime dir。
 - `functions::env_var_functions_unix`：沙箱没有 `USER`，测试自身 `env::var("USER").unwrap()` panic。
- 补 `XDG_RUNTIME_DIR=$HOME/tmp-build/just-runtime` 与 `USER=hatch` 后，定向重跑这两项：**2 passed，0 failed**。

因此上游有效覆盖为单元 589 项全过，集成 1,908 项通过、18 项 ignored；没有未解释失败。Cargo 依赖拉取这次顺利完成，没有重演 yarn 的代理高并发问题。

## 诚实缺口

- 只在 Linux 沙箱实测；Windows PowerShell/cmd、macOS、BSD 的 shell、路径、信号与补全行为只读源码和上游测试结构，未亲自运行。
- ~~`[cache]` 只读了实现与上游测试覆盖，没有纳入自写黑盒验证；缓存命中、输出被篡改、并发锁的实际行为未独立复测。~~ **已补（2026-12-13）**：自写 `100-just/test_just_cache_verify.py` 黑盒复测已构建的 `just 1.59.0`（`~/tmp-build/just-target/debug/just`），**14/14 通过、两遍一致**：首次执行并生成 `.justcache/<hash>.json`（记录 recipe 与 outputs 的 BLAKE3 哈希）；命中跳过执行（计数不变、无输出）；输入文件变更触发重跑；输出被篡改触发重跑并恢复原内容；输出被删除触发重跑；`--no-cache` 绕过命中、之后命中恢复；并发两进程同 key（recipe 睡 0.6 秒）总耗时 0.62 秒、只执行一次、两边均退出 0、输出正确，证实文件锁让第二进程阻塞后命中跳过。额外探针：缓存条目被写坏成非 JSON 时硬报错退出 1（`failed to read cache entry ... expected ident`），不自愈、不重跑——需手动删 `.justcache`，文档未提此行为。
- `--choose` 交互选择、信号转发、confirm、fallback 全局 justfile、Markdown justfile、stdin justfile 未做自写验证。
- 上游 18 个 ignored 集成测试未逐项打开，其中包含时序型 parallel/jobs 测试；自测只证明基本并行重叠，没有压测调度公平性、死锁或失败取消语义。
- 没测 release 构建性能、启动延迟和大 justfile 解析性能；本项目价值主要在语义与体验，不以吞吐见长。
- 公开 library API 无 semver 保证，未把它当 Rust 库嵌入验证；产品契约是 CLI。

## 对自研纯软件工具的启发

just 最值得学的不是语法，而是产品边界：**只解决“命令入口”这一件事，并把发现、参数、依赖、文档、补全、错误定位做完整。** 它没有因为能执行 shell 就顺手做构建缓存、环境管理、远程执行和通用编程；少数扩展如 cache 也要求显式契约。

对后续自研工具的直接启示：

- 先定义一个窄而高频的入口，再围绕它做自描述和错误体验，而不是堆功能清单。
- 能静态验证的错误不要等副作用发生后才报；错误信息要带位置、原因和可行动建议。
- 默认值应可观察、可预测；并行、缓存、覆盖、fallback 等有风险的能力显式开启。
- 内部模型要能 dump 成结构化数据，方便补全、文档和第三方工具接入。
- 测试以黑盒行为为主：命令运行器的契约就是 argv、stdout/stderr、退出码、文件副作用和工作目录，内部函数测得再多也不能替代端到端语义。

## 记录位置

- 本记录：`github-lab/100-just/README.md`
- 自写验证：`github-lab/100-just/test_just_verify.py`；cache 复测（2026-12-13）：`github-lab/100-just/test_just_cache_verify.py`（14/14）
- 克隆：`github-lab/just/`
- 构建目录：`~/tmp-build/just-target/`
- 上游测试日志：`~/tmp-build/just-cargo-test.log`
