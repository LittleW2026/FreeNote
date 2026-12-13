# GitHub 实战 #53：grpc/grpc（2026-12-11）

> 多语言 RPC 框架。版本 **1.87.0-dev**（`include/grpcpp/version_info.h`：`GRPC_CPP_VERSION_STRING "1.87.0-dev"`），commit `e8c218d`，Apache-2.0，Star 45,499（队列核查时）。

## 这个项目是干什么的

gRPC 是一套“把远程调用写得像本地函数调用”的框架：开发者先用 `.proto` 写服务定义（方法 + 消息结构，IDL 与语言无关），protoc + 各语言插件生成客户端 stub 和服务端骨架；运行时一次调用就是一条 HTTP/2 双向流，消息是 5 字节头（1 字节压缩标志 + 4 字节大端长度）+ protobuf 序列化体，状态和尾元数据走 HTTP/2 trailers。

一句话定位：**gRPC 不是又一个 HTTP 库，它是“IDL + 代码生成 + HTTP/2 传输 + 负载均衡/重试/安全”一整套 RPC 运行时**。这个仓库是多语言单仓：C core（`src/core`）是所有语言共用的底座，C++（`src/cpp`）是其中一层，另外还有 C#、Python、Ruby、PHP、Objective-C、Node 等语言目录；各语言共享同一份协议（`doc/PROTOCOL-HTTP2.md`）和同一套核心。

## 核心架构（读代码后的理解）

### 1. 分层：Core 是底座，语言层是薄壳

```
.proto 定义 ──protoc + grpc_cpp_plugin──▶ 生成的 stub / Service 骨架
 C++ API 层 (src/cpp, include/grpcpp) ← 开发者直接用的面
 C Core (src/core) ← 所有语言共用
 EventEngine / iomgr (epoll 等) ← 事件循环 + socket
 传输 (chttp2 / inproc / chaotic_good) ← HTTP/2 帧编解码
 第三方 (abseil / protobuf / boringssl / c-ares / re2 / zlib)
```

关键约束（`AGENTS.md` 明说）：`:grpc` 目标**不许直接或间接依赖 C++ protobuf 库**——Core 只处理字节（Slice），序列化是语言层的事；Python 实现甚至不能依赖 protobuf 库，所以共享库只暴露 C 风格 API。这就是 Core 能被十几种语言共用的原因。

### 2. Channel 是一条“过滤器栈”，不是一根 socket

- `ChannelStackBuilder`（`src/core/lib/channel/channel_stack_builder.h`）攒一串 `FilterAndConfig`，`Build()` 拼成一条 channel stack；`ChannelInit`（`src/core/lib/surface/channel_init.h`）按阶段（stage）让插件往栈里插 filter，版本分 V2/V3。
- 调用从栈顶一路穿过各 filter（认证、重试、负载均衡、压缩、消息大小限制、channel idle……`src/core/ext/filters/`），最底层是 transport filter（chttp2），再往下是 socket。
- 客户端还有一层 `client_channel`（`src/core/client_channel/`）：`client_channel_filter` + resolver（DNS，`src/core/resolver/dns`，经 c-ares）+ LB 策略（`src/core/load_balancing/`：pick_first、round_robin、ring_hash、weighted_round_robin、grpclb、xds……）。**Channel 不等于连接**：一个 Channel 背后是“解析地址 → LB 选后端 → 建/复用 HTTP/2 连接”的整套状态机，`Channel::GetState()` 暴露的就是这套状态（IDLE / CONNECTING / READY / TRANSIENT_FAILURE / SHUTDOWN）。

### 3. CompletionQueue：异步的统一货币

C++ 层所有异步操作都归约到 `CompletionQueue`（`include/grpcpp/completion_queue.h`）：发起调用时传一个 `tag`，完成时 `Next()` / `AsyncNext()` 取回 `(tag, ok)`。同步调用只是“在私有 CQ 上 Pluck 等结果”的语法糖；服务端异步模型（`Server::Start(cqs, num_cqs)`，`server_cc.cc`）同样是“向 CQ 要下一个事件”。**一种事件循环，两种口味**：这就是为什么 gRPC 的异步 API 看起来比回调式简单——它把并发交给了“谁在消费 CQ”这个单一问题，线程模型由使用者决定（一个线程跑一个 CQ，或多个线程共享）。

### 4. Slice：Core 的字节货币

