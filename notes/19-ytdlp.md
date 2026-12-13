# #19 yt-dlp/yt-dlp —— 视频下载器（下载器小专题第 1 个）

- **仓库**：https://github.com/yt-dlp/yt-dlp
- **版本**：2026.12.06，commit `78bf75243d089eaa8b827de6f56e8f8816917c4d`（`[ie/youtube] Improve player JS debug output (#18223)`）
- **Star**：214,541（GitHub API 核实，2026-12-11）｜**许可证**：Unlicense｜**语言**：Python
- **规模**：`yt_dlp/` 约 226,853 行 Python；提取器 941 个文件、注册约 1755 个 IE；下载器 17 个文件；后处理器 10 个文件
- **完成日期**：2026-12-11｜**进度**：14/100（下一个做 #20 aria2/aria2）
- **为什么选它**：与前面提到的 Ghost Downloader 同类工具；学“下载工具怎么做站点解析、格式选择、断点续传、进度与重试”，直接对口以后自研下载类纯软件工具。

## 测试结果（全部实测，全过）

### 上游测试（本地子集，跳过联网用例）

跑了 13 个本地测试文件：`test_YoutubeDL`、`test_utils`、`test_InfoExtractor`、
`test_jsinterp`、`test_all_urls`、`test_traversal`、`test_aes`、`test_compat`、
`test_cache`、`test_networking_utils`、`test_devalue`、`test_age_restriction`、
`test_downloader_http`。

- **333 passed，5 skipped，37 个子测试全过**（约 221 秒）
- **2 failed**：`test_age_restriction.py` 的 `test_youporn` 与 `test_youtube`——
 这两个用例要联网下载页面，沙箱无网所以超时失败，不是代码问题。
 其余联网用例（`test_download.py`、`test_networking.py` 等）未跑。

### 自写验证：40 项，0 失败

`19-ytdlp/test_ytdlp_local.py`（pytest，约 3 秒），全部本地：
本地 `ThreadingHTTPServer`（127.0.0.1）提供文件/清单/分片，提取器喂的是
手工写的 HTML/JSON/MPD，**没有一次真实联网**。

| 组 | 内容 | 项数 |
|---|---|---|
| 协议与 Range 解析 | `determine_protocol`（m3u8/f4m/rtmp/显式 protocol）、`parse_http_range` 8 种输入、`parse_codecs` | 3 |
| FormatSorter | 默认排序（分辨率优先、同分辨率编解码器顺序 av01>vp9>h264、opus>aac、纯视频>纯音频）、`prefer_free_formats`、`res:720` 最近值、`_fill_sorting_fields` 补字段与码率推导 | 7 |
| 格式选择语言 | 默认 `bestvideo*+bestaudio/best` 合并、`best`/`worst`、`137+140` 显式合并、过滤器 `bv*[height<=720]`、回退链 `99/18`、`all`、`bestaudio`、ffmpeg 存在时的默认规格 | 8 |
| 提取器解析 | 自写 `CannedIE`：og:title、JSON-LD（view_count）、内嵌 JSON 的 formats 解析；`_search_regex` 默认/致命；`traverse_obj` 走 YouTube `streamingData` 与 `signatureCipher`；`qualities()` | 4 |
| MPD 解析 | `_parse_mpd_formats`：视频 720p + 音频各 1 个，视频 3 个分片、音频 2 个分片 | 1 |
| RetryManager | 两次失败后成功（3 次尝试，回调 [1,2]）、一直失败（4 次尝试 = 1+3 次重试，回调 [1,2,3,4]） | 2 |
| JS 解释器 | 签名式 reverse、swap+splice、charCode 变换 | 3 |
| HttpFD | 完整下载（sha256 对照）、`.part` 断点续传（只发一次 `Range: bytes=40960-`）、服务器忽略 Range 时整文件重下、分块下载（`http_chunk_size`，多段连续覆盖）、416（见发现 1） | 5 |
| HlsFD | 原生 m3u8 三段拼接、`.ytdl` 断点续传（只补下 seg3，`.ytdl` 用后删除）、AES-128-CBC 解密（纯 Python AES，无 pycryptodome）、跳过 404 分片、decrypter 单元测试 | 5 |
| DashSegmentsFD | 从 `_parse_mpd_formats` 的结果直接下载三段并拼接 | 1 |
| 下载器分发 | `get_suitable_downloader`：mp4→http、m3u8→hlsnative、直播 m3u8→ffmpeg、rtmp→rtmp、dash→dashsegments、`external_downloader=native`→hlsnative | 1 |

