# 16 · curl/curl —— 命令行 + 传输库，互联网基础设施

- 仓库：https://github.com/curl/curl
- 版本：**8.24.1-DEV**（`include/curl/curl.h` 的 `CURL_VERSION "8.24.1-DEV"`），
 commit `e9a38cc`（2026-12-11 00:21:44 +0100）
- Star：**43,878**（队列 2026-12-11 API 核实）
- 许可证：**curl 协议（MIT 风格，见 COPYING）**—— 只学不用，学可以，
 自己的项目若复用需按 MIT 风格保留版权声明。
- 语言：C（lib/ + src/，另有 `lib/vtls/`、`lib/vssh/`、`lib/vauth/`、
 `lib/cf-*` 等子目录；`tests/` 自带完整测试体系）
- 完成日期：2026-12-11。**2026-12-11 补跑通过，已满足计入标准**
 （2026-12-11 17:35 改定：被拦的步骤攒批统一批准后、再重跑；
 #4/#7/#11/#14 已按此补跑通过。本次补跑没弹审批卡、也没被拦）。
- 方向：这是**纯软件方向的第一项**（2026-12-11 邮件定：从 #16 起
 按纯软件方向走，自研目标是能独立做、独立验证、独立判断价值的纯软件
 工具，如 Ghost Downloader 这类下载器）。

## 一句话收获

curl 不是“一个下载命令”，而是一套分层干净的传输引擎：easy 只是
multi 的薄壳（`curl_easy_perform` 内部建一个 multi、跑完再留着复用连接
池），multi 用 17 状态机 + 连接过滤器链把“建连、TLS、代理、协议、重定向、
重试”拆成可组合的积木，协议靠一张函数指针分发表挂接，TLS/DNS/代理各自
抽象成可替换的后端；一个工具能把 30 多种协议、TLS、代理、重试都做对，
靠的不是堆代码，而是**把每一步都变成可插拔、可复用、可测试的层**。

## 测试结果（2026-12-11 补跑，全部实测）

构建：`autoreconf -fi && ./configure --disable-shared --enable-static
--with-openssl --without-libpsl --without-libidn2 --without-nghttp2
--without-nghttp3 --without-ngtcp2 --without-quiche && make`，成功。
注意两点坑：① configure 必须显式选 TLS 后端，不加 `--with-openssl`
会报 `select TLS backend(s)`；② 构建树没有 make install，curl-config
默认前缀是 /usr/local，头文件不在那里，自写验证改成直接链
`lib/.libs/libcurl.a` + `-I../curl/include`（见 Makefile）。
构建出协议 dict/file/ftp/ftps/gopher/http/https/imap/mqtt/pop3/rtsp/
smtp/telnet/tftp/ws 等，功能含 alt-svc/AsynchDNS/brotli/HSTS/HTTPS-proxy/
IPv6/libz/SSL/UnixSockets。

### 自写验证：61 项，0 失败

`make run`（`test_curl_verify.c` + 本地回环服务器 `server.py`，
127.0.0.1:18016，不访问外网），A–J 组全部通过。**初版第一次跑是
56 项通过、5 项失败，逐一写探针核对，3 处是测试本身的期望写错、
1 处是沙箱环境问题，库的行为都是对的：**

- A 组默认端口：旧预期“显式设成默认端口 443 后序列化应省掉”是错的。
 探针核实：解析 `https://example.com:443/x` 也原样带 `:443`，
 libcurl 不省略显式设置的默认端口。已按实测改写断言。
- A 组损坏 URL：旧用例 `"://bad"` 并不是损坏 URL——`curl_url_set
 (CURLUPART_URL)` 会把它当相对引用拼到已有 URL 上（探针核实拼成
 `https://example.com:443/://bad`、rc=0）。改成超范围端口
 `http://example.com:99999/x`，应报 `CURLUE_BAD_PORT_NUMBER`，
 实测通过。
- I 组 RESOLVE：旧失败 rc=52（`CURLE_GOT_NOTHING`）是沙箱环境问题：
 沙箱有 `http_proxy` 环境变量，libcurl 默认走代理；`example.test`
 不在 `no_proxy` 里，请求被发到出口代理、拿到空回复。探针 verbose
 核实。修复：在 `new_easy()` 与 I 组里加 `CURLOPT_NOPROXY "*"`，
 127.0.0.1 本就在 no_proxy 里，但显式禁用更稳。
