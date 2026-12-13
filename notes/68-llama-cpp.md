# #68 ggml-org/llama.cpp —— 已完成（2026-12-12 补跑计入）

- **项目**：ggml-org/llama.cpp，C++ 大模型本地推理，MIT，Star 138,674（队列核实值）
- **版本**：1.1.1-dev（`CMakeLists.txt` 的 `LLAMA_VERSION_MAJOR/MINOR/PATCH`），master，commit `c47b51df1921e6ae554492f97b79733f7207250a`（2026-12-12 克隆，`--depth 1`）
- **状态**：分析 + 补跑实测均完成，**已计入完成数**。进度 **93/100 → 94/100**，未计入清单 7 → 6 个。
- **经过**：初版只做分析（拉取内容没通过执行风险检查，按先例未构建未跑测试）；2026-12-12 11:09 统一批准 21 个补跑都跑后，按轻到重顺序补跑本项目（重量档第一个）。实测结果见下。
- **注意**：原地址 ggerganov/llama.cpp 已迁到 ggml-org/llama.cpp，以新地址为准；ggml 本身也已拆成独立组织 ggml-org/ggml，但本仓库仍内含一份 ggml（`ggml/` 目录），不是外部依赖。

## 理解总结

### 一句话定位

llama.cpp 是“让大模型在普通电脑上本地跑起来”的 C/C++ 推理引擎：不要 Python、不要 GPU 也能跑，核心本事是把模型权重压成小文件（GGUF + 量化）再用手写 SIMD/多后端算子把它算出来。Ollama（#70 待做）等一众本地推理工具都构建在它之上。

### 三层结构

```
应用层 tools/cli（llama-cli） tools/server（OpenAI 兼容 HTTP 服务）
 tools/quantize perplexity llama-bench imatrix gguf-split export-lora
 examples/simple simple-chat speculative parallel embedding ...
 common/（arg 解析、采样、chat 模板、Jinja、JSON Schema->GBNF、ngram 缓存、speculative）
模型层 src/llama-*.cpp：模型加载、上下文、采样器、词表、KV 缓存、图构建
 src/models/：194 个架构实现文件（llama/qwen3/deepseek2/...）
 src/llama-arch.cpp：架构注册表（按 GGUF 元数据 general.architecture 分发）
引擎层 ggml/：张量、计算图、量化、后端抽象、内存分配
 ggml/src/ggml-cpu/：CPU 内核（SIMD、AMX、KleidiAI、llamafile、tiled GEMM）
 ggml/src/ggml-{cuda,metal,vulkan,sycl,hip,musa,cann,opencl,openvino,...}
```

### 核心货币一：ggml 张量与计算图

- `ggml_tensor`（`ggml/include/ggml.h`，2,914 行）：`ne[4]` 形状 + `nb[4]` 步长 + `op` 算子 + `data` 指针。**矩阵是列主序**：元素 `(i,j)` 在 `data[j*ne0+i]`。补跑实测钉死 `ggml_mul_mat` 语义：沿两操作数的 `ne0` 收缩，`result[i] = sum_k A[k+i*ne0]*v[k]`，即权重按转置存放——`[[1,2],[3,4]]` 列主序存为 `[1,3,2,4]`，乘 `[5,6]` 得 `[23,34]`，不是普通矩阵乘向量的 `[17,39]`。
- `ggml_context` 是竞技场分配器：`ggml_init({mem_size, mem_buffer, no_alloc})` 一次划一块内存，之后所有张量只在里面 bump 分配，不单独 malloc——这就是它能在内存紧张的机器上跑的底气之一。
- 计算是**惰性建图**：`ggml_add/mul/mul_mat/rms_norm/...` 只产生节点，`ggml_build_forward_expand` 排拓扑序，`ggml_backend_graph_compute` 才真正执行。`ggml_op` 枚举有 100+ 个算子（ADD、MUL_MAT、RMS_NORM、ROPE、FLASH_ATTN、IM2COL……）。
- `ggml_backend` 抽象（`ggml/include/ggml-backend.h`）：buffer 类型、设备、图计划（plan）、异步计算；`ggml_backend_sched`（调度器）可以把一张图按节点切分到多个后端（GPU + CPU 混合执行），`ggml_backend_sched_set_tensor_backend` 指定某节点走哪个设备。`llama_model_params.n_gpu_layers` 就是“多少层放显存”的开关，`-1` 表示全放。
- `ggml-alloc` 是图内张量的分配器：按图的生命周期复用显存/内存，避免每步都分配。

