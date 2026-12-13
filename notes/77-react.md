# #77 facebook/react —— 已完成（2026-12-12 补跑计入）

- **状态**：**已完成，计入**。2026-12-12 统一批准 21 个补跑项目都跑后，中量档第二个补跑完成。自写验证 12 组全过、两次一致（`77-react/test_react_verify.js`，43 个 expect）；上游范围验证三批全过（123 + 143 通过 1 跳过 + 1,770 项）。进度 **87/100 → 88/100**，未计入清单 13 → 12 个。
- **版本**：19.3.0，master，commit `d1a08db8453db70462bb43f156b2b34203d45ca3`（2026-12-11 20:18 UTC 拉取，`--depth 1`），MIT，Star **252,533**（2026-12-12 GitHub API 复核；队列 2026-12-11 记 252,508）。
- **定位**：声明式 UI 库。开发者写“给定 state，UI 长什么样”（JSX → 元素树），React 负责把元素树高效、正确、可中断地变成 DOM（或其他宿主输出），并在 state 变化时只更新变了的部分。2013 年开源以来是前端事实标准，Next.js、React Native、Remix 等都长在它上面。
- **实验记录**：克隆在 `~/tmp-build/react/`（73 MB，`--depth 1`，依赖装完后 node_modules 约 875 MB）；自写验证在 `77-react/test_react_verify.js`，补跑时拷入仓库 `packages/react-reconciler/src/__tests__/ReactLab77Verify-test.js` 跑。

## 当初为什么被拦（历史）

- 2026-12-12 04:18（UTC 12-11 20:18）`git clone --depth 1 https://github.com/facebook/react.git` 成功，73 MB。
- 随后拉取的内容没通过执行风险检查：按安全要求，**未装依赖、未构建、未跑上游测试、未运行自写测试**，只做分析总结、不计入完成数，写好补跑清单。
- 2026-12-12 11:09上线，在被明确告知「跑测试意味着要运行第三方仓库的代码、执行风险检查是另一道门」后，统一批准 21 个补跑项目都跑、不用逐个问。本项目按轻到重顺序在中量档第二个补跑，实测见下。

## 理解总结

### 一句话

React = **元素（不可变描述）+ Fiber（可中断的工作单元）+ Lane（31 位优先级）+ 调度器（最小堆）+ 两阶段提交（render 可中断 / commit 不可中断）**。UI 是一棵随时可丢弃重算的“工作树”，而不是一堆命令式 DOM 操作；并发的本质是“渲染可以中途停下、让路、再续上或直接丢弃”，而不是“渲染变快了”。

### 仓库布局：monorepo + yarn workspaces

- 根 `package.json`：`"private": true`，`"workspaces": ["packages/*"]`，`"packageManager": "yarn@1.22.22"`；测试入口是 `node ./scripts/jest/jest-cli.js`（不是直接跑 `jest`），构建是 rollup（`scripts/rollup/build-all-release-channels.js`），默认 release channel 是 `experimental`（`--release-channel=stable` 才能跑稳定版行为）。
- `packages/` 约 40 个包，分四层：
 - **公共 API**：`react`（元素、Hooks、Context、Suspense、cache、startTransition）、`react-dom`（`createRoot`、服务端渲染入口、test-utils）、`react-is`、`scheduler`（独立发包，`0.28.0`）。
 - **核心引擎**：`react-reconciler`（`0.34.0`，不直接发给用户用，是各渲染器的公共底座）、`shared`（符号、flags、工具）。
 - **渲染器**：`react-dom-bindings`（真正的 DOM 操作）、`react-art`、`react-native-renderer`、`react-noop-renderer`（测试用的假渲染器——上游测试基本都跑在它上面，不碰真 DOM）、`react-test-renderer`。
 - **服务端 / RSC**：`react-server`、`react-server-dom-webpack` / `-turbopack` / `-parcel` / `-esm` / `-unbundled`（Flight 协议的不同打包器适配）、`react-dom/src/server/` 里的 Fizz（流式 SSR）。
 - **周边**：`react-refresh`（Fast Refresh）、`react-devtools-*`（一整套 DevTools 前后端）、`eslint-plugin-react-hooks`（Hooks 规则检查）、`use-sync-external-store`、`react-cache`。