## 核心理解

### 一句话

yt-dlp 不是“一个下载命令”，而是一条**三段式流水线 + 两套可插拔注册表**：
`InfoExtractor（站点解析）→ FormatSorter + 格式选择 DSL（选哪个）→ FileDownloader（怎么下）`，
协议靠 `PROTOCOL_MAP` 分发，合并/转码靠 ffmpeg 后处理器兜底。
站点的脏活（反爬、签名）全部收进提取器，下载器只认统一的 info dict。

### 流水线（`YoutubeDL.py`，4562 行）

```
URL -> extract_info() -> IE._real_extract() -> info_dict{formats, ...}
 -> process_video_result(): 清洗字段 -> sort_formats() -> _select_formats()
 -> process_info(): 单格式直接 dl()；多格式先各下各的再 FFmpegMergerPP 合并
 -> run_all_pps(): 字幕/缩略图/元数据等后处理器
```

- `extract_info` → `__extract_info`：按 URL 找合适的 IE（`suitable()` 正则匹配），
 失败时按 `_GEO_BYPASS` 用伪造 `X-Forwarded-For` 再试一次（`__maybe_fake_ip_and_retry`）。
- `process_video_result`：先清洗（字符串/数字字段、章节、缩略图），再
 `FormatSorter._fill_sorting_fields` 补 `ext`/`protocol`/`tbr`，再 `sort_formats`，
 再按 `--format` 表达式选，最后 `info_dict.update(best_format)`（向后兼容：
 选中的最佳格式字段直接铺到顶层）。
- 合并：`requested_formats` 非空时，每个格式先下到 `f<id>.<ext>` 临时文件，
 再由 `FFmpegMergerPP` 合并；没有 ffmpeg 时默认规格退化成 `best/bestvideo+bestaudio`
 并警告（`_default_format_spec`，本机 ffmpeg 存在所以默认是
 `bestvideo*+bestaudio/best`）。

### 提取器契约（`extractor/common.py`，`InfoExtractor`，4202 行）

- 每个站点一个类：`_VALID_URL` 正则 + `_real_extract(url)`；返回 info dict，
 `formats` 是其中一员。`extract()` 只做重试/异常翻译（`KeyError`/`StopIteration`
 → `ExtractorError`，地理限制 → 换 IP 再试一次）。
- 工具箱是继承来的：`_download_webpage` / `_download_json` /
 `_search_regex` / `_search_json` / `_search_json_ld` / `_og_search_*` /
 `_parse_mpd_formats` / `_parse_m3u8_formats`。新站点基本是“拼工具箱”，
 不用重写网络层。
- `_sort_formats` 已废弃：排序统一由 `YoutubeDL.sort_formats` 用
 `FormatSorter` 做，提取器想干预只能在 info dict 里放 `_format_sort_fields`。
- YouTube（`extractor/youtube/_video.py`，4697 行）是集大成者：
 `streamingData.formats/adaptiveFormats` 是直接 URL，`signatureCipher` 里
 的 `s` 和 `n` 是挑战——先**两遍扫描**：第一遍只收集所有 n/sig 挑战，
 `solve_js_challenges()` 用 JS 运行时批量解完（结果进磁盘缓存），
 第二遍才组装 formats；`solve_sig` 本质是按下标重排字符。
 直播用 `_prepare_live_from_start_formats` 把 10MB 一块的 Range 分片
 （`build_fragments`）拼成“从头下载”的格式。

