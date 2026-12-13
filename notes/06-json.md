# #6 nlohmann/json —— 现代 C++ 的 JSON 事实标准

- 仓库：https://github.com/nlohmann/json
- 版本：**3.12.0**，commit `0d64be771432e05b25eca119918c666cf8e9aa0e`
- 许可证：**MIT** ｜ Star：**51,170**（队列核实数，2026-12-11）
- 语言：C++（C++11 起可用，单头文件 / 多头文件两种用法）
- 完成日期：2026-12-11

## 一句话收获

C++ 的答案是“把 JSON 值做成一个带模板参数的类，用编译期类型系统替你把 cJSON 里手工做的事（查类型、管内存、转数字）全包了”；代价是模板实例化带来的编译时间和二进制体积，以及几处“看起来安全、实际不安全”的边角（const `operator[]` 缺键是断言不是异常）。

## 测试结果（全部实测）

### 自写验证：90 项检查，0 失败

`test_json_verify.cpp`（C++17，`-I../json/include`），覆盖 15 组：

| 组 | 内容 | 结果 |
|---|---|---|
| 1 | 解析与取值：与 #2 cJSON 同一份 F103 配置 `{"dev":"f103","pins":[1,2,3],"cfg":{"baud":115200,"on":true}}` | 全过 |
| 2 | 类型安全：错类型 `get<T>()` 抛 `type_error`；`value()` 默认值不抛 | 全过 |
| 3 | 数字三分法：int64 min、uint64 max、超 uint64 落 float；`"1e"`/`"01"`/`"+1"`/`".5"` 严格拒绝；7 个 tricky double 往返无损；`0.1` 印 `0.1`、`1.0` 印 `1.0` | 全过 |
| 4 | 错误处理：`parse_error` 带字节位置（id 101）；`allow_exceptions=false` 返回 discarded；尾随内容拒绝 | 全过 |
| 5 | Unicode：`\u4e2d`、代理对 😀、孤代理对与非法 UTF-8 拒绝；默认出 UTF-8，`ensure_ascii` 转义 | 全过 |
| 6 | 重复键后值胜出 | 全过 |
| 7 | ADL：非侵入式 `to_json`/`from_json` 往返；`NLOHMANN_DEFINE_TYPE_INTRUSIVE` 宏 | 全过 |
| 8 | 构造与修改：initializer_list、`push_back`、`erase`、`merge_patch`（null = 删除键，RFC 7386） | 全过 |
| 9 | 二进制格式：CBOR / MessagePack / UBJSON 往返；CBOR 确定性编码 | 全过 |
| 10 | JSON Pointer：`/a/b/2/c` 访问、`flatten`/`unflatten` | 全过 |
| 11 | `ordered_json` 保持插入顺序；默认 `json`（`std::map`）按键排序 | 全过 |
| 12 | 比较：null < bool < number < object < array < string；数组字典序 | 全过 |
| 13 | 迭代 `items()`、`find`、`count` | 全过 |
| 14 | 序列化：`dump(2)` 缩进格式、往返相等 | 全过 |
| 15 | 与 cJSON 对照（行为级，见下） | 全过 |

### 单头文件版冒烟测试：通过

`test_single_header.cpp` 用 `single_include/nlohmann/json.hpp`（49,318 行 amalgamation）编译运行，`{"a":1}` 正常。

### 上游测试套件：精选 10 个目标，22,934,961 个断言，全过

完整套件有 204 个目标、615 个编译单元，在本机共享 CPU 上估算要 4 小时以上，改跑与本次理解最相关的 10 个目标（`cmake --build build --target …`，C++11 档）：

| 目标 | 断言数 | 结果 |
|---|---|---|
| test-regression1_cpp11 | 566 | 全过 |
| test-regression2_cpp11 | 101 | 全过 |
| test-udt_cpp11（ADL 用户类型） | 86 | 全过 |
| test-constructor1_cpp11 | 336 | 全过 |
| test-serialization_cpp11 | 162,084 | 全过 |
| test-deserialization_cpp11 | 1,076 | 全过 |
| test-json_pointer_cpp11 | 211,700 | 全过 |
| test-binary_formats_cpp11 | 239 | 全过 |
| test-unicode_cpp11 | 21,735,133 | 全过 |
| test-to_chars_cpp11（浮点最短表示） | 823,640 | 全过 |
| **合计** | **22,934,961** | **全过** |

