# #21 psf/requests —— Python HTTP 库（给人用的 HTTP）

- **仓库**：https://github.com/psf/requests
- **版本**：2.34.2，commit `76dfda3`（2026-12-11 克隆，`--depth 1`）
- **许可证**：Apache-2.0（`LICENSE` 原文确认）
- **Star**：54,888（队列 2026-12-11 查询值）
- **语言**：Python；`src/requests/` 共约 6,394 行，零业务依赖，只依赖 urllib3 / charset_normalizer（或 chardet）/ idna / certifi
- **克隆**：`github-lab/requests/`
- **自写验证**：`21-requests/test_requests_verify.py`（本地回环服务器 `21-requests/server.py`，零联网），**196 项检查，0 失败**（两次重跑一致）
- **上游测试**：`pytest tests/`，**606 passed，13 failed，15 skipped，1 xpassed**（约 105 秒）

## 测试结果

### 上游套件：606 通过，13 失败——全是环境问题，不是库 bug

| 失败 | 原因（已核实） |
|---|---|
| ~~8× `test_lowlevel.py::test_use_proxy_from_environment`（socks5 环境变量）~~ **已补（2026-12-13）** | 原因为本机没装 PySocks，`urllib3.contrib.socks` 导入失败，requests 的 `SOCKSProxyManager` 桩直接抛 `InvalidSchema("Missing dependencies for SOCKS support.")`，而不是测试期望的 `ConnectionError`。补跑：在 `21-requests/.venv` 装 `requests[socks]`（PySocks 1.7.1）+ pytest 9.2.0/pytest-httpbin 2.1.0，清代理变量后单跑该用例，**8/8 通过**（4.60 秒）。旧结论成立：确为缺依赖，非库 bug。 |
| `test_requests.py::TestRequests::test_proxy_error`、`TestTimeout::test_connect_timeout[×2]`、`test_total_timeout_connect[×2]` | 沙箱禁直接 TCP：连 10.255.255.1 / 假代理时底层报 `PermissionError: Operation not permitted` 或 `BadStatusLine: muse: Other TCP connections is turned off`，到不了 urllib3 的超时/代理错误分支 |

环境准备（为跑上游套件，本机新装的，都记下来）：`pip install --break-system-packages pytest charset_normalizer "pytest-httpbin==2.1.0" "httpbin~=0.10.0" trustme pytest-cov`，得 pytest 9.2.0。沙箱 pip 能联网，这次没走离线。

### 自写验证：196 项，0 失败（本地 127.0.0.1 服务器）

分两组。A 组（纯准备/数据结构，不联网）：`prepare_url` 的参数合并、百分号编码、IDNA、缺 scheme/host 的错误；`prepare_body` 的表单/JSON/原始串/多部分/流式/文件型六种形态与 Content-Length/Transfer-Encoding 规则；头校验、Basic/Digest 认证准备、Cookie 头生成；`CaseInsensitiveDict`、`LookupDict`（`codes`）、`merge_setting`/`merge_hooks`、`super_len`、`requote_uri`、编码推断、`parse_header_links`、`guess_json_utf`、`select_proxy`、`should_bypass_proxies`、`urldefragauth`、默认请求头；hooks 注册/注销；`RequestsCookieJar` 的 dict 接口；`Response.json()`/`.text`/`.iter_content`/`.iter_lines`/`raise_for_status`/pickle。

B 组（真实发请求，对本地服务器）：GET/POST/表单/JSON/字节体、多部分上传、Session 的 Cookie 持久化（顶层 `requests.get()` 每次新建 Session，不持久）、Session 头/参数/认证合并（含 `None` 删键）、Basic 与 Digest 认证端到端（Digest 两次请求：401 拿 challenge 再算响应，第二次复用 nonce 不再 401）、重定向链（301/302/303 变 GET、307/308 保持 POST 与 body、fragment 保留、跨主机剥离 Authorization、`TooManyRedirects`、`allow_redirects=False` 时 `Response.next`）、`HTTPAdapter(max_retries=Retry(total=3, status_forcelist=[500]))` 对 500 两次后 200 的重试（默认 adapter 不重试）、读超时与连接拒绝、流式下载（1 MiB 分块、`iter_lines`、流消费后 `.content` 抛 `RuntimeError`）、响应钩子、自定义 adapter（`mock://` 挂载、前缀最长优先）、Range 206、gzip 自动解压、latin-1 编码、`Link` 头解析、`raise_for_status`、HEAD、307 下文件体倒带重发、连接池复用（同一 host 只有一个 pool）。

