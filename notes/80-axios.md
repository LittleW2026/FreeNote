# #80 axios/axios —— 已完成（2026-12-12 补跑计入）

- **状态**：分析 2026-12-12 完成（当时验证被执行风险检查拦住未计入）；2026-12-12 11:09 统一批准 21 个补跑都跑、不用逐个问后，按轻到重顺序第二个补跑，**验证跑完并计入**。进度 **80/100 → 81/100**，未计入清单 20 → 19 个。
- **版本**：1.22.0，master，commit `26fd9fd4`（2026-12-08，`fix(fetch): send native FormData as multipart/form-data in Node.js (#11351)`），MIT，Star 109,468。克隆在 `axios/`（`--depth 1`）。
- **仓库自带 AGENTS.md**：这是 AI/人类共用的贡献指南，本次分析大量依据它（架构边界、拦截器顺序、错误码、安全规则、CI 顺序），它本身也是值得学的治理样本。

## 理解总结

### 1. 定位：Promise 风格的同构 HTTP 客户端

axios 是浏览器 + Node.js 通用的 HTTP 客户端，JS 生态里“发请求”的事实标准。它的意义不是发明新协议，而是**把发请求从各环境原生 API（XHR / fetch / Node http）的差异里抽出来**，给出一套统一的配置、拦截器、错误模型。对比：#21 requests 是 Python 世界的同类（Session/适配器/钩子一一对应）；#16 curl 是 C 传输引擎（底层能力）；#79 express 是服务端收请求的框架，axios 常站在它对面当客户端；#35 aiohttp 是 Python 的异步客户端。

### 2. 入口与实例化：可调用的函数对象

- `index.js` 是公开 ESM 入口，只 re-export `lib/axios.js` 的默认实例；CJS 入口是 Rollup 打包的 `dist/node/axios.cjs`，浏览器入口是 `dist/browser/axios.cjs`（package.json 的 `exports`/`browser` 字段做环境分流，Node 专属文件被映射成空实现）。
- `createInstance(defaultConfig)`（`lib/axios.js`）：`new Axios(defaultConfig)` 得到 context，再 `bind(Axios.prototype.request, context)` 造出一个**可调用的函数**，然后把 `Axios.prototype` 的方法与 context 自身属性 extend 到这个函数上。于是 `axios(url, config)`、`axios.get(...)`、`axios.create(...)` 都是同一个对象的不同面孔。
- `instance.create = (instanceConfig) => createInstance(mergeConfig(defaultConfig, instanceConfig))`：每次 create 都重新合并默认配置再建实例，实例之间默认配置互不污染。

### 3. 请求生命周期（九步）

`Axios#request`（`lib/core/Axios.js`）→ `dispatchRequest`（`lib/core/dispatchRequest.js`）：

1. `axios('url'[, config])` 允许类 fetch 写法；`mergeConfig(this.defaults, config)` 合并配置。
2. `validator.assertOptions` 校验：transitional 各开关、`paramsSerializer` 形状、拼写陷阱（`baseUrl` 提示改 `baseURL`、`withXsrfToken` 提示改 `withXSRFToken`）。校验在请求拦截器**之前**跑，只校验 schema 里列出的项，`undefined` 的项跳过。
3. `method` 默认 `get`；`allowAbsoluteUrls` 默认 `true`。
4. 头部展平：`headers.common` + 当前 method 的专属头合并进 `headers`，再包成 `AxiosHeaders`。
5. 请求拦截器链：默认 **LIFO（后注册先跑）**，因为 `transitional.legacyInterceptorReqResOrdering` 默认 `true`；设为 `false` 切 FIFO。`runWhen(config) === false` 的拦截器跳过。
6. 同步优化：如果全部请求拦截器都是 `synchronous: true`，直接同步循环跑完再 `dispatchRequest`，省掉 Promise 包装；否则整条链用 `promise.then` 串起来（请求拦截器 → dispatchRequest → 响应拦截器）。
7. `dispatchRequest`：先 `throwIfCancellationRequested`（CancelToken 或 AbortSignal 已 abort 就抛 `CanceledError`）→ `AxiosHeaders.from` 归一化 → `transformRequest` → POST/PUT/PATCH 补默认 `Content-Type` → `getAdapter` 选适配器 → 执行。
8. 适配器 resolve 后：`response.duration` 用 `performance.now()`（单调时钟，防墙钟回拨；无 High Resolution Time API 时退 `Date.now()`）计时 → `transformResponse` → `AxiosHeaders.from` 归一化响应头 → 返回。
9. `settle` 定生死：`validateStatus`（默认 `200–299`）通过则 resolve，否则 reject 为 `AxiosError`——4xx 是 `ERR_BAD_REQUEST`，5xx 是 `ERR_BAD_RESPONSE`。响应拦截器跑在 Promise 链上，**FIFO（先注册先跑）**，与请求拦截器相反。

