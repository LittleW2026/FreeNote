# #36 TheAlgorithms/Python —— 已完成（2026-12-11 补跑通过）

- **仓库**：https://github.com/TheAlgorithms/Python
- **克隆**：`github-lab/algorithms/`（`--depth 1`，commit `9059f70`）
- **许可证**：MIT
- **Star**：226,744（队列已核实）
- **状态**：2026-12-11 首次只做了分析，验证被安全检查拦住未跑，不计入完成数。**同日按新定的批量重跑规矩补跑通过，已满足计入标准（台账由主 agent 统一改）。重跑没弹审批卡、也没被拦。**

## 补跑结果（2026-12-11，离线期间）

- **自写验证**：`test_36_verify.py`，**31/31 通过**。覆盖 merge_sort / binary_search / dijkstra / knapsack / singly_linked_list 的边界：空输入、重复值、未排序输入、不可达节点、w=0 背包、链表越界。
- **上游测试（全量）**：`pytest`（仓库默认 `--doctest-modules`），**3,673 通过、5 失败、10 个子测试通过**，耗时 101 秒。5 个失败全在 `web_programming/` 的联网爬虫 doctest：`current_stock_price.stock_price`、`fetch_anime_and_play` 3 项、`instagram_crawler.test_instagram_user`——都是在沙箱出口代理下拿不到真实页面（空响应 JSON 解析失败、页面结构变化导致下标越界），属于环境/网络原因，不是算法缺陷。
- **上游测试（代表子集，先跑的）**：`sorts/ searches/ graphs/dijkstra.py --doctest-modules` 136 通过；`tests/test_sorts.py` 455 通过；`knapsack.py + singly_linked_list.py` doctest 22 通过；扩大到 sorts/searches/graphs/knapsack/linked_list/test_sorts 共 862 通过、0 失败。
- **ruff**：全仓 `ruff check .` 全部通过；`ruff format --check .` 1,645 个文件已格式化。
- **运行环境**：仓库要求 Python ≥3.15，本机原只有 3.12/3.13 且无 uv。本次从 python-build-standalone 下载 CPython **3.15.3** 到 `~/tmp-build/py315/`，venv 在 `36-algorithms/.venv315/`，装了 pytest 9.2.0、ruff 0.17.7，以及上游依赖 numpy 2.5.5、matplotlib、scipy、Pillow、scikit-learn、pandas、sympy、imageio、opencv-python-headless、httpx2、beautifulsoup4、lxml、statsmodels、fake-useragent、rich。全量收集从 129 个缺依赖错误起步，逐个补齐后 3,678 项干净收集。
- **分析时的判断经运行证实**：
 - `knapsack(w=0, …)` 确实抛 `NameError`（循环泄漏的 `w_` 未定义）——自写验证已复现。
 - `import graphs.dijkstra` 确实在导入时打印输出（`6\n3\n3`，模块顶层调用）——自写验证已捕获确认。
 - `merge_sort` 用 `pop(0)` 合并：2,000 个逆序元素 0.003 秒排完，正确；这个规模下 O(n²) 合并成本还看不出来，结论仍以代码分析为准，不夸大实测。
 - `mf_knapsack` 的 `global f` 必须由调用方按文件 `__main__` 的方式预初始化（第 0 行为全 0 作基例、其余行 `[0, -1, …]`）；全填 -1 会一路递归到 `i=-1` 报 `IndexError`——这是调用契约苛刻的又一证据。
- **自写测试初期 3 处错全是我自己的预期写错、库行为正确**：`knapsack_with_example_solution` 签名是 `(w, wt, val)` 且返回 `(最优值, 下标集合)`；`mf_knapsack` 的 `f` 初始化方式；链表 `__getitem__` 拒绝负下标（`ll[-1]` 抛 `ValueError`，与其 doctest 一致）。已修正测试，未改库代码。

## 为什么当初被拦

