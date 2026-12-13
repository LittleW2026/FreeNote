# #92 libsndfile/libsndfile（C 音频文件读写）

- 版本：1.2.2（CMakeLists `project(libsndfile VERSION 1.2.2)`），master 快照 commit `396a715`（2026-10-28）
- 许可证：**LGPL-2.1**（COPYING 核实）——只学思路，绝不把代码抄进以后的 MIT 项目
- Star：1,737（队列核实值）
- 结论：**完成，计入。进度 74/100 → 75/100。**

## 这是什么 / 意义

libsndfile 是采样音频文件的读写库：一个 API 读/写 23 种容器格式（WAV、AIFF、AU、FLAC、Ogg、CAF、RF64、MAT4/5、VOC、HTK、SDS 等一堆采样器/语音研究的老格式）× 二十余种编码子类型（PCM 8/16/24/32、float/double、μ-law/A-law、IMA/MS/NMS ADPCM、GSM 6.10、G.721/723、DWVW、ALAC、Vorbis/Opus、MPEG Layer I/II/III）。作者 Erik de Castro Lopo，1.0.30 后移交 libsndfile 团队。它是 Linux 音频生态的事实标准层：Audacity、SoX 系工具、大量 DAW/采样器/语音工具都靠它把"文件格式"这件事从应用里摘出去——应用只面对统一的"帧"（frame = 一组交织的各声道样本），格式差异全压在库里。

业务逻辑一句话：**把 N 种容器 × M 种编码的组合爆炸，收敛成"容器解析 + 编解码器 + 类型转换"三层正交组合**，对外只暴露 sf_open / sf_readf_* / sf_writef_* / sf_seek / sf_command 一套小 API。

## 工程实现（读源码核实）

- **格式 = 主类型 | 子类型 | 端序三段拼位**：`SF_FORMAT_WAV (0x010000) | SF_FORMAT_PCM_16 (0x0002) | SF_ENDIAN_*`，用 TYPEMASK/SUBMASK/ENDMASK 拆。`sf_format_check()` 查一张合法组合表（实测：WAV|VORBIS、OGG|PCM_16 非法；WAV|PCM_16、AIFF|PCM_24 合法）。这个编码让"容器×编码"组合不用枚举爆炸，一个 int 说清。
- **SF_PRIVATE + 函数指针虚表**（`src/common.h`）：每个打开的文件是一个 `SF_PRIVATE`，内含 `container_data`（容器私有状态）、`codec_data`（编解码器私有状态）两个 void*，和一排函数指针 `read_short/read_int/read_float/read_double/write_*/seek/...`。这是 C 里手写多态：容器 open 函数负责解析文件头、然后按子类型调 `pcm_init/ulaw_init/float32_init/...` 把虚表填上。`psf_open_file()`（sndfile.c）就是一个大 switch 按 SF_CONTAINER 分发到 `wav_open/aiff_open/ogg_open/...`。
- **容器/编码正交**：wav.c 只管 RIFF chunk 结构，PCM 数据本身交给 pcm.c（2,894 行，处理所有位宽×端序×符号的读写转换）；wavlike.c（1,377 行）抽出 WAV/RF64/W64 共用的 chunk 逻辑。新增格式 = 写一个容器 open + 复用现成 codec，不动 API。
- **binheader 格式串解析**：文件头读写不用手写偏移量，用 `psf_binheader_readf(psf, "emRIFF...", ...)` 这类 printf 风格的格式串描述二进制布局（e=端序、m=magic 匹配、数字=字节数……），顺带生成 parse log（出错时 `SFC_GET_LOG_INFO` 能拿到解析日志，sndfile-info 的输出就是它）。这是它能维护 23 种格式头解析还不崩的关键抽象。
- **类型转换语义藏在 sf_command 里**（最容易踩的坑，实测见下）：归一化、削波、缩放全是开关，默认值不对称。
- **虚拟 I/O**：`sf_open_virtual` + 五个回调（get_filelen/seek/read/write/tell），文件可以是内存、管道、嵌入大文件的片段。`sf_open_fd`、`sf_wchar_open` 都是同一条 `psf_open_file` 路径的入口变体。
- **外部编解码器是可选依赖**：FLAC/Ogg Vorbis/Opus 靠 libFLAC/libogg/libvorbis/libopus，MP3 读靠 mpg123、写靠 LAME；CMake 找不到就自动关（ENABLE_EXTERNAL_LIBS/ENABLE_MPEG 置 OFF），核心格式零依赖。本机只有运行时 .so 没有 -dev 头文件，所以这次构建是**纯核心版**。
- **双构建系统**：Autotools 为主（README 明说 primary and recommended），CMake 为辅；静态库默认（BUILD_SHARED_LIBS OFF，共享库+测试互斥，CMakeLists 里直接把 BUILD_TESTING 关掉并警告）。C++ 头 `sndfile.hh` 提供 RAII 的 SndfileHandle 薄封装。附带 11 个命令行工具（sndfile-info/convert/cmp/concat/salvage/metadata-get/set/interleave/deinterleave/play/loopify）。
- 规模：src 78 个 .c，含头文件约 5 万行；sndfile.c 本体 3,515 行（API + 分发 + sf_command 大 switch）。

## 为什么这样设计