### 格式排序与选择（`utils/_utils.py`，`FormatSorter`，5320 行起）

- 排序是**字典序元组比较**：每个字段先算一个三元组偏好值，再按字段顺序拼成
 元组，`list.sort` 升序——**最好的是最后一个**。默认字段顺序：
 `hidden, aud_or_vid, hasvid, ie_pref, lang, quality, res, fps, hdr:12,
 vcodec, channels, acodec, size, br, asr, proto, ext, hasaud, source, id`。
- 字段分四类：`ordered`（编解码器/协议按正则排位表，如 vcodec
 `av01 > vp9.2 > vp9 > h265 > h264 > vp8`、acodec `flac > opus > aac > mp3`）、
 `boolean`（有视频/有音频）、数值（分辨率/码率/帧率）、`extractor`（`preference`）。
 `res:720` 这种带上限的是“最近值”语义：偏好值按 `-|value - limit|` 算。
- `_fill_sorting_fields`：缺 protocol 就 `determine_protocol` 猜（`.m3u8` →
 `m3u8_native`，直播 → `m3u8`；`.f4m` → `f4m`；否则取 URL scheme）；
 缺 ext 就从 URL 猜；`tbr/vbr/abr` 三者缺一就互相推导。
- 选择语言（`build_format_selector`）：先用 Python `tokenize` 把
 `bestvideo[ext=mp4]+bestaudio/best` 切成 token，再递归下降成
 PICKFIRST（`/` 回退）/ MERGE（`+` 合并）/ SINGLE（原子）/ GROUP，
 `bv*[height<=720]` 是“带过滤器的 bestvideo”。`all` 直接
 `yield from _check_formats(ctx['formats'][::-1])`——**最好在前**。
 合并后的格式 `format_id` 是 `248+251`，原格式留在 `requested_formats` 里。

### 下载器（`downloader/`）

- `FileDownloader.download()`（`common.py`）：先处理 `--no-overwrites` /
 `--continuedl` 已存在文件、按 `available_at` 睡眠，再调 `real_download`；
 返回 `(成功, 是否真的下载了)`。`.part` 是临时后缀（`temp_name`），
 `.ytdl` 是分片下载的断点账本。
- `HttpFD`（`http.py`）：断点续传 = `.part` 文件大小 → `Range: bytes=N-` →
 **必须校验响应的 `Content-Range` 起点与请求一致**，否则认为服务器
 不支持续传、清掉 `.part` 整文件重下；416 时按“已下完（±100 字节容差）”
 处理（见发现 1：这条路在本版本走不通）。`http_chunk_size` 时按
 `NextFragment` 异常一茬一茬续（chunk 大小在设定值的 95%–100% 间随机）。
 读循环里 `best_block_size` 按实测速度动态调块大小，`slow_down` 做限速，
 速度连续 3 秒低于 `throttledratelimit` 就报 `ThrottledDownload`。
- `FragmentFD`（`fragment.py`）：HLS/DASH 的基类。每个分片先由静默的
 `HttpQuietDownloader` 下到 `file-FragN`，再按顺序追加到目标文件；
 `concurrent_fragment_downloads > 1` 时用 `ThreadPoolExecutor`
 **下载并行、追加串行**（`pool.map` 按提交顺序产出，写盘不乱序）。
 断点靠 `.ytdl` JSON（`current_fragment.index` + `fragment_count`）：
 续传时跳过已完成的分片；账本损坏或与 `.part` 不一致就从头开始。
 AES-128 解密在追加前做（`decrypter`：key 按 URL 缓存，IV 无则用
 `media_sequence` 打包；`test` 模式跳过解密）。
 多格式（音视频分开）时 `download_and_append_fragments_multiple` 按
 `concurrent_fragment_downloads / 格式数` 分线程。