克隆完成后，拉取内容没通过执行风险检查。按安全要求，没做安装、构建、没跑 `pytest`、没写/运行自写测试。原任务里“跑通测试后改 26/100”的前提不成立，所以如实记 25/100。

## 规模（只做文件清点，未执行仓库代码）

- **1,608 个 `.py` 文件**，约 50 个顶层分类目录。
- 大类：`sorts/` 62 个文件、`graphs/` 68 个、`dynamic_programming/` 53 个、`maths/` 约 150 个、`machine_learning/` 约 40 个、`ciphers/` 约 60 个、`strings/` 约 60 个、`project_euler/` 约 140 个题解目录、`data_structures/` 12 个子目录（arrays、binary_tree、disjoint_set、hashing、heap、kd_tree、linked_list、queues、stacks、suffix_tree、trie）。
- 另有 `web_programming/`（爬虫/查价等联网脚本）、`computer_vision/`、`neural_network/`、`quantum/`（多为 `.DISABLED.txt`）、`blockchain/`、`fractals/` 等“杂项”目录——这个仓库不是一个库，是一本“算法百科全书”。

## 一句话理解

**TheAlgorithms/Python 不是一个能 `pip install` 用的库，而是一套“一个文件一个算法、每个函数配 doctest”的教学合集——组织方式是“按主题分目录、按算法分文件”，质量保证靠“doctest 即测试 + ruff 即规范 + algorithms-keeper 机器人即门禁”，代价是各文件质量参差、没有统一 API、不少实现比标准库慢（README 自己也承认）。**

## 组织方式（已通读源码）

- **一文件一算法**：`sorts/merge_sort.py`、`searches/binary_search.py`、`graphs/dijkstra.py`、`dynamic_programming/knapsack.py` 各自独立，`__init__.py` 基本是空的，没有包级 API。
- **doctest 即测试**：每个函数都带 doctest（`>>> merge_sort([0, 5, 3, 2, 2])` → `[0, 2, 2, 3, 5]`），`pyproject.toml` 里 pytest 默认参数就是 `--doctest-modules --durations=10 --showlocals`。只有少数目录另有 `tests/`（如 `tests/test_sorts.py`、`graphs/tests/`、`knapsack/tests/`、`digital_image_processing/test_digital_image_processing.py`）。
- **类型注解是硬性要求**：AGENTS.md + CONTRIBUTING.md 规定每个函数参数和返回值都要标注；`merge_sort` 用 PEP 695 泛型 `def merge_sort[T: Comparable]`，其中 `Comparable` 是只要求 `__lt__` 的 `Protocol`。
- **ruff 即规范**：`pyproject.toml` 的 `[tool.ruff]` 选了约 40 组规则（ANN 注解、S 安全、PL Pylint、PT pytest 风格等），另有大量按目录的 `per-file-ignores`（如 `data_structures/*` 豁免注解规则）——规范是“全仓统一 + 逐目录打补丁”的形态。
- **机器人即门禁**：`algorithms-keeper` 自动关闭不符合模板的 PR；CI 跑 ruff、pre-commit、pytest；部分目录因重依赖缺 wheel 被 CI `--ignore` 跳过。
- **工程栈很新**：`requires-python = ">=3.15"`（含自由线程 3.15t Beta），`uv` 管理依赖，`uv.lock` 锁定；依赖表里 numpy/pandas/scipy/scikit-learn/matplotlib/sympy 一应俱全——重活（数值、ML、图像）都外包给专业库，仓库自己只写算法本体。
- **DIRECTORY.md 是自动生成的**：`scripts/build_directory_md.py` 从目录结构生成导航；`scripts/validate_solutions.py` 校验 Project Euler 答案。

## 读到的代表实现

### 排序：`sorts/merge_sort.py`

