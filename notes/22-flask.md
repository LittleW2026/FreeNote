# #22 pallets/flask — Python 微框架

- 仓库：https://github.com/pallets/flask
- 版本：main 分支，`3.2.0.dev`（commit `49943b5`），BSD-3-Clause，Star 74,699（2026-12-11 队列值）
- 依赖：blinker、click、itsdangerous、jinja2、markupsafe、werkzeug（全是 Pallets 自家或其生态）
- 体量：`src/flask/` 约 9,566 行；核心是 `app.py`（1,686 行，WSGI 层）+ `sansio/app.py`（1,014 行，与 WSGI 无关的核心）+ `sansio/scaffold.py`（800 行，路由/钩子注册）+ `ctx.py`（540 行）+ `cli.py`（1,126 行）
- 验证：自写 64 项全过（`test_flask_verify.py`，本地测试客户端，零联网）；上游 `pytest tests/` **494 passed**（约 2 秒）
- 环境：本机 Python 3.12；系统 Python 是 PEP 668 外部管理环境，`pip install` 被拦，建了 `22-flask/.venv`，`pip install -e ./flask[async,dotenv] pytest`（asgiref 是跑异步视图上游测试必需的）

## 一句话理解

**Flask 不是“一个 Web 服务器”，而是一套“注册表 + 上下文 + 分发流水线”：`Flask` 对象只是中央注册表（路由、视图、钩子、错误处理、蓝图、模板、配置全挂在它上面），每次请求建一个 `AppContext`（3.2 起请求上下文与应用上下文已合并），WSGI 入口 `wsgi_app` 按“压上下文 → 路由匹配 → before → 视图 → after → 保存 session → 弹上下文跑 teardown”的固定流水线走一遍；真正的 HTTP 活（路由、请求解析、响应）全部外包给 Werkzeug，模板外包给 Jinja2，Flask 自己只做“把这几样东西用最少的心智负担组装起来”的胶水。**

## 测试结果

### 自写验证：64 项，0 失败（`22-flask/test_flask_verify.py`，约 0.3 秒）

分组：路由与转换器、请求/响应形态、错误处理、钩子、session、flash、蓝图、模板、上下文、MethodView、异步视图、CLI、配置、信号、413、永久 session、首请求后锁定。全部用 `app.test_client()` 本地跑。

### 上游测试：494 passed

`pytest tests/` 全量，`22-flask/.venv` 里跑，1.9 秒。注意第一次用系统 Python 跑时 304 通过后卡在 `test_async_view`——缺 asgiref，`async_to_sync` 抛 RuntimeError；装上 asgiref 后全过。

## 核心理解

### 1. 两层 App：sansio 核心 + WSGI 外壳

- `sansio/app.py` 的 `App(Scaffold)`：与 WSGI 无关的注册表——配置、url_map、view_functions、error_handler_spec、blueprints、extensions、json provider、Jinja 环境、add_url_rule、错误处理查找、url_for 的默认值注入。`Flask`（`app.py`）继承它，只加 WSGI 相关的东西：request/response 类、session_interface、dispatch、wsgi_app、run、test_client。
- 这个拆分是 2.x 引入的：同一套核心逻辑以后可以挂到别的运行时上（ASGI 由 Quart 复用同一思想），Flask 自己只负责 WSGI 那一层。

### 2. 请求流水线（`wsgi_app` → `full_dispatch_request`，app.py）

```
wsgi_app(environ, start_response)
  ctx = request_context(environ)          # AppContext.from_environ: 建 Request
  ctx.push()                               # 压 ContextVar + match_request() 路由匹配
  response = full_dispatch_request(ctx)
      request_started.send
      rv = preprocess_request(ctx)         # url_value_preprocessors → before_request；
                                           # 任一 before 返回非 None 即短路，不进视图
      rv = dispatch_request(ctx)           # routing_exception → 自动 OPTIONS → 视图函数
      (异常 → handle_user_exception)
      response = finalize_request(ctx, rv) # make_response + process_response(after) + request_finished
  except Exception: response = handle_exception(ctx, e)   # 500，记日志 + got_request_exception
  finally: ctx.pop(error)                  # do_teardown_request → do_teardown_appcontext
  return response(environ, start_response)
```

关键点：