`grpc_core::Slice`（`src/core/lib/slice/slice.h`）是对 `grpc_slice` 的薄包装：三种形态——`Slice`（不可变、可能引用计数）、`StaticSlice`（静态数据、不引用计数、复制快）、`MutableSlice`（保证独占、可改）。引用计数用“指针值 > 1 当作 refcount 指针”的小把戏（`CSliceRef`/`CSliceUnref` 里 `reinterpret_cast<uintptr_t>(slice.refcount) > 1` 才 Ref/Unref）。**零拷贝是设计目标**：消息从 socket 读进来是 Slice 链，HPACK 解码、帧重组、protobuf 解析都尽量不复制。

### 5. HTTP/2 传输：协议就是状态机

`src/core/ext/transport/chttp2/` 是核心传输实现，`doc/PROTOCOL-HTTP2.md` 是它的 spec：

- 一次调用 = 一条 HTTP/2 流。请求头：`:method POST`、`:path /Service/Method`、`:authority`、`te: trailers`、`content-type: application/grpc`、`grpc-timeout` 等；消息体是 Length-Prefixed-Message（压缩标志 + 长度 + protobuf 体），由 DATA 帧承载，END_STREAM 标志表示流结束。
- 响应：初始元数据（HEADERS）→ 若干 DATA 帧 → 状态走 trailers（`grpc-status` + `grpc-message`）。HTTP 状态码永远是 200——真正的错误在 trailers 里，**所以“HTTP 200 不代表成功”是 gRPC 的基本常识**。
- HPACK 头压缩（`hpack_encoder` / `hpack_parser`）、流控（HTTP/2 的窗口流控，`flow_control.cc`）、PING/GOAWAY（连接保活与优雅下线）都在这一层。
- 除 chttp2 外还有 `inproc`（进程内直连，无 socket，用于测试和同进程调用）和 `chaotic_good`（新一代传输）。

### 6. ChannelArgs：不可变的配置表

`ChannelArgs`（`src/core/lib/channel/channel_args.h`）是键值配置表，**刻意设计成不可变**（注释原话：immutable to avoid the need for locking）。所有调优点（超时、消息大小上限、LB 策略名、压缩算法、EventEngine 选择……）都以 ChannelArgs 的形式从应用层一路传到 filter 和 transport。`ServerBuilder::AddChannelArgument` 是 C++ 侧入口。

### 7. Promise 运行时：Core 内部的新底座

`src/core/lib/promise/`（Activity、Pipe、Latch、Mutex、Join、Loop……）是 Core 内部的异步原语：把原来基于 `grpc_closure` 回调链的逻辑改写成 promise 组合子。配套还有 `src/core/call/`（call filters / interception chain）和 `src/core/lib/event_engine/`（可插拔事件引擎，逐步取代老 iomgr；DNS 解析走 c-ares）。**看代码的感觉是：Core 正在从“回调 + 闭包”向“promise + filter 链”迁移**，但两代机制目前共存。

### 8. 安全与可观测性是插件，不是事后补丁

- 安全：`src/core/lib/security/` + BoringSSL（`third_party/boringssl-with-bazel`，内嵌不走系统 OpenSSL）做 TLS；凭证（credentials）是 ChannelArgs 里的一等公民，支持 mTLS、JWT、ALTS 等；`src/core/ext/filters/auth/`、`rbac/` 做鉴权。
- 可观测性：channelz（`src/core/channelz/`，Channel 的内省服务）、 census / OpenTelemetry（`third_party/opentelemetry*`）、xDS（`src/core/xds/` + `third_party/xds`，控制面下发配置，支撑服务网格）。
- 代码生成：`src/compiler/` 是各语言插件（C++ 插件 `grpc_cpp_plugin`），protoc 负责消息，插件负责 stub。
- 重试是 filter，不是客户端 if：`RetryFilter`（`src/core/client_channel/retry_filter.h`）按 service config 的重试策略做透明重试，默认每 RPC 缓冲 256 KiB 用于重放请求体，退避抖动 0.2，另有 `RetryThrottler` 做全局节流防止重试风暴。**重试的前提是“请求可重放”**：流式调用、已发出的非幂等写入默认不重试，这个取舍写在策略里而不是代码里。

## 与之前项目的对照

