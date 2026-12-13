# #62 raysan5/raylib —— 已完成（2026-12-11）

- **状态**：✅ **已完成**。构建、示例编译、自写验证、上游（无测试套件）均已实测。
- **版本**：master 快照，commit `4f1cc5e`（2026-12-11），raylib.h 自称 **6.5-dev**；Zlib 协议；Star 35,951（队列 2026-12-11 核实）。
- **实验记录**：`62-raylib/test_raylib_verify.c`（自写，60 项全过）；克隆在 `raylib/`（`--depth 1`，commit `4f1cc5e`）；Desktop 构建在 `~/tmp-build/raylib-build`，Memory（无头）构建在 `~/tmp-build/raylib-build-mem`。

## 理解总结

### 定位：一个 C99 写的“够用就好”的游戏编程库

raylib 的自我定位是“simple and easy-to-use library to enjoy videogames programming”，灵感来自 Borland BGI 图形库和 XNA 框架，主打**原型、工具、图形应用、嵌入式、教学**。它不是引擎（没有编辑器、没有场景图、没有 ECS），而是一层薄薄的“做游戏要用的东西全在这”的 C API：窗口、输入、2D/3D 绘制、纹理、字体、音频、模型。调用风格是直接的过程式：`InitWindow()` → `while (!WindowShouldClose()) { BeginDrawing(); ...; EndDrawing(); }`，没有对象、没有回调注册、没有隐藏状态机——状态全在 `CORE` 全局结构里。

规模：`src/` 本体约 **60,000 行**（不含 `external/` 约 210,000 行第三方），`raylib.h` 625 个 `RLAPI` 函数，`examples/` 227 个 `.c` 示例。整个库**零外部依赖**：所有第三方库都以单头文件/单源文件形式 vendored 在 `src/external/`。

### 模块分工：rcore 是骨架，其余是可裁剪的器官

| 模块 | 文件 | 行数 | 干什么 |
|---|---|---|---|
| core | `rcore.c` | 4,739 | 窗口、输入、主循环、时间、文件 IO；平台后端分发 |
| shapes | `rshapes.c` | 4,577 | 2D 基本图形绘制（矩形/圆/线/多边形） |
| textures | `rtextures.c` | 6,033 | Image（CPU 像素）↔ Texture（GPU）+ 图像处理 |
| text | `rtext.c` | 3,105 | 字体加载、字形图集、文本绘制 |
| models | `rmodels.c` | 7,427 | 网格生成、模型加载（glTF/OBJ/IQM/M3D/VOX）、3D 绘制 |
| audio | `raudio.c` | 2,942 | miniaudio 封装：Wave/Sound/MusicStream |
| rlgl | `rlgl.h` | 5,429 | OpenGL 抽象：render batch + 默认 shader + 矩阵栈 |
| raymath | `raymath.h` | 3,212 | 纯头文件数学：Vector2/3/4、Matrix、Quaternion |
| rcamera / rgestures | `rcamera.h` / `rgestures.h` | 562 / 555 | 相机系统、手势识别（头文件实现） |

`src/config.h` 里 `SUPPORT_MODULE_*` 开关可以把 rshapes/rtextures/rtext/rmodels/raudio 逐个裁掉（rcore + rlgl 是强制的）。这就是它能进嵌入式的原因：不要的功能编译期就消失。

### 平台层：rcore.c 是分发器，真正的平台代码在 src/platforms/

`rcore.c` 顶部用 `PLATFORM_*` 宏选择后端实现（`src/platforms/rcore_*.c`）：

- `PLATFORM_DESKTOP_GLFW`（默认）：bundled GLFW（`src/external/glfw/`），X11/Wayland
- `PLATFORM_DESKTOP_SDL` / `PLATFORM_DESKTOP_RGFW` / `PLATFORM_DESKTOP_WIN32`：同一套 API，换后端
- `PLATFORM_WEB`（Emscripten + GLFW）、`PLATFORM_DRM`（原生 DRM，无 X）、`PLATFORM_ANDROID`（NDK）
- `PLATFORM_MEMORY`：**无操作系统**，内存帧缓冲 + 软件渲染器