### 核心货币二：GGUF 文件格式

- `gguf.h`：`GGUF_MAGIC "GGUF"` + `GGUF_VERSION 3` + 对齐（默认 32 字节）+ KV 元数据区 + 张量信息区 + 张量数据区。`gguf_init_from_file` 可只读元数据（`no_alloc=true`），不加载权重——这就是 `vocab_only` 模式的底子。
- 元数据是类型化 KV：`general.architecture`（如 `"llama"`）决定走哪个架构实现；`general.name`、`llama.attention.head_count`、`llama.context_length` 等上千个键。张量信息含名字、形状、量化类型、偏移。
- 配套工具：`convert_hf_to_gguf.py` 把 Hugging Face 权重转 GGUF；`gguf-py/` 是 Python 库；`tools/gguf-split` 切分/合并大文件。
- 仓库自带 `models/ggml-vocab-*.gguf`（仅词表、无权重，llama-bpe 那个 7.5 MB），就是给分词器测试用的——补跑不需要下载权重就能跑通一部分测试。

### 核心货币三：量化体系

- `ggml_type` 共 44 种（`GGML_TYPE_COUNT == 44`）。三代：
 - **早期定点**：Q4_0（32 个元素 18 字节：16 字节量化值 + 2 字节 scale）、Q8_0（32 元素 34 字节）；
 - **K-quant**：Q2_K/Q3_K/Q4_K/Q5_K/Q6_K/Q8_K，256 元素一块，scale/min 分层存，精度/体积比更好，是现在 GGUF 模型的主流量化（如 Q4_K_M）；
 - **IQ 系列**：IQ1_S/IQ2_XXS/IQ2_XS/IQ3_XXS/IQ4_NL/IQ4_XS 等，极端压缩；另有 MXFP4、NVFP4、TQ1_0/TQ2_0、F8_E4M3 等新类型。
- 量化不是“压完就完”：`ggml-quants.c`（5,772 行）里每种类型都有自己的解包 + 点积核，CPU 上跑的是反量化后算还是直接在量化域算，取决于算子和后端。`llama_model_quantize_params` 控制量化目标类型；`tools/quantize` 是命令行入口；`test-quantize-*.cpp` 是上游的量化正确性/性能测试。
- 为什么量化是本项目的命脉：一个 8B 模型 FP16 要 16 GB，Q4_K_M 只要约 4.9 GB，普通笔记本内存就能装下——“本地跑大模型”这个产品承诺，量化占一半功劳，另一半是 ggml 的 CPU 算子。

### 模型层：一次推理走什么流程

以 `examples/simple/simple.cpp`（最简示例）为准，主流程是：

1. `llama_backend_init()`（全局一次）；
2. `llama_model_load_from_file(path, llama_model_default_params())`：读 GGUF 元数据 → 按 `general.architecture` 找架构实现 → mmap 读权重 → 按 `n_gpu_layers` 把层分到后端；
3. `llama_init_from_model(model, llama_context_default_params())`：建上下文，`n_ctx`（默认 512，补跑实测；分析时写的 4096 不对）决定 KV 缓存大小，`n_batch`/`n_ubatch`（默认 2048/512）决定一次能喂多少 token，`n_threads`/`n_threads_batch` 分生成/批处理两档线程数；
4. 分词：`llama_tokenize(vocab, prompt)`（BPE/SPM/Unigram 三种分词器，`src/llama-vocab.cpp`）；
5. 循环：`llama_batch_ext` 装一批 token → `llama_decode()`（新 API；旧 `llama_batch` + `llama_decode` 已标记 DEPRECATED）→ 最后一位置取 logits → 采样器链采样下一个 token → 追加进 batch 再解码。

