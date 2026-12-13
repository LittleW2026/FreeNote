# GitHub 实战 02：DaveGamble/cJSON（C 语言 JSON 解析/生成库）

- 日期：2026-12-11 凌晨
- 仓库：https://github.com/DaveGamble/cJSON.git ，commit 6d9f244
 （`Fix: heap-use-after-free in merge_patch when patch is subtree of target (#1065)`，2026-09-16）
- 协议：MIT（2009–2017 Dave Gamble 及贡献者）
- 版本：1.7.19（Makefile 里的 LIBVERSION，`cJSON_Version()` 返回 `"1.7.19"`）
- Star：13,121 / Fork：3,582（2026-12-11 查 GitHub 公开 API 验证过，符合“Star > 1000、有用且热门”）
- 本地路径：`~/github-lab/cjson/`（`--depth 1` 浅克隆，已验证 `git rev-parse --is-shallow-repository` 为 true）
- 我的实验：`~/github-lab/02-cjson/`（`test_cjson.c` + `test_cjson_config.c` + `Makefile`）

## 这项目是干什么的（业务逻辑）

JSON 是配置文件、网络报文、日志最常见的文本格式。cJSON 只做一件事：
把 JSON 文本解析成一棵 C 结构体树（Parse），或把这棵树再写回文本（Print），
外加一层 cJSON_Utils（JSON Pointer / JSON Patch / MergePatch）。
它不做网络、不做文件 IO、不做 schema 校验——只做“文本 <-> 树”这一件事，
所以能塞进单片机、路由器、游戏、各种犄角旮旯。

对 目标 F103 仓库来说，它最直接的用处就是**配置解析**：
上位机/串口发来一段 JSON（比如 `{"baud":115200,"parity":"none"}`），
单片机解析成配置结构体，校验范围后再用——这正是我第二个测试程序做的实验。

## 工程实现（我读到的关键设计）

我把 `cJSON.c`（3206 行）和 `cJSON.h`（306 行）从头读到尾，关键设计如下：

1. 数据模型就是一棵双向链表树：`cJSON` 结构体只有
 `next/prev/child/type/valuestring/valueint/valuedouble/string` 几个字段。
 数组/对象用 `child` 挂一串孩子，对象元素的键存在 `string` 里。
 类型用 int 位标志（`cJSON_False/True/Number/String/Array/Object/...`），
 再加 `cJSON_IsReference / cJSON_StringIsConst` 这类标志位区分“拥有还是借用”。
 ——为什么这样做：一个结构体打天下，API 不用为每种类型各写一套；
 链表不用动态数组，省掉扩容逻辑，代码量压到 3206 行。
2. 解析是递归下降 + 一个 `parse_buffer` 游标结构体：
 `parse_value` 按首字符分发到 `parse_number/parse_string/parse_array/parse_object`，
 数组/对象递归调用 `parse_value`。字符串解析要处理 `\" \\ \/ \b \f \n \r \t`
 和 `\uXXXX`（含代理对转 UTF-8，`utf16_literal_to_utf8`）。
 数字解析走 `strtod`，再把整数部分同步到 `valueint`，超 int 范围时饱和到 INT_MAX/INT_MIN。
3. 链表有个小机关：`child->prev` 指向链表最后一个元素（而不是 NULL），
 所以 `add_item_to_array` 追加到末尾是 O(1)，不用每次从头走到尾。
 `parse_object` 解析键时有个巧妙的复用：先把键当字符串解析进 `valuestring`，
 再把 `valuestring` 和 `string` 两个指针交换，键就落到了正确位置。
4. 安全上限写死在头文件里：`CJSON_NESTING_LIMIT 1000`（嵌套太深拒绝解析，
 防栈溢出）、`CJSON_CIRCULAR_LIMIT 10000`（Duplicate 时防循环引用）。
 我的测试验证了 1100 层嵌套被拒绝。
