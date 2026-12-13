# #83 vitejs/vite —— 已完成（2026-12-12）

- **状态**：✅ **已完成**。自写验证 29/29 两次全过；上游 `vitest run` 全量 80 个文件、1,353 项：1,346 通过、7 跳过、0 失败（其中 create-vite 的 34 项初跑失败是 dist 未构建的环境原因，构建后重跑 34/34 全过）。
- **版本**：master 快照，commit `b021d81`（2026-12-11），vite 8.4.2，create-vite 9.4.0，MIT，Star 84,587。
- **实验记录**：`83-vite/test_vite_verify.mjs`（自写，29 项）；fixture 在 `~/tmp-build/vite-verify/fixture/`；克隆在 `vite/`；上游全量单测日志在 `github-lab/83-vite-upstream-vitest.log`。

## 理解总结

### 一句话

Vite 是“下一代前端构建工具”：开发时**不打包**——利用浏览器原生 ESM，按需编译单个模块并做热更新；生产时用 Rolldown（Rust 编写的 Rollup 继任者）打包。它把“启动快”从优化问题变成了架构选择。

### 为什么它能“启动飞快”

传统打包器（webpack 等）开发模式也要先把整个应用打包成 bundle 再开服务，项目越大启动越慢。Vite 反过来：

1. **开发服务器只做按需转换**。浏览器请求 `/src/main.js` 时，`transformRequest`（`server/transformRequest.ts`）才去加载、解析、转换这一个模块；依赖的模块由浏览器自己通过 ESM `import` 再发起请求。冷启动只做路由和 HTML 注入，基本与项目规模无关。
2. **依赖预构建（optimizeDeps）**。`node_modules` 里的依赖（尤其 CJS）在服务器启动时被扫描（`optimizer/scan.ts`，本快照已改用 `rolldown/experimental` 的 `scan`，不再是 esbuild）并一次性打成 ESM，放到 `node_modules/.vite/deps/`。原因有二：CJS 不能被浏览器直接 `import`，且成百上千个小文件会产生海量 HTTP 请求。预构建把依赖变成少数几个 ESM 文件；浏览器再用带 hash 的 URL 缓存它们。
3. **HMR 只换不刷**。文件变化时，`server/hmr.ts` 的 `updateModules` 沿 moduleGraph 找受影响边界，只给浏览器发增量更新；客户端 `src/client/client.ts` 的 `createHotContext` 提供 `import.meta.hot.accept()`。CSS 的 HMR 甚至不用 JS 重新执行，只换 `<style>` 内容。

### 核心数据结构与管线

- **ModuleGraph（`server/moduleGraph.ts` / `mixedModuleGraph.ts`）**：`EnvironmentModuleGraph` + `ModuleNode`，记录每个模块的导入者/被导入者、HMR 接受边界、失效状态。文件变化时先让节点失效，再沿图传播——这是 HMR 正确性的根基，也是“为什么改一个文件只更新一个组件”的答案。
- **插件容器（`server/pluginContainer.ts`）**：Rollup 风格的插件 API（`resolveId` / `load` / `transform` / `buildStart` 等钩子）+ 按环境（client / ssr）隔离。Vite 的全部内置能力（CSS、JSON、HTML、worker、import.meta.glob、define……）都是插件（`node/plugins/` 约 30 个），与用户插件同一套钩子——“万物皆插件”是它可扩展的原因。
- **Environment（`baseEnvironment.ts` / `server/environment.ts` / `build.ts` 的 `BuildEnvironment`）**：一次运行里可以有多个环境（client、ssr、自定义），每个环境有自己的插件容器、moduleGraph、解析配置。这是 Vite 6 引入的 Environment API：SSR 不再是开发服务器的特殊分支，而是与 client 平行的环境。
- **构建（`build.ts`，2,029 行）**：开发与生产共享同一套插件与解析逻辑，区别只在执行方式——生产走 `rolldown()` 打包，`resolveBuildPlugins` 组装内置插件（CSS 抽取、manifest、license、reporter……），输出带 hash 的 chunk；`createBuilder` 支持多环境并行构建。
- **Module Runner（`src/module-runner/`）**：SSR 时在 Node 里执行模块的运行时：`esmEvaluator` + `evaluatedModules` 缓存 + `hmrHandler`，让 `server.ssrLoadModule()` 能直接拿到模块的 exports，且支持 SSR 下的 HMR。
- **客户端（`src/client/`）**：注入到 HTML 的 HMR 客户端（`client.ts` 636 行）+ 出错 overlay（`overlay.ts`）+ `env.ts`。开发态 HTML 里一定能看到 `/@vite/client`——这是判断 dev 服务器是否正常工作的最快探针。
- **配置（`config.ts`，2,969 行）**：`resolveConfig` 做合并、默认值、合法性检查；`loadConfigFromFile` 用 Rolldown 预打包用户配置文件（所以配置文件里也能 `import 'vite'`）；`mergeConfig` 是插件与用户配置合并的语义核心（数组拼接、对象深合并、函数特殊处理等，`config.spec.ts` 128 项单测基本都在钉这块）。

