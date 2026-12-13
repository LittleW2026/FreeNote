# #90 martinus/robin-hood-hashing（C++ 高性能哈希表）

- 仓库：https://github.com/martinus/robin-hood-hashing
- 版本：master，commit `7697343`（2026-12-12 克隆，`--depth 1`），CMake 声明版本 3.11.5
- 协议：MIT；Star 1,623（队列核实）
- 状态：**已完成，计入。进度 73/100 → 74/100。**
- 克隆：`github-lab/robin-hood-hashing/`

## 一句话

单头文件（`src/include/robin_hood.h`，2,544 行）的 `std::unordered_map/set` 替代品：开放寻址 + Robin Hood 置换 + 每槽一个 info 字节做指纹过滤，比 `std::unordered_map` 更快、更省内存；作者已停止维护（README 顶部声明），继任者是同一作者的 `ankerl::unordered_dense`。

## 理解总结

### 核心数据结构：Table（`detail::Table<IsFlat, MaxLoadFactor100, Key, T, Hash, KeyEqual>`）

- **内存布局一次 malloc**：`[Node × 2^n | info × 2^n | 哨兵]`。节点数组和 info 字节数组是同一块分配里的两段，info 紧跟在节点后面；末尾多一个哨兵字节（=1），让迭代器 `++` 走到末尾时无需存下标就能停下。
- **表大小恒为 2 的幂**，用掩码 `mMask` 取下标；默认最大负载因子 80%（`MaxLoadFactor100 = 80`，编译期模板参数，可改）。
- **info 字节是全部性能 tricks 的载体**：0 = 空槽；非 0 = `mInfoInc + 哈希高位指纹`。初始 `mInfoInc = 32`（即 `1 << 5`），所以 info 低 5 位是指纹、高位是探测距离（以 32 为单位）。查找时先比 info 字节——不相等直接跳过，连 key 比较都省了；相等才比 key。这是它比 `std::unordered_map` 快的关键之一（后者每个桶都要比 key）。
- **Robin Hood 置换**：插入时从理想位置线性探测，`nextWhileLess` 跳过所有“比新元素更富”的槽（探测距离更小、即离家更近的元素）；找到第一个“不比新元素富”的槽就定为插入点，再用 `shiftUp` 把中间的元素整体右移一格（info 各加 `mInfoInc`）。新来的“穷”元素抢走靠前的位置，被挤走的元素探测距离 +1。效果是所有元素的探测距离方差被压平，最坏查找有上界——这正是 Robin Hood 哈希的本意：劫富济贫。
- **删除**：`shiftDown`，不是留墓碑，而是把后面同一簇的元素逐个左移回填（info 各减 `mInfoInc`），直到遇到空槽或距离为 0 的元素。没有墓碑，所以删除不污染探测链，表不会越删越慢。
- **info 字节溢出有自救**：距离以 `mInfoInc` 为单位记在 1 字节里，距离太大时会溢出。`try_increase_info()` 把 `mInfoInc` 折半、所有 info 字节右移 1 位（用 `uint64_t` 一次处理 8 个字节：`(val >> 1) & 0x7f7f…`），相当于把一位哈希指纹让给距离计数；`mInfoInc` 最小到 2，再小就不能用 `shiftUp/shiftDown` 了，只能扩容。
- **空表零分配**：构造时不分配任何内存（`mKeyVals`/`mInfo` 都指向 `&mMask` 这个哑地址），第一次插入才分配 8 个元素。查找空表也能正常工作。
- **扩容**：满了就翻倍重建（`rehashPowerOfTwo`），旧元素用 `insert_move` 逐个搬过去；旧内存不立即 free，而是放进 `DataPool`（BulkPoolAllocator 的空闲链）复用，避免分配峰值。

### flat 与 node 两种布局，编译期自动选

