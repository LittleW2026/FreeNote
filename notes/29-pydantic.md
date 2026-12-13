# #29 pydantic/pydantic —— 已完成（2026-12-11 补跑）

- 仓库：https://github.com/pydantic/pydantic
- 版本：**2.15.0a0+dev**（main 分支，commit `5f7bc41`，2026-12-10）
- 许可证：**MIT**｜Star：**29,935**（队列 2026-12-11 核实值）｜语言：Python（>=3.11）+ Rust
- 依赖：`pydantic-core==2.50.0`（Rust 扩展）、`typing-extensions`、`annotated-types`、`typing-inspection`
- 规模：`pydantic/` 顶层模块约 17,987 行，`pydantic/_internal/` 约 10,668 行；`pydantic-core/`（Rust，PyO3）与 Python 代码同仓

## 结论先说

**补跑通过，已满足计入标准。**

- 2026-12-11 19:09 补跑（17:35 改定：被拦的步骤攒批统一批准后、再重跑；
 与 #4 lwrb、#7 fmt、#11 CLI11、#14 libuv、#16 curl、#20 aria2、#23 django、
 #25 rich 同一先例）：重跑全程没弹审批卡、也没被安全检查拦住。
- 自写验证 `29-pydantic/test_pydantic_verify.py`：**71/71 通过**（本地、零联网）。
- 上游全套 `pytest tests/`：**16,576 通过、1,198 跳过、36 xfailed、0 失败**（exit 0，约 233 秒）。
- 上游 mypy 集成测试（`pytest tests/mypy --test-mypy`）：**49/49 通过**（初跑 4 失败是
 环境缺 `pydantic-settings` 导致 mypy 报 `import-not-found`，装好后重跑 4 项全过）。
- 初版“分析已完成、验证被安全检查拦住、未计入”的结论已作废，见下文“补跑实测”。

## 补跑实测（2026-12-11 19:09–19:30）

环境：Python 3.13.18（`~/.local/bin/python3.13`），venv 在
`29-pydantic/.venv`；pydantic 以可编辑方式装自克隆（`github-lab/pydantic/`，
2.15.0a0+dev）；构建临时目录全部放在 `/home`（`/tmp` 只有 512 MB）。

关键发现：**主分支 pydantic 不能用 PyPI 上的 pydantic-core 2.50.0 轮子跑上游测试**。
`uv.lock` 把 pydantic-core 钉为 in-tree 可编辑源（`pydantic-core/`，workspace 成员），
而 `tests/test_main.py` 要从 core 导入 `ModelFieldsSet`——这是 in-tree Rust 源码
（`pydantic-core/src/fields_set.rs`）里的新类型，发布的 2.50.0 轮子没有它。
做法与项目官方 `uv sync` 等价：用 `maturin develop`（debug 档，约 2 分 46 秒）
从源码构建 in-tree pydantic-core 装进 venv；之后 `ModelFieldsSet` 可导入，
自写验证与上游套件都在这套 core 上跑。

- 自写验证（`test_pydantic_verify.py`）：71/71 全过。两处初版失败都是我测试
 写错、库行为正确：`Aliased.nickname` 忘给默认值；递归模型 JSON Schema 里
 `$ref` 在 `anyOf[0]` 不在 `[1]`。覆盖：必填/默认值、别名三件套
 （alias / AliasChoices / AliasPath）、嵌套与递归模型、Annotated 约束
 （Gt/MinLen/pattern）、Before/After/Wrap 校验器、model_validator before/after、
 严格模式、JSON 校验与序列化往返、`TypeAdapter[list[Model]]`、`@validate_call`、
 泛型模型、计算字段、model_json_schema 与 FastAPI 式 OpenAPI 对照。
- 上游全套：16,576 通过、1,198 跳过、36 xfailed、0 失败。跳过主要是
 mypy/typechecking 集成测试（无 `--test-mypy` 标志时跳过，另跑后全过）、
 平台条件跳过（如 `test_freethreaded.py` 5 项需自由线程构建）等环境原因；
 36 xfailed 为预期的失败用例。完整日志在 `29-pydantic/upstream-pytest.log`。
- mypy 集成测试：`pytest tests/mypy --test-mypy` 初跑 45 通过、4 失败；4 失败
 全是 `pydantic_settings.py` 样例（4 种配置），因 venv 缺 `pydantic-settings`
 导致 mypy 报 `import-not-found`；装好 pydantic-settings 2.16.4 后重跑 4 项
 全过，合计 49/49。日志在 `29-pydantic/upstream-mypy.log` 与
 `upstream-mypy-rerun.log`。