- 音频文件格式是"长尾考古"领域：采样器、语音研究、广播（BWF/cart chunk）各有一堆私有格式，应用不可能逐个支持。库的价值不在某个格式多强，而在**覆盖面 + 统一帧语义**，所以架构第一目标是"加格式便宜"——虚表 + 容器/编码正交 + binheader 格式串，都是为此。
- 帧（frame）而非样本（sample）做 API 单位：多声道交织是文件里的物理布局，API 按帧读写避免应用自己算交织偏移；另有 sf_read_short 这类按 item 的版本给单声道/流式场景。
- 转换语义做成开关而非写死：专业音频对"要不要归一化、要不要削波、要不要抖动（dither）"没有共识，库只能把选择权交出去——代价是默认值成了陷阱（见实测）。
- LGPL-2.1 而非 GPL：允许闭源 DAW 动态链接使用，换取生态覆盖；这也是它能成为事实标准的原因之一。

## 实测结果

构建：`cmake -B build -DCMAKE_BUILD_TYPE=Release -DBUILD_EXAMPLES=OFF && cmake --build build -j2`，成功（外部编解码器因缺 -dev 头文件自动关闭，核心版）。产物 `build/libsndfile.a` + 11 个工具。

**上游测试：ctest 144/144 全过**（23 秒，-j2）。tests/ 下 38 个测试源文件，按格式×编码矩阵生成 write_read_test_* 等用例。注意 mpeg_test/compression_size_test_mpeg 以 0.00 秒"通过"——MPEG 关闭时是空转桩，不算真测了 MP3。

**自写验证：55 项全过，两次运行一致**（`92-libsndfile/test_libsndfile_verify.c`，链静态库）：
- 版本串 1.2.2；format_check 合法/非法组合 4 项；sf_command 枚举主格式数 = 23。
- WAV PCM16 立体声 1000 帧写/读逐字节精确、交织顺序正确；文件大小 = 44 + 数据（标准头）；EOF 读返回 0；seek SET/END/END-10 落点精确。
- float WAV 精确往返；double WAV 精确往返；PCM24 经 int API 对 256 倍数精确。
- AIFF（大端容器）PCM16 精确往返；AU+μ-law 有损往返误差有界（0,8000,-8000,32000 → 0,7932,-7932,32124）；RAW 须调用方自备全部参数，往返精确。
- 元数据字符串（TITLE/ARTIST）写后重开读回一致；虚拟 I/O 内存里写出合法 RIFF/WAVE 并读回；不存在文件/垃圾文件均返回 NULL 且 sf_strerror 给出可读信息；SFC_CALC_NORM_SIGNAL_MAX 与手算峰值一致（0.457764）。
- sndfile-info 对自写 a.wav 的输出与写入参数一致（48kHz/2ch/1000 帧/Format 0x00010002）。

**关键发现（默认值不对称，是真坑）**：
1. **float 文件用 sf_readf_short 读，默认不缩放**：0.5→0、1.0→1，纯截断。想缩放要显式 `sf_command(SFC_SET_SCALE_FLOAT_INT_READ)`，而且它不是按 1.0=满幅缩放，是先扫全文件找峰值再**峰值归一化**（实测峰值 1.0 的文件：0.5→16383、1.0→32766）。不知道这个开关的人读 float 文件进 short 会得到一片接近静音的数据，还不报错。
2. 反方向不对称：PCM16 用 sf_readf_float 读，默认归一化开（-15000→-15000/32768），`SFC_SET_NORM_FLOAT` 关掉才给原值。
3. 削波默认关：float 2.0 写进 PCM16 不开 SFC_SET_CLIPPING 会溢出回绕；开了才饱和到 32767/-32768（实测）。
4. **FLAC 在无外部库构建下 sf_format_check 返回合法（1），但 sf_open 返回 NULL**——format_check 查的是静态组合表，不反映本次构建实际编进了什么。调用方不能拿 format_check 当"能打开"的保证。

## 诚实缺口

- 外部编解码器（FLAC/Ogg Vorbis/Opus/MP3 读写）本次未测：本机缺 -dev 头文件，构建自动关闭；上游 mpeg 相关用例是空转通过。装上 libflac-dev/libogg-dev/libvorbis-dev/libopus-dev/libmpg123-dev/libmp3lame-dev 后可补测。
- 只测了 WAV/AIFF/AU/RAW 四种容器 + PCM/float/double/μ-law/PCM24 编码；其余 19 种容器靠上游 ctest 矩阵覆盖，未逐个自写验证。
- 抖动（dither）、peak chunk、broadcast/cart 元数据、cue/loop/instrument、RF64 大文件、管道模式未自写验证（上游有对应测试且全过）。
- 未测共享库构建与 Autotools 构建路径。

## 对自研项目的可借鉴点

- "容器×编码正交 + 函数指针虚表 + 格式串描述二进制头"这套组合，是做任何多格式文件工具（下载器的容器/协议层也类似）的可复用骨架；只学结构，不抄代码（LGPL）。
- 转换语义开关化 + 默认值不对称的教训：自己做工具时，凡是"会悄悄改变数据"的默认行为，要么默认安全，要么在 API 名字里说清。
- format_check 与实际能力不一致的教训：能力查询接口必须反映运行时真实能力，否则就是给调用方埋雷。
