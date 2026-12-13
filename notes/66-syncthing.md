# #66 syncthing/syncthing —— 已完成（2026-12-12 补跑计入）

- **状态**：分析 2026-12-12 先行（当时构建和测试被安全检查拦住未跑、未计入）；
 2026-12-12 11:09 统一批准 21 个补跑项目都跑后，按轻到重顺序第五个补跑，
 验证全部跑完，**计入完成数，进度 83/100 → 84/100**。实测结果见文末「补跑实测」。
- **版本**：main 快照，commit `59e6e8f43567d40e4fdedc1bab78236ba4ca1442`（取自 `.git/packed-refs` 的只读查看，未在克隆内运行 git）；man 页标注 v2.1.0（2026-10-21），relnotes 已有 v2.2.0.md，属 v2.1 之后、v2.2 之前的主线。MPL-2.0，Star 91,629。Go 1.26.2（`go.mod`），本机 Go 1.27.5 满足要求。
- **一句话**：无中心服务器的持续文件同步——两台以上设备各自维护文件夹的本地模型，互相交换索引，趋同到全局模型；只传缺失或过时的块。

## 一、它解决什么问题（业务逻辑）

云盘同步的前提是信任一家中心服务器：你的文件先上传到它，再分发给你的设备。Syncthing
把这个前提拿掉：设备之间直接对话，没有任何一台服务器经手你的文件内容（只有可选的
发现服务器和中继服务器帮忙找地址、转发流量，且中继看到的只是 TLS 加密流）。

README 的目标清单按重要性排序，第一条就是 **Safe From Data Loss（不丢数据）**，
第二条 **Secure Against Attackers（不被攻击者窃改）**，然后才是易用、自动、处处可
用、面向个人。这个排序解释了后面几乎所有工程选择：宁可生成冲突副本也不覆盖用户文
件；写文件先写临时文件、fsync 后再原子改名；删除也要进版本管理而不是直接丢掉。

## 二、核心货币：设备、文件夹、索引

- **设备（Device）**：每台设备首次启动生成密钥对（v2.0 起 256 位 Ed25519，此前是
 384 位 ECDSA，再早是 3072 位 RSA），存为 `key.pem` + 自签名 `cert.pem`。设备 ID
 就是证书 DER 的 SHA-256，base32 编码后按 13 字符一组切成 4 组、每组加一个 Luhn
 校验位、再用 `-` 连接，如 `I6KAH76-66SLLLB-…-3PSROAU`。ID 即公钥的哈希：认证
 = 核对证书哈希，无需 CA、无需中心注册表，第一次连接靠用户人工比对 ID（或扫码）。
- **文件夹（Folder）**：同步的基本单位，有 ID（字符串）和人类可读的 label。四个
 类型：SendReceive（双向，默认）、SendOnly（只发不收）、ReceiveOnly（只收不发）、
 ReceiveEncrypted（收加密数据，见 §七）。
- **本地模型 vs 全局模型**：每个设备对每个文件夹维护一份本地模型（文件元数据 +
 块哈希），通过 Index 消息发给集群；所有设备本地模型的并集、每文件取版本最高的
 一份，就是全局模型；每个设备努力把自己的文件夹拉到与全局模型一致。
- **文件（FileInfo）**：名字（相对文件夹根、UTF-8 NFC、斜杠分隔）、类型（文件/
 目录/符号链接）、大小、权限位、mtime（秒 + 纳秒）、`modified_by`（最后改动的
 设备短 ID）、`deleted`、`invalid`、`sequence`（本设备单调递增的本地时钟）、
 `block_size`、块列表（每块 offset/size/SHA-256）。文件夹 + 名字唯一标识一个
 文件；文件夹 + 名字 + 版本向量唯一标识某时刻的文件内容。

## 三、版本向量：冲突的裁决者

`lib/protocol/vector.go`：每个文件带一个版本向量，计数器以设备短 ID（设备 ID 的
前 64 位）为键、单调递增的值为值。

- `Update(id)`：把指定计数器设为 `max(旧值+1, 当前墙钟秒)`——值里混了墙钟时间，
 所以单调递增即使在时钟回拨时也有保障；代价是计数器值本身没有业务含义，只用
 于比较。
- `Compare`：逐计数器比较，返回 Equal / Greater / Lesser / Concurrent（实现上
 为稳定排序又把并发拆成 ConcurrentGreater / ConcurrentLesser 两个方向）。
