# #59 FFmpeg/FFmpeg —— 音视频处理的“瑞士军刀”，LGPL-2.1+

- 仓库：https://github.com/FFmpeg/FFmpeg
- 版本：**master 快照（RELEASE 9.1.git）**，commit `af226e2`（2026-12-11），Star 69,180（队列核实）
- 语言：C（7 个库共 3,313 个 `.c` 文件，约 154 万行）+ x86 汇编（nasm，SIMD 优化）+ 少量 C++（checkasm 测试）
- 许可证：**LGPL-2.1+**（默认配置，不含 `--enable-gpl`/`--enable-nonfree`；COPYING.LGPLv2.1/COPYING.LGPLv3；GPL 组件如 x264/x265/libvpx 均未启用——本机未装这些外部库，`CONFIG_LIBX264/LIBX265/LIBVPX/LIBAOM/LIBMP3LAME` 全是 0；只有原生编解码器）
- 完成日期：2026-12-11，进度 **57/100**（下一个 #60，见队列）
- 实验记录：`59-ffmpeg/test_ffmpeg_verify.py`（自写，37 项全过）+ `test_ffmpeg_api.c`（C API 直调）；克隆在 `FFmpeg/`（`--depth 1`，commit `af226e2`）；构建在 `~/tmp-build/ffmpeg-build`（out-of-tree），安装到 `~/tmp-build/ffmpeg-install`

## 一句话

FFmpeg 不是一个编解码器，而是一套“音视频处理的操作系统”：**libavformat 管容器与协议、libavcodec 管编解码、libavfilter 管像素/采样点的图计算、libavutil 管内存与数学、libswscale/libswresample 管格式转换**，六个库通过两条货币（`AVPacket` 装压缩数据、`AVFrame` 装解码后数据）串起来；`ffmpeg` 命令行本身只是这些库的一个瘦客户端——7.0 之后它甚至把转码拆成 demux/dec/filter/enc/mux 五种节点的**有向无环图**，由调度器统一驱动。

## 构建

`./configure --prefix=$HOME/tmp-build/ffmpeg-install`（默认配置，LGPL）+ `make -j2` + `make install`。构建约 30 分钟（1.5 核共享 CPU，-j2 防内存爆掉；`/tmp` 只有 512 MB，构建目录全在 `/home`）。0 报错。

- 额外装的系统包只有 `nasm` 2.16.01（apt）：没有它 x86 汇编优化全关（`HAVE_X86ASM` 为 0），装完后 `HAVE_X86ASM 1`。`lzma.h` 缺失（`CONFIG_LZMA 0`）、外部编解码库一个没装——这是本机构建的两个缺口。
- 编译规模（`config_components.h`，与 `ffmpeg -decoders/-encoders/-filters/-demuxers/-muxers` 实测核对一致）：
  - 解码器 **514**、编码器 **180**、解复用器 **365**（`ffmpeg -demuxers` 列出 371 = 365 + 6 个输入设备）、复用器 **188**（`ffmpeg -muxers` 列出 191 = 188 + 4 个输出设备 − 1 个别名 `matroska_audio` 不单独列出）、滤镜 **441**（`ffmpeg -filters` 列出 445 = 441 + 4 个内置 buffersrc/buffersink）、解析器 68、协议 30。
  - 库版本：libavutil 61.21.102、libavcodec 63.30.100、libavformat 63.21.102、libavdevice 63.6.100、libavfilter 12.12.101、libswscale 10.6.100、libswresample 7.7.100。

## 核心理解

### 1. 六库分工与两条货币

| 库 | 职责 | 关键对象 |
| --- | --- | --- |
| libavutil | 内存、数学、日志、字典、像素/采样格式 | `AVFrame`、`AVBuffer`/`AVBufferRef`、`AVRational`、`AVDictionary` |
| libavcodec | 编解码（514 解 + 180 编）、解析器、比特流滤镜 | `AVCodec`、`AVCodecContext`、`AVPacket` |
| libavformat | 容器（365 解复用 + 188 复用）、协议、流信息探测 | `AVFormatContext`、`AVStream`、`AVIOContext` |
| libavfilter | 图计算：滤镜链（441 个） | `AVFilterGraph`、`AVFilterContext`、`AVFilterLink` |
| libswscale | 像素格式/尺寸转换 | `SwsContext` |
| libswresample | 采样率/声道/采样格式转换 | `SwrContext` |
| libavdevice | 设备抓取/输出（v4l2/alsa/x11 等） | 输入/输出设备 |

