# 97 nats-io/nats-server（Go 消息系统）

- 版本：2.16.0-dev，main 快照 commit `01e4ab5`（2026-12-11），Apache-2.0，Star 21,413（队列核实值）。
- 规模：258 个 Go 文件约 51 万行（含测试）；`server` 包非测试代码约 14.7 万行、测试 4,154 个。单二进制、依赖极少（go.mod 直接依赖 11 个，多为 nats-io 自家 jwt/nkeys/nuid 与 klauspost/compress），CNCF 项目。
- 构建：`go build` 46 秒通过（Go 1.27.5，GOMAXPROCS=2/GOFLAGS=-p=2），`nats-server --version` 输出 v2.16.0-dev。

## 它是什么 / 意义

NATS 是“连接组织”而非传统消息队列：核心层只做一件事——按 subject（点分层级主题，如 `orders.new`）把消息从发布者扇出给订阅者，**at-most-once、无持久化、无确认**（官方 AGENTS.md 原话 "at-most-once opportunistic delivery"）。可靠性不进核心，而是叠加层 JetStream（持久化流 + at-least-once）。这与 Kafka（日志为中心、强持久）/RabbitMQ（队列为中心、路由复杂）是三种取向：NATS 赌的是“大多数服务间通信要的是低延迟的寻址与扇出，丢一条可以由上层重试/状态同步兜底；真需要不丢的那部分，单独上 JetStream”。同一二进制还内嵌 MQTT、WebSocket、leaf node、gateway、账户体系与监控端点，定位是边缘到云的统一通信底座（树莓派也能跑）。

## 工程实现（读源码确认）

- **线协议极简且文本化**：`CONNECT/SUB/UNSUB/PUB/HPUB/MSG/HMSG/PING/PONG/+OK/-ERR`，控制行 + 定长 payload。`server/parser.go` 是手写字节级状态机（OP_C→OP_CO→…→CONNECT_ARG、MSG_PAYLOAD/MSG_END_R/N），零反射、预分配 args 数组防逃逸——性能敏感路径全部手写，这是它快的原因之一。
- **订阅索引 sublist**（`server/sublist.go`）：subject 按 token 建多层 trie，每层 `level{nodes map, pwc(*), fwc(>)}`，节点挂普通订阅集与队列组订阅集；前端加 1024 条结果缓存（sweep 到 256）+ genid 失效。`Match` 一次返回 psubs 与 qsubs（队列组按组分桶，投递时组内选一，实现负载均衡的恰好一次）。通配符语义：`*` 匹配单个 token，`>` 匹配其余全部且只能在末尾。
- **连接模型**：每连接 readLoop（解析+分发）+ writeLoop（合并写出、慢消费者检测 SlowConsumerPendingBytes/WriteDeadline）。`processInboundClientMsg` 做权限检查（pub allow/deny、保留 subject 如 `_GR_`/`$JS` 保护）后查 account 的 sublist 扇出；内联展开而非抽函数，注释明说抽函数有可测性能损失——典型的性能优先取舍。
- **账户与安全**：Account 是隔离边界（各自 sublist、JetStream 配额），支持 imports/exports 跨账户服务导入、subject mapping、用户/令牌/nkey/JWT（去中心化鉴权，operator/account/user 三级签名链）、auth callout。权限可细到 subject 级 allow/deny（含队列限定符）。
- **拓扑三件套**：route（集群内全互联、订阅兴趣传播 gossip）、gateway（集群间、只传有兴趣的流量）、leaf node（边缘节点挂到 hub、本地订阅本地投递）。三者解决不同尺度的扩展问题，共用同一套 subject/兴趣模型。
- **JetStream**：`stream.go`（约 9.9k 行）+ `consumer.go`（7.5k）+ `jetstream_api.go`（6k）+ `jetstream_cluster.go`（15k）+ 自研 Raft（`raft.go` 6.7k，NRG 组）。Stream 是带保留策略（limits/interest/workqueue）、去重窗口（Nats-Msg-Id）、镜像/源（mirror/source）的 append-only 日志；Consumer 是独立游标（deliver/ack 策略、ack_wait 重投、max_deliver、流控），push 与 pull 两种。存储抽象 `StreamStore/ConsumerStore` 接口，两种实现：`filestore.go`（15k 行，分块文件+索引+压缩+加密）与 `memstore.go`。API 本身就是普通 NATS 消息（`$JS.API.STREAM.CREATE.<name>` 等），管理面与数据面同协议——这是很 NATS 的设计：不需要额外 RPC 框架。
- **周边**：MQTT 桥（mqtt.go 6.9k，含 QoS/retain 映射）、WebSocket、监控 HTTP（/varz /connz /jsz /healthz，monitor.go 4.5k）、配置热重载（reload.go）、lame duck 优雅下线。AGENTS.md 明确：不许破线协议与磁盘格式、强烈抵制新依赖与新锁（锁顺序写进 locksordering.txt）——长期演进的纪律写在仓库里。