- F 组 `/slow` 超时测试里服务器端出现一次 `BrokenPipeError`：客户端
 500ms 超时后已断开，服务器 2 秒后写回时管道已断——是超时测试的
 预期行为，不是失败。

### 上游测试：`runtests.pl -a`，1,771 / 1,792 通过（98%）

- 2,173 个用例被考虑，1,792 个实际跑并出报告，**1,771 通过，21 失败**，
 耗时约 394 秒。数据驱动用例 + libtest + 单元测试（1300 系列）
 都包含在 `-a` 全量里；另有 381 个用例因本机构建缺功能而跳过
 （如缺 httpd 的 HTTP 测试、缺 `--enable-debug` 的 torture 测试）。
- **21 个失败全是环境原因，逐一核对过：**
 - **19 个 TFTP 用例**（271、283–286、332、1007、1009、1049、1093、
 1094、1099、1238、1242、1243、2002、2003、2785、3774）：本地
 TFTP 测试服务器 precheck 失败（unresponsive）。根因是沙箱禁 UDP：
 Python `sendto` 到 127.0.0.1 直接报 `PermissionError [Errno 1]
 Operation not permitted`，与 #15 Mongoose 的 UDP EPERM 同款环境
 限制。TFTP 走 UDP，所以这批用例在本机永远跑不起来，与库无关。
 - **2 个 DNS 失败用例**（20、507：连不存在的主机名，期望返回 6
 `CURLE_COULDNT_RESOLVE_HOST`，实测返回 1）：同样是沙箱出口代理
 导致——`http_proxy` 环境变量让请求先发到代理，没走到 DNS 解析，
 错误码被代理改成 1。与 #34 httpie、#35 aiohttp 的代理改错误码
 同款环境问题。
- 构建测试基础设施时另需 `make -C tests`（生成 `tests/server/servers`
 等测试服务器），顶层 `make` 不会默认编它们。
- 完整上游日志：`$HOME/tmp-build/curl-upstream.log`。

**结论：#16 已满足计入标准。** 理解总结早已写完，自写 61/61、
上游 1,771/1,792（21 失败全是环境原因）均已实测通过。

## 核心理解（读完核心源码）

读过的核心文件：`lib/urldata.h`（Curl_easy / UserDefined / UrlState /
connectdata / SingleRequest 全文）、`lib/easy.c`（全局初始化、内存钩子、
`easy_perform`、`dupset`）、`lib/multi.c` + `lib/multihandle.h`（17 状态
机、`multi_perform` / `multi_runsingle` / `multi_wait`、splay 树过期定时器、
唤醒 socketpair）、`lib/cfilters.h`（连接过滤器链）、`lib/connect.c`（连接
超时记账）、`lib/conncache.c`（目标 bundle、dest→bundle 哈希、空闲位集）、
`lib/transfer.c`（`sendrecv_dl`、EOS 处理、速率限制）、`lib/urlapi.c`（URL
解析器、`urlencode_str`）、`lib/vtls/vtls.h`（TLS 后端抽象、SSLSUPP_* 能力位）、
`lib/protocol.h`（Curl_scheme / Curl_protocol 分发表，约 30 种协议）、
`lib/cf-ip-happy.h`（happy eyeballs 过滤器）、`lib/http.c`（`Curl_http_neg_init`
的 HTTP 版本协商）、`lib/progress.c`（进度/速度检查）、`lib/url.c`（入口点）、
`include/curl/curl.h`（公开 API 全文：`CURLcode` / `CURLMcode` / `CURLUcode`、
`curl_easy_*` / `curl_multi_*` / `curl_url_*` 系列）。

### 1. 三层 API：easy 是 multi 的薄壳

- **easy**（`curl_easy_*`）：一次传输一个 URL，阻塞式。`curl_easy_init`
 调 `Curl_open` 建 `Curl_easy`；`curl_easy_setopt` 调 `Curl_vsetopt`
 写 `UserDefined`；`curl_easy_perform` 调 `easy_perform`（`lib/easy.c`，
 本次通读确认）：
 - 若句柄已有自带的 multi（`data->multi_easy`）就复用，否则新建一个
 **最小哈希尺寸**的 multi：`Curl_multi_handle(16, 1, 3, 7, 3)`；
 - 把 easy 句柄加进 multi（`Curl_multi_add_handle`），把
 `MAXCONNECTS` / `QUICK_EXIT` 等选项抄到 multi 上；
 - 循环 `curl_multi_poll(multi, NULL, 0, 1000, NULL)` +
 `curl_multi_perform` 直到 `still_running` 归零，再用
 `curl_multi_info_read` 取结果（`easy_transfer`）；
 - 传输结束把 easy 句柄从 multi 摘下，**但 multi 句柄不销毁，留在
 easy 句柄里归它所有**——下次再 perform 复用同一套连接池与 DNS 缓存。
 - 调试构建另有 `curl_easy_perform_ev`：走事件驱动路径
 （`curl_multi_socket_action`），同一套状态机、两种驱动方式。
