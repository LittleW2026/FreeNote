# #55 nginx/nginx — C 的 Web 服务器

- 仓库：nginx/nginx，BSD-2-Clause，Star 34,458（队列 2026-12-11 核实）
- 版本：**1.31.12**（mainline，commit `8da8aff` "QUIC: fix packet acknowledgement"，2026-12-10）
- 完成日期：2026-12-11
- 克隆：`github-lab/nginx/`（depth 1）；上游测试仓库另克隆为 `nginx/tests/`（nginx-tests，depth 1）
- 自写验证：`55-nginx/test_nginx_verify.py` + `backend.py` + `nginx-verify.conf`，驱动 `55-nginx/run_verify.sh`

## 一句话收获

nginx 是“一个 master 管信号和配置、若干 worker 各自跑 epoll 事件循环、请求在一条 8 阶段流水线上被一串 handler 链处理”的教科书：没有线程、没有锁（除了 accept 互斥和共享内存区），并发靠“每个 worker 独占一个事件循环 + 非阻塞 I/O + 内存池按请求生死”扛起来；配置不是运行时查表，而是解析时就编译成“阶段 handler 数组 + 位置树 + 变量求值器”，请求进来只做查表和回调。

## 这是什么，为什么重要

nginx 是当今部署最广的 Web 服务器 / 反向代理 / 负载均衡器：静态文件、反向代理、缓存、TLS 终结、HTTP/2、gRPC、流代理、邮件代理，一台机器上常年跑几万并发连接只吃几十 MB 内存。它由 Igor Sysoev 2004 年写出，2011 年成立公司，2019 年被 F5 收购；许可证是 BSD-2-Clause。

对嵌入式方向来说，它和 #15 mongoose、#16 curl、#18 redis、#52 libzmq、#54 mosquitto 在同一条线上：都是“单进程网络服务怎么组织”的教科书。nginx 的独特价值在于：

- 进程模型最干净：master 只管信号、配置、启停 worker，worker 之间不共享连接，只共享监听 socket（SO_REUSEPORT 或 accept 互斥）；
- 请求处理是“阶段 + 过滤器”两条链：8 个阶段（phase）决定“做什么”，header/body 两条过滤器链决定“怎么写出去”，模块只往链上挂 handler；
- 内存池（ngx_pool）按请求生命周期分配、请求结束整池释放，几乎不用 free，从根上躲开了“忘记释放 / 野指针”这一大类 bug；
- 配置解析是编译期工作：`location` 编译成静态树 + 正则表，`map`/`geo` 编译成哈希，变量编译成求值指令，运行时只有查表。

## 工程结构

```
nginx/ （约 242k 行 C，src/）
├── src/core/ 核心：内存池、数组/链表/哈希/红黑树、日志、配置解析、cycle、
│ 连接、文件、正则、JSON、时间、CRC、字符串
│ ├── nginx.c main：读参数 → ngx_init_cycle → master/single 循环
│ ├── ngx_cycle.c cycle：配置解析 → 开监听 socket → init 模块
│ ├── ngx_palloc.c 内存池（ngx_pool_t）：大块链表 + 小块 bump 分配
│ ├── ngx_conf_file.c 配置解析器：指令分发、块嵌套、include、变量
│ ├── ngx_connection.c 连接对象：读/写事件、recv/send 抽象
│ ├── ngx_hash.c 哈希表（精确/通配符两套，location 与 server_name 用）
│ └── ngx_open_file_cache.c 文件缓存（open_file_cache）
├── src/event/ 事件子系统：事件循环、定时器、accept 互斥、连接池
│ ├── ngx_event.c ngx_process_events_and_timers：epoll 等待 → 处理 posted 事件 → 过期定时器
│ ├── ngx_event_accept.c accept：拿连接、建 ngx_connection_t、挂读事件
│ ├── ngx_event_timer.c 红黑树定时器（ngx_event_expire_timers）
│ ├── ngx_event_openssl.c TLS：握手状态机、会话缓存、OCSP stapling
│ └── modules/ngx_epoll_module.c epoll 后端（edge-triggered 可选）
├── src/http/ HTTP 子系统（约 126k 行，占一半）
│ ├── ngx_http.c http 模块初始化：建 phases 数组、server/location 树
│ ├── ngx_http_request.c 请求状态机：读请求行 → 读头 → 跑 phases → 读 body → 发响应
│ ├── ngx_http_core_module.c core 模块：phases 检查器、静态文件、try_files、root/alias
│ ├── ngx_http_upstream.c 上游：连接、重试、缓存、keepalive、健康检查接口
│ ├── ngx_http_upstream_round_robin.c 加权轮询（smooth WRR）
│ ├── ngx_http_parse.c 请求行/请求头解析状态机（逐字节 switch）
│ ├── ngx_http_variables.c 变量：$uri、$args、$remote_addr 等的求值
│ ├── ngx_http_write_filter_module.c 写过滤器：攒 buf、限速、写 socket
│ └── modules/ 52 个 HTTP 模块：proxy、fastcgi、uwsgi、scgi、memcached、
│ grpc、rewrite、gzip、ssl、v2、mirror、limit_conn/req、
│ auth_basic、autoindex、ssi、geo、map、split_clients…
├── src/stream/ 流（TCP/UDP）代理：19 个模块，proxy、ssl、upstream、geo…
├── src/mail/ 邮件代理：POP3/IMAP/SMTP 协议前端 + auth_http 后端认证
├── src/os/unix/ 进程：master/worker 循环、信号、fork、共享内存、文件、时间
│ └── ngx_process_cycle.c master 循环、worker 循环、cache manager 进程
├── auto/ 构建系统：auto/configure（shell 脚本生成 Makefile）
│ + auto/modules、auto/sources、auto/os 等
├── conf/ 默认配置：nginx.conf、mime.types、fastcgi_params…
├── contrib/ vim 高亮、geo2nginx.pl 等
└── docs/ 文档（英文 + 俄文）
```

