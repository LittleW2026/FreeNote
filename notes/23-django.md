# #23 django/django — Python 全功能 Web 框架

- 仓库：https://github.com/django/django
- 版本：**6.2.0 alpha 0**（`VERSION = VersionTuple(6, 2, 0, "alpha", 0)`，`django/__init__.py`），commit `27c5302`（2026-12-10），BSD-3-Clause，Star 91,297（2026-12-11 队列值）
- 语言：Python（要求 >= 3.12）；运行时依赖只有 asgiref>=3.13、sqlparse>=0.5.0（Windows 上另加 tzdata）
- 体量：`django/` 包 909 个 .py 文件，约 166,701 行；`tests/` 221 个测试目录；另有 `docs/`、`contrib/` 16 个内置应用
- 状态：**补跑已通过（2026-12-11），满足计入标准**（与 #4 lwrb、#7 fmt、#11 CLI11、#14 libuv、#16 curl、#20 aria2 同一先例）。重跑没弹审批卡、没被安全检查拦住。台账由主 agent 统一更新。

## 一句话理解

**Django 不是“一个 Web 框架”，而是一整套“约定 + 注册表 + 流水线”的全功能开发平台：`settings` 是懒加载的全局配置中心，`apps` 注册表在启动时三阶段装配所有应用，`BaseHandler` 把请求按“中间件洋葱 → URL 解析 → 视图 → 模板渲染”推过去，ORM 用元类把 Python 类变成表、用惰性 QuerySet 把 Python 表达式编译成 SQL，迁移系统用“模型状态对比”自动生成并用图规划执行顺序；HTTP、模板、表单、管理命令、测试、admin 全部自带——代价是约 16.7 万行核心代码和一整套必须按它规矩来的约定。**

## 测试结果（补跑，2026-12-11）

环境：系统 Python 3.12.3，venv 在 `23-django/.venv`，`pip install -e ../django` 装了 Django 6.2.dev20261210151053 + asgiref 3.13.0 + sqlparse 0.6.1。克隆用的是已有的 `github-lab/django/`（commit `27c5302`），没重新克隆。

**自写验证 `23-django/test_django_verify.py`：48/48 通过。** 本地测试客户端 + SQLite 内存库，零外部网络。覆盖：版本与应用注册表就绪、makemigrations 生成 0001_initial + migrate 建表并记入 django_migrations、ORM 增删改查/过滤/排序/values/Q/F/聚合/update/delete、DoesNotExist 与 MultipleObjectsReturned、QuerySet 惰性求值（求值前 0 条 SQL、求值后 1 条）、模型 full_clean、普通表单与 ModelForm（合法/非法/保存）、post_save 信号、atomic 事务回滚、reverse/resolve、测试客户端 GET 200/404、自定义中间件加响应头、DTL 模板渲染（变量/循环/if/过滤器）、system checks 无错误。验证脚手架：`23-django/demoapp/`（模型/视图/中间件/URL/模板）+ 生成的 `demoapp/migrations/0001_initial.py`。

初跑 46/48，两处失败都是自写测试的错，不是 Django 的问题：① MultipleObjectsReturned 用例用的过滤条件当时只剩 1 行（a3 已删），改成 `views__gte=0` 后通过；② 404 用例缺 `ALLOWED_HOSTS`，测试客户端的 `testserver` 域名被 `get_host()` 拒绝（DEBUG 下技术性 404 页调 `build_absolute_uri()` 触发），补上 `ALLOWED_HOSTS=["testserver", "localhost", "127.0.0.1"]` 后通过。

**上游子集 `tests/runtests.py`：共 3,995 个测试，3,994 通过，1 个失败是环境原因。**

| 子集 | 结果 |
| --- | --- |
| `basic model_inheritance queries` | 657 跑，OK（18 跳过、1 个预期失败） |
| `urlpatterns view_tests middleware` | 406 跑，OK（3 跳过） |
| `migrations.test_operations migrations.test_state` | 265 跑，OK（2 跳过） |
| `template_tests forms_tests` | 2,667 跑，1 个失败（见下）、243 跳过 |

唯一失败：`template_tests.test_loaders.FileSystemLoaderTests.test_permissions_error`——用例把临时模板文件 chmod 成 0o0222（只写）后期望读时抛 `PermissionError`；本机以 root（uid 0）运行，root 绕过文件权限位，所以没抛错。这是环境原因，不是 Django 缺陷，和 #13 sqlite 的 `oserror.test` 失败同一类。

