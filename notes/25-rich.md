# #25 textualize/rich —— 已完成（2026-12-11 补跑通过）

> **状态（2026-12-11 补跑）**：按 #4/#7/#11/#14/#16/#20/#23 的已定先例重跑验证，
> 本次没弹审批卡、也没被安全检查拦住。**上游 `pytest tests/`：956 通过、25 跳过、0 失败
> （8.4 秒）；自写验证 `25-rich/test_rich_verify.py`：31 项全过。已满足计入标准，
> 台账（PROGRESS.md / lab README / 队列）由主 agent 统一改。**
>
> 补跑环境：`25-rich/.venv`（Python 3.12.3），`pip install -e .` 可编辑安装 rich 15.1.0
> （commit `3a109cc`），另装 pytest 9.2.0 及开发依赖 attrs / typing-extensions
> （`test_pretty.py` 需 `attr`，否则收集中断）。零联网运行。

## 基本信息

- 仓库：`textualize/rich`，MIT，Star **58,110**（2026-12-11 队列核实值）
- 版本：**15.1.0**（`pyproject.toml`），commit `3a109cc`（2026-11-07，Merge PR #4253 typing-updates）
- 语言：Python，`requires-python >= 3.10`；运行依赖只有两个：`markdown-it-py>=2.2.0`、`pygments>=2.13.0,<3.0.0`
- 包体：`rich/` 约 26,426 行（`console.py` 2,687 行最大，`progress.py` 1,709 行，`text.py` 1,347 行，
  `table.py` 1,005 行，`syntax.py` 975 行，`segment.py` 767 行，`style.py` 796 行，`color.py` 621 行，
  `live.py` 403 行，`cells.py` 352 行，`markup.py` 253 行，`measure.py` 151 行）
- 上游测试：`tests/` 68 个测试文件（未运行）

## 一句话

**Rich 不是“打印彩色文字的工具”，而是一套终端渲染操作系统——`Console` 是中央调度器，
`Segment`（一段带样式的文本）是唯一的渲染货币，`Text`（纯文本 + Span 样式区间）是可编辑的
中间表示，`__rich_console__`/`__rich_measure__`/`__rich__` 三协议把任何对象变成可渲染物，
`Measurement`（最小/最大宽度区间）驱动所有布局，`Live`/`Progress` 在同一套渲染管线上做
“原地重绘”，重活（语法高亮、Markdown）全部外包给 pygments / markdown-it-py。**

## 渲染管线（分层）

```
用户对象 / 字符串
  │  rich_cast()：递归调用 __rich__()，直到拿到 renderable；防无限循环（visited set + 哑属性探测）
  ▼
Console.render(renderable, options)          # console.py:1288
  │  __rich_console__(console, options) → 产出 Segment 流（可再递归 render 嵌套对象）
  │  字符串 → render_str()：markup 解析 → emoji 替换 → highlighter 着色 → Text
  ▼
Console.render_lines()                       # 切行 + 裁剪 + 补齐
  │  Segment.split_and_crop_lines(segments, max_width, pad, style)
  ▼
Console.print() → _buffer（Segment 列表）
  │  _check_buffer() → _write_buffer() → _render_buffer()：每个 Segment
  │  经 Style.render() 变成 "\x1b[<SGR>m<text>\x1b[0m"（链接再包 OSC 8）
  ▼
文件 / 终端 / Jupyter / 录制缓冲（record → export_text/html/svg）
```

关键设计：**渲染分两步走**——先把一切变成与终端无关的 `Segment` 流（纯数据），
最后一步才把样式翻译成 ANSI 转义序列。于是同一份渲染结果可以同时输出到终端、
HTML、SVG、纯文本，测试也可以只断言 Segment 而不用真的往终端写。

## 核心货币：Segment

`segment.py` 的 `Segment` 是 `NamedTuple(text, style=None, control=None)`：