- `Merge`：逐计数器取最大值。
- 冲突判定在 `FileInfo.InConflictWith`：新版本严格大于旧版本 → 不是冲突；否则
 看内容——新版本若基于旧内容（`PreviousBlocksHash == 旧 BlocksHash`）→ 不是
 冲突；否则是真冲突。`WinsConflict`：先比有效性（invalid 的输），再比 mtime，
 mtime 相等时比版本向量的 ConcurrentGreater 方向。输的一方不被删除，而是改名
 成 `.sync-conflict-<日期>-<时间>-<设备短ID>.<原名>` 留在原地——这就是“不丢数
 据”在代码层的体现。v2.0 起删除也可以成为冲突的胜出方，胜出的删除会把文件移
 进冲突副本。

## 四、块：传输的最小单位

- 块大小 128 KiB–16 MiB，2 的幂；规则是“使文件块数少于 2000 的最小块大小”，
 0–250 MiB 用 128 KiB，16 GiB 以上用 16 MiB（`protocol.BlockSizes`、`BEP`
 的块大小表）。实现上文件一旦按某块大小建过索引，长大后可保留原块大小。
- 每块一个 SHA-256；空文件是 1 个 0 字节块，哈希就是 SHA-256("") =
 `e3b0c442…`。`lib/scanner/blocks.go` 的 `Blocks()` 用 32 KiB 缓冲 + 池化的
 SHA-256 实例逐块算哈希；`Validate()` 收到块后验哈希再落盘。
- 只传缺失或过时的块：一次改动 1 字节只重传 1 个块。v2.0 删掉了“滚动哈希检测移
 位数据”（实测几乎从不奏效，反而拖慢扫描与同步）。

## 五、BEP v1：线上的协议（`man/syncthing-bep.7`）

协议栈：BEP / TLS 1.3 / 可靠传输（TCP 或 QUIC）。

- **Hello**（认证前）：魔数 `0x2EA7D90B` + int16 长度 + protobuf（设备名、客户端
 名、版本）。即使认证失败也要先发 Hello 再断开。
- **认证后消息**：int16 头长度 + Header（类型 + 压缩）+ int32 消息长度 + 消息体。
 8 种消息：`ClusterConfig`（连接建立后第一条，可含 index_id/max_sequence）、
 `Index`（全量）、`IndexUpdate`（增量）、`Request`（要一块数据，可带期望哈希；
 对方可复用别的同哈希块）、`Response`（数据或 NO_ERROR/GENERIC/NO_SUCH_FILE/
 INVALID_FILE）、`DownloadProgress`（每 5 秒，宣告临时文件里已有的块，见 §六）、
 `Ping`（90 秒无消息时保活）、`Close`。压缩只对元数据（METADATA）或全部
 （ALWAYS）用 LZ4，小于 128 字节不压；单条消息硬上限 500 MB。
- **增量索引（delta index）**：每文件一个 `sequence`（本设备单调时钟），每文件
 夹一个随机 64 位 `index_id`；`{index_id, max_sequence}` 唯一标识某个时刻的索
 引快照。重连时双方在 ClusterConfig 里交换自己已知的对方 `{index_id,
 max_sequence}`，对方只发 sequence 更大的 IndexUpdate——大索引、频繁重连时
 省掉全量 Index。发送方必须按 sequence 递增顺序发索引数据。

## 六、同步引擎：扫描 → 模型 → 拉取

主循环在 `lib/model/`（`model.go` 约 3500 行是中央 Model 接口；`folder.go` 是
文件夹状态机；四种文件夹各一个实现：`folder_sendrecv.go` 约 2300 行、
`folder_sendonly.go`、`folder_recvonly.go`、`folder_recvenc.go`）。

1. **扫描（`lib/scanner/`）**：`walk.go` 的 walker 遍历目录，fsnotify 监听变更
 + 定期全量重扫；变化判断用 mtime + 大小（mtime 容差窗口可配）；文件名自动
 归一化到 UTF-8 NFC；`.stignore` 做 gitignore 风格的忽略规则（含 `(?d)`“可删
 除目录”语义）；可选项：扫描属主、扩展属性；哈希并行度可配。扫出的 FileInfo
 批量写进数据库（`fileinfobatch.go`）。
2. **模型更新**：收到 Index/IndexUpdate → `indexhandler.go` 写库、更新全局模
 型、算出“需要拉取”的文件队列。拉取顺序可配（随机/字母/最小/最大/最旧/最新，
 `lib/config/pullorder.go`）。