5. 内存全部走一套全局钩子 `global_hooks`（allocate/deallocate/reallocate）：
 `cJSON_InitHooks` 可以换成自己的 malloc/free，传 NULL 恢复默认。
 注意两个细节：钩子是全局的，不是每次解析传的，所以多线程下换钩子不安全；
 只换 malloc/free 其中之一时，`reallocate` 会被置 NULL，但打印用的
 `ensure()` 有手动“新分配 + 拷贝 + 释放”的兜底路径，所以自定义分配器照样能工作，
 只是大文档打印时多一次拷贝。
6. 打印用 `printbuffer` + `ensure()` 按需扩容（每次不够就翻倍）；
 `PrintPreallocated` 用 `noalloc` 标志写调用方给的静态缓冲区，
 缓冲区不够就返回失败——这是给“不能 malloc 的单片机”留的口子，我的测试验证了它。
 浮点打印先试 `%1.15g`，再用 `sscanf` 反读验证能不能还原原值，
 还原不了就改用 `%1.17g`；NaN/Inf 在 JSON 里不存在，打印时直接变成 `null`。
7. 所有权规则写在注释里，API 用名字区分：`Delete` 递归释放整棵树，
 `Detach` 只摘下来不释放，`CreateStringReference` / `AddItemReferenceTo*`
 借用外部内存、Delete 时不释放。`Delete` 本身是“兄弟迭代 + 孩子递归”的混合实现。
 ——这套规则是这个库最容易踩坑的地方，用错就是 double free 或泄漏。
8. 可移植性选择：Makefile 用 `gcc -std=c89`，C89 是它能跑在最老编译器上的原因；
 浮点打印、locale（`ENABLE_LOCALES`）都有专门处理，因为 JSON 的数字格式
 和 locale 的小数点会打架；解析时跳过 UTF-8 BOM，宽容前后空白。
9. 错误处理很“老派 C”：失败返回 NULL，错误位置记在全局 `global_error` 里，
 用 `cJSON_GetErrorPtr()` 查；类型不对时取值函数给哨兵值
 （非数字取数返回 NaN，非字符串取串返回 NULL），而不是崩掉。
 代价：`global_error` 也是全局的，多线程下同样不安全。
10. 两个诚实的“已知不完美”：源码里自己写着 `FIXME`——`cJSON_GetArraySize`
 计数用 `size_t` 转 `int` 可能溢出，“不改 API 修不了”；`cJSON_Compare`
 比较对象是 O(n²)，注释里写着 `TODO This has O(n^2) runtime, which is horrible!`。

## 我实际做了什么

1. 克隆并确认版本：`git clone --depth 1 https://github.com/DaveGamble/cJSON.git`，
 commit `6d9f244`，浅克隆已验证；Star/Fork 数用 GitHub 公开 API 核对过。
2. 通读 `cJSON.c` 3206 行 + `cJSON.h` 306 行（见上节）；`cJSON_Utils.c`（1485 行，
 JSON Pointer/Patch/MergePatch）只看了头文件和用途，没逐行读——见“没做成的事”。
3. 跑通上游自己的测试套件（CMake + CTest，在 `/tmp/cjson-build` 里构建，不污染仓库）：
 ```
 cmake ~/github-lab/cjson -DENABLE_CJSON_TEST=On -DCMAKE_BUILD_TYPE=Debug
 make -j4 && ctest --output-on-failure
 # 100% tests passed, 0 tests failed out of 22
 ```
 22 个测试程序覆盖 parse/print/compare/minify/json-patch 等。根目录 `make test`
 只是个 268 行的演示程序（`test.c`，运行 exit 0，打印解析结果），不是断言套件——
 别被名字骗了。
