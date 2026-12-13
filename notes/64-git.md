# #64 git/git — C 版本控制系统本身

- 仓库：git/git，GPL-2.0，Star 64,703
- 快照：master，commit `effcdde351a5f37d13f21ce6d2af9c61f156cfe6`（2026-12-09），版本 **2.98.0-rc1**
- 克隆：`git clone --depth 1` 成功，75 MB；本地目录 `github-lab/git/`，当前 461 MB（含构建产物与测试 trash）
- 规模：根目录 245 个 `.c` 文件、`builtin/` 130 个子命令实现、`t/` 1,063 个测试脚本
- 状态：**已完成，计入完成数，进度 61/100**

## 一、这是什么、为什么这样做

Git 是分布式版本控制系统，几乎所有开源项目（包括本实战的 100 个）都用它协作。它的核心设计选择，全部服务于一个目标：**让每一次提交都可验证、可离线操作、可任意合并**。

### 1. 内容寻址对象库：一切都是哈希

四种对象，全部按内容算哈希命名：

- **blob**：文件内容；**tree**：目录快照（文件名 → 对象哈希 + 模式）；**commit**：tree + 父提交 + 作者/提交者 + 消息；**tag**：指向对象的带签名注解。
- 默认哈希 SHA-1（`extensions.objectformat` 未设即 SHA-1），支持 SHA-256 仓库（`git init --object-format=sha256`），正在做哈希迁移。
- 意义：对象名就是内容指纹——传输时“有这个哈希吗”一句话就能去重；篡改任何字节都会改名，天然防篡改；commit 的父指针链让历史本身就是一条哈希链，`git fsck` 能验完整性。

### 2. 存储分两层：松散对象 + 打包文件

- 松散对象：单个 zlib 压缩文件，写操作快（commit、add 都先写松散对象）。
- 打包文件（packfile）：`git gc` / `repack` 把对象打包，delta 压缩（相似对象只存差异），`pack-objects` 按启发式挑 delta 基底；`.idx` 二分查找定位对象；**multi-pack-index** 跨多个包查一次；**bitmap** 让 `git clone` 不用逐个遍历对象就能算出要发哪些；**commit-graph** 把提交拓扑 + 生成号（generation number）预先算好，`log` / `merge-base` 不用逐个读 commit 对象。
- 意义：写路径快、读路径快、传输量小，三者靠“定期重组”换来，`git gc`、`git maintenance` 就是这个重组动作。

### 3. 索引（index）：工作区与对象库之间的缓存

- `.git/index` 记录每个已跟踪文件的 stat 信息（mtime、size、ino）+ blob 哈希。`git status` 先比 stat，stat 没变就不用读文件内容算哈希——这就是 Git 在大仓库里依然快的原因。
- 代价是 stat 缓存会“说谎”（racy-git：文件在同一秒内被改且大小不变），Git 用“可疑即重算”兜底。
- `git add` = 把文件内容写成 blob + 更新索引；`git commit` = 把索引写成 tree + 建 commit 对象。

### 4. 引用：分支、标签、reflog 都是指针

- 分支 = 指向 commit 的可移动指针（`refs/heads/*`），标签 = 指向 commit/tag 对象的指针。
- 后端三选一：**files**（每个引用一个文件）+ `packed-refs`（批量打包），或 **reftable**（新一代二进制紧凑格式，t0610 验证过）。
- **reflog** 记录引用每次移动的旧值，`reset --hard` 丢了的提交能从 reflog 找回；`git gc` 只清 reflog 过期后仍不可达的对象。
- **refspec**（`+refs/heads/*:refs/remotes/origin/*`）是 fetch/push 的映射规则；`fetch` 的本质是“把对方的对象拿过来，再按 refspec 移动本地远程跟踪分支”。

### 5. 传输协议：fetch-pack / upload-pack + bundle

- 本地传输（file://、本地路径）直接读对象库；智能协议是 `upload-pack` 在服务端算出“客户端缺哪些对象”，打包一次发过来。
- **bundle**（`git bundle create`）把同一批对象打成单个文件，离线 U 盘传仓库也能 clone/fetch——本机实测 bundle → clone → 再 fetch 增量，12 个提交完整无缺。
- 本次构建是 `NO_CURL=1`（见下），所以 http/https 智能协议不可用；上游测试里凡是走 http 的一律没跑。

### 6. 合并：ort 策略 + 重命名检测

- 默认合并策略 **ort**（Ostensibly Recursive's Twin）：先算 merge-base，再对三棵树做树级合并，重命名检测（相似度阈值）让“文件改名 + 对方改内容”能正确合到一起。
- 冲突时把冲突标记写进工作区文件，等人手工解决后再 `git add` 标记 resolved；`rerere` 能记住上次的冲突解法，下次自动复用。
- `rebase` 的本质是“把一串提交一个个 cherry-pick 到新基底上”，所以它要求工作区干净——实测中 rebase 因 b.txt 未提交的改动直接拒绝。

### 7. 多工作树、稀疏检出、子模块