- `cell_length`：控制段为 0，否则按 `cell_len(text)` 计终端格数（不是字符数）。
- `ControlType` 枚举 16 种控制码（BELL、CARRIAGE_RETURN、HOME、CLEAR、SHOW/HIDE_CURSOR、
  ENABLE/DISABLE_ALT_SCREEN、CURSOR_UP/DOWN/FORWARD/BACKWARD/MOVE_TO_COLUMN/MOVE_TO、
  ERASE_IN_LINE、SET_WINDOW_TITLE），控制段最终变成 ANSI 控制序列或 Win32 调用。
- `_split_cells`（`lru_cache(1024*16)`）：按格数把 Segment 切成两半，切中双宽字符时
  退化成空格——这是所有裁剪、换行、对齐的底层原语。
- 类方法全是“流变换”：`split_lines`、`split_and_crop_lines`、`adjust_line_length`、
  `get_line_length`/`get_shape`/`set_shape`、`align_top/bottom/middle`、
  `simplify`（合并相邻同样式段）、`strip_links`/`strip_styles`/`remove_color`、`divide`。
- `Segments` / `SegmentLines`：把 Segment 列表包成 renderable（`__rich_console__` 直接产出）。

## Text：纯文本 + Span 区间

`text.py` 的 `Text` 存两样东西：`_text: list[str]`（纯文本分片）和
`_spans: list[Span(start, end, style)]`（样式区间，`Span` 是 NamedTuple，带 `split/move/right_crop/extend`）。

- `render(console, end)`：把所有 Span 的起止点排成事件流（`(offset, leaving, style_id)`），
  用一个栈维护当前生效的样式集合，`Style.combine()` 合并栈顶样式，栈内容做缓存
  （`style_cache: dict[tuple[Style, ...], Style]`）——**样式区间重叠靠栈 + 合并解决，
  不是靠逐字符查表**。
- `__rich_console__`：先 `wrap()` 按宽度断行，再 `join("\n")`，最后 `render()`。
- `__rich_measure__`：最小宽度 = 最长单词的格数，最大宽度 = 最长行的格数——
  这就是 `Measurement` 的来源，布局全靠它。
- `wrap()` 用 `_wrap.divide_line()`：按 `\s*\S+\s*` 切词，词放不下就换行，
  超长词按 `chop_cells` 折行（`fold=True`）或裁掉。
- `stylize/highlight_regex/highlight_words`：往 `_spans` 里加区间；`append/append_text/
  append_tokens` 拼接时自动偏移区间；`copy_styles` 复制样式不复制文本。
- `from_markup` / `from_ansi`：markup 字符串和 ANSI 转义文本都能解析回 `Text`。

## Style：三态属性位 + 延迟算 ANSI

`style.py` 的 `Style` 用 `__slots__` 存：`_color`、`_bgcolor`、`_attributes`（位掩码）、
`_set_attributes`（哪些位被显式设置过）、`_link`、`_link_id`、`_ansi`（缓存的 SGR 串）、`_meta`。

- 13 个样式属性（bold/dim/italic/underline/blink/blink2/reverse/conceal/strike/
  underline2/frame/encircle/overline）各占一位，`_Bit` 描述符实现**三态**：
  设置了返回 True/False，没设置返回 None——合并时“后者显式设置的位才覆盖前者”，
  这是 `Style._add` 的核心：`new._attributes = (self._attributes & ~style._set_attributes) | (style._attributes & style._set_attributes)`。
- `parse()`（`lru_cache(4096)`）：空格分词解析 `"bold red on black"` 这种定义串，
  `on` 后跟背景色，`not` 后跟关闭的属性，`link` 后跟 URL；`normalize()` 把同义定义
  归一化成同一字符串。
- `_make_ansi_codes(color_system)`：属性位按 `_style_map`（0→"1" bold，1→"2" dim……）
  转 SGR 参数，颜色经 `Color.downgrade(color_system)` 降级后取码；结果缓存进 `_ansi`。
- `render(text)`：`"\x1b[{attrs}m{text}\x1b[0m"`；有链接时再包 OSC 8
  `"\x1b]8;id={link_id};{url}\x1b\\...\x1b]8;;\x1b\\"`。
