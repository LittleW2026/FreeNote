# #81 lodash/lodash —— 已完成（2026-12-12）

- **状态**：✅ **已完成**。自写验证 72/72 全过，上游 `npm test` 全过：test:main 6,831 通过、0 失败，test:fp 327 通过、0 失败。
- **版本**：4.18.1（package.json），master，commit `2b5e6f73`（2026-12-11 快照）；MIT；Star 61,290。
- **实验记录**：`81-lodash/test_lodash_verify.js`（自写，72 项）；克隆在 `lodash/`（`--depth 1`，commit `2b5e6f73`，`git status` 干净——npm install 改过 package-lock.json，已 `git checkout` 恢复）；依赖装在克隆内 `node_modules/`（604 个包，180 MB）。
- **构建**：`npm install` 36 秒装完 604 个包；`npm test` 自带 pretest 构建（build:main 复制 lodash.js 到 dist/ 再 uglify 压缩，build:fp 用 webpack 1 打包 fp），全程约 16 秒，0 报错。

## 理解总结

### 一句话

lodash 是 JS 的“防御性工具带”：在语言本身到处是坑（`NaN !== NaN`、`0 === -0`、数组/对象没有深拷贝、没有稳定排序保证、`this` 乱飘、没有节流防抖）的年代，用一套 308 个函数把“写对 JS”这件事收敛成可复用的小操作；它的意义不在算法，而在**把 JS 的语义坑一次性填平**，让业务代码只写意图。

### 架构：一个 17,259 行的单文件 + 两层分工

- **源码就是 `lodash.js` 一个文件**（17,259 行），不是多模块拼起来的。`lib/main/build-dist.js` 的构建只是“复制到 dist/ + uglify 压缩”，`lib/main/build-modules.js` 负责从这个单文件里切出按函数拆分的模块（`lodash/map.js` 这种 npm 按需引用形态）。也就是说单文件是唯一的事实来源，模块化是构建产物，不是源码组织方式。
- **两层函数**：下层是 95 个 `baseXxx`（`baseClone`、`baseDifference`、`baseFlatten`、`baseIsEqual`…），只做一件事、不处理参数归一化；上层是 308 个公开函数，负责把各种调用形态（iteratee 简写、路径字符串、边界值）归一化后调下层。`createXxx`（24 个）是另一类下层：`createHybrid` 一个函数统一实现 curry/partial/bind/rearg/ary/flip/overArgs（位掩码开关），`createFlow` 实现 flow/flowRight，`createCompounder` 实现 camelCase/kebabCase/snakeCase/startCase 四种大小写转换。
- **内部缓存四件套**：`Hash`（字符串键）、`ListCache`（小数组线性查）、`MapCache`（大集合切到原生 Map）、`SetCache`（去重）、`Stack`（深拷贝/深比较的循环引用栈）。`_.memoize` 默认缓存是内部 `MapCache`，不是原生 `Map`（自写测试初版断言 `instanceof Map` 失败，核对后修正）。

### 核心机制

- **iteratee 简写（`baseIteratee`）**：`_.map(users, 'user')` 是 `_.property('user')`，`_.filter(users, {age: 36})` 是 `_.matches(...)`，`_.map(users, ['active', false])` 是 `_.matchesProperty(...)`。简写只决定“谓词是什么”，不改变 map/filter 本身的语义——`_.map(users, {age: 36})` 返回的是布尔数组 `[true, false]`，不是过滤结果（自写初版在这里写错期望，库行为是对的）。
- **惰性求值（`LazyWrapper` + `lazyValue`）**：`_([...]).map().filter().take(2)` 不会每步都跑完整数组，而是把操作攒成一条链，一次遍历、边算边停。实测：8 个元素上 map+filter+take(2) 只调用了 **8 次**（全量要 16 次），map+take(3) 只调用 3 次。融合只发生在链式调用里，直接调 `_.map` 仍是立即求值。
- **深比较/深拷贝的语义**：`_.isEqual` 是 SameValueZero 语义——`NaN` 等于 `NaN`、`0` 等于 `-0`（都实测确认）；`_.cloneDeep` 用 `Stack` 记已克隆对象，循环引用指向克隆自身（`clone.self === clone`），Symbol 键也保留。`_.merge` 的数组按下标合并（`{a:[1,2]}` + `{a:[3]}` → `{a:[3,2]}`），不是拼接——这是“合并配置对象”场景的正确语义。
- **`runInContext`**：整个库包在一个 `runInContext(context)` 里，允许注入一套假的全局对象（比如把 `setTimeout` 换成 `setImmediate`）造出独立的 lodash 实例；`_.runInContext()` 是 fp 转换和沙箱隔离的入口。
- **fp 变体（`fp/_baseConvert.js` + `fp/_mapping.js`）**：同一套函数换一套调用约定——自动柯里化、数据放最后一个参数、参数个数封顶（cap）、不可变。`fp.map(f)(arr)`、`fp.add(1)(2)`、`fp.get('a')(obj)` 都是这个路数；`fp.map` 的 iteratee 只收到 1 个参数（索引被封顶，实测 `[x, undefined]`）。注意入口是 `fp/_baseConvert.js`（上游 test-fp.js 同款用法），不是 `require('lodash/fp')`——仓库里没有 `fp.js` 这个文件；`dist/lodash.fp.js` 在 Node 里 require 得到的是转换器函数本身（webpack 入口 `_convertBrowser.js` 导出 baseConvert），不是可直接用的 fp 对象。
- **`startCase` 的坑**：只对每个词做 `upperFirst`，不降全大写词——`_.startCase('--FOO-BAR--')` 是 `'FOO BAR'`（文档例证 `__FOO_BAR__` → `'FOO BAR'`），不是直觉的 `'Foo Bar'`。自写初版按直觉写错，核对文档后修正。

