# #35 aio-libs/aiohttp —— Python 异步 HTTP 客户端 + 服务器

- **仓库**：https://github.com/aio-libs/aiohttp
- **版本**：`4.0.0a2.dev0`，commit `719cbef`（2026-12-11 克隆，`--depth 1`）
- **许可证**：Apache-2.0
- **Star**：16,637（队列核实）
- **语言**：Python（`aiohttp/` 约 26,580 行）+ Cython 加速（llhttp 解析器、HTTP 写入器、WebSocket 掩码/读取器）
- **状态**：已完成，进度 **25/100**

## 一句话理解

aiohttp 不是“asyncio 版 requests”，而是一套**以 asyncio 事件循环为底、连接池为中心、流式为默认**的 HTTP 操作系统：客户端（`ClientSession` → `TCPConnector` 连接池 → `ClientRequest`/`ClientResponse`）和服务器（`Server` → `RequestHandler` 协议 → `Application` 路由/中间件）共用同一套解析器（llhttp C 解析器 + 纯 Python 回退）和同一套流抽象（`StreamReader`）；HTTP 只是第一层，WebSocket、multipart、Cookie、压缩、代理、DNS 缓存、追踪钩子全部挂在同一条流水线上。

## 核心理解

### 客户端流水线

```
ClientSession._request()
 → 合并默认头 / 建 URL / 校验 ssl / 选代理
 → TimeoutHandle（total 超时覆盖整次请求，含重定向）
 → while True: # 重定向循环，max_redirects=10
 → connector.connect(req) # 池里拿或新建
 → req.send(conn) # 写请求行+头+body（Payload）
 → resp.start(conn) # 读状态行+头，跳过 1xx
 → 3xx 且 allow_redirects → 跟随（剥离跨站 Authorization）
 → 读完 body 后 _response_eof → 连接放回池
```

- **重试只给幂等方法**：`retry_persistent_connection = _retry_connection and method in IDEMPOTENT_METHODS`（GET/HEAD/PUT/DELETE/OPTIONS/TRACE）。复用连接读响应失败时，幂等请求自动换一条新连接重发一次；POST 等不重试（RFC 9112 语义）。
- **超时分层**：`ClientTimeout(total, connect, sock_connect, sock_read, ceil_threshold)`。`total` 是整次请求（含重定向）的累计上限；`connect`/`sock_read` 是分段上限。

### 连接池（`connector.py`，`BaseConnector` / `TCPConnector`）

- **键**：`ConnectionKey(host, port, is_ssl, ssl, proxy, proxy_auth, proxy_headers_hash)` —— 同一 host+端口+TLS+代理才复用。
- **三套账本**：`_conns: dict[key, deque[(proto, t0)]]`（空闲池）、`_acquired: set`（在用）、`_waiters: dict[key, OrderedDict[Future, None]]`（排队等槽位）。
- **复用条件**：`proto.is_connected()` 且未超 `keepalive_timeout`（默认 15s）；过期连接直接关掉，不复用。
- **限流**：`limit=100`（总连接）、`limit_per_host=0`（不限）。满了就排队等 `_release_waiter()` 唤醒；等过一次的 waiter 会被移到队首防饿死（`move_to_end(last=False)`）。
- **建连**：DNS 经 `DefaultResolver`（`_DNSCacheTable`，TTL 默认 10s）→ Happy Eyeballs（`aiohappyeyeballs`，IPv4/IPv6 双栈竞速）→ 可选 TLS（`ssl` / `Fingerprint` 指纹校验）→ 可选代理隧道（CONNECT）。`aiofastnet`（若可用）会接管 `create_connection`。
- **释放**：`Connection.release()` → `_release()` 把 proto 放回 `_conns` 队尾；响应未读完、协议升级（WebSocket）、`force_close` 时直接关闭。

### 解析器（`http_parser.py` + `_http_parser.pyx`）

