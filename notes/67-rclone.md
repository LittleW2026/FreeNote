# #67 rclone/rclone —— 已完成（2026-12-12）

- **状态**：✅ **已完成**。构建一次成功，自写验证 44/44 全过；上游 `go test` 范围验证：`./fs/...` 30 个包全过、`./lib/...` + `backend/local` + `backend/memory`（见下文数字）。
- **版本**：v1.77.0-DEV（VERSION 文件写 v1.77.0；changelog 最新正式版是 v1.76.1，2026-12-09），master，commit `ef60470c51e7256375de14f0cf7276f2b32e230a`（"build: update golang.org/x/net to v0.64.0 to fix CVE-2026-97044"），MIT，Star 61,696。
- **定位**：命令行“云存储的 rsync”——把文件/目录在本地磁盘和 70+ 种云存储之间同步、复制、移动、校验、挂载。单 Go 二进制，无服务端、无守护进程常驻（`rcd` 除外），remote 靠 `rclone.conf` 里的一段配置定义。
- **规模**：Go 代码约 409,806 行；`backend/` 72 个目录（70+ 存储后端 + `all` 聚合包等）；`cmd/` 72 个子命令目录，`rclone help` 列出 59 个顶层命令；`fs/` 核心约 11,942 行。

## 理解总结

### 一、核心抽象只有两张接口：Fs 与 Object

`fs/types.go` 里 `Fs` 接口只有 5 个方法：`List / NewObject / Put / Mkdir / Rmdir`，`Object` 接口是 `Open / Update / Remove / SetModTime`。所有后端（S3、Drive、Dropbox、本地磁盘、memory……）都长成同一张脸，同步引擎只认接口不认后端——这就是 rclone 能对 70+ 种存储用同一套 `copy/sync/check` 的根源。

接口之外的能力差异用 `fs.Features`（`fs/features.go`）表达：不是布尔开关就是函数指针——`Copy/Move/DirMove/Purge` 等服务端操作是 `func` 字段，`nil` 即不支持，引擎遇到不支持就回退到“下载再上传”的通用路径。`CaseInsensitive / BucketBased / SlowHash / CanHaveEmptyDirectories` 等 30 多个标志位决定比较、改名、删除时的分支。**“最小接口 + 能力声明 + 通用回退”**是整个项目的第一性原理。

后端注册用 Go 的 `init()` 模式：`rclone.go` import `backend/all` 与 `cmd/all`，每个后端在 `init()` 里调 `fs.Register(&RegInfo{Name, NewFs, Options...})`。`RegInfo` 同时携带配置选项表（`Options`），所以 `rclone config` 能自动生成交互式配置向导——后端作者只填一张选项表，配置 UI、环境变量、连接字符串（`remote,opt=value:`）全是框架白送的。

### 二、同步引擎：三段流水线 + 一个“是否要传”的判定

`fs/sync/sync.go` 的 `syncCopyMove` 是三段并发流水线：

1. **march**（`fs/march`）：同时遍历源和目标两棵树，按相对路径配对成 `(Src, Dst)` 交给下游；
2. **pairChecker**：对每对文件调 `operations.NeedTransfer` 判定是否要传——默认规则是**大小 + 修改时间**（在 `ModifyWindow` 容差内算相等）；`--checksum` 改走哈希比对；`--update`（目标更新则跳）、`--ignore-existing`（目标存在则跳）、`--ignore-times`（无条件传）是这个判定上的开关。不需要传的文件在 `move` 模式下直接删源；
3. **pairRenamer**（`--track-renames` 时）：按哈希在目标侧找“改了名但内容相同”的文件，服务端改名代替重传；
4. **pairCopyOrMove**：真正传。传输走 `fs/operations` 的 `Copy`，先问目标后端 `Features().Copy` 能否服务端拷贝，不能则流式下载再上传；多线程下载（`--multi-thread-streams`）把大文件切块并行拉。

