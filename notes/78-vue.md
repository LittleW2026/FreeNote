# #78 vuejs/vue —— 已完成（2026-12-12 补跑计入）

- **状态**：✅ **已完成并计入**（2026-12-12 补跑，统一批准 21 个都跑后中量档第一个）。自写验证 10 组 **41 项全过、两次一致**（`78-vue/test_vue_verify.js`；原 39 项，h() 与 nextTick 两处断言按实测拆分修正）；上游 `vitest run test/unit` **108 个测试文件、1,449 项全过**。进度 **86/100 → 87/100**。
- **版本**：2.7.16（"Swan Song"，2023-12-24），master，commit `9e88707940088cb1f4cd7dd210c9168a50dc347c`（2024-10-10），MIT，Star **211,917**（2026-12-12 GitHub API 复核；队列 2026-12-11 记 211,921）。**Vue 2 已于 2023-12-31 停止维护**（README 首行即声明），这是个已归档状态的遗产仓库；活跃开发在 vuejs/core（Vue 3）。
- **定位**：渐进式前端框架——"Reactive, component-oriented view layer"。开发者写模板/选项，Vue 负责把"状态"高效、正确地变成 DOM，并在状态变化时只更新变了的部分。2014 年发布以来是前端三大框架之一，Element UI、Nuxt 2、uni-app 等都长在它上面。

## 补跑实测（2026-12-12）

分析阶段（2026-12-12 凌晨）clone 成功后被执行风险检查拦住，只做了纯文本通读；统一批准 21 个补跑项目都跑之后，本次把验证真正跑完：

- **环境**：pnpm 8.9.2 经 `npm i -g pnpm@8.9.2` 装好（本机原无 pnpm/corepack/yarn）；克隆在 `~/tmp-build/vue`（不在 lab 目录内）。
- **装依赖**：`pnpm install --network-concurrency=4`（带代理拉注册表）3 分 56 秒装完，未被代理掐（pnpm 低并发路线稳，与 yarn 高并发被掐形成对照）。
- **构建**：只构建验证需要的目标 `node scripts/build.js vue.common.dev`（rollup，产物 390 KB）；清代理变量后跑构建与测试（顺序坑：先带代理拉完依赖，再清代理）。
- **自写验证**：`node 78-vue/test_vue_verify.js` **41 项全过、两次运行一致**。覆盖 data 代理与 defineReactive、computed 懒求值与缓存、watch（异步/ immediate / deep）、Vue.set/delete 与"新增属性不响应"、数组变异劫持与"下标赋值不响应"、模板编译与静态根提升、2.7 Composition API（ref/reactive/computed/watchEffect/h）、nextTick、生命周期顺序、全局 API（extend/component/use）。
- **上游范围验证**：`pnpm vitest run test/unit`（清代理变量、`--poolOptions.threads.maxThreads=2` 限并行；vitest 1.0.4 不认 `--maxWorkers`）**108 个测试文件、1,449 项全过**，90 秒。分析阶段记的"120 个 spec"是文件计数，vitest 实际收集 108 个。e2e/ssr/transition 按清单未跑（须先构建 / Chrome）。
- **三处分析假设被实测纠正**（结论以实测为准）：
 1. **模板编译不是 DOM-free 的**：web 平台编译器的实体解码器（`entity-decoder.ts`）懒创建 `document.createElement('div')` 解码 HTML 实体，纯 Node 无 DOM 时 `Vue.compile('<div>{{msg}}</div>')` 直接抛 `ReferenceError: document is not defined`。自写验证组 6 因此先装 jsdom 全局（克隆 devDependencies 自带 jsdom 19）再编译——这也是上游 unit 测试用 jsdom 环境的原因之一。服务端编译走 `packages/server-renderer` 的另一条解码路径，不受此限。
 2. **2.7 全局 `h()` 绑当前组件实例**：实例外调用先 dev 警告再抛 `TypeError`（读 null 的 `$vnode`），不像 Vue 3 的 `h()` 可独立建 VNode；只能在 render/setup 同步上下文里用（render 里实测可建 VNode）。这是"借壳移植"的又一处语义差异。
 3. **`$nextTick` 带回调返回 undefined**，不带回调才返回 Promise（源码 `if (!cb && typeof Promise !== 'undefined')`）。原断言写反了，库没问题。
- 其余分析结论（Dep/Observer/Watcher、defineReactive 限制、数组劫持、静态根提升、reactive 复用 defineProperty 后端、生命周期顺序）全部被实测证实。

## 理解总结

### 一句话