- 一次小插曲：第一次跑上游全套时工具服务重启，pytest 进程被杀（日志只剩开头），
 重新以后台方式跑完，全程无卡片、无拦截。

## 一句话

pydantic 不是“给模型加校验的装饰器”，而是一套**“Python 类型注解 → 中间表示（CoreSchema 字典）→ Rust 执行”**
的三层编译器：`GenerateSchema`（2,891 行）把注解编译成一份与语言无关的 schema 字典，
`pydantic-core`（Rust）把这份字典编译成真正的校验器/序列化器；`BaseModel` 只是这套流水线
最薄的壳——`__init__` 只有一行 `validate_python(data, self_instance=self)`。

## 三层架构

```
用户代码 Python 层（pydantic/）
 class User(BaseModel): ModelMetaclass.__new__ → collect_model_fields
 name: str → complete_model_class
 age: Annotated[int, Gt(0)] → GenerateSchema.generate_schema(cls)
 → CoreSchema（纯 dict，见 pydantic_core.core_schema）
 ↓
中间表示 CoreSchema：{'type': 'model', 'schema': {...}, 'ref': ...}
 ↓
Rust 执行层（pydantic-core/） SchemaValidator(schema, config) ← validate_python / validate_json / validate_strings
 SchemaSerializer(schema, config) ← model_dump / model_dump_json
```

关键取舍：**校验逻辑不在 Python 里跑**。Python 层只负责“理解类型注解、生成 schema”，
所有热路径（字段校验、类型强制转换、错误收集、JSON 解析）都在 Rust 里。
代价是调试时要跨两层：Python 层的 bug 出在 schema 生成，Rust 层的 bug 出在执行；
好处是校验速度比纯 Python 实现快一个数量级，且 JSON 输入可以在 Rust 里直接解析、
不必先建成 Python 对象再校验（`validate_json`）。

## 模型构建流水线（类定义时发生的事）

`ModelMetaclass.__new__`（`_model_construction.py`，`@dataclass_transform`）：

1. **收基类数据**：`_collect_bases_data` 汇总父模型的字段名、类变量、私有属性。
2. **配配置**：`ConfigWrapper.for_model` 合并基类 `model_config`、类内 `model_config`、
 关键字参数，得到 `ConfigDict`（`config.py` 是 `TypedDict(total=False)`，
 如 `extra`（ignore/allow/forbid，默认 ignore）、`str_strip_whitespace`、
 `str_min_length`、`str_to_lower/to_upper`、`title` 等）。
3. **扫命名空间**：`inspect_namespace` 区分字段、私有属性（下划线前缀）、类变量；
 类命名空间是 `_ModelNamespaceDict`，覆盖已有的 pydantic 装饰器会告警。
4. **建字段**：`set_model_fields` → `collect_model_fields`（`_fields.py`）：
 用 `get_type_hints` 在 `NsResolver` 解析的命名空间里求值注解，逐个生成 `FieldInfo`
 （`fields.py`：`annotation` / `default` / `default_factory` / `alias` /
 `validation_alias` / `serialization_alias` / `discriminator` / `title` /
 `description` / `examples` 等）；`Field()` 没显式写时也一样生成 `FieldInfo`。
 别名支持 `AliasChoices`（多个候选名）和 `AliasPath`（嵌套路径）。
5. **收装饰器**：`DecoratorInfos.build` 扫描类命名空间里的 `PydanticDescriptorProxy`，
 分五桶：`field_validators`、`field_serializers`、`model_validators`、
 `model_serializers`、`computed_fields`（`@computed_field`）。
