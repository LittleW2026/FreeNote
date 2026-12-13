# #86 nodejs/node — JS 运行时本身

- **版本**：28.0.0-pre（main 分支，commit `0dff7b9b2dcd6dc261d9821448ac7b7f7489bb8c`，2026-12-11）
- **Star**：123,716（队列核实）｜**许可证**：MIT（仓库根 LICENSE；内置依赖各有自己的许可证）
- **状态**：**已完成并计入（2026-12-13 补跑）。进度 97/100 → 98/100。**
- **克隆**：`github-lab/node/`，`--depth 1`，984 MB，57,371 个文件

## 经过

2026-12-12 08:17 派发。克隆一次成功（约 3.5 分钟），HEAD 为 2026-12-11 23:20 UTC 的
`repl: do not depend on user-mutable globalThis`。随后工具结果触发执行风险检查，
按已定先例不再尝试 configure / 构建 / 运行测试，只做只读分析（只读文件查看，
不运行仓库内任何代码、不跑 git 命令、不装依赖）。自写验证 49 项已写好未跑。
按 2026-12-12 改定的规矩留到最后统一补跑。

2026-12-12 19:28 CST 补跑开工（11:09 已统一批准 21 个都跑）。
`./configure && make -j2` 默认配置全量构建，2026-12-13 02:15 CST
完成，墙钟约 6.8 小时（1.5 CPU 配额；服务重启打断 4 次，均增量
续跑；V8 compiler/turboshaft 与 torque 生成 CSA 是大头，单个
cc1plus RSS 曾达 1.5 GB）。二进制 `out/Release/node` 154 MB，
cctest 155 MB。两个构建踩坑：cargo 不在 PATH 时 configure 只警告
就静默禁用 Temporal，补 `~/.cargo/bin` 进 PATH 重配后实测
Temporal 可用；gcc 临时文件默认写 /tmp（512 MB tmpfs，与其他任务
共用）会 ENOSPC，TMPDIR 须指到 /home。自写验证 49/49 全过两次
一致，上游范围验证 16 文件 + cctest 子集 18 项全过（详见下）。

## Node.js 是什么

Node.js 是开源、跨平台的 JavaScript 运行时：把 Chrome 的 V8 引擎搬出浏览器，
配上系统级异步 I/O（libuv），让 JS 能写服务器、命令行工具、构建工具——
npm、Vite、Next.js、prettier 这些队列里已经啃过的项目全都跑在它上面。
它不是一门新语言，也不是一个框架，是 JS 在浏览器之外的“操作系统接口层”：
文件、网络、进程、加密、定时器，全部以 JS API 暴露出来。

为什么这样做：2009 年 Ryan Dahl 的判断是——I/O 密集型服务（聊天、代理、
API 网关）的瓶颈不在 CPU 而在等待，一个线程一个连接的模型浪费在阻塞上；
而 JS 天生单线程 + 回调，配上事件循环正好是“非阻塞 I/O”的天然载体。
V8 本身只懂算数不懂读写文件，Node 的工作就是把操作系统能力接进 V8，
同时保持 JS 单线程的心智模型（I/O 在线程池/内核里并行，结果回主线程回调）。

## 架构：一句话

```
main (src/node_main.cc:96)
 -> node::Start (src/node.cc)
 -> 解析参数 + 创建 V8 Isolate + Environment（每 realm 一个）
 -> NodeMainInstance::Run (src/node_main_instance.cc:89)
 -> 启动快照反序列化（或 --no-node-snapshot 时实跑 bootstrap）
 -> 选 lib/internal/main/* 入口（run_main_module / repl / eval / worker …）
 -> SpinEventLoopInternal -> uv_run(libuv 事件循环)
```

### 三层分工

| 层 | 组成 | 职责 |
|---|---|---|
| JS 层 | `lib/` 440 个 .js 文件，56 个顶层模块 | 公开 API：fs/http/crypto/events/stream/worker_threads…；启动引导 `lib/internal/bootstrap/` |
| C++ 胶水层 | `src/` 223 个 .cc + 256 个 .h | Environment（每个 V8 上下文的状态容器）、`internalBinding` 桥接、AsyncWrap 异步追踪、权限模型 |
| 依赖层 | `deps/` 27 个子目录（vendored，源码在仓内） | V8、libuv、OpenSSL、llhttp、nghttp2/ngtcp2、icu-small、ada、brotli、zlib、zstd、simdjson、undici、npm、corepack、sqlite、uv-wasi… |

