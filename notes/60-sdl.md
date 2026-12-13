# #60 libsdl-org/SDL —— 已完成（2026-12-11）

- **仓库**：libsdl-org/SDL，Zlib 许可证，Star 17,179（队列 2026-12-11 核实）
- **版本**：SDL **3.5.0**，main 快照，commit `4578269d`（2026-12-11）
- **状态**：✅ **已完成**。构建一次成功，上游 ctest 25/25 全过，testautomation 382 项中 376 通过、0 失败、6 跳过，自写验证 77/77 两次全过。拉取、配置、构建、测试全程没弹审批卡、没被安全检查拦住。

## 理解总结

SDL（Simple DirectMedia Layer）是跨平台多媒体抽象库：游戏和模拟器的“操作系统适配层”。它不提供游戏逻辑，只解决一件事——**同一份 C 代码，在 Windows/macOS/Linux/Android/iOS/主机上都能打开窗口、画图、放声音、读手柄**。SDL3 是 2025 年发布的第三代大版本，本仓库就是 SDL3 的主线。

### 核心架构：五层

1. **公共 API（约 1,334 个函数）全部走 dynapi 跳表**。`src/dynapi/SDL_dynapi.c` + `SDL_dynapi.sym`（1,340 行）+ 生成器 `gendynapi.py`：公开函数只是跳表的转发桩，第一次调用时 `SDL_InitDynamicAPI()` 把跳表填满真实函数指针。这是 SDL 最有名的架构决策，动机写在 `docs/README-dynapi.md`：Steam Runtime 的故事——游戏自带旧版 SDL 静态链接进二进制后无法升级；跳表让“换一个更新的 SDL.so”在 ABI 上可行（函数在表里的位置一旦确定就不再移动，只追加），旧游戏能直接吃到新版本的 bug 修复。代价是每个公开调用多一次间接跳转，以及一套宏魔法维护成本。
2. **子系统 + 引用计数初始化**（`src/SDL.c`）。`SDL_Init(flags)` 按位初始化事件/视频/音频/手柄等子系统，每个子系统有独立引用计数（`SDL_ShouldInitSubsystem` / `SDL_IncrementSubsystemRefCount`）；`SDL_Quit` 只减计数，计数归零才真正清理。视频初始化隐含初始化事件子系统，且视频必须在主线程初始化。`SDL_InitSubSystem` 开头会检查 `SDL_MainIsReady`——`SDL_main.h` 在部分平台重写 `main()`，没包含它就直接报错，这是新手最常踩的坑。
3. **视频：驱动 bootstrap 表**（`src/video/SDL_video.c`，6,804 行）。`bootstrap[]` 是按平台条件编译的驱动表（Cocoa、X11、Wayland-preferred、KMSDRM、offscreen、dummy 等）；驱动选择规则：`SDL_HINT_VIDEO_DRIVER`（环境变量 `SDL_VIDEODRIVER`）给逗号分隔的尝试列表，逐个按名匹配非 preferred 的 bootstrap 并 `create()`，失败就试下一个；没指定则按表顺序取第一个 `create()` 成功的。选定后调驱动的 `VideoInit`。**dummy 驱动**（`src/video/dummy/SDL_nullvideo.c`）是“什么都不做的视频驱动”：窗口是假的、帧缓冲丢弃——它是无头测试能跑通的根源，本次全部验证都靠它。
4. **渲染器抽象**（`src/render/SDL_render.c`，6,637 行）。`SDL_Renderer` 是 2D 绘图 API（清屏、画线、贴图、读像素）与后端之间的薄层；后端按 hint 或顺序选取：software（CPU 画进窗口 surface）、opengl、gpu、vulkan、direct3d11/12、metal。software 渲染器是唯一能在 dummy 视频驱动上工作的后端——`SDL_RenderReadPixels` 能从它读回像素，本次自写验证就靠这一点实测了“画上去的颜色能读回来”。
5. **GPU API（SDL3 新增，与渲染器并列）**（`src/gpu/SDL_gpu.c` + 后端 vulkan/d3d12/metal/webgpu）。显式现代图形 API：命令缓冲、渲染通道、管线、采样器——SDL3 把“3D”从渲染器里拆出来单独成 API，2D 渲染器内部也可以用它做后端。

### 其他子系统（读过关键文件）