- **KV 缓存**（`src/llama-kv-cache*.cpp` + `src/llama-memory*.cpp`）：不止一种实现——dsa（dense self-attention）、dsv4、iswa（交错滑动窗口）、msa、hybrid（混合）、recurrent（RWKV/Mamba 这类循环架构）。`llama_memory_i` 是抽象接口，`apply()` 是唯一能改状态的方法。上下文位移（context shift）时旧 KV 被滑动丢弃，这是长对话不爆内存的关键。
- **采样器链**（`src/llama-sampler.cpp`，`llama.h` 约 1,500–1,700 行）：链式组合，顺序即语义——典型链 `top_k(40) -> top_p(0.9) -> temp(0.8) -> dist(seed)`；另有 min_p、typical、xtc、top_n_sigma、mirostat/mirostat_v2、grammar（GBNF 约束生成）、penalties（重复惩罚）、dry、logit_bias、infill。`llama_sampler_chain_default_params()` 给默认链参数；链拥有子采样器，`llama_sampler_free(chain)` 一起释放。
- **架构分发**：`src/models/` 194 个文件，每个架构一个（llama、qwen3、deepseek2、qwen2vl、glm4、phi3……），另有 `llama-arch.cpp` 的注册表。加新模型按 `docs/development/HOWTO-add-model.md` 走。
- **推测解码**（speculative decoding）：小草稿模型先猜一批 token，大模型一次验证一批，`common/speculative.*` + `test-speculative-rejection-sampling.cpp`；`examples/speculative/` 是示例。
- **多模态 mtmd**（`tools/mtmd/`）：图片/音频/视频编码器接进同一上下文，`llama serve` 能跑 VLM；`tools/server` 提供 OpenAI 兼容的 chat completions、responses、embeddings 路由，还有内置聊天前端（Llama Chat）。
- **LoRA 适配器**：`src/llama-adapter.cpp`，`convert_lora_to_gguf.py` 转换，可运行时叠加。
- **MoE 缓存**：`src/llama-moe-cache.cpp`，专家权重按需换入换出。

### 后端矩阵

`ggml/src/` 下的后端目录：cpu（含 amx、kleidiai、llamafile、spacemit、tiled）、cuda、metal、vulkan、sycl、hip、musa、cann、opencl、openvino、hexagon、hrx、et、rpc、webgpu、virtgpu、zdnn、zendnn，外加 blas。`docs/ops/` 里按后端分 CSV 列了各算子的支持情况。CPU 构建只需 `cmake -B build && cmake --build build`，默认 Release；GPU 后端是编译期开关（`GGML_CUDA=ON` 之类）。

### 仓库自带规则（AGENTS.md，读过）

- 贡献类规则：`git commit`/`git push`/`gh pr create`/`gh issue create` 等动作前须用户确认；commit 消息用 `Assisted-by:`，不用 `Co-authored-by:`；不批量刷 PR；公开文字末尾要署名 agent。
- 代码风格：不用 em-dash/unicode 箭头；注释要短、只写代码本身说不清的地方；不用 Minja——llama.cpp 有自己的 Jinja 引擎（`common/jinja/`），不要按旧知识说它用 Minja。
- 这些规则针对“向 llama.cpp 贡献代码”的场景；本次只做只读分析、不改仓库文件、不提 PR，均未触发。

### 对照

- vs #59 FFmpeg：都是“把重活下沉到 C 手写算子”的管道工程；FFmpeg 的货币是 AVPacket/AVFrame，llama.cpp 的货币是 ggml_tensor；FFmpeg 的滤镜图像 llama.cpp 的计算图。
- vs #65 duckdb：都是“单文件、无服务器、进程内”的嵌入式引擎；duckdb 的货币是 DataChunk（2048 行向量化），llama.cpp 的货币是 ggml_tensor；duckdb 跑 SQL，llama.cpp 跑张量图。
- vs #31 numpy：numpy 是即时求值的数组库，llama.cpp 是惰性建图 + 量化 + 多后端的推理引擎；numpy 的广播语义在这里被 `ggml_mul_mat` 的列主序和 K-quant 点积取代。
- vs #70 ollama（待做）：Ollama 是 llama.cpp 之上的产品层（模型管理 + 服务 + 客户端），llama.cpp 是它底下的推理引擎。
- vs #64 git：git 的内容寻址对象库（blob/tree/commit） vs GGUF 的元数据 + 张量区；都是“一个文件里装下一切”的打包哲学。

## 实测结果（2026-12-12 补跑）

**构建**：cmake 纯 CPU，`~/tmp-build/llama-build`，Release，
`LLAMA_BUILD_TESTS=ON`，examples 关、tools 开，lld 链接，
`-j1` 两段共约 25 分钟（本机内存可用最低约 60MB）。
初版关 tools 时 test-chat 因缺 `mtmd.h` 编译失败——test-chat
直接 include `tools/server/server-chat.h`，关 tools 就没了
mtmd 的 include 路径；开 tools 后增量构建完成。
构建途中触发一张审批卡，离线未批，但未挡住构建完成。

