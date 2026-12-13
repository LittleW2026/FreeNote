# #94 prometheus/prometheus（Go 监控系统）

- 版本：VERSION `3.17.0-rc.0`，克隆 HEAD `d1b193ef`（2026-12-11，`fix(deps): update react app (#19970)`），浅克隆 43 MB
- 协议：Apache-2.0；队列 Star 68,500；go.mod 要求 Go 1.26.10（本机 1.27.5 够）
- 规模（只读统计）：784 个 .go 文件、314 个 *_test.go；`tsdb/` 顶层约 63,695 行，`promql/`+`promql/parser/` 约 43,800 行
- **状态：已完成，计入（2026-12-12 补跑，11:09 统一批准 21 个都跑后按轻到重顺序第六个）。** 初版只做分析（克隆未过执行风险检查）；补跑时模块拉取约 9.4 分钟（代理慢），自写验证 12/12 全过两次一致，kill -9 后 WAL 重放 10/10 恢复，上游范围验证 chunkenc/labels/parser + promql 子集 + tsdb -short（255 秒）全过。进度 84/100 → 85/100。

## 这是什么 / 为什么这样设计

Prometheus 是 CNCF 的监控系统，核心主张写在 README 里：多维数据模型（指标名 + 标签键值对定义一条时间序列）、PromQL 查询语言、单机自治不依赖分布式存储、HTTP **拉模型**采集、服务发现、联邦。它刻意不做集群——水平扩展靠联邦分片和 remote_write 把数据送去 Thanos/Cortex/Mimir 这类下游，单机只把“采集—存储—查询—告警”闭环做扎实。这个取舍是它的意义所在：运维一个二进制就能监控，代价是长期存储与全局查询要外包。

业务逻辑是四条流水线在 `cmd/prometheus/main.go` 里装配：discovery 发现目标 → scrape 按间隔拉 `/metrics` → storage 落盘（本地 TSDB 与 remote 并行扇出）→ rules 周期求值 PromQL，告警经 notifier 发给 Alertmanager；web 层提供 UI 与 HTTP API。配置热重载靠一串 reloader 回调逐个 `ApplyConfig`，各组件自己决定如何吸收新配置。

## 工程实现（只读核实）

- **存储接口先行**：`storage/interface.go` 定义 `Appendable`/`Queryable`/`ChunkQueryable` 与一整套语义错误（`ErrOutOfOrderSample`、`ErrDuplicateSampleForTimestamp`、`ErrTooOldSample` 等）。本地 TSDB、remote_write、联邦都实现同一接口，`storage.NewFanout` 把写入同时扇给本地与远端。main.go 里 `fanoutStorage` 就是这么拼的。Appender V2 正在替换 V1（接口注释写明 ETA Q2 2026 移除 V1），`tsdb/example_test.go` 已用 `AppenderV2`。
- **TSDB 是 LSM 味的块存储**：`tsdb.Open(dir, logger, registerer, opts, stats)` 打开库；内存 Head 收新样本并写 WAL（`tsdb/wlog`，段文件、可压缩、崩溃后重放），攒满一个块时长（`DefaultBlockDuration` = 2 小时）切成不可变块落盘；`LeveledCompactor` 按指数增长的时间范围（`ExponentialBlockRanges(min, 3, 5)`）把小块合并成大块，保留期/容量上限在 compaction 时淘汰。乱序样本有独立的 OOO Head（`ooo_head.go`）在窗口内接纳，超窗报 `ErrTooOldSample`。
- **样本压缩**：`tsdb/chunkenc/xor.go` 是 Gorilla 式 XOR 编码——时间戳 delta-of-delta 变长编码，浮点值与前值 XOR 后只存有效位（复用 leading/trailing zeros，注释里写了 10-prefix 复用路径）。规则抓取间隔下时间戳几乎零成本，这是它能以约 1–2 字节/样本落盘的根源。原生直方图有独立 chunk 编码。
- **索引**：`tsdb/index` 用倒排 postings（标签键值 → 序列 ID 列表，delta+varint 编码，`postings.go`）+ 符号表（`symbol_directory.go`） intern 所有标签字符串。查询先用 matcher 求 postings 交集再读 chunk，所以标签基数爆炸是 Prometheus 的头号运维事故——每条新标签组合都是一条新序列、一个新索引条目。
- **PromQL**：`promql/parser` 是 goyacc 生成的解析器（`generated_parser.y`）+ 手写 lexer；`promql.Engine` 带超时、最大样本数、active query tracker、lookback delta（默认 5 分钟内取最近样本，超了算 stale）。向量选择器、范围向量、聚合、函数（rate 等）都在 engine/functions 里求值；`@` 修饰符、负 offset 是引擎开关。记录规则与告警规则共用同一引擎（rules.Manager 的 QueryFunc 就是 EngineQueryFunc）。
- **采集**：`scrape` 的 scrapeLoop 按间隔拉取，解析 exposition 格式（`model/textparse`），做 relabel、honor_labels、sample_limit 限流；目标消失或序列消失时写 StaleNaN 标记（`model/value` 里 `0x7ff0000000000002` 这个信号 NaN）让查询立即知道序列已死，而不是等 lookback 过期。服务发现插件一排目录（kubernetes、consul、ec2、gce、file、dns、http…），构建标签可裁剪。
- **告警**：`rules/alerting.go` 的 AlertingRule 有 pending→firing 状态机（`for` 持续时长防抖，`keep_firing_for` 防恢复抖动）；notifier 只负责把告警发给 Alertmanager，分组/抑制/路由不在本仓——又一个“只做一半”的刻意边界。
- **remote_write**：`storage/remote/queue_manager.go` 读 WAL 把样本分片（shard 数随吞吐 EWMA 自适应）推给远端，带背压与重试；这是它接长期存储的正道。Agent 模式（`tsdb/agent`）只采集+转发不落块，给边缘场景用。
- **仓库规矩**（AGENTS.md，只读获知）：Go API 不承诺稳定、仓库非库用途，但下游 Cortex/Thanos/Mimir 在用所以改导出 API 要克制；性能 PR 必须附 benchstat 原始输出与 commit 链接。只学思路，不提 PR/issue。