- **vs #52 libzmq**：都是“消息 + 模式”，但方向相反。ZeroMQ 是 brokerless、自己定义 wire 协议和模式（PUB/SUB、REQ/REP……）；gRPC 是“IDL 优先 + 借 HTTP/2 的轮子”，互通性（多语言、过代理、过 LB）和工程化（代码生成、重试、LB、xDS）是它的护城河，代价是体量和依赖（abseil + protobuf + boringssl 全家桶）。
- **vs #16 curl**：curl 是“把一次传输做对”的客户端库；gRPC 是“把一次调用做对”的运行时。curl 的 easy/multi 状态机 vs gRPC 的 filter 栈 + CQ，抽象层级差了一整层。
- **vs #35 aiohttp**：aiohttp 的连接池（host/port/TLS/proxy 三本账）和 gRPC 的 client_channel（resolver + LB + 连接复用）是同一类问题在不同生态的解法；gRPC 多了 IDL 和跨语言这一维。
- **vs #46 tokio**：tokio 是语言运行时缺的那一半（调度器 + epoll 驱动）；gRPC 的 EventEngine 是应用框架缺的那一半（事件循环 + DNS + 定时器 + 线程池），思路同源，粒度不同。

## 自研项目的启示

- **filter 栈是值得偷的设计**：一个“调用穿过一串可插拔 filter”的模型，比“到处写 if”干净得多；自研下载器里“请求 → 重试 → 限速 → 落盘”这条链完全可以照这个样子搭。
- **Slice 的教训**：字节货币要早定。下载器里分片、校验、落盘之间传 `std::string` 到处复制，是前期最容易埋的性能坑；引用计数 + 零拷贝视图值得一开始就定下来。
- **别学它的体量**：gRPC 的能力来自“什么都做”，代价是 1.1 GB 检出（含第三方）、588 个测试目标、CMake 配置 40 秒。下载器要的是“只做下载、做到极致”，反着学。

## 验证状态

构建目录 `~/tmp-build/grpc-build`（/tmp 只有 512 MB，构建放 /home 下）。
CMake 配置：Release，`-DgRPC_BUILD_TESTS=ON -DgRPC_INSTALL=OFF`，其余语言插件关闭；
第一次配置在 Generate 阶段失败（protobuf 的 `install(EXPORT)` 要求 absl 目标在 export set 里），
加 `-Dprotobuf_INSTALL=OFF -Dprotobuf_BUILD_TESTS=OFF -Dprotobuf_BUILD_EXAMPLES=OFF` 后通过。
构建命令（`-j2`，内存吃紧时 re2 两个翻译单元各占 ~775 MB）：

```
cmake --build . --target test_core_slice_slice_test hpack_encoder_test \
 hpack_parser_test hpack_parser_table_test grpc_completion_queue_test \
 http2_status_test status_test client_test server_test end2end_test \
 grpc_cpp_plugin protoc
```

### 上游测试（直接跑二进制；本仓库版本 CMake 不向 CTest 注册任何测试，`ctest` 跑不到）

| 二进制 | 结果 |
| --- | --- |
| `test_core_slice_slice_test` | 432 通过 |
| `hpack_encoder_test` | 19 通过 |
| `hpack_parser_test` | 106 通过 |
| `hpack_parser_table_test` | 3 通过 |
| `grpc_completion_queue_test` | 11 通过 |
| `http2_status_test` | 17 通过 |
| `status_test` | 0 个用例（空 stub，见下），退出 0 |
| `client_test` | 0/1，未跑——需端口服务器（见缺口） |
| `server_test` | 1/3 通过（`StatsPluginGroupPlumbed`），其余 2 个需端口服务器 |
| `end2end_test` | 804 个用例已注册，0 个跑起来——首个端口分配即失败，退出 1 |

不含 stub 与被拦的，实跑通过 **589**（432+19+106+3+11+17+1），0 失败。两个记录点：
① 本仓库版本根 `CMakeLists.txt` 里 `add_test` 数量为 0，队列建议的 `ctest` 不适用，
测试二进制必须直接跑；② `test/cpp/common/status_test.cc` 是空 stub
（`TODO(ctiller): Add tests`，空 main），`status_test` 目标什么都不验证。

### 自写验证 A：C Core 直调（`test_grpc_core_verify.c`，23/23 全过）

不经过 protobuf：服务端线程 + 客户端走 `[::1]` 回环，手写 protobuf 帧
（HelloRequest{name:"World"} = `0A 04 'World'`；HelloReply{message:"Hello World"} = `0A 0A 'Hello World'`），
5 字节 gRPC 长度前缀帧。覆盖：slice/byte_buffer 往返、临时端口绑定、精确请求/响应帧字节、
双向元数据（`x-test-key=abc` / `x-server-key=srv-1`）、未知方法 → UNIMPLEMENTED、
过期 deadline → DEADLINE_EXCEEDED、死端口 → UNAVAILABLE、服务端正常关闭。
编译链接复用 `test_core_slice_slice_test` 的 flags/link 行（102 个 `.a`）。

### 自写验证 B：C++ Greeter（`test_grpc_verify.cc`，27/27 全过）