- `git worktree add`：多个工作区共享同一个 `.git`，各有自己的 HEAD 与索引，适合并行改两个分支。
- **sparse-checkout**：只检出部分目录/文件，大仓库省磁盘；cone 模式只接受目录，文件级模式要 `--no-cone`。
- **submodule**：主仓库只记子仓库的 commit 哈希，子仓库是独立的完整仓库；`git submodule` 本身是 shell 脚本，构建树里没 `make install` 之前它不存在（见构建坑）。

### 8. 配置系统与可插拔点

- 配置分层 system → global → local → worktree，`includeIf` 按条件 include；`git config` 读写都走同一套解析器，`--type` 校验、`--unset`、`--list` 全部覆盖。
- 命令分发：`git.c` 按 argv[0] 查 builtin 表（130 个），找不到就去 execdir 找外部命令（`git-foo`），再找不到回落系统 PATH——这正是构建树未安装时 `git maintenance run --auto --detach` 报错的根因。
- **Rust 组件**：2.98 的 `libgitcore.a` 用 Cargo 构建（`Cargo.toml` 在仓库根），是 Git 逐步把核心逻辑迁往 Rust 的一步；构建必须有 cargo 在 PATH。

### 9. 测试框架本身也是工程

- `t/*.sh` + `test-lib.sh`：每个测试脚本自成一个临时仓库（trash directory），`test_expect_success` 记 TAP 结果，`prove` 并行跑。
- `t/unit-tests/`：C 单元测试（clar 风格），`make -C t/unit-tests` 编译出独立二进制。
- 全量套件 1,063 个脚本，本次只做范围验证（见实测）。

## 二、实测结果

### 构建（`$HOME/tmp-build/git-build`，安装到 `$HOME/tmp-build/git-install`）

踩了三个坑，都是构建环境的真实约束：

1. **libcurl 开发头缺失**（`/usr/include/curl/curl.h` 不存在）→ 首次构建失败；改用 `NO_CURL=1` 重新构建。代价：无 http/https 传输。
2. **cargo 不在 PATH** → 第二次构建失败（`cargo: not found`，Git 现在要 Cargo 编 `libgitcore.a`）；`PATH=$HOME/.cargo/bin:$PATH`、`CARGO_TARGET_DIR=$HOME/tmp-build/cargo-git` 后成功。
3. **构建树直接跑 `git` 会误用系统 git 2.43**：构建树的 execdir 不存在，`git maintenance run --auto --detach` 报 `unknown option 'detach'`（2.43 的 maintenance 没有 `--detach`），`git submodule` 找不到脚本，`git init` 报 templates 找不到。`make install` 到 `$HOME/tmp-build/git-install` 后三者全好。

构建命令：`make -j4 NO_CURL=1 PATH=$HOME/.cargo/bin:$PATH CARGO_TARGET_DIR=$HOME/tmp-build/cargo-git`，随后同参数 `make install prefix=$HOME/tmp-build/git-install`。产物：**git 2.98.0-rc1**。

### 自写验证：70/70 全过

脚本 `test_git_verify.sh`（用已安装的 2.98.0-rc1 跑），分 30 组覆盖：init / hash-object / cat-file / add-commit / config / 分支 / 快进+三路+冲突合并 / tag+describe / stash / rebase --onto / cherry-pick / reset+amend+revert / diff / ls-files+ls-tree+rev-parse+show-ref / blame+grep+log -S+--grep+shortlog / fsck / gc / verify-pack / commit-graph / notes / worktree / bundle / 本地远端 clone+fetch+push / archive / format-patch+am / bisect / clean+mv+rm / sha256 仓库 / .gitignore+check-ignore / sparse-checkout / submodule / rev-list+for-each-ref+cat-file --batch-check / update-ref+symbolic-ref / show+describe+log --graph。

调试过程连挖 5 个真问题（全是自写脚本的错，不是 git 的错，但每个都对应一条 git 的真实语义）：

- `git cherry-pick -q`、`git revert -q` 在 2.98 里根本不存在 `--quiet` 选项，直接报 usage——这两个子命令没有 -q。
- merge 提交的 `HEAD~1` 只跟第一父提交，所以 reset 后计数是 7 不是 8；`rev-list --count HEAD` 在冲突解决后是 9（合并把对方分支的 c1 提交也带进来了）。
- `git commit --amend` 会改写提交哈希，之前打的 v1.0/v1.1 标签还指着旧哈希，之后 `git describe` 找不到标签——amend 后必须重打标签。
- `git log -S` 默认不看 merge 提交的 diff，加 `-m` 才会看；`-m` 会把 merge 提交按父提交各输出一次，所以计数是 2 不是 1。
- `git bisect log` 输出的是 `first 'bad' commit`（带引号），grep 模式要带引号才命中。
- 另：rebase 要求干净工作区；sparse-checkout cone 模式只接受目录，文件级要 `--no-cone`。

最终结果：**PASS=70 FAIL=0**。

