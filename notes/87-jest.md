# #87 facebook/jest — JS 测试框架本身

- 版本：30.5.2-dev，master，commit `a47fa64`（`feat(expect-utils): support Error.isError via jest-util`）
- 许可证：MIT；Star 45,487
- 完成日期：2026-12-12
- 状态：**已完成，计入完成数，进度 71/100 → 72/100**

## 一句话理解

Jest 不是一个测试库，而是一整条“找测试 → 分发 → 沙箱执行 → 断言/快照 → 汇总”的流水线：
CLI 读配置 → haste-map 爬文件找测试 → TestScheduler 按依赖/失败历史排队 →
jest-worker 子进程农场并行跑 → 每个文件一个 jest-runtime 沙箱（自己的模块注册表 +
mock 注册表）→ jest-circus 事件驱动跑 describe/it → expect 断言 + 快照比对 →
reporters 汇总。它赢在“零配置开箱即用 + 并行 + 快照 + 强大 mock”四件事合在一个
工具里，而不是某一项单点最强。

## 工程结构（47 个包，Yarn 4 Berry monorepo，Lerna-lite）

| 包 | 职责 | 关键点 |
|---|---|---|
| jest-cli | 入口 | `bin/jest.js`；解析参数，调 jest-core |
| jest-config | 配置 | 读 jest.config.*/package.json，归一化、校验、默认值；Jest 30 起裸目录无配置文件直接报错（实测） |
| jest-core | 编排 | `runJest.ts` + `TestScheduler.ts`：SearchSource 找测试、按序/随机/失败优先调度、watch 模式、聚合结果 |
| jest-runner | 执行器 | `EmittingTestRunner`：向 jest-worker 农场派发测试文件，收事件流 |
| jest-worker | 并行农场 | `Worker` + `Farm` + `WorkerPool`：子进程池，按 CPU 核数分发，支持 Fifo/Priority 队列 |
| jest-runtime | 沙箱 | 每个测试文件独立的模块注册表（`requireModule`/`requireModuleOrMock`）、mock 注册表、jest 对象注入（`jest.fn`/`jest.mock`/`requireActual`）；`babel-plugin-jest-hoist` 把顶层 `jest.mock` 提升到 import 之前 |
| jest-circus | 测试运行器 | 事件驱动：`describe`/`it`/`beforeEach` 等只是往状态机发事件，`run.ts` 按事件树顺序执行；支持 retry、随机化、并发测试 |
| jest-circus 的前身 jest-jasmine2 | 仍保留，`JEST_JASMINE=1` 可切回 | 兼容层 |
| expect / expect-utils | 断言 | `toBe` 引用相等 vs `toEqual` 结构相等 vs `toStrictEqual`（undefined 键也计较）；非对称匹配器 `objectContaining`/`arrayContaining`/`any`；`resolves`/`rejects` |
| jest-mock | mock | `jest.fn`（调用记录 + mockReturnValue/MockImplementation）、`spyOn`、`mockClear`（只清记录）/`mockReset`（清实现）/`mockRestore`（还原真身） |
| jest-snapshot / jest-snapshot-utils | 快照 | 首次写 `.snap` 文件，后续比对；`toMatchInlineSnapshot` 写回源码 |
| pretty-format / jest-diff | 打印与 diff | 结构化打印（带 ANSI 颜色标记）、行级 diff |
| jest-transform + babel-jest | 转换 | 测试文件先经 babel 转换再执行，带磁盘缓存；TS 类型用 Node 原生剥离（30.5.2 新特性） |
| jest-haste-map | 文件图 | 爬文件系统建模块映射，watchman 可选；watch 模式只重跑改动相关的测试 |
| jest-fake-timers | 假时钟 | 现代实现劫持 setTimeout/setInterval，可 `advanceTimersByTime` |
| jest-each | 参数化 | `test.each` 表格驱动 |
| jest-environment-node / -jsdom | 测试环境 | 每个测试文件一个全局环境（jsdom 是可选依赖） |
| jest-reporters / jest-console | 输出 | 默认 reporters、verbose、JUnit、覆盖率（istanbul） |

## 业务逻辑：一次 `jest` 运行发生了什么

1. `jest-cli` 解析参数，`jest-config` 读配置、定 rootDir、testMatch、transform。
2. `jest-core/runJest`：`SearchSource` 用 haste-map 找出全部测试文件；`--watch` 时只取改动相关的。
3. `TestScheduler` 把测试文件按 sequencer 排序（默认先跑失败过的），交给 `jest-runner`。
4. `jest-runner` 把文件分给 `jest-worker` 子进程池（默认核数个 worker）。
5. 每个 worker 里 `jest-runtime` 为该文件新建一个沙箱：独立 `require` 注册表、
   独立 `jest` 对象、独立全局环境；`jest-transform` 把源码（TS/JSX）转成可执行 JS，
   转换结果缓存到磁盘。
