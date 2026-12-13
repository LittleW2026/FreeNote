# #32 pandas-dev/pandas —— 已完成（2026-12-11 补跑）

- **仓库**：pandas-dev/pandas，BSD-3-Clause
- **版本**：main 分支 3.2.0.dev0（commit `2e66d5f`，2026-12-10；whatsnew 最新为 v3.2.0.rst）
- **Star**：50,831（GitHub API 核实，2026-12-11；队列原标 50,824）
- **语言**：Python + Cython + C/C++，Meson 构建；要求 Python ≥3.12、numpy ≥2.0.2
- **状态**：初版只做了分析，构建和测试被安全检查拦住未跑；**2026-12-11 按新定的批量重跑规矩补跑通过，计入完成数**。重跑没弹审批卡、也没被拦（与 #4/#7/#11/#14/#16/#20/#23/#25/#29 九次重跑一致）。

## 补跑结果（2026-12-11）

- **环境**：Python 3.13.18（uv 独立安装）、venv 在 `32-pandas/.venv`；numpy 2.5.5、Cython 3.3.2、meson 1.12.1、meson-python 0.22.1、ninja 1.13.2、pytest 9.2.0、pyarrow 26.0.1。构建临时目录在 `/home`（`TMPDIR=$HOME/tmp-build`），`/tmp` 只有 512 MB。
- **构建踩坑（值得记）**：第一次 `pip install -e . --no-build-isolation` 在 `[58/156]` 处失败，`ccalendar.pyx.c` 报错 `_PyDatetimeScalarObject_GetMetadata(...).base` 不是结构体成员。根因不是 pandas 代码，而是 Meson 的 `dependency('numpy')` 走 pkg-config 找到了**系统 apt 装的 numpy 1.26.4**（`/usr/lib/x86_64-linux-gnu/pkgconfig/numpy.pc`），而 Cython 是按 venv 里的 numpy 2.5.5 的 pxd 生成代码——两头 numpy 版本不一致。修复：`PKG_CONFIG_PATH` 指向 venv 内 numpy 自带的 pkgconfig 目录（`site-packages/numpy/_core/lib/pkgconfig`），清掉 `build/` 重建，Meson 日志确认 `numpy found: YES 2.5.5`，约 20 分钟编完（`-j2`，同时 #53 grpc 也在抢 CPU）。教训：凡是 `dependency('numpy')` 的 Meson 项目，先确认 pkg-config 找的是哪个 numpy。
- **自写验证**：`32-pandas/test_pandas_verify.py`，**43/43 通过，0 失败**。覆盖：DataFrame 创建（dict/ndarray/Series 混合、dict 默认 copy）、索引（loc/iloc/at/iat、loc 切片闭区间 vs iloc 半开区间、布尔掩码）、对齐算术（不同 index 相加补 NaN、fill_value）、groupby（sum/mean/transform/apply/agg、observed、dropna）、merge（inner/left/outer、null 键互相匹配、validate、suffixes）、CSV（StringIO 往返、chunksize 分块、dtype_backend="pyarrow"）、CoW（切片/行切片写不污染原表）、value_counts/describe/rolling/resample。
- **上游测试（子集）**：`pytest pandas/tests/frame/test_constructors.py pandas/tests/frame/test_block_internals.py pandas/tests/groupby/test_groupby.py pandas/tests/indexes/test_any_index.py pandas/tests/io/parser/test_c_parser_only.py`，**5,242 通过、77 跳过、5 xfailed、0 失败**，52 秒。
- **与补跑清单的两处偏差（已如实记录）**：
 1. 清单里的 `pandas/tests/io/parser/test_c_parser_low_memory.py` 在这个快照里不存在（已拆分/改名），改用同为 C 解析器覆盖的 `test_c_parser_only.py`。
 2. 上游运行加了 `-W "ignore:pyarrow requires pandas:UserWarning"`：克隆是 shallow（depth 1、无 tags），versioneer 算不出版本，装出来的版本号是 `0+untagged.1.g2e66d5f`，pyarrow 的 pandas-shim 校验版本时报 warning，而 pandas 套件把 warning 当 error。只忽略这一条，其他 warning-as-error 保持原样。
