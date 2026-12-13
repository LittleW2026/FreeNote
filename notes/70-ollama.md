# #70 ollama/ollama —— 已完成（2026-12-12 补跑计入，进度 90/100）

- **状态**：分析 2026-12-12 先行（验证被执行风险检查拦住未计入）；同日 统一批准 21 个补跑都跑后补跑完成，**计入完成数**。进度 89/100 → **90/100**，未计入清单 11 → 10 个。
- **版本**：master 快照，commit `41f5fe100f885aee7cf57b4b88292525d1e1739a`（2026-12-10），MIT，Star 189,883。`version.Version` 默认 `"0.0.0"`，由构建时 ldflags 注入（实测 Go-only 构建 `--version` 确为 0.0.0）。Go 1.26.11（`go.mod`），llama.cpp 钉在 `LLAMA_CPP_VERSION` = `b13085`，另有 `MLX_VERSION` / `MLX_C_VERSION`。
- **规模**：1,363 个 Go 文件，约 453,341 行 Go 代码；648 个 `_test.go` 文件。另有 `integration/` 约 40 个测试文件（全要真模型）、`app/` 桌面壳、`docs/`（Mintlify 文档站，含 `openapi.yaml`）。
- **实验记录**：`70-ollama/test_ollama_verify_test.go`（自写，46 项，**已跑通**）+ `go.mod`（replace 指回克隆）；克隆在 `ollama/`（`--depth 1`，git status 干净）。

## 一句话定位

Ollama 是“把大模型当成本地应用来跑”的产品层：`ollama run llama3.1` 一行命令完成拉模型、起服务、进对话。llama.cpp（#68）只解决“怎么算”，Ollama 解决剩下的全部产品问题——模型分发、服务进程管理、显存调度、多协议 API、CLI/TUI、桌面端。它不是推理引擎，它是推理引擎的**操作系统**。

## 理解总结

### 1. 三层分工：CLI → Server → Runner

```
ollama run llama3.1 main.go → cmd.NewCLI (cobra)
 │ HTTP 127.0.0.1:11434
 ▼
server.Server (gin) 路由 + 兼容中间件 + 调度器
 │ LlmRequest → runnerRef
 ▼
llm.LlamaServer / mlxrunner llama-server 子进程 / 原生 MLX runner
```

- **CLI（`cmd/cmd.go`，cobra）**：`serve/run/pull/push/create/show/list/ps/cp/rm/stop`、`signin/login`、`signout/logout`、`runner`、`gpu-discover`，以及 `ollama launch <集成>`（Claude Code / Codex / Copilot CLI / OpenCode / OpenClaw 等）和交互式 TUI（bubbletea + lipgloss，`cmd/interactive.go`、`cmd/tui/`）。
- **Server（`server/routes.go`，3,774 行，gin）**：监听 `127.0.0.1:11434`（`OLLAMA_HOST` 可改），两套 API 共用同一批 Handler：
 - 原生：`/api/generate`、`/api/chat`、`/api/embed`、`/api/embeddings`、`/api/pull`、`/api/push`、`/api/create`、`/api/tags`、`/api/show`、`/api/delete`、`/api/copy`、`/api/ps`、`/api/version`、`/api/blobs/:digest`、`/api/me`、`/api/balance`、`/api/usage`、`/api/experimental/web_search|web_fetch`；
 - OpenAI 兼容：`/v1/chat/completions`、`/v1/completions`、`/v1/embeddings`、`/v1/models`、`/v1/responses`、`/v1/audio/*`；Anthropic 兼容：`/v1/messages`；云端透传：`/v1/systemone`。
 - 兼容层是 `middleware/`（`openai.go`、`anthropic.go`、`thinking.go`、`web_search.go`）做的**请求/响应翻译**，不是另起服务——这就是为什么任何 OpenAI 客户端改个 base_url 就能接 Ollama，也是它生态位最大的来源。
- **Runner（`llm/server.go`，`LlamaServer` 接口）**：`Load/Ping/WaitUntilRunning/Completion/Chat/ApplyChatTemplate/Embedding/Tokenize/Detokenize/Close/MemorySize/VRAMByGPU/Pid/GetPort/HasExited/ContextLength`。GGUF 模型走 **llama-server 子进程**（`NewLlamaServer`，注释写明 "All GGUF models are served via the upstream llama-server subprocess"）；safetensors 模型在 Apple Silicon 上走原生 Go 的 **mlxrunner**（`mlxrunner/runner.go`，自己的 Runner、调度器、KV 缓存、推测解码）。