- 版本唯一事实来源是根目录 `ReactVersions.js`：`ReactVersion = '19.3.0'`，`stablePackages` 表列出每个包的发版号（react-dom 与 react 同号，scheduler `0.28.0`，react-reconciler `0.34.0`，react-refresh `0.19.0`）。`.nvmrc` 是 `v24.22.1`，与本机 Node 一致。

### 元素：UI 的不可变描述，不是实例

- `jsx()` / `createElement()`（`packages/react/src/jsx/ReactJSXElement.js`）产出一个普通对象：`{$$typeof, type, key, ref, props, _owner, _store}`。`$$typeof` 是 `Symbol.for('react.transitional.element')`（`packages/shared/ReactSymbols.js`；另有 legacy 的 `Symbol.for('react.element')`）——用全局 Symbol 注册表做类型标记，跨 realm / 跨副本也能认出来；同时这是防 XSS 的关键：只有带这个标记的对象才会被当作元素渲染，普通 JSON 混不进来。
- `key` 与 `ref` 是特殊 prop：不进 `props`（访问 `props.key` 在 DEV 下会告警）；`key` 只用于同级子节点的复用比对，`ref` 指向宿主实例。
- JSX 只是语法糖：Babel 把 `<div id="x">hi</div>` 编成 `jsx('div', {id: 'x', children: 'hi'})`，运行时再无 JSX 的事。`react/jsx-runtime` 与 `react/jsx-dev-runtime` 是给编译器用的两个入口。
- 元素是**不可变的快照**：每次渲染都产出全新的元素树，旧树不动。React 的工作不是“改元素”，而是“拿新旧两棵元素树，算出 Fiber 树要怎么变”。这就是为什么 React 能随时丢弃一次没做完的渲染——元素树本身没有副作用。

### Fiber：可中断的工作单元 + 双缓冲

- `FiberNode`（`packages/react-reconciler/src/ReactFiber.js`）字段分四组：
 - 身份：`tag`（`WorkTag`：FunctionComponent / ClassComponent / HostComponent / HostRoot / SuspenseComponent / MemoComponent 等 30 来种）、`key`、`elementType`、`type`、`stateNode`（宿主实例或类实例）。
 - 树结构：`return` / `child` / `sibling`（单向链表，不是数组——深度优先遍历不用递归栈）、`index`。
 - 状态：`pendingProps` / `memoizedProps`、`updateQueue`（class 的 setState 队列 / Hooks 链表都挂在这）、`memoizedState`（Hooks 链表头）、`dependencies`（用到的 Context）。
 - 调度与副作用：`flags` / `subtreeFlags`（Placement、Update、Deletion、Passive 等位标记）、`lanes` / `childLanes`、`alternate`。
- **双缓冲**：每棵 Fiber 有 `current` 与 `workInProgress` 两个版本，由 `alternate` 指针互指。渲染在 `workInProgress` 树上做，提交时把根的 `current` 指针一换就完成切换——渲染中途被打断，`current` 树纹丝不动，UI 不闪；丢弃 `workInProgress` 也没有任何副作用。这是“可中断”的物理基础。
- `mode` 是位掩码（`NoMode` / `ConcurrentMode` / `ProfileMode` / `StrictLegacyMode` / `StrictEffectsMode`）：同一棵树里，并发根与 legacy 根的行为差就是这几位决定的。

### Lane：31 位二进制优先级

