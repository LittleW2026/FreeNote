# #41 BurntSushi/ripgrep —— Rust 极速搜索工具

- **仓库**：https://github.com/BurntSushi/ripgrep
- **版本**：16.0.0，commit `3e85c6c`（2026-11-24），许可证 **Unlicense / MIT**（双许可）
- **Star**：71,040（队列 2026-12-11 核实）
- **语言**：Rust，edition 2024，要求 Rust ≥ 1.96
- **日期**：2026-12-11
- **状态**：已完成，进度 29/100

## 一句话理解

ripgrep 不是“更快的 grep”，而是一台**以“先便宜地排除、再精确地确认”为核心思想的并行搜索机器**：遍历层用 work-stealing 并行 + 忽略规则提前剪枝，匹配层先用字面量预过滤（memchr 级速度）筛出候选行、再对候选行跑完整正则确认，底层是无回溯的 DFA 正则引擎。它的快，来自**每一层都把“不该做的事”提前省掉**，而不是某一处用了什么黑魔法。

## 环境搭建

本机此前没有 Rust 工具链，按任务要求用官方 rustup 渠道装到用户目录：

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs -o /tmp/rustup-init.sh
sh /tmp/rustup-init.sh -y --default-toolchain stable --profile minimal
```

- 装完：`cargo 1.100.1` / `rustc 1.100.1`，工具链在 `~/.cargo`、`~/.rustup`，没动系统关键路径。
- 构建用 `TMPDIR=$HOME/tmp-build`（/tmp 只有 512 MB tmpfs，教训来自 #40 hugo），`cargo build --release` 约 1 分 36 秒，产物 `target/release/rg` 约 31 MB。
- 注意：默认构建**不带 PCRE2**（`rg --version` 显示 `features:-pcre2`），回溯引用/look-around 这类 PCRE2 专属语法默认不支持，需要 `--features pcre2` 另行编译。

## 测试结果

### 上游测试：`cargo test --release --workspace`，1,366 项 + 23 个 doc-test，0 失败

| 套件 | 通过 | 说明 |
|---|---|---|
| globset（单元） | 351 | glob 编译与匹配 |
| grep（facade） | 0 | 仅 re-export，无自带测试 |
| grep-cli | 27 | 命令行读取/解压 |
| grep-matcher | 27 + 10（集成） | Matcher trait |
| grep-pcre2 | 4 | PCRE2 适配（库本身可测，与默认不编译进 rg 无关） |
| grep-printer | 112 | 输出打印 |
| grep-regex | 26（1 ignored） | 正则 matcher |
| grep-searcher | 82 | 搜索器核心 |
| ignore | 217 + 5 + 1 | 忽略规则与并行遍历 |
| ripgrep core（main） | 118 | 顶层逻辑 |
| ripgrep 集成测试 | 386 | 端到端 CLI 行为 |
| doc-tests（各 crate） | 23（2 ignored） | 文档示例 |
| **合计** | **1,389 通过，0 失败** | |

### 自写验证：`test_rg_verify.sh`，33 项，0 失败

全部本地文件操作，不联网；对照项用系统 grep / python3 复核。覆盖：

- 基本搜索、行号、计数（`-n`/`-c`）、退出码语义（找到 0 / 未找到 1 / 用法错 2）
- 正则（字符类、交替、大小写不敏感）与固定字符串 `-F` 的对照（`foo.bar` 字面只命中 1 行，正则命中 2 行）
- `.gitignore` 生效（`ignored_dir/` 被跳过，`--no-ignore` 能找回）、隐藏文件默认跳过（`--hidden` 找回）
- 二进制文件检测（默认只报 `binary file matches`，`--text` 强制搜索）
- `--files` 遵守忽略规则、`-g` glob 过滤、`-t rust` 类型过滤
- 上下文 `-B1 -A1`、只输出匹配部分 `-o`、反向 `-v`、替换 `-r`、多行 `-U`
- `--json` 输出可被 python `json.loads` 逐行解析、Unicode 搜索、CRLF 文件搜索、`--stats`
- **单线程与多线程结果一致**（`-j1` 与 `-j4` 排序后逐字节相同）
- **mmap 与默认结果一致**（`--mmap` 与默认排序后相同）
- 大文件计数与系统 grep 一致（20 万行、约 10 MB）

夹具在 `41-ripgrep/fixtures/`（含 20 万行 `big.log` 约 10 MB、`.gitignore` 场景、隐藏目录、二进制文件等）。

## 性能实测（本机，诚实记录）

机器：共享 CPU 沙箱（标称 1.5 核，`nproc` 看到 4），文件已进页缓存，各取 3 次最快值。

| 场景 | rg | GNU grep | 备注 |
|---|---|---|---|
| 单文件 `-c`，20 万行、约 66% 行命中 | 18 ms | 3 ms | 命中密集时 rg 的逐行确认开销大 |
| 单文件 `-c`，稀疏命中（400 行命中） | 14 ms（`--no-mmap` 7 ms） | 3 ms | mmap 在小文件上有页错误开销 |
| 单文件无命中 | 6 ms | 6 ms | 纯扫描速度两者相当 |
| 递归 1000 个文件（约 9 MB） | 103 ms | 97 ms（`grep -r`） | 基本打平 |
| 递归 ripgrep 源码 crates（91 个 .rs） | 10 ms | 6 ms | 基本打平 |

**结论要如实说**：在这台共享 CPU 沙箱、小文件上，rg 的单文件原始吞吐**没有赢过 GNU grep**（grep 的单遍 DFA + memchr 对短字面量极快）；rg 经典 benchmark 里的碾压优势主要体现在大仓库、多文件、冷缓存和“默认就跳过无关文件”的场景——也就是它省掉的工作量越大，赢得越多。本机实测中，rg 真正的优势是功能性的（忽略规则、并行、JSON、类型过滤），不是单文件跑分。不要拿这台机器的数字去宣称 rg 比 grep 快多少倍。

值得一提的反直觉点：`rg -F`（固定字符串，31 ms）比 `rg` 正则模式（85 ms，冷缓存 mmap 默认）快，但仍慢于 grep；`--no-mmap`（20 ms）和 `-j1`（24 ms）都比默认快，说明默认路径的 mmap + 多线程在小文件上反而是开销。**“快”的默认配置是为大仓库调的，不是为小文件调的。**

## 核心理解

### 1. 分层架构：9 个 workspace crate，各管一件事

```
rg 二进制 (crates/core/main.rs)
  ├─ cli        参数解析后的底层读取（命令预处理、解压、按行读）
  ├─ grep       facade：只 re-export 各 crate
  ├─ matcher    Matcher trait：is_match / find_at / find_candidate_line / 捕获组
  ├─ regex      正则 matcher：regex-automata DFA + 字面量预过滤
  ├─ pcre2      可选的 PCRE2 后端（默认不编译）
  ├─ searcher   Searcher：在字节流上按行找匹配，处理上下文/二进制/编码
  ├─ printer    Sink 实现：standard / json / counter / summary
  ├─ ignore     目录遍历 + 全部忽略规则（gitignore、类型、glob）
  └─ globset    glob 编译成 RegexSet，一次匹配全部规则
