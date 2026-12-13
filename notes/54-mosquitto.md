# #54 eclipse-mosquitto/mosquitto — C 的 MQTT Broker

- 仓库：eclipse-mosquitto/mosquitto，EPL-2.0（+ EDL v1.0），Star 11,552（队列 2026-12-11 核实）
- 版本：**2.1.4**（HEAD 是 2.1.5-dev，commit `bc58528` "Simplify bridge notification code further"）
- 完成日期：2026-12-11
- 克隆：`github-lab/mosquitto/`（depth 1）
- 自写验证：`54-mosquitto/test_mosquitto_verify.c` + 驱动 `54-mosquitto/run_verify.sh`

## 一句话收获

Mosquitto 是“一个单线程 epoll 事件循环 + 两棵主题树 + 一个带引用计数的消息仓库”扛起整个 MQTT 协议：订阅和保留各是一棵按 `/` 分层的 uthash 孩子链表树，消息只存一份（`msg_store`，引用计数），QoS 1/2 的可靠性和离线排队只是同一条 `db__message_insert_outgoing` 在“在线发 / 离线排队”两种状态下的分支；v3.1.1 的 clean_session=false 与 v5 的 Session Expiry Interval 在 broker 内部统一成一个 `session_expiry_interval`，NEVER / IMMEDIATE 两种极端值分别对应“永不过期”和“断开即删”。

## 这是什么，为什么重要

MQTT 是物联网事实上的消息协议：轻量、发布/订阅、三种 QoS、遗嘱、保留消息、共享订阅。Mosquitto 是它的参考实现之一（Eclipse 基金会项目，作者 Roger Light），被无数嵌入式设备、Home Assistant、各类云厂商的边缘网关用作 broker；同时它还附带一个完整的 C/C++ 客户端库 libmosquitto / libmosquittopp 和 mosquitto_pub/sub/rr/ctrl/passwd/signal 一整套工具。

对嵌入式方向来说，它和 #15 mongoose、#16 curl、#18 redis、#52 libzmq 在同一条线上：都是“单进程网络服务怎么组织”的教科书。Mosquitto 的独特价值在于：

- 协议状态机极小：CONNECT / PUBLISH / SUBSCRIBE / DISCONNECT 等十来种包，一个 `read_handle.c` 的 switch 分发；
- 订阅匹配不用倒排索引，用主题树逐层走；
- 可靠性不靠重传线程，靠每个客户端的 out/in 消息队列 + mid 状态机；
- 安全/扩展全靠插件：密码文件、ACL 文件、动态安全插件、SQLite 持久化插件都是同一套 `MOSQ_PLUGIN_VERSION 5` 接口。

## 工程结构

```
mosquitto/
├── src/ broker 本体（约 28k 行 C，单进程单线程）
│ ├── mosquitto.c main：读配置、建监听 socket、进主循环
│ ├── loop.c mosquitto_main_loop：每轮做定时事 → mux__handle
│ ├── mux.c / mux_epoll.c|mux_poll.c|mux_kqueue.c 事件多路复用抽象
│ ├── net.c / listeners.c 监听 socket、TLS、Unix socket、PROXY 协议
│ ├── handle_*.c 各 MQTT 包的处理（connect/publish/subscribe/...）
│ ├── database.c 消息仓库、消息入队/出队、QoS 状态机
│ ├── subs.c 订阅树（normal/shared）+ 保留树
│ ├── retain.c 保留消息的存取与过期
│ ├── persist_read*.c / persist_write*.c 持久化（v234 / v5 两种格式）
│ ├── bridge.c 桥接：本 broker 作为客户端连上游 broker
│ ├── plugin_*.c 插件回调分发（v2/v3/v4/v5 四代兼容）
│ ├── session_expiry.c / will_delay.c / keepalive.c / sys_tree.c
│ ├── websockets.c 内置 WebSocket 实现（deps/picohttpparser）
│ └── conf.c 配置解析（3,201 行，选项面极大）
├── lib/ libmosquitto 客户端库（约 38k 行）
│ ├── connect.c / net_mosq.c / loop.c / thread_mosq.c 连接、网络、循环、线程
│ ├── send_*.c / handle_*.c / packet_mosq.c 发包、收包处理、包编解码
│ ├── property_mosq.c MQTT v5 属性编解码
│ ├── will_mosq.c / socks_mosq.c / tls_mosq.c 遗嘱、SOCKS 代理、TLS
│ └── cpp/ libmosquittopp（C++ thin wrapper）
├── libcommon/ broker 与客户端共用的小件：topic 匹配、UTF-8 校验、
│ 属性、密码哈希、base64、cJSON 封装、内存跟踪
├── client/ mosquitto_pub / mosquitto_sub / mosquitto_rr
├── apps/ mosquitto_passwd / mosquitto_ctrl / mosquitto_signal / db_dump
├── plugins/ acl-file / password-file / dynamic-security（JSON 用户/组/角色，
│ 可通过 $CONTROL 动态改）/ persist-sqlite / sparkplug-aware / examples
├── deps/ picohttpparser、uthash.h、utlist.h（vendored）
└── test/ 单元测试（CUnit，test/unit，27 个 C 文件）
 + broker 测试（282 个 Python 文件，test/broker）
 + lib/client/apps 测试（C++ gtest/gmock + Python）
```

