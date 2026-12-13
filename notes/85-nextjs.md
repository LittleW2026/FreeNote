# #85 vercel/next.js —— 已完成（2026-12-12 补跑计入）

- **状态**：✅ **已完成计入。进度 96/100 → 97/100。**（初版只做分析、验证被执行风险检查拦住；2026-12-12 统一批准 21 个补跑后实测补齐。）
- **版本**：16.6.0-canary.16，master，commit `1ec8ddf6`（"Turbopack: refresh stale worker snapshots after createWorker update (#103247)"），MIT，Star 144,055。
- **克隆**：`github-lab/next.js/`（`--depth 1`，342 MB；补跑时 pnpm install 后 node_modules + dist 数 GB）。

## 理解总结

Next.js 不是“一个 React 服务器渲染库”，而是**一台以 React Server Components 为中心的整站机器**：文件即路由、构建即分发、服务端与客户端共享同一套组件模型。它把三件过去分属不同工具的事——打包（webpack/Turbopack）、服务端渲染（SSR/SSG/ISR）、客户端路由（SPA 导航）——收进同一个约定里，让开发者只写 `app/` 下的组件，剩下的事（分包、预渲染、缓存、流式、图片优化）由框架在构建期和请求期自动决定。

### 1. 仓库形态：pnpm monorepo + Rust 双引擎

- 根 `package.json`：`packageManager: pnpm@12.23.0`，`engines: node >= 20.9.0`；23 个 workspace 包（`packages/`）：`next` 本体、`create-next-app`、`next-swc`（原生绑定）、`eslint-plugin-next`、`font`（`next/font`）、`third-parties`、`next-mcp`、`next-rspack`、`next-mdx` 等；另有 `turbopack/`（git subtree，58 个 crate）与 `crates/`（10 个 crate，SWC 变换与 next-core）。
- 核心包 `packages/next` 16.6.0-canary.16：`main` 是 `./dist/server/next.js`，`bin` 是 `dist/bin/next`；运行时依赖刻意极少（`@next/env`、`@swc/helpers`、postcss、styled-jsx 等 6 个），重活全靠 peer 的 react/react-dom（18.2 或 19）与构建时拉进来的 devDependencies（webpack 5.98、@swc/core、turbo、jest 29 等）。
- `packages/next/src` 共 1,807 个 TS/TSX 文件，分 `server/`（服务端运行时）、`client/`（浏览器运行时）、`build/`（构建管线）、`shared/lib/`（两端共享的纯函数）、`compiled/`（vendored 的第三方依赖，webpack、babel、postcss 等都被编译进来，避免版本冲突）、`telemetry/`、`trace/`、`export/`。
- 构建用 turbo（`pnpm build` 调 `turbo run build`），`packages/next` 自己的构建是 taskr（`taskr release`，见 `taskfile-webpack.js`/`taskfile-ncc.js`/`taskfile-swc.js`）。

### 2. 请求处理：router-server 与 render-server 分家

- **入口**：`src/server/next.ts` 默认导出 `createServer`（程序化 API `next(options)`）；CLI 是 `src/bin/next.ts` → `src/cli/next-{dev,build,start}.ts`。
- **两层服务器**（本版 canary 的新架构）：`src/server/lib/router-server.ts` 是前端路由服务器——接请求、过 proxy（中间件的新名字）、解析路由、做静态文件与压缩，再把渲染请求交给 `src/server/lib/render-server.ts`；`src/server/next-server.ts` 的 `NextNodeServer extends BaseServer`（`src/server/base-server.ts`，3,597 行）是渲染侧的基类，负责按路由定义派发到各 route module。
- **Route Module 抽象**（`src/server/route-modules/route-module.ts`，1,416 行）：每种路由一个 module——`app-page`（App Router 页面）、`app-route`（Route Handler）、`pages`（Pages Router）、`pages-api`（API Routes）。`BaseServer` 不直接渲染页面，只做：解析 URL → 匹配路由定义 → 交给对应 module 的 `handle()`。这是 Next.js 能同时承载两套路由范式的关键：路由表是数据（`route-definitions/`），渲染是按定义分发的插件。
- **内部请求头过滤**（AGENTS.md 特别提醒的安全点）：`filterInternalHeaders()` 在 `src/server/lib/server-ipc/utils.ts`，在 router-server 入口处剥掉 `INTERNAL_HEADERS` 清单里的内部头，防止外部攻击者伪造框架内部信号。
- **开发服务器**：`src/cli/next-dev.ts` → `src/server/dev/next-dev-server.ts`，dev 下 Turbopack 是默认打包器（`next dev --webpack` 才走 webpack，没有 `--no-turbopack` 旗标）；`NEXT_TELEMETRY_DISABLED=1` 关遥测。

