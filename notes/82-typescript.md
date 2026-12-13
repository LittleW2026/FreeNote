# #82 microsoft/TypeScript —— 已完成（2026-12-12 补跑计入）

- **状态**：2026-12-12 上午只做分析、验证被执行风险检查拦住未计入；同日 统一批准 21 个补跑项目都跑后补跑完成，**计入完成数，进度 88/100 → 89/100**。
- **版本**：JS API 包 `packages/typescript` 为 **7.1.0**，Apache-2.0，Star 112,045；克隆 `--depth 1`，commit `dfabbfef4`，克隆 481 MB。根 `package.json` 是 monorepo 壳（version 0.0.0）。补跑实测：构建出的 tsc 二进制 `--version` 输出 **Version 7.2.0-dev**（JS 包 7.1.0 与核心 dev 版本号并不同步，分析时留的疑问至此核实）。
- **实验记录**：`82-typescript/test_typescript_verify.mjs`（自写验证 34 项断言，补跑全过两次）；克隆在 `TypeScript/`，构建产物 `built/local/tsc`（39 MB），克隆 `git status` 干净。

## 一句话定位

TypeScript 是给 JavaScript 加**可选静态类型**的语言，附带一整套工具链：编译器（类型检查 + 类型擦除后输出可读的标准 JS）+ 语言服务（IDE 的补全、跳转、重构都靠它）。意义不在“多一种语法”，而在**让大型 JS 工程可维护**：类型错误在编译期暴露、重构有机器兜底、编辑器能理解代码。编译产物刻意保持可读的标准 JS，且除 `enum`、命名空间、参数属性等少数带运行时语义的语法外，类型本身**零运行时成本**。

## 架构：双层——Go 原生核心 + JS API 薄客户端

这是本快照最值得注意的一点：仓库已完成从“TS 写 TS 编译器”到“Go 写编译器”的迁移（TypeScript 6/7 的原生化）。

- **`tsc/` —— Go 写的编译器本体**（`go.work` 含 `./tools` 与 `./tsc`）：`tsc/internal/` 是编译器与语言服务代码，`tsc/cmd/{tsc,build,incremental}` 是 CLI 入口，`tsc/testdata/` 是测试用例与基线。
- **`packages/typescript/` —— JS API 包**（npm 发的就是它）：本身不再内含编译器实现，而是**薄客户端**——`src/api/sync|async/` 通过传输层调 Go 核心：`tsc/internal/api/` 里有 `server.go`、`session.go`、`proto.go`、`protocol_msgpack.go`（msgpack 编码的 JSON-RPC 协议）；另有 `src/wasm/`（WASI 传输，把 Go 核心编译成 wasm 跑）。同步版 API 是**自动生成的**（`src/api/sync/api.ts` 头注明由 `src/api/async/api.ts` 生成，`npm run generate` 再生成）。
- **`packages/vscode-typescript/`**：VS Code 扩展；`tools/`：仓库工具、生成器与流水线。

## 核心管线（Go，`tsc/internal/`）

1. **scanner**（`scanner.go` 2,997 行）：词法分析，字符流 → token 流；含 JSDoc、正则、模板字符串等扫描逻辑。JS 包里另有一份 TS 实现的 scanner（`packages/typescript/src/ast/scanner.ts`，供 JS API 侧使用）。
2. **parser**（`parser.go` 7,011 行）：token 流 → AST；错误恢复式解析，语法错也产出尽量完整的树（IDE 场景必须）。
3. **binder**（3,676 行）：AST → 符号表（symbol），建立声明与名字的绑定、控制流图雏形。
4. **checker**（30 个文件，**63,877 行**；其中 `checker.go` 一个文件 33,337 行）：类型检查核心。分工文件一目了然：`flow.go` 控制流分析（narrowing 类型收窄就靠它）、`inference.go` 类型推断（泛型实参、上下文类型）、`relater.go` 可赋值性关系（结构类型系统的“能不能赋过去”）、`types.go` 类型表示、`nodebuilder*.go` 把内部类型再打印回源码形式（用于悬停提示、错误信息）、`services.go` 语言服务侧的检查入口、`tracer.go` 追踪。
5. **emitter / printer**（`printer/` 14,788 行，`compiler/emitter.go`）：类型擦除后输出 JS，附带 sourcemap、declaration（`.d.ts`）生成。
6. **Program 统筹**（`compiler/program.go` 2,803 行）：`Program` 对象管文件加载（`fileloader.go`）、模块解析、配置（`tsoptions`）、增量与工程引用（`projectreference*.go`）；`checkerpool.go` 把检查并行化。
7. **语言服务**（`ls/` 79 个文件，32,087 行）+ **LSP**（`lsp/` 34 个文件，6,322 行）：补全、定义跳转、重命名、语义高亮等编辑器能力都走这里；`fourslash/` 是语言服务测试的专用脚本语言。

## 构建与测试（分析时只读 Herebyfile 与 package.json；补跑已实测，见下）