### 三个包的分工

| 包 | 作用 | 规模 |
|---|---|---|
| `packages/vite` | 本体：开发服务器 + 构建 + SSR 运行时 | src 约 55,000 行 TS |
| `packages/create-vite` | 脚手架 CLI：按模板生成项目 | tsdown 打包，dist 44.71 kB |
| `packages/plugin-legacy` | 为旧浏览器产出 legacy bundle 的官方插件 | 未构建，只跑了单测 |

### 运行时依赖极少

vite 本体的运行时依赖只有 5 个：`lightningcss`（CSS 处理）、`picomatch`、`postcss`、`rolldown`（打包器）、`tinyglobby`。打包、转译、压缩都收敛到 Rolldown/Oxc 体系内；它甚至用 Rolldown 构建自己（`pnpm run build-bundle`，实测 0.8 秒打完 2.2 MB dist）。

### 对照

- vs #64 git（内容寻址 + 对象库 vs 模块图 + 按需转换）：都是“图”驱动的系统，一个是历史 DAG，一个是依赖图。
- vs #59 FFmpeg（六库分工 × AVPacket/AVFrame 两条货币）：Vite 的两条货币是“模块（ModuleNode）”与“转换结果（TransformResult）”，插件容器相当于滤镜图。
- vs #62 raylib（零依赖 vendored 一切 vs 依赖收敛到 Rolldown）：两种“瘦依赖”哲学，raylib 是把第三方源码搬进来，Vite 是把能力收进一个 Rust 核心。
- vs #82 TypeScript（语言服务 vs 构建服务）：tsc 管类型正确，Vite 管模块怎么跑到浏览器里；两者在 `oxc`/`esbuild` 变换层相遇。

## 实测

### 自写验证：29/29，两次全过（`test_vite_verify.mjs`，约 1 秒）

fixture（`~/tmp-build/vite-verify/fixture/`）：`index.html` + `src/main.js`（import CSS、JSON、一个 CJS 依赖 `my-dep`、动态 `import('./lazy.js')`、`import.meta.env.MODE`、`import.meta.hot.accept()`）+ 一个 transform 插件（替换 `__MARKER__`）。

**`vite build`（13 项）**：退出 0；`dist/index.html` + hashed 产物；动态 import 分出第 2 个 chunk；CSS 抽成独立文件；插件 transform 生效且原标记消失；CJS 依赖被打包进产物；JSON 内联；`import.meta.env.MODE` 被替换为 `production`（Rolldown 产出的是反引号模板字面量 `` `production` ``）；懒加载模块在 chunk 里；`index.html` 引用了 hashed 产物。

**`vite dev`（`createServer` API，16 项）**：监听成功；`GET /` 200 且注入 `/@vite/client`；`GET /src/main.js` 200，插件 transform 生效，裸导入改写为 `.vite/deps/my-dep`，保留 `import.meta.hot` 代码；`GET /src/style.css` 200 且含样式；预构建产物落盘 `.vite/deps/my-dep.js` 且含 CJS 导出；moduleGraph 登记了 main.js；`ssrLoadModule` 返回 `answer=42`、`mode=development`，动态 import 懒加载可用；`server.ws`（HMR 通道）存在。

### 上游验证：`vitest run` 全量，1,346 通过、7 跳过、0 失败