3. **拉取（puller）**：按队列取文件，先查块索引（`internal/db` 的 blocks 表）看
 本地别的同名/异名文件是否已有相同哈希的块——有就直接复制，零网络传输；
 缺的块向拥有该块的设备发 Request（`blockpullreorderer.go` 调度发块顺序，
 优先拉稀有块、顺序块）；数据写进临时文件 `.syncthing.<name>.tmp`，全部块到
 齐、验哈希后 fsync、原子改名覆盖原文件，再发 IndexUpdate 告诉集群。
4. **共享未完成块**：下载中的设备每 5 秒发 DownloadProgress，宣告临时文件里
 已有的块索引；别的设备可以直接从它的临时文件拉这些块（Request 的
 `from_temporary` 位）——大文件在集群里像 BitTorrent 一样多源并行。

## 七、存储：v2.0 从 LevelDB 换成 SQLite

`internal/db/interface.go` 定义的 `DB` 接口是索引库的全部操作面：`Update`（写
一批 FileInfo）、`GetDeviceFile` / `GetGlobalFile`、按 sequence 迭代本地文件
（供增量索引）、`AllNeededGlobalFiles`（拉取队列的来源）、块索引的
`DropBlockIndex` / `PopulateBlockIndex`（v2.1 起可关块索引换更小的库）、
`GetIndexID` / `SetIndexID`、KV 杂项。v2.0 的重大变更就是把后端从 LevelDB 换成
SQLite（`modernc.org/sqlite`，纯 Go、无 CGO，代价是部分小众平台不再提供预编
译包）；首次启动做迁移，大库会比较慢。删除的条目不再永久保留，15 个月后遗忘
（`--db-delete-retention-interval` 可调）。`internal/db/olddb/` 里还留着旧
LevelDB 实现的迁移代码。

## 八、连接、发现与 NAT 穿透

`lib/connections/service.go` + `lib/discover/`：

- **监听**：默认 TCP 22000 + QUIC 22000/UDP；防火墙要放行的还有本地发现用的
 21027/UDP。
- **发现三路**：静态地址（配置里写死）、本地发现（21027/UDP 广播/组播，见
 `lib/beacon/`）、全局发现（向 `discovery.syncthing.net` 公告设备 ID + 外网
 地址；`lib/discover/global.go`）。信任的“引入器”设备可以把新设备介绍进集群。
- **NAT 穿透**：UPnP（`lib/upnp/`）、NAT-PMP（`lib/pmp/`）、STUN（`lib/stun/`，
 判断 NAT 类型）；穿不透就走中继（`lib/relay/` + 独立的 `strelaysrv` 服
 务，`relays.syncthing.net` 池），中继只转发 TLS 密文。
- **多连接**：v2.0 起 v2 设备之间默认开 3 条连接——1 条走索引元数据、2 条走
 数据交换，元数据不再被大数据块堵住。

## 九、不可信设备加密（ReceiveEncrypted）

`lib/protocol/encryption.go`：文件夹设了密码后，发给“不可信”设备的数据在本地
就加密：文件夹密钥由密码经 scrypt + HKDF 派生；每个文件一个文件密钥；文件内容
用 XChaCha20-Poly1305 加密，文件名哈希后加密，目录名加 `.syncthing-enc` 后缀；
最小填充块 1024 字节（`minPaddedSize`，掩盖文件大小）；元数据用 AES-SIV
（miscreant）加密。对方设备只有密文和加密后的索引，解密需要密码；它照样可以
把密文再同步给别的设备——这就是“把不受信任的服务器当存储用”的设计。密钥缓存
用 LRU（文件夹密钥 1000 条、文件密钥 5000 条）。

## 十、版本管理与服务组织

- **版本管理（`lib/versioner/`）**：simple（保留 N 个旧版）、staggered（按
 时间梯度：最近 1 小时每 30 秒一个、1 天内每小时一个、30 天内每天一个、更
 久每周一个）、trashcan（全进回收站目录）、external（调外部命令）。被同步
 覆盖/删除的文件先按策略归档。
- **服务组织**：`lib/syncthing/syncthing.go` 把所有子服务挂进 suture supervision
 树（`thejerf/suture/v4`，带重启策略）；配置是 XML（`config.xml`，`lib/config/`
 含 20+ 次迁移逻辑）；REST API + 事件流 API + 内嵌 Web GUI（`gui/`）；认证支
 持 API key、LDAP；`lib/api/` 暴露文件夹/设备/连接状态；用量统计默认关闭。