构建（本机实测）：纯 `make` 即可。依赖缺省会逐个暴露出来，本机补装了四个开发包才编过：

- `libcunit1-dev`（单元测试用）
- `libcjson-dev`（libcommon 的 cJSON 封装要 `<cjson/cJSON.h>`）
- `libedit-dev`（mosquitto_ctrl 的交互 shell 要 `<editline/readline.h>`）
- `libmicrohttpd-dev`（db_dump 要 `<microhttpd.h>`，broker 的 HTTP API 也用它）
- `libgmock-dev`（`make test` 的 test/mock 要 `<gmock/gmock.h>`）

WebSocket 默认走内置实现（`WS_IS_BUILTIN` + picohttpparser），不需要 libwebsockets。

## 核心机制

### 1. 单线程主循环（src/loop.c）

`mosquitto_main_loop` 是个 `while(g_run)`：每轮先做定时事——保留消息过期检查、插件消息队列、释放已断开 context、keepalive 检查、watchdog、桥接检查、插件 tick、会话过期检查、遗嘱延迟检查、$SYS 树更新——然后 `mux__handle()` 在 epoll 上等事件（超时取 `db.next_event_ms`，默认 100ms 上限），最后处理信号标志。持久化按 `autosave_interval` / `autosave_on_changes` 定期 `persist__backup`。

没有工作线程池（除了可选的 TLS OCSP 等边角）：所有客户端共享这一个循环。这就是 Mosquitto 能做到“小”的根：状态全在 `struct mosquitto_db db` 这一个全局量里（见下）。

### 2. 全局数据库 db（src/mosquitto_broker_internal.h:464）

```c
struct mosquitto_db {
 dbid_t last_db_id;
 struct mosquitto__subhier *normal_subs; /* 订阅树 */
 struct mosquitto__subhier *shared_subs; /* 共享订阅树 */
 struct mosquitto__retainhier *retains; /* 保留消息树 */
 struct mosquitto *contexts_by_id; /* uthash：按 client id */
 struct mosquitto *contexts_by_sock; /* uthash：按 socket */
 struct mosquitto__base_msg *msg_store; /* uthash：消息仓库 */
 ...
};
```

### 3. 订阅树与保留树（src/subs.c、src/retain.c）

两棵树结构几乎一样：节点是 `struct mosquitto__subhier`，按 `/` 切分主题逐层挂孩子（孩子用 uthash 按层名索引），叶上挂 `subleaf` 链表（每个订阅：context + QoS + 选项 + 共享组名）。

- 订阅 `a/b/#` 时沿 `a → b → #` 建节点，在 `#` 节点挂叶；
- 发布 `a/b/c` 时从根沿 `a → b → c` 走，沿途凡遇到 `#` 节点就把它的叶全部命中，`+` 节点匹配任意一层；
- `$SYS/...` 主题不被裸 `#` 匹配（`mosquitto_topic_matches_sub("#", "$SYS/broker/version")` 返回不匹配），这是协议规定，见自写验证；
- 保留消息是另一棵平行树 `retainhier`，节点上直接挂一条 `base_msg`；新订阅者订阅后，broker 先把匹配的保留消息发给他（retain 位置 1），再正常收新消息。

