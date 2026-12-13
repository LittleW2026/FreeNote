# #98 bytecodealliance/wasmtime（Rust 的 WebAssembly 运行时）

- 版本：53.0.0-dev，master commit `50ae669864713e650ddbb64466907d3cfe6ce435`（2026-12-11）
- 协议：Apache-2.0 WITH LLVM-exception；队列记录 Star 18,968
- 结论：**完成，计入。进度 77/100 → 78/100。**

## 它是什么、为什么存在

Wasmtime 是 Bytecode Alliance 的独立 WebAssembly 运行时：既是能直接跑 `.wasm`/组件的 CLI，也是可嵌入宿主程序的 Rust/C API。Wasm 的价值不在“又一种字节码”，而在把不可信代码关进一个能力受限的沙箱：客人代码没有系统调用、没有任意指针、控制流只能跳到类型检查过的目标，所有 I/O 都必须由宿主以 import 形式显式授予。Wasmtime 要解决的是“在浏览器之外，以接近原生速度、安全地运行这种沙箱代码”——插件系统、边缘计算、嵌入式脚本、不可信扩展都属于这个场景。

和前面几个项目对照：它像 Lua（#17）的可嵌入运行时，但客人是预编译的强类型字节码而非脚本；像 TinyCC（#74）一样把代码变成机器码在进程内执行，但多了完整的验证与隔离；Cranelift 则可与 LLVM 类比，是专为 Wasm/JIT 场景优化的单遍式代码生成器，编译速度优先于极致优化。

## 工程结构

仓库是大型 Cargo workspace（`crates/wasmtime/src` + `crates/environ/src` + `crates/cranelift/src` + `cranelift/codegen/src` 合计约 34 万行 Rust）：

- `crates/wasmtime`：唯一面向用户的近乎全 safe 的 API。核心四件套是 `Config`（5,475 行，策略总开关）→ `Engine`（全局编译上下文，Arc 共享、内部加锁、类型驻留）→ `Module`（已编译产物，可序列化/预编译）→ `Store<T>`（实例与宿主状态的隔离单元，`&mut` 独占、对象不跨 Store）+ `Linker`（按名字喂 import）。这个分工把“贵且可共享的编译”与“便宜且隔离的实例化”彻底分开：编译一次、实例化多次，池化分配器（pooling allocator）进一步把实例化压到近乎查表。
- `crates/environ`：与后端无关的中间层。wasmparser 边解析边验证，先产出 `wasmtime_environ::Module`（类型与结构描述，不含机器码），再逐函数并行编译；`VMOffsets` 决定每个模块专属的 `VMContext` 布局——JIT 代码与运行时之间靠这个动态布局的裸指针结构传状态（globals、memory/table 指针、栈限、import 跳表），这是性能与 unsafe 风险最集中的地方。
- `crates/cranelift` + `cranelift/`：默认编译后端。Wasm 函数经 cranelift-frontend 翻成 Cranelift IR，再由 codegen（ISLE 指令选择、regalloc2 寄存器分配）出原生码；函数是编译孤岛、无跨函数分析，换来并行编译与可预测的编译时间。另有 Winch（基线编译器，快编慢跑）和 Pulley（字节码解释器，无原生后端平台的兜底）两种策略，由 `Config::strategy` 选择。
- `crates/wasi*`：WASI 是“能力”而非系统调用表——文件系统、时钟、随机、HTTP 等都以组件模型接口（WIT）授予，宿主不给就不存在。预览1 适配器把旧 wasi_snapshot_preview1 模块桥到组件模型。
- 运行时安全机制分层：线性内存 2GB guard region 让越界访问直接撞页、显式边界检查兜底；trap（除零、unreachable、栈溢出）经信号处理/显式检查转成 Rust `Error` 而非崩溃宿主；fuel（指令计数）与 epoch（外部时钟打断）两种计量方式防死循环；`StoreLimits`/`ResourceLimiter` 限内存、表、实例数；实例内存复用前清零防信息泄漏。`Module::serialize`/`Engine::precompile_module` 把 AOT 产物落盘，启动时 `deserialize` 跳过编译——注意 deserialize 是 unsafe，因为它信任字节来自可信编译产物。