两个记录点：① 清单里写的标签 `urlresolvers` 在当前 main 里不存在，正确标签是 `urlpatterns`；第一次用错标签时，并行 runner（默认 4 进程）报 `TypeError: cannot pickle 'traceback' object` 崩掉，没给出正常汇总——之后几组都加了 `--parallel 1`，结果干净。② 清单里写的 `pip install -e ./django[test]` 在当前 main 里没有 `test` 这个 extra，直接 `pip install -e .` 即可。`django[test]` 不存在不是安装问题。

## 核心理解

### 1. 模块地图：一个包就是一座城

`django/` 包顶层按职责分包，边界很干净：

| 包 | 职责 |
| --- | --- |
| `conf/` | 配置：`LazySettings` + `Settings` + `global_settings.py` 默认值 |
| `apps/` | 应用注册表：`Apps.populate()` 三阶段装配 |
| `core/` | 骨架：handlers（WSGI/ASGI）、management（命令行）、cache、mail、serializers、checks、signing、servers |
| `db/` | 数据层：models（ORM）、backends（4 个数据库后端）、migrations、transaction |
| `dispatch/` | 信号：`Signal.send/connect` |
| `forms/` | 表单：字段、校验、渲染、ModelForm |
| `http/` | 请求/响应对象、`QueryDict`、multipart 解析、cookie |
| `middleware/` | 15 个内置中间件（cache、csrf、gzip、security、locale、common、clickjacking、CSP…） |
| `template/` | DTL 模板引擎：Lexer → Parser → NodeList → render；另有 Jinja2 后端 |
| `test/` | 测试框架：`DiscoverRunner` + 测试客户端 |
| `urls/` | URL 解析与反向解析 |
| `utils/` | 工具箱：functional（LazyObject）、crypto、timezone、translation、datastructures |
| `views/` | 视图：FBV、CBV 通用视图、debug、static、csrf、i18n |
| `contrib/` | 16 个内置应用：admin、auth、contenttypes、sessions、sites、staticfiles、messages、humanize、postgres、gis、flatpages、redirects、sitemaps、syndication、admindocs |
| `tasks/` | 后台任务抽象（较新的包） |

依赖方向是单向的：`db` 不依赖 `views`，`template` 不依赖 `http` 之外太多东西，`core/handlers` 是把各层串起来的总装线。

### 2. 启动三件套：settings 懒加载 → apps 三阶段装配 → django.setup()

**配置是懒加载的。** `django/conf/__init__.py` 的 `LazySettings(LazyObject)`：第一次访问某个设置时才 `_setup()`，读 `DJANGO_SETTINGS_MODULE` 环境变量指向的模块，包一层 `Settings`，没定义的值从 `global_settings.py` 兜底。没配好就访问会抛 `ImproperlyConfigured`（“must either define the environment variable DJANGO_SETTINGS_MODULE or call settings.configure()”）。`settings.configure()` 允许不写模块直接在代码里配。`SettingsReference` 是个 str 子类，序列化时写回 `settings.NAME` 的引用。

**应用注册表三阶段装配**（`django/apps/registry.py`，`Apps.populate()`，线程安全、幂等、不可重入，`RLock` + `loading` 标志防重入）：

1. 读 `INSTALLED_APPS`，每项 `AppConfig.create()` 建配置，标签查重、名字查重，`apps_ready = True`；
2. 每个 app_config `import_models()` 导入 models 模块——模型类定义时元类自动往 `apps.all_models[app_label][model_name]` 注册；
3. 依次调各应用的 `ready()`（信号连接、检查注册都发生在这里），`ready = True`，`ready_event.set()`。

`django.setup()`（`django/__init__.py`）就是“配日志 + `apps.populate(settings.INSTALLED_APPS)` + 设 URL 前缀”三件事。模型在注册表没 ready 之前访问会抛 `AppRegistryNotReady`。

### 3. 请求流水线：BaseHandler 是总装线

`core/handlers/wsgi.py` 的 `WSGIHandler(BaseHandler)`：

```
__call__(environ, start_response)
  set_script_prefix(get_script_name(environ))
  signals.request_started.send(...)
  request = WSGIRequest(environ)          # 惰性解析：GET/POST/FILES/COOKIES 都是 property，第一次访问才解析
  response = get_response(request)         # BaseHandler.get_response
  start_response(status, headers + Set-Cookie)
  return response                          # 可迭代 + close()
```