- **版本字符串说明**：因 shallow clone 无 tags，`pandas.__version__` 显示 `0+untagged.1.g2e66d5f`，实际 commit 就是 `2e66d5f`；不影响功能验证，只影响 pyarrow 那条版本校验。

## 一句话

pandas 不是“带标签的 NumPy”，而是一套**以 BlockManager 为中心的带标签表格操作系统**——`DataFrame`/`Series` 只是薄壳，真正的活在三层：构造层（`sanitize_array` 把一切输入规整成同构数组 → `_form_blocks` 按 dtype 分桶成 Block）→ 存储层（`BlockManager` 管“同 dtype 列共享一个 2D Block + 两条 Index 轴”，Copy-on-Write 靠 `BlockValuesRefs` 引用计数决定何时真拷贝）→ 操作层（索引对齐靠 `Index` 的 Cython join 索引器、分组靠 factorize 编码成整数码再走 Cython 聚合、IO 靠 C 解析器 + 分块并行读 CSV）；重活（哈希、join、groupby 内循环、CSV 分词）全部下沉到 `pandas/_libs/` 的 Cython，Python 层只做分发与拼装。

## 核心理解

### 1. 数据模型：NDFrame + BlockManager + Block + Index

- `DataFrame(NDFrame, OpsMixin)`（`core/frame.py:292`，20,734 行）、`Series(IndexOpsMixin, NDFrame)`（`core/series.py:230`，10,544 行）、`Index`（`core/indexes/base.py:329`，9,417 行）三者共享基类 `NDFrame`（`core/generic.py:283`，13,358 行）。
- `NDFrame.__init__` 只有两行实质内容：`object.__setattr__(self, "_mgr", data)`——**一个 NDFrame 就是一个 Manager + 两条轴**。`_from_mgr` / `_init_mgr` 是所有派生操作的公共出口（`_init_mgr` 里做 reindex_axis、copy、astype）。
- `DataFrame.__init__`（`frame.py:476`）按输入类型分发：dict → `dict_to_mgr`；ndarray/Series/Index/ExtensionArray → `ndarray_to_mgr`（结构化数组走 `rec_array_to_mgr`）；MaskedArray 先 `sanitize_masked_array`；DataFrame/BlockManager 输入走 fastpath（浅拷贝 Manager，不共享同一 Manager 对象）。`copy=None` 的默认规则：dict 输入默认 copy=True，其余默认 False——这是 GH#38939 之后的行为。
- `dict_to_mgr`（`core/internals/construction.py:403`）：先按 columns 对齐各列（缺列补 NaN/na_value，用 `data_keys.get_loc` 找位置），`_extract_index` 从各列 Series 的 index 取并集，`copy` 时只拷贝“不会被合并的数组”（EA 数组、会被 EA 视图化的数组），最后 `arrays_to_mgr(..., consolidate=copy)`。
- `_form_blocks` / `_consolidate`（`managers.py:2512/2595`）：**同 dtype 的列拼成一个 2D Block**，不同 dtype 各自成块。BlockManager 的不变量由 `_verify_integrity` 保证：每块 `shape[1:]` 等于 manager 的 shape，所有块的 `mgr_locs` 长度之和等于列数。
- `Block`（`core/internals/blocks.py:148`）：“同构 dtype 的 n 维单元，对 Index 一无所知”。字段是 `values`（ndarray 或 ExtensionArray）+ `mgr_locs`（BlockPlacement，列在 manager 里的位置）+ `refs`（BlockValuesRefs）。子类：`NumpyBlock`（纯 ndarray）、`EABackedBlock` / `ExtensionBlock`（扩展数组）、`DatetimeLikeBlock`。`_can_consolidate` 只有 numpy dtype 的块能合并；`_consolidate_key = (_can_consolidate, dtype.name)`。
- `BlockManager`（`managers.py:1116`，Cython 基类 `libinternals.BlockManager`）管 2D 块；`SingleBlockManager`（`:2139`）管 Series 的一维块。`fast_xs` 是 `df.iloc[loc]` 的行取数快路径：单块时直接视图；多块时按 `_get_interleaved_dtype`（缓存）建一个 object 或统一 dtype 的空数组再逐块填。
- **与 NumPy（#31）的分工**：NumPy 的 ndarray 是“data+shape+strides+dtype+flags”五字段结构体；pandas 的每个 Block 的 `values` 就是一个 ndarray（或 ExtensionArray），BlockManager 在其上加了“按列分桶 + 两条标签轴 + CoW 引用计数”。pandas 不重复造轮子造数组，只造“标签 + 分桶 + 对齐”这一层。

