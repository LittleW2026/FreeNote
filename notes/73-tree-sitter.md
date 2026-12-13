# #73 tree-sitter/tree-sitter —— 已完成（2026-12-12）

- **状态**：✅ **已完成**。自写验证 45 项全过；上游 `tree-sitter-generate` 单元测试 96/96；CLI 语料库测试 15/16 通过（唯一失败是 Ruby 错误语料库 1 个 heredoc 用例，系上游 master 运行时与旧版 Ruby 文法期望的错误恢复形状不一致，见下）；`changed_ranges` 相关上游测试 3/3 全过。进度 **64/100 → 65/100**。
- **版本**：0.28.0，master，commit `da65989db879090f13ef4dc46fa77b5ea81a7d63`，MIT，27,799 stars。
- **实验记录**：`73-tree-sitter/test_ts_api.c`（自写 C API 验证，45 项）；克隆在 `tree-sitter/`；CLI 构建在 `~/tmp-build/tree-sitter-target`；C 库 `tree-sitter/libtree-sitter.a`；验证用文法在 `~/tmp-build/ts-verify/basic_cst/`（test_ts_api.c 的副本也在 `~/tmp-build/ts-verify/`，探针 `probe_*.c` 同目录）。
- **构建**：`make libtree-sitter.a` 干净通过（C11，-O3，约 7 秒）；`cargo build -p tree-sitter-cli -j1` 通过（3 分 29 秒，CARGO_TARGET_DIR 在 /home 下；本机内存紧张，全程 -j1）。

## 这是什么

Tree-sitter 是**增量解析器生成器 + 增量解析库**，两部分：

1. **C 运行时 `libtree-sitter`**（`lib/src/`，约 13,289 行）：纯 C、无依赖，可嵌入任何应用。配合 CLI 生成的解析器，从源码产出具体语法树（CST），并在源码被编辑时**只重解析改动的部分**。目标是：通用（任何语言）、快（每次按键都能解析）、鲁棒（有语法错误也给出可用结果）、无依赖。
2. **Rust CLI**（`crates/cli` 等 9 个 crate）：构建工具。`generate` 读 `grammar.js` 生成 `parser.c`；生成完就不再需要 CLI。另有 `parse` / `test` / `query` / `highlight` 等命令。

它被 Neovim、Helix、Zed、GitHub（代码导航/高亮）等大量采用——编辑器每敲一个键都要重新解析一次文件，这就是它存在的理由。

## 理解总结

### 生成管线：grammar.js → parser.c

`crates/generate`（约 13,844 行）把上下文无关文法编译成 LR 解析表：

1. **解析文法**：`grammar.js` 在进程内用嵌入的 QuickJS 求值（`quickjs.rs`，rquickjs），不是 shell 出去调 node；产物是 JSON 形式的文法（`parse_grammar.rs`，格式由 `grammar.schema.json` 定义）。规则在内部统一表示为 `Rule` 枚举（`rules.rs`）：符号、字符串、正则、序列、选择、重复等。
2. **准备文法**（`prepare_grammar/`，8 个变换）：展开重复、提取词法、拍平文法、内联符号、处理别名……最后把文法拆成两份：**语法文法**（非终结符如何组合）和**词法文法**（终结符如何由字符组成）。
3. **建表**（`build_tables/`）：语法部分建 LR 解析表（`build_parse_table.rs`，含冲突检测与消解、表最小化 `minimize_parse_table`）；词法部分把正则/NFA 编成词法表（`build_lex_table.rs`，含大字符集处理）。另有 `token_conflicts`（共存 token 冲突）与 `coincident_tokens`。
4. **渲染**（`render.rs`，2,040 行）：把表写成 C 代码 `parser.c`——纯静态表（状态、动作、词法函数），无运行时文法解释。另产 `grammar.json` 与 `node-types.json`（节点类型与字段信息，供编辑器/查询用）。

### 运行时：GLR + 持久子树 + 增量复用

`lib/src/` 的核心机制（`lib/include/tree_sitter/api.h` 定义接口，ABI 版本 15，最低兼容 13）：

