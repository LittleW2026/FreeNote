# #61 opencv/opencv —— 已完成（2026-12-12 补跑计入，96/100）

- **仓库**：opencv/opencv，Apache-2.0，Star 91,970（队列 2026-12-11 核实）
- **版本**：**5.2.0-dev**（5.x 主线），master 快照，commit `4071f77`（2026-12-11，"Fix FFT shift for odd-sized inputs in phaseCorrelateIterative (#31191)"）
- **状态**：2026-12-11 分析完成、验证被执行风险检查拦住未计入；2026-12-12 统一批准 21 个补跑后完成实测，**已计入，进度 95/100 → 96/100**。
- **克隆**：`github-lab/opencv/`（`--depth 1`，commit `4071f77`，未改克隆内任何文件）
- **构建**：`~/tmp-build/opencv-build`，`BUILD_LIST=core,imgproc,imgcodecs,calib,features,flann,videoio`（cmake 自动带上依赖 geometry/objdetect/stereo），关 FFmpeg/GTK/Qt/TBB/OpenMP/IPP/OpenCL/Python/Java，`-O1`、`-j2`，库约 14 分钟建完；并行后端 pthreads（与分析一致）。测试目标另需 highgui+ts：ts 依赖 highgui，且首次配置缓存的 `BUILD_opencv_highgui/ts=OFF` 须显式 `-D...=ON` 才生效（只改 BUILD_LIST 不够）。
- **实验记录**：自写验证 `61-opencv/test_opencv_verify.cpp`，**35/35 全过、两次一致**

## 理解总结

OpenCV 是开源计算机视觉库：**“图像就是数组，视觉就是数组上的算法”**。它不提供某个单一功能，而是一整套从像素进来到语义出去的流水线——读图/视频 → 矩阵运算 → 滤波/几何变换 → 特征/标定/跟踪 → 推理。5.x 是当前主线；4.x 自 2026-12-08 起不再接受新补丁（只剩关键安全修复），所有工作都去 5.x——这一点写进了仓库根目录的 `AGENTS.md`（连同 AI 贡献政策：禁止全自主在 GitHub 上开 issue/PR、AI 内容必须标注、PR 必须人类审过才能 ready）。

### 一、核心货币：`cv::Mat`——引用计数的数组

`modules/core/include/opencv2/core/mat.hpp`（4,337 行），`class Mat` 在 957 行起：

- **Mat 是“头 + 共享数据”**。头里只有维度（`MatSize size`）、类型（`flags`，含深度+通道数）、步长（`step`）、数据指针（`uchar* data`）和指向引用计数块的 `UMatData* u`（`UMatData` 的 `refcount` 在 732 行附近）。赋值、传参、函数返回都是**浅拷贝**：只复制头、引用计数 +1，像素数据不动；`clone()` / `copyTo()` 才是深拷贝；ROI（`mat(rect)`）只是换了 `data` 起始指针和 `step`，不拷贝像素。
- 这就是 OpenCV 能处理大图像还不慢的根源：**大对象到处传，代价只是一个头**。代价是使用者必须理解“改一个 Mat 会影响所有共享它的 Mat”，以及 `Mat::create` 的“按需分配、尺寸类型不变则复用”语义。
- `Matx` 是编译期定长的小矩阵（2x2、3x3 之类），放栈上，给相机内参、旋转矩阵这种小量准备的；`Vec` / `Point` / `Rect` / `Scalar` 是一组轻量值类型。
- `InputArray` / `OutputArray` 是代理类型：函数参数写 `InputArray` 就能同时接 `Mat`、`vector<Point>`、`UMat`，是 API 统一的手段。

### 二、同一套算法，两条执行路径：`Mat`（CPU）与 `UMat`（OpenCL）

`UMat`（mat.hpp 2882 行起）是 **T-API（透明 API）** 的载体：同一份算法代码，传 `Mat` 走 CPU 实现，传 `UMat` 走 OpenCL 内核——函数内部按 `InputArray` 的实际类型分发。`ocl.hpp` 里有 `haveOpenCL()` / `useOpenCL()` 开关、`ocl::Context` / `ocl::Kernel` / `KernelArg`，以及 `convertFromBuffer` / `convertFromImage`（把 OpenCL 的 `cl_mem` 零拷贝包进 `UMat`）。