**中间插曲（已查清，不是库的 bug）**：第一次跑 regression1 / binary_formats / unicode 有 12 个断言失败，原因是测试数据没下载——上游测试读 `build/test_files/` 里的外部语料（JSONTestSuite、jeopardy 等），`make_test_data_available.hpp` 会直接 REQUIRE 失败。跑 `cmake --build build --target download_test_data`（277MB）后三者全部通过。教训：跑上游套件前先下测试数据。

### 编译时间 / 体积对照（同一解析任务）

同一份“解析 F103 配置并取 baud”程序（`-O2`，本机实测；nlohmann 一次测量时上游构建在并行跑，时间偏高，仅作量级参考）：

| | 编译时间 | 二进制 |
|---|---|---|
| nlohmann/json | 约 39 s（含整套模板实例化） | 285,456 B |
| cJSON（C 文件 + 库） | 约 5 s | 37,136 B |

模板不是免费的：头文件一 include，编译器要实例化整套 `basic_json` 模板；cJSON 是两个 C 文件，编译完就完了。这是“易用性”换“编译时间”的账。

## 核心理解

### 1. 存储模型：一个 `data` + 一个 union

`basic_json` 本质上是：

```cpp
struct data {
 value_t m_type = value_t::null; // 9 种类型：null/object/array/string/
 json_value m_value = {}; // boolean/number_integer/number_unsigned/
}; // number_float/binary/discarded
data m_data;
```

- `json_value` 是 union：bool、int64、uint64、double 直接存在 union 里；object/array/string/binary 是**指针**，指向堆上用 allocator 创建的 `std::map` / `std::vector` / `std::string`（`create<T>()` 走 `AllocatorType`）。
- 类型枚举 `value_t` 刻意分了三种数字：`number_integer`（int64）、`number_unsigned`（uint64）、`number_float`（double）。cJSON 只有一个 `valuedouble` + `valueint`，数字全是 double，`115200` 和 `115200.0` 分不出来；nlohmann 分得清，`json(100).dump()` 是 `100`，`json(1.0).dump()` 是 `1.0`。
- 深拷贝是递归的（3.12 内部用 worklist 避免爆栈）；移动是 `take()`：只搬 `m_type` + `m_value` 两个字，源对象置 null，零分配。
- `discarded` 是第 10 种“类型”：解析回调拒绝某个值、或 `parse(..., allow_exceptions=false)` 失败时返回的占位值，不是合法 JSON 值。

### 2. 模板参数就是“可换零件表”

`basic_json` 有 11 个模板参数（默认都填好了就是 `nlohmann::json`）：

- `ObjectType` 默认 `std::map`（键有序，`dump` 按键排序）；换成 `ordered_map` 就是 `ordered_json`，保持插入顺序。
- `ArrayType` 默认 `std::vector`；`StringType` 默认 `std::string`；`NumberIntegerType` 默认 `int64_t`；`AllocatorType` 默认 `std::allocator`——想换静态分配（比如 目标 F103 场景）就换这个参数，不用改库代码。
- `JSONSerializer` 默认 `adl_serializer`（见 §5）；`CustomBaseClass` 可以给每个 json 值注入自定义基类。
- `with_object_t` / `with_array_t` / `with_string_t` 等别名就是“只换一个零件”的快捷方式。

这和 cJSON 的思路正好相反：cJSON 是“写死实现、留钩子”（`cJSON_Hooks` 换 malloc/free）；nlohmann 是“写死接口、模板换实现”。前者换内存分配容易、换容器难；后者换什么都行，但代价是模板。

### 3. 解析流水线：lexer → SAX → DOM

`json::parse()` 内部是三层：

```
输入（string / 流 / 迭代器）
 → input_adapter（统一成带缓冲的字节流）
 → lexer（词法：goto 状态机扫数字，见下）
 → parser（语法：sax_parse_internal 事件驱动）
 → json_sax_dom_parser（SAX 事件攒成 DOM 树；有回调时换 callback 版）
```