### 2. 模型分发：把 Docker Registry 那套搬到权重文件上

- **存储（`manifest/`）**：OCI 风格。manifest JSON（schemaVersion 2，Docker media type）= config 层 + 若干 layer；**manifest list**（`application/vnd.ollama.manifest.list.v2+json`）一个名字挂多个子 manifest，按 runner（`mlx` / `ggml` / `llamacpp`）和格式（`gguf` / `safetensors`）选。blob 按 `sha256-<64位hex>` 内容寻址，存在 `~/.ollama/models`（`OLLAMA_MODELS` 可改）。
- **名字文法（`types/model/name.go`）**：`[host/]namespace/model[:tag][@digest]`，默认 host `registry.ollama.ai`、namespace `library`、tag `latest`。`ParseName` 合并默认值，`IsValid` 校验各段字符集与长度。
- **拉取（`server/download.go`）**：`downloadBlob` 分块并行拉（`blobDownloadPart`，可断点续传）、指数退避重试、跨 registry 重定向要过 `downloadDiscoveryRedirect` 的同源检查；`MaxTransferStreams` 默认 4。push 对称。`ollama cp` 只复制 manifest 指针，不复制 blob——和 git 的轻量分支一个思路。
- **为什么这样设计**：权重文件以 GB 计、更新频繁、同一模型多格式并存，Docker 那套“manifest + 内容寻址层 + registry”恰好全对得上；Ollama 基本是照抄了这套，连 media type 前缀都沿用 `application/vnd.docker.distribution`。

### 3. 调度器：整个项目最值得学的部分（`server/sched.go`，1,891 行）

- **结构**：三个 channel（`pendingReqCh` / `finishedReqCh` / `expiredCh`）+ `loaded map[string]*runnerRef` + `loadedMu`。一次只加载一个模型（`activeLoading`），已加载模型的请求可并行。
- **显存感知**：`getGpuFn` + `GetSystemInfo`（`discover/`）拿 GPU 显存与系统内存；默认每 GPU 最多 3 个模型；加载前算 KV 缓存与权重能不能放下，放不下就按 LRU 挑一个卸载（`findRunnerToUnload`）；OOM 加载崩溃时**驱逐全部后重试一次**（`oomRetryAttempted` 防死循环）。
- **keep-alive**：每个 runner 有过期定时器（`OLLAMA_KEEP_ALIVE`，默认 5 分钟），超时进 `expiredCh` 卸载；`OLLAMA_MAX_LOADED_MODELS`、`OLLAMA_MAX_QUEUE`（默认 512）封顶。
- **自动默认值**：`num_ctx` 按显存分档自动选（`numCtxAuto`），`num_batch`、mmap 开关也由调度器按主机内存压力推导（`maybeDisableMmapForHostPressure`）——用户不填也能跑，填了就尊重。
- **对比 #68 llama.cpp**：llama-server 一次只服务一个模型；多模型共存、排队、驱逐、续跑，全部是 Ollama 调度器的活。推理引擎不管资源，产品层管。

### 4. GGUF 读器：纯 Go、惰性流式（`fs/gguf/`）

- `gguf.go`：魔数 `GGUF`（小端）/`FUGG`（大端）定字节序，version ≥ 1；布局是标准 GGUF：`version | tensor_count | kv_count | KV… | tensor 元数据… | 对齐填充 | 张量数据`；字符串是 `uint64 长度 + 字节`；KV 类型码 `uint8=0 … float64=12`，`string=8`、`array=9`。`open()` 里 tensors/keyValues 两个 lazy 只先读各自的 count，条目惰性拉取——分析时曾把这读反成“tensor 元数据在 kv_count 之前”，补跑实测修正。`ReadModel` 还会校验每个张量的 offset+size 落在文件内（`validateTensorData`），截断的模型文件在读元数据阶段就被拒。
- `lazy.go`：`iter.Pull` 惰性拉取，tensor 和 KV 各一个 lazy reader，读到哪算到哪；`maxArraySize` 守门，超大数组直接跳过不分配；`alignment`（默认 32）决定张量数据区偏移。
- `model.go`：`ReadModel` 支持多文件分片（首文件出 KV、张量元数据跨片聚合、重名张量报错）；参数量 = 张量元素数之和，写回 `general.parameter_count`。
- `metadata.go`：`Architecture()` / `ContextLength()` / `FileType()` 等访问器；`KeyValue("x")` 会自动补 `general.architecture + "."` 前缀。
- **为什么自己写**：Ollama 要在加载前就读到架构、上下文长度、张量表来做调度决策（放哪个 GPU、要多少显存），等 llama.cpp 起来再问就晚了；而且 `create/`（从 safetensors 原生建模）也要直接读写 GGUF。