- `combine/chain`：`sum(styles)`——`Style.__add__` 实际走 `_add`（`lru_cache(1024)`），
  带 link 的样式 `copy()` 时换新 `_link_id`（避免两个链接共用一个 id）。
- `get_html_style(theme)`：同一份 Style 还能出 CSS（`color: #hex` 等），
  `dim` 按 0.5 比例与背景色混合——**样式与输出后端解耦**。
- `StyleStack`：栈顶永远是“当前生效样式”，`push` 是 `栈顶 + 新样式`，主题切换就是换栈。

## Color：四种类型 + 降级

`color.py`：`ColorSystem`（STANDARD=1、EIGHT_BIT=2、WINDOWS=3、TRUECOLOR=4）、
`ColorType`（DEFAULT/STANDARD/EIGHT_BIT/TRUECOLOR/WINDOWS）。

- `Color` 是 NamedTuple（`name, type, number=None, triplet=None`）。
- `parse()`：`"default"`、ANSI 名字表（16 色 + 256 色名）、`#rrggbb`、`color(n)`、`r,g,b`
  四种写法；`get_ansi_codes(foreground)`：STANDARD → `30-37/90-97`（前景）/`40-47/100-107`，
  EIGHT_BIT → `38;5;n`，TRUECOLOR → `38;2;r;g;b`。
- `downgrade(system)`（`lru_cache(1024)`）：TRUECOLOR → 256 色时先转 HLS，
  饱和度 < 15% 走灰阶（16 / 231+gray / 231），否则按 6×6×6 色立方取最近；
  256 → 16 色按距离取最近标准色。**降级是“有损但确定”的，同一颜色在任何终端上
  都有定义良好的fallback**。
- `get_truecolor(theme)`：系统定义色按终端主题查 RGB 表，用于 HTML/SVG 导出。

## cells：终端格数不是字符数

`cells.py` 是全库最容易被低估的一层：终端里一个字符占 0/1/2 格（控制字符 0 格，
CJK 宽字符 2 格，组合字符、ZWJ 序列要特殊处理）。

- `get_character_cell_size()`：码点 < 32 或 0x7F–0xA0 → 0；否则在
  `_unicode_data/unicode{4..17}.py` 的宽度表（`CellTable`：`(start, end, width)` 区间表）
  上二分查找；超出表尾默认 1。
- `_cell_len()`：纯单宽文本直接 `len()`；无 ZWJ/VS16 时逐字符求和；有 ZWJ 时
  零宽连接符本身不占格，VS16（`\ufe0f`）把前一个字符变宽（`narrow_to_wide` 表）。
- `cell_len()`：短串（<512）走 `lru_cache(4096)` 的 `cached_cell_len`，
  长串直接算——缓存与内存的取舍写在文档里。
- `split_graphemes` / `chop_cells` / `set_cell_size`：按格数切分/截断/补齐字符串，
  是 `Text.wrap`、`Table`、`ProgressBar` 的底层。

## markup：正则 + 栈

`markup.py` 只有 253 行，`render(markup)` 是核心：

- `RE_TAGS = ((\\*)\[([a-z#/@][^[]*?)])`：`[red]`、`[bold red]`、`[link=url]`、`[/]`、`[@click(...)]`、
  转义 `\[` 都用一个正则扫出来；`_parse()` 产出 `(position, plain_text, Tag)` 三元组流。
- 开标签压栈 `(len(text), Tag)`；闭标签 `[/name]` 从栈顶往下找同名标签弹出，
  生成 `Span(start, 当前长度, 样式)`；`[/]` 弹最近一个；不匹配抛 `MarkupError`。
- `@` 开头的标签是**元数据标签**：参数用 `ast.literal_eval` 解析，变成
  `Style(meta={...})` 的 Span，供点击处理等扩展用（`Text.on()` 同理）。
- 未闭合的标签在最后统一收尾（栈里剩下的全部生成 Span 到文末）。
- 快捷路径：没有 `[` 的字符串直接走 emoji 替换，不进解析器。