Vue 2 = **模板（parse → optimize → generate）+ 响应式（Dep/Observer/Watcher 三件套）+ 虚拟 DOM（四指针双端 diff）+ 异步调度器（按 id 去重排序的 watcher 队列）**。UI 是一棵随时可丢弃重算的 VNode 树，数据变化先攒进队列、下一 tick 才批量 patch；2.7 又把整套 Composition API 以"扩展 Vue 构造函数"的方式反向移植回来，但底层仍是 Vue 2 的 defineProperty 响应式，不是 Proxy。

### 仓库布局：单包 + 三个子包

- 根 `package.json`：`"name": "vue"`，`"version": "2.7.16"`，`"packageManager": "pnpm@8.9.2"`，TS 源码（`src/` 223 个 `.ts`，`packages/` 另有子包），测试是 vitest（`test:unit` 跑 `test/unit`，共 120 个 `.spec.ts`），构建是 rollup（`scripts/build.js` + `scripts/config.js`，多目标：full/runtime × dev/prod × UMD/CJS/ESM）。
- `src/core/`：框架本体。`observer/`（Dep/Observer/Watcher/scheduler）、`vdom/`（VNode/create-element/patch）、`instance/`（init/lifecycle/state/render/events/inject/proxy）、`components/`（keep-alive）、`global-api/`（use/mixin/extend/assets）、`config.ts`。
- `src/compiler/`：模板编译器（parse → optimize → generate 三段，见下）。
- `src/platforms/web/`：平台层。`runtime/`（node-ops、modules、patch、transition、directives）+ `compiler/` + 四个入口（runtime / runtime-with-compiler × ESM/CJS）。`runtime-with-compiler.ts` 里 `Vue.compile = compileToFunctions`。
- `src/v3/`：2.7 反向移植的 Composition API——`reactivity/`（reactive/ref/computed/effect/effectScope/readonly）、`apiSetup`（setup()）、`apiWatch`、`apiLifecycle`、`apiInject`、`apiAsyncComponent`、`h`。入口 `entry-runtime-with-compiler.ts` 里 `extend(Vue, vca)`，即把整套 API 以静态属性挂到 Vue 构造函数上，另单加 `Vue.effect = effect`。
- `src/shared/`：跨核工具；`packages/`：`compiler-sfc`（单文件组件编译）、`server-renderer`（SSR）、`template-compiler`（浏览器版模板编译器构建产物）。
- `types/`：手写 `.d.ts`（2.7 仍用 TS 4.8.4 + api-extractor 生成类型）；`benchmarks/`、`examples/` 俱全。

### 响应式：Dep / Observer / Watcher

- **Dep**（`src/core/observer/dep.ts`）：一个"可被订阅的信号"。每个响应式属性、每个对象各一个 Dep；`subs` 是订阅者（Watcher）列表；`depend()` 把当前正在求值的 Watcher（全局唯一的 `Dep.target`，栈式 `pushTarget/popTarget` 管理嵌套）登记进来；`notify()` 按 id 排序后调每个订阅者的 `update()`。`removeSub` 不直接 splice——先把槽位置 `null`（#12696：订阅者极多时 Chromium 下清理极慢），等下次调度器 flush 时 `cleanupDeps` 统一过滤。
- **Observer**（`src/core/observer/index.ts`）：挂在每个被观测对象上的 `__ob__`。对象：逐 key `defineReactive`；数组：劫持原型（`__proto__ = arrayMethods`，不支持 `__proto__` 的环境逐个 `def`）+ 递归观测元素。`observe()` 是幂等入口：已有 `__ob__` 直接返回；只观测可扩展的普通对象/数组，跳过 `__v_skip`、ref、VNode。
- **defineReactive**：每个属性一个 Dep + 一个闭包 `val`。getter：读值、若 `Dep.target` 存在则 `dep.depend()`，再让子对象 `childOb.dep.depend()`（这样"读了整个对象"也能被收集，`Vue.set` 触发就靠它）、数组则 `dependArray` 递归收集元素；setter：`hasChanged`（NaN 特殊处理）才继续，改闭包值、重新观测新值、`dep.notify()`。预定义 getter/setter 被保留并包装（`#7981`：只有 getter 没 setter 的访问器属性直接 return）。
- **为什么新增属性不响应**：`defineReactive` 只在观测时对已有 key 跑一遍；运行时 `obj.newKey = x` 只是普通赋值，没有 getter/setter。`Vue.set`（`set()`）的补救是：对数组用 `splice`（走劫持方法触发通知），对对象调 `defineReactive` 现场定义再 `ob.dep.notify()`；根 `$data` 和 Vue 实例本身被明确拒绝（警告"declare it upfront"）。`Vue.delete` 同理。
- **数组的特殊处理**：`array.ts` 劫持 7 个变异方法（push/pop/shift/unshift/splice/sort/reverse），执行原方法后 `ob.dep.notify()`；新插进来的元素要 `observe`。下标赋值和改 `length` 不通知——这是 Vue 2 最著名的限制，Vue 3 用 Proxy 才解决。