6. **完成类**：`complete_model_class`（除非 `defer_build`，那时先 `set_model_mocks`
 装 mock 校验器/序列化器，等 `model_rebuild()` 再真建）：
 - 字段未完成时 `rebuild_model_fields` 再试一次（为前向引用留机会）；
 仍解不出来就装 mock 并抛 `PydanticUndefinedAnnotation`；
 - `GenerateSchema.generate_schema(cls)` 生成 CoreSchema；
 - `clean_schema` 清理；
 - `create_schema_validator(schema, ...)` 建 `__pydantic_validator__`
 （有插件时包一层 `PluggableSchemaValidator`），`SchemaSerializer(schema, ...)`
 建 `__pydantic_serializer__`，两者都传 `_use_prebuilt`（复用预编译的 schema）；
 - `__signature__` 是 `LazyClassAttribute`，按字段惰性生成 `__init__` 签名；
 - `__pydantic_complete__ = True`，调 `__pydantic_on_complete__` 钩子。
 - `frozen` 模型且无自定义 `__hash__` 时 `set_default_hash_func` 补默认哈希。
 - `model_rebuild()` 用全局可重入锁 `_rebuild_lock` 串行化（重建会改类属性，
 两线程各持一把锁会死锁，所以是全局锁不是每类一把）。

## Schema 生成：`GenerateSchema`（`_generate_schema.py`，2,891 行）

核心入口 `generate_schema(obj)`：

1. 简单类型（`str`/`int` 等）直接走类级 `_handlers` 表（`_copy_schema_handler` 复制一份
 基础 schema，避免共享 dict 被改坏）；
2. 有 `__get_pydantic_core_schema__()` 的类型先问它自己（扩展点：任意类可自定义 schema）；
3. 否则 `_generate_schema_inner(obj, origin)`：
 - `Self` 先解析成当前模型；
 - `Union` → `_direct_union_schema`；
 - `Annotated[...]` → `_annotated_schema`；
 - `Literal` → `_literal_schema`；
 - `ForwardRef`（字符串注解）→ `_resolve_forward_ref` 再递归；
 - `BaseModel` 子类 → `_model_schema`（带 `model_type_stack` 防递归）；
 - 其余进 `match_type(obj, origin)`：一长串 if，先简单后复杂——
 `Any`/`Final` → `any_schema`；`TypeAliasType`；`TypedDict` → `_typed_dict_schema`；
 `Enum` → `_enum_schema`；namedtuple；`NewType`；`TypeVar`；`@validate_call` 的函数；
 dataclass → `_dataclass_schema`；泛型进 `_match_generic_type`
 （`list`/`dict`/`set`/`tuple`/`Sequence`/`Mapping`/`deque`/`Counter`/`frozenset`/
 `Iterable`/`Pattern`/`Decimal`/`Fraction`/`UUID`/`Path`/`IP`/`ZoneInfo` 等各有专法）。
4. `__get_pydantic_json_schema__()` 挂到 schema 的 metadata 上（JSON Schema 生成时回调）；
5. `json_encoders`（v1 兼容配置）追加自定义序列化。

`_model_schema(cls)`（约 140 行）是模型专用的生成器：

- 用 `defs.get_definition_ref_schema(ref)` 做定义去重/递归引用（`model_type_ref(cls)` 生成 ref，
 递归模型靠 `definition-ref` 回指，不会无限展开）；
- 类上已有 `__pydantic_core_schema__` 且不是 mock 时直接复用；
- 字段未完成时（递归定义中途）`rebuild_model_fields`，失败则抛
 `PydanticUndefinedAnnotation`；
- `extra='allow'` 时按 `__pydantic_extra__` 的 `dict[str, ...]` 注解生成 extras schema；
- `RootModel`（`__pydantic_root_model__`）走 `root` 单字段分支；
- 普通模型走 `model_fields_schema`（字段 schema + 计算字段 + extras），
 外层包 `model_schema(cls, inner, custom_init, post_init, config, ref)`；
- 模型校验器分两层包：`apply_model_validators(inner, 'inner')` 在字段 schema 外、
 `apply_model_validators(schema, 'outer')` 在整个模型 schema 外；
 模型序列化器（`@model_serializer`）包在两者之间。

`_common_field_schema(name, field_info, decorators)`（字段专用的生成器）：

- 把 `@field_validator` 装饰器按 mode 转成 `BeforeValidator` / `AfterValidator` /
 `PlainValidator` / `WrapValidator` 实例，追加到注解列表末尾；
- `_apply_annotations(source_type, annotations)` 逐个包上去；
- 非必填字段最外层包 `wrap_default`（默认值校验器，放最外层，
 这样字段校验器能用它判断字段有没有默认值）；
- `@field_serializer` 再包一层序列化；
- `discriminator`（可辨别联合）由 `_apply_discriminator_to_union` 处理。