- `unordered_flat_map`：值直接存在节点数组里（`DataNode<M, true>`），访问最快、无间接，但元素引用在扩容时失效，且大对象搬移贵。
- `unordered_node_map`：值存在堆上（`DataNode<M, false>`，指针 swap），引用稳定（仅迭代器不保证），搬移只是指针交换。
- `unordered_map` 自动选：`sizeof(pair<Key,T>) <= 6*sizeof(size_t)` 且 pair 可无异常移动构造/赋值 → flat，否则 node。小对象默认走 flat，大对象默认走 node；也可以显式指定 `unordered_flat_map` / `unordered_node_map`。节点版用自定义 `BulkPoolAllocator`（批量分配、析构时统一释放、空闲块复用，分配次数少、无峰值）。
- 自写验证实测：`unordered_map<int,int>::is_flat == true`；`unordered_map<string, BigValue>::is_flat == false`；node 表在 10 万次插入触发多次重哈希后，之前取到的 `&nm[3]` 指针仍然有效、值正确。

### 哈希：宁可多算一步，也不用裸 std::hash

- 整数：`hash_int`，MurmurHash3 风格的乘法+移位混合（`x ^= x>>33; x *= 0xff51afd7ed558ccd; x ^= x>>33`）。
- 字符串：`hash_bytes`，MurmurHash2 风格（乘数 `0xc6a4a7935bd1e995`，r=47），按 8 字节块处理，尾部用 fallthrough switch 逐字节拼。
- 其他类型：`robin_hood::hash<T>` 继承 `std::hash<T>` 再多做一次 `hash_int` 混合——专门防“恒等哈希”这种烂哈希。
- `keyToIdx` 里还会再乘一次 `0xc4ceb9fe1a85ec53` 再移位，作为最后一道防线；哈希的低 5 位留给 info 指纹，剩下的位取下标。
- **设计上对烂哈希是“宁可崩也不慢”**：README 原话——烂哈希不会像 `std::unordered_map` 那样只是变慢，而是直接抛 `std::overflow_error`。自写验证实测：恒等哈希（所有 key 哈希为 0）插入 500 个 int，在第 127 个后抛 `std::overflow_error`，符合文档。

### API 与 std::unordered_map 的差异（实测发现）

- **没有 `bucket_count()`**：容量用 `mask() + 1` 表示；构造函数的 `bucket_count` 参数被忽略（注释写明“由标准规定但我们可以忽略”）。
- 有 `reserve` / `rehash` / `max_load_factor` / `load_factor` / `operator[]` / `at`（缺键抛 `std::out_of_range`）/ `insert_or_assign` / `try_emplace` / `emplace_hint`，异构查找（`const char*` 查 `string` 键）可用。
- C++14 默认（CMake 可选 11/14/17），单头文件直接 `#include "robin_hood.h"` 就能用；也可以当 CMake INTERFACE 库装。

### 为什么这样做、意义是什么

- `std::unordered_map` 是“每个桶一条链表 + 逐个 new 节点”的实现：指针追逐多、缓存不友好、每次插入都分配。robin_hood 把它改成“连续数组 + 开放寻址 + info 指纹过滤”，一次遍历命中的数据基本都在同一缓存行里，内存也只有 `std::unordered_map` 的零头。作者的基准测试结论是“总是名列最快、内存远少”。
- 这个模式后来成了行业标准做法：Abseil 的 SwissTable、Rust 的 hashbrown、以及作者自己的继任者 `unordered_dense`，用的都是“控制字节/元数据 + 开放寻址”同一套思想。这个仓库是这条路线的早期代表作之一，读它等于读懂了现代高性能哈希表的原型。
- 历史地位：2019 年左右最快的开源哈希表之一；现在已停止维护，作者明确指向继任者 `ankerl::unordered_dense`。学它是为了理解原理，不是为了在新项目里直接用它。

## 实测结果（全部本地、零外网）

环境：g++ 13.3.0、cmake 3.28.3、Release、`-j2`。构建约 107 秒。

### 自写验证：57/57 全过

文件：`test_rh_verify.cpp`，编译：`g++ -std=c++14 -O2 -I../robin-hood-hashing/src/include test_rh_verify.cpp -o test_rh_verify`。

覆盖：空表零分配与 `mask()==0`、插入/查找/删除/重插、迭代求和、拷贝/移动/交换、flat/node 自动选择与 node 引用稳定性、reserve 后容量为 2 的幂且负载因子 ≤0.8、set 基础操作、异构查找、1 万个 string 键、哈希均匀性、`insert_or_assign`/`try_emplace`/`emplace_hint`、100 万 int 插入+查找性能对照。