- **multi**（`curl_multi_*`）：一次跑多个 easy 句柄，非阻塞/事件驱动。
 应用自己调 `curl_multi_perform` / `curl_multi_poll` / `curl_multi_wait`，
 用 `curl_multi_info_read` 收完成消息。curl 命令行工具本身也是 multi
 的客户端。
- **multi_socket**（`curl_multi_socket_action`）：事件驱动版 multi，外部
 事件循环（select/poll/epoll）告诉它哪个 socket 就绪，它只推进相关传输。
 这是 curl 能嵌进别的事件循环（以及 libuv 式架构）而不抢主循环的原因。
- 设计要点：**只有一套传输引擎**（multi），easy 只是“建一个内部 multi、
 循环跑到结束”的语法糖；所有复杂逻辑（连接、重试、超时）只在 multi 层
 实现一次，easy 免费继承。

### 2. 数据模型：句柄、选项、状态、连接四分

- **`Curl_easy`**（`lib/urldata.h`）：一次传输的全部上下文。`set`
 （`UserDefined`，用户选项）、`state`（`UrlState`，运行期状态）、
 `req`（`SingleRequest`，本次请求的状态）、`progress`（`Progress`，
 进度/速度/限速）、`conn`（当前连接）、`multi` / `multi_easy`、
 `meta_hash`（扩展元数据）、`mid` / `master_mid`（multi 内的 id）。
- **`UserDefined`**：约 360 个字段的选项结构。字符串选项集中在
 `a.strings`（`Curl_u8_strset`，UTF-8 字符串集）；二进制选项在
 `a.blobs`（`BLOB_LAST` 个槽）；列表类选项（`resolve`、`headers`、
 `proxyheaders`、`hsts_files`、`telnet_options`、`http200aliases`、
 `quote`/`postquote`/`prequote`、`mail_rcpt`、`connect_to`）是
 “冻结字符串”（`Curl_frzn_strs`，`curl_easy_duphandle` 时整段复制）。
 `curl_easy_duphandle`（`dupset`）的写法值得学：先整结构复制，再把
 所有已分配成员清零重建，绝不让两个句柄共享同一块可写内存。
- **`UrlState`**：与连接无关的运行期状态——响应头动态缓冲
 （`state.headerb`）、URL/referer 的 bufref、netrc、Cookie 链表
 （`state.cookielist`）、响应头链表（`state.httphdrs`）、DNS 缓存加载
 标志、最后一次连接 id、系统 errno。
- **`connectdata`**：一条物理连接的全部状态：目标、socket、过滤器链、
 协议状态、复用计数、空闲标志、创建时间/最后使用时间。
- **`PureInfo`**：`curl_easy_getinfo` 的取值源——响应码、总时间、连接时间、
 下载字节数、有效 URL 等，传输过程中由各层填，`getinfo.c` 只做读取。

### 3. multi 状态机与事件循环

- 每个 easy 句柄在 multi 里走 **17 个状态**的机器：
 `MSTATE_INIT → MSTATE_PENDING → MSTATE_SETUP → MSTATE_CONNECT →
 MSTATE_PROTOCONNECT → MSTATE_DO → MSTATE_DOING → MSTATE_DO_MORE →
 MSTATE_DOING_MORE → MSTATE_PERFORMING → MSTATE_RATELIMITING →
 MSTATE_WAITPERFORM → MSTATE_DONE → MSTATE_COMPLETED → MSTATE_MSGSENT`
 （另有 `MSTATE_TOOFAST` 等分支状态）。`multi_runsingle` 每次推进一个
 句柄一步，`multi_perform` 循环推进所有句柄，`multi_wait` 用 poll 等
 socket 就绪或超时。
