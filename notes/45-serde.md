# #45 serde-rs/serde — Rust 序列化框架

- 仓库：`serde-rs/serde`，版本 **1.0.230**，commit `0233d41`（2026-12-08），许可证 **MIT OR Apache-2.0**
- Star：11,173（队列核实值）；语言：Rust；`rust-version = 1.71`；no_std 支持
- 克隆：`github-lab/serde/`（`--depth 1`）
- 自写验证：`45-serde/verify/`（`Cargo.toml` + `src/main.rs`，43 项全过）
- 状态：**已完成，进度 32/100**。下一个是 #46 tokio-rs/tokio。

## 一句话理解

serde 不是“Rust 的 JSON 库”，而是**数据结构与数据格式之间的 trait 契约层**：数据结构实现 `Serialize`/`Deserialize`（“我长什么样”），格式实现 `Serializer`/`Deserializer`（“我怎么读写字节”），两者通过一组固定的方法调用（数据模型）对接。于是任意结构 × 任意格式都能组合——JSON、YAML、bincode、Postcard、TOML 全是同一套 trait 的不同实现。这是它成为 Rust 事实标准的原因：它不拥有任何一种格式，却让所有格式共享同一套类型。

## 仓库结构：1.0.219 之后拆成 5 个 crate 的 workspace

```
serde/ # 门面 crate：只做 re-export + derive 开关（build.rs）
serde_core/ # 真正的 trait 定义：ser / de / private（无 derive）
serde_derive/ # 过程宏：#[derive(Serialize, Deserialize)] 入口
serde_derive_internals/ # derive 的共享逻辑：属性解析、重命名、tag 类型
test_suite/ # 上游测试：19 个测试文件 + trybuild UI 测试
```

拆分的动机写在 `serde_core/src/lib.rs` 的文档里，是**编译并行度**：只用 trait 不用 derive 的 crate（如 serde_json）依赖 `serde_core` 而非 `serde`，就能与 `serde_derive` 的编译并行，省掉等宏编译的时间。`serde` 本身只剩一层薄壳：`serde_core`（`=1.0.230` 精确版本）+ 可选的 `serde_derive`。门面模式的教科书例子。

## 数据模型：Serialize / Serializer（写侧）

`serde_core/src/ser/mod.rs`（2,010 行）：

- **`Serialize`**：只有一个方法——`fn serialize<S>(&self, serializer: S) -> Result<S::Ok, S::Error>`。数据结构不关心输出是 JSON 还是二进制，只按固定顺序调用 serializer 的方法。
- **`Serializer`**：约 30 个方法，分三类：
 - 标量：`serialize_bool / i8…i128 / u8…u128 / f32 / f64 / char / str / bytes`（i128/u128 有默认实现，格式不支持可降级）；
 - 容器：`serialize_seq / tuple / tuple_struct / map / struct`，返回 `SerializeSeq` 等“半成品”——先开容器、逐个 `serialize_element/field`、最后 `end()`，流式写出，不用先拼整棵树；
 - 枚举：`serialize_unit_variant / newtype_variant / tuple_variant / struct_variant`——枚举是数据模型里最复杂的一块，因为四种变体形态各不相同。
- `Ok`/`Error` 是关联类型：写文本的格式 `Ok = ()`（边写边出），搭内存结构的格式 `Ok` 就是那棵树。
- `ser/impls.rs`（1,040 行）：给全部基础类型 + `Vec/HashMap/String/Option/Result/Box/Cow/Cell/Rc/Arc/Duration/IpAddr…` 的 `Serialize` 实现。`[T; 0]` 到 `[T; 32]`、元组到 16 元，硬编码上限——泛型变长数组在当时 Rust 里表达不出来。

## 数据模型：Deserialize / Deserializer / Visitor（读侧）

`serde_core/src/de/mod.rs`（2,392 行）+ `de/impls.rs`（3,169 行）：

- **`Deserialize<'de>`**：`fn deserialize<D>(deserializer: D) -> Result<Self, D::Error>`，另有 `deserialize_in_place`（复用已有 buffer 免分配）和 `DeserializeSeed`（带状态的反序列化，如“反序列化进已分配好的 Vec”）。
- **`Deserializer<'de>`**：约 30 个 `deserialize_*` 方法，每个对应一种“期望类型”。关键点是**调用方选方法、格式方选 Visitor 回调**：`Deserialize` 实现说“我要一个 struct”，调 `deserialize_struct`；格式读到什么就调 Visitor 的哪个 `visit_*`。
- **`Visitor<'de>`**：`expecting()`（写进报错信息，如“an integer between 0 and 64”）+ 约 25 个 `visit_bool/i64/u64/f64/str/string/bytes/seq/map/enum…`，默认实现全部报类型错，**只实现自己能处理的那几个**。这是“反序列化是模式匹配”的来源：类型不符时格式方只能调到默认实现，于是报错。
- **`deserialize_any` 是万能钥匙也是性能陷阱**：不知道类型时（如 `serde_json::Value`）调它，格式按实际读到的东西分发；但自描述格式（JSON）能做到，非自描述格式（bincode）做不到——这就是为什么 `Value` 不能从 bincode 反序列化。
- **零拷贝**：`visit_borrowed_str / visit_borrowed_bytes` + `&'de str`，输入借用直接进结构体，不复制（自写 A20 验证）。
- **`de/value.rs`**（1,895 行）：把“已经解析好的值”再包装成 Deserializer——`Value`/`SeqAccess`/`MapAccess` 的参考实现，也是 untagged 枚举能工作的底座。
- **`private/content.rs` 的 `Content<'de>`**：untagged 枚举的缓冲机制——先把输入整个读成一棵 `Content` 树，再对每个变体依次试（try），试错了换下一个。这是 `#[serde(untagged)]` 要两次遍历、不能流式的原因。