6. 文件执行时 `describe`/`it` 并不立即跑，只是向 jest-circus 状态机注册事件；
   注册完后 `jest-circus/run.ts` 按事件树执行：beforeAll → 每个 test（beforeEach →
   本体 → afterEach）→ afterAll，中间 `expect` 失败即记该用例失败。
7. `jest-mock` 的 `jest.mock` 工厂在模块首次 `require` 时生效——所以必须在文件
   顶层声明（babel-plugin-jest-hoist 提升），在测试体内调用时依赖模块早已加载，
   替换不到已缓存的模块（自写验证里实测踩中，见下）。
8. 快照：`toMatchSnapshot` 首次写 `.snap`，之后逐字比对；快照内容含 chalk 颜色
   序列，跑测试时必须带颜色才能对上（见“沙箱踩坑”）。
9. 结果经 `jest-test-result` 聚合，reporters 打印；`--coverage` 时 istanbul 插桩
   统计覆盖率。

## 为什么这样做

- **子进程农场而不是线程**：测试文件互相隔离，一个文件的全局污染、未捕获异常、
  进程退出都只影响自己；代价是进程启动成本，用 haste-map 缓存 + transform 缓存摊薄。
- **每个文件一个模块注册表**：`jest.mock`、`jest.resetModules` 才有意义；不用它，
  mock 会跨文件泄漏。
- **circus 用事件树而不是直接执行**：describe 嵌套、`.only`/`.skip`、retry、随机化、
  并发测试都要在“收集完结构”之后才能决定执行顺序；直接执行做不到。
- **快照测试**：UI/序列化输出“长得像就行”的场景，写断言成本极高，快照把“期望值”
  外置成文件，改动时 diff 可审。
- **零配置**：babel-jest + 默认 testMatch + 默认 jsdom/node 环境，新项目不用写配置
  就能跑，这是 Jest 打赢 mocha + 散装工具链的关键。

## 项目意义

JS 生态事实标准的测试运行器：React、Vue、Angular、Node 官方文档示例都在用它。
它把“测试”从一堆散件（runner + 断言库 + mock 库 + 覆盖率 + watch）收敛成一个
整体；其模块注册表 + mock 模型、快照模型、worker 农场模型被 vitest 等后来者全盘
继承。理解 Jest 等于理解现代 JS 测试工具链的共同祖先。

## 自写验证（`87-jest/verify/`，本地构建的 jest 30.5.2-dev）

被测小模块：`sum.js`（sum/asyncSum/divide）+ `greeter.js`（依赖 sum）。

| 组 | 内容 | 结果 |
|---|---|---|
| matchers | toBe/toEqual/toStrictEqual（undefined 键差异）、toContain、toHaveLength、toMatch、toBeCloseTo、大小比较、真值/空值、toThrow、非对称匹配器 | 全过 |
| async | resolves/rejects、done 回调 | 全过 |
| mocks | jest.fn 调用记录/返回值、mockReturnValueOnce、mockClear 与 mockReset 的区别、spyOn + mockRestore | 全过 |
| module mock | 顶层 `jest.mock` 替换模块（含依赖它的 greeter）、`jest.requireActual` 绕过 mock | 全过 |
| snapshots | 对象快照 + 内联快照 | 全过（2/2） |
| fake timers | 现代假时钟 advanceTimersByTime、runAllTimers/interval | 全过 |
| each | test.each 表格 4 行 | 全过 |
| lifecycle | beforeAll/beforeEach/afterEach/afterAll 顺序断言 | 全过 |
| CLI | `--listTests`、`-t` 按名过滤、`--coverage` | 全过 |

**结果：2 个套件、22 个测试、2 个快照全部通过；`--coverage` 下 sum.js/greeter.js
语句/分支/函数/行全部 100%。**

运行方式：`cd 87-jest/verify && node ../../jest/packages/jest-cli/bin/jest.js --runInBand --no-cache`。
（`verify/` 里的 jest.config.js 是最小配置；Jest 30 在裸目录无配置文件会直接报错，
见下。）

### 自写验证里踩中的一个真行为

`jest.mock` 写在测试体里、对已加载模块无效：初版把 `jest.mock('../sum', …)` 放在
`test()` 回调里，`greeter.js` 在文件顶部已加载真实 `sum`，`greet('hi',1,2)` 返回
`hi: 3` 而不是 `hi: 100`，1 项失败。这是 Jest 的设计而非 bug——mock 只在模块首次
require 时生效，顶层声明靠 babel-plugin-jest-hoist 提升到 import 之前。改成独立
文件顶层声明后 2/2 通过。