### 2. Copy-on-Write：引用计数，不再能关

- pandas 3.x 起 CoW 是唯一行为：`mode.copy_on_write` 选项已废弃（`core/config_init.py:1063` 明确写着 “Copy-on-Write can no longer be disabled”）。
- 实现在 Cython 层：`BlockValuesRefs`（`pandas/_libs/internals.pyx:959`），每个 Block 的 `values` 挂一个 refs 对象，记录还有多少个 Block 共享这份数据。
- `Block.copy` / `make_block` / `coerce_to_target_dtype` 等操作里：`refs = self.refs if not ref_inplace_op or self.refs.has_reference() else None`（`blocks.py:324`）——**有外部引用时继续共享 refs（读时零拷贝），只有真正要原地改写且 `has_reference()` 为真时才先拷贝**。`BlockManager._has_no_reference` / `references_same_values` 是 manager 层对应的判断。
- 这就是 pandas 3.0 敢把 `df["a"]` 切片默认当视图、而 `df["a"][0] = 1` 必然不污染原表的底气：写时检查 refs，不是有没有视图，而是“这份数据是否还有别人指着”。

### 3. Index：不可变标签 + Cython join 索引器

- `Index` 是“不可变序列”，只含可哈希对象；默认从输入推断 dtype（object 数组的 str 会推断成 `str` dtype，而不是保留 object；数值 dtype 保持原样；float16 不接受）。
- 索引对齐是 pandas 区别于 NumPy 的核心语义：两个 Series 相加先按 index 取并集再对齐，缺失补 NaN。实现靠 `_get_join_target` + Cython `libjoin`（`pandas/_libs/join.pyx`，976 行）：`_left_indexer` / `_left_indexer_unique` / `_inner_indexer` 返回 `(joined, lidx, ridx)` 三元组——join 结果 + 左右两边的重排索引器。
- 子类：`RangeIndex`（只存 start/stop/step，零内存）、`MultiIndex`（多层）、`DatetimeIndex` / `TimedeltaIndex` / `PeriodIndex` / `CategoricalIndex` / `IntervalIndex`。`IndexOpsMixin` 提供集合运算（union/intersection/difference）与算术。

### 4. 索引：loc / iloc / at / iat 四件套

- `core/indexing.py`：`IndexingMixin`（挂在 NDFrame 上）→ `_LocationIndexer`（`:827`）→ `_LocIndexer`（`:1467`，标签）/ `_iLocIndexer`（`:2193`，位置）→ `_ScalarAccessIndexer` → `_AtIndexer`（`:3482`）/ `_iAtIndexer`（`:3637`，标量快路径）。
- `_LocIndexer._get_listlike_indexer`（`:2162`）把标签列表转成位置索引器；`_iLocIndexer` 直接走位置。`_tuplify` / `_tupleize_axis_indexer` 把多维 key 规范化成每轴一个索引器。
- 关键语义：`loc` 按标签（含切片闭区间）、`iloc` 按位置（切片半开区间，与 NumPy 一致）；`at`/`iat` 是标量快路径，绕过完整的索引器构造。

### 5. 构造：sanitize_array 是唯一入口

- `sanitize_array`（`core/construction.py:650`）：所有输入（list、标量、dict、range、MaskedArray、ExtensionArray……）进 BlockManager 之前都要过它——定长度、定 dtype、处理缺失值、把标量广播成数组、把字符串数组按需转成 `str` dtype。
- `ensure_index` 把 index/columns 参数统一成 Index；`_extract_index` 从一组 Series 里取并集 index（DataFrame 从 dict 构造时行标签的来源）。

### 6. GroupBy：先 factorize 成整数码，再走 Cython