`core/handlers/base.py` 的 `BaseHandler` 是核心，分两层：

- **`load_middleware()`：搭洋葱。** 倒序遍历 `settings.MIDDLEWARE`，每层 `import_string` 后用 `middleware(get_response)` 包住内层 handler；`convert_exception_to_response` 把每层都包一层异常转换。还会按 `sync_capable` / `async_capable` 标志用 `adapt_method_mode()` 在同步/异步之间切换（`async_to_sync` / `sync_to_async`，asgiref 提供）。三类钩子分别收集：`process_view`、`process_template_response`、`process_exception`（异常栈目前恒为同步）。`MiddlewareNotUsed` 异常可让中间件在初始化时把自己摘掉。
- **`_get_response()`：中间件里面的事。** `resolve_request()`（`get_resolver().resolve(request.path_info)`）→ 依次跑 view 中间件（任一返回非 None 即短路）→ `make_view_atomic()`（`ATOMIC_REQUESTS` 开启时把视图包进 `transaction.atomic`，异步视图不允许）→ 调视图（异步视图在同步路径下用 `async_to_sync` 跑）→ 视图异常先过 exception 中间件 → 检查返回值非 None → 若是 `TemplateResponse`（有 `render` 方法）先过 template_response 中间件再 `render()`。`get_response_async()` 是完整独立的异步版——注释明说“把所有东西都 funnel 进一个 async get_response() 太慢”，所以双路径并存。
- **异常转换**（`core/handlers/exception.py` 的 `convert_exception_to_response`）：`Http404` → 404 响应、`PermissionDenied` → 403、`SuspiciousOperation` → 400、`MultiPartParserError` → 400，其余 → 500（DEBUG 时走技术性 500 页面）。

WSGI 与 ASGI 共用 `BaseHandler`，只差入口：`core/handlers/asgi.py` 的 `ASGIHandler.__call__(scope, receive, send)`，http/websocket/lifespan 三种 scope 分流。

### 4. URL 解析：模式树 + 双向映射

`django/urls/resolvers.py`：

- **`URLPattern`**：一个 pattern（`RoutePattern` 或 `RegexPattern`）+ 一个 view 回调 + 默认参数 + 名字。`resolve(path)`：`pattern.match(path)` 成功就返回 `ResolverMatch(func, args, kwargs, url_name, route)`。
- **`URLResolver`**：含子 pattern 列表的节点，`resolve()` 递归向下试，`_populate()` 惰性加载 urlconf 模块；`reverse()` 反向生成 URL。
- **`ResolverMatch`**：解析结果，含 `func`、`args`、`kwargs`、`url_name`、`namespace`、`app_name`、`view_name`、`route`，还禁 pickle。
- **两种 pattern**：`RoutePattern`（`path()` 用的 `<int:id>` 转换器语法，转换器在 `converters.py`：str/int/slug/uuid/path）与 `RegexPattern`（`re_path()`）。`LocalePrefixPattern` 给 i18n 前缀。`get_resolver()` 用 `functools.cache` 缓存解析器实例。
- **反向解析**（`django/urls/base.py` 的 `reverse()`）：按名字 + 命名空间找 pattern，`reverse_dict` 缓存；`resolve()` 失败抛 `Resolver404`，`reverse()` 失败抛 `NoReverseMatch`。
- URLconf 本身就是普通 Python 模块：`urlpatterns = [path(...), include(...)]`，`include()` 返回 `(urlconf_module, app_name, namespace)` 三元组，解析器按命名空间分层。

### 5. ORM：元类建表 + 惰性 QuerySet + 编译器

这是 Django 最厚的一层，分四段：

**（a）模型定义：`ModelBase` 元类**（`django/db/models/base.py`，`class ModelBase(type)`，`__new__`）：

- 类体里带 `contribute_to_class()` 的属性（字段、管理器、反向关系）被挑出来，剩下的走正常 `type.__new__`；
- `Meta` 内类 → `Options`（`_meta`）：app_label（没写就从所在应用推断，不在 `INSTALLED_APPS` 里就抛错）、db_table、ordering、约束、索引；
- 非抽象模型自动获得 `DoesNotExist` / `MultipleObjectsReturned` / `NotUpdated` 三个按继承链拼出来的异常类；
- 字段通过 `Field.contribute_to_class(cls, name)` 把自己挂到类上并注册进 `_meta.fields`；抽象基类只贡献字段、不建表；proxy 模型复用父表。
- `Model` 本身带状态机 `ModelState`：`adding`（新建 vs 从库读出）、`db`（来自哪个库）、`fields_cache`（已取到的关联对象缓存）。