两条货币分工极干净：**`AVPacket` 只装压缩后的字节**（带 pts/dts/stream_index），**`AVFrame` 只装解码后的像素/采样**（`data[]` + `linesize[]` + `pts` + 宽高/采样率/声道布局）。demuxer 产 packet，decoder 吃 packet 吐 frame，filter 吃 frame 吐 frame，encoder 吃 frame 吐 packet，muxer 吃 packet 写文件。任何一环都不知道上下游是谁，只认这两个结构——这就是 FFmpeg 能把 514 个解码器和 365 个容器任意组合的原因。

### 2. 帧的引用计数：`AVBuffer` 是全库的根基

`AVFrame` 本身不拥有数据：`frame->buf[]` 是 `AVBufferRef` 数组，指向引用计数的 `AVBuffer`。规则（`libavutil/buffer.h` 头注释）：

- 只有**唯一引用且未标记只读**时缓冲区才可写（`av_buffer_is_writable()` 判，`av_buffer_make_writable()` 必要时复制）；
- `av_frame_ref()` 只加引用计数、不复制数据——所以 filter 图里一帧可以在多条链上零拷贝流转；
- 引用/解引用是线程安全的。

这个设计解释了 FFmpeg 的性能底子：解码器输出的帧直接进 filter、再进编码器，全程没有像素拷贝；只有真正需要改写时才 `make_writable()` 复制。代价是所有权规则必须刻在脑子里：谁 `ref` 谁负责 `unref`，漏一次就泄漏、多一次就野指针。

### 3. 编解码 API：send/receive 是“邮箱”，不是“函数调用”

`avcodec_send_packet()` / `avcodec_receive_frame()`（解码）、`avcodec_send_frame()` / `avcodec_receive_packet()`（编码）是一对**异步邮箱**（`libavcodec/avcodec.h` 头注释 + `libavcodec/decode.c`）：

- `send` 只是把输入推进内部队列，`receive` 只是从输出队列取；两者解耦，所以 B 帧重排、延迟帧、flush（送 NULL 进去排空）都自然成立；
- `receive` 返回 `AVERROR(EAGAIN)` 表示“现在没货，先去 send”；`send` 返回 `EAGAIN` 表示“队列满了，先去 receive”；
- 内部 `decode.c` 用 `ff_thread_progress` 做帧级多线程：多个帧并行解，靠 progress 信号同步依赖帧。

老 API（`avcodec_decode_video2` 这种一次调用既送又取）已经是历史——新 API 把“送”和“取”拆开，才是流式处理的正确形状。我的 C API 验证（`test_ffmpeg_api.c`）就是按这个模型写的：`av_read_frame` → `send_packet` → 循环 `receive_frame`，最后送 NULL 排空，50 帧一帧不少。

### 4. 注册：没有 `av_register_all` 的时代

5.0 起 `av_register_all()` 被删了。所有编解码器/容器/滤镜在编译期由 `allcodecs.c` / `allformats.c` / `allfilters.c` 里的 `extern const FFCodec ff_xxx` 表静态注册——`configure` 根据 `config_components.h` 决定哪些 `CONFIG_*` 为 1，哪些编进表。也就是说：**FFmpeg 的“插件系统”是编译期裁剪，不是运行时 dlopen**。`--disable-decoder=h264` 这类开关直接把代码排除在二进制之外；这也是为什么 `ffmpeg -decoders` 的数字能和 `config_components.h` 的计数精确对上。

### 5. 滤镜图：`avfilter_graph_parse_ptr` 把字符串编译成图

`ffmpeg -vf "scale=160:120,crop=80:60"` 背后是：`avfilter_graph_parse_ptr()` 把字符串解析成节点（`AVFilterContext`）+ 边（`AVFilterLink`），再 `avfilter_graph_config()` 做格式协商——每个滤镜声明自己支持的像素格式/采样率/声道布局，协商失败就自动插入 `scale`/`aresample` 做转换（这就是 `-vf` 串里经常莫名其妙多出 `auto_conversion_filters` 的原因）。帧从 `buffersrc`（入口）推进图，从 `buffersink`（出口）取出；图里可以分叉（`split`）、合并（`overlay`/`amerge`）、反馈（`feedback`）。滤镜图是**拉模式**：下游要一帧，上游才算一帧——所以 `fps` 滤镜能丢帧、`trim` 能截断，整个图天然支持变速与截断。

### 6. ffmpeg 命令行：7.0 之后的调度器架构