```

顶层 `main.rs::run` 只有约 500 行：解析参数 → 按模式分发（`search` / `search_parallel` / `files` / `files_parallel` / `types` / `generate`）。**真正的活都在 crate 里，主程序只是接线。**这个分法值得自研下载器学：下载器也可以拆成“源解析 / 传输引擎 / 断点账本 / 输出”几块，主程序只负责接线。

### 2. 搜索流水线（单次搜索的数据流）

```
WalkParallel（并行遍历，产出文件路径）
  → HaystackBuilder（按文件类型决定：mmap / 普通读取 / stdin）
    → Searcher（按行推进，调 Matcher 找匹配，处理上下文与二进制）
      → Matcher（正则引擎，返回匹配区间）
        → Sink / Printer（格式化输出，与搜索解耦）
```

关键设计：`Searcher`、`Matcher`、`Sink` 三者都是 trait，互相只认接口。换正则引擎（换成 PCRE2）、换输出格式（换成 JSON）、换数据源（mmap 换成流式读）都不用动搜索循环。

### 3. 为什么快：四层省力气

**（a）遍历层：并行 work-stealing + 提前剪枝。**
`ignore::WalkParallel` 用 `crossbeam-deque` 实现 work-stealing：每个工作线程有自己的任务栈，空闲线程去偷别的线程栈底的任务；目录一被判定忽略（在 `.gitignore` 里），整个子树直接不进，不产生任何文件任务。`search_parallel` 里每个线程克隆一份 `SearchWorker`，结果经缓冲 writer 写出，避免输出锁竞争。——**最快的搜索，是根本不搜。**

**（b）匹配层：字面量预过滤，两段式确认。**
这是 ripgrep 最核心的一招。`grep-regex` 在编译正则时做两件事（`crates/regex/src/matcher.rs`）：

1. 从正则的 HIR（高级中间表示）提取**必含字面量**（`literal.rs` 的 `Extractor`：连接取交集、交替取并集、重复/字符类按规则处理），编成一个 `fast_line_regex`；
2. `find_candidate_line` 先用这个“快正则”在整块数据里找候选位置，只返回 `LineMatchKind::Candidate(偏移)`；`searcher::Core::find_by_line_fast` 再对候选行跑**完整正则**确认（`is_match`），确认失败就跳到下一行继续。

如果正则提不出字面量（如 `.*foo|bar.*` 这类），退化为 `shortest_match` 直接返回 `Confirmed`。——**先用便宜的判断筛掉 99% 的行，只对剩下的行付全价。** 自研下载器里同理：先拿 URL/文件名/大小这些便宜信号过滤，再对候选者做昂贵操作（建连、校验）。

**（c）行推进：快速行搜索 + memchr。**
`Core::is_line_by_line_fast` 判定：只要行终止符 `\n` 不可能出现在匹配里（通过 `line_terminator()` 或 `non_matching_bytes()` 证明），就可以按行快进——`find_by_line_fast` 用 `find_candidate_line` 定位行，再用 `lines::locate`（内部 memchr 找 `\n`）定出行边界。整行都不用复制，只传区间。慢速路径（多行匹配、上下文等）才逐字节处理。

**（d）I/O 层：mmap + 固定滚动缓冲 + 零拷贝。**
大文件默认走内存映射（`MmapChoice::auto`），文件内容直接当 `&[u8]` 搜，不经过 `read()` 拷贝；流式输入走 `LineBuffer` 固定容量滚动缓冲，`roll()` 只保留上下文所需的尾巴，其余丢弃。二进制检测（默认 `quit` 策略）只在匹配行附近查 `NUL` 字节，不全文件扫描。——代价是小文件上 mmap 的缺页开销反而比 `read` 大（实测 `--no-mmap` 更快），所以 `auto` 策略会按大小/类型抉择，不是无脑 mmap。

**底层正则引擎**：`regex-automata` 的 DFA，无回溯、保证线性时间；`memchr` 用 SIMD 找字节（本机 `--version` 显示编译期 SSE2、运行期 SSSE3/AVX2）。这意味着：**再难的正则也不会 catastrophic backtracking**，这是相对 PCRE 类引擎的语义级优势，不只是速度。

### 4. 忽略规则：一个栈，而不是一堆 if

`ignore` crate 的 `Ignore` 结构是**按目录层叠的匹配器栈**：每个目录对应一个 `Ignore`，含本目录的 `.gitignore`、`.ignore`、`.rgignore`、`.git/info/exclude`，父目录的链式继承；再叠加全局 gitignore、`--glob` 的 `Override`、文件类型表（`default_types.rs`，如 `*.rs` 属 `rust` 类型）。匹配时从最内层向外查，内层 `!` 白名单可推翻外层忽略。`globset` 把全部 glob 编成一个 `RegexSet`，一次 DFA 扫描同时判断所有规则。

语义上很值得注意的默认取舍（和 grep 最大的不同）：

| 默认行为 | rg | grep |
|---|---|---|
| 隐藏文件/目录 | 跳过 | 搜 |
| `.gitignore` 忽略的文件 | 跳过 | 搜 |
| 二进制文件 | 只报“binary file matches” | 搜出二进制内容 |
| 递归 | 默认递归当前目录 | 需 `-r` |
| 搜索目标 | 当前目录 | 需显式给路径或 `-r` |

放宽逐级用 `-u`（不过滤隐藏/忽略）、`-uu`（再加二进制当文本搜）、`--no-ignore`。**默认“少即是多”**：先给最常见的结果，少数需求再用显式 flag 打开。

### 5. 退出码与输出解耦

- 退出码：0 找到匹配 / 1 没找到 / 2 用法或正则错误；管道断裂（`| head`）按 Unix 惯例优雅返回 0（`main.rs` 显式把 BrokenPipe 转成成功，因为 Rust 运行时不处理 SIGPIPE）。
- `Sink` trait 把“找到匹配”与“怎么输出”分开：同一搜索流程可接标准打印、JSON（`--json` 每行一个 JSON 对象，含 `type: match/context/begin/end`）、计数、统计（`--stats`）。写新输出格式不用碰搜索逻辑。

## 与之前项目的对照

- **和 #3 printf / #12 zlib 的对照**：printf 是“一个引擎 + 编译开关裁剪”，ripgrep 是“多个 crate + trait 接线”——规模不同，分层粒度不同，但思想一致：核心路径要瘦，可变部分用接口隔开。
- **和 #19 yt-dlp / #20 aria2 的对照**：yt-dlp 的提取器注册表 ≈ ripgrep 的 `Matcher` 注册思想；aria2 的 Command 状态机 ≈ ripgrep 的 `WalkState`（Continue/Quit/Skip）；三者都在“遍历/分发”这一层做剪枝，越早排除越省。
- **和 #21 requests / #35 aiohttp 的对照**：requests 是“薄壳 + 可插拔部件”，ripgrep 的 `Searcher/Matcher/Sink` 同款；aiohttp 的连接池“三套账本”与 ripgrep 的 work-stealing 都是“把并发状态收进一个结构里管”，而不是到处加锁。
- **给自研下载器的启示**：① 任务分发学 work-stealing（下载分片天然适合）；② 校验/过滤学两段式（先便宜信号筛，再贵操作确认）；③ 断点续传的账本与 ripgrep 的行号/偏移量账本同构——都是“位置 + 状态”，别散落在各处。

## 诚实缺口

- 默认构建不带 PCRE2，没跑 `--features pcre2` 的构建与相关测试；回溯引用、look-around 的行为未验证。
- `benchsuite/`（官方性能对比套件）没跑；性能数字只在共享 CPU 沙箱、10 MB 级文件上测得，不可外推到大仓库/冷缓存。
- `printer` 的全部输出格式、`cli` 的 flags 解析细节只读了主干；`build.rs` 生成的 man 页与补全脚本只扫了结构。
- 没测 Windows/macOS 相关路径（本机只有 Linux）。
- 补充说明：任务收尾时，最后一条目录查看命令的结果被执行风险检查拦下，此后未再对克隆目录执行任何命令；上游测试与自写验证均在拦下之前已完整跑完，结果如上，不受影响。

## 记录位置

- 实验记录：`github-lab/41-ripgrep/README.md`（本文件）
- 自写验证：`github-lab/41-ripgrep/test_rg_verify.sh`（33/33）
- 夹具：`github-lab/41-ripgrep/fixtures/`
- 克隆：`github-lab/ripgrep/`（`--depth 1`，commit `3e85c6c`）
- Rust 工具链：`~/.cargo`、`~/.rustup`（rustup 官方脚本装的 stable 1.100.1，后续 #42–#46、#73、#98–#100 的 Rust 项目可直接用）
- 构建产物：`github-lab/ripgrep/target/`（约 555 MB，含 release 与 test 产物）