### 4. 适配器：按能力探测，不按环境名

`lib/adapters/adapters.js`，三件套：

- `knownAdapters = { http, xhr, fetch }`；默认顺序 `['xhr', 'http', 'fetch']`。
- `getAdapter(adapters, config)`：逐个试；函数直接用，`null`/`false` 表示“已解析但不可用”，字符串查表；fetch 是 `{ get: getFetch }` 的懒加载对象。未知名字抛 `Unknown adapter 'x'`；一个都选不上抛 `ERR_NOT_SUPPORT`，并列出每个被拒的理由。
- 自定义适配器就是个 `(config) => Promise<response>` 的函数，可以直接传进 `config.adapter`；`isBuiltinAdapter` 用于区分内置与自定义。
- `lib/platform/` 做环境选择：Node 默认；浏览器构建靠 package.json / Rollup 的别名把 `lib/platform/node` 换成 `lib/platform/browser`（`isNode` 等能力标记 + `FormData`/`Blob`/`URLSearchParams` 类）。

### 5. Node http 适配器（约 1,790 行，`lib/adapters/http.js`）

重活全在这里：

- **重定向**：`follow-redirects` 包，`beforeRedirect` 钩子可干预；**代理**：`https-proxy-agent` 做 CONNECT 隧道 + `proxyFromEnv` 读环境变量，Node 22.21+/24.5+ 可用原生 `proxyEnv`；**解压**：zlib/brotli/zstd，`Accept-Encoding` 按 Node 能力拼（`gzip, compress, deflate` + `br` + `zstd`）。
- **HTTP/2**：`Http2Sessions` 会话复用；**进度**：`progressEventReducer` + `speedometer` 算速率节流上报 `onUploadProgress`/`onDownloadProgress`；**流**：`AxiosTransformStream`、`ZlibHeaderTransformStream`、`formDataToStream`。
- **取消**：`CancelToken`（ legacy）与 `AbortSignal`（现代）同时支持，任意生命周期阶段可取消；`composeSignals` 合并多个信号；结算或取消后一定移除监听器防泄漏。socket 池化细节：用 Symbol 槽位（`kAxiosSocketListener` / `kAxiosCurrentReq`）给 keep-alive socket 绑一个共享 error 监听器，避免每个请求留一个上下文。
- **安全细节**：`allowedSocketPaths` 限制 unix socket 路径；代理隧道 agent 按代理配置缓存（`tunnelingAgentCache`），key 空间有界。

### 6. mergeConfig：按 key 分策略的策略表

`lib/core/mergeConfig.js`，不是“一刀切深合并”：

| 策略 | 键 |
| --- | --- |
| `valueFromConfig2`（只取 config2） | `url`、`method`、`data` |
| `defaultToConfig2`（config2 优先，无则 config1） | `baseURL`、`transformRequest`、`transformResponse`、`timeout`、`adapter`、`responseType`、`httpAgent`、`httpsAgent`、`cancelToken`、`socketPath` 等 |
| `mergeParams`（不递归合并，防循环，`assertParamsAcyclic`） | `params` |
| `mergeHeaders`（大小写不敏感深合并） | `headers` |
| `mergeDirectKeys`（按 own-property 判定） | `validateStatus` |