- `BaseGroupBy`（`core/groupby/groupby.py:236`）+ `GroupBy`（`:790`）；`SeriesGroupBy` / `DataFrameGroupBy` 在 `core/groupby/generic.py`。
- 核心是 `BaseGrouper`（`core/groupby/ops.py:639`）：构造时把分组键通过 `Grouping` **factorize 成整数码**（`factorize` 在 `core/algorithms.py:882`，底层是 `pandas/_libs/hashtable.pyx` 的哈希表），`indices` 属性是 `{组名 -> 行位置数组}`，`result_index` 是组名构成的 Index。
- 聚合主路径 `_cython_agg_general`（`groupby.py:1621`）：`_get_data_to_aggregate` 取出待聚合的 BlockManager → 对每列 `array_func` → `self._grouper._cython_operation(values, how, axis=..., min_count=...)` 走 Cython 内循环（`pandas/_libs/groupby.pyx`，2,454 行；bool 的 any/all 复用 max/min 快路径）→ 失败（`NotImplementedError`）时回退到 `_agg_py_fallback`；结果经 `data.grouped_reduce(array_func)` 拼回新 Manager，再 `_wrap_agged_manager` / `_wrap_aggregated_output` 包成 DataFrame/Series。
- `transform` 与 `agg` 分流：`_transform` 先查 `transform_kernel_allowlist` / `cythonized_kernels` / `transformation_kernels`，在白名单里的走 Cython 或“聚合再广播”，否则走 `_reduction_kernel_transform`；`apply` 走 `core/apply.py` 的 `GroupByApply`（`:1913`）。
- 分片：`DataSplitter` / `SeriesSplitter` / `FrameSplitter`（`ops.py:1486`），`get_iterator` 按 `result_ilocs`（排好序的组行位置）逐组取子集——groupby 迭代不复制整表，只按行位置切视图。
- `observed` / `dropna` / `sort` 三个开关控制分组行为：`observed=False` 时分类变量的未出现类别也保留为空组；`dropna=False` 时 NA 自成一组；`sort=False` 时按首次出现顺序出组。

### 7. Merge：数据库式 join，键先 factorize

- `merge()`（`core/reshape/merge.py:155`）→ `_MergeOperation`（`:937`）：how 支持 inner/left/right/outer/cross/left_anti/right_anti；`on` 默认取两表列交集；`validate` 可校验一对一/一对多等基数；**null 键会互相匹配**（与 SQL 不同，文档明确警告）。
- `_factorize_keys`（`:2873`）把左右键列 factorize 成整数码，`get_join_indexers`（`:2062`）调 `libjoin` 算出左右重排索引器，`_get_multiindex_indexer` 处理多键。`merge_asof` / `merge_ordered` / `_cross_merge` 是三个子类（`_AsOfMerge` / `_OrderedMerge` / `_CrossMergeOperation`）。
- `copy` 参数自 3.0 起被忽略（CoW 下 merge 总是返回新对象，写时才拷贝），4.0 将删除。

### 8. IO：read_csv → TextFileReader → C 解析器，可并行

- `read_csv()`（`pandas/io/parsers/readers.py:1404`，约 60 个参数）→ 内部 `_read`（`:400`）：先校验 names 去重、float_precision/cache_dates 废弃警告；**大文件未压缩本地文件 + C 引擎时尝试并行读**：`_can_parallelize_csv` 判断可并行后，`_read_csv_parallel` 让每个 worker 各自 mmap 一段文件、各持一个 TextReader，GIL-free 的分词与类型转换（`parsers.pyx`，4,668 行）在多线程里真并行；失败（引号内换行等）回退串行路径。
- 串行路径：`parser = TextFileReader(filepath_or_buffer, **kwds)`（`:448`）；`chunksize`/`iterator` 时直接返回 parser（惰性迭代器，每次 `read(nrows)` 出一个 DataFrame）；否则 `with parser: return parser.read(nrows)`。
- `TextFileReader`（`:2796`）按 engine 选后端：`CParserWrapper`（C 引擎，默认）或 `PythonParser`（正则分隔符、跳过坏行等场景）；类型推断在 C 层按列做（`_infer`），`dtype_backend` 可选 numpy-nullable / pyarrow 后端。
- 其他 IO：`io/formats/`（`format.py` 负责 repr/表格渲染、`csvs.py` 写 CSV、`excel.py`、`html.py`）、`io/parsers/`、`io/feather_format` / `io/parquet`（Arrow 互通）、`io/sql.py`。

### 9. dtype 与 ExtensionArray：可插拔的类型系统

