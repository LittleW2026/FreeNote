# #26 fastapi/fastapi —— Python 现代 API 框架（类型驱动）

- **版本**：0.167.0，commit `db70c3c`（Release version 0.167.0 #16901），MIT，Star 105,330
- **语言/规模**：Python，`fastapi/` 约 22,078 行（含 `routing.py` 6,999 行、`applications.py` 5,130 行）
- **依赖**：Starlette ≥1.6.0、anyio ≥4.1.0、Pydantic ≥2.9.0、typing-extensions、typing-inspection、annotated-doc、opentelemetry-api
- **完成日期**：2026-12-11
- **自写验证**：61 项全过（`test_fastapi_verify.py`，TestClient 进程内，零联网）
- **上游测试（精选子集）**：867 通过、1 跳过、0 失败
  - 核心 11 个文件 109 通过（application、router 事件、WebSocket 路由、依赖上下文管理器/缓存/覆盖/生成器异常/lifespan、OpenAPI 路由扩展/输入输出分离/重复模型）
  - 核心 15 个文件 457 通过、1 跳过（并发、自定义路由类、异常处理、jsonable_encoder、query、response_model 过滤/include/exclude/非法、安全 API Key 三种位置、include_router 默认值覆盖、异步依赖清理、表单限制、请求体限制）
  - 教程 4 个目录 301 通过（路径参数、查询参数字符串校验、请求体、安全教程含 JWT + pwdlib）
- **venv**：`26-fastapi/.venv`（可编辑安装 + pytest/httpx/httpx2/python-multipart/email-validator/jinja2/anyio/trio/pytest-timeout/pytest-xdist/inline-snapshot/pyjwt/dirty_equals/passlib/bcrypt/pwdlib[argon2]）

## 一句话

FastAPI 不是“又一个 Web 框架”，而是一套**把 Python 类型注解当作唯一事实来源**的 API 生成器：路由注册时只做一次签名分析（`get_dependant`），把每个参数翻译成“路径/查询/头/Cookie/体/依赖”五类字段；请求进来时按同一份字段表做校验、注入、序列化；OpenAPI 文档也是从同一份字段表反向生成的——**校验、注入、文档三件事共享同一份元数据，所以永远不会脱节**。

## 核心理解

### 1. 注册期分析一次，请求期只查表（`routing.py:_populate_api_route_state` + `dependencies/utils.py:get_dependant`）

`@app.get()` → `add_api_route()` → `APIRoute.__init__` → `_populate_api_route_state()`，在路由**创建时**就把活干完：

- 编译路径正则（`compile_path`，Starlette 的，`{item_id}` → 正则 + 转换器）
- 调 `get_dependant(path, call=endpoint)`：`inspect.signature` 拿每个参数，`analyze_param()` 逐个分类
- 推导 `response_model`：没显式给就取函数返回注解；返回类型是 `Response` 子类时不做响应校验；生成器 + `Iterator[Model]` 时把 item 类型抽成 `stream_item_field`（JSONL/SSE 流式）
- 生成 `unique_id`（默认 `generate_unique_id`：`{函数名}_{path}_{方法}`）

所以 FastAPI 的“魔法”没有运行时反射成本在请求热路径上——分析结果存在 `route.dependant: Dependant` 里，请求只按表执行。

### 2. 参数分类规则（`analyze_param`，`dependencies/utils.py:453`）

每个参数按“注解 + 默认值”二选一归类，优先级：`Depends` > `FieldInfo`（`Query/Path/Header/Cookie/Body/Form/File`）> 类型推断：

- 名字在路径模板里 → `Path`（不能有默认值）
- 注解是 `UploadFile` → `File`
- 非标量类型（Pydantic 模型、dict、list[Model]…）→ `Body`
- 标量 → `Query`
- 注解是 `Request/WebSocket/HTTPConnection/Response/BackgroundTasks/SecurityScopes` → 不进字段表，直接注入（`add_non_field_param_to_dependency`）
- 两个以上 body 参数 → `_get_body_field` 把它们**按参数名嵌进一个对象**（`embed_body_fields=True`）；单个 body 参数不嵌套——这是最常踩的坑之一
- `Annotated[T, Query(...)]` 与 `= Query(...)` 不能混用，重复指定会断言失败

`FieldInfo` 是 Pydantic 的 `FieldInfo` 子类（`params.py:Param`），校验规则（`gt/ge/min_length…`）直接复用 Pydantic 的 `create_model_field`，所以校验错误天然是 Pydantic 的 `ValidationError` 结构。