- 结果是 `Object.create(null)` 的空原型对象，下游 `config.auth` 这类读取不会继承被污染的 `Object.prototype`；全程跳过 `__proto__` / `constructor` / `prototype` 三个键；合并 `params` 时用 `WeakMap` 记已拷贝对象防循环引用。
- 策略表在模块加载时建好一次；`mergeConfig` 每请求最多跑两次（方法别名一次、`_request` 一次）。

### 7. AxiosHeaders：大小写不敏感的头容器

`lib/core/AxiosHeaders.js`：`set` / `get` / `has` / `delete` / `clear` / `normalize` / `concat` / `toJSON` / `toString` + `Symbol.iterator`；内部状态放 Symbol 键槽位（不用下划线属性）。跨构建识别用品牌探测：`Axios.js` 里的 `isHeadersBucket` 检查 `Symbol.toStringTag === 'AxiosHeaders'` 加一整套方法签名，而不是只认 `instanceof`（不同构建的类身份不同）。

### 8. 错误模型：AxiosError 是唯一货币

`lib/core/AxiosError.js` + AGENTS.md：库内只抛 `AxiosError`（`message, code, config, request, response` 五元组），绝不抛裸 `Error`；第三方错误用 `AxiosError.from()` 包装。错误码是 UPPER_SNAKE_CASE 常量：`ERR_BAD_OPTION_VALUE`、`ERR_BAD_OPTION`、`ECONNABORTED`、`ETIMEDOUT`、`ECONNREFUSED`、`ERR_NETWORK`、`ERR_FR_TOO_MANY_REDIRECTS`、`ERR_DEPRECATED`、`ERR_BAD_RESPONSE`、`ERR_BAD_REQUEST`、`ERR_CANCELED`、`ERR_NOT_SUPPORT`、`ERR_INVALID_URL`、`ERR_FORM_DATA_DEPTH_EXCEEDED`。`Axios#request` 的 catch 里还会重建错误栈：把调用方帧拼到 `Caused by:` 段之前，栈-only 上报工具才不会读错。

### 9. 默认 transform：按数据类型分流

`lib/defaults/index.js`：

- **请求**：HTMLForm → `FormData`；FormData → multipart（或 JSON 内容类型时先 `formDataToJSON` 再 stringify）；ArrayBuffer / Buffer / Stream / File / Blob / ReadableStream 原样过；ArrayBufferView 取 `.buffer`；URLSearchParams → `application/x-www-form-urlencoded`；普通对象 → `application/json` + `JSON.stringify`（字符串先试 parse，合法就 trim 后原样返回）。
- **响应**：`responseType === 'json'` 或 `forcedJSONParsing`（默认 true）时 `JSON.parse`；`silentJSONParsing` 默认 true——解析失败静默返回原串；只有 `responseType: 'json'` 且 silent 关掉时，SyntaxError 才转 `ERR_BAD_RESPONSE`（`strictJSONParsing`）。

### 10. 安全设计是架构的一部分

- **原型污染防御贯穿全库**：mergeConfig、utils.merge、headers 合并三处都过滤 `__proto__` / `constructor` / `prototype`；配置用空原型对象；配置读取用 own-property 检查（`utils.hasOwnProp` / `getSafeProp`），不用原型链漫游（`in`、解构、直接 `config.foo`）。
- `dispatchRequest` 入口把拦截器可能换掉的 config 用 `toSafeFlatObject` 拍平，防止共享原型成员变成请求行为。
- `beforeRedirect` / 代理 / `socketPath` 有防 SSRF 与凭证泄漏的守卫；`withXSRFToken` 只有 `true` 才强制跨域附加 XSRF 头。
- **依赖面刻意保持极小**（AGENTS.md 原话 "the dependency surface is intentionally tiny"）；`.npmrc` 设 `ignore-scripts=true`，CI 也用 `npm ci --ignore-scripts`；`package-lock.json` 由 `lockfile-lint` 校验 npm HTTPS 源与完整性哈希；依赖更新 PR 仅维护者/bot 可提。