- **GLR 解析**（`parser.c` 2,488 行 + `stack.c` 1,002 行）：解析栈是**多版本**的（`StackVersion`，`MAX_VERSION_COUNT = 6`）。遇到文法歧义时分裂出多个栈版本并行推进，选代价最低的胜出；这就是它能处理上下文相关/歧义文法又不回溯重 lex 的办法。`stack.h` 的注释写明了关键点：pop 可能揭示多个曾被合并的版本。
- **持久子树**（`subtree.c` 1,198 行）：树节点是引用计数的不可变节点（`ref_count`，`ts_subtree_retain/release`）；小叶子节点以内联结构体存（`SubtreeInlineData`，利用指针最低位为 0 来区分内联与指针）。每个节点带 padding/size、解析状态、错误代价、has_changes 等摘要（summary），供增量复用快速比较。
- **增量重解析**：`ts_tree_edit` 沿编辑重叠的路径打上 `has_changes` 标记并调整位置；重解析时 `ts_parser__reuse_node` / `ts_parser__can_reuse_first_leaf` 判断旧子树能否复用（有 changes、依赖列号、外部扫描器状态变化等都不能复用）。未改动的子树原样保留，只重 lex/重解析改动区间——这就是“每次按键都解析”还能快的根源。
- **查询引擎**（`query.c` 4,888 行）：S 表达式模式编译成步骤序列（`QueryStep`：符号、字段、捕获 id、深度、否定字段列表），带谓词（`#eq?` / `#match?` 等）、量词捕获、基于 NFA 的分析预判。查询是高亮、代码导航、缩进的统一底座。
- **错误恢复**：缺失的期望 token 插 `(MISSING …)` 节点（实测：`answer = ` 解析出 `(MISSING number)`）；无法解析的片段包成 `(ERROR …)`；空输入整个根就是 `(ERROR)`。恢复是局部的——结构没变的部分不受影响。
- **外部扫描器**：文法可带手写 `scanner.c`，处理上下文相关词法（如 Python 缩进、Heredoc）；扫描器状态随子树序列化保存（`ExternalScannerState`，小状态内联存 24 字节），增量时可恢复。
- **其余**：`get_changed_ranges.c`（新旧树结构差异区间）、`tree_cursor.c`（游标遍历）、`lexer.c`（按字符集/NFA 驱动的词法器）、`wasm_store.c`（Wasm 语言支持，wasmtime）、`node.c`（节点 API：字段、父子、起止字节/行列）。

### CLI 之上的三层应用

- **highlight**（`crates/highlight`）：`HighlightConfiguration` = 语言 + 三份查询（highlights/locals/injections），把查询捕获映射到高亮名，支持注入语言（如 Markdown 里的代码块）和 HTML 渲染。
- **tags**（`crates/tags`）：ctags 式定义/引用提取，供代码导航。
- **loader**（`crates/loader`，2,319 行）：按需把 `parser.c` 编成 `.so`（缓存在 `~/.cache/tree-sitter/lib/`，实测生成 `basic_cst.so`），dlopen 后取 `tree_sitter_<name>` 函数；还负责在多个 parser 目录里按 scope/扩展名找语言。

## 实测结果

### 自写验证：45 项，0 失败（`test_ts_api.c`，C API 直调）

用 `test/fixtures/test_grammars/basic_cst`（文法：`document → assignment(name: identifier '=' value: number)`）生成解析器后直调 C API：

- 版本/ABI：`TREE_SITTER_LANGUAGE_VERSION` 15，生成解析器 ABI 15，语言名 `basic_cst`。
- 全量解析：`answer = 42` 的 S 表达式与预期逐字一致；字段 `name`/`value` 定位正确（identifier 0–6，number 9–11）。
- 增量重解析：`ts_tree_edit`（42→100）后旧树打标记——number/assignment/root 被标 `has_changes`，identifier 未被标；重解析后 number 变为 9–12，identifier 节点被复用。
- changed ranges：**同符号换文本**（42→100，仍是 number）→ 0 个区间；**换符号**（42→xy，number 变成 identifier，触发错误恢复）→ 1 个区间 `[0,11)`（错误恢复不局部，范围扩到整个文档）；插入 `2` 进 identifier → 区间恰好是插入的 `[6,7)`。
- 游标：document → assignment → identifier → `=` 逐级导航全对。
- 查询：`(identifier) @name (number) @value` 编译出 2 个模式 2 个捕获，`@name` 抓到 0–6、`@value` 抓到 9–12，各一次。
- 错误恢复：`answer = `（缺 number）→ `(MISSING number)`；空输入 → 根节点就是 `(ERROR)`。

### CLI 端到端（`basic_cst` 文法）

- `tree-sitter generate`：产出 `src/parser.c`（6.5KB）+ `grammar.json` + `node-types.json`，退出 0。
- `tree-sitter parse`：S 表达式与预期一致；`--cst` 输出与 `corpus.txt` 的期望逐行一致。
- `tree-sitter test`：语料库 1/1 通过，100%，203 bytes/ms。
- `tree-sitter query`：两个捕获都抓到（`@name` = answer，`@value` = 42）。
- `tree-sitter parse --edits "9 2 100"`：增量重解析后 number 变为 9–12，160ms 内完成。

### 上游测试（范围验证）