### 4. 消息只存一份（src/database.c）

`struct mosquitto__base_msg` 在 `db.msg_store`（uthash，按 `store_id`）里只存一份，带 `ref_count` 和 `dest_ids`（已送达过的 client id 列表，用于 `allow_duplicate_messages=false` 时的去重）。每个客户端的待发/待收消息是 `struct mosquitto__client_msg` 节点，只存指针 + mid + 状态（`mosq_ms_queued / publish_qos1 / publish_qos2 / wait_for_pubrec …`），挂在该客户端的 `msgs_out` / `msgs_in` 队列上。QoS 1/2 的重传、去重、离线排队于是都只是队列状态机的不同分支：

- `db__message_store()`：收到的 PUBLISH 进仓库（QoS>0 或 retain 才存；还要过 ACL、配额、topic alias、消息过期）；
- `subs__process()`：沿订阅树找到所有匹配叶，逐个 `subs__send()`；
- `subs__send()`：按订阅 QoS 与发布 QoS 取 min（`upgrade_outgoing_qos` 可改），调 `db__message_insert_outgoing()`；
- `db__message_insert_outgoing()`：在线且有飞行配额 → 立即发（状态 publish_qos*）；在线但满 → 排队（queued）；**离线 → QoS 0 直接丢（除非 `queue_qos0_messages`），QoS>0 排队等重连**。这就是持久会话离线消息的全部机制。

### 5. QoS 握手

- QoS 0：发完就忘，没有 mid，没有重传；
- QoS 1：PUBLISH(mid) → PUBACK(mid)，`on_publish` 回调在 PUBACK 到达时触发；重连后未确认的按 mid 重发（DUP 位置 1）；
- QoS 2：PUBLISH → PUBREC → PUBREL → PUBCOMP 四步；broker 侧 `db__message_insert_incoming` 在 PUBREC 阶段把消息记下来，PUBREL 到达才真正投递，避免重放导致重复投递。`handle_publish.c` 里对 DUP=1 + QoS=0、mid=0 的 QoS>0 包、非法 QoS 值都会直接断开客户端——协议错误是断开，不是忽略。

### 6. 会话：v3.1.1 与 v5 的统一（src/handle_connect.c）

broker 内部只认一个 `session_expiry_interval`：

```c
static void set_session_expiry_interval(context, clean_start, protocol_version)
{
 if(clean_start == false && protocol_version != PROTOCOL_VERSION_v5){
 /* v3* has clean_start == false mean the session never expires */
 context->session_expiry_interval = MQTT_SESSION_EXPIRY_NEVER;
 }else{
 context->session_expiry_interval = MQTT_SESSION_EXPIRY_IMMEDIATE;
 }
}
```

- v3.1.1 `clean_session=false` → NEVER：断开后会话（订阅 + 离线队列）一直留着；
- v5 默认（不带 Session Expiry Interval 属性）→ IMMEDIATE：断开即删会话；想持久必须在 CONNECT 属性里显式带 `Session Expiry Interval`（mosquitto_sub 的 `-c` 会自动把它设成 UINT32_MAX）；
- 重连时 `handle_connect.c` 找到旧 context，把 `msgs_in/msgs_out` 队列、`subs` 数组、`last_mid` 整个 memcpy 到新 context，并把订阅叶上的 `leaf->context` 指针逐个改指新 context；旧 context 被标成 duplicate 后 `do_disconnect(SESSION_TAKEN_OVER)`。

### 7. 遗嘱、keepalive、$SYS

- 遗嘱存在 context 上；正常 DISCONNECT 会 `will__clear`，只有非正常断开（TCP 断、keepalive 超时、会话被接管时按规则）才发；`will_delay_interval`（v5）可让遗嘱延迟发送。
- keepalive 超时由 `keepalive__check()` 每轮扫；
- `$SYS/broker/#` 由 `sys_tree.c` 按 `sys_interval`（默认 10 秒）定时发布，payload 是纯文本，如 `$SYS/broker/version` 的值是 `mosquitto version 2.1.4`（不是光版本号）。