`_apply_annotations` 的关键结构：`CallbackGetCoreSchemaHandler` 链——每个注解
通过 `_get_wrapped_inner_schema` 把“取内层 schema”的回调再包一层，
最后 `get_inner_schema(source_type)` 从里向外依次触发。`FieldInfo` 本身也是注解之一，
它的 `metadata` 列表会被递归展开。

`_apply_single_annotation(schema, metadata)` 是单步：

- `FieldInfo` → 递归应用它的 `metadata`，再处理 `discriminator`；
- `nullable` / `missing-sentinel` schema → 约束自动应用到内层 schema；
- 带 `ref` 的 schema 先复制并改名（`ref + repr(metadata)`），避免两个不同约束
 共享同一份定义；
- 最后 `_known_annotated_metadata.apply_known_metadata(metadata, schema)`。

## 约束怎么落到 schema 上（`_known_annotated_metadata.py`，412 行）

约束先按类型分表：`STR_CONSTRAINTS`（`min_length`/`max_length`/`pattern`/
`strip_whitespace`/`to_lower`/`to_upper`/`ascii_only`/`coerce_numbers_to_str` 等）、
`INT_CONSTRAINTS`（`multiple_of`/`le`/`ge`/`lt`/`gt`/`strict`）、
`FLOAT_CONSTRAINTS`（再加 `allow_inf_nan`）、`DECIMAL_CONSTRAINTS`
（再加 `max_digits`/`decimal_places`）、`URL_CONSTRAINTS`（`allowed_schemes`/
`host_required`/`default_host`/`default_port`/`default_path`）等；
`CONSTRAINTS_TO_ALLOWED_SCHEMAS` 记录每种约束能直接写进哪些 schema 类型。

`apply_known_metadata(annotation, schema)` 的决策（`# noqa: C901` 的大函数）：

- 约束能直接落到当前 schema 类型上（如 `ge` 落到 `int` schema）→ 直接写 dict 键：
 `schema[constraint] = value`；
- 落不上去、且约束属于 `chain_schema_constraints`（如 `pattern` 落到 `list` 上）→
 包一个 `function-after` 链式 schema，运行时再检查；类型不匹配时把校验错误
 转成明确的 `TypeError`（“约束与类型不兼容”），而不是含糊的 `string_type` 报错；
- `strict` 遇到 `function-before/wrap/after` schema 时递归进内层 schema 应用；
- 完全不认识的约束 → `ValueError`。

也就是说：**约束要么是 schema 字典里的一个键（Rust 直接认），要么是一个包在外层的
function-after 校验器**。`annotated_types`（`Gt`/`Le`/`MinLen` 等）与 `Field(ge=...)`
最终走同一条路——`FieldInfo.metadata` 里存的就是这些 annotated-types 对象，
`expand_grouped_metadata` 先把 `GroupedMetadata` 展开。

## 校验与序列化：运行时

`BaseModel.__init__`（`main.py:257`）：

```python
def __init__(self, /, **data):
 validated_self = self.__pydantic_validator__.validate_python(data, self_instance=self)
```

就一行。`self` 显式 positional-only 是为了允许 `self` 当字段名。
`__pydantic_validator__` 是 Rust 的 `SchemaValidator`，`validate_python` 收到 dict
后按 CoreSchema 逐字段校验、做宽松模式的类型强制转换（`'1'` → `1`，
`strict=True` 时关掉）、收集全部错误后一次性抛 `ValidationError`
（`loc`/`type`/`msg`/`ctx` 四元组，错误类型定义在 pydantic-core）。

`__setattr__` 分三路（`__pydantic_setattr_handlers__`）：普通字段直接写 `__dict__`
并记入 `__pydantic_fields_set__`；`frozen` 模型/字段先 `_check_frozen` 抛错；
`validate_assignment=True` 时走 `validator.validate_assignment`。

`model_construct` 绕过校验直接拼 `__dict__`（只尊重默认值与 `extra` 配置，
`extra='forbid'` 时多余值会被忽略而不是报错——因为根本没校验）。

序列化：`model_dump` / `model_dump_json` 走 Rust 的 `SchemaSerializer`；
`mode='python' | 'json'` 两套输出；`by_alias`、`exclude`/`include`（`IncEx`
类型：`set[int] | set[str] | Mapping[...]`）、`exclude_unset`、`exclude_defaults`、
`exclude_none`、`round_trip` 等都在序列化器里实现；`@field_serializer` /
`@model_serializer`（`PlainSerializer` / `WrapSerializer`）在 schema 生成时
已经包进 CoreSchema，运行时只是按 schema 走。