- **双实现**：纯 Python `HttpParser`（抽象基类）+ Cython `HttpRequestParser`/`HttpResponseParser`（llhttp）。`http_parser.py` 末尾 `with suppress(ImportError): from ._http_parser import ...` —— C 扩展可用就覆盖同名类，否则用纯 Python 版。`AIOHTTP_NO_EXTENSIONS=1` 可强制纯 Python。
- **分层解析**：`HttpParser.feed_data()` 先按行读请求/状态行 + 头（`max_line_size` / `max_field_size` / `max_headers` 三重上限，超了抛 `LineTooLong` / `BadHttpMessage`），再把 body 交给 `HttpPayloadParser`（Content-Length / chunked / 直到 EOF），解压（gzip/deflate/br/zstd）走 `DeflateBuffer`/`_DecompressStage`。
- **llhttp 是 Node.js 的 HTTP 解析器**，以 git submodule 形式 vendored 在 `vendor/llhttp`，构建时要先 `make generate-llhttp`（Node 生成 `build/c/llhttp.c`）。

### 流（`streams.py`）

- `StreamReader`：asyncio `StreamReader` 的增强版。`_buffer` 是 `bytearray` + `_buffer_offset`；`read(n)`/`readline()`/`readchunk()`/`iter_chunked()`/`iter_any()`；`EofStream` 异常表示流结束；`_waiter`/`_eof_waiter` 两个 Future 做背压。
- **流控**：`FlowControlStreamReader`（`set_parser` 时挂上）按 `_low_water`/`_high_water`（字节数与块数两套水位）暂停/恢复 transport 的读取（`pause_reading`/`resume_reading`），防止慢消费者被快生产者淹没。
- `DataQueue`：协议层向应用层递消息的异步队列（`ResponseHandler` 继承它）。

### 服务器端

```
loop.create_server(Server.__call__)
 → connection_made → RequestHandler(protocol)
 → data_received → parser.feed_data() → (RawRequestMessage, StreamReader)
 → RequestHandler.start() → Application._handle(request)
 → 中间件洋葱（middleware 列表倒序包）
 → UrlDispatcher.resolve() → Route.handler
 → Response.write_eof() / StreamResponse.prepare() + write()
 → keep-alive：同一连接继续解析下一条请求
```

- `RequestHandler`（`web_protocol.py`）是 `asyncio.Protocol`：`data_received` → 解析 → `_handle`；`_resume_reading_if_drained` 在 body 读完后恢复读取；`keep_alive` 由 `Connection: close` / 协议版本决定。
- `Application`（`web_app.py`）：`router`（`UrlDispatcher`）、`middlewares`、`on_startup`/`on_cleanup` 信号、`_handle` 先跑中间件再 resolve。`web.py` 是所有公开符号的 re-export 门面。
- **路由**：`UrlDispatcher.add_route` → `Resource`（`PlainResource` 精确匹配 / `DynamicResource` `{name}` 与 `{name:\d+}` 正则）→ `Route`；`resolve()` 返回 `UrlMappingMatchInfo`（`match_info` 字典）。
- **响应**：`Response`（一次性 body）/ `StreamResponse`（`prepare()` 先发头，再 `write()` 流式发块，chunked 编码）/ `FileResponse`（`sendfile` 零拷贝）/ `WebSocketResponse`。

### 请求体 Payload（`payload.py`）

`Payload` 抽象基类 → `BytesPayload` / `StringPayload` / `JsonPayload` / `IOBasePayload` / `BufferedReaderPayload` / `AsyncIterablePayload` / `StreamReaderPayload`。`ClientSession._request` 里 `data=`/`json=` 先被包成 Payload 再交给 `ClientRequest`；`multipart.py` 的 `MultipartWriter` / `BodyPartReaderPayload` 是同一套抽象的扩展。

### 其他关键件