## Console：调度器

`console.py` 的 `Console`（2,687 行）是中央调度器，`__init__` 近 40 个参数，
核心状态：`_color_system`、`_file`、`_lock`（`threading.RLock`，print 线程安全）、
`_theme_stack`（线程局部 `ConsoleThreadLocals`）、`_record_buffer`、`_live_stack`、
`_render_hooks`、`_buffer`（Segment 列表）。

- **尺寸探测**：显式 width/height → `COLUMNS`/`LINES` 环境变量 → `shutil.get_terminal_size`；
  Jupyter 时默认 115×100；`size`/`width`/`height` 是可写的 property。
- **颜色系统探测**：`_detect_color_system()`：`NO_COLOR` 环境变量 → 非终端 → `TERM`/`COLORTERM`
  → Windows legacy 检测；`force_terminal`/`no_color` 可覆盖。
- `options`：`ConsoleOptions`（`max_width`、`height`、`justify`、`overflow`、`no_wrap`、
  `markup`、`highlight` 等）是**不可变快照**，`update()`/`update_width()` 返回新对象——
  渲染时层层传 options，不改 Console 本身。
- `render()`：`rich_cast` → 有 `__rich_console__` 就调它，否则 str 走 `render_str`，
  否则抛 `NotRenderableError`；产出的 Segment 流里如果混进非 Segment 的 renderable，
  递归 `render()` 展开；`max_width < 1` 直接返回（防递归）。
- `render_lines()`：`render()` + 可选整体样式 + `split_and_crop_lines` + 按 `height` 截断/补齐——
  Panel、Table、Live 都靠它把任意 renderable 变成“行 × Segment”的矩形。
- `print()`：`_collect_renderables()` 把参数变成 renderable 列表（str → `render_str`；
  非 str 非 renderable → `Pretty` 美化打印；`Text` 原样），过 `RenderHook`（Live 用它插队），
  `render()` 成 Segment，`crop=True` 时按终端宽裁行，攒进 `_buffer`，`with self:` 退出时
  `_check_buffer()` → `_write_buffer()` 一次性写出（`quiet` 时直接丢弃；`BrokenPipeError`
  走 `on_broken_pipe`）。
- `log()`：时间戳 + 调用位置 + `LogRender`，`print_exception()` 用 `Traceback` 渲染，
  `print_json()` 用 `JSON` 高亮，`export_text/html/svg` 从 `_record_buffer` 重放。
- `capture()` / `begin_capture()` / `end_capture()`：把输出截获成字符串——测试的官方手段。
- `screen()` / `set_alt_screen()` / `status()` / `pager()`：上下文管理器，
  分别对应备用屏幕、状态行、分页器。
- `export_svg()`：把录制的 Segment 流画成 SVG（字体度量用 `_export_format` 的常量表估算，
  不是真量字体——注释里写明了这是近似）。

## Measurement：布局的货币

`measure.py` 的 `Measurement(minimum, maximum)` 是 NamedTuple：

- `get(console, options, renderable)`：str 先 `render_str`；有 `__rich_measure__` 就调它
  （`normalize()` + `with_maximum(max_width)` 夹到终端宽内）；没有就返回 `(0, max_width)`；
  不可渲染抛 `NotRenderableError`。
- `normalize()`：`minimum = min(minimum, maximum)`、`maximum = max(0, maximum)`；
  `clamp(min_width, max_width)`、`with_minimum/with_maximum` 是区间运算。
- `measure_renderables()`：一组 renderable 的测量 = 各自最小值的 max、各自最大值的 max。
- **所有布局问题都被归约成“给每个部件一个 (min, max) 区间，再按规则分宽度”**——
  Table、Columns、Layout、Panel 都是这个模式的不同实例。

## Table：宽度分配算法

`table.py` 的 `Table`：`Column`（`ratio`、`width`、`min_width`、`max_width`、`no_wrap`、
`justify`、`vertical`、`overflow`）+ `Row` + `_Cell`。