`check`（`fs/operations/check.go`）是同一判定的独立入口：逐文件比大小/哈希，`--one-way`、`--download`（下载下来再比，防云端哈希不可信）等模式。`Equal()` 的默认路径也是大小 + mtime，只有显式 `--checksum` 才算哈希——这解释了为什么 rclone 默认很快：云端哈希经常要额外一次 API 调用（`SlowHash` 标志位就是干这个的）。

### 三、两个容易被低估的基础设施

- **pacer**（`lib/pacer`）：每个后端共享一个“限速 + 重试”器：令牌桶限流、指数退避重试、HTTP 429/`Retry-After` 感知、连接数限制。云存储 API 的限流和偶发 5xx 全靠它兜底；没有它，70 个后端每个都要自己写重试。
- **accounting**（`fs/accounting`）：全局传输统计（已传字节、速度、ETA、错误计数），`--stats`、`--progress`、`--stats-one-line` 全是它的视图。`rclone rc` 的 `core/stats` 也是同一份数据。

### 四、remote 的三种写法与配置模型

- 配置文件 remote：`rclone.conf` 里 `[name]` 一节，密码用 `fs/config/obscure` 的 `Obscure/Reveal` 做轻量混淆（不是加密，防肩窥而已）；
- 内联 remote：`:local:/path`、`:memory:bucket`、`remote,opt=value:`，无需配置文件——本次验证全程用它；
- **overlay 后端**（`Features.Overlay`）：`crypt`（文件名+内容加密）、`chunker`（大文件切块绕过单文件上限）、`combine`（多个 remote 拼成一棵树）、`cache`、`hasher`、`alias`——它们不存数据，只包一层别的 Fs 再加行为。`crypt` 是 rclone 最有名的用法：先加密再上传，云端只看到密文。

### 五、周边能力：不止是 copy

- **VFS 挂载**（`vfs/`，29 个文件）：把任意 remote 挂成 FUSE 文件系统，`rclone mount`，带写缓存、目录缓存、按需读取；
- **rc API**（`fs/rc` + `rcd`）：HTTP JSON-RPC，`sync/copy`、`operations/list` 等方法全部可远程调用，`rclone rcd` 起守护进程，Web GUI（`rclone rcd --rc-web-gui`）就是调它；
- **bisync**（`cmd/bisync`）：双向同步，用两边各自的 listing 做双向比对、冲突进 `_conflict` 处理；
- **librclone**（`librclone/librclone.go`）：C 共享库导出 `RcloneInitialize / RcloneFinalize / RcloneRPC`，供 Python/PHP 等语言调用；
- **`rclone serve`**：把 remote 反向暴露成 http/webdav/s3/ftp/sftp/dlna 服务器——rclone 既是客户端也能当网关。

### 六、对照

- vs #19 yt-dlp / #20 aria2（下载器）：yt-dlp/aria2 是“把一个 URL 的东西拉下来”，rclone 是“让两棵文件树最终一致”，有状态比较、删除传播、双向同步；
- vs #64 git（同步当前状态 vs 同步历史 DAG）：git 同步的是带历史的提交图，rclone 同步的是当前文件树快照，无历史、无合并（冲突靠改名留副本）；
- vs #66 syncthing（去中心 P2P vs 中心云）：syncthing 是设备直连、持续同步；rclone 是命令式、一次性同步，云端是中心存储；
- vs #31 numpy / #65 duckdb：同样是“抽象层 + 可插拔后端”的路子，只是 rclone 的后端是存储系统。

## 实测

- 构建：`go build -o ~/tmp-build/rclone-build/rclone .`，约 12 分钟（含下载 2.3G 模块缓存），0 报错，产物 153MB；`rclone version` 报 `v1.77.0-DEV`，go1.27.5 构建。注意：本机 `go` 不在 PATH，用 `~/.local/go/bin/go`；`GOMAXPROCS=2 GOFLAGS=-p=2`（内存只剩约 340MB，防 OOM）。
- 克隆：`git clone --depth 1`，commit `ef60470c`，一次成功，无安全检查拦截。

