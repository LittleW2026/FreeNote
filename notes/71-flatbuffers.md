# #71 google/flatbuffers —— 跨语言序列化（零拷贝访问）

- **状态**：✅ **已完成**。构建一次成功，上游 C++ 套件、Python 套件、三个官方示例、自写 C++/Python 验证全部跑通。
- **版本**：master，commit `5eb190f00005b8dd1aa4f7ab2db9f01a39e3c76d`（2026-11-06），flatc 自报 `25.12.19`，Apache-2.0，Star 26,685。
- **克隆**：`flatbuffers/`（`--depth 1`）；构建在 `~/tmp-build/flatbuffers-build`（out-of-tree，`cmake -DCMAKE_BUILD_TYPE=Release` + `make -j1`，约 6 分钟）；克隆内文件未改动（Python 套件跑完改写了 `tests/monsterdata_python_wire.mon` 一个 golden 文件，已 `git checkout` 恢复，`git status` 干净）。
- **规模**：`src/` + `include/` 约 56,000 行 C++；18 个 `idl_gen_*.cpp` 代码生成后端；`tests/` 32 个 `.fbs` schema；支持 15 种语言（C/C++/C#/Dart/Go/Java/JS/Kotlin/Lobster/Lua/PHP/Python/Rust/Swift/TS/Nim）。

## 这是什么，为什么存在

FlatBuffers 是 Google 的跨平台序列化库，核心卖点一句话：**序列化后的数据可以直接访问，不用先解析/解包**。Protobuf、JSON 都要把字节流解析成内存对象才能读字段；FlatBuffers 的 buffer 本身就是可直接寻址的数据结构，`GetRoot(buf)` 只是指针 reinterpret + 读一个根偏移（`include/flatbuffers/buffer.h` 的 `GetRoot` 就是这么实现的），读字段是几次指针加法。

这个选择决定了整个设计：

- **Table + vtable**：每个 table 开头是一个指向 vtable 的有符号偏移（`soffset_t`）；vtable 里是 `[vtable 大小、对象大小、各字段相对偏移]`。字段是可选的——缺字段时 vtable 里对应槽位为 0，读到 schema 默认值。**这就是向前/向后兼容的机制**：旧 buffer 读新 schema 时新字段不存在→默认值；新 buffer 读旧 schema 时多余字段直接忽略。vtable 是表结构描述，不是数据，所以多个同形 table 可以共享同一个 vtable（builder 默认 `dedup_vtables_` 开启去重）。
- **自底向上构建**：`FlatBufferBuilder` 内部是 `vector_downward`，buffer 从高地址往低地址长；子对象（字符串、向量、嵌套 table）必须先建好，父 table 最后 `Finish()`。代价是构建顺序受限，收益是所有偏移都是相对偏移、buffer 可任意搬运、不用指针修复。
- **相对偏移 + 小端线格式**：全部偏移是 `uoffset_t`（uint32），数值统一小端存储（`EndianScalar`），大端机器上读写时换字节序。所以 buffer 与语言、平台无关。
- **struct vs table**：struct 是定长内联值（无 vtable、无缺失概念），table 是带 vtable 的可选字段集合。选错会直接影响兼容性——struct 加字段是破坏性变更，table 不是。
- **FlexBuffers**：同一仓库里的无 schema 变体——每个值自带类型字节，map/vector/int/string 都能直接拼。适合配置、调试、动态数据；代价是每个值多 1 字节类型信息 + 运行时类型检查。C++ 侧 `flexbuffers::Builder`/`GetRoot`，Python 侧 `flexbuffers.py`，两者互通（上游 Python 套件 60 个 flexbuffers 测试就是证据）。
- **flatc 编译器**：`idl_parser.cpp` 解析 `.fbs` schema → 18 个 `idl_gen_*` 后端生成各语言代码；同时能把 JSON 解析成二进制（`--binary`）、把二进制反打回 JSON（`--json`）、输出二进制 schema（`.bfbs`）供反射 API（`reflection.h`）在运行时读结构。schema 本身是契约，语言只是投影。
- **Verifier**：不信任的 buffer 必须先 `VerifyBuffer`——带边界检查的遍历，限制最大深度、最大 table 数、偏移不越界。直接 `GetRoot` 不做任何检查，读脏 buffer 会越界（上游有专门的 fuzz 测试）。
- **版本策略**：不用 SemVer，用发布日期做版本号（25.12.19），见 README 的 Versioning 说明。