`InitWindow()` 的流程：打版本/平台日志 → 平台 `InitPlatform()`（建窗口、GL 上下文）→ `rlglInit()`（建 render batch、加载默认 shader）→ `LoadFontDefault()`（内嵌默认字体）→ `InitAudioDevice()` 是分开的。`EndDrawing()` 做三件事：`rlDrawRenderBatchActive()` 把攒了一帧的顶点一次性画掉 → 交换缓冲 → 轮询输入事件。主循环的节拍是 `WaitTime()`/目标帧率，不是忙等。

### rlgl：OpenGL 1.1 风格的即时模式门面 + 内部 render batch

`rlgl.h` 对外是一套老 OpenGL 风格的 API（`rlBegin(mode)` / `rlVertex3f()` / `rlColor4ub()` / `rlSetTexture()`），对内是一个**顶点批处理**：默认 8,192 个元素、256 个 draw call；所有 `DrawRectangle`/`DrawCircle`/`DrawTexture` 只是往 batch 里追加顶点，纹理或绘制模式一变就切一个 draw call，帧末一次性上传、一次性画完。默认 shader 的 attribute 名是写死的（`vertexPosition` / `vertexTexCoord` / `vertexNormal` / `vertexColor`），所有示例 shader 都按这个约定写。`GRAPHICS_API` 编译期可选 OpenGL 1.1 / 2.1 / 3.3 / 4.3 / ES 2.0 / ES 3.0 / Software，Desktop 默认 3.3。

### 软件渲染器 rlsw：官方的无头路径

`src/external/rlsw.h`（6,125 行）是一个**纯软件实现的 OpenGL 1.1 风格渲染器**：`glReadPixels` 等宏直接映射到 `swReadPixels`/`swCopyPixels`/`swGetTexImage`。`PLATFORM=Memory` 时 `GRAPHICS_API_OPENGL_SOFTWARE`，`InitWindow()` 不需要显示器、不需要 GPU，帧缓冲就是一块内存（`rcore_memory.c` 里 `rlCopyFramebuffer()` 拷进 `platform.pixels`）。这是本项目无头验证能跑通整条绘制管线的关键。

### Image（CPU）vs Texture（GPU）：两条货币

- `Image`：CPU 内存里的像素数组 + 格式枚举。解码靠 stb_image（PNG/JPG/BMP/GIF/QOI 等），写出靠 stb_image_write，缩放靠 stb_image_resize2；生成类 API（`GenImageColor/Checked/Gradient/PerlinNoise/Cellular`）是纯 CPU 算法。
- `Texture2D`：GPU 显存里的纹理。`LoadTextureFromImage()` 上传，`LoadImageFromScreen()` 读回（截图）。
- 字体：stb_truetype 把 TTF 光栅化成字形，`GenImageFontAtlas()` 用 stb_rect_pack 打包成一张图集纹理；默认字体是内嵌数据，`InitWindow()` 时自动加载。
- 音频：miniaudio（`ma_engine`/`ma_sound`），解码 wav（dr_wav）/mp3（dr_mp3）/flac（dr_flac）/ogg（stb_vorbis）/xm/mod（jar_xm/jar_mod）/qoa。
- 模型：glTF（cgltf）、OBJ（tinyobj_loader_c）、M3D（m3d.h）、VOX（vox_loader.h）、IQM；程序化网格用 par_shapes。`Mesh` 是 CPU 侧顶点数组 + VAO，`Model` 是 Mesh + Material + 骨骼。

### 对照