**（b）QuerySet：惰性 + 克隆链**（`django/db/models/query.py`，3,000+ 行，`class QuerySet`）：

- 构造时只存 `model` + `sql.Query` 对象 + `_result_cache = None`；`filter()` / `exclude()` / `order_by()` 等都走 `_chain()` → `_clone()`（浅拷贝 + `query.chain()`），原对象不动——链式调用每次都是新对象；
- 真正命中数据库的触发点只有 `_fetch_all()`（`__iter__` / `__len__` / `__repr__` / pickle 时调用）：`_result_cache = list(self._iterable_class(self))`；
- 执行分三层嵌套迭代器：`compiler.execute_sql()` 按 `GET_ITERATOR_CHUNK_SIZE`（100 行）`fetchmany` → `ModelIterable.__iter__` 逐行 `from_db()` 拼模型实例 → 外层再处理 `prefetch_related`（`_prefetch_related_objects()`，批量补查反向关联，N+1 的解药）；
- `get()` 最多取 21 行（`MAX_GET_RESULTS`），0 行抛 `DoesNotExist`，多行抛 `MultipleObjectsReturned`；
- `values()` / `values_list()` 切换 `_iterable_class`（`ValuesIterable` / `ValuesListIterable`），返回 dict/tuple 而非模型；
- 表达式系统：`Q` 对象（`&` / `|` / `~` 组合成树）、`F`（字段引用）、`Case/When`、`Func`/`Aggregate`，都在 `query_utils.py` / `expressions.py` 里先拼成表达式树，再由编译器翻译；
- `Query`（`django/db/models/sql/query.py`）是 SQL 的中间表示：select/where/join/group_by/order_by/having/distinct/limit 等槽位 + `alias_map`；`get_compiler(using)` 按后端拿编译器；`QuerySet.query` 属性访问时还会先把挂起的 `_deferred_filter` 落进去。

**（c）SQL 编译**（`django/db/models/sql/compiler.py`）：`SQLCompiler.as_sql()` 把 `Query` 翻译成 `(sql, params)`；`execute_sql(result_type)` 分 MULTI（`fetchmany` 迭代）/ SINGLE（`fetchone`）/ ROW_COUNT / CURSOR 四种取法；`EmptyResultSet` 异常表示“这个查询注定没结果”（如 `filter(pk__in=[])`），直接返回空迭代器，连库都不碰。

**（d）后端抽象**（`django/db/backends/base/base.py` 的 `BaseDatabaseWrapper`）：连接管理（`get_new_connection` / `ensure_connection` / `_prepare_cursor`）、游标、事务、schema 编辑器、introspection；四个后端 sqlite3 / postgresql / mysql / oracle 各自实现方言（占位符、DDL、类型映射），`dummy` 后端是“未配置数据库时报错”的占位。`Field.db_type(connection)` / `get_db_prep_value()` 是字段 → 列类型 / Python 值 → DB 值的翻译点。

**路由与事务**：`django/db/utils.py` 的 `ConnectionRouter` 按 `db_for_read` / `db_for_write` / `allow_migrate` 决定读写库与迁移库（多库读写分离就靠它）；`django/db/transaction.py` 的 `atomic` 是可嵌套的保存点事务（进 `atomic` 块建 savepoint，出块提交/回滚），`on_commit` 钩子只在最外层提交成功后跑。

### 6. 迁移：状态对比生成 + 图规划执行

`django/db/migrations/` 是 Django 最独特的一块，核心是“**模型状态是事实来源，迁移文件只是状态之间的差分记录**”：