## 进程模型：master + worker + cache manager

`main()`（`src/core/nginx.c`）的流程：读命令行参数 → `ngx_init_cycle()` 建第一个 cycle（解析配置、开监听 socket、init 各模块）→ 按 `-g daemon` 决定是否 daemonize → 进 `ngx_master_process_cycle()`（或 `ngx_single_process_cycle()`）。

master 循环（`os/unix/ngx_process_cycle.c:74`）只做三件事：等信号、管子进程表、按需 respawn。信号表（`os/unix/ngx_process.c:39`）：

| 信号 | 含义 |
| --- | --- |
| HUP | reload：重新解析配置，建新 cycle，老 worker 优雅退出 |
| QUIT | 优雅停机：worker 处理完手头请求再退出 |
| TERM / INT | 立刻停机 |
| USR1 | reopen 日志文件（配合 logrotate） |
| USR2 | 升级二进制：起新 master（旧 pid 文件改名 .oldbin），新老共存 |
| WINCH | 优雅停止 worker（配合 USR2 升级流程） |

worker 循环（`ngx_worker_process_cycle()`，同文件 :729）就是一个死循环：`ngx_process_events_and_timers()` → 检查退出/退出信号标志。**每个 worker 一个事件循环，连接只属于一个 worker**，worker 之间没有共享连接状态，只有共享内存区（accept 互斥锁、limit_conn/req 计数、upstream zone、SSL session 缓存）需要跨进程同步。

cache manager 是独立进程，只负责 proxy_cache / fastcgi_cache 的过期清理和磁盘配额（`ngx_cache_manager_process_cycle()`）。

平滑升级的精髓：USR2 后新 master 用新二进制读同一份配置、开新监听 socket（SO_REUSEPORT 或继承），老 master 的 worker 继续服务旧连接直到 QUIT，整个过程不断连接。热加载（HUP）同理：新 cycle 建好后老 worker 才退出，新配置立即生效——自写验证里实测了 HUP 后 master pid 不变、页面内容立即换新。

## 事件循环：一次 epoll 等待，四类收尾

`ngx_process_events_and_timers()`（`src/event/ngx_event.c:195`）每轮：

1. 算超时：最近一个定时器的时间（或无穷大）；
2. accept 互斥：如果开了 `accept_mutex`，只有一个 worker 能拿锁 accept（防惊群；拿不到锁的 worker 把超时缩短到 `accept_mutex_delay` 再睡）；
3. `ngx_process_events(cycle, timer, flags)`：调 epoll_wait，回调每个就绪事件的 handler；
4. 处理 posted 的 accept 事件（先处理 accept，保证新连接优先）；
5. 解锁 accept 互斥；
6. 过期定时器（红黑树取最小）；
7. 处理 posted 的普通事件（读/写回调）。

epoll 后端（`event/modules/ngx_epoll_module.c`）默认用水平触发（level-triggered），`epoll` 模式可配 edge-triggered；`ngx_event_accept()` 里 accept 到的连接立即挂上读事件，handler 是 `ngx_http_process_request_line`——**连接一建立，读事件直接指向 HTTP 请求行解析**，中间没有任何“分发线程”。

定时器是红黑树（`ngx_event_timer.c`），key 是毫秒时间戳；时间缓存（`ngx_cached_time`）每轮只更新一次，日志和 header 里的日期都读缓存，不调 `gettimeofday()`——这是高并发下省系统调用的典型手法。