- vs #60 SDL：SDL 是“OS 适配层”（窗口/事件/音频/手柄全抽象，1,334 个 API 走 dynapi），raylib 是“游戏 API 层”（直接给你画矩形、放音乐、加载模型，窗口只是其中一小块）；SDL 的 dummy 驱动和 raylib 的 Memory 平台是同一思路的不同实现。
- vs #59 FFmpeg：FFmpeg 解码音视频流，raylib 的 videoio 式需求（播视频）不在它手里；raylib 只管“把像素画上屏”。
- vs #31 numpy / #61 opencv：raylib 的数学只是够用的线性代数（raymath 头文件），没有数值计算野心；它的核心是“交互循环 + 绘制”，不是“算”。

## 验证结果（全部本地、零外网）

### 构建：Desktop 平台（OpenGL 3.3，Release）

```sh
cmake -S . -B ~/tmp-build/raylib-build -DCMAKE_BUILD_TYPE=Release -DBUILD_EXAMPLES=ON
cmake --build ~/tmp-build/raylib-build -j4
```

- `libraylib.a` + **227 个示例可执行文件全部编译通过**（约 2.5 分钟），0 报错。示例即上游的“测试”：每个示例都是一段真实 API 调用，编译通过等于 API 表面全覆盖了一遍链接检查。
- 构建不需额外装包：X11/GL 开发包（`libx11-dev` 等）在 #60 SDL 时已装好；GLFW 是 bundled 的。

### 上游测试：ctest 是空壳——仓库根本没有测试

```sh
cd ~/tmp-build/raylib-build && ctest
# Test project ~/tmp-build/raylib-build
# No tests were found!!!
```

全仓库 grep 不到任何 `add_test()`，`enable_testing()` 只是空壳。队列建议的 `ctest` 在此项目**不适用**——raylib 的质量保证就是 227 个示例 + CI 编译矩阵（Linux/Windows/macOS/Web），没有单元测试套件。这是实测结论，不是没跑。

### Memory 平台构建（无头，软件渲染器）

```sh
cmake -S . -B ~/tmp-build/raylib-build-mem -DCMAKE_BUILD_TYPE=Release -DPLATFORM=Memory -DBUILD_EXAMPLES=OFF
cmake --build ~/tmp-build/raylib-build-mem -j4
# PLATFORM=PLATFORM_MEMORY, GRAPHICS=GRAPHICS_API_OPENGL_SOFTWARE, libraylib.a 一次通过
```

### 自写验证：60/60 全过（Memory 平台，无头真跑绘制管线）

`62-raylib/test_raylib_verify.c`，链接 Memory 平台的 `libraylib.a`：

```sh
gcc -O2 -o test_raylib_verify test_raylib_verify.c -I../raylib/src \
    -L$HOME/tmp-build/raylib-build-mem/raylib -lraylib -lm -lpthread -ldl
./test_raylib_verify   # ==== 60 passed, 0 failed ====
```

| 组 | 项数 | 覆盖 |
|---|---|---|
| 版本 | 2 | `RAYLIB_VERSION` 是 `6.5-dev` |
| raymath | 12 | 向量加/长度/距离、叉积/点积、矩阵乘/行列式、四元数旋转 90°、Vector2Angle、Clamp、Lerp |
| Color | 6 | RED 常量、ColorToInt/GetColor 往返、Normalize、AlphaBlend、Fade、ColorToHSV |
| Image CPU | 17 | GenImageColor、Crop、Flip、Invert、Grayscale、Checked、Gradient、ResizeNN、PNG 内存往返、QOI 文件往返 |
| 文件 IO | 7 | IsFileExtension、GetFileExtension、GetFileNameWithoutExt、Save/LoadFileData、Save/LoadFileText |
| 网格生成 | 4 | Cube 24 顶点/12 三角、Sphere、Plane 2×2（9 顶点/8 三角）、Torus |
| 窗口 + 绘制像素读回 | 7 | InitWindow 320×240、背景 RAYWHITE、红矩形像素、蓝圆心像素（`LoadImageFromScreen()` 读回） |
| 纹理 | 2 | LoadTextureFromImage、DrawTexture 后像素读回 |
| 3D | 2 | LoadModelFromMesh、DrawModel 立方体产出 5,402 个红像素 |
| 收尾 | 1 | CloseWindow |