- **`Migration`**（`migration.py`）：`dependencies` + `operations` 列表；`apply()` / `unapply()` 按顺序对 `ProjectState` 做操作；`initial` 标记首个迁移。
- **`ProjectState`**（`state.py`）：某个时间点的全部模型状态（`ModelState` 的集合），可以 `render()` 成真实的模型类——迁移执行时就是在内存里一步步把状态渲染出来再应用。
- **`MigrationAutodetector`**（`autodetector.py`，`_detect_changes()` + 一批 `generate_altered_*`）：把旧状态与新状态逐项对比——新增/删除模型、新增/删除/改字段、改约束、改 `db_table`、改 managers——生成 `CreateModel` / `AddField` / `AlterField` 等操作；`deep_deconstruct()` 把字段对象拆成可序列化的 `(path, args, kwargs)`，这样迁移文件才能写成 Python 代码；`MigrationWriter` 把操作序列化回文件，`serializer.py` 负责把各种值写成合法的 Python 字面量。
- **`MigrationGraph`**（`graph.py`）：依赖图，拓扑排序 + 检测环；`leaf_nodes()` 找叶子节点。
- **`MigrationExecutor`**（`executor.py`）：`migrate()` 先 `recorder.ensure_schema()` 建 `django_migrations` 记录表，再 `migration_plan()` 按图算出执行计划，**全前进或全后退，不允许混合**（混合直接抛 `InvalidMigrationPlan`）；前进时 `_migrate_all_forwards()` 按 full_plan 顺序逐个 `apply_migration()`（先把状态渲染出来，再跑 `schema_editor` 的 DDL，记入 `django_migrations`）；后退时先算出每个迁移执行前的状态，再倒序 `unapply()`；支持 `fake`（只记表不跑 DDL）和 `fake_initial`。
- **`operations/`**：DDL 操作（`CreateModel` / `DeleteModel` / `AddField` / `AlterField` / `RenameField` / `AddIndex` / `CreateModel`…）+ 数据操作（`RunPython` / `RunSQL`），每个操作都实现 `database_forwards` / `database_backwards` + `state_forwards`（只改内存状态）。
- **`MigrationOptimizer`**：合并相邻操作（如建表后立刻加字段可合并）。

关键洞见：**迁移不是“SQL 脚本”，而是“带依赖图的 Python 对象”**——这就是为什么 `makemigrations` 能自动生成、`migrate` 能双向走、`squashmigrations` 能压缩。

### 7. 模板：编译成节点树再渲染

`django/template/base.py`：`Template.__init__` 立刻 `compile_nodelist()`：`Lexer.tokenize()` 把源码切成 `Token`（TEXT / VAR `{{ }}` / BLOCK `{% %}` / COMMENT）→ `Parser.parse()` 按标签注册表把 token 流建成 `NodeList`（节点树）→ `render(context)` 时 `NodeList.render()` 逐个节点 `render()` 拼字符串。`Context` 是栈式字典（`push()` / `pop()`，模板继承靠它隔离作用域）；`Variable` 解析 `a.b.c` 时按“字典键 → 属性 → 方法调用（无参）→ 列表下标”的顺序试，失败静默为空（`string_if_invalid` 可配置）。`Engine`（`template/engine.py`）管 loaders（filesystem / app_directories / cached）与内置标签/过滤器库；`template/backends/` 提供 DTL 与 Jinja2 两个后端，`django.template.loader` 按 `TEMPLATES` 配置选后端。

### 8. 视图：FBV 与 CBV 的分工

- **FBV**：普通函数，`request` 进、`HttpResponse` 出；装饰器（`views/decorators/`：`login_required`、`cache_page`、`csrf_exempt`…）是主要复用手段。
- **CBV**（`views/generic/base.py`）：`View.as_view()` 是类方法工厂——校验 `initkwargs` 不能是 HTTP 方法名、必须是类已有属性，返回闭包 `view(request)`：每次请求 `cls(**initkwargs)` 建新实例 → `setup()`（挂 `request`/`args`/`kwargs`，`get` 存在时自动补 `head = get`）→ `dispatch()` 按 `request.method.lower()` 分发到 `get/post/put/…`，没有就 `http_method_not_allowed()`（405）；类级 `view_is_async` 要求所有 handler 同为同步或同为异步，否则 `ImproperlyConfigured`。
- **通用视图是 mixin 拼装**：`TemplateView = TemplateResponseMixin + ContextMixin + View`；`ListView = MultipleObjectTemplateResponseMixin + BaseListView`（`MultipleObjectMixin.get_queryset()` + 分页 `paginate_queryset()` + `get_context_data()`）；`DetailView` 是 `SingleObjectMixin`（按 pk/slug 取对象，404 兜底）+ 模板；`CreateView/UpdateView/DeleteView` 是 `ModelFormMixin + ProcessFormView`（GET 渲染空表单，POST 校验通过就 `form.save()`）。每个行为都拆成 `get_queryset()` / `get_template_names()` / `get_context_data()` / `form_valid()` 这样的小钩子，子类只覆写需要的钩子——这是 CBV 的全部设计哲学。

