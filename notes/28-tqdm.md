# #28 tqdm/tqdm — 实验记录

- 仓库：https://github.com/tqdm/tqdm
- 版本：**v4.70.1**（`git describe`，commit `9cf5a12`，2026-09-11）
- 许可证：**MIT 为主**，`LICENCE` 明确说明：除特别注明外全部按 MIT 发布；例外是 Casper da Costa-Luis 2015–2026 年的全部文件按 **MPL-2.0** 发布，另有 `tqdm/_tqdm.py` 等早期文件按 MIT（2013 Noam Yorav-Raphael / 2016 Google PR #96）。队列里原来标的“未识别”已更正。
- Star：31,406（队列核实值）
- 语言：Python；核心 `tqdm/std.py` 1,532 行，`tqdm/utils.py` 328 行，另有 `asyncio.py`、`rich.py`、`notebook.py`、`gui.py`、`cli.py`、`contrib/` 等前端/扩展
- 完成日期：2026-12-11
- 状态：**已完成，进度 20/100**

## 一句话

tqdm 不是“打印进度条的工具”，而是一套**状态机 + 节流 + 锁 + 监控线程**拼起来的终端进度条引擎：`tqdm` 类把“迭代器包装、计数、格式化、节流刷新、多行定位、线程安全”六件事拆开，每件只做最小必要的活；速率用指数滑动平均（EMA）估算，刷新用 `miniters`/`mininterval` 双重节流兜底，一个后台监控线程（`TMonitor`）在迭代太慢时把 `miniters` 强行打回 1；所有输出形态（ASCII/Unicode 块字符、颜色、自定义 `bar_format`）都只是对同一份 `format_dict` 做字符串格式化。

## 测试结果（全部实测）

### 自写验证：46 项，0 失败

`28-tqdm/test_tqdm_verify.py`（pytest，约 0.6 秒，零联网），覆盖：

- 纯格式化函数：`format_sizeof`（SI 前缀、1024 除数）、`format_interval`（`[H:]MM:SS`、负数）、`format_num`（`.3g` 与原串取短者）、`format_meter`（基本输出、未知 total、ncols=0、unit_scale、手动 rate、慢速时自动切 `s/it`、n 超 total 时 total 作废、自定义 bar_format、postfix、total=inf）
- `Bar`：ASCII/Unicode 字符集、长度恒定、颜色（名字 + `#rrggbb` → ANSI）、frac 越界告警并 clamp、`{bar:5a}` 等格式规格
- `EMA`：首次调用无偏（bias-corrected）、alpha=1 取最新值
- 迭代 API：基本迭代、`trange`、`disable`（含 `disable=None` 在非 TTY 自动禁用）、`leave=False` 清屏、`update(n)`/负数回退、`miniters` 节流（`update` 返回 None 表示未刷新）、`set_description`/`set_postfix`、`reset`、嵌套位置（显式 `position` 存为负数表“固定位”）、`initial`、total=inf、未知参数报 `TqdmKeyError`、`format_dict` 键、`delay` 压住输出、`display(pos)` 越界返回 False、`tqdm.write`/`external_write_mode`
- 线程与锁：两个线程各跑自己的 bar（共用 StringIO，不串行）、`get_lock()` 单例、`set_lock()` 可替换、监控线程是 daemon 且名为 `tqdm_monitor`
- `wrapattr`：读/写包装按字节数推进（`unit='B'` + `unit_divisor=1024`）
- 异步与并发：`tqdm_asyncio` 异步迭代与 `gather`、`tqdm.contrib.concurrent.thread_map`
- CLI：`python -m tqdm --version`/`--help` 退出码 0；管道 `printf 'a\nb\nc\n' | python -m tqdm --total 3` 原样透传 stdout、stderr 出 100% 进度条
- pandas：`tqdm.pandas()` 后 `Series.progress_apply` 正常工作
- 速率 EMA 实测：用假时间（`t._time` 替换 + `start_t/last_print_t` 置 0）验证 10 次迭代 / 10 秒 → `format_dict['rate'] ≈ 1.0`

