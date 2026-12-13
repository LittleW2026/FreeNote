# #31 numpy/numpy —— Python 数值计算的基石

- **版本**：main 分支，commit `adce933`，`2.7.0.dev0+git20261211`，BSD-3-Clause，Star 33,695（队列 2026-12-11 核实值）
- **克隆**：`github-lab/numpy/`（`--depth 1`，后补全了子模块）
- **自写验证**：`31-numpy/test_numpy_verify.py`，**82 项，0 失败**（两次重跑一致）
- **上游测试（子集，大库只跑与学习目标相关的部分）**：共 **20,706 通过**
  - `numpy/_core/tests/test_multiarray.py`：14,917 通过、70 跳过（36 秒）
  - `test_ufunc.py` + `test_numeric.py` + `test_dtype.py` + `test_nditer.py`：4,992 通过、20 跳过、35 xfailed（21 秒）
  - `numpy/linalg/tests/test_linalg.py` + `numpy/fft/tests/test_pocketfft.py`：797 通过、1 跳过、1 xfailed（15 秒）
- **构建**：见“构建环境”一节；从源码 meson 构建，约 9.5 分钟

## 一句话理解

**NumPy 不是“一个数组类”，而是一套“Python 薄壳 + C 核心 + 编译期分发”的数值计算操作系统——`ndarray` 只是 `data + shape + strides + dtype + flags` 五个字段的 C 结构体，视图、广播、类型提升全是“算指针、不搬数据”的零拷贝把戏；ufunc 是“类型解析 → 选循环 → NpyIter 走访 → 内循环”的四段流水线，内循环按 CPU 特性（SIMD）编译多份、运行时挑最快的那份；Python 层只负责把调用翻译成 C 结构，真正的活全在 `_multiarray_umath` 这一个扩展模块里。**

## 构建环境（踩过的三个坑，如实记录）

1. **main 分支要求 Python ≥ 3.13**，本机只有 3.12.3。用 `uv` 装了独立版 CPython 3.13.18（`~/.local/bin/python3.13`），在 `31-numpy/.venv313` 里装 meson / meson-python / ninja / Cython / pytest / hypothesis 后构建。
2. **子模块必须初始化**：`vendored-meson/meson`（meson-python 用它）、`highway`（SIMD 分发）、`x86-simd-sort`、`svml`、`pythoncapi-compat`、`pocketfft` 都是子模块，`--depth 1` 克隆时是空目录，构建会报 `Missing the highway git submodule`。用 `git submodule update --init --recursive` 取回。
3. **构建目录会被旧配置污染**：第一次用 3.12 构建失败后留下了 `build/cp312`，重跑时 meson-python 复用了它，继续按 3.12 编译。删掉 `build/` 重新构建才正确配成 cp313。
4. 另：ninja 在 venv 里时，构建子进程的 PATH 里没有它，meson-python 报找不到 ninja——调用 pip 时把 `.venv313/bin` 加进 PATH 解决。

构建命令（可编辑安装）：

```bash
export PATH="$HOME/github-lab/31-numpy/.venv313/bin:$PATH"
cd ~/github-lab/numpy
~/github-lab/31-numpy/.venv313/bin/pip install --no-build-isolation -e .
```

## 核心理解

### 1. ndarray：五个字段就是全部

`PyArrayObject_fields`（`numpy/_core/include/numpy/ndarraytypes.h`）：

```c
char *data;            // 原始数据缓冲指针
int nd;                // 维数
npy_intp *dimensions;  // 每维长度（shape）
npy_intp *strides;     // 每维“跳多少字节”
PyObject *base;        // 拥有数据的对象（视图指向原始数组，且会“塌缩”）
PyArray_Descr *descr;  // dtype
int flags;             // C_CONTIGUOUS / F_CONTIGUOUS / WRITEABLE 等
```

- `dimensions` 和 `strides` 一次分配（`npy_alloc_cache_dim(2 * nd)`），strides 紧跟在 dimensions 后面。
- 创建入口 `PyArray_NewFromDescr_int`（`ctors.c`）：先算总字节数（带溢出检查，`npy_mul_sizes_with_overflow`），再由 `_array_fill_strides` 按 C 或 F 顺序填 strides，同时算出连续性 flags；`data == NULL` 时按 dtype 的 `NEEDS_INIT` 决定 `calloc` 还是 `malloc` + 零填充循环；**0 元素数组也分配 1 字节**，保证 `arr.data` 能正常暴露。
- `base` 的语义（实测验证）：`np.arange(12).reshape(3, 4)[1].base` 不是 reshape 出来的 `(3,4)` 数组，而是最初的 1 维 arange 结果——视图链在创建时就被“塌缩”到最原始的拥有者，避免 base 链越拉越长。
- 每个数组对象可带自己的内存分配器（`mem_handler`，`PyDataMem_GetHandler()`），这是 NumPy 2.x 才有的 per-object 分配钩子。