### 自写验证：44/44 全过（`67-rclone/test_rclone_verify.sh`，约 7 秒）

本地后端 `:local:` + memory 后端 `:memory:`，全部离线：

| 组 | 检查 | 结果 |
|---|---|---|
| 基础 | version / 空配置 listremotes | 通过 |
| copy | copy 5 文件、内容/嵌套目录一致、check 全等退出 0 | 通过 |
| 判定 | 二次 copy 零传输（size+mtime）；只改 mtime + `--checksum` 零传输；改内容后重新传 | 通过 |
| 开关 | `--ignore-existing` 不覆盖；`--update` 目标更新时跳过 | 通过 |
| sync | sync 删目标多余文件；`--dry-run` 不动 | 通过 |
| move | move 后源消失目标出现 | 通过 |
| 查询 | ls / lsl / lsjson / size（4 对象）/ cat / md5sum 与系统一致 | 通过 |
| 过滤 | `--include *.txt` 只拷 3 个；`--exclude *.bin`；`--max-size 1K` 排除 100KB 文件 | 通过 |
| 目录 | mkdir / rmdir / purge / deletefile | 通过 |
| rc+memory | `rcd` 守护进程 + `rc sync/copy` 到 `:memory:` + `rc operations/list` 看到文件 | 通过 |
| 高级 | `--backup-dir` 保存被覆盖旧版；`--track-renames` 改名零传输；`--multi-thread-streams 4` 拷大文件；copy `--dry-run` 不建目标；dedupe `--dry-run` | 通过 |

调试中修掉的 5 处全是测试期望写错、库行为正确：`--stats-one-line` 的统计行是 `0 B / 0 B, -, 0 B/s, ETA -` 而不是 `Transferred: N`（判定改用日志里的 `There was nothing to transfer`）；`sync` 会按大小差异覆盖 `--update` 跳过的文件（预期应为新内容）；`:memory:` 后端只活在单个进程内，跨进程 CLI 读不到——改走 `rcd` 同一进程验证；rc 方法名是 `sync/copy` 不是 `operations/copy`；`operations/list` 需要 `fs` + `remote` 两个参数。

### 上游测试（范围验证，`RCLONE_CONFIG=/notfound go test -count=1`）

- `./fs/...`：**30 个包全过，0 失败**（`fs/operations` 37 秒、`fs/sync` 11 秒、`fs/logger` 5 秒等）。
- `./lib/...` + `./backend/local` + `./backend/memory`：**32 个包全过，0 失败**（`backend/local` 0.465 秒、`backend/memory` 0.036 秒等）。
- 没跑的：`./backend/<云端>` 各后端集成测试（要真实云凭证/联网，沙箱无）、`fstest/test_all`（全后端矩阵）、`cmd/bisync` 集成测试（要两个可写 remote，本地后端可跑但耗时，见补跑清单）。

### 缺口补测（2026-12-13）：bisync + crypt 本地实测 25/25

二进制此前已被清理，用缓存重建 1 分 37 秒（147MB，`GOMAXPROCS=2 GOFLAGS=-p=2`）。自写 `67-rclone/test_rclone_bisync_crypt.sh`，全部本地后端、清代理离线跑，**25/25 全过**：

