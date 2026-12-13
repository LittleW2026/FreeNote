# #91 skypjack/entt — C++ 实体组件系统（ECS）

- **版本**：4.1.0（master，commit `1dcd7aab6548786f7672ff578639188bd2f0d837`，2026-12-12）
- **Star**：13,318（队列核实）｜**许可证**：MIT（仓库根 LICENSE；文档 CC BY 4.0，logo CC BY-SA 4.0）
- **状态**：**已完成并计入**（2026-12-12 补跑：自写验证 56 项全过两次一致，上游 ctest 15/15、gtest 合计 1,692 用例全过）。进度 81/100 → 82/100。
- **克隆**：`github-lab/entt/`，`--depth 1`，8.3 MB

## 经过

2026-12-12 09:06 派发。克隆一次成功（约 3 秒），HEAD 为
`storage: fix an issue with in-place delete after the changes for reentrant destructors`。
随后工具结果触发执行风险检查，按已定先例只做只读分析，自写验证 56 项写好未跑。
2026-12-12 11:09 统一批准 21 个补跑项目都跑，本项目按轻到重顺序第三个补跑，
验证全部跑完并计入（详见文末「补跑结果」）。

## EnTT 是什么

EnTT 是一个 header-only 的现代 C++ 库，核心是一个实体-组件-系统（ECS）框架，
另附一整套游戏开发常用工具：信号/事件分发、运行时反射、资源缓存、进程调度、
静态多态、服务定位、执行图。作者 Michele Caini（skypjack）自称最初是为“打败
另一知名开源 ECS 库”而写，后来目标变成“又快、功能又全”。它被 Mojang 用在
Minecraft、Esri 用在 ArcGIS Runtime SDK 里，README 自称“在每一个能想到的平台
上都被充分测试过”。要求 C++20，CMake 3.28+，另有 Bazel 支持。

为什么是 ECS：游戏里“继承树”一深就烂——`Enemy : Character : GameObject`
这种层级一加新行为就得改基类或多重继承。ECS 把东西拆成三样：

- **实体（entity）**：只是一个 id，没有任何数据和行为；
- **组件（component）**：纯数据结构体（位置、速度、血量），挂在实体上；
- **系统（system）**：纯逻辑，遍历“同时有 A、B 组件”的实体做事。

行为靠组合拼出来，不是靠继承长出来。EnTT 的卖点是这套组合在编译期几乎零成本：
不用事先声明组件表（`entt::registry registry;` 直接用，组件随用随挂），
不用 bitset 标记实体类型，存储按组件类型分池，迭代只付出你用的那部分代价。

## 架构：一句话

```
entt::registry（中央登记处）
 ├─ entities: basic_sparse_set<Entity> 实体 id 池（版本化）
 ├─ pools: dense_map<id, sparse_set*> 每个组件类型一个 storage
 ├─ groups: 排序过的 storage 组合 全拥有组 = 连续数组直访
 └─ ctx: context 每个 registry 一份的上下文变量
storage<T> : basic_sparse_set<Entity> 组件池 = 稀疏集 + 紧凑数组
 ├─ sparse: 分页稀疏数组（页 4096） 实体 -> 紧凑下标，O(1)
 └─ packed: 紧凑数组 + 组件 payload 迭代就是顺序扫数组，缓存友好
```

### 模块表（`src/entt/`，93 个头文件，共 23,811 行）

