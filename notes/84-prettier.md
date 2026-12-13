# #84 prettier/prettier —— 已完成（2026-12-12）

- **状态**：✅ **已完成**。自写验证 46/46 全过；上游范围验证 271 个套件、9,251 项，0 失败。进度 **70/100 → 71/100**。
- **版本**：3.11.0-dev，master，commit `acd7b3e`（"Update `jest-light-runner` to v0.8.3 (#20737)"），MIT，Star 52,799。
- **克隆**：`github-lab/prettier/`（`--depth 1`，`git status` 干净）；依赖用 npm 装（见下文 yarn 三次失败经过）。

## 理解总结

Prettier 不是“按规则拼字符串”的格式化器，而是一条 **parse → AST → Doc（中间表示）→ 打印** 的管线，核心思想是：**格式由结构决定，不由原文决定**——先把代码解析成 AST 丢掉全部空白，再从 AST 生成与排版无关的 Doc，最后按 `printWidth` 把 Doc 排成文本。同一份 AST 永远打出同一份结果，这就是它“有主见”（opinionated）的底气：选项很少（29 个），且大多是开关而不是风格旋钮。

### 1. 管线（`src/main/core.js`，`formatWithCursor` → `coreFormat`）

1. **归一化输入**（`normalizeInputAndOptions`）：去 BOM、把 CRLF/CR 统一成 LF（光标和 range 下标随之平移）、`endOfLine: auto` 时猜测原文行尾。
2. **解析**（`parseText`）：按 `parser` 选项选插件解析器，得到 AST。JS 默认 babel（`@babel/parser`），TS 用 `@typescript-eslint/typescript-estree`，CSS 用 PostCSS，Markdown/HTML/YAML/GraphQL 各有自己的解析器。
3. **准备打印**（`prepareToPrint`，`src/main/ast-to-doc.js`）：挂注释（`attachComments`，注释先当成 AST 节点的附属品）、跑 printer 的 `preprocess`（比如 JS 的 massage）。
4. **AST → Doc**（`printAstToDoc`）：`mainPrint` 与插件的 `print` 互相递归，沿 `AstPath`（节点栈）往下走；每个节点的结果进缓存（同一对象只算一次）；`prettier-ignore` 走逃生舱原样输出；嵌入式语言（HTML 里的 CSS、Markdown 代码块里的 JS）由 `printEmbeddedLanguages`（`src/main/multiparser.js`）先递归格式化再拼回去。
5. **Doc → 字符串**（`printDocToString`，`src/document/printer/printer.js`）：栈式遍历 Doc，`group` 遇到 `fits()` 就判定——整组塞得进 `printWidth`（默认 80）就用平铺模式（`line` 变空格），塞不进就换行模式；`hardline` 强制断行，`fill` 是“能塞就塞”的流式布局（用于注释、JSX 文本）。

### 2. Doc 中间表示（`src/document/`）

只有十几种原语：`group` / `indent` / `line` / `softline` / `hardline` / `ifBreak` / `fill` / `align` / `breakParent` / `join` / `label` / `cursor` / `lineSuffix` / `trim`。打印机与语言完全无关——**所有语言共享同一套排版机**，插件只负责“把 AST 翻译成 Doc”。这也是 Prettier 能覆盖 23 种语言、25 个解析器的原因：新语言只需写 parser + printer，不用重写排版逻辑。

### 3. 插件系统

- 内置插件在 `src/plugins/`：babel、estree、typescript、flow、acorn、meriyah、oxc（JS 各路解析器）、postcss、markdown、html、graphql、yaml、angular、glimmer。生产与开发用两套插件表（`src/main/plugins/load-builtin-plugins.js`，按 `NODE_ENV` 切换）。
- 插件形态 = `{ languages, parsers, printers, options }`；`resolveParser` 按名字找解析器，`printer.print(path, options, printPath)` 递归打印。第三方插件只要实现同样接口就能挂进来（`load-plugin.js` 支持 `import`/`require` 两种加载）。
- `src/language-js/printers.js` 的 `estree` 打印机是 JS 的主力：`massageAstNode`、`canAttachComment`、`handleComments`、`willPrintOwnComments`、`embed`（嵌入式语言入口）都在这里挂接。

### 4. 选项与配置