## 对照

- vs Protobuf（没在队列里，但这是它最直接的参照物）：Protobuf 是“解析后访问”，FlatBuffers 是“原地访问”。代价：FlatBuffers 的 buffer 只能追加式构建、字段必须自底向上；Protobuf 的 builder 随意得多。游戏、实时系统、mmap 大文件是 FlatBuffers 的主场。
- vs #31 numpy：numpy 的数组是内存中的计算对象；FlatBuffers 是磁盘/网络上的传输格式。两者都讲“零拷贝”，但一个零拷贝是算，一个零拷贝是读。
- vs #59 FFmpeg：FFmpeg 的 AVPacket/AVFrame 是运行时内存货币；FlatBuffers 是持久化/传输货币。OpenCV 的 videoio 拿 FFmpeg 当后端解码，解出来的帧要落盘或传网时，FlatBuffers 这类格式才上场。
- vs #64 git：git 的对象是内容寻址、不可变；FlatBuffers 的 buffer 也是不可变（写完就定型，改字段要 `--gen-mutable` 生成的原地改接口，而且只能改定长标量，不能改结构）。

## 实测结果

### 上游验证

- **`ctest`：1/1 通过**（`flattests`，0.13 秒）。CTest 只注册了一个测试，就是 `flattests` 二进制；框架静默，只在失败时打印。
- **`flattests`：ALL TESTS PASSED**，退出码 0。测试源码里共约 **1,058 个 `TEST_ASSERT`/`TEST_EQ` 断言**（`test.cpp` 329、`monster_test.cpp` 209、`parser_test.cpp` 151、`flexbuffers_test.cpp` 81、`reflection_test.cpp` 63 等），覆盖 monster 读写、builder、JSON、反射、演进（v1/v2 schema）、key field、optional scalars、alignment、fuzz 种子。
- **三个官方示例程序全部跑通**：`flatsamplebinary`（建 buffer + 验证）、`flatsampletext`（二进制↔JSON 互转，monster Orc 输出）、`flatsamplebfbs`（JSON→二进制经 .bfbs 反射）。注意 `flatsampletext`/`flatsamplebfbs` 必须从仓库根目录跑（相对路径找 `samples/`），在构建目录跑会报 `couldn't load files!` 退出 1——不是程序坏，是工作目录不对。
- **上游 Python 套件：`py_test.py` 127 个测试 OK**（生成代码放到 `/tmp/fb-pygen`，没动克隆；`COMPARE_GENERATED_TO_GO/JAVA=0`，benchmark 计数 0）。**`py_flexbuffers_test.py` 60 个测试 OK**。

### 自写验证（`71-flatbuffers/`）

- **C++：35 项全过**（`test_flatbuffers_verify.cpp` + `verify.fbs`）：建 Person（string/默认值/vector/struct/枚举/嵌套 table/string 向量）并逐项读回；只给名字的 Person 读到全部 schema 默认值（age 30、kind Cat、缺失字段为 null）；`VerifyPersonBuffer` 对合法 buffer 通过、对根偏移损坏和截断的 buffer 拒绝；同一 buffer 建两次字节完全相同（确定性）；`--gen-mutable` 生成的 `mutate_age` 原地改字段且原 buffer 不受影响；`CreateSharedString` 两次同内容返回同一偏移（去重池只在 shared 池内生效——先 `CreateString` 再 `CreateSharedString` 不会去重，读源码确认过）；FlexBuffers 建 map（int/string/vector）读回 + `VerifyBuffer` 通过。
- **Python：10 项全过**（`test_flatbuffers_verify.py`）：读 C++ 写出的 `cpp_person.bin`（160 字节），全部字段一致。
- **跨语言往返：C++ 读 Python 写的 buffer，42 项全过**（35 项自检 + 7 项读 Python buffer）：Python 运行时建的同一 Person（`py_person.bin`，152 字节）被 C++ 读回，值全部一致。
- **JSON→二进制：42 项全过**：手写 `verify.json`，`flatc --binary` 生成 `verify.bin`（148 字节），C++ 程序读回全部字段一致。