## 内存池：按请求生死分配，不用 free

`ngx_pool_t`（`src/core/ngx_palloc.h`）：一个 pool 是一串内存块（每块默认 16 KiB，可配），小对象 bump 分配（指针前移），大对象单独 malloc 挂链表；`ngx_pfree` 只对大对象有效。**请求结束时整池销毁**，不用逐个 free。连接池、请求池、配置池各有生命周期：配置池随 cycle 生死，请求池随请求生死。

这就是为什么 nginx 几乎看不到内存泄漏类 bug：分配和释放的粒度是“请求”不是“对象”。代价是内存占用按峰值算（一个请求里分配的峰值内存要到请求结束才还），以及长连接上的请求池要定期 reset（`ngx_http_free_request` 后 pool 会 reset 复用）。

## 配置：解析时编译，运行时查表

配置解析（`src/core/ngx_conf_file.c`）是两阶段：先按指令表把文本解析成各模块的 conf 结构体（`ngx_conf_parse`），再由各模块的 `postconfiguration` 把 conf 编译成运行时结构：

- `server` 块：按 listen 地址分组成 `ngx_http_port_t`，每个端口上按 `server_name` 建哈希表（精确名 + 通配符 `*.example.com` + 正则）；
- `location` 块：静态 location 编译成三叉树（`ngx_http_location_tree_node_t`），正则 location 编译成数组按顺序试；
- `map`/`geo`：编译成哈希表；
- `rewrite`：编译成指令序列（PCRE 正则 + 替换模板）；
- 变量：`$var` 编译成求值函数指针 + 索引，运行时 `ngx_http_get_variable` 按索引取。

所以请求进来时，`ngx_http_init_connection()` 先按“地址:端口 + Host”查 server，再在 `NGX_HTTP_FIND_CONFIG_PHASE` 里走 location 树，之后就只剩查表和回调——配置再复杂，运行时也是 O(1) 或 O(log n) 的查表。

## HTTP 请求：一台 8 阶段状态机

连接建立后，读事件 handler 是 `ngx_http_process_request_line()`（`src/http/ngx_http_request.c:1115`）：逐字节跑 `ngx_http_parse_request_line()` 状态机，读完请求行后挂 `ngx_http_process_request_headers()` 读请求头，头读完进 `ngx_http_process_request()` → `ngx_http_handler()`。

`ngx_http_handler()`（`src/http/ngx_http_core_module.c:848`）把请求送进 **8 个阶段**（`NGX_HTTP_POST_READ_PHASE` … `NGX_HTTP_LOG_PHASE`，见 `ngx_http_core_module.h:111`），每个阶段是一串 handler，handler 返回：

- `NGX_OK`：本阶段结束，进下一阶段；
- `NGX_DECLINED`：跳过本 handler，试下一个；
- `NGX_AGAIN`/`NGX_DONE`：挂起（等 body、等上游），稍后由事件回调继续；
- `NGX_ERROR` 或 `NGX_HTTP_*`：直接终结请求（进 finalize，写错误页、记日志）。

| 阶段 | 作用 | 典型 handler |
| --- | --- | --- |
| POST_READ | 读完请求头后第一时间 | realip（改客户端地址） |
| SERVER_REWRITE | server 级 rewrite | rewrite 模块 |
| FIND_CONFIG | 找 location | core（走 location 树） |
| REWRITE | location 级 rewrite | rewrite 模块 |
| PREACCESS | 访问控制前 | limit_conn、limit_req |
| ACCESS | 访问控制 | auth_basic、access（allow/deny） |
| CONTENT | 生成响应 | static、proxy、fastcgi、index、autoindex |
| LOG | 记访问日志 | log 模块 |

CONTENT 阶段是“谁先 DECLINED 谁让位”：static、index、proxy 等 content handler 按注册顺序试，第一个返回非 DECLINED 的接管。`try_files`、`rewrite` 的内部跳转（`ngx_http_internal_redirect`）会把请求重新送回 FIND_CONFIG 阶段——这就是为什么 `try_files /a /b =404` 能“换一个 URI 再走一遍 location 匹配”。

响应走两条过滤器链（`ngx_http_top_header_filter` / `ngx_http_top_body_filter`，`src/http/ngx_http.c:74`）：header 链（header filter、gzip header、chunked、range…）+ body 链（chunked、gzip、range、copy、write…），最末端是 `ngx_http_write_filter`，负责把 chain 里的 buf 攒到 `sendfile`/`writev` 发出去，并做速率限制（`limit_rate`）和“写满了就等可写事件”的流控。

