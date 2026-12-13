# #79 expressjs/express —— 已完成（2026-12-12）

- **状态**：✅ **已完成**。自写验证 **40/40 全过**（`79-express/test_express_verify.js`，两次运行一致）；上游 `npm test`（mocha）**1,290 项全过、0 失败**。进度 **67/100 → 68/100**。
- **版本**：**5.3.0**，master，commit `43fca52d28a422c8be48fd489cbd4f2d6152bab6`（`deps: body-parser@^2.4.0 (#7563)`），MIT，Star **69,778**。Node 要求 `>= 18`，实测用 Node v24.22.1。
- **定位**：Node.js 的 Web 应用框架——\"Fast, unopinionated, minimalist web framework\"。它本身不做 HTTP 服务器（`http.createServer(app)` 才是服务器），而是给 Node 原生 `req`/`res` 套上一层\"中间件流水线 + 路由 + 响应工具\"，是 Node 生态里被引用最多的库之一（Koa、NestJS、Feathers 等都受它影响或直接长在它上面）。

## 理解总结

### 一句话

Express 5 = **一个可调用的 app 函数（EventEmitter + application 原型混入）+ 惰性创建的 Router（外包的 `router` 包，Layer/Route 两级 + path-to-regexp v8）+ req/res 原型扩展（`Object.setPrototypeOf` 换原型）+ 三个设置编译器（etag / query parser / trust proxy）+ 视图层（View + 引擎注册 + view cache）**。本体只有 2,776 行，28 个运行时依赖——重活全外包：路由给 `router`、请求体给 `body-parser`、静态文件给 `serve-static`、错误收尾给 `finalhandler`、ETag 给 `etag`、代理地址给 `proxy-addr`。

### 仓库布局

- `lib/`：`express.js`（81 行，工厂函数）、`application.js`（631 行，app 原型）、`request.js`（527 行，req 扩展）、`response.js`（1,050 行，res 扩展）、`utils.js`（271 行，三个编译器 + 类型归一化）、`view.js`（205 行，视图查找与渲染）。
- `index.js`（11 行）：只做 `module.exports = require('./lib/express')`。
- `test/`：74 个测试文件（`test/*.js` 单元 + `test/acceptance/*.js` 端到端），`test/support/env.js` 只做两件事：`NODE_ENV=test`、`NO_DEPRECATION=body-parser,express`。测试跑 mocha + `--check-leaks`。
- `examples/`：26 个示例目录（auth/content-negotiation/cookie-sessions/downloads/ejs/error-pages/hello-world/markdown/multi-router/mvc/online/params/resource/route-map/route-middleware/route-separation/search 等）。
- 依赖：运行时 28 个（见下），dev 依赖 16 个（eslint、mocha、nyc、supertest 等）。`package.json` 的 `files` 只有 `LICENSE`、`Readme.md`、`index.js`、`lib/`——发包时不含 test/examples。

### 应用形态：app 是一个函数

`createApplication()`（`lib/express.js`）返回一个函数 `app(req, res, next) { app.handle(req, res, next) }`，再用 `merge-descriptors` 把 `EventEmitter.prototype` 和 `application.js` 的 `proto` 混入这个函数对象。所以 app 既能直接当 `http.createServer(app)` 的回调，又有 `.use/.get/.set/.listen` 等方法，还能 `app.on('mount')`。

`app.request` / `app.response` 是用 `Object.create(req, { app: { value: app } })` 造出的原型对象——每个请求进来时，`app.handle` 用 `Object.setPrototypeOf(req, this.request)` 把原生 `IncomingMessage` 的原型换成它（res 同理）。这就是 req/res 扩展的全部机制：**不包装、不代理，直接换原型**，所以 `req.app`、`res.app`、`req.res`、`res.req` 都是现成的，性能开销只有一个 `setPrototypeOf`。

### 请求旅程：handle → router → Layer → Route → next

1. `app.handle(req, res, callback)`：没给 callback 就用 `finalhandler(req, res, { env, onerror: logerror })` 当收尾；`x-powered-by` 开着就写 `X-Powered-By: Express`；挂 `req.res`/`res.req` 循环引用；换原型；`res.locals` 没建就建一个空对象；最后 `this.router.handle(req, res, done)`。
2. `this.router` 是**惰性 getter**（`app.init` 里 `Object.defineProperty`）：第一次访问才 `new Router({ caseSensitive, strict })`，设置从 `case sensitive routing` / `strict routing` 读。所以 `app.get('/x')` 之前 router 根本不存在。
3. Router（外包 `router@2.3.0`，1,610 行）内部是两级：`Router` 持有一串 `Layer`（每个中间件/挂载点一层），`Route` 是挂在 Layer 上的\"同一路径多方法\"栈。匹配用 `path-to-regexp@8` 编译路径模板；`Layer.handleRequest` 按序调 handler，`next()` 交棒，`next(err)` 跳到 4 参数错误中间件，`next('route')` 跳过当前 Route 剩余 handler。`next('router')` 则跳出整个 router。
4. 没人接住 → 回到 `finalhandler`：404（`Cannot GET /path`）、500（错误页，development 下带堆栈）。