### 上游测试：167 通过，5 跳过（逐文件跑，全过）

在 `28-tqdm/.venv`（pytest + pytest-asyncio + pytest-timeout）里逐文件跑：

| 文件 | 结果 |
|---|---|
| tests_tqdm.py | 85 通过，1 跳过（缺 numpy）→ **补跑后 86 通过、0 跳过（2026-12-13，venv 装 numpy 2.5.5，`test_len` 通过）** |
| tests_utils.py | 4 通过 |
| tests_rlock.py | 1 通过 |
| tests_asyncio.py | 9 通过 |
| tests_concurrent.py | 13 通过，3 跳过（其一需 Python 3.14+） |
| tests_main.py | 9 通过 |
| tests_version.py | 1 通过 |
| tests_contrib.py | 6 通过，1 跳过（缺 numpy）→ **补跑后 7 通过、0 跳过（2026-12-13，`test_enumerate_numpy` 通过）** |
| tests_rich.py | **补跑 2 通过（2026-12-13，venv 装 rich 15.0.0）** |
| tests_itertools.py | 6 通过 |
| tests_contrib_logging.py | 19 通过 |
| tests_synchronisation.py | 6 通过 |
| tests_pandas.py | 8 通过（系统 Python，pandas 已装） |

合计 **167 通过、5 跳过**。跳过全是环境原因（venv 里缺 numpy、或需 Python 3.14+），不是代码问题。**2026-12-13 补跑**：venv 装 rich 15.0.0 + numpy 2.5.5（清代理变量逐文件跑），tests_rich.py **2/2 通过**，2 项 numpy 跳过（`tests_tqdm.py::test_len`、`tests_contrib.py::test_enumerate_numpy`）**均通过**，两文件复跑为 86 通过/7 通过、0 跳过；上游合计更新为 **171 通过、3 跳过**（剩 tests_concurrent.py 的 3 项）。旧结论成立。

未跑：~~tests_rich.py（本机未装 rich）~~（已补，见上）、tests_gui.py / tests_notebook.py（需图形/ipywidgets 环境）、tests_dask.py / tests_keras.py（缺依赖）、tests_perf.py（基准测试，非正确性测试）、tests_tk.py。

### 上游套件的一个真问题：合起来跑会挂住（已定位，非库缺陷）

把上面 11 个文件放进**同一个 pytest 进程**合起来跑时，会在
`tests_synchronisation.py::test_monitoring_and_cleanup` 处卡住：监控线程
`TMonitor.run` 阻塞在 `TqdmDefaultWriteLock.acquire()`（`std.py:102` 的
`lock.acquire()`），pytest-timeout 30 秒后报 Timeout；只跑
`tests_tqdm.py + tests_synchronisation.py` 两个文件也能复现。

已核实：

- 逐文件跑全部通过；组合跑才挂。属于**测试顺序依赖**的上游套件问题，不是 tqdm 运行时行为缺陷——我自写的线程/监控测试全部通过，`tests_synchronisation.py` 单独跑 6/6 通过。
- 疑似机制（未完全证实，写在这里备查）：`tests_tqdm.py::test_external_write`
 会 `del tqdm._lock`，`get_lock()` 重建默认锁时 `create_mp_lock()` 会建一个
 **多进程 RLock**（`TqdmDefaultWriteLock` 的 `acquire()` 同时拿 `mp_lock` 和
 `th_lock`）；`test_monitoring_and_cleanup` 的 `fake_sleep` fixture 又把监控
 线程的等待换成假时间，两者叠加导致监控线程在拿锁处饿死。想复现：上面两个
 文件合跑即可；想绕过：逐文件跑，或删 `test_external_write` 里的 `del`。

## 核心理解

### 数据模型：一个 bar 就是一组计数器 + 一份格式化字典