### 11. 构建与测试体系

- 源码是 ESM（`"type": "module"`），Rollup 打包 `dist/`（浏览器 ESM/UMD/CJS + Node CJS）；`npm run build` = `gulp clear` + rollup；`dist/` 是生成物，禁止手改；`lib/env/data.js` 是 `gulp version` 生成的版本文件。
- `npm test` = `vitest run`，Vitest 三工程（`vitest.config.js`）：`unit`（`tests/unit/**/*.test.js`，Node 环境，约 84 个测试文件，覆盖 adapters / core / helpers / utils / cancel / platform）、`browser` 与 `browser-headless`（Playwright，chromium / firefox / webkit）。
- 另有 `tests/smoke/{esm,cjs}`（测打包产物，不是源码树）、`tests/module/{cjs,esm}`（TS 4.9 / 5.x 类型兼容）、Bun / Deno smoke。CI 顺序：install → lint → build → Playwright 安装 → unit → browser headless → pack → module 与 smoke → Bun/Deno smoke。
- 仓库治理：每个 PR 必须在 `PRE_RELEASE_CHANGELOG.md` 加条目（Features / Bug Fixes / Documentation / Maintenance 四类，含兼容性说明）；PR 模板 + Conventional Commits；AI 辅助的 PR 打 `ai-assisted` 标签；`CHANGELOG.md` 只在发版时更新。

## 自写验证（2026-12-12 补跑实测：33/33 全过，两次一致）

`test_axios_verify.mjs`（Node ESM，本地 `127.0.0.1` HTTP 服务器 + axios 源码，33 项断言，9 组）：

1. 基础 GET / JSON 解析 / `response.duration` 为非负数；
2. `validateStatus` 默认与自定义（404 判 `ERR_BAD_REQUEST`）；
3. `baseURL` + `getUri` / params 序列化；
4. `transformRequest` 分流（对象→JSON、URLSearchParams→urlencoded、FormData→multipart）；
5. 拦截器顺序（请求 LIFO、响应 FIFO）、`runWhen: false` 跳过；
6. `AxiosHeaders` 大小写不敏感；
7. 实例隔离与 `mergeConfig`（逐请求配置优先）；
8. 取消（`AbortController` 与 legacy `CancelToken`，`isCancel`、`ERR_CANCELED`）；
9. 超时（`ECONNABORTED`）、重定向跟随、`axios.all`/`spread`、`isAxiosError`、适配器选择（未知名 / `ERR_NOT_SUPPORT`）。

**实测修正**：首跑 31 通过 1 失败，失败是测试期望写错、库行为是对的——
`mergeConfig({timeout:1000, url:'/a'}, {timeout:2000})` 的 `url` 是 `undefined`，
不是 `'/a'`。url/method/data 是 `valueFromConfig2` 策略，只取 config2，
config2 没有就丢弃、绝不回退 config1；timeout 是 `defaultToConfig2` 才回退。
已按实测改期望并加一条断言钉死该语义，复跑 33/33、再跑一次仍 33/33。
注释里标“待实测核对”的点全部核对成立：无效 JSON + `responseType: 'json'`
返回原串（`silentJSONParsing` 默认开，`forcedJSONParsing` 解析失败静默）；
FormData 在本机 Node 24 下走 multipart 正常（组 4 覆盖 URLSearchParams，
FormData 路径由上游 unit 覆盖）。

## 上游测试与构建（2026-12-12 补跑实测）

- 装依赖：`npm ci --ignore-scripts`，630 个包 26 秒。不装依赖连
 `import axios` 都失败（adapters.js 顶层 import http.js → follow-redirects），
 分析期判断属实。
