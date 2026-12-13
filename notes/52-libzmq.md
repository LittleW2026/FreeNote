# #52 zeromq/libzmq —— 已完成（2026-12-11）

- 仓库：https://github.com/zeromq/libzmq，master，commit `4649337`
- 版本：4.3.6（`ZMQ_VERSION_MAJOR/MINOR/PATCH`），Star 11,082，许可证 **MPL-2.0**
- 语言：C++98 核心 + 少量 C++11 片段；构建用 CMake（也支持 autotools）
- 规模：`src/` 约 122 个 `.cpp` 文件，源码 + 头文件约 5.1 万行；上游测试 152 个文件
- 自写验证：`52-libzmq/verify_libzmq.c`，**40 项，0 失败**
- 上游测试：`ctest` 共 140 个，**118 通过、16 跳过、6 失败（全是沙箱环境问题，见下）**
- 性能实测（本机共享 CPU）：inproc 1 KB 消息往返平均 **11.9 µs**，吞吐 **159 万 msg/s**（13,020 Mb/s）
- 构建：`cmake -S . -B ~/tmp-build/libzmq-build -DENABLE_DRAFTS=ON`，`cmake --build` 一次通过；构建目录在 `~/tmp-build/libzmq-build`（`/tmp` 只有 512 MB）

## 一句话

**ZeroMQ 不是“消息队列服务器”，而是把消息中间件做进库里的“无代理消息层”**——没有中央 broker，队列、路由、订阅、重连全在通信两端的进程内完成；一个 `zmq_socket` 不是 BSD socket，而是一个**按模式（pattern）行事的消息端点**：`zmq_send/recv` 传的是一帧帧的消息，不是字节流。

## 核心理解

### 1. 三层架构：模式状态机 → 无锁管道 → IO 线程 + 会话/引擎

```
用户线程                              IO 线程（epoll 循环）
┌──────────────────────┐   pipe_t    ┌─────────────────────────────────┐
│ socket_base_t        │◄──────────►│ session_base_t                  │
│  (xpub/xsub/req/     │  ypipe_t    │   ├─ zmtp_engine_t（ZMTP 握手+帧）│
│   rep/dealer/router/ │  (SPSC      │   └─ mechanism_t（NULL/PLAIN/   │
│   push/pull/...)     │   无锁队列) │      CURVE/GSSAPI + ZAP）       │
│  xsend/xrecv 虚函数   │             │ io_thread_t + poller_t (epoll) │
└──────────────────────┘             └─────────────────────────────────┘
        ▲                                       │
        │ ctx_t：建 socket、选 IO 线程、管 inproc 端点、发跨线程命令
        └───────────────────────────────────────┘
```

- **`ctx_t`（`src/ctx.hpp`）**：全局状态。建 socket（`create_socket`）、按亲和性选最闲的 IO 线程（`choose_io_thread`）、登记 inproc 端点（`register_endpoint`，connect 可以先于 bind，靠 `pending_connections` 挂起）、向各线程的 mailbox 发命令。**启动时不建 IO 线程**（`_starting` 延迟启动），第一个 socket 创建时才启动。
- **`socket_base_t`（`src/socket_base.cpp`，2,218 行）**：`create()` 按类型 `switch` 出 21 种子类（PAIR/PUB/SUB/REQ/REP/DEALER/ROUTER/PULL/PUSH/XPUB/XSUB/STREAM/SERVER/CLIENT/RADIO/DISH/GATHER/SCATTER/DGRAM/PEER/CHANNEL）。收发走虚函数 `xsend/xrecv`——**模式就是状态机**：REQ 在“等回包”时再 `send` 返回 `EFSM`（实测验证）；ROUTER 按 routing-id 信封收发；PUB 根本不收消息（`xrecv` 直接失败）。
- **`pipe_t` + `ypipe_t`（`src/ypipe.hpp`）**：线程间的消息通道。`ypipe_t<T, N>` 是**单生产者单消费者（SPSC）无锁队列**：写线程只动写指针，读线程只动读指针，靠 `atomic_ptr` 的 `_c`（已 flush 位置）交接；写是“先写数据、再推终结符、再移 flush 指针”，读是“读到 flush 指针为止”；`flush()` 返回 false 说明读线程在睡觉，调用方有义务唤醒它。`pipe_t` 在其上加高水位（HWM）和 conflate（只留最新一条）。
- **跨线程命令**：线程间不直接调对方函数，发 `command_t`（`src/command.hpp`：stop/plug/own/attach/bind/activate_read/activate_write/hiccup/pipe_term/pipe_hwm/term_req/term/term_ack/reap/inproc_connected/conn_failed…），经 `mailbox_t`（写端无锁队列 + signaler 唤醒）投递到目标线程的 mailbox，由目标线程在自己的事件循环里处理。**这是整个库并发正确性的根基**：每个对象只被自己所属的线程碰，跨线程的事一律走命令。
- **`io_thread_t`（`src/io_thread.hpp`）**：每个 IO 线程一个 `uv_loop`-式 epoll 循环（`poller_t`，Linux 上是 `epoll.cpp`），只干 IO；`session_base_t` 管一条连接的生命周期（建 pipe、接引擎、处理 ZAP 认证）；`zmtp_engine_t` 管线协议。