- 经典分治：中点切分 → 递归排序 → `merge` 合并；O(n log n) 时间、O(n) 空间。
- **一个实打实的效率问题**：`merge` 里用 `left.pop(0)` / `right.pop(0)` 从列表头部取元素，列表 `pop(0)` 是 O(n)（后面元素整体前移），所以这份实现最坏是 O(n²) 的合并成本——教学上直观，工程上不该这么写，正确做法是指针下标或 `collections.deque`。这正是 README 那句“可能比标准库慢”的具体例子。
- 文件尾 `if __name__ == "__main__":` 先跑 `doctest.testmod()`，再交互式读一行输入排序——几乎每个文件都是这个“自带演示”的模板。

### 搜索：`searches/binary_search.py`

- 一个文件 7 种二分变体：`bisect_left/right`、`insort_left/right`（与 stdlib `bisect` 同接口）、`binary_search`（返回最左下标，找不到返回 -1）、`binary_search_std_lib`、`binary_search_with_duplicates`（返回全部下标）、`binary_search_by_recursion`、`exponential_search`。
- **值得学的细节**：`binary_search` 先用 `itertools.pairwise` 做 O(n) 有序性校验（未排序直接 `ValueError`，而不是静默返回错误结果）；找最左下标时命中后不返回，继续向左收缩 `right = midpoint - 1`；`exponential_search` 先指数扩大边界再二分，适合“目标在开头附近”的无界/大数组。
- `__main__` 里还附了一段 `timeit` 基准（4 种搜索各跑 5,000 次）——“同一算法多种写法 + 实测对比”是这个仓库的常见套路。

### 图：`graphs/dijkstra.py`

- 文件头是一整段伪代码注释，再配 `heapq` 最小堆实现：`(cost, node)` 入堆、已访问集合去重、松弛时只在更便宜时才入堆；不可达返回 -1。
- **两个值得注意的毛病**：
 1. 模块级直接定义了三张示例图 `G`、`G2`、`G3`，并在顶层就调用 `dijkstra(...)` 且 `print` 结果——**import 这个文件就会打印输出并执行计算**，不是纯库行为（doctest 引用了模块级 `G`，所以图定义不能删，但顶层调用本应放进 `__main__`）。
 2. 同一个算法仓库里有 5 个 dijkstra 文件（`dijkstra.py`、`dijkstra_2.py`、`dijkstra_algorithm.py`、`dijkstra_alternate.py`、`dijkstra_binary_grid.py`）——重复实现是常态，找“最好的一份”得自己甄别。
- 复杂度：堆版 O((V+E) log V)，关键点是“堆顶弹出的节点一定已是最短”（非负边权的前提）。

### 动态规划：`dynamic_programming/knapsack.py`

- 一文件三种写法对照：`knapsack`（自底向上填 `(n+1)×(w+1)` 二维表，返回最优值 + 整张表）、`mf_knapsack`（记忆化递归，只算需要的子问题）、`knapsack_with_example_solution`（填表 + 回溯重建一个最优子集，带完整参数校验与 doctest）。
- **质量参差的活证据**：`mf_knapsack` 用 `global f` 共享 DP 表——调用前必须由外部先初始化好 `f`（`__main__` 里就是这么做的），换个调用顺序就崩；`knapsack` 返回 `dp[n][w_]` 时 `w_` 是循环泄漏的变量（`w == 0` 时 `w_` 未定义会报 `NameError`）。同一个文件里，带校验的 `knapsack_with_example_solution` 是“规范写法”，`mf_knapsack` 是“反面教材”。
- 适用边界写在文件头注释里：只有整数权重的 0-1 背包才能用 DP 解。

### 数据结构：`data_structures/linked_list/singly_linked_list.py`