- **构建**：`go run build.go`（`build.go` 是 Go 写的构建脚本），产物进 `./bin`；
 protobuf 用 buf 生成（`proto/bep/`、`proto/discoproto/` 等）；GUI 静态资源编
 进二进制（`script/genassets.go`）。
- **v2.0 的其他大变更**：结构化日志（slog，`--log-level`，按包调级别，新增
 WARNING 级）；命令行解析现代化（kong，单横线长选项废除，serve 子命令化）；
 不再自动建默认文件夹；删除参与冲突裁决可胜出。**v2.1**：设备/文件夹可在 GUI
 分组；支持 HTTP(S) CONNECT 代理；文件夹可关块索引；GUI 会话时长可配。
 **v2.2.0**：安全修复——受信任的对端之前能伪造请求，拿到发给别的对端/文件夹
 的块数据，绕过文件夹隔离。

## 十一、对照（与已做项目）

- **vs #64 git**：两者都是“内容寻址 + 同步”，但 git 同步的是历史 DAG（提交
 链），syncthing 同步的是当前状态（每个文件一个版本向量）；git 的冲突要人
 解，syncthing 的冲突自动裁决 + 留冲突副本；git 的对象不可变、syncthing 的
 块可复用但文件是活的。
- **vs #57 valkey / #54 mosquitto**：那两个是中心服务器（客户端连服务器），
 syncthing 是去中心 P2P（设备直连，服务器只帮忙找地址）；valkey 的数据在内存
 里、mosquitto 的消息过一下就走，syncthing 的状态要落盘进 SQLite 索引库。
- **vs #52 libzmq**：libzmq 是消息模式的积木（PUB/SUB、PUSH/PULL），syncthing
 是拿 TCP/QUIC + TLS + protobuf 自己搭的完整应用协议 BEP；libzmq 不管持久化，
 syncthing 的一半代码在管“磁盘上的文件和数据库里的索引一致”。
- **vs #65 duckdb**：都是“嵌入式、单进程、无服务器”，但 duckdb 是进程内分析
 引擎（SQL → 向量化执行），syncthing 是进程内同步引擎（扫描 → 索引 → 拉取）；
 两者都把“零运维”当卖点。
- **vs #59 FFmpeg**：FFmpeg 是“什么都能解”的编解码库，syncthing 是“什么文
 件都能同步”的同步器；共同点是协议/格式兼容性都是核心资产（BEP 的向后兼容
 约束和 FFmpeg 的编解码矩阵是一个量级的负担）。

## 诚实缺口

- 补跑后已实测：构建、自写 36 项、上游核心包单元测试、双实例真实同步
 （含冲突副本）。仍未实测的：QUIC 传输（沙箱禁 UDP）、本地/全局发现、
 中继、NAT 穿透、不可信设备加密（ReceiveEncrypted）、版本管理策略的
 实际归档行为、增量索引在重连时的省流量效果、多连接（1 索引 + 2 数据）
 的实际分工。
- 细节上有几处只读到接口层没深挖：`folder_sendrecv.go` 的拉取器状态机
 （`sharedPullerState` 的并发细节）、`lib/model/queue.go` 的拉取队列调度、
 `lib/connections` 的 QUIC 握手细节、SQLite 索引库的具体表结构
 （`internal/db/sqlite/sql/`）、中继协议的帧格式。
- 版本向量 `Update` 里混墙钟的做法、删除保留 15 个月、块索引可关这三处，
 只读了实现与文档，没实测过边界行为。

## 自写验证（已跑，36/36 全过、两次一致）

`66-syncthing/test_syncthing_verify.go` + `go.mod`：一个独立的 Go 程序，
用 `replace` 指回 `../syncthing`，共 **36 项检查**，分四组：

- **A. 设备 ID（9 项）**：空 ID 格式化为空串；集成测试固件里的三个真实设备
 ID（`test/util.go` 的 id1/id2/id3）解析往返；不同 ID 不相等；`Short()` 非
 零；`NewDeviceID` 同输入确定、异输入不同；非法 ID 报错。
- **B. 版本向量（11 项）**：空向量、`Update` 单调递增、并发判定、`Merge` 取
 最大值与并集、`DropOthers`、`Equal`、`VectorFromString` 往返。向量用
 `VectorFromString("01:5")` 这类精确值构造，避开 `Update` 的墙钟成分。