### 3. App Router：React Server Components 落地的整套管线

- **服务端渲染**（`src/server/app-render/app-render.tsx`，11,441 行——全仓最大的单个文件）：入口 `renderToHTMLOrFlight` 一类函数，内部按渲染模式分叉——静态预渲染（`continueStaticPrerender`）、动态预渲染（`continueDynamicPrerender`）、流式恢复（`continueDynamicHTMLResumeNode/Web`）、回退预渲染（`continueStaticFallbackPrerender`）。输出两路并行：给浏览器的 HTML 用 React Fizz 流式写出（`renderToWebFizzStream`），给客户端路由用的 RSC payload 用 Flight 流写出（`renderToWebFlightStream`），两路通过 `teeStream`/`chainStreams` 从同一棵组件树分叉。
- **Loader Tree → 渲染树**：`create-component-tree.tsx` 把构建期收集的 loader tree（路由段 → layout/page/loading/error/not-found 的映射）走成 React 元素树；`create-transport-tree-from-loader-tree.ts` 则把它翻成能序列化进 Flight 的 transport tree。`walk-tree-with-flight-router-state.tsx` 按客户端发来的 router state 只渲染变化的段。
- **Async Storage 分层**（`src/server/app-render/` 下一排 `*-async-storage*.ts`）：`workAsyncStorage`（构建/请求级工作单元）、`actionAsyncStorage`（Server Action）、`afterTaskAsyncStorage`（`after()` 回调）——用 Node 的 AsyncLocalStorage 把“当前在渲染哪个请求、哪个段”隐式传给 `headers()`/`cookies()`/`fetch()` 这类动态 API，而不用显式传参。这是动态 API 能在任意深度的组件里直接调用的技术底座。
- **客户端路由状态机**（`src/client/components/router-reducer/router-reducer.ts`，69 行——小得反直觉）：一个 `useReducer`，六个 action——`ACTION_NAVIGATE`（导航）、`ACTION_SERVER_PATCH`（服务端补丁）、`ACTION_RESTORE`（恢复）、`ACTION_REFRESH`（刷新）、`ACTION_HMR_REFRESH`（开发热更新）、`ACTION_SERVER_ACTION`（Server Action），各自由 `reducers/` 下的独立 reducer 处理。服务端渲染时 reducer 是 noop（`typeof window === 'undefined' ? serverReducer : clientReducer`），靠 tree-shaking 把客户端代码从服务端包里剔掉。
- **导航的数据协议**：`fetch-server-response.ts`（775 行）发 RSC 请求（`RSC: 1` 头 + `Next-Router-State-Tree` 头），拿回 Flight payload；`flight-data-helpers.ts` 解析；`segment-cache/`（本版新能力）与 `instant-*`（instant navigation / instant validation，见 `errors/instant-*.mdx` 一批新错误页）做预取与即时导航的缓存。`prefetch.ts` 管 `<Link>` 的预取策略。
- **Server Actions**：`action-handler.ts`（app-render 下）接收 POST 的 action 请求，`app-call-server.ts`/`concurrent-call-server.ts`/`sequential-call-server.ts` 是客户端调用侧（并发与串行两种调用队列，`use-action-queue.ts`）。
- **缓存体系**（三层，容易混淆）：（1）`src/server/lib/incremental-cache/`（文件系统缓存 + 内存缓存，ISR 的底座）；（2）`src/server/use-cache/`（`'use cache'` 指令 + `cacheLife`/`cacheTag`/`cache-life-profile.ts`，本版的 Cache Components 模型——`cacheComponents` 已是顶层配置，PPR 已并入其中，见 `config-shared.ts:1537`）；（3）`src/server/response-cache/` + `resume-data-cache/`（渲染结果与可恢复数据的缓存）。`revalidatePath`/`revalidateTag` 走 `revalidation-utils.ts`。
- **`after()`**（`src/server/after/after.ts`）：`after(task)` 把工作推迟到响应发出后执行（日志、分析、次要写操作），`after-context.ts`/`builtin-request-context.ts` 管执行上下文。