### 8. 插件与桥接

- 插件接口 `MOSQ_PLUGIN_VERSION 5`，事件点：basic_auth、acl_check、tick、message、persist、connect/disconnect、subscribe/unsubscribe、client_offline 等；`plugin_v2.c`–`plugin_v5.c` 做版本兼容。动态安全插件（`plugins/dynamic-security/`）把用户/组/角色/ACL 存成 JSON，用 `$CONTROL/dynamic-security/v1` 主题远程管理，不用重启。
- 桥接（`bridge.c`）：broker 自己作为 MQTT 客户端连上游 broker，按 `topic` 映射规则双向转发；桥接连接本身也是一个 context（`context->bridge`），有独立的 clean_start、session_expiry、receive-maximum 处理。
- 认证链：`password_file`（mosquitto_passwd 生成，默认 bcrypt 式 `$7$` 格式）、`acl_file`、PSK 文件、动态安全插件；匿名默认只允许本机（`allow_anonymous true` + 无 listener 配置时），对外暴露必须配 listener + 认证——README 首页就警告不要裸奔。

### 9. libmosquitto（客户端库）

`mosquitto_new / connect / loop_start / publish / subscribe` 四件套；网络线程是 `thread_mosq.c` 的 `mosquitto__thread_main`，本质是 `mosquitto_loop_forever`：`mosquitto_loop()` 返回成功就继续，连接断了按 `reconnect_delay`（默认 1 秒）退避重连。**关键行为**：显式 `mosquitto_disconnect()` 会置 `request_disconnect`，`loop_forever` 见到它就退出，loop 线程结束；之后 `mosquitto_reconnect()` 只做 CONNECT + 读 CONNACK，**不会**把 loop 线程拉起来——必须再调一次 `mosquitto_loop_start()`，否则重连后收不到任何 PUBLISH（见“踩过的坑”第 2 条，实测定位）。

## 自写验证（本地回环，零外网）

`test_mosquitto_verify.c`（C，直调 libmosquitto）+ `run_verify.sh`（起 broker、跑 C 程序、跑 CLI 检查、停 broker）。Broker 配置：`listener 18884 127.0.0.1`，匿名，`persistence false`，`sys_interval 1`；认证测试另起 `18885` 端口配 `password_file`。

**结果：C 程序 52/52 通过，CLI 4/4 通过。**

| 组 | 检查 | 结果 |
| --- | --- | --- |
| 主题匹配（纯函数，16 项） | 精确、`+` 单层、`#` 子树、`a/#` 匹配裸 `a`、`#` 不匹配 `$SYS`、`$SYS/#` 匹配、`+` 不跨层、中间 `#` 非法、空层匹配 | 16/16 |
| 连接与 QoS | 连接、on_connect rc=0、QoS 0/1/2 订阅+发布+送达、PUBACK/PUBCOMP 回调 | 全过 |
| 通配符 | `verify/#` 收到 `verify/a/b/c` | 过 |
| 保留消息 | 已订阅者收到 retain=1；新订阅者订阅后立即收到保留消息且 retain 标志为 1 | 过 |
| 取消订阅 | 取消 `verify/qos0` 与 `verify/#` 后不再收到 | 过 |
| 共享订阅 | 2 个成员、4 条 QoS 1，组内合计恰好收到 4 条（每条只投递给一个成员） | 过 |
| 遗嘱 | 设遗嘱后直接 close(socket)（不发 DISCONNECT），订阅者收到遗嘱 `bye` | 过 |
| 持久会话 | clean_session=false，离线期间 2 条 QoS 1，重连后全部送达 | 过 |
| $SYS | `$SYS/broker/version` 收到，payload 为 `mosquitto version 2.1.4` | 过 |
| 大/空载荷 | 100 KiB QoS 1 完整送达（payloadlen 精确）；空载荷 payloadlen 0 | 过 |
| MQTT v5 | v5 连接 + 发布/订阅往返 | 过 |
| 扇出 | 1 条发布同时到达 3 个订阅者 | 过 |
| CLI | mosquitto_pub/sub QoS 2 往返；CLI 保留消息；匿名被拒；密码用户可发布/订阅 | 4/4 |