### 上游测试（范围验证）：3,785 项，root 跑 1 失败（环境原因；2026-12-13 以 nobody 重跑 t1300 后清零）

25 个测试文件，`prove -j4` 跑：

| 文件 | 内容 | 结果 |
|---|---|---|
| t0000-basic.sh | 基本操作 | ok |
| t1006-cat-file.sh | cat-file | ok |
| t1007-hash-object.sh | hash-object | ok |
| t1010-mktree.sh | mktree | ok |
| t1300-config.sh | 配置系统（527 项） | root 跑 1 失败；2026-12-13 以 nobody 重跑 **527/527 全过**（见下） |
| t1400-update-ref.sh | update-ref | ok |
| t1500-rev-parse.sh | rev-parse | ok |
| t2018-checkout-branch.sh | checkout 分支 | ok |
| t2203-add-intent.sh | intent-to-add | ok |
| t3200-branch.sh | branch | ok |
| t3400-rebase.sh | rebase | ok |
| t3404-rebase-interactive.sh | 交互式 rebase | ok |
| t5300-pack-object.sh | 打包 | ok |
| t5310-pack-bitmaps.sh | 位图 | ok |
| t5500-fetch-pack.sh | fetch-pack | ok |
| t6000-rev-list-misc.sh | rev-list | ok |
| t6010-merge-base.sh | merge-base | ok |
| t7004-tag.sh | tag | ok |
| t7102-reset.sh | reset | ok |
| t7060-wtstatus.sh | 状态显示 | ok |
| t0610-reftable-basics.sh | reftable 后端 | ok |
| t6300-for-each-ref.sh | for-each-ref | ok |
| t7700-repack.sh | repack | ok |
| t4216-log-bloom.sh | log 布隆过滤 | ok |
| t7400-submodule-basic.sh | 子模块基础（124 项） | ok |

**唯一失败（已补跑清零）：t1300-config.sh 第 527 项 `refuse to "overwrite" a read-only file`**。该测试是 `POSIXPERM` 标记的：把全局配置文件 `chmod a-w` 后，`git config set` 应当被拒绝。但本机以 root 运行，root 绕过只读权限位，写入成功。纯沙箱 root 环境产物，非 git 缺陷；同类 root 权限问题此前在 sqlite（#13）、postgres（#56 分析）里也出现过。

**2026-12-13 缺口补跑**：把已构建的 git 树 reflink 复制到 `~/tmp-build/git-nobody` 并 `chown -R nobody:nogroup`（原树权限未动；副本里 `GIT-BUILD-OPTIONS` 与 `bin-wrappers/*` 的原树绝对路径改指副本），清代理变量、`HOME`/`TMPDIR` 指到 `/home` 下 nobody 专属目录，以 `nobody`（uid 65534）重跑 `./t1300-config.sh`：**527/527 全过**（`# passed all 527 test(s)`，日志 `~/tmp-build/t1300-nobody.log`），第 527 项只读文件拒绝写入通过。旧结论「纯 root 环境产物」得到实测证实，未被推翻；25 个代表文件至此无未清失败。

C 单元测试：`t/unit-tests/bin/unit-tests`，**267/267 全过**。

## 三、诚实缺口

- ~~t1300 第 527 项因 root 失败~~ **已补（2026-12-13）**：以 nobody 重跑 t1300，527/527 全过，见上文。
- **全量 `make test` 没跑**：1,063 个测试文件，只跑了 25 个有代表性的。http/https、svn、cvs、send-email、daemon、p4、gitweb 等需要网络或外部工具的测试一律未跑（且 `NO_CURL=1` 构建下 http 测试本来就跑不了）。
- **性能基准没跑**：没有对大仓库做 clone/fetch/log 的耗时对比，没有测 pack-objects 的 delta 效率。
- **reftable 只跑了基础测试**，没把它设为默认后端跑全流程；fsmonitor、scalar、partial clone 的大规模场景没测。
- **没测 GUI/credential helper 等外围件**：git-gui、gitk、osxkeychain 等不在验证范围。

## 四、学到的东西（给自研纯软件工具的启示）

1. **内容寻址是“免费”的去重与校验**：对象名就是内容哈希，传输、缓存、去重、验完整性全用同一套机制，不用另写。这对下载器类工具也有借鉴意义——按哈希分块，断点续传和去重天然成立。
2. **写路径快、读路径快、传输量小，三者不可兼得**：Git 用“写时松散、定期打包重组”换三者平衡；`gc`/`maintenance` 是后台重组动作，不是可有可无的清理。
3. **可插拔的后端 + 稳定的瓷器/ plumbing 分层**：130 个 builtin 全是 plumbing 之上的薄瓷器；换存储后端（files → reftable）不用动上层。做工具时先把“核心数据模型”定死，再套 UI。
4. **测试框架本身就是产品的一部分**：1,063 个脚本、每个自带临时仓库、TAP 输出、`prove` 并行——Git 的质量来自这套随仓库一起演进的测试资产，不是事后补的。

## 五、补跑清单

无。本项验证未被拦，一次性完成。