- `__rich_measure__`：每列先 `_measure_column()`（测所有单元格的 min/max），
  再按 `ratio_distribute` 分。
- `_calculate_column_widths()` 三段式：
  1. 初始宽度 = 每列最大宽度；`expand` 时弹性列按 ratio 分剩余宽度
     （`_ratio.ratio_distribute`，`Fraction` 精确分 + 余数补偿）；
  2. 超宽时 `_collapse_widths()`：反复找最宽的可换行列往第二宽压，
     直到总宽达标；还不行就 `ratio_reduce` 按 1:1 均匀压；
  3. 还有富余且 `expand` 时按现有宽度比例把多余宽度分回去。
- `_render()`：按算好的宽度逐列 `_get_cells()`（单元格 + padding + 边框字符），
  用 `Segment.set_shape` 把每列拼成等高矩形，再横向拼接；`box.py` 的 `Box` 定义
  边框字符（`HEAVY`、`ROUNDED`、`MINIMAL` 等十几种），`safe_box` 在 legacy Windows
  上限制只能用 ASCII 边框。
- `Table.grid()`：无边框的 Table，专门用来拼布局（Panel 内部、Progress 内部都用它）。

## Live / Progress：同一套管线上的“原地重绘”

`live.py` 的 `Live` 是 `RenderHook`：

- 启动一个 `_RefreshThread`（`refresh_per_second` 默认 4 次/秒），每次 `refresh()` 时
  `LiveRender.set_renderable()` 重新渲染当前 renderable；
- `process_renderables()` 在每次 `print()` 前插队：先把光标移回 live 区域开头
  （`LiveRender.position_cursor()`：按上次渲染的 `_shape` 高度上移），再把
  `LiveRender` 本身追加进 renderables——**下一次 print 的内容会先把旧 live 区覆盖掉**。
- `LiveRender.__rich_console__`：渲染新内容，与旧 `_shape` 比较，高度变化时补空行清残留；
  非终端/文件输出时退化成“最后打印一次最终结果”（`transient=False` 时）。
- `Progress`（`progress.py` 1,709 行）就是 `Live` + 一个 `Table`：
  每个任务一行，每列是一个 `ProgressColumn`（`TextColumn` / `BarColumn` /
  `SpinnerColumn` / `TimeElapsedColumn` / `TaskProgressColumn` /
  `TimeRemainingColumn` / `FileSizeColumn` / `DownloadColumn` / `TransferSpeedColumn`…），
  每列的 `render(task)` 返回一个 renderable；`Progress.__rich_console__` 把各列
  拼成 Table 交给 Live 重绘。
- `Task` 是 dataclass：`total` / `completed` / `start_time` / `stop_time` /
  `_progress: deque[ProgressSample]`（最多 1,000 个采样点）；
  `speed` = 采样窗口内完成量 / 时间跨度；`time_remaining = ceil(remaining / speed)`；
  `percentage` 夹在 0–100。
- `track()` / `wrap_file()` / `open()`：迭代器包装和文件读取包装，`_TrackThread`
  每 0.1 秒把完成量写回任务；`_Reader` 是 `RawIOBase` 包装，`read()` 时顺带 `advance()`。

## Syntax / Markdown / Pretty：重活外包

- `syntax.py`：`Syntax(code, lexer, theme)`，词法分析交给 **pygments**
  （`get_lexer_by_name` / `guess_lexer_for_filename`），token 流按 pygments 主题
  映射成 Rich `Style`，再按行号、行高亮、起始行号拼成 `Text`；`Syntax.from_path()` 读文件。
- `markdown.py`：解析交给 **markdown-it-py**，块（标题/列表/代码块/引用/表格）
  映射成 Panel/Table/Text 等 renderable 的组合；`Markdown` 本身就是个 renderable。
- `pretty.py`：`Pretty` 用 `repr` + 递归展开 + 高亮渲染任意 Python 对象；
  `is_expandable()` 判断对象值不值得展开（dict/list/对象等）；
  `console.print()` 遇到非 renderable 对象默认走 `Pretty`。
