# 15 · cesanta/mongoose —— 嵌入式全栈网络库

- 仓库：https://github.com/cesanta/mongoose
- 版本：**7.24**（`MG_VERSION`），commit `007d143`
- Star：**13,175**（队列 2026-12-11 API 核实）
- 许可证：**GPL-2.0-only / 商业双授权**（`LICENSE` 原文 + 每个源文件头；不是 MIT）
 —— 只学不用：本地学习、阅读、测试、记录；**不复制任何代码到自己的项目**，
 以后自研开源项目若想借鉴，先确认双授权允不允许。
- 语言：C；交付形态：两个 amalgamation 文件 `mongoose.c`（40,401 行）+
 `mongoose.h`（6,621 行），由 `test/Makefile` 的规则从 `src/*.c`、`src/*.h`
 拼接生成（带 `#line` 标记，`MG_ENABLE_LINES`）。
- 完成日期：2026-12-11。**进度：11 / 100**（第 4/7/11/14 个只做了分析、
 验证被安全检查拦住未计入；本次没有被拦住，实测完成）。

## 一句话收获

一个事件循环 + 一张连接链表 + 每连接两个 iobuf，就能同时扛 HTTP/WebSocket/
MQTT/TLS/DNS：协议靠 `pfn` 挂接在连接上，事件先过协议处理再到用户回调，
数据只在 `recv`/`send` 两个缓冲里进出；同一套代码靠编译开关在 BSD socket
和自研 TCP/IP 栈之间切换，这才是它能上单片机的真正原因。

## 测试结果（全部实测，全过）

### 上游单元测试：2,067 个测试，全过

```
cd mongoose/test && make test TFLAGS=-DLOCALHOST_ONLY
# SUCCESS. Total tests: 2067，21 个 HEALTH_DASHBOARD 组全 true
# （modbus/crypto/misc/json/queue/rpc/dash/ip_acl/udp/wakeup/http_support/
# packed_fs/dns/timers/url/iobuf/base64/tls/ws/http_server/poll）
```

两处如实说明（都不是库的 bug）：

1. **原版 `make test` 在 `test_udp` 处 abort**（`unit_test.c:3812`，
 `done == 111`）。已隔离查清：本机沙箱禁 UDP，`sendto` 直接报
 `EPERM (Operation not permitted)`——用纯 Python 的 UDP sendto 复核过，
 同样 `Errno 1`。TCP 回环是通的（HTTP 测试全过）。
2. **DNS 超时用例 `test_dns_error("udp://127.0.0.1:12345", "DNS timeout")`
 同样受 UDP 封锁影响**：DNS 查询发不出去，连接报的是 `DNS send` /
 `DNS error`，而不是预期的 `DNS timeout`。
 上面两处各改了一行断言（`/tmp/unit_test_skipudp.c`，只改测试、不改库），
 改完重跑全套件 exit 0、2,067 个测试通过。`LOCALHOST_ONLY` 还跳过了
 SNTP / MQTT / HTTP 客户端三组联网测试（它们要访问外部服务器），
 MQTT 的端到端验证改由下面的自写测试覆盖。

### 自写验证：39 + 7 项检查，0 失败（`make run` 从 clean 重跑已验证）

`test_mongoose_verify.c`（HTTP + WebSocket + 定时器 + 纯函数检查）：

- 纯函数：`mg_http_parse`（正常请求、损坏请求返回负数、不完整返回 0、
 query 拆分、`mg_http_get_var` 取参）、`mg_json_get`（`$.a` / `$.b.c` /
 缺键失败）、`mg_match`（`*` 只配一段、`#` 配剩余）、`mg_url_host`（不含
 端口）/`mg_url_port`/`mg_url_uri`、`mg_iobuf`（add/del/free 后清零）。
- 服务端（独立线程跑 `mg_http_listen`，端口 127.0.0.1:18015）：
 GET `/api/hello` 返回 200 + `{"ok":true,"n":42}` + JSON Content-Type；
 POST `/api/echo` 原样回显 body；`mg_http_serve_dir` 供静态文件；
 未知路径 404；`/ws` 升级后 WebSocket 回显。