### 设置是编译器：三个 `app.set` 触发点

`app.set(setting, val)` 对三个设置有特殊处理——值一变就**编译**出一个函数存进 settings：

- `etag` → `compileETag(val)`：`false` → 不生成；`'weak'` → `wetag`；`'strong'` → `etag`；函数 → 原样用。默认 `'weak'`。`res.send` 时 `etag fn` 对 body 算 `W/"长度-Base64哈希"`，再配合 `req.fresh`（`fresh` 包，If-None-Match / If-Modified-Since，GET/HEAD/QUERY 才判鲜）命中就 `304`。
- `query parser` → `compileQueryParser(val)`：`'simple'` 用 Node 内置 `querystring`（`a[b]=1` 不展开）；`'extended'` 用 `qs`（展开嵌套对象/数组）；函数 → 原样用。**5.2.0 曾把 extended 改成默认，5.2.1 又撤回**（History.md 有记，CVE-2024-51999 已被拒收），现在默认仍是 `'simple'`。
- `trust proxy` → `compileTrust(val)`：`true`/`false`/数字（跳过几层）/IP 字符串/数组/函数 → 编译成 `trust proxy fn`，供 `proxy-addr` 用。`req.ip` = 第一跳（最左边的 X-Forwarded-For），`req.ips` = `proxyaddr.all().reverse().pop()`（XFF 全链，去掉 socket 地址），`req.protocol` 读 `X-Forwarded-Proto`。

### res：send 是类型分发器

`res.send(body)` 按 `typeof` 分发（`lib/response.js:126`）：string → 按已有 Content-Type 或 `type('html')`；Buffer → `application/octet-stream`；对象/数组/null → `res.json()`；**数字/布尔也走 `res.json()`**——这是 Express 5 的 breaking change，`res.send(201)` 不再像 v4 那样设状态码 201 发 `"Created"`，而是状态码 200、体 `201`、Content-Type `application/json`（已实测钉死）。发之前算 ETag、判 `req.fresh`（鲜就 304）、204/304 去 Content-Type/Content-Length、205 清体、HEAD 只发头。

其余 res 工具：`res.json`（`json replacer` / `json spaces` / `json escape` 三设置）、`res.jsonp`（默认回调名 `callback`，可改 `jsonp callback name`）、`res.redirect`（默认 302，`res.location` 只设头）、`res.sendStatus`（状态文本）、`res.sendFile` / `res.download`（`send` 包 + `content-disposition` 包，安全文件名不加引号）、`res.format`（按 Accept 选格式，无匹配走 `default`，常用来发 406）、`res.cookie` / `res.clearCookie`（`cookie` 包）、`res.type` / `res.append` / `res.vary` / `res.links` / `res.get` / `res.set`（`res.header` 别名）。

### req：读请求的三类扩展

- **寻址**：`req.params`（路由参数）、`req.query`（经 query parser 编译出的函数解析）、`req.path` / `req.hostname` / `req.protocol` / `req.secure` / `req.subdomains`（`subdomain offset` 默认 2，`a.b.example.com` → `['b', 'a']`）、`req.ip` / `req.ips`、`req.xhr`（`X-Requested-With: XMLHttpRequest`）。
- **协商**：`req.get` / `req.header`（大小写不敏感）、`req.accepts` / `req.acceptsEncodings` / `req.acceptsCharsets` / `req.acceptsLanguages`（`accepts` 包，按 q 值排序返回最佳匹配）、`req.is`（`type-is` 包，**返回匹配到的类型名本身**如 `'json'`，不是完整 MIME）、`req.range`（`range-parser` 包）。
- **新鲜度**：`req.fresh` / `req.stale`（`fresh` 包，GET/HEAD/QUERY 才判，5.3.0 刚把 QUERY 加进来）。

### 视图：View 对象缓存，引擎每次都调

`app.render(name, options, callback)`：`renderOptions = { ...this.locals, ...opts._locals, ...opts }`；`cache` 默认跟 `view cache` 设置（production 下 init 时默认开）；`cache[name]` 命中就直接用缓存的 `View` 对象，否则 `new View(name, { defaultEngine, root, engines })` 做 lookup（`<dir>/<name>.<ext>`，再试 `<dir>/<name>/index.<ext>`，`fs.statSync` 判文件存在），找不到就报错 `Failed to lookup view "x" in views directory "..."`；命中/新建后都调 `tryRender(view, ...)` → `view.render()` → `this.engine(path, options, cb)`。

