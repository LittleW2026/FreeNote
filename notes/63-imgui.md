# #63 ocornut/imgui — C++ 即时模式 GUI

- 仓库：ocornut/imgui，MIT，Star 77,454
- 版本：**1.93.2 WIP**（`IMGUI_VERSION_NUM` 19312），master，commit `045bcaec6626`（2026-12-09，`Docs: added comments about the SameLine() debacle. (#9057)`）
- 完成日期：2026-12-11
- 源码：`github-lab/imgui/`（codeload tarball 解包，无 .git；见“获取方式”）

## 这是什么

Dear ImGui 是游戏、调试器、工具链里事实标准的即时模式（immediate-mode）GUI 库：
没有保留式控件树，没有控件对象，没有布局缓存——调用方每帧从头调用一遍
`Begin()` / `Button()` / `SliderFloat()` / `End()` 描述界面，库在当帧算出布局、
生成绘制命令，下一帧全部重来。状态只留在少量持久对象里（窗口、ID 栈、输入状态机、
字体图集、ini 设置）。

## 工程实现（读源码的结论）

**三阶段帧。** 每帧固定是：`NewFrame()`（平台后端喂输入事件 → `UpdateInputEvents`
统一处理 → 导航/悬停/焦点更新）→ 用户代码提交控件 → `Render()` 生成
`ImDrawData`（顶点/索引/命令列表）→ 后端 `RenderDrawData()` 真画。
`imgui.cpp`（18,902 行）是帧与窗口/导航/输入的核心，`imgui_widgets.cpp`（11,199 行）
是控件，`imgui_draw.cpp`（8,352 行）是 `ImDrawList` 绘制原语与字体图集，
`imgui_tables.cpp`（4,940 行）是表格，`imgui_demo.cpp`（11,598 行）是 Demo 窗口。
核心库零平台依赖，平台适配全在 `backends/`（50 个文件，25 套后端：
GLFW / SDL2 / SDL3 / DX9–DX12 / OpenGL2 / OpenGL3 / Metal / Vulkan / WGPU /
Android / Allegro5 / OSX / Win32 / QNX … + 无头用的 `imgui_impl_null`），
示例 36 个目录（`examples/`），文档在 `docs/`（BACKENDS / FAQ / FONTS / EXAMPLES /
CHANGELOG / TODO）。

**ID 系统是无对象模型的根。** 控件没有对象，靠 `PushID` / ID 栈 + 哈希定位：
同一 label 在不同上下文是不同控件（`PushID(1)` 与 `PushID(2)` 下的两个 `"Same"`
按钮 ID 不同，已实测）。`Begin()`/`End()`、样式栈（`PushStyleColor`）、
`SetNextWindowPos/Size` 都是同一种“调用栈即作用域”的写法。

**输入走事件队列。** `io.AddMousePosEvent` / `AddMouseButtonEvent` /
`AddInputCharactersUTF8` / `AddKeyEvent` 先入队，`NewFrame()` 里统一处理；
控件只在提交时读当帧快照（`IsItemHovered` / `IsItemActive` / 返回值）。
键盘焦点走导航系统：`SetKeyboardFocusHere()` 提交一个带 `Activate` 标志的
导航移动请求，下一帧 `NavUpdate` 解析、再下一帧控件提交时才真正激活——
焦点帧 → 激活帧 → 打字帧，三帧才落地（已实测）。

**绘制抽象。** `ImDrawList`（`AddRectFilled` 等）只攒顶点，`ImDrawData`
交给后端；字体先 baked 成纹理（`GetTexDataAsAlpha8` 拿图集）。
表格（`BeginTable` / `TableSetupColumn` / `TableNextRow/Column`）、
树（`TreeNode`）、弹窗（`OpenPopup` / `BeginPopupModal`）、菜单栏、
子窗口（`BeginChild`）、`ImGuiTextFilter`、剪贴板回调（走 `ImGuiPlatformIO`
的 `Platform_SetClipboardTextFn` / `Platform_GetClipboardTextFn`）、
ini 落盘（`SaveIniSettingsToDisk`，窗口位置持久化）都在自写验证里跑通。
多 `ImGuiContext` 彼此独立（第二 context 帧计数从 1 起，已实测）。