- **`cargo test -p tree-sitter-generate`：96/96 全过**（0.21 秒）：文法准备、token 展开、表构建、QuickJS 求值（含资源限制测试）、版本同步检查等。
- **`cargo test -p tree-sitter-cli -j1 changed_ranges`：3/3 全过**：`test_get_changed_ranges`（JS，换一个 token）、`test_changed_ranges_when_a_newly_included_range_nests_later_code`（C）、`test_get_changed_ranges_inside_rebuilt_subtree_with_error`（Go）。
- **`cargo test -p tree-sitter-cli -j1 corpus_test`：15/16 通过**：14 个真实语言的语料库（bash/c/cpp/embedded-template/go/html/java/javascript/json/php/python/rust/typescript，含 tsx）+ `test_feature_corpus_files`（102 个特性文法）全过；**唯一失败是 Ruby 语料库里的 1 个用例**（见下）。
  - Ruby 失败用例：`ruby_errors` 错误语料库的 "Heredocs with errors 2"（输入 `joins <<~SQL … ) \n c`）。期望 `(ERROR (identifier))`（identifier 包在 ERROR 节点内），实际产出 `(ERROR) (identifier)`（ERROR 只含 `)`，identifier 是兄弟节点）。11 次重试（`retry=10`，不同种子）次次一样，是确定性的错误恢复形状差异，不是随机失败；直接用 CLI 解析同一输入复现了同一结果。原因是当前 master 运行时与 fixtures.json 锁定的 Ruby 文法 v0.23.1（ABI 14，2023 年生成）的错误恢复期望不一致——上游真实差异，如实记录，未提 issue。

## 三个实测发现（都不是库的错，是我先踩的坑）

1. **`--edits` 是多值选项**：`tree-sitter parse --edits "9 2 100" example.txt` 会把 `example.txt` 也吞进 `--edits` 的值里，导致 paths 为空、CLI 改走 stdin 分支等输入，表现为挂起（50ms 轮询，`hrtimer_nanosleep`）。文件路径必须放前面：`parse example.txt --edits "9 2 100"`。空的 `Error: ` 是取消时 `bail!("\n")` 故意打的换行，不是报错信息缺失。
2. **`has_changes` 是旧树的标记**：`ts_node_has_changes` 的文档写的是“节点是否被编辑过”——标记打在 `ts_tree_edit` 后的**旧树**上，新树节点全是 false。查新树是查不到的。
3. **`get_changed_ranges` 比的是结构，不是文本**：同符号换文本（number 还是 number）返回 0 个区间，这是设计如此（文档：返回“句法结构变化的区域”）；只有符号/结构变了才有区间。`test_get_changed_ranges` 上游测试换 `null`→`nothing` 之所以有区间，是因为 token 从 null 关键字变成了 identifier，符号变了。

## 对照

- vs #52 libzmq / #57 valkey：同样是 C 核心 + 多语言绑定，但 tree-sitter 的 C 库是**纯计算、无 IO、无网络**的嵌入式库，复杂度全在解析算法而不在协议/并发。
- vs #59 FFmpeg：都是“一个 C 库 + 生成器”的结构（FFmpeg 是 configure 生成 config，tree-sitter 是文法生成解析器）；但 FFmpeg 的表是编译期静态注册，tree-sitter 的表是**文法编译期生成**的 C 代码。
- vs #63 imgui：imgui 是即时模式、每帧重建；tree-sitter 是增量模式、只重建改动部分——两种“快”正好相反。
- vs #64 git：git 的对象是内容寻址的不可变节点，tree-sitter 的子树也是引用计数不可变节点 + 摘要；都是靠“不可变 + 共享”换增量。

## 诚实缺口

- 完整 CLI 测试套件（共约 366 个测试）没全跑：只跑了 `changed_ranges`（3 个）和 `corpus_test`（16 个）。`query_test`（134 个）、`parser_test`（70 个）、`node_test`（39 个）、`highlight_test` 等需要全部 15 个语言夹具，jsdoc 未拉；且全量跑在 -j1 + 调试档下耗时很长，按范围验证收口。
- 没测 Wasm 绑定（`binding_web`、wasmtime）与 `tree-sitter playground`（tiny_http 服务）。
- 没跑 fuzz（`crates/cli/src/fuzz.rs`，需 libFuzzer 语料）与性能基准（`crates/xtask/src/benchmark.rs`）。
- 真实语言解析只覆盖到语料库级别：15 个语言中 14 个的 `test/corpus` 全部通过，Ruby 有 1 个错误语料用例失败（见上）；没做大文件解析速度实测。
- C 库只在 Linux x86_64 上构建验证；`make test` 在根 Makefile 里不存在（C 侧无独立测试目标，测试全在 Rust 侧）。