**实测钉死的语义**：view cache 缓存的是 `View` 对象（路径解析 + 引擎查找），**不是渲染结果**——`View.prototype.render` 每次都会调引擎。验证方法：用不读磁盘的引擎，第一次渲染后把模板文件改名，缓存开时第二次渲染仍成功（lookup 被跳过），缓存关时报 `Failed to lookup view`；两种情况下引擎调用次数都等于渲染次数。

引擎注册：`app.engine('tpl', fn)` 存 `this.engines['.tpl']`；没注册又没给扩展名时先报 `No default engine was specified and no extension was provided`（不是 lookup 失败）。`res.render` 只是把 `res.locals` 塞进 `opts._locals` 再调 `app.render`。

### 挂载子应用：原型链继承

`app.use('/admin', subApp)`：`fn.mountpath = '/admin'`，`fn.parent = this`，挂一个包装中间件，子应用处理完后把 `req`/`res` 原型恢复到父应用的 `request`/`response`；再发 `mount` 事件。子应用 `mount` 时继承父级的 `trust proxy fn`（若子应用没自己设过）、并把自己的 `request`/`response`/`engines`/`settings` 的原型链指向父级的对应对象——所以子应用读不到自己没设的设置时会沿原型链读到父级的。`sub.path()` 沿 `parent` 链拼出完整挂载路径（`/blog/admin`）。

### Express 5 相对 v4 的关键变化（本快照 5.3.0 已落地）

- 路由逻辑彻底外包：`router` 从内置模块变成独立依赖（`router@2.3.0`，`path-to-regexp@8`）。
- `res.send(数字)` 不再当状态码（见上）。
- `app.router` 惰性创建；`req.query` 默认仍是 `'simple'`（5.2.0 的 extended 默认已被 5.2.1 撤回）。
- `req.fresh` 覆盖 GET/HEAD/QUERY（5.3.0 新增 QUERY）。
- `res.send` 里 Content-Length 与 Transfer-Encoding 不再共存（5.3.0 修的头冲突 bug）。
- `res.redirect` 的 HTML 响应补了 `<!DOCTYPE html>` / `<title>` / `<body>`（5.3.0）。
- `body-parser@2`、`qs@6.16`（修了 CVE-2026-2391 等三个 qs 漏洞）、`proxy-addr@2.0.8`（修 CVE-2026-90711）。

### 依赖表（运行时 28 个，`package.json`）

`accepts`、`body-parser`、`content-disposition`、`content-type`、`cookie`、`cookie-signature`、`debug`、`depd`、`encodeurl`、`escape-html`、`etag`、`finalhandler`、`fresh`、`http-errors`、`merge-descriptors`、`mime-types`、`on-finished`、`once`、`parseurl`、`proxy-addr`、`qs`、`range-parser`、`router`、`send`、`serve-static`、`statuses`、`type-is`、`vary`。

### 规模

- 本体：`lib/` 6 个文件 2,776 行；`index.js` 11 行。
- `router@2.3.0`：`index.js` 784 行 + `lib/` 5 个文件（layer 354、route 248、param 47、tracing 173、symbols 4），共 1,610 行。
- `npm install` 后 `node_modules` 304 个包。

## 自写验证：40/40 全过（`test_express_verify.js`，两次运行一致）

分组（每组都是真实 HTTP 往返，`127.0.0.1` 随机端口）：

1. **应用形态**（7 项）：createApplication 返回可调用函数；app 是 EventEmitter；默认设置（x-powered-by 开、etag weak、env development、query parser simple、subdomain offset 2、trust proxy 关、jsonp callback name）；set/get/enable/disable 链式；`app.get` 单参数读设置、多参数注册路由；express 暴露 Router/Route/中间件/json/static/application/request/response；app.request/app.response 原型带 app 引用。
2. **路由与中间件**（7 项）：GET 路由 + 路径参数 + 查询字符串；中间件按序执行、`next()` 交棒、`res.locals` 透传；`app.all` 覆盖所有方法、`app.route` 链式多方法；未匹配路由 → finalhandler 404 + `X-Powered-By: Express`；抛错进 4 参数错误中间件可恢复；无错误中间件时抛错 → finalhandler 500；`next('route')` 跳过当前路由剩余 handler；`app.param` 预处理路径参数。
3. **挂载子应用**（2 项）：mountpath、mount 事件、settings 继承；子应用处理完后 req/res 原型恢复到父应用。
4. **req 扩展**（5 项）：`req.get` 大小写不敏感 + `req.accepts` 内容协商；query parser simple 不展开嵌套、extended 用 qs 展开；`req.ip`/`ips`/`protocol`/`hostname`/`xhr`/`subdomains`/`secure`/`path`；trust proxy 开启后 `req.ip` 取 XFF 首个、`req.ips` 为 XFF 全链；`req.is` / `req.range`。
5. **res 扩展**（8 项）：`res.send` 按类型分发（对象→JSON、**数字→JSON 数字**、Buffer 原样、字符串→text/html）；`res.json` / `status` 链式 / `sendStatus` / `jsonp` 回调；`res.redirect` 302/301 + `res.location`；`res.cookie` / `clearCookie` 的 Set-Cookie 往返；`res.type` / `append` / `vary` / `links`；`res.format` 按 Accept 选格式、无匹配 406；默认 weak ETag、If-None-Match 命中 304、etag 关掉无 ETag 头；`res.sendFile` / `download`。
6. **内置 body 解析与静态文件**（3 项）：`express.json` / `urlencoded` / `text` / `raw` 解析请求体；非法 JSON → 400；`express.static` 提供目录文件、缺失 404。
7. **视图渲染**（2 项）：`app.engine` + `app.render` 自定义引擎 + view cache 语义（改名探针 + 缓存开关对照）；查不到视图 → 500 `Failed to lookup view`。
8. **路由细节**（4 项）：大小写敏感 + 严格路由影响匹配；`express.Router` 独立中间件栈 + `mergeParams`；`app.listen` 返回 `http.Server`、同个 app 可挂原生 http 服务器；HEAD 自动由 GET 路由处理只返头；`app.options`。