| 模块 | 关键文件 | 职责 |
| --- | --- | --- |
| entity | `entity.hpp`、`sparse_set.hpp`、`storage.hpp`、`registry.hpp`、`view.hpp`、`group.hpp`、`snapshot.hpp`、`organizer.hpp` | ECS 核心：实体编码、稀疏集、组件池、注册表、视图/组、快照、任务图 |
| signal | `delegate.hpp`、`sigh.hpp`、`dispatcher.hpp`、`emitter.hpp` | 类型擦除委托、信号、事件分发器（立即触发 + 入队延后）、CRTP 事件发射器 |
| meta | `meta.hpp`（1,848 行）、`factory.hpp`、`resolve.hpp` | 无宏运行时反射：注册类型/成员/函数/构造/基类/转换，`meta_any` 类型擦除值 |
| core | `hashed_string.hpp`、`type_info.hpp`、`family.hpp`、`monostate.hpp`、`any.hpp`、`ident.hpp` | 基础设施：编译期 FNV-1a 哈希串、类型信息、每类型递增 id、全局单例、any |
| container | `dense_map.hpp`、`dense_set.hpp`、`table.hpp` | 稀疏集打底的哈希表/集合（连续存储 + 稀疏索引，迭代顺序稳定） |
| graph | `adjacency_matrix.hpp`、`flow.hpp`、`dot.hpp` | 有向图邻接矩阵、执行图构建器（声明读写依赖 → 拓扑排序）、Graphviz 导出 |
| resource | `cache.hpp`、`resource.hpp`、`loader.hpp` | 资源缓存：loader 造 `shared_ptr`，`resource<T>` 句柄，load 去重 |
| process | `process.hpp`、`scheduler.hpp` | 进程（每 tick 跑一次，succeeded/failed/aborted 三态）+ 调度器 |
| poly | `poly.hpp` | 静态多态：给任意类型套一个接口虚表，不用继承 |
| locator | `locator.hpp` | 服务定位器：按类型取全局服务 |
| stl | `stl/*.hpp` | 自带 STL 轻量实现（可替换标准库实现，库本身不强制依赖 std） |
| tools | `davey.hpp` | 杂项工具 |

另有 `single_include/entt/entt.hpp`（3.5 MB 单头文件合并版）和 `natvis/`（VS 调试可视化）。

## 关键机制（源码核对）

- **实体编码**（`entity/entity.hpp`）：默认 32 位实体 = 低 20 位序号（`entity_mask = 0xFFFFF`，约 100 万实体）+ 高 12 位版本（`version_mask = 0xFFF`）。销毁后序号复用、版本 +1，旧 id 自动失效（防悬空引用）；`null`/`tombstone` 是全 1 的特殊值。另有 64 位版（32+32）。`entt_traits` 支持自定义实体类型（枚举或带 `entity_type` 的类型），`ENTT_SPARSE_PAGE` 默认 4096。
- **稀疏集**（`entity/sparse_set.hpp`，1,076 行）：核心数据结构。`sparse` 是分页数组（页按需分配、初值 null），`packed` 是紧凑数组；实体 → `sparse[page][offset]` 查下标，`packed` 存实体本身。删除有三种策略：`swap_and_pop`（尾元素填坑，默认，最省内存）、`swap_only`（只换不弹，用 `head` 分隔有效区，用于需要指针稳定的组）、`in_place`（原地留墓碑，指针稳定、配合层次结构等场景）。迭代就是顺序扫 `packed`，缓存友好。
- **组件池**（`entity/storage.hpp`，1,214 行）：每个组件类型一个 `basic_storage<T>`，继承稀疏集再加一平行 `payload` 数组存组件值。三种特化：普通类型、空类型（ETO，不占 payload，`page_size` 为 0）、`void`（只有存在性）。`component_traits<T>` 可定制：`in_place_delete`（不可移动的类型自动原地删除）、`page_size`（默认 `ENTT_PACKED_PAGE` 1024）。
- **注册表**（`entity/registry.hpp`，1,181 行）：`pools` 是 `dense_map<类型哈希, 池指针>`，组件类型按需创建，随用随挂，无需事先声明。`create/emplace/emplace_or_replace/patch/replace/remove/destroy/valid/all_of/any_of/get` 全套 CRUD；`ctx()` 提供每注册表一份的上下文变量；`sort` 可按组件值排序实体；轻量句柄是 `entt::handle{registry, entity}` 直接构造（registry 本身没有 `handle()` 方法，补跑实测）。
- **观察者**（`entity/mixin.hpp`）：存储通过静态 mixin 挂信号：组件类型只要定义了 `on_construct(registry&, entity)` / `on_update` / `on_destroy` 成员就会被自动接上；注册表暴露 `on_construct<T>()` 等返回 sink，可 `.connect<&fn>()`。不需要就关掉（`ENTT_NO_MIXIN`），这就是“按需付费”。
- **视图**（`entity/view.hpp`，1,148 行）：`registry.view<A, B>()` 是多组件交集；迭代时自动选最小的那个池当候选集驱动，再到别的池查存在性——交集越小越快。支持 `entt::exclude<C>`、const/非 const 混合、range-for + `each()` 回调；另有 `runtime_view`（运行时才定组件类型）。视图是轻量对象，可创建一次反复用。
- **组**（`entity/group.hpp`，1,052 行）：视图的“付费加速版”。全拥有组会把拥有的组件池排序，让同组实体在各池里排在同一段连续区，之后可直接拿 `T**` 裸指针数组批量访问，代价是建组时排序 + 维护约束（拥有组件不能在组外乱删、组内实体不能再单独删组件）。分全拥有/部分拥有/非拥有三种。
- **组织器**（`entity/organizer.hpp`，437 行）：系统调度。从系统函数签名推断读写哪些组件，建成邻接矩阵任务图，拓扑排序后执行，读-读可并行、写-写串行。`emplace<函数指针>("名字")` 注册，`graph()` 取顶点表。
- **信号**（`signal/`）：`delegate<Ret(Args...)>` 是类型擦除的可调用物（存函数指针 + payload，可接自由函数/成员函数/lambda）；`sigh` 是多播信号（裸信号用 `entt::sink{sig}.connect<&fn>()` 连接、`publish()` 发布，sigh 本身没有 `sink()` 方法，补跑实测）；`dispatcher` 是事件总线：`trigger` 立即发，`enqueue` 入队，`update<T>()` 统一排空；`emitter` 是 CRTP 基类，给自家类挂事件能力。
- **反射**（`meta/`）：`meta_factory<T>{}.type("名").data<&T::x>("x").func<&T::f>("f").ctor<int>().base<Base>().conv<int>()` 链式注册；`entt::resolve<T>()` / `resolve(id)` 取 `meta_type`，`.data(id)` / `.func(id)` 读写调用，`meta_any` 是类型擦除的值容器（带 `cast<T>()`、`allow_cast`）。无宏，全靠模板 + `type_hash`；每个 `meta_ctx` 一份独立注册表，DLL 友好。
- **快照**（`entity/snapshot.hpp`）：`basic_snapshot` 把实体 + 组件写进 archive，`basic_snapshot_loader` / `basic_continuous_loader` 读回（后者支持增量同步）；archive 是模板参数，测试用 cereal。
- **图与流程**（`graph/flow.hpp`）：`flow` 构建器按任务声明的读写依赖自动加边、插同步点，`adjacency_matrix` 存图，`dot.hpp` 导出 Graphviz。
- **其他**：`dense_map/dense_set` 是稀疏集打底的哈希表（迭代顺序 = 插入顺序的紧凑数组，删除 swap-and-pop）；`poly` 给定接口 concept 造虚表；`locator<T>::value_or()` 按需构造服务；`resource_cache<Type>`（loader 是默认模板参数）以 id 去重加载，`resource<T>` 是 `shared_ptr` 包装的句柄。