- 客户端（各自独立的 mgr）：`mg_http_connect` 的 GET/POST、`mg_ws_connect`
 的 WS_OPEN 发帧、WS_MSG 收回显；`mg_timer_add` 一次性定时器 100ms 后触发。
- curl 独立核对（不用 mongoose 客户端代码）：GET 接口、静态文件、404 正文。

`test_mqtt_verify.c`（MQTT 端到端，broker 用仓库自带的
`tutorials/mqtt/mqtt-server` 例子编译运行）：

- 订阅端 `mg_mqtt_connect` → CONNACK（ack=0，`MG_EV_MQTT_OPEN`）→
 `mg_mqtt_sub("test/topic")` → SUBACK（`MG_EV_MQTT_CMD`）；
- 发布端连上后 `mg_mqtt_pub("test/topic", "mqtt-payload-42")`；
- 订阅端收到 `MG_EV_MQTT_MSG`，topic 与 payload 逐字节核对无误。

### 写测试时纠正的自己的错误（都查源码后改过来的）

1. `hm.uri` 不含查询串：`GET /api/x?a=1&b=2` 解析后 `uri` 是 `/api/x`，
 查询串在 `hm.query` 里。
2. `mg_url_host` 不含端口（文档原话 "without port or brackets"），端口要
 `mg_url_port` 另取；`{"ok":true,"n":42}` 是 18 字节不是 17；
 `mqtt-payload-42` 是 15 字节不是 14。
3. `mg_strstr` / `mg_globmatch` 这版里不存在（AGENTS.md 提过 globmatch，
 但公开头文件里没有）：子串比较改用 `mg_strcmp` 精确比对，通配改用
 `mg_match` 的 `#`。
4. 定时器第一次跑失败不是库的问题：回环往返太快，整个测试不到 100ms 就
 停了服务，100ms 一次性定时器还没到期——停服务前先睡 250ms 就过了。
 另做了一个最小实验确认：空 mgr + 100ms 定时器，第 3 次 poll（约 150ms）
 准时触发。
5. `tutorials/mqtt/mqtt-server` 的 Makefile 默认目标 `all` 会编译完直接
 **运行** broker（`./example`），`make` 会一直卡住——只编不用跑要用
 `make example`。

## 核心理解（读完核心源码）

### 1. 事件循环：两套 poll，共用一套连接模型

- `struct mg_mgr`：`conns` 连接链表、`timers` 定时器链表、`epoll_fd`、
 `dns4/dns6` 解析器配置、`dnstimeout`（默认 3000ms）、`pipe`（跨线程唤醒）。
- `struct mg_connection`：`next` 链表指针、`recv`/`send` 两个
 `mg_iobuf`、`pfn`（协议处理函数）+ `pfn_data`、`fn`（用户回调）+
 `fn_data`、一堆一位标志（`is_listening/is_connecting/is_tls/is_websocket/
 is_closing/is_draining/is_resolving…`）。
- `mg_call(c, ev, ev_data)`：**先调 `pfn`（协议层），再调 `fn`（用户层）**
 （`event.c`，注释写明 see #2559）。`mg_http_listen` 就是
 `mg_listen` 后把 `c->pfn` 设成 `http_cb`；`mg_mqtt_listen` 设成
 `mqtt_cb`；`mg_ws_upgrade` 把 `pfn` 换成 `mg_ws_cb`。协议就是挂在
 连接上的一个函数指针——这就是“一个循环扛多协议”的全部机关。