- unit 工程（`vitest run --project unit --maxWorkers=2`，78 文件 1,888 项）：
 - 沙箱默认环境：1,869–1,870 通过、18–19 失败（两次跑数字略有浮动），
 失败全在 `tests/unit/adapters/http.test.js`（DNS 6 + 代理 7）、
 `tests/unit/helpers/proxyFromEnv.test.js`（4）、
 `tests/unit/adapters/fetch.test.js`（1）。
 - **根因定位**：沙箱环境设了 `NODE_USE_ENV_PROXY=1` 加一整套
 http_proxy/https_proxy/no_proxy 变量。Node 24 原生代理在进程启动时快照 env，
 测试运行时改 `process.env.HTTP_PROXY` 不生效；而 axios 检测到原生 proxyEnv
 支持后绕过自己的 `proxyFromEnv`，于是“设了环境代理就该走代理”的测试
 全部直连 target。单 unset proxy 变量不够，必须连 `NODE_USE_ENV_PROXY`
 一起 unset。
 - 清掉 proxy 变量与 `NODE_USE_ENV_PROXY` 后全量复跑：**1,886/1,888 通过**，
 仅剩 2 失败，皆沙箱网络环境、非库缺陷：
 1. fetch 的 `ERR_NETWORK` 测试期望 `err.cause.code === 'ENOTFOUND'`
 （请求 `notExistsUrl.in.nowhere`），沙箱 DNS 拦截使 cause 无 code
 （`undefined`）；`AxiosError: Network Error` 本身断言通过。
 2. regression 4999 直连 `https://postman-echo.com`（测试注释自带
 "Depends on network"），无代理直连被沙箱 TLS 拦截打 `EPROTO
 wrong version number`；默认环境走代理时该测试是通过的。
 - 单独复跑 `http.test.js`（清环境）：284/284 全过；
 `proxyFromEnv.test.js`（清环境）：全过。
- 构建：`npm run build`（gulp clear + Rollup）产物齐全——
 `dist/axios.min.js` 78.31 kB → gzip 26.79 kB、`dist/browser/axios.cjs`、
 `dist/node/axios.cjs`、`dist/esm/`。`npm run lint`（eslint lib/**/*.js）干净。
- browser / browser-headless 工程（Playwright + chromium/firefox/webkit）未跑，
 沙箱里没必要；smoke/module/Bun/Deno 套件未跑。

## 诚实缺口

- browser 工程没跑：xhr/fetch 在真实浏览器里的行为（CORS、XSRF 头、进度事件）
 只读了源码，未实测。smoke（打包产物）、module（TS 类型兼容）、Bun/Deno 未跑。
- 没读完的：`lib/utils.js`（约 600 行工具函数，只扫了导出名）、
 `lib/helpers/toFormData.js` / `toURLEncodedForm.js` 的序列化细节、
 `lib/adapters/fetch.js` 与 `xhr.js` 的完整实现、`index.d.ts` 的类型声明。
- HTTP/2、代理隧道、unix socket、进度节流靠上游 unit 覆盖，未自写实测。

## 补跑记录（2026-12-12 已执行完毕）

原补跑清单 8 步已全部执行：`npm ci --ignore-scripts` → 自写验证 33/33 →
上游 unit 工程（清沙箱 proxy 环境后 1,886/1,888，2 失败皆环境）→
`npm run build` + `npm run lint` 全过 → 台账更新（81/100，未计入 19 个）。
给后面补跑项目的环境教训：沙箱的 `NODE_USE_ENV_PROXY=1` + proxy 变量会让
任何“运行时改 process.env 代理”的测试失效，跑代理相关测试前先
`env -u http_proxy -u https_proxy -u HTTP_PROXY -u HTTPS_PROXY -u no_proxy
-u NO_PROXY -u all_proxy -u ALL_PROXY -u NODE_USE_ENV_PROXY`。
