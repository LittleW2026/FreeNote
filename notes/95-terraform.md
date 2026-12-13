# #95 hashicorp/terraform（Go 基础设施即代码）

- 版本：`version/VERSION` 为 `1.18.0-dev`，克隆 HEAD `ff79b3b4`（2026-12-08，`funcs: one() no longer marks the entire result as sensitive (#39578)`），浅克隆 51 MB
- 协议：**BUSL-1.1（Business Source License，非 OSI 开源协议）**，LICENSE 里 Licensor 已是 IBM（HashiCorp 被 IBM 收购后），Additional Use Grant 禁止拿它做与 IBM 付费版竞争的托管/嵌入式 offering；队列 Star 50,539。**只学思路，绝不抄代码进以后的 MIT 项目**；队列备注了 MPL-2.0 的 opentofu/opentofu 是同源分叉替代
- go.mod 要求 Go 1.27.4（本机 1.27.5 够）；规模（只读统计）：`internal/` 下 2,071 个 .go 文件、717 个 *_test.go；最大三块 `internal/command` 11M、`internal/terraform` 7.0M、`internal/stacks` 4.0M
- **状态：已完成并计入（2026-12-12 补跑，11:09 统一批准 21 个都跑后按轻到重顺序第七个，轻量档最后一个）。** 初版只做分析（克隆未过执行风险检查）；补跑时模块拉取 4 分 48 秒、未弹审批卡，自写验证、上游范围验证、端到端冒烟全部实测，见下「实测结果」。进度 85/100 → 86/100。

## 这是什么 / 为什么这样设计

Terraform 是基础设施即代码（IaC）的事实标准：用户用 HCL 声明式写“我要什么样的云资源”，Terraform 负责算出从现状到目标的最小变更集（plan），确认后执行（apply），并把“它以为的世界长什么样”存进 state 文件。它解决的业务问题是：云资源手工点控制台不可复现、不可审查、不可回滚；声明式配置 + 状态文件把基础设施变成可版本化、可 diff 的软件工件。

它最核心的设计取舍是**核心不认识任何云**：core 只懂配置语言、依赖图、状态与变更计算，所有云厂商逻辑都在 provider 插件进程里（gRPC 协议 tfplugin5/tfplugin6）。这让生态（几千个 provider）与核心解耦，代价是插件协议必须极其稳定、值必须能跨进程序列化——这直接催生了下面一整套类型系统。

## 工程实现（只读核实）

- **三方对账是心脏**：plan 的本质是 prior state（上次记录）× config（想要的）× provider 的 PlanResourceChange（云端真实约束）三方合并。`internal/plans/objchange.ProposedNew` 把 config 的已配置属性与 prior 的 computed 属性拼成“提议新值”（config 赢配置项、prior 保 computed 项、新建时 computed 变 unknown 占位），再交给 provider 修订成 planned state；与 prior diff 出 Action（Create/Update/Delete/Replace…，`internal/plans/action.go`，Replace 还分先删后建/先建后删）。unknown 值（cty 的一等公民）让“apply 时才知道的值”能在 plan 阶段参与图计算而不必假装已知——这是它比普通 diff 引擎高明的地方。
- **一切皆图**：`internal/terraform` 把配置展开成 DAG（`graph_builder_plan.go`/`graph_builder_apply.go` 两套构图 + 一排 `transform_*.go` 变换器：挂配置、挂 schema、挂 state、加 destroy 节点、处理 create-before-destroy…），`internal/dag` 并行走图：`Connect(依赖方, 被依赖方)`，依赖先走、无关节点并行（Walker 每顶点两个 goroutine + 信号量限并行度，Context 里 `parallelSem`）；上游失败的节点诊断被抑制只报根因（`upstreamFailed`）。Tarjan 求环、传递约简都在 dag 包。plan 图与 apply 图是同一套机制的两次构图，apply 只是把 plan 里的变更变成可执行节点——“plan 即契约”由此落地。
- **Context 是总线**：`internal/terraform/context.go` 的 `Context` 持有 plugins/hooks/并行信号量/停止钩子，`Plan()`/`Apply()`（context_plan.go/context_apply.go）是入口；refresh（读真实云状态回写 state）、import、moved 块重构（`prePlanFindAndApplyMoves`）、check 块、ephemeral 资源、deferred 变更都是挂在 plan 流水线上的阶段。文件命名本身就是功能清单：context_plan_*_test.go 一排（import/policy/ephemeral/identity/query…）。
- **provider 协议即接口**：`internal/providers/provider.go` 的 `Interface` 是 core 眼中的 provider 全貌——GetProviderSchema、Validate*、ConfigureProvider、ReadResource、PlanResourceChange、ApplyResourceChange、UpgradeResourceState、Stop…；实现侧 `internal/plugin`/`plugin6` 用 go-plugin + gRPC 把它搬到子进程，`tfplugin5`/`tfplugin6` 是 protobuf 定义。schema（`internal/configs/configschema`：Attribute 的 Required/Optional/Computed/Sensitive 标志）是 core 与 provider 的共同语言，cty 类型系统（zclconf/go-cty）承载值与 unknown/marks（sensitive 标记随值传播，HEAD commit 修的正是 `one()` 函数的 sensitive 传播）。
- **语言层**：HCL 解析在外部库，`internal/configs` 把 HCL body 解码成 Module/Resource/Provider 等结构（module_call、module_merge 处理模块组合与覆盖）；`internal/lang` 是表达式求值（Scope、函数库 funcs/：cidr/collection/conversion…、marks 处理 sensitive/ephemeral）；`internal/addrs` 给一切可寻址对象定地址语法（`module.app.aws_instance.web["blue"]`），地址是 state、plan、targeting、import 共用的主键。
- **state 是数据库不是缓存**：`internal/states`（State/Module/Resource/InstanceObject，sync 包装保并发安全）+ `statefile`（JSON 格式 version0→4 的逐级 upgrade 链，老 state 永远能读）+ `statemgr`（锁、持久化抽象）；backend（`internal/backend`：local/remote/cloud/pluggable）决定 state 存哪、锁怎么加、plan/apply 在哪跑。state 里存的是 provider 返回的完整属性，所以它既是下次 diff 的基线也是敏感信息集中地——这是 Terraform 运维事故的头号来源，设计上无法消除只能靠 backend 加密与锁。
- **plan 文件是签名工件**：`internal/plans/planfile` 把 plan + 配置快照打包，apply 时校验配置未变，防“审的是 A、执行的是 B”。`internal/getproviders` 管 provider 的下载/校验/镜像源/签名（registry_client、package_authentication、filesystem_mirror），`depsfile` 是 `.terraform.lock.hcl` 锁文件——供应链完整性是 init 阶段的正事。
- **外围**：`internal/command` 是全部 CLI 子命令（11M，最大块，含 fmt/console/test 框架 moduletest）；`internal/stacks` 是新一代 Stacks 编排（多组件部署）；`internal/cloud`/`cloudplugin` 对接 HCP Terraform；`internal/policy`、`internal/checks` 是策略与健康检查。provisioner（local-exec 等）被刻意边缘化——官方立场是“声明式之外的事情别用 Terraform 做”。