## 自写验证（2026-12-12 补跑实测）

`verify_main.go.txt` 拷为仓库内 `lab94/main.go` 跑（跑完已删，克隆还原干净）：**12/12 全过，两次一致**（初版估的“约 14 项”实际是 12 个 check）。覆盖：开库、AppenderV2 写 counter/gauge 三条序列各 10 样本、Commit、同时间戳异值被拒（报错原文 `duplicate sample for timestamp ...; overrides not allowed: existing 90, new value 9999`，语义错误确实是一等公民）、Querier+matcher 读回 10 样本末值 90、PromQL 即时查询三条（`sum by (code)` 得 200→90/500→9、gauge 直查 24.5、`count` 得 2）、WAL 段存在、关库重开数据完整。初版标的两个待核对点都成立：`NewInstantQuery` 传 nil QueryOpts 没问题，`*tsdb.DB` 可直接当 `storage.Queryable` 传。

补测 kill -9 WAL 重放（`verify_kill9.go.txt`）：writer 进程写 10 样本 Commit 后不关库挂起，外部 kill -9，再重开查——**10/10 样本全恢复、末值 90**，即 Commit 返回时 WAL 记录已落到文件（至少进了 OS 页缓存；机器断电级 fsync 语义未测）。首跑曾报 9/10，定位为自己 check 窗口用重算的 base 切掉了首样本，非 WAL 丢数据，窗口放宽后 10/10。

## 上游范围验证（2026-12-12 补跑实测，未跑全量）

环境：Go 1.27.5，`GOTMPDIR/GOCACHE/GOPATH/TMPDIR` 全放 /home，`GOMAXPROCS=2 GOFLAGS=-p=2`，跑测试前清代理变量；tsdb 一项另加 `GOMEMLIMIT=650MiB`（当时可用内存约 550MB）。

- `go test -count=1 ./tsdb/chunkenc/ ./model/labels/ ./promql/parser/`：三包全过（0.47s / 2.11s / 2.16s）。
- `go test -count=1 -run 'TestEngineEval|TestEvaluations' ./promql/`：全过（9.78s）。
- `go test -count=1 -short -timeout 25m ./tsdb/`：全过（255.4s）。compaction、Head 切块、OOO、WAL 重放等由这套上游测试覆盖，本次未独立构造小块时长场景复测。

## 诚实缺口

- 一切性能/压缩率数字（1–2 字节/样本等）是社区常识+源码结构推断，未实测。
- 未独立验证：compaction 实际合并（仅上游 tsdb -short 覆盖）、remote_write 分片、scrape 拉真实目标、告警状态机时序、原生直方图、OOO 窗口行为、WAL 的 fsync/断电语义。
- Web UI（React）未看；discovery 各插件只看了目录未读实现。
- 上游只跑了上述范围，314 个测试文件未全量跑。

## 补跑记录（2026-12-12）

按初版补跑清单执行，全部完成：模块拉取约 9.4 分钟（出口代理慢，低 CPU 等网络）；自写验证拷入 `lab94/` 跑通后删除，kill -9 补测程序同理（源码存 `verify_kill9.go.txt`）；上游范围三组全过（见上）。克隆 `git status` 干净，未改 go.mod，未弹审批卡。未做初版清单里“改小 MinBlockDuration 触发切块+compaction”的独立构造——tsdb -short 已覆盖该路径，记入诚实缺口。