- **路由匹配发生在 `ctx.push()` 时**（`match_request`），不在 dispatch 时——所以 `before_request` 里已经能看到 `request.endpoint` / `view_args`，`url_for` 在 before 里也能用。
- **异常分三档**：`HTTPException` → `handle_http_exception`（找 errorhandler，找不到就把异常本身当响应）；普通异常 → `handle_user_exception`（先找 handler，没有就 reraise 给 `handle_exception`）；`handle_exception` 一律变 500 `InternalServerError`，`PROPAGATE_EXCEPTIONS`（testing/debug 时默认 True）则直接重抛——这就是为什么自写测试里 `testing=True` 的应用里视图抛错会直接炸到测试客户端，而不是返回 500。
- **teardown 一定跑**：`wsgi_app` 的 finally 里 `ctx.pop(error)`，3.2 起所有 teardown 回调都会被调用，哪怕其中一个抛错（`_CollectErrors` 收集后统一 raise，`do_teardown_request` / `do_teardown_appcontext`）。

### 3. 上下文：一个 ContextVar 顶替两套栈（ctx.py + globals.py）

- **3.2 的大变化**：`RequestContext` 与 `AppContext` 合并成一个 `AppContext`（`request_ctx` 是已废弃别名，Flask 4.0 移除）。每次请求和每个 CLI 命令都压一个全新的上下文，不再复用已压好的 app ctx——内部跟踪代码因此大幅简化。
- `globals.py` 只有一个 `ContextVar[AppContext]`（`_cv_app`），`current_app` / `g` / `request` / `session` / `app_ctx` 全是 `werkzeug.local.LocalProxy`，每次访问时从 ContextVar 里取当前对象再转发属性。**所以 `current_app is app` 是 False**（代理不是本体），要用 `current_app._get_current_object() is app`——自写测试里钉死过这一点。
- `AppContext.push()`：`_cv_token = _cv_app.set(self)`，发 `appcontext_pushed` 信号；有请求时先 `_get_session()`（打开 session，让自定义 session 能用请求上下文），再 `match_request()`。`pop()`：teardown → `_cv_app.reset(token)` → 发 `appcontext_popped`。`_push_count` 计数嵌套 push，流式响应/测试里同一上下文可多次压栈，只有最后一次 pop 才清理。
- `g`（`_AppCtxGlobals`）就是个裸命名空间对象，`__getattr__` 查 `__dict__`，每请求新建，请求结束即丢——不要往 `g` 里放跨请求的东西。
- `copy_current_request_context`：把当前上下文**复制**一份给后台任务（gevent 线程等），每个 worker 独立 push/pop。

### 4. 路由：注册时只记表，匹配全靠 Werkzeug（sansio/scaffold.py + sansio/app.py）

- `@app.route` / `get` / `post` / `put` / `delete` / `patch` / `query`（3.2 新增 HTTP QUERY 方法）都是 `_method_route` 的薄壳，最终调 `add_url_rule`。
- `add_url_rule`：endpoint 默认取视图函数名；methods 默认 `("GET",)`，再并上视图的 `required_methods`；`PROVIDE_AUTOMATIC_OPTIONS` 默认 True 时自动加 OPTIONS；建 `werkzeug.routing.Rule` 扔进 `url_map`（`werkzeug.routing.Map`），视图函数记进 `view_functions[endpoint]`。**同名 endpoint 挂不同函数直接 AssertionError**。
- `@setupmethod` 装饰器：所有注册方法（route、errorhandler、before_request……）在 `_got_first_request` 为真后调用就抛 AssertionError——**应用一旦处理过第一个请求就锁死配置**，改了也不会一致生效。自写测试里钉死过：首请求后 `@app.route` 和 `register_blueprint` 都被拦。
- `url_for`：请求内默认相对 URL，请求外默认绝对 URL（需 `SERVER_NAME`）；endpoint 以 `.` 开头表示相对当前蓝图；`_scheme` 必须配 `_external=True`；未知参数变查询串；建失败先走 `url_build_error_handlers`，否则抛 `BuildError`。

### 5. 视图返回值：`make_response` 的万能翻译表（app.py）

`str`/`bytes` → 直接成 body；`dict`/`list` → JSON（经 `app.json`）；生成器 → 流式响应；`tuple` → `(body, status, headers)` / `(body, status)` / `(body, headers)`（2 元组按第 2 项类型区分）；Response 实例原样返回；其他 Werkzeug Response 或 WSGI 可调用对象 → `force_type` 强制转换；`None` → TypeError。**视图返回 None 是错**，不是空响应。

### 6. 蓝图：延迟注册（sansio/blueprints.py）