### 关键机制（源码核对）

- **事件循环**：主线程只跑一个 `uv_run` 循环（`NodeMainInstance::Run` →
 `SpinEventLoopInternal`）。JS 回调、定时器、I/O 完成事件都在这一个循环里
 分发；文件 I/O、DNS、压缩等阻塞活丢给 libuv 线程池（默认 4 线程），
 完成后再回主线程。这是 Node 单线程模型的全部真相：JS 单线程，I/O 不单线程。
- **启动快照**：默认二进制内置 V8 启动快照，由构建时 `node_mksnapshot`
 （node.gyp 里的 `node_mksnapshot` 目标）生成，捕获 `lib/internal/bootstrap/`
 执行后的堆；启动时反序列化堆而不是重新跑 bootstrap 脚本，省启动时间。
 `--no-node-snapshot` 可关掉，实跑 bootstrap。
- **primordials**：`lib/internal/per_context/primordials.js` 在用户代码之前
 把 JS 内置对象/方法的干净副本存下来，内部模块用这些副本，不受用户
 monkey-patch（比如改 `Array.prototype.map`）影响——这是内置模块
 “防篡改”的根基。
- **internalBinding / BuiltinModule**：C++ 通过 `internalBinding('fs')` 这类
 名字把原生能力挂给 JS；JS 内置模块由 `lib/internal/bootstrap/realm.js`
 建立的 `BuiltinModule` 加载器加载，与用户 `require` 的模块加载器分开。
- **模块系统两套并行**：CJS 加载器 `lib/internal/modules/cjs/loader.js`
 （2,318 行：缓存、循环依赖半成品导出、`.js/.json/.node` 扩展名分发）；
 ESM 加载器 `lib/internal/modules/esm/`（`loader.js` 713 行 +
 `resolve.js` 947 行 + `translators.js` 583 行 + `module_job.js` 603 行，
 分辨、加载、链接、求值四步分离）。`lib/internal/modules/typescript.js`
 负责 `.ts` 类型剥离（Node 22.6+ 的 Amaro/SWC 剥离，`--experimental-strip-types`
 已转正为默认能力）。
- **Worker 线程**：`src/node_worker.cc` + `lib/worker_threads.js`，每个 Worker
 是独立 V8 Isolate + 独立事件循环，`MessagePort` 传消息、`SharedArrayBuffer`
 共享内存——这是 Node 里唯一“真并行跑 JS”的口子。
- **N-API / node-api**：`src/node_api.cc` + `src/api/`，ABI 稳定的 C 插件接口，
 插件按 `NODE_MODULE_VERSION`（本版 155）校验，N-API 版本 1–10，默认 8；
 插件一次编译、多版本 Node 可用。`doc/api/addons.md` 与 `test/addons/` 覆盖。
- **权限模型**：`src/permission/`（`--experimental-permission`），fs/子进程/
 Worker 三类权限，`--allow-fs-read` 等白名单，Deno 式能力管控的 Node 版。
- **SEA 单文件可执行**：`lib/internal/main/` 下有 `mksnapshot.js` 与 SEA
 相关代码（`src/node_sea.h`），可把 JS + 资源注入二进制做单文件分发。
- **Intl**：默认 small-icu（英文内置），`--with-intl=full-icu` 全量；
 构建选项里 `--with-intl`、`--with-icu-source` 等。Temporal 支持在
 BUILDING.md 有单独一节（`--experimental-temporal` 相关构建开关）。
- **测试体系**：`test/parallel/` 5,374 个 + `test/sequential/` 130 个，
 另有 `cctest/`（C++ 单元测试，随构建跑）、`test/addons/`、`test/js-native-api/`、
 `test/node-api/`、`test/known_issues/`、`test/internet/`（真实联网，不在
 沙箱范围）、`test/wpt/`（Web 平台测试）。入口 `tools/test.py`，
 `make test` 全量 = tooltest + 构建 addons/node-api 测试 + JS 测试 + cctest
 + doctool。`test/README.md` 有每目录说明。
