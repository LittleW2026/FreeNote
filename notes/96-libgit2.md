# #96 libgit2/libgit2 — C 的 Git 实现（可链接的 Git 库）

- 版本：2.0.0-rc.1，master 快照 commit `e1f4f33`，Star 10,659（队列记录）
- 许可证：**GPL-2.0 + 链接例外**（COPYING 里明文 LINKING EXCEPTION：可以链接进闭源/异许可证程序，但改 libgit2 本身要 GPL）。只学思路，绝不抄代码进以后的 MIT 项目。
- 规模：`src/libgit2` + transports + streams + util 约 11.6 万行 C；公开头文件 69 个、约 886 个 `GIT_EXTERN` API；上游测试 336 个 .c 文件、clar 397 个套件。构建产物 `libgit2.so.2.0.0` 2.3 MB。
- 本机构建特性：Threads、HTTPS（OpenSSL）、SHA1（内置碰撞检测版）、SHA256（OpenSSL）、HTTP Parser（内置 llhttp）、Regex（内置 pcre2）、Xdiff（内置）、Compression（系统 zlib）、NTLM（内置）；SSH 关（没装 libssh2）、i18n 关。

## 一句话理解

Git 本体（#64 做过）是为命令行设计的：一堆子命令互相 fork、靠文本输出拼装。libgit2 是把同一套仓库格式（对象库、索引、引用、packfile、智能协议）重新实现成一个**可链接的 C 库**：没有子进程、没有文本解析，调用方拿到的是结构体和错误码。GitHub、GitLab、VS Code 的 Git 扩展、Cargo（拉依赖）底下跑的都是它或它的绑定（pygit2、nodegit、git2-rs）。它的意义是「Git 格式的第二实现」——格式兼容性就是它的全部价值，所以和系统 git 互操作是核心验证面。

## 工程实现（为什么这样分层）

1. **对象库是可插拔后端**：`git_odb` 挂一串 backend（loose 文件、packfile、mempack、alternates），按优先级查（pack 2 > loose 1）。loose 对象就是 zlib 压缩的 `"<type> <len>\0<data>"`，oid 是它的 SHA1——内容寻址，没有中央登记。pack 后端读 `.pack`+`.idx`，delta 链（ofs/ref delta）在这里展开；`indexer.c` 是收 pack 时边收边建索引的那一半。mempack 是给「只在内存里攒对象、最后一次性写出」的场景（push 时组 pack）。
2. **引用库同样可插拔**：refdb 后端有 fs（松散文件 + packed-refs）和 reftable 两种，`deps/reftable` 是内置的 reftable 实现。HEAD、分支、tag、reflog 都走这一层。
3. **索引是独立的一等公民**：`git_index` 是内存里的有序条目表 + 磁盘格式（DIRC，含 tree cache 扩展、冲突的 stage 1/2/3 条目）。add/commit/checkout/merge/status 全部围绕「HEAD tree ↔ index ↔ workdir」三方 diff 转——这正是 Git 的心智模型，libgit2 把它做成了显式 API：`git_diff_tree_to_index`、`git_diff_index_to_workdir`、`git_diff_tree_to_workdir_with_index` 各是一个函数。
4. **diff/merge 引擎内置**：xdiff（Myers）是 vendored 的 Git 同源代码；merge 是三方合并（找 merge base → 逐文件三方 → 冲突写进 index 的 stage 条目），rename 检测在 diff 层做相似度匹配。
5. **传输层分 smart/dumb**：transports/ 下 local、git（smart 协议）、http（smart over HTTP，llhttp 解析）、ssh（libssh2）；streams/ 是 TLS 抽象（openssl/mbedtls/schannel 三选一）。smart 协议的 pkt-line、want/have 协商、sideband 都在 smart_protocol.c。
6. **API 设计纪律**：所有结构体不透明（opaque），调用方只能拿指针；options 结构体带 `version` 字段 + `*_INIT` 宏，向后兼容地加字段；错误统一返回负数错误码 + 线程本地 `git_error_last()` 消息；每个对象有明确的 `_free`，引用计数只用在 repo/odb 这类共享对象上。`git_libgit2_init()` 必须先调（全局状态、线程、SSL 初始化），`git_libgit2_features()` 让调用方运行时探测编译期特性。
7. **只给原语，不给 porcelain**：这是和 git CLI 最大的哲学差异，也是我自写验证里踩的两个坑的根源（见下）。切分支要调用方自己 `checkout_tree(目标) → set_head`；快进合并要先 `git_merge_analysis` 判断、再自己移引用。库不替你做决定，因为嵌入方（IDE、服务端）要的决定和命令行用户不一样。

## 实测结果（全部本地）

### 自写验证 81 项全过，两次运行一致

`96-libgit2/test_libgit2_verify.c`，链接本地构建的 `libgit2.so`，仓库建在 `~/tmp-build/libgit2-verify/`：