## 业务逻辑与设计取舍

1. **安全边界就是产品**：API 刻意做成 safe Rust，让宿主写错也破坏不了沙箱；unsafe 被收拢到 VMContext/InstanceHandle 一层。代价是内部 crate 的 API 不稳定、只承诺 `wasmtime` crate 本身。
2. **编译/实例化分离 + 预编译**：服务端场景冷启动敏感，于是 Module 可序列化、Engine 可跨线程共享、实例可池化；CLI 还有编译缓存。代价是产物与引擎配置/架构绑定，deserialize 必须当可信输入。
3. **多后端策略而非一种编译器**：Cranelift（均衡）、Winch（编译快）、Pulley（可移植解释）按场景选；feature flag 大量裁剪（默认全开，嵌入方可关到只剩 runtime+预编译模块），二进制体积与功能可调。
4. **计量是宿主策略**：fuel 确定性强但有开销，epoch 便宜但粒度粗；资源限额通过回调让宿主决定，而不是运行时写死。实测两者都能把死循环变成可恢复的 trap。
5. **组件模型是下一代接口**：核心模块的 import/export 只有标量与内存，组件模型 + WIT 把接口提升到字符串、列表、资源句柄等结构化类型，WASI 0.2/0.3 建在其上；代价是复杂度陡增，相关 feature 仍在快速演进。

## 实测结果（全部本地）

自写验证 `98-wasmtime/verify/`（path 依赖 `crates/wasmtime`，`default-features=false` + `cranelift/wat/runtime/std`，CARGO_TARGET_DIR 与 TMPDIR 均放 /home，`CARGO_BUILD_JOBS=2`，首次构建约 2 分 9 秒）：**38 项全过，两次运行输出一致、退出码均为 0**。覆盖：

- WAT 编译与 import/export 类型内省（11 个导出）；
- 宿主 import 经 Linker 注入、修改 Store 宿主状态（bias 与调用计数）；
- i32 回绕、递归 fib(20)=6765、global 自增、线性内存 store/load 与宿主侧读写（小端）；
- trap：除零、unreachable 均转成 Err 且 Store 之后仍可正常调用；
- 验证拒绝：类型错误模块、垃圾字节、未知导出、typed func 签名不匹配；
- 实例隔离：第二个实例的 global 从初值重新开始；
- `Module::serialize`→`deserialize` 与 `Engine::precompile_module`→`deserialize` 两条 AOT 路径产物均可实例化运行；
- fuel：正常调用扣减 fuel、死循环 fuel 耗尽 trap、补充 fuel 后恢复；
- `StoreLimits` 限内存 2 页：第 3 页 grow 返回 -1 且页数不变；
- epoch：推进 epoch 后死循环被 deadline trap。

上游范围验证（同环境，低并行）：

- `cargo test -p wasmtime --lib`：**217 passed、0 failed**（约 3 分 50 秒，含默认 feature 构建）；
- `cargo test -p wasmtime-environ --lib`：**44 passed、0 failed**；
- `cargo test -p pulley-interpreter --lib`：**5 passed、0 failed**。

## 诚实缺口

- 没跑上游全量：spec testsuite、wast、WASI testsuite、component-model 与 CLI 集成测试均未跑（范围验证只覆盖三个 crate 的 lib 单元测试）。
- 自写验证只用了核心模块：组件模型/WIT、WASI 宿主接口、async、GC/externref、threads/shared memory、Winch/Pulley 策略、pooling allocator、缓存与 CLI 均未实测，只读了代码与文档。
- 没做性能测量（编译吞吐、实例化延迟、与原生代码的差距），guard region/信号 trap 的底层路径只经行为侧验证。
- 自写验证程序有一个 `static mut` 计数器的编译警告（仅测试代码，不影响结论）。