这是一种很务实的异构设计：**不强迫用户写两份代码**，加速与否由数据类型决定；代价是 CPU 与 GPU 之间的数据搬运是隐式的（第一次访问触发同步），写的人要清楚哪一步在搬数据。

CUDA 是另一条线（`modules/core/src/cuda/`，`GpuMat`），与 UMat 并列，不走 T-API。

### 三、并行：`parallel_for_` + 可插拔后端

`modules/core/include/opencv2/core/utility.hpp` 690 行起：`ParallelLoopBody`（抽象基类，只有一个 `operator()(const Range&)`）+ `parallel_for_(range, body, nstripes)`。算法层只管“把任务切成若干 Range”，**线程怎么来由后端决定**。

后端是可插拔的（`modules/core/include/opencv2/core/parallel/parallel_backend.hpp` 的 `ParallelForAPI` 抽象 + `modules/core/src/parallel/registry_parallel.impl.hpp` 的注册表）：

- 编译期优先级写在 `modules/core/src/parallel/parallel.cpp` 139–149 行：**TBB > HPX > OpenMP > GCD > WinRT Concurrency > MS Concurrency > pthreads**；
- CMake 选项：`WITH_TBB` 默认 OFF、`WITH_OPENMP` 默认 OFF、`WITH_PTHREADS_PF` 默认 ON——也就是说**默认构建用 pthreads 后端**；
- 另有动态插件后端（oneTBB / TBB / OpenMP 插件，运行时加载），`setParallelForBackend(name)` 可以在运行时换后端。
- `modules/core/src/parallel/` 里有 `parallel_tbb.cpp`、`parallel_openmp.cpp`、`parallel.cpp`（pthreads 实现）等。

### 四、SIMD：写一次算法，编译出多份实现，运行时挑

这是 OpenCV 性能的另一根支柱，分三层：

1. **universal intrinsics**（`modules/core/include/opencv2/core/simd_intrinsics.hpp`）：一套与指令集无关的 SIMD 内建函数抽象（`v_load`、`v_add`、`v_mul`……），算法用它写；
2. **`.dispatch.cpp` + `.simd.hpp` 文件对**：同一个算法源文件按 `CV_CPU_DISPATCH` 宏（`modules/core/include/opencv2/core/cv_cpu_dispatch.h`，`CV_CPU_DISPATCH(fn, ...)` 把调用展开成“按当前 CPU 能力选 SSE2/AVX2/AVX512/NEON……实现”的链）编译出多份目标文件，运行时按 CPUID 选最快的一份。imgproc 里到处是这种文件对（`box_filter.dispatch.cpp` + `box_filter.simd.hpp`、`color_rgb.dispatch.cpp` + `color_rgb.simd.hpp`……）；
3. **HAL 层**（`hal/` 目录）：平台相关的加速替换——ARM 用 carotene / kleidicv，x86 用 IPP（`hal/ipp/`，`3rdparty/ippicv/`），RISC-V 用 `hal/riscv-rvv/`，高通 FastCV（`hal/fastcv/`）等。算法先问 HAL 有没有更快实现，没有再走通用路径。

三层合起来就是 OpenCV 的性能观：**算法写一次，优化按“通用 SIMD → 平台 HAL → GPU（UMat/CUDA）”逐级下沉**，调用方不用改代码。

### 五、模块分工（`modules/`，22 个目录，约 107 万行 C/C++）

模块由 `ocv_glob_modules` 自动发现（`modules/CMakeLists.txt`），`BUILD_LIST` 可裁剪只编指定模块——这是它能进嵌入式/移动端的前提。