- **发布节奏**（README.md）：每年 4 月一个大版本；10 月分支后 Alpha 6 个月，
 次年 4 月转 Current，再 6 个月转 LTS，LTS 30 个月，总计 36 个月到 EOL。
 本快照是 28.0.0-pre（`NODE_VERSION_IS_LTS 0`，非 LTS、无 codename）。
- **构建**：`./configure`（Python 脚本，214 个选项注册：`--with-intl`、
 `--openssl-no-asm`、`--fully-static`、`--enable-lto`、`--enable-pgo-*`、
 `--link-module` 等）生成 `out/config.mk`，`make` 走 GYP/ninja 编译，
 node.gyp 有 36 个 target（`node_base`、`node_mksnapshot`、`cctest`、
 `embedtest`…）。官方 Tier 1：Linux x64/arm64，glibc ≥ 2.34，内核 ≥ 5.14。

### 内置依赖版本（源码核对）

| 依赖 | 版本 | 作用 |
|---|---|---|
| V8 | 15.8.62.93 | JS 引擎（JIT、GC、Wasm） |
| libuv | 1.52.1 | 跨平台异步 I/O、事件循环、线程池 |
| OpenSSL | 4.1.1 | TLS、加密（`deps/openssl/config/archs/linux-x86_64/.../opensslv.h`） |
| llhttp | 9.x | HTTP 解析器（`LLHTTP_VERSION_MAJOR 9`） |
| npm | 12.2.3 | 随包管理器（`deps/npm/package.json`） |
| undici | 8.14.1 | `fetch` / WebSocket 等 Web 标准的实现 |
| ada | 源码在仓 | WHATWG URL 解析器 |
| nghttp2 / ngtcp2 | 源码在仓 | HTTP/2、QUIC（`node:quic`） |
| icu-small | 源码在仓 | Intl 数据（默认英文） |
| brotli / zlib / zstd | 源码在仓 | 压缩 |
| simdjson | 源码在仓 | JSON 高速解析 |
| sqlite | 源码在仓 | `node:sqlite` 内置数据库 |
| corepack | 源码在仓 | 包管理器版本管理（yarn/pnpm） |

### 为什么 Node 赢了

- **一个模型打通前后端**：同一门语言、同一包生态（npm 是当时最大的
 软件注册表），前端工程师能直接写后端；回调/promise/async-await 的
 异步心智与事件循环是同一套。
- **薄运行时 + 厚生态**：核心只给“够用的系统接口”，上层全是用户态
 库（Express、Koa、Fastify…），演进不被运行时版本绑死。
- **V8 红利**：搭 Chrome 优化的便车，JS 性能从“玩具语言”追到可用；
 快照、code cache、TurboFan 分层编译都是白拿的。
- **代价**：回调地狱（已由 Promise/async 化解大半）、单线程 CPU 瓶颈
 （Worker/子进程是补丁不是根治）、`node_modules` 黑洞与供应链风险、
 CJS/ESM 双轨十年未彻底收敛、API 表面巨大导致长期维护负担。

## 自写验证（实测 49/49 全过，两次一致）

`86-node/test_node_verify.mjs`，49 项断言，跑法（先清代理变量）：

```sh
./out/Release/node test_node_verify.mjs
```

覆盖：版本与版本表（v28.0.0-pre、V8 15.8、libuv 1.52、OpenSSL 4.1、
NODE_MODULE_VERSION 155、napi 10）、JSON/Buffer/TextEncoder/
structuredClone/path/os/URL/util/vm/perf_hooks/Promise、sha256 与 md5
已知答案、hmac/randomBytes、EventEmitter on+once 顺序、stream pipeline
大写变换、microtask 先于定时器、AbortController、AsyncLocalStorage
跨 await、fs 同步+promises 读写删、zlib 往返、Worker `eval` 算 6*7、
子进程调自身二进制、`createRequire` 与动态 import 互操作、HTTP
POST 回显（127.0.0.1 回环 + fetch）、net 回环 echo。只用回环地址，
不访问外网。`node --check` 语法通过。实测修正分析期两处期望：
`process.versions` 里没有 npm 字段（npm 12.2.3 只在 deps 里，
改验 `versions.napi === '10'`）；`zlib.deflateSync` 产出的是
zlib 格式、喂 `gunzipSync` 报 `Z_DATA_ERROR: incorrect header
check`，须 gzip/gunzip 或 deflate/inflate 配对。版本表实测：
v8 `15.8.62.93-node.4`、uv 1.52.1、openssl 4.1.1、modules 155、
undici 8.14.1、sqlite 3.54.1、llhttp 9.5.0、icu 79.1；
nghttp3/ngtcp2 版本是空字符串。另测：启动快照 60 ms 对
`--no-node-snapshot` 116 ms（`node -e` 空跑）；`node:sqlite`
内存库建表/插入/查询通；Temporal 对象存在。