- 音频设备无头下未就绪（ALSA 报错无声卡），是环境原因，**未计入失败**，只记了一条 INFO。
- 自写测试初期 8 处失败**全是我期望写错**，库行为正确，已逐条核对修正：RED 是 `(230,41,55)` 不是 `(255,0,0)`、BLUE 是 `(0,121,241)`、`GenImageChecked` 的 2×2 分块、`GenImageGradientLinear` 的 direction=0 才是竖直渐变（90 是水平）、`ColorAlphaBlend(dst, src, tint)` 里 src 不透明时直接取 src、`ExportImageToMemory` 只支持 `.png`。

### 两个实测发现（已定位到源码）

1. **版本号对不上**：`src/raylib.h` 自称 6.5-dev（`RAYLIB_VERSION_MAJOR 6 / MINOR 5`），但 `src/CMakeLists.txt` 的 `PROJECT_VERSION` 还是 **6.2.0**、`API_VERSION 620`；CHANGELOG 最新正式版是 6.2（2026-10-15）。CMake 产物版本号落后于头文件，soname 仍是 6.2。未提 issue。
2. **`ExportImageToMemory` 只支持 `.png`**（`rtextures.c` 里只有一个 `.png` 分支，`.qoi` 返回 NULL、size 0）；但 `ExportImage`（写文件）支持 `.qoi`，`LoadImageFromMemory` 也支持 `.qoi`。内存导出与文件导出支持的格式不对称，实测确认。

### 无头跑 Desktop 示例会段错误（环境触发，库的容错缺口）

无 DISPLAY 时跑 `examples/core_basic_window`：GLFW 初始化失败，raylib 只打 `WARNING: SYSTEM: Failed to initialize platform`，示例不检查 `IsWindowReady()` 就进主循环，`BeginDrawing()` 后**段错误（exit 139）**。`InitWindow()` 失败不 abort、`WindowShouldClose()` 在未初始化时返回 false，示例默认“一定有显示器”。Memory 平台是官方无头路径，Desktop 平台无头跑不是支持场景——记为容错缺口，未提 issue。

## 诚实缺口

- X11/Wayland 真实窗口、GPU 渲染、音频播放、手柄/摄像头都没实测（沙箱无显示器、声卡、硬件）；只测了 software 渲染器路径。
- 227 个示例只编译了，没逐个跑（跑需要显示器；无头跑 core_basic_window 会段错误，见上）。
- Web / Android / DRM / RGFW / SDL 平台没编；只编了 Desktop（GLFW）与 Memory。
- 3D 只画了一个立方体；模型文件加载（glTF/OBJ/IQM）没实测；音频只做到设备初始化失败，解码播放没测。
- 上游没有单元测试套件，`ctest` 永远是 0 个测试——本项目的“上游测试”一项天然缺失。

## 复现命令

```sh
# Desktop 构建 + 全部示例
cmake -S . -B ~/tmp-build/raylib-build -DCMAKE_BUILD_TYPE=Release -DBUILD_EXAMPLES=ON
cmake --build ~/tmp-build/raylib-build -j4
cd ~/tmp-build/raylib-build && ctest   # No tests were found（仓库无测试）

# Memory（无头）构建 + 自写验证
cmake -S . -B ~/tmp-build/raylib-build-mem -DCMAKE_BUILD_TYPE=Release -DPLATFORM=Memory -DBUILD_EXAMPLES=OFF
cmake --build ~/tmp-build/raylib-build-mem -j4
cd ~/github-lab/62-raylib
gcc -O2 -o test_raylib_verify test_raylib_verify.c -I../raylib/src \
    -L$HOME/tmp-build/raylib-build-mem/raylib -lraylib -lm -lpthread -ldl
./test_raylib_verify   # 60 passed, 0 failed
```