### 修测试时钉死的实测边角（全是我测试写错，查源码纠正的）

1. **`merge_hooks` 不拼接钩子列表**：`merge_setting` 是浅层 dict 更新，请求级的 `{"response": [...]}` 整个替换掉会话级的同名列表；只有请求级为空列表时才保留会话级钩子。文档说“Properly merges”是骗人的——只修了空列表那个坑。
2. **头名校验只拦行首空白/`:`/回车换行**：`_VALID_HEADER_NAME_RE_STR = ^[^:\s][^:\r\n]*$`，名字中间的空格（如 `"X Bad"`）能通过 requests 自己的校验。
3. **`guess_json_utf` 返回小写**：`utf-8-sig`/`utf-16`/`utf-32`，不是大写。
4. **302 会丢掉 body，所以倒带错误只在 307/308 出现**：302/303/301 跟进前先 purge `Content-Length`/`Content-Type`/`Transfer-Encoding` 并把 `body` 置 `None`，倒带检查直接短路；`UnrewindableBodyError` 只在 body 被保留的 307/308 上触发（已用 `tell()` 抛 `OSError` 的文件体实测）。
5. **无 scheme 的 URL，`Session.send()` 抛 `InvalidSchema` 而不是 `MissingSchema`**：`get_adapter()` 先按 `http://`/`https://` 前缀找 adapter，找不到就抛；`prepare_url()` 的 `MissingSchema` 只在直接 `Request.prepare()` 时出现。
6. **测试服务器自己的两个坑**（与库无关）：`BaseHTTPRequestHandler` 一个实例服务同一 keep-alive 连接上的所有请求，`_cached_body` 和 `_head_only` 必须每个请求开头复位，否则第二个请求读到第一个请求的缓存/HEAD 标志——复现过一次真卡死（307 跟进请求的响应体被 HEAD 标志吞掉）。另外重定向/错误响应前必须先读掉请求体，否则未读字节会污染连接池里的下一个请求。
7. **`cookiejar_from_dict` 的 cookie 域是 `""`**：`list_domains()` 得 `[""]`，不是 `[]`。
8. **字符检测库的优先级是 chardet 在先**：`compat._resolve_char_detection()` 先试 `chardet` 再试 `charset_normalizer`，两者都装时 `apparent_encoding` 走 chardet。

## 核心理解

**一句话：requests 不是“发 HTTP 的函数”，而是四层分工 + 一套“把所有东西都变成可替换部件”的组装术——`api` 只是薄壳，`Session` 管合并与状态，`PreparedRequest` 是定稿的字节契约，`HTTPAdapter` 把契约交给 urllib3 的连接池；认证、钩子、Cookie、代理、重试全部做成调用点上可插拔的部件。**

### 分层与数据流

```
requests.get/post/...          # api.py：每次新建 Session，用完即关
  └─ Session.request()         # sessions.py：建 Request → prepare_request 合并会话设置
       ├─ Request.prepare()    # models.py：Request（用户意图）→ PreparedRequest（定稿）
       ├─ Session.send()       # 选 adapter → 发 → 跑 response 钩子 → 存 Cookie → 跟重定向
       │    └─ HTTPAdapter.send()  # adapters.py：连接池取连接 → urllib3 urlopen
       └─ Response             # models.py：惰性 content/text/json + history
```