- `tqdm.__init__` 存的全部状态：`n`（已完成）、`total`、`initial`、`last_print_n/last_print_t`（上次刷新点）、`start_t`、`miniters/mininterval/maxinterval`（节流三件套）、`dynamic_miniters`（`miniters` 未指定时自动调）、三个 `EMA`（`_ema_dn/_ema_dt/_ema_miniters`）、`desc/postfix/colour/bar_format`、`pos`（行位置）、`sp`（status printer）。
- `format_dict` 属性是唯一的“事实来源”：`format_meter(**self.format_dict)` 生成每次显示的字符串；`__str__` 也是它。速率来自 `self._ema_dn() / self._ema_dt()`，即 EMA 速率，不是 `n/elapsed` 的总体平均；`smoothing=0` 时 EMA 不喂数，`format_dict['rate']` 为 `None`，`format_meter` 回退到 `n/elapsed`。

### 格式化是纯函数，与显示分离

- `format_meter(n, total, elapsed, ...)` 是 `@staticmethod`，不依赖实例：先算 `rate`（手动 override 优先，否则 `(n-initial)/elapsed`）、`rate_fmt`（`inv_rate > 1` 时自动切 `s/it`）、`remaining`、`eta`；再拼 `l_bar`（`{desc}: {percentage:3.0f}%|`）和 `r_bar`（`| {n_fmt}/{total_fmt} [{elapsed}<{remaining}, {rate_fmt}{postfix}]`）；最后用 `bar_format`（默认 `'{l_bar}{bar}{r_bar}'`）做 `str.format`，`{bar}` 由 `Bar` 对象填充。
- 关键细节：`n >= total + 0.5` 或 `total == inf` 时 `total` 被置 `None`——只显示统计、不显示百分比和 ETA；`ncols` 决定 bar 占几列，`disp_trim` 按显示宽度（不是字符数）裁剪；`FormatReplace` 哨兵先探一次 `bar_format` 里有没有 `{bar}`，没有就不算 bar 宽度。
- `format_sizeof` 用 `999.5/99.95/9.995` 三档阈值选 `1.2f/2.1f/3.0f`，保证数字部分恒为 3 位有效数字；`format_num` 是 `.3g` 与原串取短者。

### Bar：一个可格式化的分数

`Bar(frac, default_len=10, charset, colour)` 只做一件事：把 `frac ∈ [0,1]` 映射成
`N_BARS` 个字符。Unicode 字符集是 `U+258F … U+2588`（`▏▎▍▌▋▊▉█`）的 8 级平滑块，
`divmod(int(frac * N_BARS * nsyms), nsyms)` 算整格数和残格；ASCII 集是
`" 123456789#"`。`__format__` 支持 `{bar:10a}`（ASCII）、`{bar:10u}`（Unicode）、
`{bar:10b}`（空白）三种格式规格；`frac` 越界只告警 clamp，不抛错。
颜色在 `colour` setter 里解析成 ANSI（名字查表、`#rrggbb` 转 `38;2;R;G;Bm`），未知
颜色告警并置 `None`。

### 速率：EMA 不是平均数

`EMA(smoothing=0.3)`：`last = α·x + (1-α)·last`，返回时做 bias correction
`last / (1 - β**calls)`，所以第一次调用就等于输入值（无偏）；`α=1` 等于瞬时值，
`α→0` 趋近总体平均。`update()` 里每次刷新时把本次的 `dn/dt` 喂给 `_ema_dn/_ema_dt`，
速率 = 两者之商。边角：`EMA(0.0)` 调用会 `ZeroDivisionError`（`1 - 1**calls == 0`），
实践中到不了——`update()` 只在 `self.smoothing` 非零时喂 EMA（`std.py:1247` 的
`if self.smoothing and dt and dn`）。

### 节流：两层，不重复刷新

- `__iter__` 内联了 `update` 逻辑（为速度不走 `self.update(1)`）：每步 `n += 1`，
 只有 `n - last_print_n >= miniters` 才看时间；`dt >= mininterval` 才真正刷新。