### 2. 视图与 reshape：能算指针就不搬数据

- 切片、转置（`a.T` 只是交换 shape/strides）、`reshape` 都是视图优先：`a[:, ::2].reshape(-1)` 能成视图，因为扁平化后元素偏移是均匀间隔（0,16,32,… 字节），只需把 strides 改成 16；`a[::2, ::2].reshape(-1)` 偏移是 (0,16,64,80)，不均匀，只能拷贝。实测两者都验证过。
- **广播就是 stride = 0**：`PyArray_BroadcastToShape`（`iterators.c`）里，尺寸为 1 的维直接把 stride 置 0，迭代时永远读同一元素；不兼容（既非 1 又不等）就报错。`np.broadcast_to` 返回的视图是只读的（WRITEABLE 为 False）。
- `flags` 的 C_CONTIGUOUS / F_CONTIGUOUS 是在创建和每次可能改变布局的操作后由 `PyArray_UpdateFlags` 重新算出来的，不是存下来的常量。

### 3. dtype 体系：描述符 + DTypeMeta

- `PyArray_Descr`：`typeobj`（标量类型）、`kind`（`'f'`/`'i'`/`'U'`…）、`type`（单字符码）、`byteorder`、`type_num`、`elsize`、`alignment`、`metadata`、`hash`。NumPy 2.x 的描述符分 legacy 与新式两套，`NPY_DT_is_legacy` 区分。
- 类型提升走 NEP 50（弱提升）：**Python 标量是“弱”的**——`int32 数组 + Python int` 仍是 int32，`float32 数组 + Python float` 仍是 float32；只有“数组 + 数组”才按值域提升（int32 + float64 数组 → float64）。Python int 超出目标 dtype 范围时按值报错（`int8 数组 + 1000` 抛 `OverflowError`）。
- `casting` 四档：`no` / `equiv` / `safe` / `same_kind` / `unsafe`。实测纠正过一个直觉错误：int64 → int32 是 `same_kind`（同为有符号整数）所以放行，只有 `safe` 才拦。

### 4. ufunc：四段流水线

`np.add(a, b)` 的真实路径（`numpy/_core/src/umath/ufunc_object.c`）：

1. **解析（resolve）**：按操作数 DType + casting 规则选 `PyArrayMethod`（NEP 43 的 ArrayMethod 机制，`resolve_descriptors`）；legacy 的 `ufunc_type_resolution.c` 文件头自己写着“应尽快删掉”，现代路径已不走它。
2. **准备**：`PyUFunc_GenericFunctionInternal` 设输入/输出 flags（`where=` 时输出加 `NPY_ITER_WRITEMASKED`），`check_for_trivial_loop` 判断能否走轻量路径。
3. **走访（NpyIter）**：`execute_ufunc_loop` 用 `NpyIter`（`nditer_api.c` / `nditer_constr.c`）统一处理广播、对齐、缓冲（`npyiter_find_buffering_setup` / `npyiter_allocate_buffers`，非连续输入先拷进连续缓冲再算）；单输出且可 trivial 时走 `try_trivial_single_output_loop`，跳过重的迭代器。
4. **内循环（inner loop）**：真正的元素运算在 `loops*.dispatch.c.src` 模板生成、`NPY_CPU_DISPATCH` 按 CPU 特性（AVX512/AVX2/SSE…，highway 子模块提供 SIMD 抽象）编译多份，运行时挑最快的一份。`fast_loop_macros.h` 给内循环提供重叠检查等辅助宏。
- `reduce` / `accumulate` / `reduceat` 不是另外的函数，是同一个 ArrayMethod 上挂的**归约循环**（`NPY_METH_get_reduction_loop`）；多输出归约的描述符布局是 `[acc_0..acc_{n-1}, stream, out_0..out_{n-1}]`。
- `where=` 不传 `out=` 时，未选中的位置是**未初始化内存**（上游会发 UserWarning）——实测踩过，改传 `out=` 后才确定。

### 5. C 与 Python 的分工