用构建产物 `protoc` + `grpc_cpp_plugin` 从仓库自带的 `examples/protos/helloworld.proto`
生成代码后编译（`helloworld.pb.{cc,h}`、`helloworld.grpc.pb.{cc,h}` 均已生成在本目录）。
覆盖：一元（正常/空名字/过期 deadline）、服务端流（3 条消息逐字核对）、
双向流（Echo a/b、WritesDone 后读到 false）、死端口 → UNAVAILABLE、
未知方法（GenericStub 异步 `PrepareUnaryCall`）→ UNIMPLEMENTED、
同一端口二次绑定失败（见下）、Channel 状态 READY。
链接复用 `client_test` 的 flags/link 行（109 个 `.a`）。

两个实测教训：① 1.87 的 `GenericStub` 已无同步 `Call`，未知方法须走异步
`PrepareUnaryCall` + 自备 CQ；② gRPC 服务端 socket 默认开 SO_REUSEPORT，
同一端口二次绑定会成功，须显式传 `grpc.so_reuseport=0` 才能测出绑定冲突；
且绑定失败时 `BuildAndStart` 直接返回 nullptr，`selected_port` 不被写入（保持初值）。

## 诚实缺口

- **沙箱拦截 IPv4 映射 IPv6 回环**：gRPC 的解析器会把 `127.0.0.1` 映射成 `::ffff:127.0.0.1`，
 再用 AF_INET6 socket 去连；本沙箱对这类连接不放行，中间件直接回一段
 `muse: Other TCP connections is turned off for this assistant. To allow it, ask the user to open Muse settings -> Permissions -> Direct network protocols and switch other_tcp from Deny to Ask.`
 文本。gRPC 的 HTTP/2 解析器读到 `muse: Oth` 就报
 `Failed parsing HTTP/2 (Expected SETTINGS frame as the first frame, got frame type 101)`
 （101 = 'e'，`muse` 的第 4 个字节）。`env -u` 卸掉全部代理变量、`GRPC_DNS_RESOLVER=native` 都一样——
 不是代理变量的问题，是沙箱对 AF_INET6 映射地址的拦截。原生 AF_INET 回环（Python 直连）和原生
 IPv6 回环 `[::1]` 都正常。**本项目所有自写验证因此一律走 `[::1]`**；上游 `end2end_test` 若内部用
 `127.0.0.1`，同样会受影响，跑的时候看实测。
- **C API 已改名**：`grpc_insecure_channel_create` / `grpc_server_add_insecure_http2_port` 在 1.87 已不存在，
 要用 `grpc_insecure_credentials_create()`（channel）与 `grpc_insecure_server_credentials_create()`（server），
 配合 `grpc_channel_create` / `grpc_server_add_http2_port`（见 `include/grpc/credentials.h`）。
- **C API 的 batch 必须先发初始元数据**：服务端只发 `SEND_STATUS_FROM_SERVER` 不发
 `SEND_INITIAL_METADATA` 时 batch 会挂起，直到客户端取消（实测 10 秒 deadline 到才完成）；
 客户端只发 `SEND_CLOSE_FROM_CLIENT` + `RECV_STATUS_ON_CLIENT` 时，死端口连接失败不会及时报
 UNAVAILABLE，而是拖到 deadline 报 DEADLINE_EXCEEDED。两边补上空的 `SEND_INITIAL_METADATA` 后恢复正常。
- **需端口服务器的上游测试跑不起来（环境原因，非库 bug）**：`client_test`（1 个用例）、
 `server_test`（3 个用例中 2 个）、`end2end_test`（804 个用例）都要先向端口服务器
 （`tools/run_tests/start_port_server.py`，`127.0.0.1:32766`）要端口；测试内的 HTTP 客户端
 走 AF_INET6 映射地址去连 `127.0.0.1:32766`，撞上同一沙箱拦截，拿到的是 `muse: Other TCP...`
 文本而非 `HTTP/1.1`，日志里就是 `failed port pick from server: retrying [UNKNOWN:Expected 'H']`。
 已实测：把端口服务器跑起来（curl 能拿到端口，`0.0.0.0:32766` 监听正常），测试照样失败——
 拦截发生在连接层，与端口服务器是否在跑无关。`server_test` 里不依赖端口的
 `StatsPluginGroupPlumbed` 正常通过。补跑条件：换一个不拦截 127.0.0.1 映射连接的环境，
 或让测试走 `[::1]`（须改上游 `LocalIpAndPort`，不在本项目范围）。
- （C++ 构建已完成，剩余上游测试已跑，无其他缺口）

## 补跑清单

无。本项目构建与测试未被执行风险检查拦住，无需补跑。