**自写验证 39/39 全过、两次一致**（`test_llama_verify.cpp`，
链接 `libllama` + `libggml` + `libggml-cpu` + `libggml-base`，
全不依赖模型权重）：

- (1) ggml 类型元数据 9 项：Q4_0 块 32/18 字节、Q8_0 34 字节、
 F32 4 字节、F16 2 字节、is_quantized、类型名、行大小、
 `GGML_TYPE_COUNT == 44`；
- (2) ggml 张量图计算 7 项：CPU 后端建图跑 add/mul/scale/
 mul_mat/rms_norm，结果与手算一致；
- (3) llama 后端与默认参数 10 项；
- (4) 采样器链 7 项：chain + top_k/top_p/temp/dist/greedy 拼链释放；
- (5) GGUF 容器读取 6 项：读仓库自带
 `models/ggml-vocab-llama-bpe.gguf`，版本 3、对齐、KV 数、
 `general.architecture == "llama"`。

初版 3 处期望错已按实测修正（库没问题）：

- `llama_model_params.use_mmap` 布尔已被 `load_mode` 枚举取代
 （`LLAMA_LOAD_MODE_AUTO/MMAP/MLOCK/MMAP_MLOCK/DIRECT_IO`，
 默认 AUTO）——这是初版唯一的编译错误，其余 API 名与分析时
 核对一致；
- `ggml_mul_mat` 沿 ne0 收缩（见上），期望由 [17,39] 改 [23,34]；
- 默认参数实测：`n_gpu_layers=-1`（全部卸载）、`n_ctx=512`、
 `n_batch=2048`、`n_ubatch=512`，分析写的 n_ctx 4096 不对。

**上游范围验证**（清代理变量，串行）：

- 清单正则（sampling/unicode/grammar/chat/kv-cache/json-schema/
 quantize-fns/rope/opt/tokenizer-0 等）30 个 ctest **29 过**，
 31 秒；唯一失败 test-kv-cache-scales 是 Python 测试
 `import torch` 缺模块的环境问题，非库 bug；
- test-backend-sched、test-backend-tensor 另跑全过；
- 共注册 76 个 ctest；test-backend-ops、test-quantize-stats、
 test-llama-archs 未注册为 ctest（backend-ops 是手动跑的
 基准工具），本次未跑；
- 额外一批（test-speculative-rejection-sampling、
 test-thread-safety、test-quantize-target、test-backend-sampler、
 test-fp8-requantize）补跑时触发审批卡、离线未批而攒批；
 2026-12-13 补跑完成：5 个目标测试全过
 （ctest 连同 fixture 依赖 test-generate-fp8-models、
 test-generate-speculative-target、test-download-model 共 8/8，
 232 秒；test-quantize-target 单项 216 秒）。攒批清零。

## 诚实缺口

- 没跑真实推理：仓库无权重文件，沙箱无网未下载 GGUF 权重；
 KV 缓存滑动、GBNF 约束生成的运行时行为只由上游
 test-kv-cache/test-grammar 覆盖，未独立构造场景验证。
- 没测 server：OpenAI 兼容路由、流式输出、slot 调度都没跑
 （二进制已构建）。
- 没测 GPU 后端：本机无 GPU，CUDA/Metal/Vulkan 等都没编；
 test-backend-ops 全算子对照未跑。
- 没测多模态 mtmd、推测解码、LoRA、MoE 缓存的运行时行为；
 额外 5 个上游测试已于 2026-12-13 补跑全过（见上）。

## 补跑记录

按原补跑清单执行：构建放 `/home`（`~/tmp-build/llama-build`）、
`-j1` 低并行、纯 CPU、`LLAMA_BUILD_TESTS=ON`；先跑不依赖
权重上游测试 + tokenizer（仓库自带 vocab），自写验证修编译
报错后跑通。真推理与 server 冒烟因无权重/无网跳过，如实
记录为缺口。克隆 `llama.cpp/` 未改文件（git status 干净）；
自写验证与记录只在 `68-llama-cpp/`。进度 93/100 → 94/100，
lab 根 README #68 行已改已完成。