## 上游范围验证（本地构建的 jest 跑自己的单元测试）

范围：`packages/expect`、`packages/jest-circus`、`packages/jest-mock`、
`packages/pretty-format`、`packages/diff-sequences` 的全部单元测试。

命令（仓库根目录，`87-jest/lab-config.mjs` 是把根配置的 projects 收窄到只含根项目、
排除未安装的 examples 的临时配置）：

```
FORCE_COLOR=1 node ./packages/jest-cli/bin/jest.js \
  --config 87-jest/lab-config.mjs \
  packages/expect packages/jest-circus packages/jest-mock \
  packages/pretty-format packages/diff-sequences \
  --maxWorkers=2 --no-cache --cacheDirectory=/tmp/jest-cache-87 --color
```

**结果：52 个套件、1,920 个测试、876 个快照，全部通过，0 失败。**

## 构建与安装（沙箱踩坑，全是实测）

- 克隆：`git clone --depth 1 https://github.com/facebook/jest.git` 一次成功，
  HEAD `a47fa64`。
- 构建：`node ./scripts/build.mjs`（webpack 逐包打包）约 10 秒成功，`packages/*/build/`
  齐全。注意：单元测试从 `src/` 读被测包、从 `build/` 读其他 workspace 包，所以构建
  是跑上游测试的前置条件。
- **yarn 装不上**：自带 yarn 4.18.0 直连 15 秒即报 `EPROTO … wrong version number`；
  补 `YARN_HTTP_PROXY/YARN_HTTPS_PROXY` + `YARN_NETWORK_CONCURRENCY=2` 后进入
  Fetch 步，仍以 `TLSSocket.socketCloseListener` 连接中断失败——与 #84 prettier 同一
  类故障：出口代理掐 yarn 的拉取，与 yarnpkg.com 放行无关。
- **npm 直接装也不行**：npm 10.9.4 不认 `workspace:*` 协议（`EUNSUPPORTEDPROTOCOL`）。
- **最终走通的办法**（只改克隆内文件，不动上游）：把 49 个 package.json 里的 298 处
  `"workspace:*"` 批量换成 `"*"`（npm 会把 `*` 解析到本地 workspace 包），根
  package.json 的 workspaces 从 `["packages/*","website","examples/*"]` 收窄到
  `["packages/*"]`（跳过 docusaurus 网站，装它又大又与验证无关），再
  `npm install --ignore-scripts --no-audit --no-fund --legacy-peer-deps`（peer 冲突
  是 eslint-plugin-jest@29 与 eslint 10 的版本范围问题，legacy 解决）——
  **2 分钟装好 1,263 个包**，node_modules 404 MB。
- **transform 缓存写不到 /home**：`--no-cache` 下仍有写缓存动作，TMPDIR 指到
  /home 下的 overlay 目录时 `write-file-atomic` 的 chown 报 `EPERM`，38 个套件
  因此失败。改 `--cacheDirectory=/tmp/jest-cache-87`（tmpfs）后解决。
- **快照必须带颜色跑**：不带 `FORCE_COLOR=1 --color` 时 805 个快照因缺少 chalk
  ANSI 序列而全不匹配（665 测试失败）；这是仓库 `copilot-instructions.md` 里
  明文写死的坑，带颜色重跑即 1,920 全过。
- **Jest 30 强制要求配置文件**：在无 jest.config.* 的裸目录跑 `jest` 会直接报
  `Could not find a config file`，不像旧版会用默认配置。
- 上游测试的根配置 `jest.config.mjs` 声明 `projects: ['<rootDir>', '<rootDir>/examples/*/']`，
  但 examples 未安装依赖会炸配置加载；用 `87-jest/lab-config.mjs` 把 projects
  收窄到根项目即可。

## 诚实缺口

- 只跑了 5 个包的单元测试（expect/circus/mock/pretty-format/diff-sequences），
  其余 40 多个包（jest-runtime、jest-worker、jest-haste-map、jest-config 等）与
  全量套件没跑；e2e（`e2e/__tests__/`，200+ 夹具）没跑——examples 未装依赖，
  且 e2e 需要真实子进程/文件监听，范围验证之外。
- 没测 watch 模式、--watchAll、--onlyChanged、haste-map 增量。
- 没测 ESM 测试（`--experimental-vm-modules` 的 jest-runtime-vm-modules 套件）。
- 没跑 `yarn lint`、typecheck、tstyche 类型测试。
- `verify/` 的覆盖率 100% 只针对两个 10 行小模块，不代表对 Jest 本身的覆盖。
- 克隆内的 package.json/workspaces 改动是本地绕安装的权宜之计，未恢复原状
  （恢复即无法装依赖）；`git status` 因此不干净，但改动仅限安装元数据，不碰源码。