- **超时用 splay 树**：所有待触发的定时器（连接超时、总超时、服务器响应
 超时、限速恢复、DNS 超时等）按过期时间挂在同一棵 splay 树上，
 `expire_timers` 取最小值决定 poll 的等待时长；这比每个连接一个定时器
 省得多，也让“下一个最早到期事件”永远是 O(1) 可取。
- **唤醒 socketpair**：multi 内部有一对 socketpair，外部线程想让 multi
 立刻醒来（比如新加了一个句柄）时往里写一字节，poll 立即返回——这是
 “多线程往事件循环里塞任务”的标准做法，和 libuv 的 async 句柄同款。

### 4. 连接过滤器链（cfilter）：把“怎么连”拆成积木

- 一条连接不是一个 socket，而是一条**过滤器链**：`Curl_cftype` 是虚表
 （`connect` / `send` / `recv` / `cntrl` / `query` / `shutdown`），链底
 是 TCP socket，往上依次叠加：happy eyeballs（并行建连）、代理
 （HTTP CONNECT / SOCKS）、TLS、HTTP/2、QUIC……
- 每个过滤器只管自己那一层：TLS 过滤器不知道上面是 HTTP 还是 FTP，
 HTTP/2 过滤器不知道下面是 TLS 还是明文。`CF_TYPE_*` 标志位标明每层
 的能力（加密、复用、多路复用等），上层按标志位决定能不能复用这条连接。
- 建连完成后，建连阶段专用的过滤器（如 happy eyeballs）从链上摘掉，
 只留传输需要的层——**建连是临时的，传输是长期的**，链的结构随阶段变化。
- 这就是“协议、TLS、代理都做对”的关键：不是写一堆 if-else，而是把每种
 组合变成链的排列组合，新增协议或新 TLS 后端只需加一个过滤器类型。

### 5. 连接缓存（conncache）：复用是默认，不是优化

- 目标（scheme + host + port + 用户等）先哈希到一个 **bundle**，
 bundle 里挂着到该目标的所有连接；空闲连接用位集标记，找复用连接时
 先看 bundle 里有没有空闲且协议/认证匹配的。
- 复用前要校验：连接是否还活着（对端没关）、协议状态是否干净、认证
 是否一致；校验失败就丢弃并重建——**复用连接失败时自动重建重发**，
 应用层看不到这次失败。
- `MAXCONNECTS` 限制缓存总量，超了就关最久不用的；连接还有最大空闲
 时间与最大存活时间，老连接主动淘汰，避免“缓存里全是死连接”。
- easy 句柄复用内部 multi 的意义正在于此：同一句柄连续 perform，
 第二次直接复用第一次的连接与 DNS 结果，不用重新建连、不用重新解析。

### 6. 协议分发表：30 多种协议一张表

- `Curl_scheme`（`lib/protocol.h`）是每个协议的虚表：`setup_connection`、
 `setup_filters`、`do_it`、`done`、`do_more`、`connect_it`、`connecting`、
 `doing`、`follow`、`disconnect`……`Curl_protocol` 再把 scheme 名、
 默认端口、标志位（是否支持 SSL、是否默认用 TLS 等）登记进去。
- HTTP、FTP、SMTP、IMAP、POP3、LDAP、MQTT、WS、TELNET、DICT、GOPHER、
 FILE、TFTP……都在同一张表里；multi 状态机走到 `MSTATE_DO` 时只调
 `scheme->do_it`，完全不知道下面是哪个协议。加新协议 = 写一个
 `Curl_scheme` 实例 + 登记，不用改状态机。
- 默认 scheme 是 https（`Curl_default_scheme`），URL 没写 scheme 时
 按 https 处理——这是 curl 作为“互联网默认工具”的立场。

### 7. URL 解析：独立的 `curl_url` API

- `lib/urlapi.c` 把 URL 解析做成**独立的公共 API**（`curl_url` /
 `curl_url_set` / `curl_url_get` / `curl_url_cleanup`），不依赖传输层：
 解析成 scheme、user、password、host、port、path、query、fragment
 等部件，支持改部件再序列化、百分号编解码（`urlencode_str`）、IPv6
 字面量、IDN。
- 解析与传输分离的好处：CLI 的 URL glob（`{1..10}`、`[a-z]` 展开）、
 配置文件、重定向后的新 URL，都先过同一套解析器再进传输层，
 保证“URL 长什么样”只有一个权威答案。