- Python 层（`numpy/_core/numeric.py`、`fromnumeric.py`、`_methods.py`、`_asarray.py`）只做：参数归一化、默认值、dispatch（`__array_function__`，NEP 18，`overrides.py` 的 `array_function_dispatch` 装饰器）、把调用翻译成 C 入口。
- 约简（`sum`/`mean`/`var`/`std`…）在 `_methods.py` 里是 Python 函数，核心是调 `umath.add.reduce` 等 ufunc 归约；`mean` 先 `sum` 再除以元素数（`_count_reduce_items`），`var` 用两遍算法（先均值、再平方差求和）保证数值稳定。
- `linalg`：Python 层（`_linalg.py`）+ LAPACK 包装；本机构建时没找到系统 BLAS/LAPACK，走自带的 `lapack_lite`（f2c 翻译的参考实现），上游 `test_blas64_geqrf_lwork_smoketest` 因此 xfail（“Numpy not compiled with 64-bit BLAS/LAPACK”）。`fft` 用 pocketfft 子模块（C++）。
- 整个核心是一个扩展模块 `_multiarray_umath`（multiarray 与 umath 合并编译，`numpy/_core/meson.build` 里把两边的目标拼进同一个模块），Python 层 `import numpy` 时只加载它一次。

### 6. 与之前项目的对照

- **vs Lua（#17）**：两者都是“小核心 + 可组合原语”，但 Lua 的值是 16 字节 tagged value、靠解释器循环；NumPy 的值是 C 数组里的原始字节、靠向量化内循环。Lua 的表是哈希表，NumPy 的数组是“shape + strides”描述的连续内存——后者把“结构”压到最薄，换来零拷贝视图和广播。
- **vs SQLite（#13）**：SQLite 的 VDBE 是寄存器机、逐条指令解释；NumPy 的 ufunc 是“选好内循环后整段内存批量跑”，没有逐元素解释开销。两者的共同点：都用“编译一次、多次执行”的思路（SQLite 编译 SQL 成字节码，NumPy 把类型解析结果缓存成 ArrayMethod）。
- **vs Redis（#18）**：Redis 的 robj 按大小升降级编码，NumPy 的 dtype 按元素大小定 strides——都是“按数据特征选表示”的工程取舍。

### 对纯软件方向的价值

- 自研下载器/工具要做数值处理、进度统计、速率估算（EMA 在 tqdm #28 里见过）时，NumPy 是现成的答案；更重要的是它的**设计清单**可直接照抄：视图优先（算指针不搬数据）、广播（stride=0）、类型解析与执行分离（ArrayMethod）、内循环多份编译运行时挑（CPU dispatch）、Python 薄壳 + C 核心。
- 构建教训：大项目从源码构建时，子模块、Python 版本下限、构建目录残留配置是三大坑，README 里“构建环境”一节就是以后复用的检查清单。

## 自写验证说明

`31-numpy/test_numpy_verify.py`，82 项，分 10 组：内存模型（创建/视图/拷贝/转置/reshape）、NEP 50 类型提升、广播、索引、ufunc（含 out=/reduce/accumulate/where=/casting）、线性代数、排序统计、随机/FFT、视图与 dtype 重解释、杂项 API。运行方式（必须在仓库目录之外跑，否则会导入未编译的源码树）：

```bash
cd /tmp
github-lab/31-numpy/.venv313/bin/python ~/github-lab/31-numpy/test_numpy_verify.py
# checks passed: 82, failed: 0
```

修测试时钉死的五个实测边角（全是我测试写错，查源码/实测纠正的）：

1. `a[1].base is a` 为 False——`a` 本身是 reshape 视图，base 会塌缩到最初的 arange 结果，正确断言是 `v.base is a.base`。
2. `a[:, ::2].reshape(-1)` 是视图不是拷贝——扁平化后偏移均匀（stride 16 即可）；要强制拷贝得用偏移不均匀的 `a[::2, ::2]`。
3. `where=` 不传 `out=` 时输出是未初始化内存，必须显式传 `out=`。
4. int64 → int32 是 `same_kind`（放行），只有 `casting="safe"` 才拦。
5. `np.linalg.eigvals` 返回 complex 数组，`sorted()` 会报 `TypeError`，要先取 `.real`。

## 诚实缺口

- 上游只跑了 7 个测试文件（multiarray/ufunc/numeric/dtype/nditer/linalg/fft），完整套件（`numpy/` 下全部 `tests/`，含 random、ma、polynomial、f2py、char、strings 等）没跑。
- `f2py`、`numpy.ma`、`polynomial`、`random`（`_generator`/`_bit_generator`）、`core/code_generators` 只扫了结构或没读；`_multiarray_umath` 的 Cython 部分（`.pyx`）没逐行读。
- 没跑性能基准（`benchmarks/`）；没测多线程/BLAS 链接版本（本机构建用 lapack_lite 兜底，无系统 BLAS）；没跑 valgrind/ASan。
- 上游跳过项：test_multiarray 70 个跳过里有 2 个是环境原因（缺 `_testbuffer` 模块、`concurrent.interpreters` 需 Python 3.14+）；linalg 1 个跳过是 CI 防 OOM，1 个 xfail 是无 64 位 BLAS/LAPACK。