- `traceback.py`：`Traceback` 把异常栈渲染成带语法高亮的源码片段 + 局部变量表；
  `console.print_exception()` 的后端。
- `emoji.py` / `_emoji_codes.py` / `_emoji_replace.py`：`:smile:` 这种短码替换，
  变体选择器（VS16）决定文本/emoji 呈现；`_spinners.py` 是动画帧表。

## 协议与扩展点（怎么“可插拔”）

| 协议/钩子 | 位置 | 作用 |
|---|---|---|
| `__rich__()` | `protocol.py: rich_cast` | 返回另一个 renderable，递归展开；防循环（visited set） |
| `__rich_console__(console, options)` | `console.py: ConsoleRenderable` | 产出 Segment 流，核心协议 |
| `__rich_measure__(console, options)` | `measure.py` | 返回 `Measurement`，布局用 |
| `__rich_repr__()` | `repr.py` | `Pretty` 打印时的结构化表示 |
| `RenderHook.process_renderables()` | `console.py` | `print()` 前改写 renderable 列表（Live 靠它插队） |
| `ProgressColumn.render(task)` | `progress.py` | 进度表的一列，自定义列只要继承它 |
| `Theme` / `default_styles.py` | `theme.py` | 样式名 → Style 定义的映射，可叠加、可继承 |
| `@console` 风格的 `Console` 参数 | `console.py` | `highlighter`、`theme`、`file`、`width` 全可注入 |

## 对纯软件方向的价值

- **自研下载器/工具的 CLI 输出层现成答案**：下载进度（`Progress` + `DownloadColumn` +
  `TransferSpeedColumn`）、表格（`Table`）、日志（`Console.log`）、状态行（`status()`）、
  交互确认（`Prompt`/`Confirm`）——Ghost Downloader 这类工具的终端界面直接照抄这套清单，
  不用自己写 ANSI 转义。
- **渲染管线分层是通用范式**：“对象 → 中间表示（Text/Segment）→ 布局（Measurement）→
  后端（ANSI/HTML/SVG）”四段式，换后端不用改业务代码；自研工具要同时出终端和 HTML
  报告时就是这个形状。
- **宽度算法可复用**：`Measurement(min, max)` + `ratio_distribute` / `ratio_resolve` /
  `ratio_reduce` 是一套“区间 + 比例 + 最小值约束”的通用布局求解器，终端表格、TUI、
  甚至下载分片调度都能借鉴思路。
- **cells 层是教训**：终端宽度 ≠ 字符数，宽字符/ZWJ/VS16 必须按 Unicode 宽度表算；
  自研工具只要往终端输出中文/emoji，就得有这一层，否则对齐全错。

## 补跑结果（2026-12-11）

- **上游测试**：`pytest tests/`（68 个测试文件）**956 通过、25 跳过、0 失败**，8.4 秒。
  25 个跳过全是上游自带的平台/版本条件跳过：17 个 Windows 专属
  （`test_windows_renderer.py` 15 个 + `test_tree.py` 2 个）、5 个“py3.12 下渲染不同”
  （`test_inspect.py` 4 个 + `test_pretty.py` 1 个）、1 个“Python 3.11 之后不适用”
  （`test_traceback.py`）。无一是本机环境问题。
- **自写验证**：`25-rich/test_rich_verify.py`，**31 项全过**，覆盖：
  Console 捕获 ANSI（SGR `1;31m`、复位码）、非 renderable 对象走 Pretty 回退、
  Table 在 30 列窄宽下不超宽、`Table.grid()` 无边框字符、Progress 速度/剩余时间/
  百分比（假时钟驱动：25 步 @ t=1000、25 步 @ t=1005 → 速度 5/s、剩余 10 秒）、
  markup 解析 Span 区间与未匹配闭标签抛 `MarkupError`、Syntax 高亮一行 Python
  （去 ANSI 后原文完整）、`export_text` / `export_html` 往返、cells 宽字符格数
  （`你好` = 4 格）、`Style.render` 的 SGR 形状与三态合并、
  `Segment.split_cells` 切宽字符、 `Text.wrap` 折行、 `export_svg` 出 SVG、
  `console.capture()` 截获。