- **词法**：`lexer::scan_number()` 是手写 `goto` 状态机（`scan_number_minus` / `scan_number_zero` / `scan_number_any1` …），一次只看一个字节，逐字节进 `token_buffer`；字符串扫描用 `string_scan.hpp` 里 Per Vognsen 的移位 DFA 做 UTF-8 校验，可选 `JSON_USE_SIMDUTF` 换 simdutf 加速。
- **数字转换不走 strtod**：3.12 的 `number_parse.hpp` 是手写转换——整数逐位累加带溢出检测（溢出就退回浮点）；浮点用 Eisel-Lemire 算法（改编自 fast_float，配 `pow5_table.hpp` 的 5 的幂表），正确舍入且不用 locale/errno 的开销。cJSON 的 `parse_number` 是直接调 `strtod`，所以 `"1e"` 被宽松地解析成 1；nlohmann 的词法状态机先拒绝 `"1e"`，根本到不了转换。
- **SAX 中间层**：`parser` 不直接建 DOM，而是对 `json_sax` 接口发事件（`key` / `string` / `number_integer` / `start_object` …）。好处是同一套解析器能服务三种用途：建 DOM（`json_sax_dom_parser`）、只回调不建树（`json_sax_dom_callback_parser`，回调返回 false 就丢弃该值）、以及二进制格式（CBOR/MessagePack/UBJSON/BSON/BJData/BON8 共用 `binary_reader` + 同一套 SAX 事件）。
- **重复键**：合法 JSON，解析时后值胜出；3.12 的 callback 解析器里有 `duplicate_key_stash`——如果回调拒绝了新值，要把旧值恢复出来，而不是连旧值一起删掉。细节见 `json_sax.hpp:1920` 附近。

### 4. 序列化：Grisu2 最短浮点 + 严格的 UTF-8

- `serializer::dump_float`：非有限数（NaN/Inf）**静默写成 `null`**，不抛异常（`strict` 错误处理只管字符串里的非法 UTF-8）。和 cJSON 把非有限数印成 null 一致。
- 有限浮点用 `to_chars.hpp` 里的 Grisu2（binary32）/ Zmij（binary64，最短表示）：`dump(parse(x)) == x`，且 `0.1` 只印 `0.1` 不印 `0.1000000000000000055511151231257827`。printf 的 `%f`/`%g` 做不到最短往返，这是 #3 tiny printf 和它最大的能力差。
- 字符串默认直接出 UTF-8（不转义中文）；`dump(-1, ' ', true)`（`ensure_ascii`）才把非 ASCII 转成 `\uXXXX`。
- `dump(indent)` 是同一套 serializer 加缩进参数，不是另一份实现。

### 5. 类型转换：ADL 两段式

用户类型 ↔ JSON 走两段：

```
用户代码：json j = my_struct; / my_struct s = j.get<MyStruct>();
 → basic_json 构造/get 调用 JSONSerializer（默认 adl_serializer）
 → adl_serializer 转发给 ::nlohmann::to_json(j, val) / from_json(j, val)
 → ADL 在 val 所在命名空间找用户写的 to_json/from_json；
 找不到就用 detail/conversions/to_json.hpp 里的内置重载
 （vector/map/optional/enum/valarray……一共 20 多个）
```

- 内置重载覆盖了 STL 容器、枚举、`std::optional`、`std::vector<bool>` 这种边角。
- `NLOHMANN_DEFINE_TYPE_INTRUSIVE` / `NON_INTRUSIVE` 宏就是自动生成这对函数的模板：字段名默认就是 JSON 键，`WITH_DEFAULT` 版缺字段时用成员默认值而不是抛异常。
- `from_json` 里用 `j.at("field")`：缺字段抛 `out_of_range`，不是静默默认值——这和 cJSON 的 `cJSON_GetObjectItem` 找不到返回 NULL 再由调用方判空是两种哲学：nlohmann 把“缺字段”当错误，cJSON 把它当“你自己看着办”。

### 6. 错误模型：四种异常 + 一个 discarded

`detail/exceptions.hpp` 里异常分四类，都带数字 id 和字节位置：

| 异常 | 例子 |
|---|---|
| `parse_error`（id 1xx） | 语法错；`e.byte` 是出错字节位置 |
| `type_error`（id 3xx） | 错类型 `get<T>()`、非法 UTF-8 dump、NaN……（NaN dump 除外，见 §4） |
| `out_of_range`（id 4xx） | `at()` 缺键 / 越界、JSON Pointer 找不到 |
| `other_error`（id 5xx） | 内部错误 |

`parse(input, callback, allow_exceptions=false)` 失败时不抛，返回 `is_discarded()` 的值——给不想用异常的调用方留的口子。

### 7. 单头文件是“拼出来的”，不是“写出来的”

仓库里真正的源码是 `include/nlohmann/` 下 40 多个头文件；`single_include/nlohmann/json.hpp`（49,318 行）是 `make amalgamate` 用 amalgamate 工具拼出来的，`make check-amalgamation` 检查两者一致。平时开发改多头文件版，发版才拼单头文件。想用就两种姿势：`#include <nlohmann/json.hpp>`（多头文件，CMake `add_subdirectory` / `FetchContent`）或直接丢一个单头文件进项目。stb（#5）也是单头文件模式，但 stb 是手写一个文件，nlohmann 是机器拼——规模到了这个量级，手写单文件已经维护不动了。