### 9. 表单：声明式字段 + 三段清洗

`forms/forms.py`：`DeclarativeFieldsMetaclass` 把类体里声明的 `Field` 实例收集到 `base_fields`（`Form` 只是 `BaseForm + 这个元类` 的语法糖）；`BaseForm.full_clean()` 三段走：`_clean_fields()`（逐字段 `field.clean()` → `clean_<name>()` 钩子）→ `_clean_form()`（`clean()` 全表单钩子）→ `_post_clean()`（ModelForm 在这里跑模型校验）；错误进 `ErrorDict`，干净数据进 `cleaned_data`；`is_valid()` 就是 `is_bound and full_clean() 后 errors 为空`。字段（`forms/fields.py`）是“`to_python()` 转换 + `validate()` 校验 + `run_validators()`”的三段式，`Widget`（`forms/widgets.py`）只管渲染成 HTML；`ModelForm`（`forms/models.py`）从模型字段自动生成表单字段，`save()` 回写模型。

### 10. 中间件：新式 callable + 旧式适配

新式中间件就是一个 callable：`__init__(self, get_response)` 存下层，`__call__(self, request)` 里“前处理 → `response = get_response(request)` → 后处理 → 返回”。`django/middleware/__init__.py` 的 `MiddlewareMixin` 把旧式 `process_request/process_view/process_response/process_exception` 四个钩子适配成新式。内置中间件示例：`CommonMiddleware`（斜杠补全、`APPEND_SLASH`、`PREPEND_WWW`）、`CsrfViewMiddleware`（token 校验）、`SecurityMiddleware`（HSTS/SSL 重定向）、`GzipMiddleware`、`LocaleMiddleware`（按请求定语言）、`CacheMiddleware`（整页缓存）、`XFrameOptionsMiddleware`、`ContentSecurityPolicyMiddleware`（6.2 新加的 CSP 中间件）。

### 11. 信号：弱引用分发

`dispatch/dispatcher.py` 的 `Signal`：`connect(receiver, sender, weak=True, dispatch_uid)` 注册，`send(sender, **named)` 按 `_live_receivers(sender)` 逐个调接收器（弱引用失效的自动清理）；`send_robust()` 单个接收器抛错不中断其余。内置信号：`request_started` / `request_finished`、`pre_save` / `post_save` / `pre_delete` / `post_delete` / `m2m_changed`、`pre_migrate` / `post_migrate`、`setting_changed`。信号是解耦的标配，但文档自己也提醒“能直接调用就别用信号”。

### 12. 管理命令与测试框架

- **管理命令**（`core/management/__init__.py`）：`execute_from_command_line(argv)` → `ManagementUtility` 解析子命令名 → `get_commands()` 扫 `INSTALLED_APPS` 里各 `management/commands/` 目录 + 内置命令 → `load_command_class()` 实例化 → `BaseCommand.execute()`（`create_parser` + `handle()`，异常转 `CommandError`）。`runserver` / `migrate` / `makemigrations` / `shell` / `collectstatic` / `createsuperuser` / `check` / `test` 都是这个机制的普通命令，`call_command()` 可在代码里直接调。
- **测试**（`test/`）：`DiscoverRunner`（`test/runner.py`）：`setup_test_environment()`（关模板调试、设测试邮件后端）→ `setup_databases()`（建测试库、跑迁移或直接建表）→ `run_tests()`（unittest 发现 + 执行，可并行 `--parallel`、可乱序 `--shuffle`）→ 拆测试库；测试客户端（`test/client.py`）直接调 WSGI handler，不起真实服务器；`TestCase` 每个测试包在事务里跑完回滚，`TransactionTestCase` 真提交。`tests/runtests.py` 是 Django 自身测试套件的入口（`python tests/runtests.py <label>`）。

### 13. 与 Flask 的对照（#22 刚做完）