上游范围验证：`python3 tools/test.py --mode=release -j2` 共
16 个文件全过（test-buffer-alloc、test-buffer-concat、
test-events-once、test-fs-read-file-sync、test-http-server、
test-crypto-hash、test-stream-pipeline、test-timers、
test-async-local-storage-contexts、test-worker-cleanexit-with-js、
sequential/test-worker-prof、test-url-format-whatwg、
test-url-domain-ascii-unicode、test-zlib-brotli-from-string、
test-fs-write-file-sync、test-process-env）；cctest 子集
`--gtest_filter='*Path*:*Util*:*Sockaddr*'` 18 项全过。
注意：补跑清单里写的 test-buffer.js / test-events.js /
test-worker-basic.js 三个文件名不存在，而 test.py 对不存在的
名字静默忽略、不报错——范围验证必须先核对文件名真实存在，
否则会误报全过。

## 诚实缺口

- 上游只跑了范围验证（16/5,504 个 JS 测试文件 + cctest 子集），
 全量 `make test` 没跑；`test/internet/` 依赖真实外网未跑。
- 没测 N-API 插件编译加载、权限模型、SEA、inspector、
 `--watch`、测试运行器 `node --test`；Worker 只验了 eval
 往返，未测 SharedArrayBuffer 真并行负载。
- 构建是默认配置（small-icu）；full-icu、LTO/PGO、静态链接
 等变体未测。版本号细节未与官方发布记录交叉核对。

## 补跑清单（已执行完毕，2026-12-13）

1. 环境：`$HOME` 剩余 136 GB（`df $HOME`，别看 `/home` 的
 overlay 7.5 GB 那是根挂载）；内存约 1.3 GB 可用；工具链就绪
 （Python 3.12.3、GCC 13.3、Make 4.3、4 核）。
2. 克隆已在 `github-lab/node/`（HEAD `0dff7b9b`，984 MB，
 `git status` 应为干净；注意沙箱 git 包装器会禁用 hooks，不影响构建）。
3. 构建（构建目录放仓内 `out/` 即可，/tmp 只有 512 MB 别用）：
 ```sh
 cd github-lab/node
 ./configure
 make -j2
 ```
 不要用 `-j4`：内存约 1.3 GB，V8 编译单文件就吃几百 MB，-j4 必 OOM。
 全量构建预计 1–3 小时（V8 是大头）；太慢可先裁剪
 `./configure --without-inspector --without-node-snapshot` 之类，
 但先按默认来，裁剪要记下来。
4. 自写验证：`./out/Release/node 86-node/test_node_verify.mjs`
 （脚本在 `github-lab/86-node/`，先 `node --check` 过语法；
 期望 49/49；HTTP/net 只用 127.0.0.1 回环——注意沙箱拦截
 `::ffff:127.0.0.1` 映射地址，脚本里已写死 127.0.0.1 不要改）。
5. 上游范围验证（不要全量 `make test`，5,374 + 130 太多）：
 ```sh
 python3 tools/test.py --mode=release parallel/test-buffer.js parallel/test-events.js \
 parallel/test-fs-read-file-sync.js parallel/test-http-server.js \
 parallel/test-worker-basic.js sequential/test-worker-prof.js
 ```
 或按目录抽：`tools/test.py --mode=release async-hooks crypto es-module`。
 `test/internet/` 不要跑（真实联网，沙箱不通）；失败先分环境原因
 （UDP 禁令、root 权限位、代理）与真实失败。
6. 记账：跑通后把本文件状态改成已完成，PROGRESS.md 顶行 71 → 72/100
 （改前重读顶行再加 1），lab README #86 行更新，运行日志追加。
7. 若补跑时又被拦：按先例继续只做分析，不要硬闯；等统一批准后补跑。