- `miniters` 未指定时 `dynamic_miniters=True`：每次刷新后按本次速率重算
 `miniters`——`dt >= maxinterval` 时按 `dn * mininterval / dt` 缩，平时用 EMA
 平滑。`maxinterval` 默认 10 秒，保证再慢的循环最多 10 秒刷新一次。
- `update(n)` 还有个细节：`n < 0` 时先把 `last_print_n` 也减掉，保证自动刷新逻辑不错位。

### 嵌套：位置是“最小空闲行号”，固定位存负数

- 所有实例挂在类级 `WeakSet` `_instances` 上；`_get_free_pos` 取未被占用的最小非负
 整数；显式 `position=k` 时存为 `pos = -k`（负数 = 固定位，不参与重排）。
- `display(msg, pos)`：`pos>0` 时先 `moveto(pos)`（`\n` 下移 + `\x1b[A` 上移），
 用 `status_printer` 的 `\r + 内容 + 补空格` 原地重写，再移回来；`pos >= nrows`
 直接返回 False，`pos == nrows-1` 时显示 `... (more hidden) ...`。
- `close()` 时 `_decr_instances` 会把 `pos >= nrows-1` 的溢出 bar 挪进腾出的位置，
 减少闪烁和空白；`leave=False` 时清掉本行，`leave=True` 时打印最终统计并换行。
- `status_printer` 的 `print_status`：`\r` 回到行首重写，不够长时补空格擦掉旧内容。

### 线程安全：一把全局锁 + 一个监控线程

- `TqdmDefaultWriteLock`：类级 `th_lock`（`threading.RLock`，总存在）+ 懒建的
 `mp_lock`（`multiprocessing.RLock`，只在 fork 平台建，Windows 上要从父进程传）。
 `acquire()` 按 `mp_lock → th_lock` 顺序拿，`release()` 倒序放；`set_lock()` 可替换
 整把锁（`contrib.concurrent` 的 `ensure_lock` 就是这么给多进程场景配锁的）。
 所有刷新/显示/写操作都走这把锁；`refresh(lock_args=...)` 支持非阻塞拿锁（拿不到就跳过本次刷新）。
- `TMonitor`（`_monitor.py`，daemon 线程，默认每 10 秒醒一次）：遍历 `_instances`，
 对 `miniters > 1` 且 `cur_t - last_print_t >= maxinterval` 的 bar，把 `miniters`
 强行置 1 并立即 `refresh(nolock=True)`——慢迭代不会因为 `miniters` 太大而长时间不刷新。
 退出用 `was_killed` Event + `atexit` 注册 `_atexit_signal`（只置位不 join，避免解释器退出时死锁）。
- `tqdm.write()` / `external_write_mode()`：先 `clear()` 掉所有同文件 bar、写消息、再 `refresh()` 重绘，消息和进度条不互相覆盖。

### 扩展点：继承一个方法就能换前端

- `display()` 的 docstring 明说：继承时重载 `display()`，用 `self.some_frontend(**self.format_dict)` 即可——`tqdm_notebook`（ipywidgets HBox）、`tqdm_gui`（matplotlib）、`tqdm.rich`（Rich Progress）都是这么接的。
- `wrapattr(stream, method, total)`：`CallbackIOWrapper` 把 `read`/`write` 的字节数转成 `t.update(len)`，`unit='B' + unit_scale + unit_divisor=1024`，文件读写零改动接进度条。
- `tqdm_asyncio`：继承 `std_tqdm`，只加 `__aiter__`/`__anext__`/`gather`/`as_completed`；`contrib/concurrent.thread_map` 是 `concurrent.futures` + 进度条的薄壳；`contrib/itertools`、`contrib/logging`、`contrib/telegram/slack/discord` 是同款薄壳。
- CLI（`tqdm/cli.py:main`）：从 `tqdm.__doc__` 用正则抠出参数表生成 help，`--bytes/--update/--update_to` 三选一，stdin 按行或按分隔符喂给 bar，`--tee` 时原样透传 stdout。