`fftools/` 在 7.0 重构过：`ffmpeg.c` 只有 1,072 行，真正干活的是 `ffmpeg_sched.c`（2,869 行）+ `ffmpeg_demux.c`（2,676 行）+ `ffmpeg_filter.c`（3,728 行）+ `ffmpeg_dec.c`/`ffmpeg_enc.c`/`ffmpeg_mux.c`/`ffmpeg_opt.c`。`ffmpeg_sched.h` 头注释把模型说得很透：

> 转码过程由五种组件构成：demuxer、decoder、filtergraph、encoder、muxer；它们组成一个**有向无环图**（启动时检查无环）；所有组件只和调度器通信、彼此不直接通信；调度器是唯一知道整条流水线全貌的地方；各输出流靠调节不同 demuxer 的读取速率保持 DTS 同步。

`main()` → `transcode()` → `sch_start(sch)` → `sch_wait()` 循环。每个组件跑在自己的线程里，组件之间用线程队列（`thread_queue.c`）传 packet/frame。理解这个模型就理解了为什么 `ffmpeg` 能同时处理多输入多输出、为什么 `-filter_complex` 能跨文件混流、为什么 streamcopy（不解码直接搬 packet）和转码能走同一条路——在 DAG 里，streamcopy 只是一条从 demux 节点直连 mux 节点的边。

### 7. 解复用：探测（probe）+ 流信息

`avformat_open_input()` → `avformat_find_stream_info()` → `av_read_frame()` 三步：

- **open**：按 URL 后缀/内容嗅探选 demuxer（`libavformat/allformats.c` 的表 + `av_probe_input_buffer` 的打分机制），打开 `AVIOContext`（文件、pipe、http、tcp 都是同一套 `AVIOContext` 抽象）；
- **find_stream_info**：读一小段数据、解一小段，猜出每个流的编解码器、宽高、采样率、时长、帧率——这一步经常要解码几帧才能确定（比如 H.264 的 SPS/PPS 藏在流里）；
- **read_frame**：按文件交错顺序吐 `AVPacket`，不保证同一流连续——所以上层必须按 `stream_index` 分流。

### 8. 为什么 FFmpeg 能“什么都播”

三个结构性原因：

1. **注册表 + 编译期裁剪**：514 个解码器 × 365 个容器，组合是乘法，代码量是加法；
2. **两条货币 + 引用计数**：packet/frame 是通用接口，零拷贝流转，任何新编解码器只要实现 `AVCodec` 的 `send/receive` 契约就能插进来；
3. **汇编优化是“同构替换”**：C 参考实现 + x86/ARM 的 SIMD 实现（`checkasm` 逐函数对照验证），`HAVE_X86ASM` 开关决定走哪条路——功能一样，速度差几倍。`make fate-checkasm` 就是这套对照体系的入口。

### 9. 对照：与之前项目的异同

- vs **#18 redis / #57 valkey**：都是单进程服务 + 事件循环，但 FFmpeg 是**库优先、命令行只是客户端**——redis 的协议是目的，FFmpeg 的 CLI 只是皮，库才是本体。
- vs **#52 libzmq / #54 mosquitto**：都是“传消息”，FFmpeg 传的是**带时间戳的媒体帧**，时间（pts/dts/时基）是它的一等公民——`AVRational` 时基换算（`av_rescale_q`）是全库到处都在用的基本操作。
- vs **#16 curl**：curl 是“把字节从 A 搬到 B”，FFmpeg 是“把字节从 A 搬到 B，中间顺便解码、缩放、重采样、再编码”——协议层（`avio`）只是它最外的一层皮。
- vs **#31 numpy / #32 pandas**：numpy 的 ndarray 是内存里的多维数组，FFmpeg 的 AVFrame 是**带时间戳、带引用计数、带硬件上下文**的多维数组——同一个“分块 + 视图”思想，用在了完全不同的领域。

## 测试结果

### 自写验证：37 项，0 失败（`test_ffmpeg_verify.py`，约 50 秒）

全部本地跑、全部用 lavfi 合成源（`testsrc2`/`sine`）生成媒体，零外网、零外部文件：