| 模块 | 内容 |
| --- | --- |
| `core` | Mat/UMat、并行、SIMD、OpenCL、FileStorage 持久化、随机数、LAPACK（GEMM/solve/SVD）、DFT/DCT、kmeans、PCA |
| `imgproc` | 图像处理本体：滤波（filter2D、GaussianBlur、medianBlur、bilateralFilter）、形态学、几何变换（resize、warpAffine、remap）、颜色转换（cvtColor，HSV/Lab/YUV/Oklab）、边缘（Canny、Sobel、Laplacian）、直方图、轮廓（findContours）、Hough、距离变换、连通域、CLAHE、去马赛克 |
| `imgcodecs` | 编解码器注册表（`grfmt_*`：BMP/PNG/JPEG/TIFF/WebP/EXR/HDR/GIF/PAM/PFM/Sunras/AVIF/JPEG2000/JPEG-XL/GDAL/DICOM），`imread` / `imwrite` / `imdecode` |
| `calib`（calib3d） | 相机标定 `calibrateCamera`、solvePnP、立体标定/矫正、本质/基础矩阵、鱼眼、Charuco、多视图标定 |
| `features`（features2d） | SIFT / ORB / AKAZE / BRISK / FAST / GFTT / MSER、描述子匹配（BFMatcher、FlannBasedMatcher）、较新的学习型特征 ALIKED / XFeat |
| `flann` | 近似最近邻：KD-tree、KMeans、LSH |
| `video` | 光流（Lucas-Kanade 金字塔、Farneback、DIS、VariationalRefinement）、背景减除（MOG2/KNN）、Kalman、CamShift、ECC |
| `videoio` | `VideoCapture` / `VideoWriter`，后端插件化：FFmpeg、GStreamer、V4L2、DirectShow、AVFoundation、MSMF、Aravis、librealsense 等（`CAP_*` 枚举） |
| `highgui` | 窗口后端插件化：Qt / GTK / Win32 / Cocoa / Wayland / framebuffer；`imshow` / `waitKey` |
| `dnn` | 推理引擎（见下） |
| `objdetect` | HOG、QRCodeDetector（含编码器）、BarcodeDetector、FaceDetectorYN / FaceRecognizerSF（YuNet / SFace）、ArUco、棋盘格检测 |
| `photo` | 去噪（fastNlMeans）、HDR（Debevec / Mertens）、inpaint、seamlessClone、色彩校正矩阵 CCM |
| `stitching` | 全景拼接整条管线 |
| `stereo` | 双目匹配（StereoBM / SGBM 从 calib3d 拆成的独立模块） |
| `geometry` | 2D/3D 几何（5.x 新模块） |
| `ptcloud` | 点云（5.x 新模块） |
| `ts` | 测试框架：`ts_gtest`（基于 GoogleTest 的封装）+ 性能测试 |
| `world` | 把所有模块打成一个 `opencv_world` 单库 |
| `java` / `js` / `python` / `objc` | 语言绑定（Python 绑定是自动生成的） |

值得注意的两处“减法”：

- **主仓模块表里没有 `ml`**（4.x 主仓有 ml，5.x 主仓里已无；传统机器学习训练功能不在 5.x 主仓，推理统一走 dnn）。
- **dnn 的公开导入入口只剩两个**：`readNetFromONNX`、`readNetFromTFLite`（`modules/dnn/include/opencv2/dnn/dnn.hpp` 1136、1234 行）。4.x 的 Caffe / TensorFlow / Darknet / Torch 导入器已不在公开 API 里——推理格式收敛到 ONNX（工业标准）+ TFLite（移动端）。

### 六、dnn：一个“够用的推理引擎”，不是训练框架

`modules/dnn/`：`Net` 类（dnn.hpp 565 行起）+ 层工厂（`layer_factory.cpp`）+ 图优化（`graph_simplifier.cpp`、`graph_fusion_*.cpp`：Attention 融合、QDQ 融合、Gemm 融合、RMSNorm 融合……）+ int8 量化层（`int8layers/`）+ KV cache 管理（`kv_cache_manager.cpp`，给 LLM 推理准备的）。

后端：自带 CPU 推理引擎（`ENGINE_OPENCV`，默认），可选 ONNX Runtime 包装（`ENGINE_ORT`，需 `WITH_ONNXRUNTIME=ON`）、OpenVINO（`net_openvino.cpp`）、CUDA（`cuda4dnn/`）、CANN（`net_cann.cpp`，华为昇腾）。**定位很清醒**：OpenCV 不做训练，只做“把训好的模型在各种硬件上跑起来”，图融合与量化就是它在这个定位上下的功夫。

### 七、测试：每模块一个 `opencv_test_<module>` 二进制

`modules/*/test/` 里是基于 `ts_gtest` 的测试；`ctest` 汇总。注意：**很多测试要 `opencv_extra` 仓库的测试数据**（图片/视频样本），主仓 `samples/data/` 里只有少量；没拉测试数据时一部分测试会失败或跳过，补跑时要把“缺数据”和“真失败”分开记。