### 5. Modelfile 与模板（`parser/`、`template/`）

- Modelfile 命令：`FROM`（内部叫 `model`）、`PARAMETER`、`SYSTEM`、`TEMPLATE`、`MESSAGE`、`ADAPTER`、`LICENSE`、`DRAFT`（推测解码草稿模型）、`RENDERER`、`PARSER`、`REQUIRES`、`CAPABILITY`；缺 FROM 报错，未知命令报错（`ParserError` 带行号）。
- 模板是 Go `text/template`，变量是 `.System` / `.Prompt` / `.Response`；`template/` 自带 22 套（llama3-instruct、chatml、gemma3-instruct、mistral-instruct……），每套一个 `.gotmpl` + 描述 `.json`。
- 另有 `thinking/`（思考内容解析）、`harmony/`（gpt-oss 的 harmony 格式解析）、`tools/`（工具调用模板），都是“把模型输出的非标准部分切干净”的脏活。

### 6. 生成参数默认值（`api/types.go`，`DefaultOptions`）

temperature 0.8、top_k 40、top_p 0.9、typical_p 1.0、num_keep 4、repeat_last_n 64、repeat_penalty 1.0、seed -1、num_predict -1（无限）、num_batch 512、num_gpu -1（动态决定）、num_ctx 取 `OLLAMA_CONTEXT_LENGTH` 环境值。请求、模型、Modelfile 三层 options 按优先级合并（`modelOptions`）。

### 7. 其他子系统

- **GPU 发现（`discover/`）**：CUDA / ROCm / Metal / Vulkan / Jetson（`JETSON_JETPACK`），`llama_server` 原生探针（`native_probe_*`），`OLLAMA_VULKAN`、`OLLAMA_IGPU_ENABLE`、`OLLAMA_GPU_OVERHEAD`。
- **建模（`create/` + `compatmigrate/`）**：从 safetensors 原生创建 GGUF（量化、prequant、分架构 writer：gemma4/qwen35/deepseek_v41……），并把旧版 GGUF manifest 迁移到新格式。Ollama 正在把“造模型”的能力从 llama.cpp 的 Python 脚本收进自己仓库。
- **云端（`server/cloud_proxy.go`、`server/codex_proxy.go`、`auth/`）**：`ollama signin` 后可用云端推理、余额/用量接口；本地模型不可用时按 `cloudPassthroughMiddleware` 透传到云端。`OLLAMA_NO_CLOUD` 可关。
- **桌面端（`app/`）**：托盘（`wintray`）、webview、自动更新（`updater`）、登录态存储（`store/`）；`cmd/launch/` 是 `ollama launch` 的集成启动器。
- **环境变量（`envconfig/config.go`）**：`OLLAMA_HOST`（默认 `127.0.0.1:11434`）、`OLLAMA_MODELS`、`OLLAMA_KEEP_ALIVE`、`OLLAMA_NUM_PARALLEL`、`OLLAMA_MAX_LOADED_MODELS`、`OLLAMA_MAX_QUEUE`、`OLLAMA_FLASH_ATTENTION`、`OLLAMA_KV_CACHE_TYPE/DIR`、`OLLAMA_DEBUG`、`OLLAMA_SCHED_SPREAD`、`OLLAMA_LLM_LIBRARY`、`OLLAMA_NOHISTORY`。

## 关键发现与对照