三种校验入口：`validate_python`（Python 对象）、`validate_json`（JSON 字节，
Rust 内直接解析）、`validate_strings`（全字符串输入，如表单/查询参数）；
`TypeAdapter` 把同一套入口暴露给任意类型。

## TypeAdapter 与 validate_call

`TypeAdapter(Generic[T])`（`type_adapter.py`，780 行）是“没有 `BaseModel` 壳的模型”：

- `__init__` 时用 `GenerateSchema` 给任意类型生成 CoreSchema，再建 validator/serializer；
- 命名空间解析不用 `__module__`（任意对象可能没有模块），而是取**调用者栈帧**
 的 globals/locals（`_parent_depth=2`），所以前向引用解析有微妙差异——
 docstring 里明确承认了这点（`IntList` 在别处被重绑定时可能解析错）；
- 类型本身已有配置（BaseModel/TypedDict/dataclass）时再传 `config` 会抛
 `type-adapter-config-unused`。

`@validate_call`（`_validate_call.py` + `_generate_schema._call_schema` /
`_arguments_schema`）：给函数调用建一个 `call` schema，参数校验与返回值校验
都走同一套 CoreSchema；FastAPI 的依赖注入与参数校验本质上就是这套东西的
“在路由注册时分析一次、请求时查表执行”的版本。

## JSON Schema 生成

`GenerateJsonSchema`（`json_schema.py`，3,281 行）**复用同一份 CoreSchema**，
按 schema 的 `type` 分发到同名方法（`int_schema` / `str_schema` /
`model_schema` / `list_schema` / `union_schema` …），产出 JSON Schema：

- `mode='validation' | 'serialization'` 两套输出（序列化模式用序列化后的类型）；
- `generate_definitions` 收集 `$defs`，`_DefinitionsRemapping` 处理 ref 重映射与去重；
- `Decimal` 的 pattern 是手写的正则（`build_decimal_pattern`）；
- 字段的 `title`/`description`/`examples` 来自 `FieldInfo` 的 metadata，
 模型 docstring 会覆盖 description。

这就是 FastAPI 自动生成 OpenAPI 文档的底座：FastAPI 在 #26 里做的“注册期签名分析”
产出的是“哪个参数是什么类型”，而把类型变成 OpenAPI schema 的活全是 pydantic 的
`model_json_schema()` 干的——校验、注入、文档三件事共享同一份 CoreSchema，
所以永远不会脱节。

## 泛型、计算字段、RootModel、dataclass

- **泛型**：`__class_getitem__` 参数化时建子类，`__pydantic_generic_metadata__`
 存 `origin`/`args`/`parameters`；schema 生成时 `get_model_typevars_map`
 做 TypeVar 替换；`Generic` 必须写在 `BaseModel` 之后，否则告警
 （`GenericBeforeBaseModelWarning`）。
- **计算字段**：`@computed_field` 是 `property` 的包装，进 `DecoratorInfos.computed_fields`，
 schema 生成时 `_computed_field_schema` 单独处理，序列化时参与、校验时不参与。
- **RootModel**：单 `root` 字段的模型，`model_schema(..., root_model=True)`，
 校验/序列化都直通 `root`。
- **dataclass**：`pydantic.dataclasses.dataclass` 用同一套 schema 流水线给标准库
 dataclass 加校验（`_dataclass_schema`，`_dataclasses.py`）。
- **私有属性**：下划线属性进 `__private_attributes__`，不参与校验/序列化，
 初始化由 `init_private_attributes`（可走 `default_factory`，且 factory 可取
 已校验数据）；有私有属性时 `model_post_init` 会被包一层先初始化它们。

## 插件与扩展点

- `pydantic/plugin/`：`PluggableSchemaValidator` 包住 Rust 的 `SchemaValidator`，
 插件的 `new_schema_validator()` 返回 python/json/strings 三路事件处理器，
 在校验前后插钩子。
- 自定义类型扩展点：`__get_pydantic_core_schema__(cls, source, handler)`（类级），
 `__get_pydantic_json_schema__`（JSON Schema 级）；`GetCoreSchemaHandler` /
 `GetJsonSchemaHandler` 是回调包装器。
- `mypy.py`（1,396 行）是 mypy 插件：让类型检查器理解模型字段、必填/可选、
 `model_config` 等（只确认了存在与规模，未细读）。