## 设计取舍（`docs/md/entity.md`）

- **无类型、无线位集**：不用编译期声明组件表，也不用运行时 bitset 标记实体“是什么类型”。实体就是 id，类型信息只活在各自的池里。代价是跨池查询要多一次查表，换来的是 API 简单 + 组件随用随挂。
- **按需付费**：信号、分组、排序、快照全是可选件。默认路径（创建/销毁/遍历）不为你不用的功能买单；要性能就显式建组、显式排序。
- **全有或全无**：任何组件类型都能拿到 `T**` 连续数组——这是很多工具（组、快照、组织器）的前提。代价是组对池的排序有维护成本，且组内实体的组件增删受约束。

## 上游测试（补跑实测）

- 测试文件 124 个 `.cpp`，共 37,329 行；`TEST` 宏约 752 个（只读统计）。
- 默认 `ctest`（`-DENTT_BUILD_TESTING=ON`）建 15 个测试可执行文件：config、config_ext、container、core、entity、entity_no_mixin、graph、locator、meta、poly、process、resource、signal、stl、stl_ext。补跑实测 **15/15 全过**（总耗时 0.5 秒），gtest 用例合计 **1,692 个**（entity 854、meta 381、core 184、container 81、signal 48、graph 46、poly 22、process 20、resource 20、stl_ext 18、entity_no_mixin 8、locator 5、stl 3、config 1、config_ext 1）。
- GTest 默认用 `FetchContent` 从 github.com 拉 main 分支；补跑改用 `-DENTT_FIND_GTEST_PACKAGE=ON` + 系统 GTest 1.14.0，未联网。cmake 3.28.3（刚好满足 3.28+ 要求）、g++ 13.3，`-j2` 构建约 4.5 分钟。
- 可选目标未跑：benchmark（`ENTT_BUILD_BENCHMARK`）、example、lib（DLL/插件跨边界测试，需 FetchContent 拉 `cr`）、snapshot（需 FetchContent 拉 cereal v1.3.2）。