### 与 Rich 进度条的对照（#25）

| 维度 | tqdm | Rich Progress |
|---|---|---|
| 定位 | 只做进度条，1,532 行核心 | 终端渲染全家桶的一部分 |
| 渲染 | 字符串 + `\r` 原地重写 | Segment 流 + Live 重绘 |
| 速率 | EMA 平滑（α=0.3） | 采样点算速度/剩余时间（最多 1000 点） |
| 嵌套 | 行位置 + 全局锁 | Live + Table 列布局 |
| 依赖 | 零依赖（纯标准库） | pygments / markdown-it-py 等 |
| 适用 | 循环/下载进度，一行代码接入 | 复杂 TUI、表格、语法高亮同屏 |

自研下载器取舍：只要“下载进度”就用 tqdm 的形状（零依赖、API 只有一个 `tqdm(iterable)`）；要“多列状态 + 表格 + 日志同屏”再考虑 Rich 的 Live/Table。

## 对纯软件方向的价值

- **下载器进度条的现成答案**：`wrapattr` + `unit='B', unit_scale=True, unit_divisor=1024` 就是下载进度条的标准写法；`update(len(chunk))` 按块推进；`set_postfix` 挂速度/剩余文件数；`leave=False` 让完成的任务自动清行。
- **可照抄的清单**：EMA 速率平滑（带 bias correction）、`miniters/mininterval` 双重节流、监控线程兜底慢迭代、行位置分配 + 固定位负数标记、全局锁 + `external_write_mode` 防串行、`format_dict` 唯一事实来源 + `bar_format` 字符串模板、纯函数 `format_meter`（可脱离实例单测）。
- **教训**：`EMA(0.0)` 除零说明“平滑系数为 0”必须短路处理，不能只靠公式；`del tqdm._lock` 后重建锁会引入多进程 RLock——全局可变单例被测试代码删掉是上游套件合跑挂住的疑似根因，自己的工具里别在运行时删类级锁。

## 诚实缺口

- 上游只跑了 11 个核心测试文件（167 通过）；~~rich~~/gui/notebook/dask/keras/tk 扩展未跑（缺依赖），`tests_perf.py` 基准未跑。**2026-12-13 已补 rich**：装 rich 15.0.0 + numpy 2.5.5 后 tests_rich.py 2/2、2 项 numpy 跳过均通过，上游合计 171 通过、3 跳过；gui/notebook/dask/keras/tk 与 perf 仍未跑。
- 上游合跑挂住的问题只定位到测试与锁的交互，未向 tqdm 上游提 issue（按既定规矩，不提 issue/PR）。
- `tqdm/_tqdm.py`（旧版实现，`tqdm.gui` 等还在用）、`notebook.py` 的 ipywidgets 细节、`keras.py`、`dask.py`、`tk.py` 只扫了结构，未逐行读完。
- 没测真实终端（只用 StringIO + 管道 CLI）、没测 Windows 行为、没跑性能基准（`asv.conf.json` 的基准未跑）。

## 记录位置

- 实验记录：[github-lab/28-tqdm/README.md](sandbox://github-lab/28-tqdm/README.md)
- 自写验证：[github-lab/28-tqdm/test_tqdm_verify.py](sandbox://github-lab/28-tqdm/test_tqdm_verify.py)（46/46）
- venv：[github-lab/28-tqdm/.venv](sandbox://github-lab/28-tqdm/.venv)（pytest + pytest-asyncio + pytest-timeout）
- 克隆：`github-lab/tqdm/`（`--depth 1`，commit `9cf5a12`，v4.70.1）
- 台账：[github-lab/PROGRESS.md](sandbox://github-lab/PROGRESS.md)（已更新为 20/100，下一个 #29 pydantic/pydantic）