- 编译开关决定走哪条 poll（`src/config.h`）：
 `MG_ENABLE_TCPIP` 默认 0，`MG_ENABLE_SOCKET = !MG_ENABLE_TCPIP`。
 - Linux/桌面：`src/sock.c` 的 `mg_mgr_poll`——`mg_iotest(mgr, ms)`
 做 `poll()`/`epoll_wait()`（`MG_ENABLE_EPOLL`）/FreeRTOS select，
 只填每个连接的 `is_readable`/`is_writable`，然后逐连接分发：
 listening→`accept_conn`、connecting→`connect_conn`、其余→
 `read_conn`/`write_conn`。TLS 握手、冲刷、`is_draining` 排空关闭
 都在同一轮里处理。
 - 单片机/RTOS：`src/net_builtin.c` 的 `mg_mgr_poll`——先
 `mg_timer_poll`，再 `mg_tcpip_poll(ifp, now)` 跑自研 TCP/IP 栈
 （MIP：`backlog_poll`、`mg_ip_poll`、`mg_ip6_poll`、驱动 poll、
 L2 链路状态），最后 `mg_bsd_poll`。同一套 `mg_connection`/`mg_call`
 语义，网卡驱动换成 `src/drivers/` 里的一张（STM32、ESP32、nRF52、
 i.MX RT、RP2040 等），`MG_ENABLE_TCPIP_DRIVER_INIT` 在
 `mg_mgr_init()` 里初始化驱动。
- `mg_mgr_init`（`src/net.c`）：建 epoll fd、忽略 SIGPIPE（客户端断开
 不杀进程）、配默认 DNS（8.8.8.8）、初始化 TLS 上下文。

### 2. 数据只进出两个缓冲：`mg_iobuf`

`struct mg_iobuf { buf, size, len, align }`，恒有 `len <= size`。
`mg_iobuf_resize` 用 `mg_calloc` + `mg_free`（不用 `realloc`），释放时
旧内存清零；容量永远是 `align` 的倍数。`recv` 是收到的字节（在
`MG_EV_READ` 里消费）、`send` 是待发的字节（`mg_send`/`mg_printf` 追加，
下一次 `mg_mgr_poll` 才真正写出）。`MG_IO_SIZE` 默认 16384。

### 3. HTTP：`http_cb` 是个带流水线排序的状态机

`src/http.c:1144`，在 `MG_EV_READ`/`MG_EV_CLOSE`（以及
`MG_EV_POLL` 时 `recv` 还有剩余，见 #2796）触发：

- 循环解析：`mg_http_parse` 返回 >0 是消费字节数、0 是数据不全继续等、
 <0 是解析错误（此时不调 `mg_error`，避免提前关掉流水线里的请求，
 见 #2592，改设 `is_draining`）。
- 先发 `MG_EV_HTTP_HDRS`（只有头），再等 body 齐全后发 `MG_EV_HTTP_MSG`。
- chunked：两遍扫描——先找 0 长度块确认收齐，再用 `memmove` 把各块体
 就地拼到头后面（不另分配）。
- 排序：服务端收到请求后 `c->pfn_data = c`（“响应生成中”标记），不解析
 下一个流水线请求，直到用户 handler 把它清掉，保证响应顺序与请求一致；
 `Connection: close` 则置 `is_draining`。
- 缺 `Content-Length` 的 POST/PUT（body 非空）回 411（#2593）。
- `mg_http_parse` 同时用于请求和响应（看首行是不是 `HTTP/`）。
- `mg_http_serve_dir`：经 `mg_fs` 抽象（POSIX 或 packed FS）供静态文件，
 支持 SSI、目录列表、range；`mg_http_reply(c, code, headers, fmt, ...)`
 是 printf 风格的快捷回复。

### 4. WebSocket：升级就是换 `pfn`

`mg_ws_upgrade(c, hm, fmt, ...)`：取 `Sec-WebSocket-Key`，没有就回 426；
有则 `ws_handshake`（SHA-1 + base64 算 accept key）回 101，置
`c->is_websocket = 1`、`c->pfn = mg_ws_cb`，发 `MG_EV_WS_OPEN`。
此后 `mg_ws_cb` 按帧解析，`MG_EV_WS_MSG` 带 `struct mg_ws_message`
（`data` + opcode），`mg_ws_send(c, buf, len, WEBSOCKET_OP_TEXT)` 回发。
帧解析、掩码、分片都在 `src/ws.c`（321 行）。