- **C. 分块哈希（9 项）**：空文件 1 个 0 字节块、哈希为 SHA-256("")；"hello
 world" 单块哈希与系统 `sha256sum` 独立算出的值一致；300 KiB 全 'A' 切成
 3 块（131072/131072/45056，偏移 0/131072/262144），三块哈希与独立算出的值
 一致；计数器累计 307200 字节；已取消的 context 返回错误；`BlockSizes` 为
 128 KiB–16 MiB 的 2 的幂。
- **D. 冲突裁决（7 项）**：mtime 新者赢、旧者输；mtime 相等时版本向量
 ConcurrentGreater 的一方赢；严格大于旧版本不算冲突；并发且基于不同旧内容
 算冲突；并发但基于同一旧内容不算冲突。

期望哈希值已用系统 `sha256sum` 对同样的测试数据独立算过（见程序注释）。

## 补跑实测（2026-12-12，统一批准后）

环境：Go 1.27.5（`~/.local/go/bin/go`），`GOCACHE/GOPATH/GOTMPDIR` 全放
`/home` 下，`GOMAXPROCS=2`，测试 `-p 1` 串行跑包。未弹审批卡。

- **构建**：`go build ./cmd/syncthing` 直接构建失败——`lib/api/auto` 的
 GUI 资源文件是生成物（`script/genassets.go`），克隆里没有，
 `auto.Assets` 未定义。加 `-tags noassets` 后构建通过（约 75 秒，
 产物 48 MB），`--version` 输出 `unknown-dev "Hafnium Hornet"
 (go1.27.5 linux-amd64)`。正式构建走 `go run build.go` 先生成资源，
 与分析一致；为不改克隆文件用了 noassets 标签，GUI 静态资源为空，
 不影响同步功能验证。
- **自写验证 36/36 全过、两次一致**。初版有两处自己的错，改后通过：
 `WinsConflict` 是指针方法、不能在临时值上调用；`VectorFromString`
 的设备短 ID 须是偶数长度十六进制（`"01:5"` 而非 `"1:5"`，实现里
 `hex.DecodeString` 后右对齐进 8 字节）。库行为与分析一致。
- **上游单元测试（范围验证，`-tags noassets -count=1`）**：
 `lib/protocol`、`lib/scanner`、`lib/discover`、`internal/db`
 （含 `internal/db/sqlite`）、`lib/model`（121 秒）、`lib/config`、
 `lib/versioner`、`lib/ignore` 全部通过。两个包有环境失败，非库 bug：
 - `lib/connections`：仅 `TestConnectionEstablishment/quic` 一个子测试
 失败，`write udp ... sendmsg: operation not permitted`——沙箱禁
 UDP，TCP 连接建立子测试通过。
 - `lib/fs`：`TestChownFile`（`lchown: operation not permitted`，
 沙箱 root 无 CAP_CHOWN 且家目录 setgid 使新文件 gid=65534）与
 `TestCopyRange/tmp/ioctl` 13 个子测试（`copy_file_range` ioctl
 在本文件系统上 EPERM）。其余 fs 测试通过。
 未跑全量 `go test ./...`，未跑 `test/` 的 integration 套件
 （双实例冒烟已覆盖其核心场景，见下）。
- **双实例真实同步冒烟 7/7 全过、两次一致**
 （`66-syncthing/test_syncthing_smoke.py`）：两个 `serve` 实例，
 静态 TCP 地址直连（127.0.0.1:22101/22102），关全局/本地发现、
 中继、NAT。验证：设备 ID 互异（63 字符）；A 建 `hello.txt` +
 `sub/big.bin`（1 MiB 随机）→ B 收到且 SHA-256 一致；B 修改 →
 A 收到；A 删除 → B 消失；停 B 后两端各改 `hello.txt`、重启 B →
 生成 `hello.sync-conflict-<日期>-<时间>-<B 短 ID>.txt`，两端文件
 清单与内容收敛，两个版本都保留——“不丢数据”第一目标实证。
- **踩坑（环境）**：首跑冒烟 S3/S4 超时。日志定位：沙箱的
 `http_proxy` 环境变量被 syncthing 的 dialer 读到，启动时先经代理
 查自动升级（upgrades.syncthing.net），代理连接 broken pipe 后
 卡了约 3.5 分钟才继续启动，之后连接与同步一切正常。清掉代理
 环境变量 + `STNOUPGRADE=1` + 配置 `autoUpgradeIntervalH=0` 后
 全程 24 秒跑完。教训：本沙箱里起任何会读代理变量的程序，
 先想想它会不会拿代理去连回环或做启动检查。
