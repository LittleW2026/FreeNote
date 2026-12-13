# #93 ImageMagick/ImageMagick（C 图像处理）

- 版本：7.1.2-38（`m4/version.m4`：major 7 / minor 1 / micro 2 / patchlevel 38，`magick_is_beta=y`），commit `c6056e13fc54bf29168b13464ec668e38b7372d6`（2026-12-11，"don't skip the delegate policy check"）
- 协议：ImageMagick License（宽松，类 Apache/BSD 路线：可商用、可闭源分发、与 GPLv3 兼容，但必须署名 + 附协议、不得用商标暗示背书）。自研工具若引用其代码需保留署名，学思路无碍。
- Star：18,060（队列核实值）
- 状态：**已完成并计入（2026-12-12 补跑）。进度 92/100 → 93/100。**

## 补跑实测（2026-12-12，统一批准后）

初版只做分析：克隆未过执行风险检查，未构建未跑测试。2026-12-12 11:09 统一批准 21 个补跑都跑后，按中量档最后一个补跑：

- 构建：复用克隆，`./configure --disable-docs --without-perl --without-magick-plus-plus && make -j2`，约 5 分半一次成功。产物 Q16-HDRI + OpenMP(4.5)，built-in delegates：bzlib、fontconfig、freetype、pangocairo、png、x、xml、zlib。本机缺 jpeg/tiff/webp 的 -dev 头文件，configure 自动关闭对应 coder（JPEG/TIFF/WEBP 均 no），未硬装。`-list format` 列出 267 行格式。
- 自写验证 `test_imagemagick_verify.sh`：**29 项全过、两次运行一致**（28 固定断言 + 1 条静默回退行为断言），3 个 delegate 条件项（jpg/tiff/webp）skip。分析阶段按文档推的期望（negate 青色像素、stream 240 字节等）全部与实测相符，未改期望。
- **实测发现的坑**：coder 缺失时 `magick red.png red.jpg`（或 .tiff）**不报错、退出码 0，静默把输入格式 PNG 的字节写进目标文件**。初版脚本只查退出码+文件非空，jpg/tiff 两项假通过；已修正脚本为必须验 `identify %m` 等于目标格式，并加一条断言钉死该回退行为。教训：管线工具的"成功"要验产物语义，不能只验退出码——这正是它"失败只能少显示"降级哲学的另一面，静默写错格式在生产管线里是真事故源。
- policy 补测：临时 policy.xml 禁 PNG coder 后写 PNG 被拒，exit 1，报错 `attempt to perform an operation not authorized by the security policy 'PNG'`，与源码分析一致。
- PixelCache 补测：`-limit memory 1MiB -limit map 1MiB` 下 2000x2000 plasma 生成+均值计算仍可完成（单线程约 34 秒），分级落盘路径走通（未直接观测临时文件，不声称见到 DiskCache 文件本身）。
- 上游 `make check` 全量 TAP：**TOTAL 117，PASS 110，SKIP 7，FAIL 0**。7 个跳过：cli-exif（JPEG coder 不可用）、cli-heic（AVIF）、cli-tiff（TIFF）、cli-uhdr/uhdr-encoder/uhdr-resize-filter（UHDR/JPEG）、resize-filter-pixels（需 Q16 非 HDRI 构建）——全是 delegate 缺失/构建变体，无真失败。

## 这是什么 / 业务逻辑

ImageMagick 是图像领域的"瑞士军刀 + 事实标准管线"：读入任意格式 → 统一内部像素表示 → 一串算子（resize/crop/composite/fx/色彩管理…）→ 写出任意格式。它被嵌进无数网站后端做缩略图、格式转换、水印，也被科研/医学/天文拿来处理大图。核心价值不是某个算法，而是**格式覆盖 × 算子覆盖 × 可脚本化管线**三者的乘积：用户写一条命令就能完成过去要拼三个工具的活。

规模（实测计数）：MagickCore 95 个 .c、MagickWand 23 个 .c、coders 146 个 .c，三者合计约 50.3 万行 C。tests/ 下 29 个 .tap（validate-* 系列 + cli-* 系列 + wandtest/drawtest）。