## 与 cJSON（#2）的对照：同一问题两种解法

| 维度 | cJSON（C，单文件 3,206 行） | nlohmann/json（C++，模板头文件） |
|---|---|---|
| 形态 | 一个 `.c` + 一个 `.h`，手写 | 40+ 头文件 + 机器拼的单头文件（49,318 行） |
| 数字 | 全是 double（`valuedouble`），`valueint` 是附赠 | int64 / uint64 / double 三分法，类型分明 |
| 内存 | 手动 `cJSON_Delete`；漏了就漏 | RAII，析构自动释放；allocator 可换 |
| 错误 | 返回 NULL，调用方判空 | 抛异常（4 类，带 id 和字节位置），或返回 discarded |
| 严格性 | `"1e"` 解析成 1（strtod 宽松） | 词法状态机拒绝 `"1e"`、`"01"`、`"+1"`、`".5"` |
| 数字转换 | `strtod` / `strtoll` | 手写 Eisel-Lemire + 整数累加，正确舍入、无 locale 开销 |
| 浮点输出 | `%.17g` 风格，最长 17 位 | Grisu2/Zmij 最短往返，`0.1` 就是 `0.1` |
| 用户类型 | 无，全靠手写 Get/Set | ADL `to_json`/`from_json` + 宏自动生成 |
| 二进制 | 无 | CBOR / MessagePack / UBJSON / BSON / BJData / BON8 |
| 容器 | 链表树（`child->prev` 尾指针技巧） | `std::map`（有序）/ `std::vector`，可换模板参数 |
| 编译 | 两个 C 文件，5 秒 | 模板实例化，约 39 秒；二进制 285KB vs 37KB |
| 适用 | 单片机、资源受限、纯 C 项目 | 桌面/服务器 C++ 项目；上单片机要裁剪 |

**一句话结论**：cJSON 是“够用就好”的工具，nlohmann 是“什么都给你、但你要付编译时间”的框架。目标 F103 仓库如果要在宿主机工具链里处理 JSON 配置，nlohmann 是顺手的；但固件本身跑在 F103 上，cJSON 的模型（单文件、零依赖、可换 malloc）才是能进固件的那个——nlohmann 的 `std::map` + 异常 + 模板实例化在 64KB Flash 的 F103 上没有位置。

## 发现的边角（已实测，不是猜测）

1. **const `operator[]` 缺键不抛异常**：`json.hpp:3924` 用的是 `JSON_ASSERT(it != end)`。debug 构建直接 abort（本次实测撞上，exit signal 6）；release 构建断言被编译掉后是未定义行为。只读访问缺键必须用 `at()`（抛 `out_of_range`）或 `find()`。这是文档里写明的行为，但第一次用的人极容易踩——`at()` 和 `operator[]` 在这里不对称。
2. **非 const `operator[](json_pointer)` 缺键会沿途新建 null**：`deep[json_pointer("/a/nope")]` 不抛，`at(pointer)` 才抛。
3. **NaN/Inf 的 `dump()` 静默写 `null`**，不抛异常；`strict` 只管字符串非法 UTF-8。
4. **`merge_patch` 里 null = 删除键**（RFC 7386），不是设成 null。
5. **浮点永远带小数点**：`json(1.0).dump()` 是 `"1.0"`，`json(100).dump()` 是 `"100"`——类型信息保存在序列化里，读回来还是原来的类型。

## 没做成的事（诚实缺口）

- 上游测试套件：完整 204 个目标没跑全（615 个编译单元，本机估算 4 小时以上）；只跑了最相关的 10 个目标，22,934,961 个断言全过。
- 没跑 valgrind / ASan（机器上没有 valgrind；上游 CMake 有 sanitizers 选项，下次可开）。
- 没测性能基准（`tests/benchmarks` 里有，但跑全套太久；只做了编译时间/体积对照）。
- `json_view`（3.12 新的零拷贝视图）、`ordered_map` 的完整实现细节、BJData/BSON 的边角没细读。
- 没在 F103 真机上用（本项目是宿主机 C++ 库，和 F103 固件不直接相关；对照结论见上表）。

## 文件

- 实验记录：`github-lab/06-json/README.md`（本文件）
- 自写验证：`github-lab/06-json/test_json_verify.cpp`（90 项，0 失败）
- 单头文件冒烟测试：`github-lab/06-json/test_single_header.cpp`
- 编译对照：`github-lab/06-json/bench_parse.cpp`（nlohmann）、`bench_parse_c.c` + `cJSON.c/h`（cJSON）
- 克隆：`github-lab/json/`（`--depth 1`，commit `0d64be77`）