## derive 宏：编译期把 struct 翻译成手写 impl

`serde_derive/src/lib.rs` 只有两个入口：`#[proc_macro_derive(Serialize)]` → `ser.rs` 的 `expand_derive_serialize`，`#[proc_macro_derive(Deserialize)]` → `de.rs` 的 `expand_derive_deserialize`。真正干活的是：

- **`serde_derive_internals/attr.rs`**（1,818 行）：解析全部 `#[serde(...)]` 属性——`rename / rename_all / default / skip / skip_serializing_if / flatten / tag / content / untagged / other / transparent / remote / bound…`。
- **`attr.rs` 的 `TagType`**：枚举四种形态，注释里直接给了 JSON 例子——
 - `External`（默认）：`{"Variant":{"k":"v"}}`；
 - `Internal { tag }`：`{"type":"Variant","k":"v"}`；
 - `Adjacent { tag, content }`：`{"t":"Variant","c":{…}}`；
 - `None`（untagged）：`{"k":"v"}`。
- **`case.rs` 的 `RenameRule`**：9 种重命名规则（lowercase / UPPERCASE / PascalCase / camelCase / snake_case / SCREAMING_SNAKE_CASE / kebab-case / SCREAMING-KEBAB-CASE）。
- 生成的 Serialize impl 就是文档里那个手写例子：`serialize_struct("Person", 3)` + 三个 `serialize_field` + `end()`——**derive 不产生任何运行时开销，宏展开后与手写代码完全相同**。自写 B1 验证了手写版与 derive 版输出逐字节一致。
- Deserialize 生成的 impl：一个 `Visitor` + `visit_map`/`visit_seq`，字段名用生成的 `__Field` 标识枚举做分发；缺字段按 `default` 或报 `missing field`，重复字段报 `duplicate field`（自写 A24/A26 验证）。
- `bound.rs`：derive 默认给全部泛型参数加 `T: Serialize` 界——`#[serde(bound)]` 可以改写，这是新手最常撞到的“多余约束”坑。

## 与之前做过的项目对照