## 为什么这样做

核心层放弃持久化与确认，换来的是：无状态转发（重启不丢“状态”因为没状态）、极低延迟、协议简单到任何语言几百行能写客户端（40+ 语言实现）。请求/应答、队列组、通配符订阅这三样原语组合出 RPC、负载均衡、事件扇出，不需要队列/交换机/绑定等概念。JetStream 把“不丢”做成显式 opt-in 的流，代价（磁盘、Raft、ack 管理）只由需要的人付。账户+JWT 让多租户与边缘部署成为一等公民。

## 实测（自写验证 `test_nats_verify.py`，裸 TCP 协议、不用客户端库）

**36/36 全过，两次运行一致**：INFO（版本/max_payload 1MiB/jetstream 标志）、verbose +OK、PING/PONG、`*` 与 `>` 通配符匹配边界、core at-most-once（无订阅时发布即丢、后订阅不重放）、队列组 10 条恰好各投递一次、请求/应答 inbox、UNSUB max=2 自动退订、HPUB→HMSG 头透传、JetStream 建流/发布 ack seq 1..3/Nats-Msg-Id 去重（duplicate=true 同 seq）、pull consumer 批量拉取/$JS.ACK 回复主题/未 ack 超 ack_wait 重投/空拉取返回 408 状态头、stream info 计数、监控 /healthz /varz /jsz、**重启后数据与 consumer ack_floor 持久化**、双节点 route 跨服务器转发、user/pass 鉴权拒绝与接受。

踩到的协议细节（都是我的测试先写错、不是库的 bug）：CONNECT 必须声明 `"headers": true` 才能发 HPUB，否则服务器直接断连接；服务器会主动发 PING 保活，客户端必须回 PONG；空 pull 的状态在 HMSG 头首行 `NATS/1.0 408 Request Timeout` 而非 `Status:` 头。

## 上游测试（范围验证）

- `go test ./server/ -run 'TestSublist|TestClientPubWithQueueSub$|TestJetStreamAddStream$|TestJetStreamPubAck$|TestJetStreamBasicAckPublish$|TestMonitorVarzAlgorithms$|TestRoutesToEachOther$'`：**72 个顶层 + 25 个子测试全过，0 失败**（首次含编译约 97 秒，缓存后 0.4 秒）。
- 追加 `TestJetStreamConsumerCreate`、`TestMemStoreBasics/Purge`、`TestFileStoreBasics`：4/4 全过。
- `go test ./logger/`：全过。
- 全量 4,154 个 server 测试按仓库 AGENTS.md 说明耗时极长，未跑（范围验证口径）。

## 诚实缺口

- 未测：JetStream 集群 Raft 复制与故障转移（需 3 节点+杀节点）、gateway/leaf node、MQTT/WebSocket 桥、JWT 去中心化鉴权、TLS、慢消费者断开、配置热重载、镜像/源流、KV/Object Store（JetStream 上层抽象）。
- 沙箱禁 UDP 与本项目关系不大（NATS 核心是 TCP；syslog 远程日志走 UDP，未测）。
- 性能未做基准（只确认协议与语义正确性）。