### 3. 请求流水线（`routing.py:get_request_handler`，`app()`）

```
读 body（form → request.form()，否则按 Content-Type 决定是否 json 解析）
  → solve_dependencies()（递归解依赖 + 校验 path/query/header/cookie/body）
  → 无错误：run_endpoint_function()（协程直接 await，同步函数丢线程池）
  → serialize_response()（按 response_model 再校验一次输出，失败 → 500）
  → Response（状态码、头合并）
有错误：汇总成 RequestValidationError（422）统一抛出
```

细节：

- **body 解析是“看 Content-Type 的”**：无 Content-Type 且 `strict_content_type=True`（默认）时，body 不当 JSON 解析，直接当原始字节交给字段校验——实测：无头 POST `{not json` 报 `model_attributes_type`，带 `application/json` 头才报 `json_invalid`。这就是 `json_invalid` 只在“声明了 JSON 却解析失败”时出现的原因。
- **响应也要校验**：`serialize_response` 用 `response_field.validate()` 再验一次返回值，失败抛 `ResponseValidationError` → 500。注意校验对象是 `response_model`（常是出参专用模型），不是入参模型——实测：入参 `Item.price` 有 `gt=0`，出参 `ItemOut.price` 只是 `float`，返回 `-1.0` 照样 200；返回 `"not-a-number"` 才 500。
- **快路径**：默认 JSONResponse 且有 response_field 时用 `field.serialize_json`（Pydantic Rust core 直接出 JSON 字节），跳过中间 dict + `json.dumps`。
- **流式三态**：生成器端点 + 默认响应类 → JSONL；+ `EventSourceResponse` → SSE（生产者/keepalive 双任务 + 内存流解耦，`anyio.fail_after` 不直接包生成器，避免 CancelledError 终结生成器）；+ 显式 `StreamingResponse` → 原始流。**端点本身必须是生成器函数**，返回一个生成器对象会被当成普通返回值序列化而 500（实测钉死）。
- **中间件栈**（`applications.py:build_middleware_stack`）：`ServerErrorMiddleware → ExceptionTelemetryMiddleware → AppBodyLimitMiddleware → 用户中间件 → ExceptionMiddleware → AsyncExitStackMiddleware`。`fastapi_middleware_astack` / `fastapi_inner_astack` 两个 `AsyncExitStack` 分别挂在 scope 上，管上传文件关闭与 yield 依赖的清理；yield 依赖的清理之所以不用旧的“中间件里关”方案，是为了流式响应时依赖在响应写完后才关（0.117.1 后的改动，注释里写明了）。

### 4. 依赖注入（`dependencies/utils.py:solve_dependencies`，递归 + 缓存 + 退出栈）

- **递归求解**：`Dependant.dependencies` 是子 `Dependant` 树；`solve_dependencies` 先递归解子依赖，再解本层字段；子依赖出错则跳过本层（`errors.extend` 后 `continue`）。
- **缓存**：默认 `use_cache=True`，同一请求内同一依赖只执行一次（缓存键 = 依赖函数 + 作用域）；`use_cache=False` 每次都跑。实测：同一请求两次 `Depends(get_counter)` 只 +1，`use_cache=False` +2。
- **三种调用形态**：普通函数 → 线程池；协程 → 直接 await；生成器/异步生成器 → 包成 context manager 进 `AsyncExitStack`，yield 前是 setup、yield 后是 teardown（teardown 在响应发送后执行）。同步生成器依赖用 `contextmanager_in_threadpool` 包一层。
- **作用域**：`function` / `request` / `lifespan` 三档；lifespan 依赖在启动时求解一次、缓存在 app state 里，请求期只读缓存；`request` 作用域的生成器依赖不能依赖 `function` 作用域的依赖（会抛 `DependencyScopeError`）。
- **覆盖**：`app.dependency_overrides[原函数] = 替身`，求解时对替身重新 `get_dependant`（替身的签名可能完全不同）；测试时用它换掉数据库/外部服务是官方推荐姿势。
- **安全即依赖**：`OAuth2PasswordBearer` / `APIKeyHeader` / `HTTPBasic` 等都是 `SecurityBase` 的子类，本质就是带 `__call__` 的依赖；`Security()` 与 `Depends()` 的区别只在 OpenAPI 里多一份 `securitySchemes` 与 scopes。`HTTPBasic` 只解析头、不实现完整 Basic 认证流程（注释明说）；`HTTPDigest` 只解析、不校验。

### 5. OpenAPI 从同一份字段表生成（`openapi/utils.py:get_openapi`）