### 4. 构建管线：`src/build/index.ts`（5,364 行）

- `export default async function build()`（行 1292）按阶段跑：`generateBuildId`（行 1289）→ `loadCustomRoutes`（行 1541，rewrites/redirects/headers）→ `generateRoutesManifest`（行 2028）→ 编译（Turbopack 默认，`build/turbopack-build/`；webpack 走 `build/webpack-config.ts` 3,029 行 + `build/webpack/`）→ `getStaticInfoIncludingLayouts`（行 2830/3252，静态分析每个页面：用到了哪些动态 API、是不是静态）→ `collectBuildTraces`（行 2201/3326，`@vercel/nft` 文件追踪，决定 `standalone` 输出要带哪些文件）→ `exportApp`（行 1252，静态导出/预渲染）→ 写一堆 manifest（`routes-manifest.json`、`prerender-manifest.json`、`build-manifest.json`、`images-manifest.json` 等）。
- **路由发现**：`build/route-discovery.ts` + `build/file-classifier.ts` 扫 `app/` 与 `pages/` 目录，把文件路径翻成路由定义；`build/segment-config/` 解析每个段的 `dynamic`/`revalidate`/`runtime` 等段配置；`build/validate-app-paths.ts` 校验路径合法性（冲突路由、保留字）。
- **编译器**：SWC（Rust）做单文件变换与压缩，替代 Babel 与 Terser（`docs/03-architecture/nextjs-compiler.mdx` 自称比 Babel 快 17 倍、构建快约 5 倍、Fast Refresh 快约 3 倍）；`crates/next-custom-transforms/` 是 Next.js 自己的 SWC 变换（`'use client'`/`'use server'` 指令处理、styled-jsx 等）；`packages/next-swc` 是 NAPI 绑定，`scripts/install-native.mjs` 在 `pnpm install` 后拉取已发布的对应平台原生二进制（AGENTS.md：不要 `pnpm build-all`，除非改了 Rust 代码）。
- **类型生成**：`build/next-config-ts/` 支持 TS 版 `next.config.ts`；`server/lib/router-utils/typegen.ts` 生成路由的类型（`typedRoutes`）。
- **配置**：`src/server/config-shared.ts`（2,935 行）定义 `NextConfig` 全量类型，`config-schema.ts` 做 zod 校验，`config.ts`（2,842 行）做加载与归一化（`finalizeConfig` 回填默认值，如 `cacheLife` 的 default profile、`useCacheTimeout` 默认 90% 的 `staticPageGenerationTimeout`）。配置分七个 PHASE（`PHASE_EXPORT`/`PHASE_PRODUCTION_BUILD`/`PHASE_PRODUCTION_SERVER`/`PHASE_DEVELOPMENT_SERVER`/`PHASE_TEST`/`PHASE_INFO`/`PHASE_ANALYZE`，`shared/lib/constants.ts:70-76`），同一份 `next.config.js` 按阶段拿到不同上下文。

### 5. 两套路由范式与其它子系统