### 2. 模式即状态机：21 种 socket 的分工

| 模式 | 语义 | 内部实现 |
|---|---|---|
| PAIR | 1 对 1 双向 | 最简单，无分发逻辑 |
| PUB / SUB | 1 对多广播 + 主题过滤 | `pub_t : xpub_t`；订阅是命令帧，XPUB 用 **mtrie 前缀树**（`generic_mtrie.hpp`）按前缀匹配订阅者 |
| REQ / REP | 严格请求-回包 | `req_t : dealer_t` + 严格 FSM；REQ 发送时在帧首插**空分隔帧**，接收时跳过错配的旧回包 |
| DEALER / ROUTER | 异步通用收发 | DEALER = `lb`（轮询发）+ `fq`（公平收）；ROUTER 按 routing-id 信封选路，`ZMQ_ROUTER_MANDATORY` 时未知对端返回 `EHOSTUNREACH` |
| PUSH / PULL | 流水线分发 | PUSH 用 `lb_t` 轮询，PULL 用 `fq_t` 公平取；这就是“负载均衡” |
| XPUB / XSUB | 可编程的 PUB/SUB | 把订阅事件暴露给应用，可搭代理 |
| STREAM | 裸 TCP | 直接读写 TCP 字节流，带 routing-id |
| SERVER / CLIENT（draft） | 面向服务的请求-回包 | SERVER 按 routing-id 回信，CLIENT 不用先 REQ 的严格交替 |
| RADIO / DISH（draft） | 组播 | `zmq_join/leave(group)`，消息带 group，DISH 只收加入的组；支持 `udp://` 组播传输 |
| GATHER / SCATTER、DGRAM、PEER、CHANNEL（draft） | 实验模式 | GATHER/SCATTER 是无订阅的广播/收集；DGRAM 是 UDP 数据报；PEER/CHANNEL 是点对点新语义 |

三个分发原语（`src/dist.cpp` / `fq.cpp` / `lb.cpp`）：

- **`dist_t`**：发给“匹配的”所有 pipe（PUB 的广播 + 订阅匹配就是它，`send_to_matching`）；pipe 满了变 inactive，`activated()` 恢复。
- **`fq_t`**（fair-queue）：轮询着从各 pipe 收，谁有消息就取谁的，保证没有 pipe 被饿死。
- **`lb_t`**（load-balancer）：轮询着往各 pipe 发，分散负载；pipe 满了跳过，`sendpipe` 可指定固定 pipe（REQ 记 `_reply_pipe` 就是靠它把回包路由回原路）。

### 3. ZMTP 3.x：握手先谈版本和安全，再传帧

`src/zmtp_engine.cpp`（563 行）：

- **Greeting（64 字节）**：`0xff` + 7 字节 `0x00` 签名 + 大版本号 `3` + 小版本号 + 机制名（20 字节，`NULL`/`PLAIN`/`CURVE`/`GSSAPI`）+ 32 字节保留。先收满 10 字节签名判断对方是不是 ZMTP：首字节不是 `0xff` 就是无版本协议（ZMTP/1.0），直接走 `handshake_v1_0_unversioned`。
- **版本协商**：按对方的 revision/minor 选 `handshake_v1_0 / v2_0 / v3_0 / v3_1`；3.1 之后是 READY 命令交换元数据（Socket-Type、Identity 等），3.0 用的是握手时直接发元数据。
- **帧格式**：flags（`MORE` 更帧 + `COMMAND` 命令帧）+ 长度（1 或 8 字节）+ 体；命令帧里是 `SUBSCRIBE` / `CANCEL` / `PING` / `PONG` / `READY` / `ERROR` 等。心跳是 `PING/PONG` 命令帧（`ZMQ_HEARTBEAT_IVL/TIMEOUT/TTL` 控制，实测 setsockopt 往返正常）。
- **安全机制**（`src/mechanism*.cpp`）：`NULL`（无认证）、`PLAIN`（用户名/密码明文，走 ZAP 认证）、`CURVE`（基于 libsodium 的 Curve25519 加密 + 认证）、`GSSAPI`（Kerberos）。认证统一走 **ZAP**（ZeroMQ Authentication Protocol）：引擎向 `inproc://zeromq.zap.01` 的 REP socket 发认证请求，应用自己决定放行与否——**认证逻辑不在库里，在应用的 ZAP 处理器里**。本次构建 CURVE 默认 OFF（需 libsodium，未装），PLAIN/GSSAPI 代码在但未实测。
- **传输**：tcp、ipc、inproc、ws/wss（WebSocket）、udp（仅 RADIO/DISH/DGRAM）、vsock、tipc、pgm/norm（组播，需额外依赖）。inproc 不走 socket，直接在内存里接 pipe。