## 上游测试

`make test` 全量跑了 7 轮才通关（test1–test7，日志在 `~/tmp-build/mosq-test{,2,3,4,5,6,7}.log`）。最终轮 test7（`umask 0000` 下跑）的结果：

- **CUnit 单元测试：7 个 suite，147,911 个断言，0 失败**（topic 树、订阅、消息存储、持久化 v6、客户端 v6 等）。
- **msg_sequence_test：1826/1826 通过**（协议帧序列对照）。
- **broker Python 测试：282 个文件全部通过**（连接/订阅/发布/QoS/保留/遗嘱/共享订阅/会话过期/桥接/TLS/WebSocket/动态安全插件/持久化重放等，无一失败）。
- **lib Python 测试：全部通过**（libmosquitto 客户端库行为）。
- **client Python 测试：全部通过**（mosquitto_pub/sub/rr 的命令行行为；含 TLS/PSK 变体）。
- **apps 测试：db_dump 通过；mosquitto_ctrl 的 gtest 114 个全部通过**（broker/补全/dynsec 83/帮助/选项）；passwd-args 通过；**passwd-changes 失败 1 个——纯环境原因**（见下）；passwd-stdout 与 signal 因 make 在第一个失败处停住而没跑到。

唯一失败 `test/apps/passwd/passwd-changes.py` 的根因（已定位到源码，不是上游功能 bug）：

1. 该测试自己把 pwfile `os.chown` 成 nobody:nobody（65534），因为 broker 会降权到 nobody 读它；
2. 但 2.1.4 新增的 `libcommon/file_common.c` 密码文件归属检查（`mosquitto_fopen(..., restrict_read=true)`）会在 owner/group ≠ 当前调用者时往 stderr 打两条 Warning（“owner is not root”“group is not root”，目前只是警告、`#if 0` 挡住了拒绝加载）；
3. 测试最后一步 `mosquitto_passwd -D pwfile user2` 期望 stderr 只有 `Warning: User user2 not found in password file.`，多出的两条归属警告导致字符串比对失败。
4. 验证：root 下单独跑复现失败（exit 1）；`sudo -u nobody` 跑则通过（exit 0，不走 chown、没有归属警告）。上游 CI 以非 root 跑测试时不会触发。

中途还遇到两个已解决的问题（都是环境/时序，不是上游 bug）：

- **test6 之前卡在 `14-dynsec-client.py`**：broker 重启后 `getClient user_one` 报 `Client not found`。根因：动态安全插件每次处理控制命令后原子写回 `dynamic-security.json`（`plugins/dynamic-security/control.c:132` → `dynsec__config_save` → `mosquitto_write_file`，先写临时文件再 rename），rename 需要目录写权限；测试以 root 建的 `<port>/` 目录是 755，降权后的 broker（nobody）写不进去，保存静默失败（只记日志），重启后读到的还是初始文件。修复：`umask 0000` 跑全套测试（新建目录 777、文件 666），单测验证通过，test6 顺利越过 14-dynsec。
- **test6 卡在 `test/client/02-subscribe-null.py`**：测试在 `mosquitto_sub` 启动后只睡 0.1 秒就发 QoS 1 非保留消息，共享 CPU 的虚机上订阅端还没连上，消息按协议被丢弃，订阅端 10 秒超时。单独跑 3 次全过，是时序抖动，test7 同一步直接通过。

- 测试组织：`make test` = 先 `test-compile`（mock gmock + broker/client/lib/unit/apps 全部编测试二进制），再 `utest`（CUnit 单元测试），再生成 TLS 测试证书（`test/ssl`），最后串行跑 broker（282 个 Python 文件）→ lib → client → apps。`make ptest` 是并行版（最多 20 路）。
- 构建期已装：libcunit1-dev、libcjson-dev、libedit-dev、libmicrohttpd-dev、libgmock-dev、python3-psutil（见“构建”一节）。
- 环境要点（本机特有）：`$HOME` 是 overlay 挂载（`metacopy=on`），group 权限对 nobody 不生效——broker 降权后读不到 root 建的文件，必须靠 other 位（`o+x` 路径、`a+rX` 仓库、`o+w` 测试目录）或 `umask 0000`；`make test` 必须在 `umask 0000` 下跑，否则动态安全插件写不回配置。

