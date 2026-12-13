# #34 httpie/httpie — 人性化命令行 HTTP 客户端

- **仓库**：https://github.com/httpie/httpie
- **版本**：3.2.4，commit `5b604c3`，BSD-3-Clause，Star 38,834（队列核实）
- **语言**：Python，`httpie/` 约 6,601 行（不含测试）
- **完成日期**：2026-12-11
- **进度**：23/100 → **24/100**，下一个做 #35 aio-libs/aiohttp

## 一句话理解

HTTPie 不是“curl 的 Python 翻版”，而是一套**把 HTTP 请求写成自然语言**的命令行工具——分隔符语法（`:` 头、`==` 查询、`=` JSON 数据、`:=` 原始 JSON、`@` 文件）把请求拼装变成一行直觉命令，背后是“argparse 声明式定义 → 请求项解析 → requests 发送 → 流式输出处理”四段流水线；它自己不发 HTTP（交给 requests/urllib3），只负责**让人写得舒服、看得清楚**：默认 JSON、默认着色、默认美化、默认会话持久化。

## 测试结果（全部实测）

### 上游测试：1,001 通过、17 失败、4 跳过、4 xfailed

`pytest tests/`（排除 Windows 专属），约 150 秒。17 个失败**全部是环境问题，不是库 bug**：

| 失败 | 原因 |
| --- | --- |
| 8 个 chunked 测试（`test_uploads.py` ×7、`test_tokens.py::test_verbose_chunked`） | 需要远程 pie.dev（pytest-httpbin 不支持 chunked 请求），沙箱无直连外网 |
| 4 个 `test_cookie_on_redirects.py` + 1 个 `test_sessions.py::test_secure_cookies_on_localhost` | 用到 `remote_httpbin`（pie.dev），同上 |
| `test_config.py::test_config_file_inaccessible` | 本机以 root 运行，chmod 000 的配置文件 root 照样能读，测试预期的“cannot read”没出现（与 #13 sqlite 的 root 权限问题同类） |
| `test_output.py::TestQuietFlag::test_double_quiet_on_error` | 沙箱走 egress 代理，DNS 失败表现为 ProxyError 而非 gaierror，错误文案不同 |
| 2 个 big5 编码检测 | 本机 charset 检测库把 Big5 样本误判成韩文编码，库版本/环境问题 |

### 自写验证：52 项，0 失败

`34-httpie/test_httpie_verify.py`（14 个测试函数，本地 127.0.0.1 服务器 + 进程内调用 `httpie.core.main()`，零联网），约 3 秒：

- **CLI 解析**：`KeyValueArgType` 十种分隔符（`:`、`==`、`=`、`:=`、`[b]` 嵌套、`@` 文件上传、`;` 空头、转义分隔符、无分隔符报错）
- **请求项**：`RequestItems.from_args`——多值头、查询参数、JSON/原始 JSON 数据、文件上传元组、`=@` 嵌文件内容、嵌套 JSON 分组
- **嵌套 JSON**：`a[b]=1`、`a[]=1`、`a[b][c]=x` 的解释
- **端到端**：GET/查询/自定义头/默认 UA、POST JSON 与 form、Basic 认证成功与 401、无 `--follow` 不跟随重定向、`--follow` 跟随、`--check-status` 下 404 退出码 4、`--print` 只头/只体、`--pretty=none` 无 ANSI、`--offline` 只打印请求不发送、`--verbose` 显示请求、gzip 自动解压、下载到文件、断点续传（截断 400 字节后 `--continue` 补全 1024 字节）、会话文件保存与复用
- **下载工具函数**：`parse_content_range`（合法/带 `*`/5 种非法）、`filename_from_url`（带扩展名/按 Content-Type 补扩展名）、`filename_from_content_disposition`（引号、路径剥离）、`get_unique_filename`（`a.txt` → `a.txt-1`，后缀追加在文件名末尾）
- **格式化器**：JSONFormatter 按键排序 + 4 空格缩进；转换器是**纯插件扩展点**（core 自身不带任何 converter，`Conversion.get_converter` 恒返回 None）
- **其他**：退出码映射（404→4XX、500→5XX、200→0）、Basic/Digest 认证插件、会话保存/加载往返（须经 `update_headers`，运行时头存在 `_headers` 而非 dict 项）

**修测试时钉死的实测边角（全是我测试写错，查源码纠正的）：**