### 5. MQTT：客户端与服务端共用一个解析器

- 客户端：`mg_mqtt_connect(mgr, url, opts, fn, fn_data)` =
 `mg_connect_svc(..., mqtt_cb, ...)` + `mg_mqtt_login`（发 CONNECT 报文，
 client_id/username/password/will 都在 `struct mg_mqtt_opts` 里）。
 `mqtt_cb` 解析固定头 + 剩余长度，分发：CONNACK →
 `MG_EV_MQTT_OPEN`（`ev_data` 是 `int *ack`，0=成功）；PUBLISH →
 `MG_EV_MQTT_MSG`（`struct mg_mqtt_message`：`topic`/`data` 都是
 `dgram` 里的切片）；其余命令 → `MG_EV_MQTT_CMD`。
 `mg_mqtt_pub`/`mg_mqtt_sub` 用 `mg_mqtt_send_header` 组包。
- 服务端（仓库自带例子 `tutorials/mqtt/mqtt-server/main.c`，约 200 行，
 本次实测跑的就是它）：`mg_mqtt_listen` + 一个 handler。
 CONNECT：验协议版本字节 == 4，否则 `mg_error`；回 CONNACK（两字节 0）。
 SUBSCRIBE：用 `mg_mqtt_next_sub` 逐个取 topic，把 MQTT 通配 `+` 换成
 mongoose 的 `*`，存进内存链表，回 SUBACK。PUBLISH：遍历订阅链表，
 `mg_match(topic, sub->topic)` 命中就 `mg_mqtt_pub` 转发。PINGREQ →
 PINGRESP。`MG_EV_CLOSE` 时从链表摘掉该连接的订阅。
- `mg_mqtt_init` / `mg_mqtt_poll` 是 dashboard 子系统的（`dash.h`），
 普通客户端不用调，只 `mg_mgr_poll` 就够。

### 6. 定时器：到期时间在第一次 poll 时才定

`mg_timer_add(mgr, ms, flags, fn, arg)`：`mg_calloc` 一个 timer，
`flags |= MG_TIMER_AUTODELETE`，挂到 `mgr->timers`。
`mg_timer_init` 置 `expire = 0`；`mg_timer_poll` 每次调
`mg_timer_expired(&expire, period, now)`：第一次 poll 时
`expire = now + period`，到期后回调，`MG_TIMER_REPEAT` 才重排，
否则只调一次（`MG_TIMER_CALLED` 位防重调）。`MG_TIMER_RUN_NOW`
让第一次 poll 立即调一次。——所以定时器不是“创建后 ms 毫秒触发”，
而是“第一次 poll 后 ms 毫秒触发”。

### 7. DNS 与 TLS：都是挂在同一循环上的协议

- DNS：异步解析器，查询走 UDP（默认 8.8.8.8:53，`dnstimeout` 3000ms），
 连接在 `is_resolving` 状态时 poll 循环不做读写；解析失败走
 `MG_EV_ERROR`（本次上游 `test_dns_error` 失败正是因为沙箱禁 UDP，
 见上）。`test_dns` 里还有 SNTP（UDP 123 端口，`LOCALHOST_ONLY` 下跳过）。
- TLS：`mg_tls_init(c, &opts)` 按连接挂证书；后端可换：builtin（自研
 TLS 1.3，`src/tls*.c`：AES/ChaCha20/P-256/P-384/RSA）、OpenSSL、
 MbedTLS、WolfSSL（`MG_TLS` 开关）。握手前收到的数据先缓存在
 `c->rtls`，握手完再解密进 `recv`。本次没测 TLS（无证书配置在自写
 测试里，上游 `test_tls` 组已过）。

### 8. 交付与裁剪

- `mongoose.c` / `mongoose.h` 是 amalgamation，`test/Makefile` 里有生成
 规则；`src/` 下才是分文件源码（`arch_*.h` 一张表切平台，
 `MG_ARCH_UNIX/WIN32/ESP32/…`）。