- **Ollama 的护城河不是推理，是分发 + 调度 + 兼容**。llama.cpp 换代时 Ollama 只需改 `LLAMA_CPP_VERSION` 这个 pin（`llama/README.md` 有完整升级流程：改 pin → `cmake -S llama/server --preset cpu` 物化源码 → 审 `llama/compat/` 补丁），推理能力跟着上游走；它自己守的是模型仓库、API 兼容和本地运维体验。
- **vs #68 llama.cpp**：引擎 vs 产品壳；llama.cpp 的 `server` 是单模型 demo 级服务，Ollama 的 `server` 是多模型生产级调度。
- **vs #67 rclone**：同是 Go 写的“远程资源本地化”工具，rclone 管文件同步（后端插件 + 传输流水线），Ollama 管模型生命周期（registry + 调度 + 推理）；两者都有“名字解析 → 远端拉取 → 本地缓存”的三段结构。
- **vs #64 git**：manifest + 内容寻址 blob 与 git 的对象库同构；`ollama cp` ≈ 轻量分支，`ollama push/pull` ≈ fetch/push。
- **vs #37 gin**：Ollama 的 HTTP 层就是 gin（`go.mod` 直接依赖 gin v1.12.0），路由注册方式与 #37 学到的 `gin.Engine` 分组完全一致。
- **vs #69 openssl**：registry 拉取与云端登录走 TLS；`auth/` 里对日志中的 token 类环境变量做打码（`filteredEnvLogValue`，含 API/KEY/TOKEN/SECRET 一律 `[redacted]`）。

## 实测结果（2026-12-12 补跑）

- **自写验证 46/46 全过，两次运行一致**（`test_ollama_verify_test.go`，7 组：model.Name 解析 7、Modelfile 解析 8、api.Options 默认值 8、format 字节换算 7、manifest JSON 往返 6、GGUF 最小文件读取 8、envconfig 默认 host 2；全不依赖模型权重、不联网、不起服务器）。首跑 37/39，两失败皆分析推断错误，已改脚本并记录：① `DisplayShortest()` 永远带 tag，`llama3.1` 的最短显示是 `llama3.1:latest`（只省略默认 host/namespace，不省略 tag）；② GGUF 布局推断反了（见上 §4），且迷你文件缺张量数据区被 `validateTensorData` 拒，补对齐填充 + 32 字节数据后通过，architecture/context_length/parameter_count=8 等 8 项全对。
- **上游范围验证全过，0 失败**：纯 Go 包 `api/types/parser/format/envconfig/manifest/fs/template/thinking/harmony/tools` 共 203 个测试函数全过；`server` 包 422 个测试函数全过（7.65 秒；测试起本地回环服务器，未撞 #53 的 `::ffff:127.0.0.1` 映射连接拦截）。跑测试前清代理变量，模块先带代理 `go mod download` 拉齐。
- **Go-only 构建**：`go build .`（GOMAXPROCS=2、-p=2）78 秒产出 60 MB 二进制，`--version` 输出 client version 0.0.0（ldflags 未注入，与分析一致），`--help` 命令面与分析一致。注意此二进制不含 cmake 打包的 llama-server native payload，不能真推理。
- 克隆 `git status` 干净，未改克隆内任何文件。

## 诚实缺口

- 完整构建未跑：cmake 拉 pinned llama.cpp（b13085）源码 + 打 `llama/compat/` 补丁 + 编 native payload，耗时长且要联网拉源码；真推理、拉模型、起 `ollama serve` 连 registry 都没做（沙箱无权重、按规矩不下载）。
- `integration/`（约 40 个文件）的测试一律要真模型 + 真推理，按规矩未跑；GPU 发现、MLX runner、推测解码、语音/视觉路径都没实测。
- 上游全量 `go test ./...`（648 个测试文件）未跑，只跑了上述范围（625 个测试函数）；`cmd/`、`llm/`、`discover/`、`create/`、`middleware/`、`auth/`、`app/` 等包的测试未覆盖。
- `app/` 桌面端只看了目录结构，没细读。

## 补跑记录

原补跑清单已执行完毕：环境变量放 /home、低并行（-p=2）、先带代理拉模块再清代理跑测试、自写验证先行、上游纯 Go 包 → server 包、Go-only 构建冒烟；未下载模型权重、未跑 `integration/`、未起 serve 连 registry。完整 cmake 构建与真推理留作已知缺口，不再补。