一个值得记的实测现象：**同一逻辑内容，三种构建路径给出三种字节大小**——C++ builder 160 字节、Python builder 152 字节、flatc 从 JSON 生成 148 字节。都是合法 buffer，都能互相读。原因是 builder 写字段的顺序、vtable 去重和对齐填充在各实现里不完全相同。FlatBuffers 保证的是语义等价，不是字节等价；不要拿不同语言生成的 buffer 做字节比对。

### 构建踩坑

- 内存紧张（`MemAvailable` 约 243 MB）下 `make -j1` 一次成功，约 6 分钟；没试 -j2，没必要。
- 自写 C++ 程序链接时报 `flatbuffers::ClassicLocale::instance_` 未定义——`util.cpp` 不是纯头文件，必须一起编译链接。只 include 头文件不够。
- 生成代码的 API 细节（都是读生成头文件现查的，不是凭记忆写的）：`PersonBuilder` 构造要传 builder 引用；struct 字段传指针（`add_home(&pt)`）；字段名 `friend` 是 C++ 关键字，生成的方法叫 `add_friend_`；可变访问器要 `--gen-mutable` 才会生成；Python 侧 struct 字段用 `Point.CreatePoint(builder, x, y)` 先建内联 struct 再 `AddHome`。

## 诚实缺口

- 只跑了 C++ 和 Python 两个语言的上游套件；Go/Rust/Java/TypeScript 等 13 个语言的套件没跑（要各自工具链，时间不够，`ctest` 本来也只覆盖 C++）。
- gRPC 测试（`grpctest`）默认关闭，没跑；benchmarks 没编。
- fuzz 测试只跑了上游套件里带的种子用例，没单独跑 libFuzzer。
- ~~schema 演进只验证了上游 `evolution_test`（v1/v2），自写验证里没单独做新老 schema 互读。~~ **已补（2026-12-13）**：自写 `71-flatbuffers/test_flatbuffers_evolution.py`（flatc 25.12.19 现场生成 Python 代码，三版 schema：v1 `name/age=30/scores`，v2 尾部追加 `email/level=7`，v3 把 `age` 标 `(deprecated)`），**13/13 通过、两遍一致**：v1 写→v2 读公共字段 intact、新字段 `email=None`/`level=7`（默认值）；v2 写→v1 读公共字段 intact、多余字段忽略；默认值省略上 wire 后双向读回默认值；v3（不写 age）→v1 读 age 回落默认 30、其余 intact，v1 数据→v3 读公共字段 intact 且生成 API 已无 `Age` 访问器；`flatc --json --raw-binary` 用 v2 schema 读 v1 bin、用 v1 schema 读 v2 bin 均成功（后者输出不含 email）。buffer 大小 v1 52B / v2 84B / v3 80B。
- 没测大 buffer（>2GB 需要 64 位偏移，`--gen-64bit` 相关测试在 `tests/64bit/`，flattests 里已覆盖一部分）。

## 记录位置

- 理解总结 + 实测 + 缺口：`71-flatbuffers/README.md`（本文件）
- 自写验证：`71-flatbuffers/test_flatbuffers_verify.cpp`（C++，35 项）、`test_flatbuffers_verify.py`（Python，10 项 + 建 buffer 供 C++ 读回）、`test_flatbuffers_evolution.py`（schema 演进互读，2026-12-13，13/13）、`verify.fbs`、`verify.json`、生成的 `cppgen/verify_generated.h`、`pygen/Verify/`、`cpp_person.bin`、`py_person.bin`、`verify.bin`
- 克隆：`flatbuffers/`（commit `5eb190f0`）；构建在 `~/tmp-build/flatbuffers-build`（`flatc`、`flattests`、`flatsample*`）