- 29 个选项（`getSupportInfo()` 实测：23 种语言、25 个解析器）。核心选项在 `src/main/core-options.evaluate.js`；`normalize-options.js` 负责默认值、别名、校验（非法值会报错）。
- 配置搜索不用 cosmiconfig，用自研的 `search-closest`（`src/config/prettier-config/config-searcher.js`）：按固定顺序向上找 `.prettierrc*` / `package.json` 里的 `prettier` 键等，支持 `.editorconfig` 映射（`editorconfig-to-prettier`）。
- `format` / `check` / `formatWithCursor` / `resolveConfig` / `resolveConfigFile` / `getFileInfo` / `getSupportInfo` 是公共 API（`src/index.js`）；`__debug` 另有 `parse` / `formatAST` / `formatDoc` / `printToDoc` / `printDocToString`，供测试和插件作者用。

### 5. 光标与范围格式化——两个最容易被低估的设计

- **光标**（`core.js` 的 `getCursorLocation` + diff 逻辑）：格式化前先在 AST 里找到包含光标的最小区域（一个叶节点，或两个节点之间的空隙）；格式化时记录该区域被写到哪里；最后用 `diffArrays` 把原区域和新区域对齐，把光标符号当成一个字符参与 diff，从而算出光标在新文本里的位置。实测：`const x=1` 光标在 `=` 前（offset 7）→ 格式化后光标仍在 `x` 之后（offset 7），即光标附着在前一个 token 上，不是机械地跟随 `=`。
- **范围格式化**（`formatRange`）：只格式化 `[rangeStart, rangeEnd)` 内的语句，先把范围向后扩展到行首以便正确算缩进，单独格式化后再拼回原文，范围外的文本一个字节都不动。编辑器“格式化选区”就靠它。

### 6. CLI（`bin/prettier.cjs` → `src/cli/`）

`--check` / `--write` / `--list-different` / `--stdin-filepath` / `--find-config-path` 等；支持 `.prettierignore`、缓存（`format-results-cache.js`）、按 glob 展开文件（`fast-glob`）。`--version` 直接报包版本。

### 对照

- vs #73 tree-sitter：tree-sitter 是“解析一次、增量复用”的解析器，Prettier 是“解析一次、全文重排”的格式化器——都依赖 AST，但一个保结构、一个产文本。
- vs #81 lodash：lodash 是 308 个纯函数的工具箱，Prettier 是“一个核心管线 + 插件表”的平台；前者的扩展点是函数，后者的扩展点是语言。
- vs #79 express：Express 把重活外包给中间件/依赖，Prettier 把重活外包给各语言解析器（Babel、TS、PostCSS）——本体只守管线和 Doc 打印这两件事。

## 实测结果

### 依赖安装：yarn 三次失败，npm 一次成功（重点记录）

本项目原生是 Yarn Berry 项目（`packageManager: yarn@4.19.0`，`yarn.lock` 为 Berry v10 格式，`.yarnrc.yml` 指定 `yarnPath: .yarn/releases/yarn-4.19.0.cjs`，`nodeLinker: node-modules`）。但 yarn 这条路在本沙箱里走不通：

1. **首位 agent（上一轮派发）**：`yarn install`（带代理环境变量）跑了 117 分钟，以 TLS/socket 层报错收尾；审批卡超时未答。其间 `yarn.lock` 被改写成了 yarn v1 格式——那是 yarn 1.x 干的（它不认识 Berry 锁文件），属于**仓库污染**，不是正常安装行为。
2. **本轮第一次**：先用 `git checkout -- yarn.lock` 把锁文件恢复成 Berry 原格式，再跑自带的 yarn 4.19.0（`node .yarn/releases/yarn-4.19.0.cjs install`）：2 秒即失败，`write EPROTO ... tls_validate_record_header:wrong version number`——直连被沙箱中间件拦截，拿到的是明文响应而非 TLS 握手。
3. **本轮第二次**：补上 `YARN_HTTP_PROXY` / `YARN_HTTPS_PROXY`（取自环境已有的 egress proxy）：跑了 1 分 52 秒，走到 Fetch 步后以 socket 错误失败。
4. **本轮第三次**（缓存续跑、日志留存 `~/tmp-build/yarn-install-3.log`）：1 分 14 秒失败，Fetch 步共 148 次 `ReadError: The server aborted pending request` + 7 次 `RequestError: socket hang up`。结论：**出口代理会批量掐断 yarn 的高并发拉取**，与 yarnpkg.com 是否放行无关——2026-12-12 07:56 已把 yarnpkg.com 点成“始终允许”，但失败模式没变，说明拦住 yarn 的不是审批层，而是拉取层的并发连接被掐。
5. **改走 npm**：`npm install --ignore-scripts --no-audit --no-fund`，1 分钟装好 1,039 个包，0 报错。npm 在本沙箱对 #79 express、#81 lodash 同样成功过。`package-lock.json` 是 npm 生成的，本仓库 `.gitignore` 已忽略它，不脏工作区。