调试中修正的 5 处自写期望（库行为逐条核对是对的）：`res.send(201)` 是 v5 breaking change（数字走 `res.json`，状态码 200）；`req.is('json')` 返回类型名 `'json'` 不是完整 MIME；ETag 值是 `长度-Base64哈希` 形；`content-disposition` 安全文件名不加引号；view cache 缓存 View 对象不缓存渲染结果；`req.ips` 是 XFF 全链去 socket 地址。

## 上游测试：1,290/1,290 全过

`npm test` 即 `mocha --require test/support/env --reporter spec --check-leaks test/ test/acceptance/`，实测用 dot reporter 跑：**1,290 passing，0 failing，0 pending，约 4 秒**。唯一输出是一条 Node 的 `DeprecationWarning: url.parse() behavior is not standardized…`（某个依赖仍用 `url.parse`，非失败）。

## 诚实缺口

- 没跑 `test-ci` / `test-cov`（nyc 覆盖率），只跑了 `npm test` 本身。
- 没测 HTTPS 服务器、HTTP/2、WebSocket 升级（Express 本身不处理这些，全靠 Node http/https 模块）。
- 没测模板引擎真实集成（ejs 在 dev 依赖里，`test/acceptance/ejs.js` 属上游套件已跑过；自写验证只用自定义引擎）。
- 没测 `serve-static` 的 Range/缓存细节（只测了基本提供与 404；上游套件覆盖了）。
- 没测集群/多进程（Express 无内置集群，靠 PM2/cluster 模块）。

## 与已做项目的对照

- vs #16 curl / #57 valkey / #54 mosquitto：那些是\"协议 + 状态机\"，Express 是\"回调 + 原型\"——Node 的 HTTP 服务器只给裸 `req`/`res`，Express 的全部工作就是给这两个对象换原型、排中间件队。
- vs #26 fastapi / #22 flask / #23 django：同是 Web 框架，但 Express 没有 ORM、没有模板引擎内置、没有依赖注入——\"unopinionated\" 是真的，路由之外几乎全外包，连 body 解析都是独立包。
- vs #37 gin：Gin 是编译型、路由树 + 上下文对象一次分配；Express 是解释型、原型链 + 闭包中间件，慢在灵活，赢在生态。
- vs #55 nginx：nginx 在进程外做反向代理/静态文件，Express 在进程内做应用逻辑；生产部署常是 nginx 在前、Express 在后。
- vs #5 stb / #71 flatbuffers：同样\"薄\"，但 stb/flatbuffers 是零依赖的单文件，Express 的\"薄\"是靠 28 个依赖分摊——npm 生态的典型分工。

## 构建踩坑

- `npm install` 一次成功（304 个包，约 30 秒），走默认 registry 即可；内存紧张时加 `NODE_OPTIONS=--max-old-space-size=384`，`npm install --no-audit --no-fund --prefer-offline`，缓存放 `~/tmp-build/express-npm-cache`。
- `npm test` 全量只要约 4 秒（1,290 项），不需要范围验证收口——这次是全量跑完的。
- 自写验证用原生 `node:http` 客户端对 `127.0.0.1` 随机端口发请求，不依赖 supertest；临时文件放 `os.tmpdir()` 并在 finally 里清理。

## 记录位置

- 理解总结 + 实测 + 缺口：`79-express/README.md`（本文件）
- 自写验证：`79-express/test_express_verify.js`（40 项）
- 克隆：`express/`（`--depth 1`，commit `43fca52d`）；上游日志：`~/tmp-build/express-mocha.log`