- **补跑中核实的库行为（读源码时没把握、跑完才确认的）**：
  1. `export_text()` / `export_html()` / `export_svg()` 每次导出都会**清空录制缓冲**——
     同一个 Console 上第二次导出是空的；要同时出文本和 HTML 得用两个 Console。
  2. `Progress.Task.speed` 的语义：只计窗口内**第一个采样点之后**的完成量除以时间跨度；
     `update()` 会丢弃早于 `speed_estimate_period`（默认 30 秒）的旧采样点——
     拿古董时间戳手填采样 deque 会算出 None，必须用真时钟或假时钟走公开 API 驱动。
  3. `Segment.split_cells(1)` 切 `"你好"`：被切的宽字符退化成**两个空格、左右各一**
     （左 `" "`、右 `" 好"`），不是左空格、右 `"好"`。
  4. `export_svg()` 的文本是 HTML 转义的：空格变 `&#160;`，断言原文要按转义后写。
  5. `[/]`（无名闭标签）是合法的、弹最近一个标签；只有**具名不匹配**的闭标签
     （如 `[bold]a[/red]`）才抛 `MarkupError`。
- **仍诚实的缺口**：上游 5 个 py3.12 跳过项未在本机深究（上游自带的条件跳过）；
  `_win32_console.py` / `_windows.py` / `_windows_renderer.py` 的 Windows 终端路径
  仍只读过结构、没跑过（本机无 Windows）；`export_svg()` 的字体度量仍是常量表近似，
  未核对真实渲染效果；`Live` 的光标重绘只在自写验证的静态层面覆盖，未做交互式
  逐帧断言。

## 诚实缺口（未验证、未读完的部分）

- ~~没安装、没跑上游测试（68 个测试文件）、没写/运行自写测试；以上“理解”全部来自读源码，
  未经运行验证~~ —— **2026-12-11 补跑已验证**：上游 956 通过、25 跳过、0 失败；
  自写验证 31 项全过；`_render_buffer` 的 ANSI 输出、`Table` 宽度分配的边界情况、
  `Style.render` 的 OSC 8 链接、`Live` 的光标重绘已在自写验证里静态覆盖，
  交互式逐帧断言仍缺（见上节）。
- 只扫了结构、没逐行读的模块：`_win32_console.py` / `_windows.py` / `_windows_renderer.py`
  （Windows 终端）、`jupyter.py`（Jupyter 显示）、`_inspect.py`、`diagnose.py`、
  `layout.py`（Layout 布局树）、`tree.py`、`markdown.py` 细节、`traceback.py` 细节、
  `logging.py`（`RichHandler`）、`prompt.py`、`pager.py`、`screen.py`、`align.py`、
  `padding.py`、`constrain.py`、`columns.py`、`bar.py`、`rule.py`、`panel.py`、
  `scope.py`、`json.py`、`filesize.py`、`highlighter.py`（正则高亮表）、`terminal_theme.py`。
- `export_svg()` 的字体度量是近似估算（常量表），没核对实际渲染效果。

## 补跑清单（2026-12-11 已完成，留档）

1. ~~建 venv~~：已建 `25-rich/.venv`（Python 3.12.3），`pip install -e .` 可编辑安装，
   另装 `pytest` 及开发依赖 attrs / typing-extensions。
2. ~~`pytest tests/` 全量跑一遍~~：已跑，956 通过、25 跳过、0 失败。
3. ~~自写验证~~：已写 `25-rich/test_rich_verify.py`，31 项全过（本地、零联网）。
4. ~~跑完后把本文件顶部的状态改为“已完成”~~：已改为“已完成（2026-12-11 补跑通过）”；
   进度台账由主 agent 统一改，不在本文件写进度数。