### Watcher 与调度器：异步、去重、按 id 排序

- **Watcher**（`watcher.ts`）：解析表达式（函数或点分隔路径 `parsePath`）、求值时收集依赖、变化时回调。分三种：渲染 watcher（每个组件一个，`isRenderWatcher`，回调是重新渲染）、用户 watcher（`$watch` / `watch` 选项，`user: true`，回调包 `invokeWithErrorHandling`）、懒 watcher（computed，`lazy: true`，只把 `dirty` 置位，求值推迟到访问时）。`cleanupDeps` 用新旧两套 dep 集合做差集，自动退订本轮没再用到的依赖——条件分支切换依赖就靠它。
- **调度器**（`scheduler.ts`）：`queueWatcher` 按 watcher id 去重（`has[id]`），已在 flush 中则按 id 插队；`flushSchedulerQueue` 在 `nextTick` 里跑：先按 id 排序（保证父先于子、用户 watcher 先于渲染 watcher、被销毁组件的 watcher 可跳过），再逐个 `run()`；dev 下 `MAX_UPDATE_COUNT = 100` 检测循环更新。flush 完依次调 `updated`/`activated` 钩子、清 `pendingCleanupDeps`、发 devtools 事件。还有个细节：`currentFlushTimestamp` 统一取 flush 时的时间戳，解决 #6566 事件监听器时间戳比对问题（高分辨率 vs 低分辨率时钟，IE 特殊处理）。

### 虚拟 DOM：四指针双端 diff

- **VNode**（`vnode.ts`）：轻量描述（tag/data/children/text/elm/key/componentOptions/context/isStatic/isComment/isOnce/asyncFactory 等）。`cloneVNode` 浅拷贝专供静态节点和 slot 节点复用（避免多处渲染共用同一个 `elm` 引用出错）。
- **patch**（`patch.ts`，907 行）：`patch(oldVnode, vnode)` 是入口；`patchVnode` 处理同节点（文本换文本、children 走 `updateChildren`、新旧 children 为空的边界）；`updateChildren` 是核心——**新旧各一对首尾指针，四路比对**：旧首↔新首、旧尾↔新尾、旧首↔新尾（右移）、旧尾↔新首（左移）都不中时，建 `oldKeyToIdx` 映射按 key 找，找不到就新建、找到了就 `patchVnode` 后移到旧首之前；循环结束按剩余指针补加或删除。`removeOnly` 标志只给 `<transition-group>` 用（离开中的元素不移动位置）。`sameVnode` 要求 key 和 tag 都相同（同 key 不同 tag 当新元素处理）。
- **模块化 patch**：`vdom/modules/` 里 directives/ref/attrs/class/style 等按钩子（create/update/remove）插进 patch 流程；平台层 `platforms/web/runtime/modules/` 再叠加 DOM 专属的（transition、dom-props、events、style/class）。

### 模板编译器：parse → optimize → generate

- **parse**（`parser/index.ts`）：HTML 解析器把模板转 AST（元素/文本/表达式节点，处理 `v-if/v-for/v-bind/v-on/slot` 等指令和 `v-pre`、`key`、`ref`）。
- **optimize**（`optimizer.ts`）：标记静态节点（`static`）和静态根（`staticRoot`——要求有子节点且不是"只有一个文本子节点"，即 `markStaticRoots` 的条件），供 codegen 提升。
- **generate**（`codegen/index.ts`）：AST → render 函数源码字符串（`_c` 创建元素、`_v` 文本、`_s` 插值转字符串、`_l` 渲染列表），静态根提升进 `staticRenderFns`，最终 `to-function.ts` 用 `new Function` 编译成函数。`runtime-with-compiler` 的 `$mount` 在挂载时调 `compileToFunctions`，并缓存编译结果（`idToTemplate` 层缓存）。

### 实例生命周期：_init 的固定顺序

`init.ts` 的 `_init`：`mergeOptions` → `initLifecycle` → `initEvents` → `initRender` → `beforeCreate` → `initInjections` → `initState`（props/methods/data/computed/watch，data 在这步被 `observe`，computed 在这步建懒 watcher）→ `initProvide` → `created` → 有 `el` 则 `$mount`。`$mount` 编译模板（若有）→ 建渲染 watcher → 首次渲染 → `mounted`。`initProxy` 只在 dev 下做（`vm._renderProxy` 拦截未声明属性访问并警告）。

### 2.7 的 Composition API：借壳，不是换心