- **Cookie**：`cookiejar.py`（`CookieJar` / `DummyCookieJar`），按 RFC 6265 做域/路径/过期匹配；`ClientSession` 默认带 jar，`Set-Cookie` 在 `ClientResponse.start()` 后由 `update_cookies` 存入。
- **WebSocket**：客户端 `client_ws.py`（`ClientWebSocketResponse`）、服务端 `web_ws.py`；帧解析分 Python 版（`http_websocket.py`）与 Cython 版（`_websocket/reader_c.pyx`，mask 用 Cython）；`WSMsgType` 枚举。
- **追踪**：`tracing.py`（`TraceConfig` + `Trace`），`on_request_start` / `on_connection_create_start` / `on_request_chunk_sent` 等钩子，`_request` 里全程埋点。
- **测试工具**：`test_utils.py`（`TestServer` / `TestClient` / `AioHTTPTestCase`），用真实 loop + 随机端口起本地服务器，测试不用 mock socket。

## 构建踩过的坑（都已解决）

1. `pip install -e .` 先报“Install submodules when building from git clone”——`git submodule update --init`（llhttp）。
2. 接着 Cython 生成的 `.c` 文件缺失（`mask.c`、`_http_writer.c` 等）——`make cythonize`（需先 `pip install cython==3.3.2`）。
3. 再报 `llhttp.h: No such file or directory`——`make generate-llhttp`（Node 生成 `vendor/llhttp/build/c/`）。
4. 构建成功后 `import aiohttp` 仍需 `yarl` 等运行时依赖——`pip install -e ".[speedups]"` 一次装齐。
5. 上游测试的 `pytest.ini` 自带 `-p no:aiohttp`；若用 `-o addopts=` 覆盖会丢掉它，导致 `pytest_aiohttp.plugin` 重复注册报错——跑上游测试时不要覆盖 addopts。

## 测试结果（全部实测）

### 自写验证：17 项，0 失败

`35-aiohttp/test_aiohttp_verify.py`（`pytest.ini` 设 `asyncio_mode = auto`，本地 127.0.0.1 服务器，零联网），17 个测试函数：

| 组 | 覆盖 |
|---|---|
| GET/POST | JSON 回显、查询参数、自定义头往返 |
| 会话 | CookieJar 持久化（set-cookie → 下次请求带上）、session 关闭状态 |
| 重定向 | 302 跟随、`history` 含 302 |
| 流式 | `iter_chunked` 分块读完 5 个 chunk |
| 超时 | 2s 慢接口 + `total=0.3` 抛 `asyncio.TimeoutError` |
| 上传 | 64 KiB + tail 原样到达服务端 |
| 压缩 | gzip 响应自动解压 |
| 路由 | `{name}` / `{id:\d+}` 路径参数、非法路径 404 |
| WebSocket | 文本/二进制回显 |
| 连接池复用 | **两次顺序请求服务端看到同一客户端端口**（同一条 TCP 连接）；新 session 则换端口 |
| 并发 | 20 路 `gather` 全 200 |
| 响应 | `text()` 可重复读 |

### 上游测试（精选子集，16 个测试文件，共 3,272 通过）

| 文件组 | 结果 |
|---|---|
| `test_client_session.py`、`test_client_request.py`、`test_client_response.py`、`test_http_parser.py`、`test_streams.py` | **1,893 passed，10 skipped，3 xfailed** |
| `test_client_functional.py`、`test_web_functional.py`、`test_web_websocket_functional.py`、`test_client_ws_functional.py` | **601 passed，39 skipped，1 xfailed，2 failed** |
| `test_connector.py`、`test_multipart.py`、`test_cookiejar.py`、`test_web_protocol.py`、`test_client_proto.py` | **411 passed，16 skipped，1 xfailed，1 failed**（见下） |
| `test_cookiejar.py`、`test_web_urldispatcher.py`、`test_web_request.py`（补跑） | **367 passed，3 failed**（见下） |

**失败定性（全部不是库 bug）：**