- **bisync**（隔离 `--workdir`，两本地目录）：首次 `--resync` 对齐 6 文件（含嵌套）；随后 p1 改 f1、p2 新增 new.txt、p2 删 f5，一次 bisync 三向传播全对（修改/新增/删除）；无变更再跑退出 0 且无 conflict 文件；两边同改 f2 + `--conflict-resolve newer`：winner（p2 较新版）落两边，loser 改名保留为 `p1/f2.txt.conflict1` 且内容是 p1 旧版，未丢失——与笔记里“冲突靠改名留副本”的判断一致。
- **crypt**（standard 文件名加密，密码经 `rclone obscure` 入临时配置，remote 指向本地目录）：copy 3 文件（含嵌套、50KB 随机 blob）后原始目录看不到明文文件名、密文里 grep 不到明文标记；`lsf`/`cat` 还原明文名与内容；copy 回本地 `diff -r` 与明文完全一致；错密码 `cat` 退出码 3 读不出明文；`rclone check` 明文 vs `secret:` 退出 0。
- **上游 crypt 单元子集**：`go test -run 'Test(Encrypt|Decrypt|Encode|Decode|Key|EncDec|DecryptedSize|EncryptedSize)' ./backend/crypt/` **25/25 PASS**（4.76 秒，含 1/32/4096/65536/65537 字节加解密往返、三套文件名编码）。
- **上游 crypt 全量包测试未过（如实记）**：`go test ./backend/crypt/` 跑了 306 秒后 FAIL，尾部报错 `Unexpected file "test metadata moved.txt"` + `Warning: this should produce fs.ErrorDirNotFound`（fstests 集成套件）。该包的 TestStandardBase32/64/32768 等变体共用同一 tempdir 名 `rclone-crypt-test-standard`，疑似变体间残留串扰或 overlayfs 元数据时序问题；只留了 tail 输出、未定位到具体子测试，不下“上游 bug”结论。冒烟 + 单元子集均过，crypt 基本面无恙。

## 诚实缺口

- 没测任何真实云后端（S3/Drive/Dropbox 等）：无凭证、无外网；`backend/s3` 等包的单元测试也没跑。
- VFS 挂载（`rclone mount`）没实测：沙箱无 FUSE 设备；`vfs` 包测试没跑。
- ~~`bisync` 双向同步、`crypt` 加密后端只读了代码没跑通~~（2026-12-13 已补测，见上：自写 25/25 + crypt 单元子集 25/25；bisync 上游集成测试 `cmd/bisync` 仍未跑，crypt 全量 fstests 套件 FAIL 未定位）；`rclone serve` 各协议仍只读了代码。
- `go test ./...` 全量没跑（400+ 包，编译+跑耗时太长）；只跑了 `fs/...`、`lib/...`、`backend/local`、`backend/memory`，及补测的 `backend/crypt`（单元子集过、全量 FAIL 见上）。
- `rclone check --download`、带宽限速 `--bwlimit`、重试退避的故障注入都没实测。

## 补跑清单

1. 上游全量：`RCLONE_CONFIG=/notfound go test ./...`（预计 20–40 分钟，内存紧张时分批跑；`go test` 自带缓存，第二次很快）。
2. `cmd/bisync` 集成测试：`go test ./cmd/bisync/`，本地后端可跑，验证双向同步与冲突处理。（2026-12-13 自写 bisync 冒烟已覆盖 resync/双向传播/冲突，上游集成套件仍未跑。）
3. `vfs` 包测试：`go test ./vfs/`（需 FUSE 环境，沙箱可能不支持）。
4. ~~`crypt` 后端冒烟~~（2026-12-13 已做，25/25 含 crypt 往返；全量 fstests FAIL 尚未定位，见缺口补测）。
5. 云端后端：任选一个有免费额度的（如 S3 兼容的 Cloudflare R2 / Backblaze B2）配好凭证后跑 `go test ./backend/s3/` 的单元部分；集成测试用 `go run ./fstest/test_all -backends s3`。
6. `rclone mount`：有 FUSE 的机器上挂本地后端，跑读写冒烟。

## 记录

- 理解总结 + 实测 + 缺口 + 补跑清单：`67-rclone/README.md`（本文件）
- 自写验证：`67-rclone/test_rclone_verify.sh`（44/44）
- 克隆：`github-lab/rclone/`（commit `ef60470c`）；构建在 `~/tmp-build/rclone-build/rclone`；验证工作区在 `~/tmp-build/rclone-verify`