- Blueprint 也是个 `Scaffold`，但 `add_url_rule` 等调用并不立即生效，而是把闭包记进 `deferred_functions`（`record()`）。`app.register_blueprint(bp)` 时才建 `BlueprintSetupState`，逐个执行 deferred，把路由/钩子/错误处理合并进 app。
- 合并规则（`_merge_blueprint_funcs`）：钩子按蓝图名 key 挂进 app 的同名 dict（`None` → 蓝图名，嵌套时拼成 `a.b`）；错误处理按 `(蓝图名, code)` 分桶；视图函数直接进 `app.view_functions`（endpoint 已在 `BlueprintSetupState.add_url_rule` 里加了蓝图名前缀）。
- **错误处理器的查找顺序**（`_find_error_handler`）：先按 code 再按类，先蓝图后 app，先具体 code 再通用类。实测钉死：**未匹配任何路由的 404，`request.blueprints` 为空，蓝图 404 处理器不生效**，走 app 级处理器；只有在蓝图视图里抛出的 404，蓝图处理器才赢。
- 同名蓝图重复注册 → ValueError（可用 `name=` 改名后多次注册同一蓝图）；嵌套蓝图：url_prefix 拼接、subdomain 拼接、名字拼成 `parent.child`；蓝图自己的 `static` 路由也按前缀注册。
- `app_template_filter` / `before_app_request` / `app_errorhandler` 等 `app_*` 系列：注册到 app 级而不是蓝图级——蓝图内 `before_request` 只对该蓝图路由生效，`before_app_request` 对全应用生效。

### 7. Session：签名 cookie，服务端不存任何东西（sessions.py）

- 默认 `SecureCookieSessionInterface`：整个 session dict 经 `TaggedJSONSerializer` 序列化（JSON 之外还支持 tuple/bytes/UUID/datetime/Markup，靠 `__tag__` 标记）→ itsdangerous `URLSafeTimedSerializer` 用 `secret_key` + salt `"cookie-session"` + HMAC-SHA1 签名 → 放进一个 cookie。**服务器无状态**，改 secret_key 就让所有旧 session 失效；`SECRET_KEY_FALLBACKS` 可配旧 key 轮换验证。
- `open_session`：无 secret_key → 返回 None → 退化成 `NullSession`（读可以，写抛带指引的 RuntimeError）；cookie 被篡改（BadSignature）→ 静默当成空 session，不报错。**cookie 里没有明文**，自写测试验过 `"world"` 不出现在 cookie 值里。
- `save_session`：只在 `modified` 或（permanent 且 `SESSION_REFRESH_EACH_REQUEST`）时写 cookie；session 被清空且 modified → 删 cookie；`accessed` 为真就加 `Vary: Cookie`。**`SecureCookieSession.modified` 默认 False**，只有顶层 dict 变动才自动置位——改嵌套 dict 里的值必须手动 `session.modified = True`，否则丢数据。
- Session 在 `AppContext.push()` 时打开（3.2 起改为首次访问时懒加载，`_get_session`），在 `process_response` 里保存。
- Flash 就是 session 里 `_flashes` 列表的一次性消息，读完即删。

### 8. 模板：Jinja2 的薄封装（templating.py）

- `app.jinja_env` 是懒建的 `cached_property`；`create_jinja_environment` 注入 `url_for` / `get_flashed_messages` / `config` / `request` / `session` / `g` 进模板全局量；`DispatchingJinjaLoader` 按“蓝图 loader → app loader”顺序找模板，蓝图模板可覆盖同名 app 模板。
- `render_template` 前 `update_template_context` 先跑 context processor（蓝图在前、app 在后），再把调用方传的变量盖上去——**传给 render_template 的变量优先级最高**。
- 自动转义：`.html/.htm/.xml/.xhtml/.svg` 默认开（3.2 起扩展名比较不区分大小写）。

### 9. 配置：dict + 四种加载姿势（config.py）

- `Config` 就是 dict 子类；`ConfigAttribute` 描述符把 `app.debug` / `app.testing` / `app.secret_key` 等属性映射到 config 键上。
- `from_mapping`（dict）、`from_object`（模块/类，只取全大写属性）、`from_pyfile`（exec 一个 py 文件）、`from_file`（任意格式 + 加载器，如 JSON）、`from_envvar` / `from_prefixed_env`。`get_namespace("PREFIX_")` 取出带前缀的一组键并去掉前缀、转小写。
- `default_config` 在 `Flask` 类上写死 30 项：`TESTING False`、`PERMANENT_SESSION_LIFETIME 31 天`、`SESSION_COOKIE_HTTPONLY True`、`MAX_FORM_MEMORY_SIZE 500_000`、`MAX_FORM_PARTS 1_000`、`MAX_COOKIE_SIZE 4093`、`TRAP_HTTP_EXCEPTIONS False`、`PROVIDE_AUTOMATIC_OPTIONS True`，等等。