| 维度 | Flask 3.2（#22） | Django 6.2（#23） |
| --- | --- | --- |
| 哲学 | 微框架：只留注册表 + 上下文 + 流水线，重活外包 | 全功能：batteries included，约定先行 |
| 规模 | `src/flask/` 约 9,566 行 | `django/` 约 166,701 行（17 倍） |
| 路由 | Werkzeug 的 `Map/Rule`，装饰器注册 | 自研解析器树 + `include()` 命名空间 + 反向解析 |
| 上下文 | 一个 `ContextVar[AppContext]`，LocalProxy | 请求对象显式传递，无全局代理；`request` 是参数不是代理 |
| ORM | 没有（SQLAlchemy 是外挂） | 自研 ORM + 迁移系统是核心竞争力 |
| 模板 | Jinja2 外包 | 自研 DTL 为默认，Jinja2 是可选后端 |
| 表单 | 没有（WTForms 是外挂） | 自研表单 + ModelForm |
| 管理命令 | Click 命令组 | 自研 `BaseCommand` + 应用内发现 |
| 中间件 | before/after 钩子 + 蓝图钩子 | 洋葱式 `get_response` 链 + 三类钩子 |
| 扩展 | 蓝图（延迟注册 + 合并） | 应用（`AppConfig` + 注册表 + `ready()`） |
| 适用 | 小服务、API、原型、嵌入其他系统 | 内容站、管理后台、业务系统、长期维护的大项目 |

一句话取舍：**Flask 是“你需要什么自己拼”，Django 是“大概率需要的东西都替你想好了”**——前者自由、后者省心；前者升级靠换件，后者升级靠跟进版本。

### 14. 对纯软件方向的价值

- **“全功能平台怎么组织”是自研工具的上限参考**：以后自研下载器/工具要加 Web 界面、配置持久化、用户系统、后台任务时，Django 的分层清单（配置中心 → 应用注册表 → 请求流水线 → ORM → 迁移 → 模板 → 表单 → 命令 → 测试）就是一份现成的“如果做大，该长成什么样”的地图。
- **可直接照抄的清单**：惰性 QuerySet（表达式树 + 编译器 + 分块取数）、迁移的“状态对比 + 依赖图 + 全前进/全后退”、洋葱中间件 + 三类钩子、CBV 的 mixin 拼装与小钩子覆写、表单三段清洗、管理命令的“应用内发现 + `BaseCommand`”模式。
- **与已做项目的对照**：#22 Flask 是微框架的极小形态，#23 Django 是全功能的极大形态，两者之间的光谱（FastAPI #26、SQLAlchemy #30 都在队列里）正好把“Web 层该做到什么程度”的取舍空间完整覆盖。

## 诚实缺口

- 2026-12-11 补跑已验证：自写 48 项全过；上游四个子集共 3,995 个测试，3,994 通过，唯一失败是 root 环境原因（见上）。上游全量（数万用例）没跑，只跑了按学习目标挑的子集。
- 只扫了结构、没逐行读的：`db/models/fields/` 各字段实现细节、`db/backends/` 四个后端的方言差异、`contrib/admin/`（约 2 万行）、`contrib/auth/` 的权限/会话细节、`utils/translation/`、`core/cache/` 后端、`template/defaulttags.py` 的全部标签、`views/debug.py` 的技术性 500 页面。
- `Query` 的 `join` 提升（`JoinPromoter`）、`select_related` 的具体拼表逻辑、`prefetch_related` 的批量查询构造只确认了入口，未逐行跟完。
- 版本是开发版 main（6.2.0 alpha），部分行为（如 CSP 中间件、MAILERS 设置）到正式版可能还会变。

## 补跑清单（2026-12-11 已做完）

```bash
cd workspace/github-lab
python3 -m venv 23-django/.venv && source 23-django/.venv/bin/activate
pip install -e ./django        # 注意：当前 main 没有 [test] extra；依赖 asgiref、sqlparse
# 上游子集（按学习目标挑，不跑全量）：
python django/tests/runtests.py basic model_inheritance queries -v 1
python django/tests/runtests.py urlpatterns view_tests middleware -v 1   # 注意：标签是 urlpatterns，不是 urlresolvers
python django/tests/runtests.py migrations.test_operations migrations.test_state -v 1
python django/tests/runtests.py template_tests forms_tests -v 1
# 自写验证已写：23-django/test_django_verify.py（48 项全过），本地测试客户端 + SQLite 内存库，验证
# 路由/视图/ORM 增删改查/表单/中间件/迁移生成与应用
```