## 反向代理与负载均衡

`ngx_http_upstream.c`（7,406 行，最大单个文件之一）是反向代理的引擎：`proxy_pass` 把请求交给 upstream 后，upstream 负责：选 peer（`peer.get` 回调）、建到后端的连接（可复用 keepalive 连接池）、发请求、读响应头、按 `proxy_buffering` 决定流式转发还是缓冲后转发、失败重试（`proxy_next_upstream`）、记 upstream 响应时间变量（`$upstream_response_time`）。

选 peer 默认是**加权轮询（smooth weighted round robin）**，`ngx_http_upstream_round_robin.c:416` 起：每个 peer 有 `weight` / `effective_weight` / `current_weight`，每轮每个 peer 的 `current_weight += effective_weight`，取最大的发请求，再 `current_weight -= total_weight`。权重相等时严格轮流，权重不等时按比例平滑分布（不会出现“连发 3 个给重节点”的突发）。失败的 peer 按 `max_fails` / `fail_timeout` 暂时摘掉（`effective_weight` 降权），超时后自动恢复。另有 ip_hash、least_conn、least_time、hash、random、sticky（1.31 新）等可选策略。

自写验证里实测了：两个后端各 3 次命中（6 次请求严格轮流）、`X-Real-IP` / `X-Forwarded-For` / `X-Forwarded-Proto` 透传、POST body 原样转发。

## 构建与安装

```sh
./auto/configure --prefix=$HOME/tmp-build/nginx-install \
 --with-http_ssl_module --with-http_v2_module --with-stream \
 --with-http_realip_module --with-http_gzip_static_module \
 --with-http_stub_status_module
make -j4 # 约 44 秒，产物 objs/nginx（6.4 MB）
```

- `auto/configure` 是 shell 脚本，探测编译器、库、系统调用，生成 `objs/Makefile` 和 `objs/ngx_auto_config.h`；没有 autotools/CMake 依赖。
- 必需：PCRE2（`--with-pcre-jit` 可选）、zlib、OpenSSL（`--with-http_ssl_module` 时）。本机构建用系统 pcre2、OpenSSL 3.0.13、zlib。
- 编译进 85 个模块：52 个 HTTP、19 个 stream、mail、事件（epoll）、OpenSSL 等。`objs/nginx -V` 可看完整 configure 参数。
- 注意：上游仓库主目录没有 `tests/`；测试套件在独立仓库 nginx-tests，须另克隆进 `nginx/tests/` 再用 `prove` 跑（见下）。

## 自写验证（本地回环，零外网）

驱动：`55-nginx/run_verify.sh`（起 2 个 Python 后端 + nginx → 跑 `test_nginx_verify.py` → HUP 热加载检查 → 停机）。nginx 跑在 127.0.0.1:18080，后端在 18081/18082。

**结果：30/30 全过，另 HUP 热加载与 worker 数检查全过。**

覆盖：静态文件/index、HEAD、404 + 自定义错误页、Range 206、gzip 往返、If-Modified-Since 304、rewrite 301、try_files 兜底、正则 location、auth_basic 401/200、autoindex、proxy 轮询（6 次请求两个后端各 3 次）、X-Real-IP/X-Forwarded-For/X-Forwarded-Proto 透传、POST body 透传、stub_status、10 MiB 文件 md5 一致、keep-alive 同连接两次请求、access log 落盘。

两个实测踩坑（都是环境/我这边的问题，nginx 行为正确）：

- 以 root 跑时，nginx 要把 `client_body_temp` 等临时目录 chown 给 nobody（65534），在 overlay 挂载的 `/home` 上报 `Operation not permitted`；验证配置里改成 `user root;` 绕过。
- `ps -o comm=` 只显示 `nginx`（setproctitle 的 worker 标题在 args 里），worker 计数须用 `ps -o args=`。

## 上游测试

上游测试套件在独立仓库 nginx-tests，须另克隆进源码树（`nginx/tests/`），再用 `prove` 跑；仓库自带的 `make test` 目标不存在，队列里写的 `./configure && make && make test` 在 nginx 这里实际是 `./auto/configure && make && prove tests/`。

```sh
git clone --depth 1 https://github.com/nginx/nginx-tests.git tests
TEST_NGINX_BINARY=$PWD/../objs/nginx \
TEST_NGINX_GLOBALS="user root;" \
prove <62 个精选测试文件>
```

**结果：62 个文件、1,462 个断言，全部通过（58 个文件 ok，4 个跳过），104 秒。**