- **App Router**（`app/`）：layout（嵌套布局）+ page + loading（Suspense 边界）+ error（错误边界）+ not-found + route（Route Handler）+ template + 默认约定文件；支持动态段 `[slug]`、catch-all `[...slug]`、可选 catch-all `[[...slug]]`、路由组 `(group)`、拦截路由 `(.)`/`(..)`、平行路由 `@slot`；`shared/lib/router/utils/` 下有全套纯函数（`route-regex.ts` 生成匹配正则、`sorted-routes.ts` 排序、`interception-routes.ts`、`get-next-pathname-info.ts`、`resolve-rewrites.ts`）。
- **Pages Router**（`pages/`，仍在维护）：`getServerSideProps`/`getStaticProps`/`getStaticPaths` 三件套，`_app`/`_document` 自定义壳，`src/server/render.tsx` 是其渲染入口。
- **Proxy（中间件的新名字）**：`proxy.ts` 取代 `middleware.ts`（`errors/middleware-to-proxy.mdx` 等迁移文档）；运行时在 Edge Runtime（`src/server/web/`，`adapter.ts` 的 `adapter()` 是入口，`sandbox/` 是 edge 沙箱，`spec-extension/` 是 `NextRequest`/`NextResponse`）；`src/server/web/exports/` 是公开的 edge API 面。
- **图片与字体**：`src/server/image-optimizer.ts`（1,363 行）+ `image-optimizer/`，`/_next/image` 端点按需转码（默认 sharp，可选）；`packages/font/`（`next/font`，构建期下载并子集化 Google Fonts，`scripts/update-google-fonts.js` 维护字体清单）。
- **其它包**：`create-next-app`（脚手架 CLI）、`eslint-plugin-next`（框架专属 lint，如禁止 `<img>`、禁止同步 script）、`next-codemod`（升级 codemod）、`next-mcp`（把 App Router route handler 暴露成 MCP server）、`next-bundle-analyzer`、`third-parties`（GA/GTM 等第三方脚本集成）。
- **遥测与追踪**：`src/telemetry/`（匿名使用统计，可关）与 `src/trace/`（构建/请求的 span 追踪，可上传 Jaeger）。
- **错误页即文档**：`errors/` 下 200+ 个 `.mdx`，每个错误码一篇（`dynamic-server-error`、`prerender-error`、`sync-dynamic-apis` 等），框架报错时直接链到对应文档。

### 6. 测试体系

- `test/` 下 2,892 个 `*.test.*` 文件；`test/unit/` 113 个顶层条目（纯函数单测，如路由正则、config、fetch patch）；`test/e2e/` + `test/development/` + `test/production/` 共 629 个一级目录（每个目录一个 fixture 应用 + 一个或多个 `.test.ts`，用真实浏览器 Playwright 跑）。
- 根脚本：`test-unit` = `jest test/unit/ packages/next/ packages/font`（快、无浏览器）；`test` = `scripts/run-jest.sh --bundler=webpack --headless`；按模式 × 打包器分 `test-dev-turbo` / `test-dev-webpack` / `test-start-turbo` / `test-start-webpack` / `test-dev-rspack` 等；`test-routing` = `node scripts/test-routing.mjs`；`test-types` = `tsc`。AGENTS.md 明确要求优先写集成测试而非单测，单测只留给复杂算法。
- 另有 `evals/`（agent 评估套件）与 `bench/`（渲染管线、dev 启动等基准）。

### 对照

- vs #77 react：React 只给组件模型与调度（Fiber/Lane/Fizz/Flight 是“语言”），Next.js 是把这门语言变成完整网站的“操作系统”——路由、构建、缓存、部署约定全是它定的；没有 Next.js，React 只是个库。
- vs #83 vite：Vite 是“开发不打包、生产 Rolldown”的通用构建器，Next.js 是“约定大于配置”的全栈框架——Vite 把选择权留给用户，Next.js 把选择做进约定里（文件即路由、服务端组件默认）；两者都依赖 SWC/Rolldown 一类原生速度件，但 Next.js 的护城河是 App Router + 缓存语义，不是打包速度。
- vs #79 express：Express 的哲学是“本体极小、重活外包、中间件拼功能”；Next.js 相反，本体极大、约定极多——Express 给你一把螺丝刀，Next.js 直接给你一台整机。代价是黑盒感：出问题时要读的源码量是 Express 的几十倍（`app-render.tsx` 单文件 11,441 行）。
- vs #84 prettier：Prettier 的管线是线性的（parse → Doc → 打印），Next.js 的管线是分叉的（一次构建产出客户端包 + 服务端包 + 静态 HTML + Flight 流，同一棵树四种产物）。