每次 yarn 尝试后都用 `git checkout -- yarn.lock` 恢复锁文件，最终 `git status` 干净，锁文件为 Berry 原格式（`__metadata: version: 10`）。

### 自写验证：46/46 全过（`test_prettier_verify.mjs`，约 5 秒）

覆盖：版本与 `getSupportInfo`（23 语言/29 选项/25 解析器）、JS 基础与长行换行、选项（singleQuote/semi/tabWidth/bracketSpacing/trailingComma/useTabs/quoteProps/endOfLine）、幂等性、TS（interface/泛型）、CSS（含嵌套）、JSON、YAML、Markdown、HTML、HTML 内嵌 CSS、Markdown 内嵌 JS、GraphQL、`formatWithCursor`、`check`、`resolveConfig`（临时 `.prettierrc.json`）、`getFileInfo`、范围格式化、错误（语法错/未知 parser 抛错）、doc builders 直出、`__debug.parse`、CLI（stdin、`--check` 好/坏、`--version`）。

初版 5 处失败全是**我期望写错**，库行为逐条核对是对的：
- `quoteProps: 'as-needed'` 下 `'a-b'` 仍用**双引号**（默认引号风格就是双引号）；
- 短 JSON 对象不换行（`{ "a": 1, "b": [1, 2] }`，塞得进 80 列就不展开）；
- 光标 offset 7 在格式化后仍是 7（附着在前一个 token `x` 上，见上文）；
- `getFileInfo` 对未知后缀返回 `inferredParser: null`（不是 `undefined`）；
- `--check` 通过时不列文件名，只报 `All matched files use Prettier code style!`。

### 上游测试（范围验证，`jest --runInBand`，全部在最终 npm 安装上重跑）

| 范围 | 套件 | 测试 | 结果 |
|---|---|---|---|
| `tests/unit`（全部） | 23 | 187（快照 47） | 全过 |
| `tests/format/js` 8 个目录（arrow-function、binary-expression、assignment-expression、array-exprssion、await-expression、comments、method-chain、object） | 35 | 4,438（快照 399） | 全过 |
| `tests/format/css`、`markdown`、`json`、`yaml`、`typescript/declare`、`typescript/interface` | 211 | 4,532（快照 4,278） | 全过 |
| `tests/integration/__tests__/config-resolution.js`、`help-options.js` | 2 | 94（快照 68） | 全过 |
| **合计** | **271** | **9,251** | **0 失败** |

另有一件小事：unit 套件在最终安装上第一次跑时遇到一次 jest worker 启动崩溃（Node 报错，`requireStack: []`），立即重跑即全过——偶发，未复现，记在这里。

## 诚实缺口

- 全量套件没跑：`jest --listTests` 共 1,619 个测试文件，只跑了上述 271 个套件（范围验证）。`tests/format` 其余语言目录（flow、jsx、vue、html、graphql、handlebars、scss、less 等）和大部分 integration 测试都没跑。
- 生产构建没测：`NODE_ENV=production` 的打包产物（`dist/`）与 `test:production*` 系列没跑；`--experimental-cli`（`@prettier/cli`）只在 integration 列表里看到，没单独跑。
- 浏览器运行时没测（`TEST_RUNTIME=browser` 需装浏览器）；`--check` 的缓存、`.prettierignore` 的边界、插件热加载（第三方插件）没测。
- 性能没测（大文件格式化耗时、内存占用）。

## 补跑清单

1. 依赖安装：**不要再走 yarn**（三次失败见上文；除非出口代理的并发掐断被修好）。直接 `npm install --ignore-scripts`（约 1 分钟，1,039 个包）。装完确认 `node_modules/.bin/jest` 存在；若 `yarn.lock` 被动过，用 `git checkout -- yarn.lock` 恢复（npm 不动它）。
2. 自写验证：`node test_prettier_verify.mjs`，期望 46/46。
3. 上游全量：`node node_modules/.bin/jest --runInBand`（1,619 个文件，内存紧张务必单进程跑；按本次实测速度，全量约需数十分钟）。
4. 生产构建（如需）：`yarn build` 走不通时可试 `npm run build`（仍需确认构建脚本是否依赖 yarn 专属能力）；`NODE_ENV=production` 下跑 `tests/integration/__tests__/bundle.js`。
5. 不要改克隆里的文件（`yarn.lock` 已恢复原状；`package-lock.json` 被 gitignore，不用管）。