### 为什么它能活这么久

JS 标准库后来补了不少（`Array.prototype.at`、`Object.groupBy`、`structuredClone`），但 lodash 的价值不在“有没有”，而在“语义稳”：行为跨 20 年不变、边界值（空值、-0、NaN、循环引用、稀疏数组）全部有定义且有 6,831 个测试钉死。对照 #79 express（JS 生态的另一面：小核心 + 约定）和 #80 axios（同是 JS 库，但 axios 的核心是适配器 + 拦截器链，lodash 的核心是纯函数 + 语义表）。

## 实测结果

### 自写验证：72 项，0 失败（`test_lodash_verify.js`，约 1 秒）

覆盖：Array（chunk/compact/difference/flatten/uniq/zip/pull/remove/findIndex/fill/reverse）、Collection（三种 iteratee 简写、groupBy/countBy/keyBy/partition、稳定 sortBy、shuffle/sample、forEach 提前退出）、Object（get/set 路径、pick/omit、merge 数组按下标、defaultsDeep、cloneDeep 循环引用、isEqual SameValueZero、result/unset/update/transform、isMatch/conforms）、Function（curry+占位符、partial、memoize、once/after/before、ary 治 parseInt 陷阱、bind/flip/spread/rearg、flow/flowRight、negate/over）、String（四种大小写转换、trim/pad/truncate、escape、words、template 三种定界符）、Math（clamp/inRange、sum/mean/maxBy、round 精度、range、random 界内）、Lang（类型判断全套、castArray/toArray/toNumber/toFinite/toInteger、stub/identity/constant）、Util（times/uniqueId、attempt/defaultTo/toPath、property/matches、cond）、Chain（显式链、惰性融合计数、reverse/commit/plant、链式对象方法）、fp（柯里化/数据在后/参数封顶、与主模块不互相污染）、异步（debounce trailing/leading/cancel/flush、throttle 首+尾共 2 次）。

### 上游测试：7,158 项，0 失败（`npm test`，含 pretest 构建，约 16 秒）

- `test:main`（`node test/test`，QUnit）：**PASS 6831，FAIL 0，TOTAL 6831**，约 10.8 秒。
- `test:fp`（`node test/test-fp`）：**PASS 327，FAIL 0，TOTAL 327**，约 0.16 秒。
- 构建产物：`dist/lodash.js` 545,953 字节，`dist/lodash.min.js` 73,302 字节；另有 `dist/lodash.core.js`（精简版）与 `dist/lodash.fp.js`。

### 调试发现（5 处失败全是自写期望写错，库行为逐条核对是对的）

1. `_.map(users, {age: 36})` 返回布尔数组，不是过滤结果——map 只收集谓词返回值；过滤要用 `_.filter`。
2. `_.memoize` 的缓存是内部 `MapCache`，不是原生 `Map`。
3. `_.startCase('--FOO-BAR--')` 是 `'FOO BAR'`，不降全大写词。
4. fp 入口是 `fp/_baseConvert.js`，不是 `require('lodash/fp')`（仓库无此文件）。
5. `dist/lodash.fp.js` require 后是转换器函数，没有 `.map`。

## 诚实缺口

- 没跑 `npm run validate` 里的 jscs 风格检查和 `test:doc`（markdown-doctest）；没测浏览器端（test/index.html、playwright-runner.spec.js、sauce-tunnel 远程浏览器矩阵都没跑）。
- 没跑 `perf/` 里的 benchmark，没做性能对照。
- 没测按需构建产物（`build-modules` 切出来的单函数模块、`lodash-cli`），只验证了主入口。
- fp 只测了 map/add/get/getOr/filter/compose 等核心方法，285 条映射没逐条过。
- debounce/throttle 只测了基本时序（leading/trailing/cancel/flush、250ms 内 2 次），没测 maxWait、边界竞态。
- 依赖 604 个包、180 MB 全是 2019 年前后的旧版（webpack 1、uglify-js 2.7.5、request 2.88 等），只装了没审计——装包本身没报错，但这套依赖树年久失修是事实。

## 补跑清单

无。本次验证全部通过，无需补跑。如以后想补：`npm run validate`（风格 + 全部测试）、浏览器端测试、benchmark 对照、单函数模块的按需引用验证。