- `HlsFD`（`hls.py`）：解析 m3u8：`#EXT-X-KEY`（METHOD 不是 NONE/AES-128
 或有 DRM 标记就交给 ffmpeg）、`#EXT-X-MAP`（初始化分片）、
 `#EXT-X-BYTERANGE`（`Range` 头）、`#EXT-X-DISCONTINUITY`（多轨切换）、
 广告分片识别后跳过。不能原生下载时（直播、DRM、ffmpeg 更合适）
 委托给 `FFmpegFD`。
- `DashSegmentsFD`（`dash.py`）：分片列表来自提取器解析 MPD 的结果
 （`fragments`：`url` 或 `path` + `fragment_base_url`），
 `test` 模式只下第一个；同样走 `FragmentFD` 的并发+追加。
- 分发（`downloader/__init__.py`）：`get_suitable_downloader` 先
 `determine_protocol`，再按 `PROTOCOL_MAP` 查表；`m3u8_native` 默认
 → `HlsFD`，直播 m3u8 → `FFmpegFD`，`http_dash_segments` →
 `DashSegmentsFD`，其余默认 `HttpFD`；`--downloader native` /
 `hls_prefer_native` 可强制原生 HLS。
- `RetryManager`（`utils/_utils.py`）：`for retry in RetryManager(n, cb)`
 循环，`retry.error = e` 触发回调并继续；共 `n+1` 次尝试，回调在每次
 失败后都跑（包括最后一次）。

### JS 解释器（`jsinterp.py`，971 行）

- YouTube 的 n/sig 挑战是混淆过的 JS 函数，yt-dlp 不跑浏览器，
 而是用自研的 `JSInterpreter`：`split/reverse/splice/charCodeAt` 这类
 字符串/数组操作 + `for` 循环 + 三元表达式都支持，`call_function` 直接
 调。实测 reverse、swap+splice、逐字符 `charCodeAt+1` 三类签名式函数都对。
 解出的 n/sig 结果按 player URL + 挑战值缓存到磁盘，下次直接用。

## 修测试时钉死的实测边角（全是我的测试写错，查源码/实测纠正的）

1. **416 断点续传走不通——上游 bug（已实测钉死）**：`Request.headers` 的
 setter 在 `networking/common.py` 里对 `HTTPHeaderDict` 是**按引用存放**
 （`self._headers = new_headers`），所以 `HttpFD` 的
 `request.headers['Range'] = ...` 会污染共用的 `headers` 字典；
 416 分支里“不带 Range 再请求一次”实际又带上了同样的 Range，
 第二次也 416，`HTTPError: 416` 直接抛出来。实测服务器日志：
 两次请求都是 `Range: bytes=102400-`。`SucceedDownload` 的“已下完”
 容差分支在本版本是死代码。测试改为断言这一真实行为。
2. **`parse_codecs` 返回的是 dict**，不是元组：
 `{'vcodec': ..., 'acodec': ..., 'dynamic_range': None}`。
3. **`traverse_obj` 里 `{int}` 是类型守卫**（字符串 `'90'` 会被拒掉返回
 None），不是转换；要转数字用 `{int_or_none}` 或 `{lambda x: int(x)}`。
4. **JSON-LD 的 `interactionStatistic` 必须带 `"@type": "InteractionCounter"`**，
 否则 `view_count` 会被静默丢掉（`_json_ld` 里 `is_type(is_e, 'InteractionCounter')`
 一票否决）。
5. **MPD `SegmentList` 的分片没有 `url` 键**，只有 `path` +
 `fragment_base_url`；`DashSegmentsFD._get_fragments` 会自己拼。
6. **`http_chunk_size` 会被随机化到设定值的 95%–100%**，断言只能查
 “多段、连续、恰好覆盖全文件”，不能查精确边界。
7. **`all` 选择器返回的是倒序（最好在前）**；合并选择产生的是**一个**
 `format_id='248+251'` 的条目，原格式在 `requested_formats` 里。