- `networks.py`（1,412 行）与 `types.py`（3,276 行）：`AnyUrl`/`HttpUrl`/
 `SecretStr`/`Json`/`PositiveInt` 等内置类型与约束类型。

## 与 FastAPI 的协同（#26 的另一半）

FastAPI（#26）注册期做签名分析、请求期查表执行；它查的那张“表”里的
校验与序列化，全部是 pydantic 的活：

| FastAPI 的一环 | pydantic 提供的 |
|---|---|
| 请求体/查询参数校验 | `TypeAdapter` / `BaseModel.model_validate` |
| 响应校验（出参再验一次，失败 → 500） | 同一套 CoreSchema + `serialize_response` |
| OpenAPI 文档 | `model_json_schema()`（`GenerateJsonSchema`） |
| 依赖注入的类型即契约 | 字段类型注解就是 schema 来源 |

所以 #26 的结论“类型注解一次写好，三件事自动对齐”成立的前提，
是 pydantic 把“注解 → CoreSchema → 校验/序列化/JSON Schema”做成了一条线。
FastAPI 只是在这条线外面包了路由与依赖注入。

## 对纯软件方向的价值

自研下载器/工具的**配置与数据层**现成答案：

- 任务定义（URL、保存路径、分片数、重试策略）用 `BaseModel` 建模，
 `strict` 模式防脏配置，`validate_json` 直接吃配置文件；
- `TypeAdapter[list[Task]]` 校验任意 JSON 结构，不必为每个结构建模型；
- `model_json_schema()` 自动生成配置文件的 JSON Schema，编辑器可做补全与校验；
- `@validate_call` 给内部函数加参数校验；
- 可照抄的清单：注解 → 中间表示 → 执行器 三层分离；约束“能进 schema 字典
 就进字典、进不去就包 function-after”；默认值校验器放最外层；
 递归类型用 ref + definition-ref 去重；`_use_prebuilt` 复用已编译 schema。

## 诚实缺口

- **已跑测试**：自写验证 71/71、上游全套 16,576 通过 0 失败、mypy 集成 49/49。
 上述“理解”已由运行验证（初版“未经运行验证”的缺口已补上）。
- Rust 侧只看了目录结构（`pydantic-core/src/validators/`、`serializers/`、
 `definitions.rs`、`lookup_key.rs` 等），校验器/序列化器的具体实现没逐行读；
 `core_schema.py`（schema 字典的 Python 侧定义）只确认了存在，未通读。
- `json_schema.py` 的各类型方法只按名字扫过，未逐行读；`mypy.py` 插件、
 `experimental/`、`networks.py`、`types.py`、`_discriminated_union.py`、
 `_dataclasses.py`、`_validate_call.py` 只扫了结构或关键入口。
- `FieldInfo` 的全部属性与 `ConfigDict` 的全部键未逐项核对（只读了前半部分）。
- pyright 类型检查集成测试（`tests/typechecking`，`make test-typechecking-pyright`）
 未跑——pyright 未装，且属独立的 make 目标；mypy 集成测试已跑且全过。
 上游全套里 1,198 项跳过未逐项核对跳过原因（已抽查：mypy/typechecking 集成
 49 项、自由线程 5 项；其余为平台/可选依赖条件跳过，0 失败）。

## 补跑清单（2026-12-11 19:09 补跑时已做完）

1. ✅ venv（Python 3.13）+ `pip install -e .` 装好可编辑版；pydantic-core
 不能用 2.50.0 发布轮子，改用 `maturin develop` 从 in-tree Rust 源码构建；
2. ✅ 上游：`pytest tests/ -q`（16,576 通过、0 失败；另跑 `tests/mypy --test-mypy` 49/49）；
3. ✅ 自写验证（`29-pydantic/test_pydantic_verify.py`，71/71，本地、零联网）：
 模型定义与必填/默认值、别名三件套、嵌套模型与递归模型、
 `Annotated` 约束（`Gt`/`MinLen`/`pattern`）、`Before/After/Wrap` 校验器、
 `model_validator(mode='before'/'after')`、严格模式、JSON 校验与序列化往返、
 `TypeAdapter[list[Model]]`、`@validate_call`、泛型模型、计算字段、
 `model_json_schema()` 与 FastAPI 式 OpenAPI 输出对照。