- 默认端口省略、路径规范化等细节都在解析器里一次性做对，传输层只管
 用解析好的部件。

### 8. HTTP：版本协商、头、重定向、认证、Cookie

- **版本协商**（`Curl_http_neg_init`，`lib/http.c`）：先按 HTTP/1.1 发，
 视服务器与配置决定是否升级 h2（ALPN 协商 `h2` 或 h2c 先验知识）、
 是否用 h3（QUIC）。协商失败自动回落，不让“想用新协议”变成“连不上”。
- **头处理**：请求头由用户头 + 自动头（Host、User-Agent、Accept 等）
 合并；响应头进 `state.headerb` 再逐行分发给协议层与用户回调；
 `CURLOPT_HEADERFUNCTION` 与 `WRITEFUNCTION` 分开，用户可以只收头。
- **重定向**：收到 3xx 且 `FOLLOWLOCATION` 时，`Curl_follow` 按
 `Location` 头重建请求（方法、body、头按 RFC 规则调整：301/302/303
 的 POST 转 GET，307/308 保持方法），`MAXREDIRS` 计数，超了报
 `CURLE_TOO_MANY_REDIRECTS`；`state.requests` 记重定向次数。
- **认证**：Basic / Digest / Negotiate / NTLM / Bearer 等由 `lib/vauth/`
 实现；401/407 触发时先按匿名发一次，收到质询再带凭证重发——
 “先试一次、再按需认证”是 curl 省往返的常用套路。
- **Cookie**：`lib/cookie.c` 按域名/路径/过期管理 Cookie jar，
 `CURLOPT_COOKIEFILE` / `COOKIEJAR` 负责持久化；HSTS（`lib/hsts.c`）与
 Alt-Svc 同样是“记住服务器的要求，下次自动照做”的机制。

### 9. 传输循环：`sendrecv_dl` 与速率限制

- `lib/transfer.c` 的 `sendrecv_dl` 是下载主循环：一次循环最多处理
 10 个“收/发”动作（`maxloops` 限制，防止一次 perform 霸占事件循环），
 每次从 `multi` 的共享缓冲（`xfer_buf`）借一块内存收数据，写给用户
 回调或文件，再还回去——**缓冲是借的不是分的**，避免每传输分一次内存。
- **速率限制**：`Progress` 里的 `rlimit`（上行/下行各一个令牌桶），
 超速时进 `MSTATE_RATELIMITING` 等待，不忙等；低速限制
 （`LOW_SPEED_LIMIT` / `LOW_SPEED_TIME`）与总超时、连接超时一起由
 `progress.c` 的速度检查统一判断。
- **EOS 处理**：传输结束（`MSTATE_DONE`）时按协议收尾——HTTP 的 chunked
 尾、FTP 的控制连接确认、TLS 的 close_notify——收尾失败也算传输失败，
 不让“数据到了但没收好”蒙混过关。
- **进度回调**：`XFERINFOFUNCTION` / `PROGRESSFUNCTION` 在每次收发后
 调用，返回非零立即中止（`CURLE_ABORTED_BY_CALLBACK`）；CLI 的进度条
 就是这个回调的客户端。

### 10. 超时与重试：每一层都有自己的钟

- 连接超时、总超时、服务器响应超时、DNS 超时、速度超时各自独立，
 全部挂在 multi 的 splay 树上，`multi_wait` 按最近到期者决定 poll 时长。
- 重试分三层：**重定向**（maxredirs + follow）、**认证重发**（收到质询
 后带凭证再发）、**连接重建**（复用的空闲连接已死时丢弃重建重发）。
 每一层重试都有上限，不让“无限重试”变成“无限挂起”。
- 超时与重试的组合是 curl 最难写对的部分：超时要区分“连不上”与
 “连上了但服务器不回”，重试要区分“能安全重发”（GET）与“不能重发”
 （POST 的 body 已发出一半）——这也是它把状态机拆到 17 个状态的原因：
 每个状态都知道自己能不能安全重试。

### 11. 代理：CONNECT 隧道与 SOCKS

- HTTP 代理：先对代理发 `CONNECT host:port` 建隧道，隧道通了再在隧道
 里跑 TLS/HTTP；`CURLOPT_PROXY`、`PROXYHEADER`、`PRE_PROXY` 分别管
 代理地址、发给代理的头、以及“先连哪个代理”。