### 10. CLI：Click 之上的两层 group（cli.py）

- `flask` 命令本身是 `AppGroup` 的父 group（`FlaskGroup`），自带 `run` / `shell` / `routes`；`app.cli` 是每个应用自己的 `AppGroup`，只装应用注册的命令。**`routes` 不在 `app.cli` 里**，`test_cli_runner` 调不到它——自写测试里钉死过。
- `ScriptInfo` 负责找应用（`--app` / `FLASK_APP` / 自动发现 `app.py`/`wsgi.py`），找到后把 `app.cli` 的命令并进顶层 group；`flask run` 时 `app.run()` 会检测 `FLASK_RUN_FROM_CLI` 而直接返回，不重复起服务器。

### 11. 其他值得记的

- **3.2 未发布的新行为**（CHANGES.rst 顶部）：`__version__` 已删（用 `importlib.metadata.version("flask")`）；`redirect()` 默认 303 不再是 302（POST→GET 的语义被显式化，对 HTMX 更友好）；`should_ignore_error` 废弃；`template_filter/test/global` 可不带括号用；`RequestContext` 合并；分发方法签名改成 `ctx` 首参，旧签名子类会收到 DeprecationWarning 并被 `remove_ctx`/`add_ctx` 包装兼容到 Flask 4.0。
- `MethodView`：`__init_subclass__` 按类上定义的方法名自动推导 `methods`；HEAD 没实现时自动回落到 `get`；`init_every_request=True` 默认每次请求 new 一个实例。
- `ensure_sync` / `async_to_sync`：async 视图靠 asgiref 在 WSGI worker 里跑完协程；没装 asgiref 时报“Install Flask with the 'async' extra”。
- 信号（`signals.py`，blinker）：`request_started` / `request_finished` / `got_request_exception` / `appcontext_pushed/popped` 等 10 个。**blinker 默认弱引用**：lambda 连信号会被立即回收——自写测试里钉死过，必须 `weak=False` 或持有引用。
- `MAX_CONTENT_LENGTH` 是**惰性检查**：只在读请求体（`get_data` / `form` / `get_json`）时才抛 413，视图不读 body 就不触发——自写测试里钉死过。

## 对纯软件方向的价值

- Flask 是“微框架怎么做到小而全”的范本：**核心 9,566 行**，重活全外包（Werkzeug 路由/请求、Jinja2 模板、itsdangerous 签名、Click 命令行），自己只保留注册表 + 上下文 + 一条 6 步流水线。自研工具要加 Web 界面/本地服务时，这就是最小可用形态的清单：路由表 + 上下文代理 + before/after 钩子 + 错误处理分桶 + 签名 cookie session。
- 蓝图的“延迟注册 + 合并”模式可直接照抄：插件先记闭包、注册时再合并进主表，解决“插件定义时主应用还不存在”的时序问题。
- 上下文用 `ContextVar` 而不是线程局部量：async 视图和多线程 worker 都能正确隔离，这是现代 Python Web 代码的正确姿势。

## 诚实缺口

- 只读了核心：`app.py`、`sansio/app.py`、`sansio/scaffold.py`（结构）、`sansio/blueprints.py`（register/merge 部分）、`ctx.py`、`globals.py`、`sessions.py`、`views.py`、`templating.py`（结构）、`config.py`（结构）、`cli.py`（结构 + `routes` 附近）。`helpers.py`（679 行，send_file/flash/stream 等）、`wrappers.py`、`json/provider.py`、`debughelpers.py`、`logging.py` 只扫了结构或用到时查了对应函数，没逐行读完。
- 没跑真实服务器（只用 test client）；没测 HTTPS/TLS、没测 `send_file` 大文件流式、没测 Jinja 模板继承/宏的细节、没测 `flask run` 的 reloader/debugger。
- `type_check/` 目录下的类型检查没跑。

## 文件位置

- 克隆：`github-lab/flask/`（`--depth 1`，commit `49943b5`，3.2.0.dev）
- 自写验证：`github-lab/22-flask/test_flask_verify.py`（64/64）+ `.venv/`（venv，editable 安装 + asgiref/pytest/dotenv）
- 本记录：`github-lab/22-flask/README.md`