## 实测结果（2026-12-12 补跑）

### 初版被拦经过（历史）

克隆成功后，随附的 `git log`/`git rev-parse` 触发执行风险检查，安装/构建/测试被拦，初版只做只读分析、自写验证 45 项写好未跑。2026-12-12 11:09 统一批准 21 个补跑后，本轮把实测补齐。

### 装依赖与构建

1. 本机无 pnpm，先 `npm i -g pnpm@12.23.0`（与根 `packageManager` 一致），装上。
2. `pnpm install --frozen-lockfile --network-concurrency=4`（带代理）：首轮在 supply-chain 政策检查的元数据拉取阶段 TLS 中断（`ERR_PNPM_META_FETCH_FAIL`，3,838 条查到 3,002 条时挂），重试一轮成功：3,607 个包，postinstall 的 `install-native.mjs` 拉了 `swc-linux-x64-gnu` 原生二进制，husky prepare 正常。
3. `pnpm --filter=next build` 失败：`@next/polyfill-module` / `@next/polyfill-nomodule` 两个 workspace 依赖未构建，taskr precompile 找不到其 dist。改 `pnpm --filter=next... build`（含依赖）：compile 38 秒成功，`generate_types`（tsc 声明生成）在内存可用仅约 150 MB 时 OOM（exit 134）。JS dist 已完整（159 MB），单独以 `NODE_OPTIONS=--max-old-space-size=3072` 重跑 `pnpm --filter=next run types` 成功，.d.ts 齐全。

### 自写验证：45/45 全过、两次一致（`test_nextjs_verify.mjs`）

A 版本与包结构 8 + B 核心文件与关键导出 12 + C 路由纯函数 6 + D 配置加载 3 + E 最小应用构建 6 + F 生产服务器 HTTP 10。E/F 组是真全链路：脚本生成最小 App Router 应用（静态首页、`generateStaticParams` 的 `/blog/[slug]`、force-dynamic 页、`/api/hello` Route Handler、`proxy.ts`、1×1 PNG），`next build`（Turbopack）后 `next start`，curl 断言静态页/动态页/API JSON/`/_next/image` 图片/proxy 头/404/RSC Flight 载荷，prerender-manifest 含 `/` 与 `/blog/hello`。

实测修正分析期推断与脚本问题（库本身无一处出错）：