## 工程实现理解

### 三层架构：Core / Wand / CLI（+ Magick++ / PerlMagick）

- **MagickCore**：全部真活。`image.h` 的 `struct _Image` 是中心数据结构——一个巨型结构体装下 storage_class（Direct/Pseudo）、colorspace、compression、quality、orientation、columns/rows/depth、colormap、gamma、profiles、page（虚拟画布）、filter、gravity……以及 `previous/next` 双向链表指针（多帧/多图序列天然是链表）和 `signature` 魔数校验。设计取向很明确：**一个 Image 装一切状态，算子是自由函数**，不用对象封装换取 C ABI 稳定和跨语言绑定容易。
- **MagickWand**：面向应用的 C API 层（wand = 魔杖，`MagickWand` 句柄 + `MagickReadImage`/`MagickResizeImage` 这类动词函数），把 Core 的 ImageInfo/ExceptionInfo 样板藏起来。DrawingWand/PixelWand/PixelIterator 再拆子句柄。语言绑定（Magick.NET、wand-py 等）基本都绑这一层。
- **CLI**：`utilities/magick.c` 一张命令表（magick/convert/composite/identify/animate/compare/conjure/display/import/mogrify/montage/stream 共 12 个子命令，靠 argv[0]/argv[1] 分发，busybox 式多合一二进制）；`MagickWand/operation.c` + `wandcli.c` 把命令行解析成"图像栈 + 算子序列"执行——CLI 本质是 Wand 之上的一个解释器，`magick in.png -resize 50% -negate out.png` 就是栈式流水线。Magick++（C++ RAII 封装）和 PerlMagick 是同层绑定。

### 格式系统：coder 注册表 + delegate 外包

- 每个格式一个 `coders/*.c`，通过 `coders/coders-list.h` 的 `AddMagickCoder(NAME)` 宏清单静态注册（也可 `--with-modules` 做成动态模块）。注册项 `MagickInfo`（magick.h）= name/description/mime + **decoder/encoder 函数指针 + `magick` 嗅探函数**（按文件头魔数认格式，不靠扩展名）+ flags。146 个 coder 文件覆盖从 PNG/JPEG 到 DICOM、FITS、PSD、六进制 braille 的长尾。
- 自己不实现所有编解码：JPEG/PNG/TIFF/WebP/HEIC/JXL 等靠 **delegate**（外部库 libjpeg/libpng/libtiff…，configure 时 `--with-jpeg` 等逐个探测，缺 -dev 头文件自动关掉对应 coder）；PDF/PS/SVG 这类靠 delegate **外部程序**（Ghostscript/rsvg，`config/delegates.xml.in` 定义命令行模板）。这是它能"支持 200+ 格式"而不把自己撑爆的关键分工：**核心只维护统一像素模型与算子，格式脏活外包**。
- 代价也在这里：delegate 外部程序 + 任意格式解析 = 历史上著名的攻击面（ImageTragick）。所以它有独立的 **policy 系统**（见下）。

### 像素模型：Quantum × Channel × PixelCache

- **Quantum**：内部像素分量类型，编译期定深（Q8/Q16/Q32/Q64，默认 Q16）+ 可选 HDRI（浮点分量，可表示负值/超范围，内存翻倍）。`quantum.h` 用条件编译把 Quantum typedef 成整数或 double——**同一份源码、编译期选精度/内存权衡**，是 C 项目处理"精度 vs 性能"配置的典型手法。
- **Channel**：`pixel.h` 定义最多 64 通道（`MaxPixelChannels 64`，7.1.1-16 起 `--enable-64bit-channel-masks`），通道槽位按 colorspace 复用（0 号槽在 RGB 是 Red、在 CMYK 是 Cyan、在 Gray 是 Gray……），`PixelChannelMap` 做逻辑通道→物理槽位映射。多光谱（最高 64 波段）就是靠这个撑的。
- **PixelCache**（cache.c）：像素不保证在内存里。CacheType 有 Memory/Map（mmap）/Disk/Distributed 四档，资源限额（memory/map/disk/area/width/height 等）触发自动降级落盘，号称能处理 tera-pixel 图。算子通过 CacheView/Nexus 按行/块取像素，virtual pixel 策略处理越界采样。**这是它和 stb_image 那种"整图进内存"库的根本区别**：为大图和服务器限额场景设计。
- 并行：OpenMP 多线程（`--enable-openmp`）+ OpenCL 异构加速（accelerate.c）。