### 4. 消息模型：64 字节的 msg_t，小消息内联、大的引用计数

`src/msg.hpp`：

- `msg_t` 固定 **64 字节**。类型有 VSM（小消息内联）、LMSG（堆上分配）、ZCMsg（用户提供的零拷贝 buffer + free 回调）、Delimiter（信封分隔帧）、Join/Leave（组播）、CMSG（命令帧）。
- **VSM 上限 33 字节**：`max_vsm_size = 64 - (sizeof(metadata_t*) + 3 + 16 + sizeof(uint32_t))`，64 位下是 33。小于等于 33 字节的消息直接存在 `msg_t` 自己里，**零 malloc**；大的走 `content_t` + 原子引用计数，`copy()` 只加引用计数不拷数据（PUB 发给 100 个订阅者只拷引用计数，不拷 100 份数据）。
- 多帧消息：每帧一个 `msg_t`，`MORE` 标志位串联；`ZMQ_RCVMORE` 查是否还有后续帧（实测验证）。
- 零拷贝发送：`zmq_msg_init_data` + free 回调，库用完调回调（实测：回调恰好被调 1 次）。

### 5. 背压与丢消息：HWM 是两端之和，满了就 EAGAIN

- `ZMQ_SNDHWM` / `ZMQ_RCVHWM` 默认都是 1000。**inproc 管道的实际容量是两端 HWM 之和**（发送方 SNDHWM + 接收方 RCVHWM）。
- 满了以后：`ZMQ_DONTWAIT` 的发送返回 `EAGAIN`（实测：SNDHWM=2 + RCVHWM=2 时第 5 条就 EAGAIN）；阻塞发送会一直等到有空位；**PUB 对慢订阅者默认直接丢消息**（不阻塞发布者），`ZMQ_XPUB_NODROP` 可改成阻塞。
- 这就是 ZeroMQ 的取舍：**它保证不了消息不丢，也不做持久化**。崩了、满了、订阅者慢了，消息就没了。想要持久化、exactly-once，得在应用层做（或换 RabbitMQ/Kafka）。

### 6. 无代理 vs broker：队列在两端，代理只是可选项

- 没有中央 broker：PUSH 的队列在发送方进程的 out-pipe，PULL 的队列在接收方进程的 in-pipe；**两端各有一半队列**。进程挂了，它内存里的消息就丢了。
- `zmq_proxy`（`src/zmq.cpp:1734`，另有可 steer 的 `zmq_proxy_steerable`）只是把 XSUB 和 XPUB 接起来做转发：前端收发布者的消息，后端发给订阅者，订阅事件反向透传。**它是个普通函数，不是服务**，跑在调用者的线程里（实测：`zmq_proxy` 阻塞当前线程，须另起线程；关闭时须先 `zmq_ctx_shutdown` 再 join 再 `zmq_ctx_term`，否则 proxy 线程占着 socket、ctx_term 等 socket 关，死锁）。
- 关键细节：**代理的后端必须是 XPUB，不能是 PUB**——PUB 不转发订阅事件，发布者收不到订阅，前端收到的消息会被后端默默丢掉（自写验证里踩过这个坑，见下）。

### 7. 与传统 socket 的对照

|  | BSD socket | ZeroMQ socket |
|---|---|---|
| 传什么 | 字节流，需自己定帧 | 消息帧（多帧 + MORE），库定帧 |
| 拓扑 | 1 对 1 | 1 对多、多对多，按模式自动分发 |
| 连接 | connect 失败就报错 | connect 失败自动后台重连（指数退避） |
| 阻塞 | 满了就阻塞/报错 | HWM 背压 + 可配丢弃策略 |
| 角色 | 客户端/服务器固定 | bind/connect 只是“谁先等谁先连”，语义由模式定 |
| 线程 | 一个 fd 一个线程读 | 一个 socket 只能被一个线程用（`ZMQ_THREAD_SAFE` 的 socket 除外），多线程靠多 socket + inproc 转发 |