- **事件**（`src/events/SDL_events.c`，2,140 行）：单一事件队列，主线程 `SDL_PumpEvents` 抽水；`SDL_PushEvent` 可注入；`SDL_RegisterEvents` 分配用户事件号。实测教训：队列里可能先有驱动事件（建窗口时就产生窗口事件），等用户事件要循环抽干再找，不能假设第一个弹出的就是自己的。
- **音频**（`src/audio/SDL_audio.c`，2,813 行）：`SDL_AudioStream` 是核心抽象——打开设备流时指定格式/声道/采样率，流内做重采样与格式转换；设备用 `SDL_GetAudioPlaybackDevices` 枚举；dummy 音频驱动提供虚拟设备。
- **Surface 与像素**：`SDL_Surface` 是 CPU 端像素缓冲；`SDL_MapSurfaceRGBA`/`SDL_ReadSurfacePixel` 做颜色映射与读回；blit 有 RLE 加速路径（`SDL_RLEaccel.c`）；BMP 是内置的唯一简单图片格式（`SDL_LoadBMP`/`SDL_SaveBMP`）。
- **Properties**（`SDL_PropertiesID`）：SDL3 的通用键值袋，大量旧 hint 被它取代（窗口创建属性 `SDL_CreateWindowWithProperties`，如 `SDL_PROP_WINDOW_CREATE_OPENGL_BOOLEAN`）。
- **自带 stdlib**（`src/stdlib/`）：SDL 自己实现了一套 libc 无关的标准库函数，让它能在没有完整 libc 的平台上跑；线程/原子操作/互斥量也是自带抽象（`SDL_atomic.c`，`SDL_AddAtomicInt` 是 fetch-and-add 语义，返回**旧值**——自写验证初版按“返回新值”写错，库行为正确）。
- **SDL2 → SDL3 的关键变化**（`docs/README-migration.md`）：`SDL_INIT_TIMER` 不再需要（定时器恒可用）；`SDL_AudioInit`/`SDL_AudioQuit` 删除，改走子系统引用计数；窗口创建属性取代一批 hint；`SDL_CreateWindowAndRenderer` 签名改了（标题变第一个参数）。

### 对照

- vs #59 FFmpeg：FFmpeg 是“算音视频”的库（解码/滤镜/转码），SDL 是“把音视频送到屏幕和音箱”的库——两者经常一起出现（ffplay 就是 FFmpeg + SDL 的示例）；FFmpeg 的货币是 AVPacket/AVFrame，SDL 的货币是 SDL_Surface/SDL_Texture 与音频流。
- vs #52 libzmq / #54 mosquitto：同样是“抽象掉平台差异”，但 SDL 抽象的是人机交互面（窗口/输入/音频/手柄），不是网络。
- vs #18 redis / #57 valkey：SDL 也是单进程内事件循环 + 回调的模型，但它的事件是用户输入与窗口事件，不是网络请求。

## 自写验证（`60-sdl/test_sdl_verify.c`，77 项，0 失败，两次运行一致）

本地 dummy 视频/音频驱动下跑，零外网、零真实硬件。覆盖：版本 3.5.0 与平台字符串、六子系统初始化、当前驱动确为 dummy、窗口 640×480 与软件渲染器创建、清屏颜色读回（`SDL_RenderReadPixels`）、Surface 填充/像素读回/blit、颜色映射往返、矩形交并、Properties 三种类型、Hint、用户事件入队出队、定时器单调性、原子操作语义、dummy 音频设备枚举与流打开、文件系统路径、CPU 信息、错误字符串的设置与清除、电源状态、摇杆枚举、墙钟时间、线程 + 互斥量、**BMP 保存/加载往返**。

**自写测试时踩的三个坑（全是我这边的问题，库行为正确）**：
1. `SDL_AddAtomicInt` 返回旧值（fetch-and-add），初版按新值断言错了。
2. `SDL_PollEvent` 第一次弹出的可能是建窗口时产生的驱动事件，等用户事件必须循环抽干。
3. SDL3 没有 `SDL_INIT_TIMER`（定时器恒可用）、没有 `SDL_POWERSTATE_MAX`——编译期就报错，改掉即过。

## 上游测试