- **Request vs PreparedRequest 是全库最关键的切分**：`Request` 是“用户想发什么”（方法、URL、data/json/files/params/auth/cookies/hooks 都还是 Python 对象）；`PreparedRequest.prepare()` 按固定顺序定稿——`prepare_method → prepare_url → prepare_headers → prepare_cookies → prepare_body → prepare_auth → prepare_hooks`，auth 必须在最后（OAuth 这类认证要基于完整请求签名）。定稿后 `body`/`headers`/`url` 就是将要上线的精确字节；`PreparedRequest.copy()` 是重定向时复制-改写的基础，`_body_position` 也跟着复制。
- **`prepare_url` 的活**：urllib3 的 `parse_url` 拆解 → 无 scheme 抛 `MissingSchema`、无 host 抛 `InvalidURL`、通配符/`*` 开头的主机抛 `InvalidURL` → 非 ASCII 主机走 IDNA（`idna.encode(uts46=True)`）→ 空 path 补 `/` → `params` 编码后拼到已有 query 后面 → `requote_uri` 做一次“先解开非保留字符、再重编码非法字符”的归一化。非 HTTP scheme（如 `mailto:`）直接原样放过。
- **`prepare_body` 的六条路**：`json`（`allow_nan=False`，NaN 直接变 `InvalidJSONError`）→ 可迭代流式体（无长度则 `Transfer-Encoding: chunked`，有 `tell()` 就记 `_body_position` 供重定向倒带）→ `files` 走 `_encode_files`（2/3/4 元组、urllib3 的 `encode_multipart_formdata`）→ dict/list 走 `_encode_params`（`urlencode(doseq=True)`，`None` 值跳过）→ 原始 str/bytes 原样。`prepare_content_length` 用 `super_len` 算长度：`__len__` → `.len` → `fileno` + `fstat`（文本模式打开要告警）→ `seek/tell` 量长度；算不出就 0，走 chunked。GET/HEAD 不补 `Content-Length: 0`，其他方法没 body 也补 0。
- **`Response` 是惰性的**：`_content = False` 表示“还没读”，`.content` 第一次访问才把 `raw` 流读光（`iter_content(CONTENT_CHUNK_SIZE)`，10 KiB 一块）；`stream=True` 时不预读，`iter_content` 直接从 `raw.stream(chunk_size, decode_content=True)` 抽，读完置 `_content_consumed`；流读完后再碰 `.content` 抛 `RuntimeError`（已消费）。`.text` 的编码链：响应头 `charset` → `text/*` 默认 ISO-8859-1 → `application/json` 默认 UTF-8 → 否则 `apparent_encoding`（chardet/charset_normalizer 猜）。`.json()` 先对 `>3` 字节且无编码声明的体用 `guess_json_utf` 判 BOM（UTF-8/16/32），失败再走 `.text`。`__bool__`/`ok` 就是 `status_code < 400`，不是“等于 200”。`__getstate__`  pickle 前先读光内容，`raw` 置空。

### Session：合并、重定向、Cookie

- **合并规则只有一条：请求级赢，会话级补**。`merge_setting`：任一为 `None` 取另一方；都是 dict 则会话级打底、请求级覆盖，值为 `None` 的键删掉（这就是“传 `X: None` 删会话头”的机制）；非 dict 直接取请求级。`merge_hooks` 同理但只对 `response` 事件做空列表保护——见边角 1。
- **Session 的状态就是三样**：`headers`（默认 `User-Agent: python-requests/2.34.2`、`Accept-Encoding: gzip, deflate, br`、`Accept: */*`、`Connection: keep-alive`）、`cookies`（`RequestsCookieJar`）、`adapters`（默认 `https://`/`http://` 各挂一个 `HTTPAdapter`）。`trust_env=True` 时每次请求还从环境读代理（`REQUESTS_CA_BUNDLE`/`CURL_CA_BUNDLE` 影响 `verify`）、从 `~/.netrc` 读认证。
- **重定向是生成器**（`resolve_redirects`）：先 `resp.content` 消费掉原响应的 socket 再放回池；`history` 攒满 30（`DEFAULT_REDIRECT_LIMIT`）抛 `TooManyRedirects`；相对 Location 用 `urljoin` 接、空 fragment 继承上一个；非 307/308 时方法重写（303 一律 GET、302 一律 GET、301 仅 POST 变 GET——“按浏览器做的，不是按标准做的”）、body 与三个头一并 purge；`should_strip_auth` 跨主机/跨 scheme/跨端口就删 `Authorization`（http→https 标准端口例外）；`rebuild_proxies` 按 `NO_PROXY` 重算代理；body 能倒带才 `rewind_body`，倒不动（`_body_position` 是 `object()` 哨兵）抛 `UnrewindableBodyError`。`allow_redirects=False` 时 `Response.next` 给出下一跳的 `PreparedRequest`。
- **Cookie 是 stdlib cookielib 的桥**：`extract_cookies_to_jar` 用 `MockRequest`/`MockResponse` 把 `PreparedRequest` 和 urllib3 响应伪装成 `urllib.request` 的对象，交给 `CookieJar.extract_cookies`；`get_cookie_header` 反向用 `add_cookie_header` 生成 `Cookie` 头。`RequestsCookieJar` 在 `CookieJar` 之上再套一层 `MutableMapping`，所以能当 dict 用（`jar["name"]`、`get_dict()`、`list_domains()`）。