- `packages/react-reconciler/src/ReactFiberLane.js`：`TotalLanes = 31`，每个更新带一个 lane（一位），`Lanes` 就是 31 位位掩码。位运算即调度：合并是 `|`、取最高优先级是取最低位、判断包含是 `&`。
- 从高到低：`SyncLane`（离散事件：点击、输入，须同步 flush）> `InputContinuousLane`（连续输入：拖动、滚动）> `DefaultLane`（普通更新）> `GestureLane` > 14 条 `TransitionLane`（过渡更新，可复用、轮转分配）> 4 条 `RetryLane`（Suspense 重试）> `SelectiveHydrationLane` > `IdleLane` > `OffscreenLane` / `DeferredLane`。
- 每条 lane 有过期时间（`syncLaneExpirationMs` / `transitionLaneExpirationMs` / `retryLaneExpirationMs`）：低优先级更新饿死太久会被强制提升——饥饿不是靠“等”，是靠“过期即升级”兜底的。`requestUpdateLane` 按当前事件优先级（离散 / 连续 / 默认 / 过渡）给更新贴 lane；`markSkippedUpdateLanes` 让被跳过的 lane 留在 fiber 上等下一轮。

### 调度器 scheduler：最小堆 + 时间片

- `packages/scheduler/src/forks/Scheduler.js`：两个最小堆——`taskQueue`（已到期的任务）与 `timerQueue`（未到期的延迟任务）；任务按 `sortIndex`（过期时间，延迟任务是开始时间）排序。五档优先级：Immediate / UserBlocking / Normal / Low / Idle，各有超时（Immediate 立刻过期，Normal 约 5 秒，Low 约 10 秒，Idle 永不过期）。
- 时间片：`shouldYield()` 在每轮工作后检查——浏览器里用 `MessageChannel`（宏任务）做调度，让出主线程给绘制与输入；`frameYieldMs` 默认 5ms。任务回调返回一个函数表示“没做完，下次接着跑”——这就是时间切片的落点。
- 测试时 `scheduler` 会被 mock 掉（`__mocks__/scheduler`、`SchedulerMock.js`）：上游测试用 `Scheduler.unstable_flushNumberOfYields(n)` 一步步放行，精确控制“渲染进行到哪一步”，这是 React 能测并发行为的根子。

### 渲染两阶段：render（可中断）与 commit（不可中断）

`ReactFiberWorkLoop.js` 约 5,600 行，是整个仓库的心脏，流水线是：

```
scheduleUpdateOnFiber（setState / root.render）
 → 按 lane 排队 → requestUpdateLane 贴优先级
 → performConcurrentWorkOnRoot / performSyncWorkOnRoot
 → render 阶段（beginWork → completeWork，深度优先，可中断、可丢弃）
 → commit 阶段（commitRoot，不可中断，分三步）
```

- **render 阶段**：`beginWork(fiber)` 按 `tag` 分发（`ReactFiberBeginWork.js` 约 4,400 行）：函数组件调函数、类组件调 `render()`、HostComponent 准备 DOM props、Suspense 处理挂起、Context 读依赖并订阅。`beginWork` 只产出“子 fiber 链表 + flags”，不碰 DOM；`completeWork` 自底向上收拢 `subtreeFlags`、算 effect 列表。这一阶段是纯计算——随时可以停（`shouldYield`）、可以扔掉重来。
- **commit 阶段**：分三步，不可中断：
 1. **mutation**（`beforeMutation` / `mutation`）：真正改 DOM（Placement 插节点、Update 改属性、Deletion 删节点），`commitDeletion` 还要跑 layout effect 的 destroy；
 2. **layout**：`useLayoutEffect` / 类组件 `componentDidMount/Update` 同步跑——此时 DOM 已是新的，但浏览器还没绘制，所以能读布局、同步改 DOM 不闪；
 3. **passive**：`useEffect` 异步跑（调度到下一个宏任务 / `scheduleCallback`），不阻塞绘制。
- 错误处理：render 阶段抛错走 `throwException` → 找最近的 Error Boundary / Suspense 边界；`getDerivedStateFromError` 在 render 阶段算 fallback，`componentDidCatch` 在 commit 阶段跑。Suspense 抛出的 thenable 不是错误，是“挂起”信号：边界捕获后渲染 fallback，等 promise resolve 再按 `RetryLane` 重试。

### Reconciliation：keyed diff + bailout