1. `a[b]=1` 的分隔符是 `=`、键是 `a[b]`，嵌套解释发生在 `RequestItems.from_args` 之后，不是解析期。
2. `HTTPHeadersDict` 是 `CIMultiDict`，取多值用 `getall`，没有 `getlist`。
3. `get_unique_filename` 的后缀追加在**整个文件名末尾**（`a.txt-1`），不是扩展名前。
4. 401 不加 `--check-status` 时退出码是 0——只有 `--check-status` 或 `--download` 才把 HTTP 状态映射成退出码。
5. `--offline` 打印的是请求，请求行里就有 `HTTP/1.1`，断言“无 HTTP/1.1”是错的；应断言无 `200 OK`。
6. `Session.headers` 是配置字典项（`self['headers']`），运行时头在 `self._headers`；写会话头要用 `update_headers()`。
7. `JSONFormatter` 构造时必须传 `format_options`（含 `json.format/sort_keys/indent`）和 `explicit_json`。

## 核心理解

### 四段流水线

```
命令行 ──► ParserSpec/argparse ──► RequestItems ──► requests ──► 输出流
          (definition.py)        (requestitems.py)  (client.py)  (output/)
```

1. **解析（`cli/definition.py`，956 行）**：不用手写 argparse 调用，而用自研的 `ParserSpec` 声明式 DSL——`options.add_group(...)` + `add_argument(...)` 描述 100+ 个选项（含 `Qualifiers.OPTIONAL/ZERO_OR_MORE`），`to_argparse()` 再翻成标准 argparse；每个 `--OPTION` 自动配一个 `--no-OPTION` 反向开关。`ParserSpec.finalize()` 还负责生成 man page 提示。
2. **请求项（`cli/requestitems.py`）**：分隔符是类型系统——`:` 头、`==` 查询、`=` JSON 数据、`:=` 原始 JSON、`=@` 嵌文件内容、`@` 文件上传、`[key]` 嵌套 JSON。`KeyValueArgType` 先分词（反斜杠转义的分隔符不算），再按“最早出现、最长优先”挑分隔符；`RequestItems.from_args` 按分隔符查表分发到 11 个处理函数，JSON 模式下先把嵌套项抽出来统一解释成 dict。文件上传值是 `(basename, fileobj, mime)` 三元组，mime 由 `mimetypes` 猜。
3. **发送（`client.py`，400 行）**：`collect_messages()` 是生成器——先产出 `PreparedRequest`（让调用方先打印请求），再 `session.send()`，重定向时循环产出后续请求/响应（`--all` 才产出中间响应）。`make_request_kwargs` 负责定稿：默认头（`User-Agent: HTTPie/x.y.z`、JSON 时 `Accept: application/json, */*;q=0.5`）、JSON 序列化、multipart 拼装；`transform_headers` 修 requests 的两个坑（OPTIONS 方法误删 Content-Length、多值头被 requests 合并丢顺序）。`build_requests_session` 挂自定义 adapter（`HTTPieHTTPSAdapter` 管 TLS 版本/密码套件）+ 插件 transport。
4. **输出（`output/`）**：`BaseStream.__iter__` 是“头 → 体 → 元数据”三段；`RawStream` 原样流式，`EncodedStream` 按编码解码并压制二进制，`PrettyStream`/`BufferedPrettyStream` 走格式化；`Formatting` 按组调用插件链（JSONFormatter 排序缩进、HeadersFormatter、ColorFormatter 用 pygments 词法着色、XMLFormatter）。二进制体在终端下被压制成提示框（`BINARY_SUPPRESSED_NOTICE`），只在重定向/下载时才放行。

### 其余关键机制