4. 自己写了两套 Unity 测试（框架复用 01 号项目的 `~/github-lab/unity/src/`），
 `make` 一键编译运行，42 个测试全部通过：
 ```
 cd ~/github-lab/02-cjson && make
 # 34 Tests 0 Failures 0 Ignored / OK
 # 8 Tests 0 Failures 0 Ignored / OK
 ```
 - `test_cjson.c`（34 个，`gcc -std=c99 -Wall -Wextra -Werror -DUNITY_INCLUDE_DOUBLE`）：
 解析合法 JSON（对象、数组、嵌套、数字、字符串转义、`\uXXXX` 与代理对转 UTF-8、
 true/false/null、空容器、空白与 BOM）；15 种非法 JSON 全部返回 NULL；
 `GetErrorPtr` 非空；`ParseWithOpts(require_null_terminated)` 拒绝尾部垃圾；
 `ParseWithLength` 只读指定字节；创建对象/数组并打印（精确字符串比对）；
 格式化打印含 `\n`、`\t`；`PrintPreallocated` 缓冲区太小返回失败；
 `PrintBuffered`；NaN 打印成 `null`；解析-打印-再解析 round-trip；
 `Duplicate` 递归深拷贝（改副本不影响原件）与非递归（不带 child）；
 `Compare` 大小写敏感/不敏感；`GetObjectItem` 默认不区分大小写、
 `CaseSensitive` 版本严格；Detach/Delete/Replace；`CreateIntArray`/
 `CreateStringArray`；`Minify`（去空白、去注释，原地改写）；
 1100 层嵌套被拒；计数型 malloc/free hooks 验证解析+打印+删除后无泄漏，
 且解析失败的中间产物也释放干净；`CreateStringReference` 的 Delete 不释放原串。
 - `test_cjson_config.c`（8 个，`gcc -std=c89 -Wall -Wextra -Werror`）：
 把 cJSON 当 F103 配置解析器用——解析 UART 配置 JSON，映射成驱动配置并校验范围：
 合法配置解析；缺字段 / 字段类型错误拒绝；越界波特率拒绝；
 malformed JSON 返回 NULL 且 `GetErrorPtr()` 非空；1100 层嵌套被拒；
 构造 -> 打印 -> 再解析 round-trip；自定义 malloc/free 钩子计数，
 解析+打印+删除后分配数 == 释放数；`PrintPreallocated` 写静态缓冲区，
 缓冲区太小返回失败。
5. 测试中发现的一个真实行为（不是 bug，是库的约定，值得记住）：
 `cJSON_Parse("1e")` 不返回 NULL，而是解析成数字 1——因为 `parse_number`
 先把数字字符拷进临时缓冲再调 `strtod`，`strtod("1e")` 认出 1 就停在 `e`，
 库只按 strtod 消耗的字符前进，剩下的 `e` 被当成“尾部垃圾”忽略
 （默认 Parse 不检查尾部）。要严格校验就用 `ParseWithOpts(..., require_null_terminated=1)`，
 那时 `"1e"` 会失败。我的测试 `test_parse_number_lenient_1e` 把这个行为钉住了。

## 没做成的事（老实记下来）

- 本机没有 valgrind（`which valgrind` 查不到，也没装）：泄漏检查是用计数型
 malloc/free hooks 做的（分配数与释放数平衡、解析失败路径也平衡），
 它能发现“忘了 free”，但发现不了“越界写、use-after-free”这类问题。
 上游最新 commit 恰恰就是修 `merge_patch` 的 heap-use-after-free，
 说明这类问题真实存在，我的测试覆盖不到。
- `cJSON_Utils.c`（1485 行，JSON Pointer / JSON Patch / MergePatch）只看了头文件，
 没逐行读；上游 22 个测试里 json-patch 相关的跑过了（`json_patch_tests` 通过），
 但我自己没给 Utils 写测试。
- 只在宿主机 x86_64 上跑，没上 F103 真机：C89 兼容、静态缓冲区输出这些
 “能进单片机”的设计，我只在宿主机上验证了行为，没验证在 STM32 上的
 实际内存占用和栈深度（递归解析在小栈上能撑多少层嵌套，没测）。
- `fuzzing/` 目录没跑：上游有 fuzz 目标，我没装 libFuzzer 环境，也没跑。
- 多线程安全性只读了代码、没实测：`global_hooks` 和 `global_error` 都是全局量，
 文档和代码都表明换钩子、查错误指针在多线程下不安全，我只记下了结论，
 没写并发测试去验证。

## 经验和教训（可直接用到 目标 F103 仓库）

1. “只做一件事”的库最容易活得久：cJSON 2009 年到现在只做 Parse/Print，
 13k Star 就是这么来的。反观什么都想做的库，死得最快。
 F103 仓库的每个驱动也该这样：一个驱动只管一个外设的契约，别往里塞应用逻辑。