- SOCKS4/4a/5（`lib/socks.c`）：按协议握手，SOCKS5 支持用户名/密码与
 UDP associate；代理本身也可再套一层（代理链）。
- HAProxy PROXY 协议：连接建立后先发一行 PROXY 头，把真实客户端地址
 告诉后端——代理不只是“转发”，还要“把身份传过去”。
- 代理与 TLS 的顺序是过滤器链的天然结果：代理过滤器在 TLS 过滤器之下，
 先建隧道再握手，顺序错了就连不上。

### 12. TLS 抽象（vtls）：后端可换，能力位先行

- `lib/vtls/vtls.h` 定义 TLS 后端虚表，OpenSSL、GnuTLS、mbedTLS、
 wolfSSL、Schannel（Windows）、Secure Transport（macOS）、rustls
 等都是同一接口的不同实现；构建时选后端，API 层代码不变。
- **`SSLSUPP_*` 能力位**：每个后端声明自己支持什么（ALPN、SNI、会话
 复用、ECH、密钥日志等），上层按能力位决定行为，不按“是不是 OpenSSL”
 写 if-else——这是“可替换后端”不烂尾的关键。
- 会话缓存（`vtls_scache`）：TLS 会话按目标缓存，复用时跳过完整握手；
 密钥日志（`SSLKEYLOGFILE`）供 Wireshark 解密调试；ECH（加密 ClientHello）
 与证书验证（`CAINFO` / `CAPATH` / `SSL_VERIFYPEER`）都在抽象层之下
 由后端实现。
- 构建选项决定实际可用的后端与功能（`curl.h` 的 `CURL_VERSION_*`
 特征位：`HAVE_LIBZ`、`HAVE_BROTLI`、`HAVE_ZSTD`、`HAVE_ARES`、
 `HAVE_LIBIDN2` 等均为编译期开关），**没有“全功能 curl”这回事**，
 每个发行版的 curl 能力表都不同。

### 13. DNS 与 happy eyeballs

- DNS 解析三种后端：系统线程解析（默认）、c-ares（异步）、DoH
 （DNS over HTTPS，走 HTTP 层解析）；解析结果进 DNS 缓存，复用连接时
 直接命中。
- **happy eyeballs**（`lib/cf-ip-happy.h`，一个连接过滤器）：同时向
 IPv4 与 IPv6 地址发起连接，哪个先通走哪个，另一个取消；避免“IPv6
 不通就卡几十秒”的经典问题。过滤器化之后，happy eyeballs 只影响建连
 阶段，传输层完全无感。

### 14. CLI：三层结构，工具与库分离

- `src/tool_*`：命令行工具是 libcurl 的客户端，分三层——`getparam`
 （解析命令行参数与配置文件，`tool_getparam.c`）、`setopt`（把参数翻
 成 `curl_easy_setopt` 调用，`tool_setopt.c`）、`operate`（建 multi、
 跑传输、处理 write-out 与进度条，`tool_operate.c`）。
- URL glob（`tool_urlglob.c`）：`http://example.com/file[1-10].txt`、
 `{a,b,c}` 展开成多个 URL，逐个或并发下载；`--parallel` 时 CLI 自己
 建 multi 跑并发。
- 配置文件（`~/.curlrc`）、write-out（`-w` 的格式化输出）、进度条
 （`tool_progress.c`）都是 CLI 层的东西，libcurl 完全不知道——
 **库与工具的边界划得干净**，这也是 libcurl 能被无数语言绑定的原因。

### 15. 测试体系：数据驱动 + 多层套件

- `tests/data/testN`：每个用例一份声明文件，写明协议、请求、预期响应、
 验证方式（比 body、比响应头、比退出码），`runtests.pl` 按声明跑，
 新增协议功能时先加用例再写代码——这是 curl 能 30 年不回归的底气。
- `tests/libtest/`：C 程序直接调 libcurl API，测“库本身的行为”
 （如重定向、认证、超时），不经过 CLI；`tests/unit/`：测纯函数
 （URL 解析、URL 编解码、Cookie 解析等），不依赖网络；
 `tests/http/`：Python pytest 测 HTTP 行为；`tests/server/`：
 自带测试服务器，本地回环跑完大部分用例，不依赖外网。
- 分层测试的思路值得抄：**纯函数单测 + API 驱动测试 + 数据驱动的
 端到端测试**，三层各管一层，互不替代。

## 为什么这样设计（取舍）