- **错误处理（`core.py: raw_main`）**：解析错误、Ctrl-C、超时、重定向过多、连接错误（gaierror 时按 errno 给人话提示：DNS 挂了 vs 域名不存在）、其余异常分层映射到 `ExitStatus`（0/1/2/3/4/5/6…）；`--debug` 打印版本与环境，`--traceback` 才重新抛出。
- **会话（`sessions.py`，322 行）**：JSON 文件持久化（`config/sessions/<host>/<name>.json`），存 headers/cookies/auth；写时过滤 `Content-`/`If-` 前缀头与默认 UA，`Cookie` 头拆进 cookie jar；读时兼容 v3.1/v3.2 两种旧格式（`legacy/`）。匿名会话（名字含路径分隔符）直接用路径当文件。
- **下载（`downloads.py`，377 行）**：`--download` 强制 `--follow`；`pre_request` 设 `Accept-Encoding: identity`（防压缩干扰续传），`--continue` 时按已有文件大小发 `Range`；`parse_content_range` 用正则严格校验 `bytes first-last/length`（首字节必须等于续传起点、末字节必须等于总长-1）；文件名优先级 Content-Disposition > URL 路径 > `index`，按 Content-Type 补扩展名，`get_unique_filename` 追加 `-N`；进度条是 Rich（`output/ui/rich_progress.py`），无总大小时退化成状态行。
- **插件（`plugins/`）**：四类插件——Auth（Basic/Digest/Bearer 内置）、Formatter（Headers/JSON/XML/Color 内置）、Converter（**core 不带**，纯扩展点）、Transport（挂 requests adapter）。注册表用 entry point（`httpie.plugins.{auth,formatter,converter,transport}.v1`）发现第三方插件；`PluginManager.load_installed_plugins` 在 `raw_main` 开头加载。
- **上传（`uploads.py`，269 行）**：请求体是惰性流——文件/stdin/生成器都包成带回调的迭代器（边读边回显到 stdout 当 `--print=Hb` 时）；`--compress` 时 gzip 压缩；chunked 传输用 `Transfer-Encoding: chunked`。
- **配置（`config.py`）**：`~/.config/httpie/config.json`，`default_options` 会前置拼进每次命令行；`--debug` 打印 `repr(env)` 与插件表。

### 与 curl（#16）、requests（#21）的取舍对照

| | curl | requests | httpie |
|---|---|---|---|
| 定位 | 传输引擎（库优先） | 人用 HTTP 库（API 优先） | 人用 HTTP **命令行**（CLI 优先） |
| 发 HTTP | 自研 multi 状态机 | urllib3 连接池 | **不发**，直接调 requests |
| 核心资产 | easy/multi + 回调 | Session/PreparedRequest/Adapter | 分隔符语法 + 输出处理 + 会话 |
| 适用 | 嵌入任何程序 | 写 Python 程序调 API | 终端里手工调 API、调试、演示 |

三层合起来，传输层（curl）、库层（requests）、人机层（httpie）的形状已经齐了。

### 对纯软件方向的价值

自研下载器/工具的 CLI 层现成答案：分隔符即类型系统的请求项语法、声明式 ParserSpec（选项即数据）、“请求先产出再发送”的生成器式主循环、输出流三段式（头/体/元数据）、Content-Range 严格校验 + 文件名三级回退的下载器、会话 JSON 持久化 + 旧格式兼容。`--offline`（只构建不发送）是调试 CLI 的极佳模式。

## 诚实缺口

- 上游只跑了全量套件一次：1,001 通过，17 个失败已逐个定性为环境问题（见上表），未在有外网/非 root 环境下复核。
- `test_windows.py` 未跑（非 Windows 环境）。
- `cli/definition.py` 的 100+ 选项只读了结构与关键组，未逐项核对默认值；`argparser.py`（613 行，自定义 `HTTPieArgumentParser`）只扫了结构。
- `output/streams.py` 的 `PrettyStream`/`BufferedPrettyStream` 与 `output/ui/` 的 Rich 进度显示只确认了入口，未逐行读完。
- `internal/`（后台更新检查、守护进程）与 `manager/`（插件管理器 CLI）只扫了结构。
- 没测 HTTPS/TLS 校验路径（本地服务器是 HTTP）、没测 SOCKS 代理、netrc、客户端证书。
- 没跑性能基准，没跑类型检查。

## 记录位置

- 实验记录：[github-lab/34-httpie/README.md](sandbox://github-lab/34-httpie/README.md)
- 自写验证：[github-lab/34-httpie/test_httpie_verify.py](sandbox://github-lab/34-httpie/test_httpie_verify.py)（14 个测试函数、52 项检查，全过）
- venv：`github-lab/34-httpie/.venv`（可编辑安装 + pytest/pytest-httpbin/pytest-mock/responses）
- 克隆：`github-lab/httpie/`（`--depth 1`，commit `5b604c3`）
- 台账：`github-lab/PROGRESS.md`（已更新为 24/100，下一个 #35 aio-libs/aiohttp）