## 自写验证（已跑，4 测试全过、两次一致）

`lab95_verify_test.go.txt`：4 个测试函数、约 16 项断言，拷进 `internal/addrs/` 跑（该包已依赖 dag，objchange/configschema/cty 均可达，避免编译巨大的 internal/terraform 测试包；跑完已删，克隆还原干净）。覆盖：地址解析往返（module+for_each 字符串键、count 整数键、垃圾地址报错不 panic，`inst.Resource.Resource.Type` 字段链成立）、DAG 走图顺序（Connect(b,a) 表示 b 依赖 a，a→b→c 严格序）、环检测（Validate 报错 + Cycles 非空）、ProposedNew 三方合并（config 赢、computed 保 prior）。

两处分析期推断被实测纠正：
- `Ancestors/Descendants` 返回 `dag.VertexSet`（`setMap[Vertex]` 别名），计数用 `.Len()` 不是 `len()`；语义方向与推断一致（Ancestors(c)=2、Descendants(a)=2）。
- **ProposedNew 新建时 computed 是 null 不是 unknown**：null prior 被替换成 `schema.EmptyValue()`（全属性 null），unknown 占位由 provider 的 PlanResourceChange 后填。数据资源走 `PlannedDataResourceObject` 的全 unknown prior 技巧才直接产出 unknown——已加断言把这条钉死。这修正了分析期「新建时 computed 变 unknown 占位」的说法：unknown 是一等公民没错，但注入点在 provider 边界，不在 ProposedNew。

## 实测结果（2026-12-12 补跑）

环境：Go 1.27.5，`GOMAXPROCS=2 GOFLAGS=-p=2 GOMEMLIMIT=650MiB`，GOTMPDIR/GOCACHE/GOPATH 全在 /home；带代理拉模块（`go mod download` 4 分 48 秒）、清代理变量跑测试（清代理会断模块拉取——直连 TLS 被沙箱中间件拦截，报 `first record does not look like a TLS handshake`）。

- 自写验证：4/4 全过，`-count=2` 两次一致。
- 上游范围验证（PASS 行计数含子测试）：`internal/dag` 69、`internal/addrs` 838（含自写 4）、`internal/plans/...` 217、`internal/states/...` 163、`internal/terraform` 的 `TestContext2Plan|TestContext2Apply` 905，全部通过。`internal/lang/funcs` 580 通过、2 个子测试失败（TestFileExists 的 unreadable 目录）：root 绕过权限位、stat 不报错，环境原因非库 bug。
- 端到端冒烟：`go build` 出 terraform 二进制（179 MB，低并行 8 分 17 秒），用内置 terraform provider 的 `terraform_data` 两资源依赖链（b.input = a.output）真跑全流程：init 识别 builtin provider；plan 显示 id/output 为 `(known after apply)` 且 unknown 沿依赖传播到 b.input；apply 后 state 文件 version 4、serial 递增、output 值正确落盘；二次 plan 无变更（-detailed-exitcode=0）；改 input 后两资源 in-place 更新；destroy 后 state 资源清空。全通，不依赖任何云账号。

## 诚实缺口

- provider 插件握手（go-plugin + gRPC 子进程）未实测：端到端冒烟用的是内置 provider（进程内），tfplugin5/6 线协议、插件发现/签名校验（getproviders）只读了源码。
- state 锁竞争、remote/cloud backend、stacks、policy、rpcapi 未实测；HCL 语法与 cty 细节在外部仓库（hashicorp/hcl、zclconf/go-cty），只通过使用面验证。
- 上游只跑了范围子集（约 2,400 个 PASS），717 个测试文件未全量；command 包（11M，最大块）未跑。
- BUSL-1.1 的 Change Date / 转换后协议未细读 LICENSE 后半（只确认了 Licensor=IBM 与 Additional Use Grant 的竞争限制）。

## 补跑记录（2026-12-12 已执行）

按原补跑清单执行完毕：模块拉取 4 分 48 秒；自写验证拷入 `internal/addrs/` 跑通后删除、克隆 `git status` 干净；上游范围验证 dag/addrs/plans/states/lang-funcs + internal/terraform Plan/Apply 精选；可选的内置 provider 端到端冒烟也做了。唯一偏离：清代理变量须在模块拉取之后（先拉后清），否则拉取被中间件拦截。