- `ReactChildFiber.js`：新旧子节点逐位比对——同位置同 `type` 复用 fiber（只换 props），`type` 变了就删旧建新；`key` 相同的跨位置移动复用 fiber（只调 DOM 顺序），`key` 不同视为不同节点。没有 key 的列表按下标比对——乱序插入会全量重建，这就是“列表要加 key”的根源。
- **bailout**：`beginWork` 里先算“这次更新与这个 fiber 有没有关系”——props 浅相等（`memo` / `SimpleMemoComponent`）、state 没变、context 没变、lane 不包含，就直接复用整棵子树，连 `beginWork` 都不进。性能不是来自 diff 本身多快，而是来自“大面积跳过”。
- `ReactFiberHooks.js` 约 5,400 行：Hooks 的状态存在 `fiber.memoizedState` 的单向链表上（`mountWorkInProgressHook` 一个个往后挂），所以 Hooks 必须按固定顺序调用——顺序就是链表的地址。

### Hooks：dispatcher 是“当前渲染器”的间接层

- `packages/react/src/ReactHooks.js`：每个 `useXxx` 只是 `resolveDispatcher().useXxx(...)`。`resolveDispatcher` 读 `ReactSharedInternals.H`（当前 dispatcher），为 null 时在 DEV 下报“Invalid hook call”。`ReactSharedInternals.A` 是另一路 dispatcher，管 `cache()`（`getCacheForType`）。
- dispatcher 有三套实现：mount（首次渲染）、update（更新渲染）、以及“渲染中又 setState”的 re-render dispatcher。`useState` 的 dispatch 是 `dispatchSetState`：把更新推进 `fiber.updateQueue` 的环形链表（`pending` 指向尾节点，尾节点的 `next` 是头——环形链表让“追加”与“遍历”都是 O(1)），然后按 lane 调度。`useState` 有 eager state 优化：算出新 state 与当前 `Object.is` 相等时直接 bailout，不调度。
- `useEffect` / `useLayoutEffect` / `useInsertionEffect` 的区别不在“存哪”，在“何时跑”：insertion（样式注入，mutation 之前）→ layout（mutation 之后、绘制之前）→ passive（绘制之后）。`use()` 可以读 thenable（Suspense）与 Context，是 19 统一的“读一切”入口；`useOptimistic` / `useActionState` / `useTransition` 是并发 + Server Actions 的配套。

### 渲染器分离：HostConfig 是唯一的平台接口

- reconciler 本身不知道 DOM 长什么样：所有平台操作都走 `ReactFiberConfig`（`packages/react-reconciler/src/forks/ReactFiberConfig.dom.js` 等 fork），接口是 `createInstance` / `appendChild` / `commitUpdate` / `scheduleTimeout` 等。DOM 侧的具体实现在 `react-dom-bindings`（`createInstance`、`diffProperties`、`listenToAllSupportedEvents`——事件委托到根容器，合成事件系统）。
- 同一个 reconciler 可以长出 DOM、Native、ART、Test、自定义渲染器——这就是为什么 `react-reconciler` 单独发包（`0.34.0`）。测试用的 `react-noop-renderer` 就是一个最小 HostConfig：节点是普通 JS 对象，没有 DOM，`getChildrenAsJSX()` 直接拿树做断言。
- `createRoot`（`packages/react-dom/src/client/ReactDOMRoot.js`）：`createContainer` 建 FiberRoot → `updateContainer` 调度 → 首次渲染是 `ConcurrentRoot`（`ReactRootTags.js`）。`hydrateRoot` 走同一条路，只是多了 `scheduleInitialHydrationOnRoot` 与 hydration 认领服务端节点。

### Suspense / 并发原语

- `Suspense`：子节点挂起（throw thenable）时，边界渲染 fallback；`OffscreenComponent` 把挂起的子树藏起来（`hidden` 模式先渲染但不提交）；`SuspenseList` 控制多个边界的揭示顺序（`revealOrder` / `tail`）。`Activity`（19 新）是 Suspense 的通用化：可隐藏/可恢复的 UI 区域，替代了 LegacyHidden。
- `startTransition` / `useTransition`：过渡更新走 TransitionLane，不阻塞离散输入；`isPending` 在过渡渲染期间为 true，提交后变 false。`useDeferredValue` 是同一机制的语法糖（把一个值滞后到低优先级渲染）。`useSyncExternalStore` 解决“外部 store + 并发撕裂”：读到的快照必须带版本号，撕裂时强制同步重渲染。
- 关键取舍：并发不是“更快”，是“可打断 + 可丢弃 + 有序降级”。代价是状态模型变复杂（tearing、lane 过期、重试），所以 19 才把 `use()`、`Activity`、`useOptimistic` 这些收敛成固定模式。