| 项目 | 角色 | 怎么做 | 代价 |
|---|---|---|---|
| cJSON (#2) | C 的 JSON 库 | 手写解析器 + 打印器，树模型 | 每种格式都要手写一遍解析/打印 |
| nlohmann/json (#6) | C++ 的 JSON 库 | 模板 + `to_json/from_json` 特化 | 类型与格式耦合，只能做 JSON |
| pydantic (#29) | Python 数据校验 | 运行时读注解 → 生成 CoreSchema → Rust 校验 | 运行时开销，校验逻辑在 Python 层拼 |
| **serde (#45)** | **Rust 的序列化框架** | **trait 契约 + 编译期 derive，格式与类型解耦** | **学一次 trait，任意格式通用；derive 在编译期展开，零运行时开销** |

关键差异：

- **nlohmann 是“一个格式的库”，serde 是“所有格式的协议”**。nlohmann 的 `json` 类型既是数据模型又是格式；serde 里 `Serialize` 只描述形状，JSON 只是 `serde_json` 这个第三方实现。
- **pydantic 是运行时反射，serde 是编译期生成**。pydantic 在运行时读 `__annotations__` 建 CoreSchema；serde 在编译期把 struct 展开成 `serialize_struct` 调用序列，运行时没有类型信息可查——所以 Rust 的 serde 不可能像 pydantic 那样“运行时动态改 schema”，但也因此没有反射开销。
- **错误信息**：三者都会报“缺字段/类型不符”，但 serde 的错误来自 Visitor 的 `expecting()`，格式方决定文案（自写 A25 验证 `invalid type` 前缀来自 serde_json）。

## 自写验证（43 项，0 失败）

`45-serde/verify/`：独立 cargo 项目，`serde` 用 path 依赖指向本地 1.0.230（`[patch.crates-io]` 保证 serde_json 也用同一份 serde，避免双版本类型冲突），`serde_json = 1.0.157`（本机缓存，离线构建）。

- **A 组（26 项，derive + serde_json）**：`rename_all = "camelCase"`、`default`、`skip_serializing_if`、嵌套 + 字段 `rename`、枚举四种标签形态（外部/内部/相邻/无标签）、`#[serde(other)]`、`flatten`、newtype/tuple struct、`#[serde(borrow)]` 零拷贝、i128/u128、NaN→null、未知字段忽略/缺字段/类型不符/重复字段四种错误路径。
- **B 组（4 项，手写）**：照文档手写 `Serialize`（Person）与 derive 输出逐字节一致；手写 `Visitor` 把 `"12,34"` 反序列化成 `Point`，非法输入与类型不符都正确报错。
- **C 组（13 项，自研迷你格式）**：从零实现 `MyValue`（Null/Bool/I64/U64/F64/Str/Bytes/Seq/Map）+ 全套 `Serializer`（含 `SerializeSeq/Map/Struct/Variant`）+ 全套 `Deserializer`（含 `SeqAccess/MapAccess/EnumAccess/VariantAccess`），同一批类型经 JSON 与经 MyValue 往返结果一致——证明数据模型与格式无关。唯一取舍：迷你格式没有 i128，显式降级为字符串（C13）。

运行：`cd 45-serde/verify && TMPDIR=$HOME/tmp-build CARGO_TARGET_DIR=$HOME/tmp-build/serde-verify-target cargo run --offline` → `43 passed, 0 failed`。

## 上游测试

- `cargo test -p serde -p serde_core`：单元 1 项 + 文档测试 **68 项，全过**（文档里的例子本身就是测试，含手写 Serialize 示例）。
- `cargo test -p serde_test_suite`（19 个测试文件中的 19 个目标，`serde_test` 的 Token 断言做格式无关测试）：**276 + 129 = 405 项，全过，0 失败**。覆盖 ser/de、roundtrip、注解、借用、宏、Value、ignored_any、identifier、remote、gen、regression、de_error、deprecated、三类枚举标签、self、serde_path。
- `cargo test -p serde_test_suite --test compiletest`：**ignored——trybuild UI 测试要求 nightly**，本机 stable 1.100.1 跑不了，已记录。
- `test_unstable` 未跑：需 `serde/unstable` feature（nightly 功能），已记录。
- 合计上游：**474 项通过，0 失败**（1 + 68 + 405）。
- 构建注意：`/tmp` 只有 512 MB，`TMPDIR=$HOME/tmp-build` + `CARGO_TARGET_DIR=$HOME/tmp-build/serde-target`；`serde_json` 等依赖走本机 cargo 缓存，离线可构建。

## 有意思的发现

1. **serde 本体不含任何一种格式**。想把 struct 变成 JSON 得另加 serde_json；想读 YAML 得另加 serde_yaml。框架只给契约——这正是它能活 10 年、被全生态复用的原因：契约稳定，格式随便换。
2. **derive 宏展开后与手写代码无差别**。`serialize_struct` + `serialize_field` + `end()`，没有反射、没有运行时类型表。Rust 解决“序列化”的办法是编译期代码生成，不是运行时内省。
3. **untagged 枚举是“先缓冲整棵树再试”**：`Content` 缓冲 + 逐变体试错，代价是不能流式、性能差一截——`#[serde(untagged)]` 不是免费的，变体多的时候要掂量。
4. **`deserialize_any` 分格式**：JSON 这类自描述格式能实现它，bincode 这类二进制格式不能——所以 `serde_json::Value` 能从 JSON 来，却不能从 bincode 来。格式能力边界藏在 trait 的默认方法里。

## 诚实缺口

- 只读了 ser/de 核心、derive 主干、internals 的属性与重命名；`serde_derive/src/de/` 的 untagged/content 缓冲生成细节、`de/impls.rs` 全部 3,169 行只扫了结构，未逐行读。
- 上游 compiletest（trybuild UI 测试）因需 nightly 未跑；`test_unstable` 因需 unstable feature 未跑。
- 没测真实格式之外的东西：没跑 serde_json 以外的格式（无 YAML/bincode 依赖），没测 no_std 构建，没测 MSRV 1.71。
- 自研迷你格式是教学实现：i128 降级为字符串、map 键只支持字符串、没有流式/零拷贝优化。
- 未向 serde 提 issue/PR（按既定规矩）。

## 对自研项目的启示

- 做纯软件工具（如下一代下载器）时，配置/任务状态/断点续传记录的序列化层直接用 serde + serde_json：struct 上加 derive 就有 JSON，换 bincode/postcard 只要换格式 crate，业务代码一行不动。
- 学 serde 的分层：**契约（trait）与实现（格式）分离**。自己设计工具内部模块时，定义小 trait、让多种实现去满足它，比“一个大类包揽一切”活得久。