- `ExtensionDtype` / `ExtensionArray`（`core/arrays/`）：pandas 的类型不是只有 numpy dtype；`ArrowDtype`（`core/dtypes/dtypes.py:2218`）+ `ArrowExtensionArray`（`core/arrays/arrow/array.py:546`）把 PyArrow 数组当作一等存储；nullable 的 `Int64`/`boolean`/`string` 用掩码存 NA（`BaseMaskedArray`），与 numpy 的 NaN 哨兵是两套缺失语义。
- `pandas/core/dtypes/common.py`（2,004 行）是 dtype 判断的工具箱（`is_integer_dtype` / `is_extension_array_dtype` / `pandas_dtype` 等），到处被调用。
- `core/interchange/` 实现 DataFrame interchange protocol：不同库之间零拷贝交换表格数据（靠 `__dataframe__` 协议，不经过 numpy）。

### 10. 算子与聚合：nanops + apply + window

- `core/nanops.py`：所有归约（sum/mean/std/…）的 NA 跳过逻辑集中处；`core/algorithms.py`：`factorize` / `value_counts` / `unique` / `isin` 等全局算法，底层是 hashtable.pyx。
- `core/apply.py`：`frame_apply` / `Apply` 抽象类 → `FrameColumnApply` / `FrameRowApply` / `SeriesApply` / `GroupByApply`——`apply` / `applymap` / `agg` / `transform` 的分发都在这里，axis=0/1 决定按列还是按行。
- `core/window/`：`rolling` / `expanding` / `ewm`（`rolling.py` / `expanding.py` / `ewm.py`），`core/resample.py` 是时间重采样（本质是按时间桶的 groupby）。
- 运算分发：`OpsMixin` + `core/ops/`——算术先按 index/columns 对齐，再逐 Block 做 numpy/ExtensionArray 运算；`core/computation/` 是 `eval`/`query` 的表达式引擎（numexpr 可选加速）。

### 11. 构建与测试

- 构建：Meson（`meson.build` + `pandas/meson.build`），Cython 扩展在 `pandas/_libs/`（`internals.pyx` 1,047 行、`hashtable.pyx`、`join.pyx` 976 行、`groupby.pyx` 2,454 行、`parsers.pyx` 4,668 行、`algos.pyx` 2,252 行、`lib.pyx` 等），另有 `subprojects/` 的 fast_float / xsimd（meson wrap）。
- 开发环境：Pixi（`pixi.toml`，CI 用的就是它）或 conda（`environment.yml`）；lint 用 pre-commit。
- 测试：`pandas/tests/` 共 **983 个测试文件**，按模块分子目录（`frame/`、`groupby/`、`indexes/`、`io/`、`series/`、`arrays/`、`dtypes/`、`reshape/`、`window/`、`resample/` 等）；`pandas/conftest.py` 是全局 fixture。
- `AGENTS.md`（仓库自带）：禁止替用户做 issue/PR 相关操作（只读可以）；agent 生成内容被引用时须披露。

## 与 NumPy（#31）的对照

| 维度 | NumPy | pandas |
| --- | --- | --- |
| 核心对象 | ndarray（data+shape+strides+dtype+flags） | DataFrame/Series = BlockManager + 两条 Index |
| 异构列 | 不支持（一张表一个 dtype） | BlockManager 按 dtype 分桶，同表多 dtype |
| 标签 | 无（纯位置） | Index 不可变标签；运算先对齐再算 |
| 缺失值 | NaN 哨兵（浮点）/ masked array | NA（可空 dtype 掩码）+ NaN 两套语义 |
| 分组/连接 | 无 | factorize + Cython groupby；merge/join |
| IO | npy/npz、savetxt | read_csv（C 解析器+并行）/Excel/Parquet/SQL/HTML |
| 性能路径 | ufunc + SIMD 分发内循环 | 同样靠 Cython（hashtable/join/groupby/parsers），Python 层只分发 |

pandas 没有重造数组：每个 Block 的 `values` 就是 ndarray（或 ExtensionArray）；它造的是“标签 + 分桶 + 对齐 + 缺失 + 分组 + IO”这一层。学 NumPy 是学“怎么把计算做快”，学 pandas 是学“怎么把带标签的异构表格做对、做全”。

## 对纯软件方向的价值