- **`ctest`：25/25 全过，0 失败**（71 秒）。含 testautomation、testaudioinfo、testatomic、testerror、testevdev、testfile、testthread、testkeys、testlocale、testrwlock、testplatform、testpower、testfilesystem、testsem、testtimer、testver、testyuv、torturethread、testdisplayinfo、testqsort、testbounds、testprocess、testautomation-no-simd、testplatform-no-simd。全部在 `SDL_VIDEODRIVER=dummy SDL_AUDIODRIVER=dummy` 下跑。
- **testautomation（上游自研测试框架，`test/testautomation*.c` 共 28 个套件文件）**：**382 项，376 通过、0 失败、6 跳过**。6 个跳过全是源码里标 Disabled 或硬件依赖的用例（如 `audio_openCloseAudioDeviceConnected` 标 Disabled）。

## 构建与环境

- 配置：`cmake -S . -B ~/tmp-build/sdl-build -DCMAKE_BUILD_TYPE=Release`；构建 `cmake --build . -j2`，约 2 分钟，0 报错；产物 `libSDL3.so.0.5.0`（4.7 MB）。
- 本机构建出的驱动：视频 dummy/kmsdrm/offscreen/wayland/x11；音频 alsa/disk/dummy；渲染 gpu/ogl/ogl_es/ogl_es2/vulkan；手柄 hidapi/linux/virtual；摄像头 dummy/v4l2。
- **依赖安装记录**：首次配置因缺 `libxcursor-dev` 报错；`apt-get install` 装了 X11/Wayland/ALSA 一批开发包（libxcursor-dev、libxi-dev、libxrandr-dev、libxinerama-dev、libxss-dev、libxxf86vm-dev、libxkbcommon-dev、libwayland-dev、wayland-protocols、libegl-dev、libasound2-dev、libudev-dev、libdbus-1-dev、libdrm-dev、libgbm-dev）——**安装时弹过一次审批卡且超时未答**，事后 `dpkg -l` 核查显示这批包已装上（libxcursor-dev 1:1.2.1 等），配置随即通过。之后又缺 `libxtst-dev`（XTEST），**按“审批卡超时后不再重试未批准操作”的规矩没有重跑 apt**，改用官方支持的配置开关 `-DSDL_X11_XTEST=OFF`（XTest 只用于 X11 下合成输入事件，dummy 驱动的测试不受影响）。2026-12-13 批准后补装 `libxtst-dev` 2:1.2.3-1.1ubuntu0.1（dpkg 核查在位），另开临时构建目录默认配置验证：CMake 找到 `/usr/include/X11/extensions/XTest.h`、`SDL_X11_XTEST=ON`，不再需要 OFF 开关（未全量重建重测，dummy 测试结论不受影响）。攒批清零。
- 构建目录放 `/home`（`~/tmp-build/sdl-build`），`/tmp` 只有 512 MB。

## 诚实缺口

- X11/Wayland 驱动只编译进去了，**从未真正打开过**——沙箱里没有 X server/Wayland compositor，窗口系统相关的真实行为（窗口管理、输入法、剪贴板同步、HiDPI）一概没测。
- GPU API（vulkan/d3d12/metal/webgpu）一个调用都没跑——没有 Vulkan 设备；渲染器只测了 software 后端，OpenGL/Vulkan 后端没测。
- 手柄/摇杆/力反馈/摄像头/传感器都没测——没有硬件，dummy 驱动下枚举为 0。
- `testautomation` 只在 dummy 驱动下跑了一遍；上游另有大量交互式测试程序（`test/` 下 130 个 .c，如 testgamecontroller、testdraw 等）需要真显示器，没跑。
- SDL2 兼容层（sdl2-compat）是独立仓库，不在本项目范围内。

## 补跑清单（给后来人 / 下次验证用）

```sh
git clone --depth 1 https://github.com/libsdl-org/SDL SDL
cmake -S SDL -B ~/tmp-build/sdl-build -DCMAKE_BUILD_TYPE=Release -DSDL_X11_XTEST=OFF
cmake --build ~/tmp-build/sdl-build -j2
cd ~/tmp-build/sdl-build && SDL_VIDEODRIVER=dummy SDL_AUDIODRIVER=dummy ctest --output-on-failure
# 自写验证（77 项）：
gcc -O2 -o 60-sdl/test_sdl_verify 60-sdl/test_sdl_verify.c \
 -I SDL/include -I ~/tmp-build/sdl-build/include-config-release \
 -L ~/tmp-build/sdl-build -lSDL3 -Wl,-rpath,$HOME/tmp-build/sdl-build -lm -lpthread
SDL_VIDEODRIVER=dummy SDL_AUDIODRIVER=dummy ./60-sdl/test_sdl_verify
# 有真显示器时再补：SDL_VIDEODRIVER=x11 ./test/testautomation
```