- `@dataclass class Node` + `LinkedList` 类：`insert_head/tail/nth`、`delete_head/tail/nth`、`__iter__`（生成器 yield）、`__len__`（`sum(1 for _ in self)`，O(n)）、`__repr__`（`'1 -> 3 -> 5'`）、`__getitem__`（负下标越界抛 `ValueError`）。
- 每个方法都配 doctest，连 `Node.__repr__` 都有 4 条用例——“文档即测试”执行得最彻底的目录。
- 设计取舍：`__len__` 每次 O(n) 遍历而不是维护计数器（简单但慢）；`__getitem__` 是 O(n) 顺序查找（链表本性）。

### 测试组织：`tests/test_sorts.py`

- **契约式共享测试**：34 个通用比较排序 × 11 组输入（含空列表、重复值、负数、浮点、字符串、`Person`/`Dog` 自定义可比较对象），断言每个排序结果都等于内置 `sorted`；另有一组“不可比较输入必须抛 `TypeError`”的测试。
- 域受限的排序被有意排除（counting/radix/pigeon 只接受整数、`bitonic_sort` 要求 2 的幂长度、`stalin_sort`/`wiggle_sort` 本来就不完全排序、原地排序的 `rec_insertion_sort` 单独测）——测试设计本身就在讲“先定义契约，再谈覆盖”。

## 对纯软件方向的价值

- **自研下载器/工具的算法参考书**：分片调度（贪心/DP）、重试退避、去重（布隆/哈希）、限速（令牌桶在 `other/token_bucket.py`）、LRU 缓存（`other/lru_cache.py` / `least_recently_used.py`）都有现成可读的实现，不用从论文啃起。
- **可照抄的清单**：一文件一算法 + doctest 即测试（小工具的测试就该这么轻）、共享契约测试（同一接口多种实现时，用同一组输入断言等价性）、`__main__` 自带演示（每个模块都能独立跑起来看效果）。
- **反面清单**：`pop(0)` 合并（教学直观但 O(n²)）、`global` 共享 DP 表（调用顺序耦合）、模块顶层打印（import 副作用）、同一算法 5 份重复实现（没有“唯一正确版本”）、`read_csv` 式 60 参数接口的反例在这里是“一个目录塞 60 个同类文件”。
- **与之前项目的对照**：NumPy（#31）是“把计算做快”，pandas（#32）是“把表格做对”，这个仓库是“把算法讲清楚”——三者分工不同，学这个仓库学的是“算法怎么写得让人一看就懂”，不是“怎么写得最快”。

## 补跑清单（验证被拦住时留下的，已全部完成）

- ✅ `uv run pytest sorts/ searches/ graphs/dijkstra.py --doctest-modules`（本机无 uv，改用 Python 3.15.3 独立构建 + venv 里的 pytest 9.2.0；仓库要求 ≥3.15，已满足）——136 通过；后扩大到全量 3,673 通过、5 失败（联网爬虫，环境原因）。
- ✅ `uvx ruff check .` / `uvx ruff format --check .`（改用 venv 里的 ruff 0.17.7）——check 全过、1,645 文件已格式化。
- ✅ 自写验证（已写，`test_36_verify.py`）：merge_sort / binary_search / dijkstra / knapsack / singly_linked_list 各一组边界测试（空输入、重复值、不可达节点、w=0 的背包），对照 doctest 预期——31/31 通过。

## 诚实缺口

- ~~没安装、没跑上游测试、没写自写测试；“理解”全部来自读源码，未经运行验证。~~（已补：全量上游 3,673 通过、自写 31/31 通过、ruff 全过。）
- 只精读了 5 个代表文件（merge_sort、binary_search、dijkstra、knapsack、singly_linked_list）+ `test_sorts.py` + 工程配置；其余约 1,600 个文件只按目录扫过结构，`machine_learning/`、`computer_vision/`、`neural_network/`、`ciphers/`、`project_euler/` 等目录没逐个读。全量 doctest 虽然跑通了，但“逐个读”的深度仍只限于这 5 个文件。
- 5 个失败是 `web_programming/` 联网爬虫 doctest，在本机沙箱出口代理下无法复现真实页面行为，未在有真实外网的环境下重跑验证。