### 对照

- vs #31 numpy：NumPy 是“数组计算”，OpenCV 的 Mat 是“带图像语义的数组 + 视觉算法库”——Mat 的引用计数浅拷贝、ROI、通道类型（`CV_8UC3` 这种“深度×通道”编码）都是为图像生的。
- vs #59 FFmpeg：FFmpeg 是“算音视频流”的库（解码/滤镜/转码）；OpenCV 的 videoio 拿 FFmpeg 当后端之一，核心是**逐帧的视觉处理**——FFmpeg 把帧吐出来，OpenCV 算帧。
- vs #60 SDL：SDL 是“把像素送上屏幕和音箱”的库，OpenCV 是“算像素”的库；两者经常一起出现（ffplay 就是 FFmpeg + SDL），但抽象层完全不同。
- vs #18 redis / #57 valkey：同样是“核心数据结构 + 围绕它的算法库”，只不过那里是内存键值，这里是图像矩阵；OpenCV 的并行/SIMD/HAL 三层加速，和 Valkey 换 hashtable/fbtree 的思路是同一类工程取舍——**先有收益论证，再有测试兜底**。
- vs #52 libzmq / #54 mosquitto：同样是“把平台差异抽象掉”，但 OpenCV 抽象的是计算（CPU/GPU/多核/SIMD），不是网络。

### 为什么它能成为事实标准

三点合起来：**Mat 让图像传递零拷贝**（浅拷贝 + 引用计数）→ **parallel_for_ + SIMD 分发 + HAL 让同一份算法代码吃遍多核/CPU 指令集/GPU** → **模块化 + BUILD_LIST + 语言绑定让它从服务器到手机都能裁剪部署**。再加上 25 年积累的算法覆盖面（从 Canny 到 SIFT 到 ONNX 推理），后来者很难在“广度 × 性能 × 可移植”三项上同时超过它。

## 自写验证（`61-opencv/test_opencv_verify.cpp`，35/35 全过、两次一致）

6 组（videoio 每帧一查，实际 35 项）：

1. **Mat 语义**：浅拷贝共享数据（改一份、另一份跟着变）、`clone()` 深拷贝隔离、ROI 不拷贝且写 ROI 影响原图、通道数与 `elemSize`、`Mat::eye`、连续内存 `isContinuous`。
2. **imgproc**：GaussianBlur 与手工 3×3 高斯核 `filter2D` 对照（NORM_INF 差 < 2）、`cvtColor` BGR→Gray 按 `0.114B + 0.587G + 0.299R` 公式对照、`resize` 双线性角点保持、`threshold` 二值化、`Canny` 纯色图无边缘/黑白分界有边缘。
3. **编解码往返**：`imwrite` PNG 再 `imread` 像素逐点一致（NORM_INF=0）；`imencode`/`imdecode` 内存往返一致。
4. **标定合成数据**：已知内参（fx=500）+ 零畸变生成 5 个位姿的棋盘格角点，`calibrateCamera` 重投影 RMS < 1px、反推 fx/cx 误差 < 5。
5. **特征**：合成图 ORB 检出关键点且描述子非空；两张平移 10px 的图 BFMatcher 匹配中位位移 ≈ 10px（容差 3）。
6. **videoio 图像序列**：写 5 张 PNG 帧，`VideoCapture` 以 `CAP_IMAGES` 读回 5 帧、每帧 B 通道值正确。

实测修正分析期三处写法（库没问题、测试代码的问题）：**5.x 已移除 4.x 的 `Mat_` 逗号初始化器**（`MatCommaInitializer_` 头文件里已无，改用小助手构造）；`Mat::eye` 返回 `MatExpr` 不能直接 `.at<>()`；`countNonZero` 只吃单通道（多通道比较结果要先 norm/拆通道）。另：`calib3d.hpp` 还 include `geometry.hpp` 与 `stereo.hpp`，手工编译时 include 路径要带上这两个模块。

## 上游测试（范围验证，无 opencv_extra 测试数据）

`OPENCV_TEST_DATA_PATH` 指向主仓 `samples/data`（只有少量样本）；真正的测试数据在独立仓库 `opencv_extra`，本次未拉（不访问外网）。失败分类如下，**几乎全是缺数据，不是库 bug**：