### Adapter 与 urllib3：连接池是唯一的有状态层

- `HTTPAdapter` 默认 `pool_connections=10, pool_maxsize=10, pool_block=False, max_retries=Retry(0, read=False)`——**默认不重试**，连 DNS 失败都不重试；要重试得显式挂 `Retry(total=…, status_forcelist=[…])`。`init_poolmanager` 建一个 urllib3 `PoolManager`；`get_connection_with_tls_context` 按（scheme, host, port）+ TLS 参数（`verify`/`cert`）从池里取连接，代理走另一套 `proxy_manager` 缓存；`cert_verify` 按 `verify` 是 `True`/`False`/路径分别设 `CERT_REQUIRED`/`CERT_NONE`/`ca_certs`，找不到 CA bundle 直接 `OSError`。
- `send()` 的翻译表：requests 的异常全是 urllib3 异常的转写——`ProtocolError/OSError → ConnectionError`、`MaxRetryError(ConnectTimeoutError) → ConnectTimeout`、`ResponseError → RetryError`、`ProxyError → ProxyError`、`SSLError → SSLError`、`ReadTimeoutError → ReadTimeout`。`timeout` 浮点或 `(connect, read)` 元组翻译成 urllib3 的 `Timeout(connect=…, read=…)`；`chunked = body 不是 None 且无 Content-Length`。`build_response` 把 urllib3 响应包成 `Response`：状态码、大小写不敏感头、`get_encoding_from_headers` 定编码、`raw` 直挂、`extract_cookies_to_jar` 收 Cookie。
- **扩展点就是 `mount()`**：`Session.adapters` 是 `OrderedDict`，按前缀长度降序排，`get_adapter` 第一个前缀匹配的赢；自定义 `BaseAdapter` 子类只要实现 `send()`/`close()` 就能接管任意 scheme（自测里 `mock://` 实测通过）。`BaseAdapter` 本身就是个接口，`send`/`close` 全是 `NotImplementedError`。

### 认证：可调用对象 + Digest 状态机

- 认证就是“一个可调用对象，拿 `PreparedRequest` 改完还回来”：`HTTPBasicAuth.__call__` 只写一行 `Authorization: Basic base64(user:pass)`（latin1 编码，非 str 的用户名/密码先告警再 `str()`，为兼容留着，3.0 要删）；`auth` 是二元组时 `prepare_auth` 自动包成 `HTTPBasicAuth`；URL 里带 `user:pass@` 的先由 `get_auth_from_url` 抽出来。
- `HTTPDigestAuth` 是个小状态机：第一次请求不带认证，靠注册的 `response` 钩子 `handle_401` 收到 401 后解析 `WWW-Authenticate`、算 `response = MD5(HA1:nonce:nc:cnonce:qop:HA2)`、复制请求重发（`num_401_calls < 2` 防循环）；状态（`last_nonce`/`nonce_count`/`chal`）放 `threading.local` 里按线程隔离；nonce 复用时下次请求直接预发认证头（`nc` 递增、`cnonce` 用时间+随机数拼 SHA1 截 16 位）。`handle_redirect` 在重定向时把计数器重置。