- 全量 80 个测试文件、1,353 项，27 秒。79 个文件一次通过（1,312 项通过、7 跳过）。
- 唯一失败的文件是 `packages/create-vite/__tests__/cli.spec.ts`（34 项全败）：根因是 create-vite 的 `dist/index.js` 不存在——CLI 入口 shim 直接 `import './dist/index.js'`。构建 create-vite（`tsdown`，0.37 秒）后重跑，**34/34 全过**。不是项目缺陷，是“单测前须先构建子包产物”的环境原因。
- 另：`vitest` 本身启动就要求 `packages/vite/dist/node/module-runner.js` 存在——所以跑单测前必须先 `pnpm run build-bundle` 构建 vite 本体（0.8 秒）。

## 调试中挖到的三点（都已写进验证脚本注释或上文）

1. **未被调用的动态 import 会被 tree-shake 掉**。初版 fixture 里 `loadLazy()` 只导出不调用，生产构建只产一个 chunk，`lazy-loaded` 全无——这是 Rolldown 的正确行为，不是 bug。顶层调用一次后，动态 import 存活并分出第 2 个 chunk。
2. **CJS 命名导出的检测很挑写法**。`module.exports = { greet: () => ... }` 时，Node 自己的 ESM/CJS 互操作（cjs-module-lexer）都认不出 `greet` 这个命名导出，Vite 的 SSR module runner 同样报错；改成 `exports.greet = ...` 后，Node 与 Vite SSR 都能识别。这是 ESM/CJS 互操作的真实边界，不是 Vite 的 bug——写 CJS 包时用 `exports.x =` 更稳。
3. **`import.meta.env.MODE` 的替换结果是反引号字面量**。Rolldown 把它产成 `` `production` `` 而非 `"production"`，自写断言按双引号写会误报；已放宽为三种引号都接受。

## 诚实缺口

- **e2e 没跑**。`pnpm test-e2e` 需要 Playwright 浏览器下载，安装时触发了 playwright.dev 的联网审批卡（见下文），且 e2e 套件庞大（playground 下上百个 fixture）；范围验证只覆盖了单元测试 + 自写端到端。
- **没用真实浏览器测**。自写验证全是 Node 里对 dev 服务器发 HTTP + `ssrLoadModule`；真实的 HMR 推送（WebSocket 消息到达浏览器、组件热替换不刷新）没测。
- **plugin-legacy 没构建**。只跑了它的 3 个单测文件（在全量单测里通过）；没实际用它给旧浏览器打过 legacy 包。
- **typecheck / docs 构建没跑**。`pnpm typecheck`（多 tsconfig）和 `test-docs` 不在范围验证内。
- **playground 里的框架示例没跑**（vue/react/svelte 等真实项目）。

## 环境踩坑（本机）

- **pnpm 安装中途弹 playwright.dev 联网审批卡**：vite 的 e2e 依赖 Playwright，其 postinstall 要从 playwright.dev 下载浏览器，触发了“Share info with playwright.dev”的审批卡且无人应答。处理：杀掉该次安装，改用 `pnpm install --ignore-scripts` 重装（store 已有缓存，4.3 秒完成）；e2e 不在验证范围内，浏览器下载本就不需要。pnpm 12 还提示 `tsdown skills` 等待审批（构建脚本审批新机制），与单测无关，未处理。
- **pnpm 不在系统里**：本机只有 node 24.22.1 + npm 10.9.4，无 corepack/pnpm；用 `npm install -g pnpm@12.26.0` 装（与仓库 `packageManager: pnpm@12.26.0` 一致）。
- **内存紧张**：安装与测试全程 `NODE_OPTIONS=--max-old-space-size=1024`，并行度压到 `--network-concurrency 4`；单测全量 27 秒跑完，未 OOM。
- **构建临时目录放 /home**：`~/tmp-build/vite-verify/`，没用 /tmp。

## 补跑清单

1. 批 Playwright 浏览器下载的联网审批，跑 `pnpm test-e2e`（或至少 `--project serve` / `--project build` 两个子集）。
2. 构建 `packages/plugin-legacy`（tsdown），用它给 fixture 打一个 legacy 构建。
3. 用真实浏览器（或 Playwright 的 chromium）打开 dev 服务器，验证 HMR 推送与不刷新更新。
4. 跑 `pnpm typecheck`（多 tsconfig 全量类型检查）。