### 服务端：Fizz 流式 SSR + Flight（RSC）

- `react-dom/src/server/ReactDOMFizzServer*.js`：Fizz 是流式 SSR——先吐 HTML 骨架（`renderToReadableStream` / `renderToPipeableStream`），Suspense 边界的内容在数据就绪后以 `<div hidden>` + 内联 `<script>` 的形式流式补齐，客户端 hydration 按 `SuspenseyImages` 等规则逐段认领。静态导出（`ReactDOMFizzStatic*`）是不带 hydration 的纯 HTML。
- Flight（`react-server` + `react-server-dom-webpack` 等）：Server Component 在服务端渲染成一种“组件树的序列化格式”（不是 HTML），流式发给客户端，客户端的 Flight 客户端再把它拼回 React 树。`react-server-dom-*` 的区别只是“模块引用怎么解析”（webpack chunk id / turbopack / parcel / ESM），协议本身在 `react-server/src/` 与共享的 Flight 运行时。RSC 的意义：服务端组件不进客户端包，数据获取与渲染合在服务端做一次。
- `react-refresh`（Fast Refresh）与 DevTools（`react-devtools-*`）是开发体验层：热更新靠 Babel 插件给组件加 `$$typeof` 族签名、运行时比对签名决定“保留 state 还是重挂”。

### 构建与测试组织

- **构建**：rollup 多产物——每个包 × 每种 release channel（stable / experimental / www）× 每种目标（NODE_DEV / NODE_PROD / ESM / FB），由 `scripts/rollup/build.js` 与 `build-all-release-channels.js` 编排；`shared/ReactFeatureFlags.js` 是编译期开关表（`__DEV__`、`enableXxx`），同一份源码靠 flag 编出不同行为。Flow 类型贯穿全仓（`@flow` 注释 + `flow-bin`），`yarn flow` 做检查。
- **测试**：`yarn test <正则>` → `scripts/jest/jest-cli.js`（默认 `--release-channel=experimental`）→ `scripts/jest/config.source.js`；jest 30 + babel-jest，`__tests__/` 按包分布；`react-reconciler/src/__tests__/` 是主战场（约 90 个测试文件），多半用 `react-noop-renderer` + `internal-test-utils` 的 `act`。测试分三类：单元（元素、Hooks、Scheduler）、集成（Suspense/Transition/ErrorBoundary 的时序）、fuzz（`ReactSuspenseFuzz-test.internal.js` 这类随机操作序列）。
- **错误码**：生产包不内联错误文案，只留数字码（`formatProdErrorMessage` + `scripts/error-codes/extract-errors.js`），靠 react.dev 查表——包体积优化的典型手法。

### 对照

- vs #78 vuejs/vue（下一个）：Vue 是“响应式追踪 + 细粒度依赖”——数据变了就知道谁要用；React 是“全树重算 + diff 跳过”——数据变了就重算一遍再看谁变了。Vue 的代价在依赖收集的簿记，React 的代价在每次渲染的算量；React 19 的 Compiler（`ReactCompilerRuntime.js`，`__COMPILER_RUNTIME`）就是在往“自动 memo”补课——编译期把“哪些 props 变了”算出来，省掉手写 `useMemo` / `memo`。
- vs #14 libuv：libuv 的事件循环是“六阶段 + 句柄 ref/active 位 + 批量重注册”；React 的 scheduler 是“最小堆 + 五档优先级 + 时间片让出”。两者都在解决“多路任务抢一块主线程”，但 libuv 面向 I/O 事件，React 面向渲染工作；React 的 lane 位掩码与 libuv 的 `uv__io_t` 的 pevents/events 分离是同一类“用位运算做调度账本”的手法。
- vs #73 tree-sitter：tree-sitter 把“编辑”做成增量（改一行只重解析受影响的子树）；React 把“更新”做成增量（改一个 state 只重渲染受影响的 fiber）。两者都是“把全量工作切成可复用的小块 + 脏标记”，只是 tree-sitter 的脏标记是 `has_changes`，React 的是 lane。
- vs #87 facebook/jest（队列里下一个 JS 测试框架）：React 的测试跑在 jest 上，但 React 自己还维护了 `jest-react`（`0.18.0`）与一整套自定义 jest 配置（haste 模块解析、自定义 transform、console mock、按 release channel 切环境）——大 monorepo 用测试框架的方式本身就是一课。