## 测试结果

### 自写验证：40/40 全过（`52-libzmq/verify_libzmq.c`）

构建：`gcc -std=gnu99 -DZMQ_BUILD_DRAFT_API=1 -I../libzmq/include verify_libzmq.c -L~/tmp-build/libzmq-build/lib -lzmq -lpthread`（注意：`zmq_poller_*` 和 draft API 在 4.3.6 的头文件里被 `#ifdef ZMQ_BUILD_DRAFT_API` 包着，不加这个宏编译不过；`usleep` 要 gnu99 而不是严格 c99）。

| 组 | 内容 | 结果 |
|---|---|---|
| 上下文 | 默认 `ZMQ_IO_THREADS=1`、`ZMQ_MAX_SOCKETS=1023`、版本 4.3.x | 通过 |
| REQ/REP（tcp） | 一问一答；REQ 严格 FSM：回包前再发返回 `EFSM` | 通过 |
| PUB/SUB（tcp） | 主题过滤（只收 `news`，`sports` 被丢）、取消订阅后收不到 | 通过 |
| PUSH/PULL（inproc） | 4 条消息轮询分给 2 个 PULL，各 2 条 | 通过 |
| DEALER/ROUTER（tcp） | ROUTER 看到 `[routing-id][payload]` 两帧；回包按 routing-id 原路返回；`ROUTER_MANDATORY` + 未知对端 → `EHOSTUNREACH` | 通过 |
| PAIR（inproc） | 多帧消息 + `RCVMORE`（首帧 1、尾帧 0） | 通过 |
| zmq_proxy | PUB → XSUB/XPUB 代理 → SUB，全程转发 | 通过 |
| HWM 背压 | SNDHWM=2 + RCVHWM=2，inproc 第 5 条发送 `EAGAIN` | 通过 |
| zmq_poller（draft） | POLLIN 触发；超时返回 -1/`EAGAIN` | 通过 |
| 零拷贝 | `zmq_msg_init_data` + free 回调，内容无损，回调恰好调 1 次 | 通过 |
| 心跳 | `ZMQ_HEARTBEAT_IVL/TIMEOUT/TTL` setsockopt/getsockopt 往返 | 通过 |
| 监控 | `zmq_socket_monitor` 收到 `ZMQ_EVENT_LISTENING` | 通过 |
| CLIENT/SERVER（draft） | SERVER 按 routing-id 回信，CLIENT 收到；routing-id 非 0 | 通过 |
| RADIO/DISH（draft，tcp） | `zmq_join("weather")`，组消息到达且 group 正确 | 通过 |

### 上游测试：140 个，118 通过、16 跳过、6 失败（全是沙箱环境问题）

`cmake --build` 后 `ctest -j4`（每测试 10 秒超时）：

- **16 跳过**：7 个 fuzzer 测试（需 libFuzzer 基础设施）、7 个 TIPC 测试（本机无 TIPC）、2 个 ws fuzzer。
- **6 失败，逐个定位，全是环境问题**：
  - `test_zmq_poll_fd`、`test_zmq_ppoll_fd`：测试里 `sendto()` 返回 `EPERM (Operation not permitted)`——**沙箱禁了 UDP 发送**，与库无关（#15 mongoose 遇到过同类 UDP EPERM）。
  - `test_radio_dish`、`test_dgram`：两个测试都用 `udp://` 传输（radio_dish 含 UDP 组播），UDP 发不出去，接收端永远等不到包，挂到 ctest 10 秒超时。RADIO/DISH 本身没问题——自写验证里同一模式走 tcp 全过。
  - `test_stream_disconnect`、`test_unbind_wildcard`：两个测试都先 `bind tcp://0.0.0.0:*`（或 `tcp://*:*`），再拿 `ZMQ_LAST_ENDPOINT`（如 `tcp://0.0.0.0:42327`）去连。探针实测：bind 成功、connect 返回 0、send 返回字节数，但对端 `recv` 永远收不到——**沙箱里连 0.0.0.0 这个目的地址根本到不了本机监听端口**，连接静默不成。自写验证里凡是写死 `127.0.0.1` 的全部通过，佐证是环境问题。

### 性能实测（`perf/`，本机共享 CPU）

- `inproc_lat 1024 20000`：1 KB 消息往返平均 **11.864 µs**
- `inproc_thr 1024 200000`：平均 **1,589,307 msg/s**（13,019.603 Mb/s）