- `get_fields_from_routes()` 收集所有路由的 body/response/request 字段 → `get_flat_models_from_fields` 抽模型 → `get_model_name_map` 定名 → `get_definitions` 生成 `components.schemas`
- 每个路由的 operation 由 `get_openapi_path()` 生成：参数、requestBody、安全方案、operationId
- `separate_input_output_schemas=True`（默认）：同一个模型做入参与出参时生成 `Item` 与 `Item-Output` 两份 schema（出参模型去掉只读/写字段差异）；实测：`ItemOut` 不含 `secret`，且 `/openapi.json` 里 `Item` 与 `ItemOut` 是两个独立定义
- `app.openapi()` 带缓存：路由表版本号（`router._get_routes_version()`）不变就直接返回上次的 schema；`openapi_url=None` 时连 `/docs`、`/redoc` 一起关掉
- `/docs`、`/redoc` 只是两个返回静态 HTML 的路由（`setup()` 里注册），`include_in_schema=False`

### 6. 编码器（`encoders.py:jsonable_encoder`）

递归把任意 Python 对象变成 JSON 兼容结构：Pydantic 模型 → `model_dump`（支持 include/exclude/by_alias/exclude_unset/exclude_defaults/exclude_none）；`datetime/date/time` → ISO 8601；`Decimal` → int/float；`Enum` → 值；`bytes` → UTF-8 字符串；`set/frozenset` → 排序后的 list；dataclass/namedtuple → dict/list。无 response_model 时，响应内容就走它。

### 7. 与 Flask、Django 的取舍对照

| 维度 | Flask（#22，3.2.0.dev） | FastAPI（0.167.0） | Django（#23，6.2.0a） |
| --- | --- | --- | --- |
| 规模 | `src/flask/` 约 9,566 行 | `fastapi/` 约 22,078 行 | 核心约 166,701 行 |
| 底层 | Werkzeug（WSGI）+ Jinja2 | Starlette（ASGI）+ Pydantic | 自研全套（WSGI/ASGI 双路径） |
| 参数怎么来 | 手动从 `request.args/form/json` 取 | 注解声明即契约，框架注入 | 视图手动取 + 表单/序列化器校验 |
| 校验 | 自己写 | Pydantic 模型，入参出参各验一次 | 表单/DRF 序列化器 |
| 文档 | 自己写（或 Flask-RESTX） | 同一份字段表自动生成 OpenAPI + Swagger UI/ReDoc | 自己写（或 DRF） |
| 依赖注入 | 没有（靠全局/扩展） | 一等公民：递归 + 缓存 + 作用域 + 覆盖 | 没有（靠中间件/类视图 mixin） |
| 异步 | 3.x 后支持，但生态偏同步 | 原生 async，同步函数自动进线程池 | 异步是独立双路径，维护成本高 |
| 适用 | 小服务、原型、嵌入 | 类型驱动的 API 服务、微服务 | 大而全的整站、admin、ORM 重度 |

一句话取舍：**Flask 赢在“什么都不管”，Django 赢在“什么都管”，FastAPI 赢在“类型注解一次写好，三件事自动对齐”**。代价是：注解写错就全错（比如把 `Query` 写成 `Body`，校验与文档一起错），且重度依赖 Pydantic v2 的行为（`field.validate` 的返回值结构、`TypeAdapter` 的序列化快路径）。

### 8. 对纯软件方向的价值（自研下载器/工具）

- **下载器要一个“本地控制面”时，FastAPI 是最小可用形态**：`aria2`（#20）的 JSON-RPC 方法表、`yt-dlp`（#19）的下载器分发，都可以用“注解即契约”的路由表重写一遍，参数校验、OpenAPI 文档、依赖注入一次到位；`TestClient` 让控制面测试零成本。
- **可照抄的清单**：注册期一次分析 + 请求期查表（不要把签名分析放进热路径）；依赖树递归求解 + 同请求缓存 + 退出栈管清理；入参与出参分开建模（`separate_input_output_schemas`）；响应再校验一次（把 500 变成可预期的失败）；生成器端点即流式（JSONL/SSE 两种形态）；`dependency_overrides` 做测试替身。
- **教训**：body 解析看 Content-Type（无头不解析 JSON）；两个 body 参数自动嵌套；响应校验用的是出参模型不是入参模型；生成器要“是”生成器函数，不能“返回”生成器。

## 测试结果

### 自写验证：61 项，0 失败（`26-fastapi/test_fastapi_verify.py`，约 2 秒）

8 组，TestClient 进程内、零联网：