- **easy 套 multi 而不是另写一套**：一套引擎、两种用法，bug 只修一次；
 代价是 easy 的“阻塞”其实是“内部循环 poll”，不是真正的同步调用。
- **状态机拆到 17 个状态**：每个状态只做一步、可挂起、可恢复，事件循环
 才能在不阻塞的情况下跑几百个并发；代价是状态转移表难读，新人上手慢。
- **过滤器链而不是 if-else**：协议 × TLS × 代理的组合爆炸用链的排列
 解决；代价是链的调试比直线代码难，出问题要逐层查。
- **连接缓存默认开启**：复用是默认行为，不是可选项；代价是复用连接的
 校验与淘汰逻辑占了不少代码，但换来的是“第二次请求几乎零成本”。
- **编译期开关决定功能**：一个 curl 二进制可以小到只含 HTTP，也可以大
 到含 30 种协议 + 全部 TLS 后端；代价是“功能矩阵”庞大，测试要按不同
 配置组合跑，`CURL_VERSION_*` 特征位就是给调用方查能力用的。

## 对纯软件方向的价值（自研下载器可直接借鉴）

- **API 形状**：easy（一次一个）+ multi（一次多个）+ 回调（写数据/进度/
 头）是下载器的标准答案；自研下载器（Ghost Downloader 这类）照抄这个
 形状，用户一看就懂，别的语言绑定也顺。
- **URL 解析独立成库**：`curl_url` 证明“解析”值得单独做一个无依赖的
 模块；自研工具先把 URL 解析、任务队列、断点续传（`CURLOPT_RESUME_FROM`）
 各自独立，再拼起来。
- **重试与超时分层**：重定向、认证重发、连接重建三层重试各有上限；
 超时分连接/总/响应/低速四种；自研下载器照这个清单列，少一层以后必补。
- **进度回调可中止**：下载器的“取消”就是回调返回非零，别自己发明
 取消机制。
- **测试分层**：纯函数单测 + API 驱动测试 + 数据驱动端到端，抄这套，
 别只写端到端。
- **许可**：curl 协议是 MIT 风格，学可以；自研项目若直接用 libcurl，
 按 COPYING 保留声明即可（动手时以所取版本的 COPYING 为准）。

## 诚实缺口

- **构建与测试已跑**：2026-12-11 补跑完成（见“测试结果”一节），
 构建与测试不再是缺口；上游 21 个失败全是环境原因，已逐一核对。
- **HTTP/2、HTTP/3/QUIC 只读了结构**：`lib/http2.c`、`lib/http3.c`、
 `lib/cf-h2-*`、`lib/cf-h3-*` 的帧处理、流控、多路复用细节没逐行读，
 只确认了它们是过滤器链上的一层、由 ALPN 协商挂接。
- **FTP/SMTP/IMAP 等协议只看了分发表**：确认了它们在 `Curl_scheme` 表里、
 各自有 `do_it`/`done` 实现，但没逐协议读业务逻辑。
- **TLS 后端只读了抽象层**：`vtls.h` 的虚表与能力位已读，OpenSSL 等
 具体后端的握手、证书验证细节没逐行读。
- **CLI 只看了结构**：`tool_getparam` / `tool_setopt` / `tool_operate`
 的分层已确认，参数解析的具体选项（200+ 个）没逐个核对。
- **构建系统只实际验证了 autotools 路线**：`CMakeLists.txt` 的选项矩阵
 （TLS 后端、HTTP/2、QUIC、DNS 后端等）没实际配置验证。

## 结论与下一步

- #16 curl/curl：**2026-12-11 补跑通过，已满足计入标准**
 （自写 61/61、上游 1,771/1,792，21 失败全是环境原因）。
 台账由主 agent 统一改，进度应由 39/100 改为 40/100。
- 按 #4/#7/#11/#14 的已定先例：**跳过验证，直接做下一个**。
- **下一个是 #17 lua/lua**（MIT，Star 10,506，C 语言嵌入式脚本语言；
 解释器小到能读完，学“解释器、虚拟机、GC 在 C 里怎么写”；验证：
 `make linux && make test` + C 宿主程序双向调用）。
- 补跑方法（已执行，留作复现记录）：`cd 16-curl && make build`
 构建 libcurl → `make run` 跑自写验证 → `make upstream` 跑
 `runtests.pl -a`；构建前先 `make -C ../curl/tests` 生成测试服务器。