精选范围覆盖：access、access_log、auth_basic、autoindex、body、charset、error_page、gzip、headers、http_host、http_location、index、keepalive、limit_conn/req、map、not_modified、proxy（+ cache/cookie/redirect/ssl/next_upstream/buffering）、range、realip、referer、rewrite、ssi、try_files、variables、http2（h2/h2_headers/h2_keepalive）、ssl、grpc、upstream（hash/ip_hash/keepalive/least_conn/random）、stream（proxy/limit_conn）、mirror、split_clients、userid。

4 个跳过全是“模块没编译进”：addition.t、addition_buffered.t、sub_filter.t（需 `--with-http_addition_module` / `--with-http_sub_module`）、dav.t（需 `--with-http_dav_module`）。

两个实测踩坑（都是沙箱环境问题，nginx 行为正确）：

1. **不要用 `prove -j` 并行跑**：很多测试文件把 `listen 127.0.0.1:8080` 写死，两个并发文件抢同一个端口，后启动的 nginx 拿不到端口、请求落到另一个测试的 nginx 上，冒出成片 403。串行跑就全过。
2. **worker 读不到测试目录**：测试框架用 File::Temp 建临时目录，权限强制 0700、属主 root；沙箱以 root 启动 nginx，worker 会 setuid 到 nobody，`open()` 直接 EACCES，静态文件全 403。`umask 0022` 没用（File::Temp 不看 umask）。修法是 `TEST_NGINX_GLOBALS="user root;"` 让 worker 保持 root——这是测试脚手架的环境变量，不是改代码。修完 access.t 从 10/14 失败变全过。

前置依赖：SSL 测试要 Perl 的 IO::Socket::SSL + Net::SSLeay，本机没有，`apt-get install -y libio-socket-ssl-perl libnet-ssleay-perl` 装好。

## 补跑（2026-12-13，缺口优先批）

在原 configure 参数上加 `--with-http_addition_module --with-http_sub_module
--with-http_dav_module --with-mail --with-mail_ssl_module` 重建（`make -j2`，
二进制 6.7 MB，模块数 85 → 95），串行 prove、清代理变量、
`TEST_NGINX_GLOBALS="user root;"`，结果：

- 原先跳过的 4 个文件全过：addition.t、addition_buffered.t、sub_filter.t、
 dav.t，共 **4 文件 / 142 断言 PASS**。
- 顺带扩跑 sub/dav 变体与 mail 冒烟：sub_filter_buffering/merge/multi/multi2、
 dav_chunked、dav_utf8、mail_pop3、mail_imap、mail_smtp、mail_capability
 该批共 12 文件 / 211 断言 PASS（10 过、2 跳）（sub_filter_slice 因没编 slice 模块跳过、
 sub_filter_ssi 因没编 xslt 跳过；sub_filter_perl 因没编 perl 跳过）。
- mail 再扩一档：mail_auth_wait、mail_error_log、mail_max_errors、
 mail_proxy_protocol、mail_proxy_smtp_auth、mail_smtp_greeting_delay、
 mail_smtp_xclient、worker_shutdown_timeout_mail 该批共 10 文件 / 97 断言 PASS（8 过、2 跳）
 （mail_imap_ssl、mail_ssl、mail_resolver、mail_ssl_conf_command、
 mail_ssl_session_reuse 因测试框架报 no socket_ssl* 跳过，未验证 mail TLS）。

更正旧结论：原文「编译进 85 个模块：……mail」不准——原 configure 没有
`--with-mail`，mail 当时根本没编进去，85 是总数对、构成写错了；
本次加 mail 后才是真编进（95 个）。

## 诚实缺口

- 全量 514 个测试文件没跑，只跑了 62 个精选文件 + 本次补跑的
 addition/sub/dav/mail 相关文件（全量在沙箱 1.5 核上按实测速率约需 90 分钟，未等完）。
- ~~addition/sub/dav 三个模块没编译~~（2026-12-13 已补，见上）；
 HTTP/3（QUIC）没编（要 BoringSSL/QuicTLS，未尝试）；
 ~~mail 代理模块没测~~（2026-12-13 已测 pop3/imap/smtp 冒烟，mail TLS 仍跳过未测）。
- 性能基准没跑（本机无 wrk/ab 压测对照）；只在回环上测，没做真实多机负载。
- 内部只精读了主干链路（main/cycle/事件循环/请求状态机/8 阶段/upstream/内存池/配置解析），`ngx_http_parse.c` 的逐字节状态机、`ngx_event_openssl.c`（约 7k 行）的 TLS 细节、`ngx_http_proxy_module.c`（约 5.5k 行）的缓存实现只扫过结构。

## 补跑清单

（本项目未被拦，无补跑清单）