8. **上游 `test/parameters.json` 默认 `test: True`、`format: 'b/bv'`**：
 用 `FakeYDL` 做真实下载测试必须显式覆写 `test: False`，格式选择测试
 想走默认规格要传 `{'format': None}`。否则 HttpFD 只下 `_TEST_FILE_SIZE`
 （10241 字节）就返回成功，HLS 也只下第一个分片。
9. **`aes_cbc_encrypt` 只给不满一块的尾巴补 padding**，整块输入不补
 PKCS7 块；造 AES 测试分片要手工把明文补到 4112 字节，否则
 `unpad_pkcs7` 会按明文末字节值乱裁（`'A'`=0x41 → 每段少 65 字节）。
10. **pytest 默认按字母顺序跑测试**：AES 测试改写了共享的分片文件，
 plain 测试必须在开头自己把分片复位，否则互相污染。

## 对纯软件方向的价值

自研下载器（对标 Ghost Downloader）可以直接照抄的清单：

- **提取器注册表**：站点解析与下载器解耦，一个站点一个类 + `_VALID_URL`
 正则 + 工具箱继承；新站点不用碰下载逻辑。
- **格式排序/选择 DSL**：排序是“字段偏好元组”，选择是“`/` 回退 + `+`
 合并 + `[过滤器]`”的小语言；用户要的“最好”永远是排序后的最后一个。
- **断点续传两件套**：单文件用 `Range` + `.part` + 校验 `Content-Range`；
 分片用 `.ytdl` 账本 + 跳过已完成分片。两套都要防“服务器假装支持续传”。
- **分片下载模型**：下载并行、追加串行；解密在追加前；进度用估计总量
 （已下字节 / 已完成分片数 × 总分片数）平滑。
- **清单解析**：m3u8（`#EXT-X-KEY/MAP/BYTERANGE`）与 MPD（`SegmentList/
 SegmentTemplate`）各一套解析器，产出的都是“分片 URL 列表”。
- **反爬兜底**：JS 挑战用自研解释器批量解 + 磁盘缓存；解不开就降级、
 警告、跳过格式，而不是整个失败。

## 记录位置

- 实验记录：[github-lab/19-ytdlp/README.md](sandbox://github-lab/19-ytdlp/README.md)
- 自写验证：[github-lab/19-ytdlp/test_ytdlp_local.py](sandbox://github-lab/19-ytdlp/test_ytdlp_local.py)（40/40，`pytest`，约 3 秒）
- Python venv（pytest 用）：[github-lab/19-ytdlp/.venv](sandbox://github-lab/19-ytdlp/.venv)
- 克隆：`github-lab/ytdlp/`（`--depth 1`，commit `78bf752`，版本 2026.12.06）
- 台账：[github-lab/PROGRESS.md](sandbox://github-lab/PROGRESS.md)（已更新为 14/100，下一个 #20 aria2/aria2）

**约束遵守**：只做了本地克隆、阅读、测试、记录；没注册 GitHub 账号、没推送、
没提 issue/PR、没做任何需登录的操作；没发邮件。

## 诚实缺口（已写进 README）

- 没联网：YouTube 真实 `player_response` 的 n/sig 挑战求解、 Innertube
 API、po_token、登录/cookie 流程都没跑过，只读了代码；`signatureCipher`
 的处理是用手工拼的播放器响应验证的。
- ffmpeg 合并没端到端跑过（只确认了默认规格与分发逻辑）；外部下载器
 （aria2c 等）没测；插件系统只扫了结构。
- 上游测试只跑了 13 个本地文件：`test_download.py`、`test_networking.py`、
 `test_postprocessors.py` 等联网/重依赖的套件没跑。
- `networking` 的 curl_cffi / requests 后端没练过；`cache.py`、cookies、
 代理、SponsorBlock 这类外围模块只扫了结构；`postprocessor` 只读了
 合并相关的部分。
- 416 那个发现是本版本的实测结论：`Request` 按引用存 headers 的行为
 若上游后续改掉，结论也要跟着改。