## 实测结果（2026-12-12 补跑）

### 装依赖：yarn 拉包被代理掐，改走 npm

- yarn 1.22.22 经 `npm install --prefix` 装好，但 `yarn install --frozen-lockfile --network-concurrency 2` 在 Fetching 阶段 TLS aborted（出口代理掐 yarn 拉取，与 #84/#87 的 yarn 4 同病；yarnpkg.com 已是「始终允许」也无济于事）。中途 yarn 还把 yarn.lock 写坏过一次，已 `git checkout` 恢复原版。
- 改走 npm 路线（#87 jest 先例）：根 `package.json` 里 `eslint-plugin-react-internal` 的 `link:` 改 `file:`（npm 不认 link:）；本仓没有 `workspace:` 协议，workspaces 本就是 `packages/*`，比 jest 省事。`npm install --ignore-scripts --legacy-peer-deps`（带代理、`npm_config_maxsockets=5`）2 分钟装 **2,005 包**。postinstall（createFlowConfigs）跳过，不影响测试。
- **安装保真坑一（版本漂移）**：npm 把 @babel/core / traverse 升到 7.29.x，而 yarn.lock 对根范围钉的是 core 7.24.5 / traverse 7.26.9（lock 里同一包多版本并存，yarn 按依赖者分发、npm 提升最新）。已把根 devDep 的 core/traverse 按 lock 钉死，并用 overrides 给旧插件（proposal-class-properties 7.10.4）钉回它在 lock 里的 helper 版本（helper-create-class-features-plugin 7.10.5、helper-plugin-utils 7.24.5；transform-spread 的 helper-plugin-utils 7.26.5）。
- **安装保真坑二（transform 报 spread-in-super）**：即便钉回 lock 版本，凡含「派生类 + 类字段」的测试文件（如 ReactHooksWithNoopRenderer、ReactSuspenseWithNoopRenderer）在 transform 阶段都报 `It's not possible to compile spread arguments in super() without compiling classes`。根因：babel.config.js 有 transform-spread 却没有 transform-classes，class-properties（loose）给无构造函数的派生类合成 `constructor() { super(...arguments); ... }`，spread 插件见到 super 里的 spread 就抛。最小复现已确认与具体文件无关。处理：本地从 babel.config.js 摘掉 `@babel/plugin-transform-spread` 一行——Node 24 原生支持 spread，语义不变，类保持原生类。摘掉后所有目标文件 transform 正常、上游测试全过。克隆的 `package.json` / `babel.config.js` 留有这些安装期修改（另有未跟踪的 package-lock.json 与拷入的自写验证文件），yarn.lock 已恢复原版；源码本身未动。
- jest 缓存须 `--cacheDirectory=/tmp/jest77`：默认缓存落在 TMPDIR（/home overlay）时 write-file-atomic 的 chown 报 EPERM（#87 同坑）。跑测试前清代理变量（http_proxy 等 + NODE_USE_ENV_PROXY），装依赖时保留。

### 自写验证：12 组全过，两次一致

拷入 `packages/react-reconciler/src/__tests__/ReactLab77Verify-test.js`，`node ./scripts/jest/jest-cli.js ReactLab77Verify --maxWorkers=2`（experimental channel）：**12/12 通过，连续两次一致**，改 babel 配置后又跑一遍仍全过。覆盖：元素形状（`$$typeof`/key/ref/props）、jsx runtime、useState 批量+函数式更新、useReducer 惰性初始值、effect 顺序（layout 先于 passive）+卸载清理、memo bailout、Context 传播、Error Boundary、Suspense fallback→resolve、useTransition isPending、useRef/useMemo、flushSync。