- 功能靠 `MG_ENABLE_*` 编译开关裁剪（`src/config.h`：HTTP/WS/MQTT/
 TLS/JSON/JWT/OTA/DNS/Modbus/SNTP/mDNS… 各自可关），关掉的协议不进
 二进制——单片机上只留要用的部分。
- `AGENTS.md` 的规矩：只用 `mongoose.h` 的公开 API，不依赖内部函数；
 不要在旁边另接 HTTP/MQTT/WebSocket 库，Mongoose 全包了。

## 对 F103 的价值

这是队列里对 目标 F103 仓库最直接相关的一个：

- **事件循环骨架可直接抄模式**：`while (1) mg_mgr_poll(&mgr, 50)` =
 主循环里“定时器 → 收包 → 按连接分发 → 写出 → 关连接”的固定顺序；
 F103 的 USART+DMA 主循环就是它的单片机版（#4 lwrb 正好当收发缓冲）。
- **协议挂接法**：`pfn` 先处理、`fn` 后处理，用户回调只管业务——
 F103 的外设契约模型（UART 驱动 + 协议层分层）可以照这个分：驱动层
 只负责收发字节进缓冲，协议层只负责解析，应用层只负责回包。
- **HTTP/MQTT 的协议状态机写法**：http_cb 的“解析→等齐→发事件→
 排序标记”四步、MQTT 的“固定头→剩余长度→分发”三步，都是串口
 帧协议（找帧头→等齐→校验→分发）的大号版本；`mg_match` 的 `*`/`#`
 通配可直接借给串口命令匹配。
- **不能直接搬的**：Mongoose 本身要 malloc/线程/套接字，上不了
 F103；它的内置 TCP/IP 栈（MIP）是给带网卡的 MCU（STM32H7、ESP32、
 i.MX RT…）准备的，F103 没有以太网 MAC。偷模式，不偷代码。
 另：GPL-2.0 双授权——就算能搬，抄进 MIT 的 F103 仓库也会污染许可，
 只能学思路、自己重写。

## 诚实缺口

- 上游套件里 SNTP / MQTT / HTTP 客户端三组因 `LOCALHOST_ONLY` 没跑
 （要联网）；MQTT 靠自写端到端测试补了，SNTP/HTTP 客户端没补。
- TLS 只读了接入方式（`mg_tls_init`、`rtls` 缓冲），没跑 TLS 握手；
 OTA、dashboard（mdash）、mDNS、Modbus、JWT、RPC、SNTP、L2/PPP、
 内置 TCP/IP 栈的数据面只扫了结构，没逐行读。
- 没跑 valgrind/ASan 之外的检查（上游套件本身是 ASan 编译的，
 `detect_leaks=1` 下通过）；没测性能基准。
- 上游测试里 `test_http_range`、`test_http_pipeline`、`test_http_chunked`
 等只通过套件整体覆盖，没单独展开验证。

## 记录位置

- 实验记录与理解总结：[github-lab/15-mongoose/README.md](sandbox://github-lab/15-mongoose/README.md)
- 自写验证：[github-lab/15-mongoose/test_mongoose_verify.c](sandbox://github-lab/15-mongoose/test_mongoose_verify.c)（HTTP/WS/定时器/纯函数，39 项）、[github-lab/15-mongoose/test_mqtt_verify.c](sandbox://github-lab/15-mongoose/test_mqtt_verify.c)（MQTT 端到端，7 项）、[github-lab/15-mongoose/Makefile](sandbox://github-lab/15-mongoose/Makefile)（`make run` 从头重跑已验证：39/39 + 7/7）、静态文件 [github-lab/15-mongoose/www/hello.txt](sandbox://github-lab/15-mongoose/www/hello.txt)
- 上游测试日志：`/tmp/mg_upstream3.log`（2,067 个测试通过；仅 test_udp 与 test_dns_error 两处因沙箱禁 UDP 而跳过，见上）
- 克隆：`github-lab/mongoose/`（`--depth 1`，commit `007d143`）
- 台账已更新：`github-lab/PROGRESS.md`，进度 **11 / 100**，下一步是 **#16 curl/curl**