## 踩过的坑（实测定位，都是我的测试写法问题，不是库 bug）

1. **取消订阅后还收到消息**：`verify/qos0` 取消了，但 `verify/#` 通配订阅还在，同一条消息仍能匹配。取消订阅测试必须把两个都取消。这是 MQTT 订阅的正常语义——退订只退指定的 filter。
2. **持久会话重连后收不到离线消息**：`mosquitto_disconnect()` 后 `mosquitto_reconnect()`，2 秒内一条都收不到；换全新 client 对象同 id 重连却立即收到。根因在 libmosquitto：`mosquitto_disconnect` 置 `request_disconnect`，`mosquitto_loop_forever` 见到就返回，loop 线程退出；`mosquitto_reconnect` 只做 CONNECT + 读 CONNACK，不重启 loop 线程，socket 上到了 PUBLISH 也没人读。修复：重连后**再调一次 `mosquitto_loop_start()`**。broker 侧完全正常（v3.1.1 clean_session=false → session_expiry NEVER，会话与离线队列都保留，CLI 的 `-c` 同 id 重连也能收到，实测验证过）。
3. **$SYS 版本号**：`$SYS/broker/version` 的 payload 不是 `2.1.4`，是 `mosquitto version 2.1.4`。
4. **认证 broker 起不来**：`password_file` 报错 `Unable to open pwfile`。根因：broker 默认把权限降到 `nobody`，而 `$HOME` 是 `drwxrws---`，nobody 连目录都进不去，文件本身 644 也没用。修复：认证测试配置里加 `user root`（仅测试用）。教训：先确认 broker 真的起来了再测“拒绝匿名”，否则“连接被拒”会被误读成“匿名被拒”——第一次跑时这个检查就是假阳性，后来加了“等 broker 日志出现 running 再测”的 guard。
5. **100 KiB / 空载荷一度失败**：取消订阅修好后，`verify/big`、`verify/empty` 没有任何订阅者——之前是靠 `verify/#` 兜底才收到。修复：显式订阅这两个主题再测。

## 诚实缺口

- 自写验证只用了明文回环：TLS、WebSocket、桥接、动态安全插件、持久化文件这几条路自写验证没直接跑，但**上游全套测试里都覆盖且通过了**（broker 282 个文件含 TLS/WebSocket/桥接/dynsec/持久化重放测试；client 测试含 TLS/PSK 变体）。`mosquitto_sub --cafile` 这种手工 TLS 姿势没碰。
- 性能没测：没做吞吐/延迟压测（本机是共享 CPU，数字意义不大）。
- ~~上游 `make test` 有 1 个环境原因失败 + 2 个测试没跑到：`passwd-changes`（root 下 pwfile 归属警告，见上节）、`passwd-stdout` 与 signal 测试因 make 在首个失败处停住而未执行；三者功能本身都在别的测试里覆盖过（passwd-args 通过、ctrl gtest 114 通过、broker 侧密码认证全过）。~~ **已补（2026-12-13）**：三项单独以 nobody 用户跑（清代理变量、`TMPDIR` 指到 /home 下、`umask 0000`；临时给 `$HOME` 与 `~/tmp-build` 加 `o+x` 让 nobody 能穿越，跑完已还原 `drwxrws--- root nogroup`）：`passwd-changes.py` **exit 0**、`passwd-stdout.py` **exit 0**、`signal-args.py` **exit 0**，三项全过。旧结论（passwd-changes 是 root 环境问题、非上游 bug）被实测证实，未推翻。附带环境注脚：补跑时 broker 一度起不来，`ldd` 显示缺 `libmicrohttpd.so.12`（系统 apt replay 尚未装回 `libmicrohttpd-dev`，apt 锁被占约 10 分钟），装回后即通过，与 mosquitto 本身无关。