2. 所有权规则必须写在 API 名字里：Delete/Detach/Reference 三个动词一分，
 用的人就不用猜“这个指针谁释放”。目标 F103 驱动契约也该这样：
 句柄谁分配、谁释放、deinit 后指什么，都写进函数名和注释，不要靠默契。
3. 给嵌入式留后门要留到底：钩子换 malloc、PrintPreallocated 不 malloc、
 C89 兼容老编译器——cJSON 能进单片机，靠的不是性能，是这三处“能塞进去”。
 F103 驱动同理：hal 层隔离厂商头文件、静态分配不用 malloc，都是同一类设计。
4. 全局可变状态是债：`global_hooks` 和 `global_error` 都是全局的，
 换钩子、查错误指针在多线程下都不安全。用的时候要知道代价，不能只看方便。
 F103 仓库里也要警惕：全局句柄、全局错误码，迟早会在中断 + 主循环里打架。
5. 测试套件的名字会骗人：根目录 `test` 目标只是演示，真正的 22 个测试在
 `tests/` 里走 CMake/CTest。以后每个项目，先搞清楚“哪个才是真正的测试入口”。
6. 宽容解析是双刃剑：`cJSON_Parse("1e")` 接受成 1，对配置文件是友好，
 对严格校验是坑。做配置解析时，凡是“用户输入”，一律用
 `require_null_terminated` 那一档严格接口，别用默认的宽容接口。
7. 失败路径的内存最容易漏：我的泄漏测试特意加了一个“解析失败也必须归零”的用例，
 因为解析中途 `goto fail` 时已分配的兄弟节点全靠 `cJSON_Delete(head)` 兜底。
 写驱动时同理：init 失败的每一步回滚，都要单独测，不能只测成功路径。
8. Unity 默认不开 double 断言：这次 `TEST_ASSERT_EQUAL_DOUBLE` 一开始全报
 `Unity Double Precision Disabled`，要加 `-DUNITY_INCLUDE_DOUBLE` 才行。
 01 号没测过浮点，所以没踩到这个坑——框架的开关要按被测对象现查，不能想当然。

## 这个项目的意义

- 对 C 世界：它证明了“单文件、零依赖、ANSI C”能走多远——13k Star、3.5k Fork，
 从路由器固件到游戏引擎都在用。它的成功不是功能多，而是**边界清晰 + 随处可编译**。
- 应用价值：F103 的配置解析、串口报文、日志结构化，都有现成答案：
 配置用 JSON 文本 + cJSON 解析 + 范围校验（我的 `test_cjson_config.c` 就是模板），
 输出用 `PrintPreallocated` 写静态缓冲、不经过 malloc——这正是单片机上
 “没有堆也能跑”的关键一招。
- 局限也要记住：它不是严格的 JSON 校验器（宽容解析）、不是线程安全的
 （全局 hooks/error）、不做 schema、不支持流式解析（整棵树先建出来才可用，
 大文档吃内存）。超大 JSON 或多线程场景，要另选方案。

## 下一步（按顺序，一个一个来）

3. mpaland/printf（MIT）：给单片机用的 tiny printf，宿主机可测，
 练“无 libc 依赖的库怎么测试输出”。先核 Star 是否 > 1000 再动手。
4. 一个 ring buffer / 队列库（待定，选 MIT、单文件、有测试的）：
 练“并发/中断场景下的数据结构契约”。
5. 攒够 3–4 个之后，做自己的开源项目：把 目标 F103 外设契约模板 +
 Unity 宿主机测试 harness 打包成一个模板仓库（F103 驱动 + hal stub +
 Unity 测试，开箱即能在宿主机跑通），这是从“用别人的项目”到“给世界一个项目”的台阶。

## 待定

- 要不要给这个系列建 GitHub 账号/组织？用你现有的 GitHub 账号，还是另起一个？
 我现在没有 GitHub 账号，也没往任何仓库推过代码、没提过 issue/PR，
 这些动作都要用你的身份，你定了我再动。
- 自己的开源项目名字和协议：建议沿用 MIT（和你 F103 仓库一致），名字你定。