| 套件 | 通过 | 失败 | 说明 |
| --- | --- | --- | --- |
| opencv_test_core | 18,731 | 7 | 6 个 filestorage base64 读参考文件缺失、1 个 globbing 缺 `cv/` 目录 |
| opencv_test_imgproc | 2,190 | 247 | 绝大多数 "Can't find required data file"（lena/fruits 等）或空图断言；另 1 个 test_drawing 字体宽度 494 vs 期望 490±3，字体环境差异 |
| opencv_test_imgcodecs | 子集 27 | 子集 32 | 全量跑不完：Gif/WebP animation、imwritemulti 等测试在数据缺失、输入为空时**段错误**而非优雅失败；合成子集（Png_Encode/Params/Bool/invalid_key/Jpeg 质量/Png flags）27 过、32 失败全是缺数据文件 |
| opencv_test_calib | 32 | 21 | 失败全是缺数据的 regression 测试；`MultiViewTest.OneLineInitialGuess` 缺数据时 stack smashing 崩溃循环（刷了 234MB 日志），已排除后其余跑完 |
| opencv_test_features | 44 | 46 | 失败为缺数据（detectors_descriptors_evaluation 等） |

值得记的一点：**上游测试对缺数据不设防**——imgcodecs 多个 animation 测试和 calib 的 multiview 测试在数据文件缺失时不是 skip/FAIL，而是段错误/崩溃循环。跑 OpenCV 上游测试的前提是先备好 opencv_extra 数据。

## 诚实缺口

- 没拉 opencv_extra 测试数据：上游 imgproc/imgcodecs/calib/features 的数据依赖用例没真正跑过，只做了分类（缺数据 vs 真失败）；core 是唯一近乎全覆盖的套件（18,731/18,738）。
- 裁剪构建：dnn/video/photo/stitching/objdetect 等模块没编，dnn 推理、video 光流、highgui 窗口（无 GTK/Qt 后端）未实测；UMat/OpenCL 路径关掉了（WITH_OPENCL=OFF），T-API 只读了代码没跑。
- 只读了头文件与部分源文件：`matrix.cpp`、`parallel.cpp`、`mat.hpp`、`dnn.hpp` 等关键文件只读了声明与部分实现；`imgproc`、`dnn`、`calib` 的算法实现细节（滤波器 SIMD 内核、DNN 图融合、标定优化器）只扫过文件结构，没逐行读。
- 没核对 5.x 相对 4.x 的完整迁移清单（确认了 ml 模块不在主仓、dnn 导入入口收敛、4.x 停止接受补丁、Mat_ 逗号初始化器被移除这四点）。
- 性能数据未测（-O1 构建，测了也不代表真实性能）。

## 补跑记录（2026-12-12）

1. 配置：`cmake -S github-lab/opencv -B ~/tmp-build/opencv-build -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_FLAGS_RELEASE="-O1 -DNDEBUG" -DBUILD_LIST=core,imgproc,imgcodecs,calib,features,flann,videoio -DBUILD_TESTS=ON -DBUILD_PERF_TESTS=OFF -DBUILD_opencv_apps=OFF -DBUILD_EXAMPLES=OFF -DBUILD_JAVA=OFF -DBUILD_opencv_python3=OFF -DWITH_FFMPEG=OFF -DWITH_GTK=OFF -DWITH_QT=OFF -DWITH_TBB=OFF -DWITH_OPENMP=OFF -DWITH_IPP=OFF -DWITH_OPENCL=OFF`（关 IPP 避免联网下载 ippicv）。可选 apt 包一个没装，靠关后端绕过。
2. 构建：`cmake --build ~/tmp-build/opencv-build -j2`，约 14 分钟；内存可用最低约 200MB（AVX512 dispatch 文件），未 OOM。
3. 测试目标：补 `-DBUILD_LIST=...,highgui,ts -DBUILD_opencv_highgui=ON -DBUILD_opencv_ts=ON` 重新配置后建 `opencv_test_core/imgproc/imgcodecs/calib/features`（触发 core/imgproc 重编，约 23 分钟）。
4. 自写验证 35/35 两次一致；上游结果见上表。克隆 `opencv/` git status 干净；无 GitHub 登录操作、未发邮件。