分析阶段标的不确定项，实测结论：

- **第 8 组（推断错，已修正）**：原以为被边界接住的错误要用 `assertConsoleErrorDev(['Error: boom\n in Boom (at **)...'])` 断言，首跑失败且 Received 为空。查源码：`packages/internal-test-utils/shouldIgnoreConsoleError.js` 刻意过滤 ReactFiberErrorLogger 的被接住错误日志（注释 "They are noisy too so we'll try to ignore them"），断言工具根本看不到。实际日志形态是 `console.error('%o\n\n%s\n\n%s\n', error, 'The above error occurred in the <Boom> component.', 'React will try to recreate ... Boundary.')`。按上游同类测试写法改用 `spyOnDev(console, 'error')` 直接查 mock（setupTests 提供的全局，禁裸 jest.spyOn），断言调用 1 次、error.message、组件名与边界名后通过。
- **第 10 组（推断成立）**：过渡渲染确实经过「旧 count=0 + isPending=true」的中间渲染，最终 `[1, false]`。
- **第 5 组**：layout 先于 passive、卸载两类清理都发生，成立。

### 上游范围验证：三批全过

`node ./scripts/jest/jest-cli.js <pattern> --maxWorkers=2 --cacheDirectory=/tmp/jest77`（experimental channel，清代理变量）：

1. `ReactCreateElement ReactHooksWithNoopRenderer`：2 套件 **123 项全过**。
2. `ReactSuspenseWithNoopRenderer Scheduler`：9 套件（Suspense + Scheduler/Mock/Profiling/PostTask/SetImmediate/SetTimeout + ReactSchedulerIntegration + ReactTestUtilsActUnmockedScheduler）**143 通过、1 跳过**。
3. `ReactDOMComponent ReactDOMServerIntegration`：23 套件 **1,770 项全过**（含 Fizz 服务端集成全套：Attributes/Basic/Hooks/Elements/Select/Textarea/Input/Checkbox/Refs/Fragment/Modes 等）。

全量测试未跑（react-reconciler 一个包约 90 个测试文件、react-dom 更多），按范围验证收口；rollup 构建未跑（补跑清单里是可选）。

## 诚实缺口

- 只通读了核心链路的入口与关键文件（ReactClient、ReactJSXElement、ReactFiber、ReactFiberLane、ReactFiberBeginWork、ReactFiberHooks、ReactFiberWorkLoop、ReactFiberReconciler、Scheduler、ReactDOMRoot、jest-cli、ReactHooks 的头部）；`ReactFiberWorkLoop.js`（约 5,600 行）、`ReactFiberBeginWork.js`（约 4,400 行）、`ReactFiberHooks.js`（约 5,400 行）只读了头部与 imports，没有逐行通读；`ReactFiberCommitWork.js`、`ReactChildFiber.js`、`ReactFiberCompleteWork.js`、`ReactFiberThrow.js`、`ReactFiberSuspenseComponent.js` 没读。补跑时另读了 ReactFiberErrorLogger、internal-test-utils 的 consoleMock/shouldIgnoreConsoleError、scripts/jest/preprocessor 与 babel.config.js（为定位 transform 问题）。
- Flight / Fizz / DevTools / React Compiler / react-refresh 只看了包目录与入口文件，没进实现（Fizz 只经上游 ServerIntegration 测试间接验证）。
- `react-dom-bindings`（事件系统、DOM diff 细节）与 `scheduler` 的 `SchedulerPostTask` / `SchedulerNative` fork 没细读。
- 上游测试是范围验证（34 套件、2,036 项通过 1 跳过），不是全量；stable/www channel、生产构建（rollup）未测。本地摘了 transform-spread 才跑通 transform，上游 CI 如何处理该组合未查证（可能是 lockfile 升 babel 7.29 后 OSS 配置的真实毛边，也可能是 CI 有别的缓存/配置）。