- **自研下载器的任务表/历史记录**：DataFrame 就是现成的“带标签表格”模型——任务列表（URL/状态/进度/速度/分片位图）用列存、按任务 ID 做 index、groupby 按状态聚合、merge 把任务表和分片表拼起来；不用时把这一层抽掉，只留“列式存储 + 标签对齐”的思想。
- **可照抄的设计清单**：BlockManager（同 dtype 列共享一个 2D 块 + 延迟合并）、CoW（`BlockValuesRefs` 引用计数决定写时拷贝，比“每次都深拷贝”和“裸视图”都便宜）、factorize 先编码再聚合（groupby 的整数码是关键抽象）、join 索引器三元组（joined, lidx, ridx）、C 解析器 + mmap 多 worker 并行读、`TextFileReader` 的迭代器/分块接口、interchange protocol 的零拷贝交换。
- **教训**：`sanitize_array` 这种“唯一规整入口”值得学——所有输入先过一道归一化，后面全是同构处理；反例是 `read_csv` 的 60 个参数——功能全但接口臃肿，自研工具的 IO 层要克制参数数量。

## 诚实缺口

- 只跑了上游测试的子集（5 个文件，5,242 通过），全量 983 个测试文件没跑；IO 的 Excel/Parquet/SQL、绘图、时间序列等模块只跑了 CSV 解析部分。
- 只读了主干：`frame.py`（20,734 行）只读了类定义、`__init__` 与少量方法；`generic.py`（13,358 行）、`series.py`（10,544 行）、`indexes/base.py`（9,417 行）、`groupby.py`（5,975 行）、`merge.py`（3,400 行）均未逐行读完；`_libs/*.pyx` 的 Cython 实现只确认了入口与行数，未逐行读；`io/` 的 Excel/Parquet/SQL、绘图（`plotting/`）、`tseries/`、稀疏（`core/sparse/`）、字符串（`core/strings/`）、`computation/eval` 只扫了结构。
- `BlockManager` 的 Cython 基类（`libinternals.BlockManager`）与 Python 层 `BaseBlockManager` 的分工只确认了继承关系，未逐方法核对。
- 版本是开发版 main（3.2.0.dev0），部分行为到正式版可能还会变；另因 shallow clone，本地装出来的版本号是 `0+untagged.1.g2e66d5f`（见补跑结果）。
- 构建环境上走了弯路：Meson 默认走 pkg-config 找 numpy，系统 numpy 1.26.4 与 venv numpy 2.5.5 混用导致第一次构建失败，已修复并记录在补跑结果里。

## 补跑清单（2026-12-11 已做完）

1. ~~建 venv（Python ≥3.12；本机 3.12.3 满足要求）+ `pip install -e . --no-build-isolation`（需 meson、ninja、Cython、numpy≥2.0.2；或按 AGENTS.md 用 pixi/conda 走 `pixi.toml`）。~~ 已做：Python 3.13.18 venv + meson/ninja/Cython/numpy 2.5.5，`pip install -e . --no-build-isolation` 编译通过（踩过 pkg-config 找错 numpy 的坑，见补跑结果）。
2. ~~上游子集：`pytest pandas/tests/frame/test_constructors.py pandas/tests/frame/test_block_internals.py pandas/tests/groupby/test_groupby.py pandas/tests/indexes/test_any_index.py pandas/tests/io/parser/test_c_parser_low_memory.py`（只跑与学习目标相关的子集；全量 983 个文件太重）。~~ 已做：5,242 通过、77 跳过、5 xfailed、0 失败；`test_c_parser_low_memory.py` 不存在，改用 `test_c_parser_only.py`；加了 `-W "ignore:pyarrow requires pandas:UserWarning"`（见补跑结果）。
3. ~~自写验证（本地、零联网）：DataFrame 创建（dict/ndarray/Series 混合、copy 语义）、索引（loc/iloc/at/iat、切片闭区间 vs 半开区间）、对齐算术（不同 index 相加补 NaN）、groupby（sum/mean/transform/apply、observed/dropna）、merge（inner/left/outer、validate、suffixes）、CSV 读写（StringIO 往返、chunksize、dtype_backend="pyarrow"）、CoW（切片后写不污染原表）。~~ 已做：`test_pandas_verify.py` 43/43 全过。