### 自写验证纠出的 4 个认知错误（全是测试本身写错，库是对的）

1. **`zmq_send` 成功返回的是字节数，不是 0**。一开始写成 `== 0` 判断成功，HWM 测试第一条就“失败”——其实消息已入队（排干验证收到 1 条）。
2. **`zmq_poller_wait` 成功返回 0，不是事件数**。源码原话（`src/zmq.cpp:1584`）：`// wait_all returns number of events, but we return 0 for any success`。超时返回 -1/`EAGAIN`。这和 `zmq_poll`（返回事件数）的约定正好相反，最容易踩。
3. **DEALER 不加空分隔帧，只有 REQ 加**。一开始按 REQ 的三帧 `[id][empty][body]` 去断言 ROUTER 收到的帧，错了；DEALER 发什么 ROUTER 就收到什么，只有 `[id][body]` 两帧。
4. **代理后端必须是 XPUB，不能是 PUB**。写成 PUB 后订阅事件透传不过去，发布者不知道有人订阅，消息被静默丢掉——失败时没有任何报错，是最阴的坑。
5. **`zmq_ctx_term` 和 `zmq_proxy` 会死锁**：proxy 线程占着 XSUB/XPUB 不放，`zmq_ctx_term` 要等所有 socket 关闭才返回。正确顺序是先 `zmq_ctx_shutdown`（打断阻塞调用）→ join 代理线程 → 再 `zmq_ctx_term`。

## 业务逻辑与意义

- **ZeroMQ 解决的问题**：分布式系统里进程间传消息，本来要自己处理“建连、重连、排队、路由、订阅、背压、协议版本、安全认证”一整套。ZeroMQ 把这些做成一个库：应用只选模式（PUB/SUB、REQ/REP、PUSH/PULL…）、调 `bind/connect/send/recv`，剩下的全是库的事。没有 broker 意味着**没有单点、没有额外部署、延迟低**（inproc 往返 12 微秒量级）。
- **为什么这样设计**：把“模式”做进 socket 类型里，是因为消息模式是通信双方的契约——一旦选了 REQ/REP，乱序、错配、重发这些错误在库层面就被状态机挡住了（`EFSM`），而不是留给应用去猜。把队列放在两端而不是中央，是为了去掉 broker 这个单点和运维成本，代价是**不保证持久化**。
- **地位**：ZeroMQ 是“消息模式”这个概念的普及者，后来的 nanomsg / NNG、以及很多语言的消息库（包括 #53 grpc 要解决的 RPC 问题里的传输层思路）都受它影响；它的 ZMTP 协议和 ZAP 认证也成了事实标准。MPL-2.0 许可证对商用友好。
- **对自研下载器的启示**：下载器里“任务分发 + 进度回传 + 多源并行”正好是 PUSH/PULL + PUB/SUB 的形状；更重要的是它的**分层思想**——模式状态机、SPSC 无锁队列、IO 线程、协议引擎四层各干各的，跨线程一律走命令不直接碰对方对象，这套并发模型可以直接抄。

## 记录位置

- 实验记录：本文件 `github-lab/52-libzmq/README.md`
- 自写验证：`github-lab/52-libzmq/verify_libzmq.c`（40/40）+ 编译产物 `verify_libzmq`（未进仓库目录的构建在 `~/tmp-build/libzmq-build`）
- 隔离调试：`github-lab/52-libzmq/dbg_isolate.c`（proxy/HWM/poller 三组隔离复现）、`dbg_wildcard.c`（0.0.0.0 连接探针）
- 克隆：`github-lab/libzmq/`（`--depth 1`，commit `4649337`）
- 构建目录：`~/tmp-build/libzmq-build/`（lib + bin + tests）

## 诚实缺口

- CURVE 加密未测：默认构建 `ENABLE_CURVE=OFF`（需 libsodium，本机未装）；PLAIN/GSSAPI/ZAP 只读了机制代码，未实测认证流程。
- 没跑 `perf/remote_lat`（需两进程/两机）和 `proxy_thr`；没测 `ws://`/`wss://` 传输、没测 TIPC/PGM/NORM（本机无此环境）。
- 上游 6 个失败未在本机外复核——定位为环境问题（UDP EPERM、0.0.0.0 连不通）有探针实测支撑，但没换一台机器验证。
- `xpub.cpp` 的 mtrie 订阅树、`zmtp_engine.cpp` 的 v1/v2 握手分支、`router.cpp` 的 handover/anonymous 细节只读了关键路径，未逐行读完。