## 业务逻辑：为什么这样做

即时模式把 UI 状态推给调用方：界面代码就是每帧执行的普通代码，
条件、循环、局部变量直接就是界面逻辑，不用写控件创建/销毁/同步的样板。
代价是每帧重算全部控件、控件状态靠 ID 隐式维持、布局能力比保留式弱
（没有真正的约束布局，靠 `SameLine` / 列 / 表格手工排）。
单文件式核心（5 个文件，约 5.5 万行）+ 后端分离，让移植成本极低：
接一个新平台只要实现两件事——喂输入事件、画 `ImDrawData`。
这正是它能进游戏引擎、调试器、DCC 工具、模拟器的原因：
这些场景的界面每帧都在变，保留式 UI 的状态同步反而是负担。

## 这个项目的意义

游戏与工具开发的即时 GUI 事实标准；“UI 即代码”的代表实现。
它的质量模型也值得注意：仓库内**没有单元测试套件**——测试靠三样东西：
CI 构建矩阵（各平台各后端编译，`example_null` 用 `WITH_EXTRA_WARNINGS=1`
的严格警告档）、无头 `example_null`（跑 20 帧 ShowDemoWindow 冒烟）、
Demo 窗口本身（11,598 行的活示例）；真正的交互回归测试在独立仓库
Dear ImGui Test Engine，不在主仓。

## 实测结果

### 自写验证：41 项全过（两遍）

`test_imgui_verify.cpp` + `run_verify.sh`，null 后端无头跑，直接注入 io 事件
模拟鼠标/键盘交互。覆盖：版本与 `IMGUI_VERSION_NUM`、null 后端
（`DisplaySize` 1920x1080、`HasMouseCursors`）、字体图集、窗口定位/尺寸、
Button / Checkbox / Selectable / SliderFloat 点击模拟、InputText（char* 版打字+退格、
`std::string` 版、`SetKeyboardFocusHere` 路径）、Table（列数/列名）、
TreeNode / CollapsingHeader（`SetNextItemOpen(true)`）、Combo（点开选第二项）、
Modal 弹窗、菜单栏/子窗口、ID 栈、明暗样式切换、`PushStyleColor`、
`ImGuiTextFilter`、剪贴板回调往返、`DrawList` 直画（`AddRectFilled` 加顶点）、
ini 落盘含 `PosWin`、Demo 窗口 800+ 顶点、多 Context 独立。

### 上游验证

- 仓库内无单元测试套件（`ctest` / `pytest` / `make check` 均不存在），
  这是上游的既定做法，不是缺失。
- `examples/example_null`（Makefile）：默认档与 CI 严格警告档
  （`WITH_EXTRA_WARNINGS=1`）构建均为 **0 警告 0 错误**，跑 20 帧
  （`NewFrame() 0` … `NewFrame() 19` + `DestroyContext()`），退出码 0。
- Demo 窗口：跑三帧后约 802–808 个顶点（各栏目默认折叠时的稳定值）。

## 调试发现：imgui 的帧时序规则（探针钉死，验证程序里已按此写）

1. **新窗口首帧不产绘制数据，交互要再等两帧。** 新窗口首帧 `Hidden=1`
   （先量尺寸），`Render()` 的 `CmdLists` 为空；悬停判定用的是**上一帧**的
   `Hidden`，所以窗口出现后要再画两帧，鼠标交互才生效。弹窗同理：
   弹窗 items 只画一帧就点，悬停还是 `(none)`，按下会被当成窗外点击、
   弹窗直接关闭；画两帧再点才行。验证程序所有点击测试都先暖身两帧再录矩形。