- **构建入口是 `hereby`**（`Herebyfile.mjs` 约 3,680 行）：根 `package.json` 的 `build/test/lint/format` 全是 `hereby …`。`hereby build` 产出 tsc 二进制；`hereby test` 跑测试。
- **代码生成是构建的一部分**：枚举、编码器、contentmapper、Go AST 与 TS AST 的生成器、Unicode 数据生成（`tools/scripts/tsc/generate-*.ts`、`tsc/internal/stringutil/_scripts/`）。构建前要先跑生成步骤，改 AST 定义不跑生成就会对不上。
- **测试以快照/基线（golden）测试为主**，不是单元测试：`tsc/testdata/tests/cases/compiler/` 下 **7,360 个** `.ts/.tsx` 用例（文件数统计），另有 `conformance/` 与 `transpile/` 两组；跑一次把输出写到 `tsc/testdata/baselines/local`，与 `baselines/reference` 逐文件比对，差异即失败，`hereby baseline-accept` 接受新基线。用例文件头用 `// @target: esnext`、`// @strict: true`、`// @filename:` 这类注释声明编译选项与多文件结构。测试运行器在 `tsc/internal/testrunner/`（`compiler_runner.go`、`transpile_runner.go`、`test_case_parser.go`），按仓库说明可单跑：`go -C ./tsc test -run='TestLocal/<用例名>' ./internal/testrunner`。
- **JS API 包的测试**是另一套：`packages/typescript/test/*.test.ts`，Node 自带 test runner（`npm run test:only` → `node --test`），另有 `test/async`、`test/sync`、`test/browser` 子目录与 `*.bench.ts` 基准。

## 对照

- vs #73 tree-sitter：tree-sitter 是通用增量解析器（只管语法树）；TS 是专用语言的**全套管线**（解析 + 类型系统 + 发射 + 语言服务），checker 一个包就 6 万多行。
- vs #31 numpy / #79 express / #81 lodash：后三者是 TS 类型化的**受益者**——没有 TS， lodash 那 308 个函数的签名与重载在编辑器里是黑盒；TS 的存在让整个 JS 生态有了机器可读的接口契约。
- vs #37 gin / #46 tokio：Go 的并发模型在这里的落点是 `checkerpool.go`——类型检查按文件分片并行，与 tokio 的任务调度是同一类问题、不同战场。
- vs #61 opencv：两者都是“大而全的基础设施”，但 OpenCV 的复杂度在算法与硬件后端，TS 的复杂度在**类型系统本身**（结构类型、泛型、控制流收窄、 declaration 合并）。

## 补跑实测（2026-12-12）

- **装依赖**：根目录 `npm ci --no-audit --no-fund --ignore-scripts` 首跑约 8 分钟后 ECONNRESET（某个 Azure blob tarball 被出口代理断开）；加 `--maxsockets=2 --fetch-retries=5` 重跑靠缓存 12 秒装完 303 个包（node_modules 536 MB）。yarn 不用，老规矩。
- **构建**：`npx hereby build --no-generate`（生成源码已提交在仓里，`--no-generate` 跳过代码生成；hereby 的 generate 默认在非 CI 开启）。实际执行的是 lib 拷贝（`tsc/internal/bundled/libs` → `built/local/`）+ `go build -tags=noembed -o built/local/tsc ./cmd/tsc`（cwd `tsc/`）。Go 构建 `GOMAXPROCS=1 GOFLAGS=-p=1 GOGC=50`、GOTMPDIR/TMPDIR 放 /home，**耗时 12 分 46 秒**——checker 包（6 万多行）单包编译是主要成本，峰值 RSS 约 620 MB。产物 39 MB，`--version` 输出 `Version 7.2.0-dev`。
- **自写验证 34/34 全过、两次一致**（`test_typescript_verify.mjs`，TSC_BIN 指向 built/local/tsc，跑前清代理变量）：版本、类型擦除发射、5 类诊断码（TS2322/TS2339/TS2554/TS18047 等）与非零退出、泛型推断正反例、接口/类 + 发射 JS 真跑（area(2)=12.56…）、enum 运行时对象、.d.ts 声明发射、esnext 保留 import、sourcemap、--pretty false 一行一条诊断。
 - 首跑 32/34，两个失败都是**脚本期望写错、不是 TS 的 bug**，已改脚本：① `import from "node:fs"` 在没装 @types/node 时报 TS2591 退出 2（改成相对模块 `./dep.js`）；② sourcemap 的 `sources` 是相对 .js.map 所在目录的 `../main.ts`，不是 `main.ts`。
- **上游范围验证全过**（未跑全量 hereby test）：
 - Go 侧基线用例 5 个：`go -C ./tsc test -count=1 -v -run 'TestLocal/^(class2|contextualTypingGenericFunction2|didYouMeanStringLiteral|genericCallAtYieldExpressionInGenericCall1|ClassDeclaration10)\.ts$' ./internal/testrunner` —— 5 个用例全 PASS，含 error/content mapper/output/sourcemap/type/symbol 等子基线共 51 条 PASS、0 FAIL（测试二进制首次编译约 9 分钟，缓存后重跑 13 秒）。注：不带锚点的正则会连带匹配 protected*Class*2 等用例，首跑那批也全过；基线无差异，未动 baseline。
 - JS API 包单文件：`packages/typescript` 里 `node --conditions @typescript/source --test test/path.test.ts` —— **12/12 全过**（路径键/根路径类型格/document URI 往返等）。
- 克隆未改任何文件（`git status` 干净；built/ 与 node_modules 均被忽略）。

## 诚实缺口

- 上游只跑了范围验证：compiler 基线 7,360 个用例只抽了 5 个，conformance/transpile/fourslash/语言服务/LSP 测试未跑，JS API 包只跑了 path.test.ts 一个文件（sync/async/browser/bench 未跑）；全量 `hereby test` 按清单要求未跑。
- 构建用了 `--no-generate`：代码生成管线（枚举/编码器/AST/Unicode）只读未实测；wasm/WASI 传输、vscode 扩展未构建未测。
- 只测了 CLI 面的编译行为，没深入 checker 内部算法（flow 求值、实例化深度、模块解析细节）、没测增量构建/工程引用/watch、没做性能测量。