| 组 | 内容 | 结果 |
| --- | --- | --- |
| 二进制 | `ffmpeg -version` 报 `git-2026-12-11-af226e2`（RELEASE 9.1.git）；`-buildconf` 无 `--enable-gpl`/`--enable-nonfree`（LGPL 默认）；`ffprobe` 正常 | 全过 |
| 规模核对 | 解码器 514、编码器 180、滤镜 445（441 + 4 个内置 buffersrc/sink）、解复用器 371（365 + 6 个输入设备）、复用器 191（188 + 4 个输出设备 − 1 个别名）——与 `config_components.h` 逐项核对一致 | 全过 |
| 格式 | `pix_fmts` 含 yuv420p/rgb24；`sample_fmts` 含 s16/flt；`protocols` 含 file/pipe | 全过 |
| 生成 | lavfi `testsrc2` 320x240@25fps + `sine` 440Hz/48kHz → MP4（mpeg4 + aac），2 流、时长 2 秒 | 全过 |
| 探针 | ffprobe：视频 mpeg4 320x240、音频 aac 48000；`-count_frames` 数出视频正好 50 帧 | 全过 |
| 转码 | MP4 → MKV，`scale=160:120,fps=10`（ffv1 + flac）：160x120、20 帧 | 全过 |
| 流复制 | `-c copy` 到 MKV，编解码器不变 | 全过 |
| 提取 | 音频 → WAV（pcm_s16le 48000）；视频 → rawvideo yuv420p，文件大小正好 320×240×1.5×50 = 5,760,000 字节 | 全过 |
| 滤镜 | `scale+crop` → 80x60；`hflip,hflip` 的 framemd5 与原片完全相同（对合验证）；`overlay` 320x240；`volume=0.5,aresample=44100` → 44100 Hz | 全过 |
| 元数据/定位 | `-metadata title=TestTitle59` 往返；`-ss 1` 抽 1 帧 PNG（签名字节校验） | 全过 |
| 确定性 | 同一 lavfi 输入、`-flags bitexact` 编两次，输出文件 md5 完全相同 | 全过 |
| 容错 | 不存在的文件、不存在的编码器 → 非零退出 | 全过 |
| 拼接 | concat demuxer 拼两个 1 秒段 → 约 2 秒 | 全过 |
| GIF | `palettegen` + `paletteuse` 编 GIF | 全过 |
| 解码直通 | `-f null -` 解码全过 | 全过 |
| C API | `test_ffmpeg_api.c`（`pkg-config` 对安装好的库）：`avformat_open_input` → `avformat_find_stream_info` → `av_find_best_stream` → `avcodec_send_packet`/`avcodec_receive_frame` 循环 → 送 NULL 排空；解出 **50 帧、320x240、yuv420p**，首帧 pts=0 | 全过 |

修测试时钉死的四个实测边角（全是我测试写错，查实测纠正的）：

1. **`ffmpeg -version` 不印 "9.1.git"**。RELEASE 文件写 9.1.git，但 `--depth 1` 克隆没有 tag，`version.sh` 按 `git-YYYY-MM-DD-<hash>` 生成版本号——以 `git-2026-12-11-af226e2` 为准，RELEASE 只是分支名。
2. **`-version` 不印许可证**。LGPL 要看 `-buildconf` 里没有 `--enable-gpl`/`--enable-nonfree`，或 configure 尾部的 `License: LGPL version 2.1 or later`。
3. **`-decoders`/`-formats` 的列不是我想的顺序**。解码器行是 ` V....D 012v`（媒体类型在第 2 列）；`-formats` 里 ` D` 会把 ` DE` 也算进去；复用器行是两个前导空格 `  E`。计数必须先看原始行再写正则。
4. **复用器 191 ≠ 188、滤镜 445 ≠ 441 不是 bug**。复用器列表含 4 个输出设备、少 1 个不单独列出的别名（`matroska_audio`）；滤镜列表含 4 个内置 buffersrc/buffersink（`abuffer`/`buffer`/`abuffersink`/`buffersink`，不在 `config_components.h` 里）。解复用器同理：371 = 365 + 6 个输入设备。
5. **`.pc` 文件指向安装前缀**。out-of-tree 构建的 `.pc` 里 `includedir` 是 `--prefix`（还没装就不存在），且 `libavformat` 依赖 `libswresample`——`PKG_CONFIG_PATH` 只给三个库会报找不到包。正确做法是先 `make install` 再用安装目录的 `pkgconfig`。

### 上游测试：176 项，0 失败

**（1）FATE 精选 69 个测试（71 个报告，0 失败）**。全量 `make fate` 有 3,430 个测试，但绝大多数要 fate-suite 样本文件；样本只能 `rsync://fate-suite.ffmpeg.org` 拉，沙箱明确拒绝非 HTTP 的 TCP 连接（`make fate-rsync` 实测报错：`muse: Other TCP connections is turned off`），所以**全量 fate 跑不了**。改跑 699 个不依赖样本的 fate 测试里的 69 个（滤镜 40 个 + lavf 容器 11 个 + API 8 个 + 编解码/工具 10 个），覆盖 lavfi 源滤镜、容器复用、API 测试程序、AAC/AC3/DCA 编码：