1. `test_client_functional.py::test_aiohttp_request_ctx_manager_not_found`、`test_request_conn_error`——沙箱拦截外网 TCP，egress 代理把 DNS 失败变成 `Bad status line: b'muse: Other TCP connections is turned off for this`。环境问题。
2. `test_multipart.py::test_body_part_reader_payload_write`——**上游测试本身的 bug**，已定位并复现：测试在 Python ≥ 3.12 分支用 `mock.create_autospec(AbstractStreamWriter, write=write, spec_set=True, instance=True)`，但 `create_autospec` 的 kwargs 对 spec 方法无效（实测 `writer.write is write` 为 `False`，仍是 `AsyncMock`），写出的数据被 mock 吞掉，断言 `len(output) == 0`。用 `writer.write.side_effect = write` 重写同一逻辑，`BodyPartReaderPayload.write` 完整输出 1,000,000 字节（deflate 解压后），库行为正确。复现脚本见 `/tmp/repro_multipart.py`、`/tmp/repro2.py`、`/tmp/repro3.py`（临时文件，未入仓）。
3. `test_web_urldispatcher.py` 3 个 `*_without_read_permission`——本机以 root 运行，chmod 000 的文件仍可读，返回 200 而非 403。与 #13 sqlite 的 2 个失败同类（root 绕过权限位）。
4. `test_cookiejar.py` 首次收集报错 `No module named 'freezegun'`——测试依赖缺失，补装后通过。

## 与 requests / httpx 的取舍对照

| 维度 | requests（#21） | httpx | aiohttp（#35） |
|---|---|---|---|
| 并发模型 | 同步阻塞，一请求一线程 | 同步 + 异步双 API | **纯异步**，单事件循环扛数千连接 |
| 连接池 | urllib3 池 | httpcore 池 | 自研 `TCPConnector`（键分桶 + 限流 + 排队） |
| 服务端 | 无 | 无 | **内置完整 Web 服务器**（路由/中间件/WebSocket） |
| 流式 | `iter_content` | `aiter_bytes` | `StreamReader` + 背压水位 |
| 适用 | 脚本、简单调用 | 同步/异步都要 | 高并发客户端、异步服务、长连接/WebSocket |

**对纯软件方向的价值**：自研下载器要“常驻 + 高并发 + 断点续传”时，aiohttp 是比 requests 更合适的底座——`TCPConnector` 的限流/复用、`StreamReader` 的背压、`ClientSession` 的 Cookie/超时/重定向、服务端的 `StreamResponse` 都是可直接照抄的清单；与 #16 curl（C 库优先）、#20 aria2（引擎优先）、#21 requests（人优先）对照，aiohttp 是“异步优先”的第四种形状。

## 记录位置

- 实验记录：[github-lab/35-aiohttp/README.md](sandbox://github-lab/35-aiohttp/README.md)
- 自写验证：[github-lab/35-aiohttp/test_aiohttp_verify.py](sandbox://github-lab/35-aiohttp/test_aiohttp_verify.py)（17/17）+ `pytest.ini`（`asyncio_mode = auto`）
- 克隆：`github-lab/aiohttp/`（`--depth 1`，commit `719cbef`，子模块 llhttp 已补全）
- venv：`github-lab/35-aiohttp/.venv`（Python 3.12.3，可编辑安装 + Cython 扩展 + pytest/pytest-aiohttp/pytest-asyncio/freezegun）
- 台账：[github-lab/PROGRESS.md](sandbox://github-lab/PROGRESS.md)（已更新为 25/100，下一个 #36 TheAlgorithms/Python）

**约束遵守**：只做了本地克隆、阅读、测试、记录；没注册 GitHub 账号、没推送、没提 issue/PR、没做任何需登录的操作；没发邮件。

## 诚实缺口

- 上游只跑了 14 个测试文件，完整套件（86 个文件，含 autobahn/dev_mode/internal）没跑。
- `resolver.py` 的 aiodns 路径、`client_middleware_digest_auth.py`、`worker.py`（gunicorn worker）、`web_fileresponse.py` 的 sendfile 细节只扫了结构。
- 没测 HTTPS/TLS 真实握手（只有指纹校验的单元测试）、没测 HTTP/2（aiohttp 不支持）、没跑性能基准、没跑 `AIOHTTP_NO_EXTENSIONS=1` 纯 Python 模式全量测试。
- `test_body_part_reader_payload_write` 的上游测试 bug 未向 aiohttp 提 issue（按既定规矩，不提 issue/PR）。