- 客户端入口文件是 `src/client/app-next.ts`，不是分析写的 `.tsx`。
- `loadConfig` 在 dist 的 CJS 互操作下是 `mod.default.default`（动态 import 后多一层 default）。
- next 包依赖含 `workspace:*`（`@next/env`），应用依赖无法用 npm `file:` 装；改为把 monorepo 的 next/react/react-dom/typescript/@types/* symlink 进应用 `node_modules`。且 Turbopack 默认拒绝解析 workspace root 外的 symlink，须在 `next.config.ts` 配 `turbopack.root` 指到 HOME。
- Next 构建 TS 应用时若缺 typescript/@types/react/@types/node 会自动用包管理器安装（清代理后必失败），须预置。
- `RSC: 1` 请求返回的是裸 Flight 流；`self.__next_f.push` 只是 HTML 里的内联格式。
- React 在相邻文本节点间插入 `<!-- -->` 分隔注释（`Blog: <!-- -->hello`），HTML 内容断言须先剥掉。
- D 组依赖应用目录的 `next.config.ts`，脚本顺序须先写应用再 `loadConfig`。

### 上游范围验证

- **`pnpm test-unit`**（jest `test/unit/ packages/next/ packages/font`，`--maxWorkers=2`，jest 缓存放 /tmp，清代理变量）：346 个套件首轮 316 过 / 29 失败 / 1 跳过，测试 4,393 过 / 5 失败 / 47 跳过，306 快照全过。29 个失败套件全部分类并复核：
 - 26 个 eslint-plugin-next / eslint-config-next 套件：`@next/eslint-plugin-next` 未构建（只构建了 next 的依赖闭包）。补构建两个包后重跑：**26/26 套件、291 测试全过**。
 - `packages/next/src/lib/worker.test.ts` 1 项：自设的 `NODE_OPTIONS=--max-old-space-size=1536` 泄漏进 NODE_OPTIONS 断言。去掉后重跑过。
 - `test/unit/native-proxy-go/url-parity.test.ts`：测试要现编译 Go harness，本机 go 不在 PATH（错误被 jest-worker 的循环 JSON 序列化掩盖）。补 PATH 后重跑过（与 worker 共 66 测试全过）。顺带确认：proxy 的 Go handler 与 JS adapter 的 URL 规范化一致性有专门测试守着。
 - `test/unit/web-runtime/next-response.test.ts` 的 "can be cloned" 1 项：真联网 fetch `https://example.vercel.sh`，清代理后必失败。2026-12-12 晚明确同意联网后保留代理单独重跑：**3/3 全过**（fetch 项 866 ms）。
 - 合计：**345/346 套件过、1 跳过、0 失败**（web-runtime 补跑后）。
- **e2e 挑 3 个纯 fetch 套件**（api-support / api-catch-all / api-body-parser，`pnpm test-start-turbo`，run-jest.sh 自带 --runInBand）：**3/3 套件、56 测试过、1 跳过**。Playwright 浏览器下载当时被拦（审批卡未批 + 下载失败），浏览器类 e2e 未跑。
- **浏览器类 e2e 补跑（2026-12-12 晚，在线批准）**：`pnpm exec playwright install chromium` 装上 Chrome for Testing 149.0.7827.55（chromium v1228 + headless shell；首轮下载 ENOSPC 是临时文件落 /tmp 512 MB tmpfs，设 `TMPDIR` 到 /home 后成功）。跑 4 个套件、**44 测试全过**：生产模式（test-start-turbo）navigation-focus 5/5（客户端导航焦点管理 + hydration）、back-before-hydration 与 navigation 共 32/32（hydration 前后退、客户端路由）；开发模式（test-dev-turbo）app-hmr 7/7（Fast Refresh、断连重连、改名/运行时切换后 HMR）。踩坑：e2e harness 在隔离测试目录里现跑 `pnpm install`，清代理会装不上依赖，须保留代理（no_proxy 已覆盖 localhost，浏览器与本地服务器不受影响）。

## 补跑记录（已完成）

原补跑清单 6 步全部执行：查空间（/home 空闲 126G）→ pnpm 低并发装依赖（首轮 TLS 中断重试成功，未走 npm 路线）→ `pnpm --filter=next... build` + types 单独大堆重跑 → 自写验证 45/45 两次一致（C/D 组 dist 路径与导出名按实测修正）→ 上游 test-unit 全量 + e2e 三套件 → 记账（进度 97/100，未计入清单 4 → 3，下一个 #86 nodejs/node）。

## 诚实缺口

- 浏览器类 e2e 已于 2026-12-12 晚补跑（4 套件 44 测试全过，含开发模式 HMR/Fast Refresh 与客户端导航）；预取（prefetch）行为未单独实测。
- `next dev` 开发服务器已由 app-hmr 套件实测（Turbopack dev + Fast Refresh）；Turbopack 增量编译性能、standalone 输出、Edge Runtime 实际沙箱、遥测/追踪上报路径未碰。
- 没读完的：`app-render.tsx` 11,441 行只读了头与结构；`base-server.ts`（3,597 行）、`build/index.ts`（5,364 行）、`config-shared.ts`（2,935 行）只读了头与关键 grep；Turbopack Rust 侧（68 个 crate）只看了目录名；`next/font`、`create-next-app`、`eslint-plugin-next` 只看了包名与版本（eslint 两个包的单测倒是全跑了）。
- 全量 e2e（数千套件）与 webpack 打包器模式未跑，只跑了 Turbopack 生产模式。