- init/version 2.0/features（HTTPS 开、SSH 关，与 cmake 配置一致）
- init 仓库 → index add → write_tree → commit 全链；commit→tree→blob 对象模型逐层 lookup
- **内容寻址对照**：`git_blob_create_from_buffer` 的 oid 与系统 `git hash-object --stdin` 逐字相同
- revwalk 顺序、diff tree-to-tree + patch 文本（-world/+libgit2）、status 的 WT_MODIFIED/WT_NEW
- branch/checkout、merge_analysis 判定 fast-forward 并手动快进、真合并冲突（`git_index_has_conflicts`）+ 中止恢复
- annotated/lightweight tag、describe、stash save/pop、blame、revparse（含坏 ref 报错）
- odb 直写/读/exists、缺失对象返回 `GIT_ENOTFOUND` 且 `git_error_last()` 有消息
- config 往返、本地路径 clone 且 HEAD 一致
- **双向互操作**：系统 `git fsck --strict` 在 libgit2 建的仓库上干净、`git log` 看得到 libgit2 的提交；libgit2 打开系统 git 建的仓库读 commit 消息一致
- 另手动验证：系统 `git gc` 打包后（.pack/.idx/.rev 齐全），libgit2 读 packed HEAD 正常

### 上游测试

- clar `offline` 套件（`libgit2_tests -xonline`）：**3,132 用例，0 失败，51 跳过**，约 26 秒
- clar `util` 套件：**451 用例，0 失败，10 跳过**
- ctest 其余 10 个条目（gitdaemon/ssh/online/proxy/auth_clone 等）都要网络/守护进程，沙箱里不跑，如实记录
- 首次带沙箱环境跑 offline 有 3 个失败，全是 `remote::httpproxy`：沙箱同时设了大小写 `http_proxy`/`https_proxy`，libgit2 先查小写（curl 惯例，防 CGI 的 `HTTP_PROXY` 注入，remote.c:1142），而测试 initialize 只清大写——测试疏漏，库行为正确。干净环境（`env -i`）下 4 个 httpproxy 用例全过，offline 全量 0 失败。

## 踩的坑（都是我的用法错误，正好说明 API 哲学）

1. `git_checkout_tree(repo, obj, NULL)` 的默认策略是 `GIT_CHECKOUT_NONE`——什么都不做。切分支必须显式传 `GIT_CHECKOUT_SAFE`，且顺序是先 checkout 目标 tree（baseline 是 index，顺带更新 index）再 `git_repository_set_head`。`git_checkout_head` 只把 workdir 同步到 index，不按 HEAD tree 更新 index，单独用它切不了分支。
2. `git_merge` 不移动 HEAD、不做快进。快进要 `git_merge_analysis` → 判定 `GIT_MERGE_ANALYSIS_FASTFORWARD` → 自己 `git_reference_set_target` + checkout。真合并时 `git_merge` 把结果写进 index/workdir 并留 MERGE_HEAD，merge commit 也要调用方自己建。
3. index 路径是仓库内相对路径，传带仓库目录前缀的路径会静默 add 不进去（write_tree 写出空树），错误要到后面 lookup 才暴露——C API 不替你校验路径语义。

## 诚实缺口

- 网络传输没实测：smart 协议的 fetch/push、HTTP/SSH 传输只读了代码结构，没跑（沙箱出口受限，ctest 的 online/gitdaemon/ssh 条目全跳过）。本地 clone 走的是 local transport，不等于验证了 pkt-line 协商。
- reftable 后端、SHA256 仓库、commit-graph、midx 只确认了代码存在和上游套件覆盖（offline 3,132 用例里含），没自己单独构造场景测。
- 没测多线程并发访问同一 repo（库声称 repo 对象可跨线程、但单个对象不行），也没测大仓库性能。
- 2.0.0-rc.1 是预发布版，API 与 1.x 有破坏性变更（`src/cli` 是新加的 lg2 式 CLI），结论只对这个快照负责。

## 对自研项目的启发

- 「格式的第二实现」这种定位值得学：价值不在功能多，而在和既有生态逐字节兼容；验证方法也随之明确——拿参照实现（系统 git）双向对照，比自写断言有说服力。
- options 结构体带 version + INIT 宏，是 C 库做 ABI 向后兼容的教科书做法；opaque 结构体 + 明确 _free 所有权，是 C API 不把调用方逼疯的底线。
- 只给原语、不给 porcelain 的分层：核心库不做策略决定，策略留给嵌入方。以后做下载器工具时，引擎层和 CLI 层也该这么切。
- vendored 依赖（llhttp/pcre2/xdiff/zlib 都可内置也可系统）+ cmake 特性开关 + 运行时 features() 探测，是 C 项目处理可选依赖的完整套路。