值得单拎的结果：

- **哈希均匀性**：10 万个顺序 int 经 `robin_hood::hash<int>` 散到 1,024 个桶，最差桶偏离均值 23.2%（自设阈值 25%，刚过线——顺序输入的雪崩混合不算完美，但够用）。
- **烂哈希实测抛错**：恒等哈希插入 500 个 int，在第 127 个后抛 `std::overflow_error`，与 README 文档一致。
- **性能对照**：100 万 int 插入+查找，robin_hood 72.2 ms vs `std::unordered_map` 78.9 ms（比值 0.91）。只快约 9%，没有 README 基准测试里“2 倍”那么夸张——int 键、单线程、reserve 过的场景下两者差距本来就小；这个库的优势主要在真实负载（string 键、混合操作、内存占用）上。

### 上游测试

- 队列建议是 `cmake -B build && ctest`，但**这个仓库没有注册任何 CTest 测试**（全仓无 `enable_testing`/`add_test`）。真正的上游测试是 doctest 二进制 `build/rh`，实测：
  - 默认运行（单元测试）：**127 个用例全过、0 失败、73 跳过；2,164,754 个断言全过**。73 个跳过全是基准测试（源码里标了 `doctest::skip()`）。
  - `nanobench` 套件（`./build/rh --no-skip --test-suite=nanobench`）：**7/7 全过**。
  - `bench` 套件（`./build/rh --no-skip --test-suite=bench`）：**跑不起来，是沙箱环境原因，不是库的问题**——第一个用例 `bench_distinctness` 即崩溃（SIGABRT）。根因已定位：该套件的 `app/benchmark.h` 用 Linux `perf_event_open` 读硬件性能计数器（CPU 周期、指令数、分支预测、缺页），而本沙箱拒绝该系统调用（自写探针实测 `perf_event_open(HW_CPU_CYCLES)` 返回 `EACCES`，`perf_event_paranoid=4`，且无 `perf` 工具）；`PerformanceCounters::fetch()` 对 fd=-1 做 `read` 失败后抛 `std::runtime_error("not enough bytes read - maybe monitor the same thing twice?")`，doctest 捕获为崩溃。`bench_find_random` 同样崩溃。库本身（`robin_hood.h`）与这条崩溃路径无关。

## 发现与诚实缺口

- 发现：API 不是 `std::unordered_map` 的完全替代——无 `bucket_count()`（用 `mask()+1` 代替）、构造函数 `bucket_count` 参数被忽略；顺序 int 键的哈希均匀性偏离 23.2%，刚过自设阈值。
- 发现：作者已弃坑，继任者是 `ankerl::unordered_dense`；这个仓库的价值在原理和历史地位，不建议新项目直接依赖。
- 缺口：`bench` 套件因沙箱禁 `perf_event_open` 没跑成（环境原因，已定位到系统调用一级）；~~没跑 sanitizer 构建（`RH_sanitizer` 选项存在，未启用）~~ **已补（2026-12-13）**：单独构建目录 `cmake -DCMAKE_BUILD_TYPE=Release -DRH_sanitizer=ON`（g++ 13.3，GNU 路径实际启用 `-fsanitize=address` + `-fsanitize=undefined,float-divide-by-zero,float-cast-overflow` + `-fsanitize=pointer-compare,pointer-subtract`，gold 链接，`-j2` 构建约 4.4 分钟），只跑默认单元测试（未跑 bench）：**127 个用例全过、0 失败、73 跳过（基准）；2,164,892 个断言全过**，`ASAN_OPTIONS=detect_leaks=1`、`UBSAN_OPTIONS=halt_on_error=1` 下无任何 sanitizer 报告，exit 0，约 3.8 秒。断言数比非 sanitizer 版的 2,164,754 多 138，应是随机种子相关用例的断言数浮动，非失败。没测 32 位构建。
- 补跑清单：无。本项目已完成计入，无需补跑。`bench` 套件如需在有 perf 权限的机器上跑：`./build/rh --no-skip --test-suite=bench`。