### 安全与资源治理：policy.xml

`policy.c` 的 PolicyDomain 分 Coder/Delegate/Filter/Path/Resource/System/Cache/Module 八域，`IsRightsAuthorized(domain, rights, pattern)` 做通配匹配；仓库自带 policy-open/limited/secure/websafe 四档模板。README 开头就警告部署前先定 policy。教训很直白：**一个能读任意格式、能调外部程序的工具，默认配置不等于安全配置**，把权限收口做成一等公民（而不是事后补丁）是它被大规模部署后学到的。

### 错误处理

`exception.h`：ExceptionInfo + 分级错误码（Warning 300 段 / Error 400 段 / FatalError 700 段，每段按来源细分 ResourceLimit/Type/Option/Delegate/CorruptImage/Policy…）。C 里没有异常，就用"每个函数带 ExceptionInfo* 出参 + 严重度分级"模拟，调用方决定警告是忽略还是升级。

### 构建

Autotools（configure.ac + m4/ 一堆宏），`./configure && make && make check`。configure 选项极多：quantum-depth、hdri、modules、openmp、security-policy、各 delegate 开关、zero-configuration（免安装自包含）等。测试是 TAP 风格：validate-*（validate.c 一个驱动跑 formats/colorspace/composite/convert/identify/import/magick/montage/stream/compare 全套校验）+ cli-* 场景脚本 + wandtest/drawtest 两个 C 程序。

## 为什么这样做 / 意义

ImageMagick 的护城河是**长尾覆盖的复利**：每多一个 coder、一个算子，管线能表达的任务就多一截，三十年攒下来成了"图像处理先想它"的默认选项。工程上最值得学的是三件事：(1) 统一内部表示 + 注册表式格式插件，让 N 格式 × M 算子从 N×M 降到 N+M；(2) delegate 分工——核心不重造编解码轮子；(3) PixelCache 的分级存储 + policy 资源限额，为"服务器上处理不可信大图"这个真实场景兜底。对自研纯软件工具的启示：如果做下载器/转换器这类工具，格式/协议插件注册表 + 统一内部模型 + 资源限额与权限收口，是可以直接借的骨架。

## 诚实缺口

- JPEG/TIFF/WebP/HEIC/UHDR 等 delegate 编解码未实测（本机缺 -dev 头文件，coder 未构建）；PDF/PS/SVG 外部程序 delegate（gs/rsvg）本机没有，未测。
- 只测了 Q16 HDRI 默认构建；Q8 非 HDRI、--with-modules 动态 coder、OpenCL 加速未测（resize-filter-pixels 上游测试因此 skip）。
- PixelCache 只验证了小限额下大图可完成，未直接观测 DiskCache 临时文件与 Distributed 档。
- coders 146 个 .c 是文件数，不等于启用格式数（delegate 缺失的被 configure 关掉；本机 `-list format` 267 行含别名与伪格式）。
- 性能未测（单线程限流跑的测试，数字不代表吞吐）。

## 补跑清单（已执行完毕，2026-12-12）

1. ~~复用克隆构建~~ 已做：configure 裁剪版 + make -j2 一次成功。
2. ~~自写验证~~ 已跑：29 过、3 delegate skip，两次一致；脚本 delegate 段已修正为验 %m。
3. ~~make check 全量 TAP~~ 已跑：110 通过、7 跳过、0 失败。
4. ~~补测点~~ policy 拒绝与小限额落盘已测；Q8 非 HDRI 对照未做（缺口已记）。
5. ~~台账~~ PROGRESS.md 93/100、未计入清单去掉 #93 变 7 个、lab README #93 行改已完成。