### 杂项与小结构

- `CaseInsensitiveDict`：内部 `OrderedDict[lower_key → (原大小写 key, value)]`，查改删全走小写，迭代保留最后一次写入的大小写；相等比较走 `lower_items()`。
- `LookupDict`（`codes`）：`__getitem__` 读 `__dict__`，缺失返回 `None` 而不是抛错，所以 `codes.teapot == 418`、`codes["no_such_code"] is None`。
- `hooks` 只有一个事件：`response`。`dispatch_hook` 依次调，钩子返回非 `None` 才替换数据。
- 异常谱系（`exceptions.py`）：根是 `RequestException(IOError)`，带 `response`/`request` 两个属性；`ConnectTimeout` 同时继承 `ConnectionError` 和 `Timeout`（多继承的那个）；`MissingSchema`/`InvalidSchema`/`InvalidURL` 还继承 `ValueError`。
- `packages.py` 把 `urllib3`/`idna` 重导出为 `requests.packages.*`，`certs.py` 的 `where()` 指到 certifi 的 CA bundle；`help.py` 打印版本/平台信息供报 bug 用。

## 对纯软件方向的价值（自研下载器对照）

- **API 形状的范本**：顶层 `requests.get/post(...)` 一行调用（每次新建 Session）、`Session` 复用连接与状态、`PreparedRequest` 定稿后可复发/可改写——自研下载器照抄这三层，就能同时做到“随手调”和“常驻管理”。
- **可直接照抄的清单**：会话级与请求级设置的合并规则（含 `None` 删键）；重定向的方法重写表与跨主机剥认证；`Retry(total, status_forcelist, backoff_factor)` 的重试分层（连接失败才重试、已发出的请求不重试）；`(connect, read)` 双超时；`_body_position` + `rewind_body` 的重发机制；`Transfer-Encoding: chunked` 与 `Content-Length` 的二选一；`Response` 的惰性内容与流式 `iter_content`；`mount()` 前缀路由的扩展点。
- **与 #16 curl、#20 aria2 的对照**：curl 是“库优先”（easy/multi + 回调），aria2 是“引擎优先”（RequestGroup + Command + 事件循环），requests 是“人优先”（Session + PreparedRequest + Adapter 三层，每层只做一件事，部件全可换）。三者合起来，自研下载器该有的层次已经齐了：传输层（curl 的形状）、引擎层（aria2 的形状）、用户层（requests 的形状）。

## 诚实缺口

- ~~没测 SOCKS 代理（本机无 PySocks，上游 8 个相关用例也因此失败）~~ **已补（2026-12-13）**：venv 装 PySocks 1.7.1 后上游 8 个 socks5 环境变量用例 8/8 通过（见上表；注：仍是假代理连接失败路径，未测真实 SOCKS 服务器转发）；没测 HTTPS/TLS 校验路径（没搭本地 CA，`verify` 只在 `cert_verify` 代码层读过）；没测 `~/.netrc` 与环境代理变量的端到端（只在 `should_bypass_proxies`/`resolve_proxies`/`select_proxy` 做了单元级验证）。
- `certs.py`、`packages.py`、`help.py`、`_types.py` 只扫了结构；`cookies.py` 的 `MockRequest`/`MockResponse` 与 `create_cookie`/`morsel_to_cookie` 没逐行读；`utils.py` 的 `get_encodings_from_content`（已标 3.0 删除）只读了声明。
- 自写验证的服务器不解析 chunked 请求体（只读 `Content-Length` 的字节），流式上传体的端到端只覆盖到“发出 + 服务器收到”这一层；没测超大文件上传、没测 `Session` 本身的 pickle。
- 上游 13 个失败全是环境原因（见上表），不是库的问题；其中 8 个 SOCKS 已于 2026-12-13 补跑通过，剩 5 个；但 `test_proxy_error` 等 5 个失败里沙箱代理的干扰没法在本机排除，结论是“按上游测试意图应通过”，留待有直连网络的环境复核。