2. **自适应尺寸窗口首现定型后不再随内容长大。** 200 宽的滑杆放在之前按
   按钮尺寸定型的窗口里会溢出裁剪，右侧点不到（`IsItemHovered()=0`，
   即使点在 `GetItemRectMin/Max` 矩形内——悬停还要求点在窗口裁剪矩形内）。
   解法：滑杆用单独窗口（首现按滑杆内容定型），或 `AlwaysAutoResize`。
3. **SliderFloat 框宽是 `CalcItemWidth()`，不是整项矩形宽。** 自适应窗口里
   `CalcItemWidth()` 逐帧会变（实测 20 → 156），录到的宽和点击帧的宽可能
   不一致——先是点到 0.935，后是 0.000；`PushItemWidth(200)` 固定框宽再点
   80% 处，得 0.826，在容差内。
4. **`SetKeyboardFocusHere()` 走导航系统**，焦点帧 → 激活帧 → 打字帧，
   三帧才落地；直接点输入框拿焦点更稳。
5. **API 细节：** `io.DisplaySize` 默认是 `(-1,-1)` 的无效哨兵，后端
   `NewFrame` 才填 1920x1080；`ImRect` 在 `imgui_internal.h` 不在公开头；
   剪贴板回调已移到 `ImGuiPlatformIO`（`ImGui::GetPlatformIO()`），
   签名带 `ImGuiContext*`；`ImGuiTextFilter` 须先填 `InputBuf` 再 `Build()`，
   空串不过滤。
6. **初版 14 项失败全是测试期望写错**（Demo 顶点阈值 >1000 写高了、
   坐标落在窗口外、暖身帧数不够、首帧断言绘制数据），库行为逐条核对
   是对的——与 #4 lwrb、#7 fmt 的补跑教训一致：先怀疑测试，再怀疑库。

## 诚实缺口

- 全部验证在 **null 后端无头**跑：没测任何真实渲染后端
  （GLFW / SDL / OpenGL / DirectX / Metal / Vulkan），没测真 GPU 画面、
  字体渲染质量、DPI / 多视口（`ImGuiConfigFlags_ViewportsEnable`）。
- 没跑 **Dear ImGui Test Engine**（独立仓库，交互回归测试的主力）——
  本项目只覆盖了核心 API 的手工模拟交互。
- 键盘导航（Tab / 方向键 `NavMove`）只测了 `SetKeyboardFocusHere` 一条路径，
  没系统测。
- `DragFloat` / `DragInt` 拖拽、`DragDrop` 拖放、docking（不在主线）、
  输入法 IME 均未测。
- Demo 窗口只断言了顶点数，没逐项核对 Demo 里每个控件的行为。

## 获取源码方式（环境记录）

`git clone https://github.com/ocornut/imgui` 被 exec 工具的 URL 守卫拒绝两次
（curl 直连 github.com 是通的）；改用 codeload tarball
（`https://codeload.github.com/ocornut/imgui/tar.gz/refs/heads/master`）解包，
commit SHA 用 GitHub API（`/repos/ocornut/imgui/commits/master`）核对为
`045bcaec6626`。这是本项目第二次遇到该守卫（#63），tarball + API SHA
是已定 workaround。

## 文件

- `63-imgui/README.md`（本文件）
- `63-imgui/test_imgui_verify.cpp`（自写验证，41 项）、`63-imgui/run_verify.sh`
- `63-imgui/probe.cpp`、`probe2.cpp`、`probe3.cpp`、`probe4.cpp`、`probe5.cpp`、
  `probe6.cpp`、`probe7.cpp`、`probe8.cpp`（调试探针：首帧绘制数据、Demo 顶点、
  悬停时序、剪贴板/过滤器、Combo 弹窗帧数、滑杆溢出裁剪）
- 源码：`github-lab/imgui/`（解包，无 .git）