## 诚实缺口

- 性能宣称（“比竞品快、内存更省”）未实测，README 自己也拒绝贴 benchmark 对比；benchmark 目标未跑。
- snapshot/lib 两个可选测试目标未跑（都要 FetchContent 联网拉 cereal/cr）。
- 只读了核心头文件与文档，未细读 `meta.hpp` 全文（1,848 行）、`view.hpp`/`group.hpp` 的迭代器细节、`snapshot` 的 archive 协议、`flow` 的同步点插入逻辑。
- ~~未验证 `single_include/entt/entt.hpp` 是否与 `src/` 完全一致（脚本生成，正常应一致）~~ **已补（2026-12-13），且推翻原假设：不一致，仓库里的 single_include 是旧版。** 在副本目录跑 `python3 scripts/amalgamate.py -c scripts/config.json -s . -v yes` 重新生成后与仓库版 diff：生成版 91,768 行 / 2,779,080 字节，仓库版 116,037 行 / 3,613,213 字节，diff 为生成版独有 3,797 行、仓库版独有 28,066 行，SHA256 不同。根因是版本没跟上：`src/entt/config/version.h` 为 4.1.0，仓库 `single_include/entt/entt.hpp` 里 `ENTT_VERSION_MINOR` 仍为 0（即 4.0.0）；结构上仓库版还含 src 已移除的 `stl/cmath.hpp`、`stl/ios.hpp`、`stl/limits.hpp`、`stl/ostream.hpp`、`stl/sstream.hpp` 等旧包装头，生成版则有新增的 `stl/cassert.hpp`、`stl/compare.hpp`。冒烟编译（registry 建实体、挂 `int` 组件读回 42）三路都过：src 版与新生成版打印 `4.1.0 42`，仓库 single_include 版打印 `4.0.0 42`——即 single_include 能用，但用的是上一小版本的代码，与 src 不是同一份。原克隆未改动（生成在副本目录）。

## 补跑结果（2026-12-12）

11:09 统一批准后按轻到重顺序第三个补跑，全部跑通，未弹审批卡：

1. 环境：g++ 13.3（C++20）、cmake 3.28.3、系统 GTest 1.14.0 已装。
2. 上游：`cmake -B build -DENTT_BUILD_TESTING=ON -DENTT_FIND_GTEST_PACKAGE=ON`（绕开 FetchContent，未联网），`cmake --build build -j2` 约 4.5 分钟，`ctest --test-dir build` **15/15 全过**，gtest 合计 1,692 用例。
3. 自写验证 `test_entt_verify.cpp` **56/56 全过，两次运行一致**（实体编码/CRUD/槽位复用版本+1/视图交集与 exclude/组/观察者/信号/分发器/反射/哈希串/dense_map/进程调度/资源缓存去重/组织器/handle）。标“待实测核对”的 meta set/get/cast 两处实测形态正确：`data.set(probe, 9.f)`、`data.get(probe).cast<float>()`。
4. 分析阶段推断错了 6 处 API（都是验证脚本写错、非库 bug，已按头文件改正）：`entt::process` 是 `basic_process<uint32_t>` 别名（无 CRTP 派生参数、状态转换调 `succeed()` 而非回调 `succeeded()`、派生类须继承基类构造收 allocator）；registry 无 `size()`（实体数走 `storage<entity>().size()`）；sigh 无 `sink()` 方法（`entt::sink{sig}` 构造）；`resource_cache<Type>` 类型在前、loader 是默认参数；registry 无 `handle()` 方法（`entt::handle{registry, e}` 直接构造）；`.type("x"_hs)` 只注册 id 不存名字、`meta.name()` 为空，要存名字须用 `const char*` 重载。
5. 计入：进度 81/100 → 82/100，未计入清单 19 → 18 个。