- `src/v3/reactivity/reactive.ts` 的 `makeReactive()` 内部调的是 Vue 2 的 `observe()`——**`reactive()` 复用 defineProperty 后端**，源码里明确写着数组作根值时"cannot be tracked in watch() or watchEffect()…This is a Vue-2-only limitation"。所以 2.7 的 `reactive` 同样有"新增属性不响应、数组下标不响应"的限制，与 Vue 3 的 Proxy 版行为不同。
- `ref`（`ref.ts`）是独立的 `.value` 包装（类 + `__v_isRef` 标记），`computed`（`computed.ts`）底层仍是懒 Watcher，`watch`/`watchEffect` 映射到 Watcher + 调度器，`effectScope`（`effectScope.ts`）给 `setup()` 和组件实例做批量清理（Watcher 构造时 `recordEffectScope` 登记）。
- 迁移意义：2.7 让 Vue 2 项目能用 `setup()`/`ref`/`reactive` 写法，为升 Vue 3 做准备；但语义以 Vue 2 为准，`Vue 2 NES`（HeroDevs 商业支持）在 README 里被点名给"必须留守 2.x 又有合规要求"的用户。

### 构建与测试组织

- **构建**：`scripts/build.js` 调 rollup，`scripts/config.js` 列出全部目标（full/runtime × dev/prod，UMD/CJS/ESM/浏览器版）；`build:types` 用 `tsc --declaration` + api-extractor。`dist/` 在 `.gitignore` 里——**克隆里没有可用构建产物**：`dist/` 下只有 3 个 100–200 字节的垫片（`vue.common.js` 按 `NODE_ENV` 转发到 `vue.common.dev.js` / `vue.common.prod.js`，后两者不存在），补跑必须先构建。
- **测试**：`npm test` = `ts-check` + `test:types` + `test:unit`（vitest，`test/unit`，120 个 spec，覆盖 observer/vdom/compiler/instance/options/directives/features/v3）+ `test:e2e`（vitest + puppeteer，须先 `build -- full-prod,server-renderer-basic`）+ `test:ssr`（须先 `build:ssr`）+ `test:sfc`（vitest 跑 compiler-sfc）；`test:transition` 是 karma + Chrome（沙箱无 Chrome，跑不了）。`vitest.config.ts` 配了 `test/vitest.setup.ts`。

## 与已做项目的对照

- **vs #77 React（19.3.0）**：同是"状态 → UI"，但路线相反。React 是"元素不可变 + Fiber 可中断 + commit 两阶段"，渲染可以中途停下让路；Vue 2 是"依赖精确到属性 + 异步队列批量 patch"，渲染本身不中断、靠精确的依赖收集少做工作。diff 也不同：React 是单指针 + key 映射 + placement 标记，Vue 2 是四指针双端 diff。两者都在 2026 年换了测试框架（React jest-cli、Vue vitest），但 Vue 2 已停更、React 仍在演进。
- **vs #31 numpy / #65 duckdb**：都是"数据变了，下游跟着变"的思路——numpy 是显式算、duckdb 是 SQL 下推；Vue 是把依赖收集做进属性访问里，让更新自动发生。
- **vs #59 FFmpeg / #60 SDL**：Vue 的"平台层"和 SDL 的"驱动 bootstrap 表"、FFmpeg 的"muxer/demuxer 注册表"是同一招：核心与平台解耦，靠注册表/入口组合。

## 诚实缺口

- 补跑后已实测：响应式/computed/watch/set-delete/数组、模板编译（jsdom 环境）、2.7 Composition API、nextTick、生命周期、全局 API，以及上游 unit 全量（108 文件 1,449 项）。
- 仍未验证：真实浏览器挂载与 DOM patch（只有 jsdom 上游用例覆盖，无真浏览器）、过渡动画（transition 测试须 Chrome）、keep-alive 缓存行为的自写验证、SSR 渲染（test:ssr 未跑）、SFC 编译（test:sfc 未跑）、e2e（须 puppeteer + 构建）、性能（无 benchmark 实测）、ts-check 与类型测试（test:types 未跑）。
- 没核对：`packages/server-renderer` 与 `compiler-sfc` 的内部细节只扫了目录；`src/core/util/` 的工具函数只按需读了部分。
- 构建只做了 `vue.common.dev` 一个目标，其余 rollup 目标（runtime/prod/ESM/浏览器版）未逐个构建验证。

## 补跑清单执行情况

原补跑清单（装 pnpm 8.9.2 → pnpm install → 构建 → 自写验证 → test:unit）已于 2026-12-12 按计划执行完毕，结果见上「补跑实测」。清单中两点与实测的出入：克隆实际在 `~/tmp-build/vue`（清单写的正是此路径，lab 目录内无克隆）；构建只做 `vue.common.dev` 单目标即够验证，未跑全目标 `npm run build`。