1. **参数**：路径/查询/头/Cookie 推断与 422 定位（`loc` 精确到 `["path","item_id"]` / `["query","limit"]`）
2. **请求体**：单 body 不嵌套、双 body 按名嵌套、嵌套模型、无效 JSON（`json_invalid` 只在带 `application/json` 头时出现；无头时 body 当原始字节，报模型类型错）、响应模型过滤 `secret`
3. **依赖**：yield 依赖 enter/exit 顺序、同请求缓存、`use_cache=False` 两次调用、`dependency_overrides` 替换与清除
4. **安全**：Header token 依赖、OAuth2 Bearer（缺失 401、透传 token）、API Key 可选（缺失 null、存在读取）
5. **杂项**：后台任务、自定义异常处理、文件上传 + 表单、路由前缀、datetime/date/Enum/Decimal 编码、同步端点线程池、WebSocket 回显、JSONL 流式、lifespan 启动/关闭
6. **OpenAPI**：`/openapi.json`（title/version、3.1.0、operationId、参数约束 `maximum: 100`、响应 `$ref`、入参出参分离、`securitySchemes`、路由 tags）、`/docs`、`/redoc`
7. **编码器**：datetime/Decimal/bytes/集合/exclude_unset
8. **签名推断**：`get_dependant` 直接验证标量→path/query、非标量→body

修测试时钉死的三个实测边角（全是我测试写错，查源码纠正的）：

1. 无 Content-Type 的非法 JSON 不报 `json_invalid`——`strict_content_type=True` 时根本不解析 JSON，body 按原始字节进模型校验。
2. 出参模型 `ItemOut.price` 只是 `float`，返回 `-1.0` 不触发响应校验失败；改成 `"not-a-number"` 才 500。
3. 返回生成器对象的端点不会流式——端点本身必须是 `async def` 生成器函数（`yield` 在函数体内）。

### 上游测试：867 通过、1 跳过、0 失败（精选子集，完整套件未跑）

| 批次 | 文件 | 结果 |
| --- | --- | --- |
| 核心 1 | application、router 事件、WS 路由、依赖上下文管理器/缓存/覆盖/生成器异常/lifespan、OpenAPI 路由扩展/输入输出分离/重复模型（11 文件） | 109 通过 |
| 核心 2 | 并发、自定义路由类、异常处理、jsonable_encoder、query、response_model 过滤/include/exclude/非法、安全 API Key（头/查询/Cookie）、include_router 默认值覆盖、异步依赖清理、表单限制、请求体限制（15 文件） | 457 通过、1 跳过 |
| 教程 | 路径参数、查询参数字符串校验、请求体、安全教程（4 目录） | 301 通过 |

环境问题（已解决并记录）：Starlette 1.x 的 TestClient 要求 `httpx2`（否则 `StarletteDeprecationWarning` 被 pytest 的 `filterwarnings=error` 转成收集错误）；部分文件要 `inline_snapshot`；教程安全示例要 `pyjwt` + `pwdlib[argon2]` + `dirty_equals`；教程测试要 `pytest-xdist`（`xdist_group` fixture）；`pytest-asyncio` 新版与本仓库配置冲突，跑测试时用 `-p no:asyncio` 绕过。

## 记录位置

- 实验记录：`github-lab/26-fastapi/README.md`（本文件）
- 自写验证：`github-lab/26-fastapi/test_fastapi_verify.py`（61/61）
- 克隆：`github-lab/fastapi/`（`--depth 1`，commit `db70c3c`，0.167.0）
- venv：`github-lab/26-fastapi/.venv`
- 台账：`github-lab/PROGRESS.md`（已更新为 18/100，下一个 #27 pallets/click）

## 诚实缺口

- 上游只跑了 41 个测试文件（867 通过），完整套件（243 个测试文件，含大量教程与 docs_src 示例）没跑；需要 sqlmodel、strawberry-graphql、typer、opentelemetry-instrumentation 等重依赖的测试文件没碰。
- `security/oauth2.py` 的 OAuth2 完整流程（`OAuth2PasswordRequestForm`、JWT 签发）只验证了 Bearer 透传，没跑真实签发/校验；`sse.py` 的 keepalive/重连细节、`telemetry/`、`cli.py`、`staticfiles.py`、`templating.py` 只扫了结构。
- 没跑真实服务器（只用 TestClient）；没测 HTTPS/TLS、大文件上传流式、`max_body_size` 限流触发、WebSocket 依赖作用域。
- 没测性能基准；没跑类型检查（`ty`）。