- 滤镜：allrgb、allyuv、lavd-testsrc、lavd-life、pal75bars、pal100bars、rgbtestsrc、smptebars、yuvtestsrc-yuv444p、yuvtestsrc-nv24、scale-fast-bilinear-wide-edge、framerate-up/down、firequalizer-large-delay、aloop、anullsink、adelay、aecho、afade-esin、agate、alimiter、amerge、amix-pts、anequalizer、apad、aselect、asetrate、atrim-duration、bilateral-yuv420p、crop、concat、colorbalance、colorlevels、compand、chorus、codecview、blend-expr-clipping、bm3d-fast-yuva420p、channelmap-one-int、channelsplit、crazychannels
- lavf 容器：aiff、apng、asf、gif、mkv、mov、mp4、mpg、mxf、ogg、wtv
- API：flac、ac3-flush、amr-parser、hevc-mp4toannexb、movtext、qtrle-palette、skip-samples、seek
- 编解码/工具：aac-encode-onset、ac3-bit-allocation、acodec-dca、adler32、aes、ffmpeg-lavfi、ffmpeg-filter-closed-input、ffmpeg-frames-cut-audio、ffmpeg-chroma-location

71 个报告（69 个指定 + 2 个依赖子测试 `lavf-flv`、`vsynth1-mpeg4-qprd`）全部通过，`make fate-list-failing` 为空。注意：`mcdeint`/`vaguedenoiser` 两个滤镜在本机构建里默认关闭（`CONFIG_MCDEINT_FILTER 0`、`CONFIG_VAGUEDENOISER_FILTER 0`），对应的 fate 测试不存在于 `fate-list`，不是没跑——是编不进去。

**（2）checkasm：105/105 全过**。`make fate-checkasm`（SIMD 对照：每个 DSP 函数跑 C 参考实现和 SSE2/SSSE3/SSE4.1/AVX2/AVX512 实现逐位比对），105 个组件全过，0 失败。抽查 `checkasm --test=h264dsp`：CPU 识别为 AMD EPYC 9D25，SSE2/SSSE3/SSE4.1 下 `h264dsp.idct/loop_filter/weight/biweight` 全部 `[OK]`。

## 诚实缺口

- 全量 `make fate`（3,430 个测试）没跑：fate-suite 样本拉不到（沙箱禁 rsync/非 HTTP TCP），699 个无样本测试只跑了 69 个；其余 630 个无样本测试（主要是更多滤镜、编解码、seek、字幕）没跑。
- `mcdeint`/`vaguedenoiser` 滤镜默认关闭，没测（也测不了——编不进去）。
- 外部编解码器（libx264/libx265/libvpx/libaom/libmp3lame）一个没装，只测了原生编解码器；H.264/H.265/VP9/AV1 的编解码没覆盖（本机构建里没有这些编码器，解码器虽有但无样本可解）。
- `make fate` 里需要真实样本的解码器测试（H.264/HEVC/AV1/VP9/AAC/MP3 等）全都没跑——这是本次最大的缺口，补跑需要能拿到 fate-suite 的环境。
- 交互式 `ffplay` 没测（无显示）；流媒体协议（rtsp/hls/dash 的拉流）没测（无外网）；硬件加速（vaapi/cuda 等）没测（无硬件）。
- lzma 支持缺失（`CONFIG_LZMA 0`，本机无 lzma.h）；`ffplay` 需要 SDL，本机构建时没装 SDL——`ffplay` 二进制没编出来（只有 ffmpeg/ffprobe）。

## 补跑清单

- 有能拉 fate-suite 的环境后：`make fate-rsync SAMPLES=/path/to/samples`，再跑 `make fate` 全量（重点看 H.264/HEVC/AV1/VP9/AAC/MP3 的解码测试）。
- 装 libx264/libx265/libvpx/libaom/libmp3lame 后重新 configure，补测外部编码器。
- 装 libsdl2 后重新 configure，补 `ffplay`。
- 装 liblzma-dev 后重新 configure，补 lzma 支持。
- 其余 630 个无样本 fate 测试可直接在 `fate-list` 里挑着跑（`make fate-list` 有完整名单）。
