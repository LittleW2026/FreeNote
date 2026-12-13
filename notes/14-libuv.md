# #14 libuv/libuv —— 已完成（2026-12-11 补跑通过）

- 仓库：https://github.com/libuv/libuv
- 版本：**1.53.0**（ChangeLog 2026-09-24），commit `770cd04`；实测报告版本串为 `1.53.1-dev`
- 许可证：**MIT**｜语言：C｜Star：**27,373**（队列 2026-12-11 API 核实）
- 克隆：`github-lab/libuv/`（`--depth 1`）
- 状态：**补跑完成，已满足计入标准**（2026-12-11，按新定的批量重跑规矩；台账由父代理统一改）。自写验证 53/53 全过，上游测试 523/555 通过、32 个失败全部是环境原因（见“补跑结果”）。当初被拦时没跑成，这次重跑没弹审批卡、也没被拦。
- 自写验证程序：`test_libuv_verify.c` + `Makefile`（`make run`，构建目录用 `LIBUV_BUILD=$HOME/tmp-build/libuv-build` 覆盖，/tmp 只有 512 MB）。

## 一句话

libuv 是 Node.js 底下的跨平台异步 I/O 库：**一个单线程事件循环 + 一个线程池**，
前者管所有非阻塞 I/O（epoll/kqueue/IOCP/event ports），后者扛阻塞操作（文件 I/O、
DNS、用户 `uv_queue_work`）。理解它就是理解异步编程的底层一课。

## 补跑结果（2026-12-11，全部实测）

### 自写验证：53/53 全过

`make run LIBUV_BUILD=$HOME/tmp-build/libuv-build`：cmake 构建静态库
`libuv.a`（Debug）一次成功；`test_libuv_verify` 输出 `libuv 1.53.1-dev`，
`PASS 53, FAIL 0`。覆盖：版本/loop 生命周期、定时器顺序与 repeat、TCP 回环
回显、线程池 4 个 work、async 跨线程合并唤醒、fs 异步读写 + 同步 stat、
ref/unref 与 loop 生死、DNS 解析 localhost。

补跑中修掉的 4 处自写测试错误（全是测试本身的错，库的行为是对的）：

1. 编译缺 `_GNU_SOURCE`：`pthread_rwlock_t` 需 feature 宏才可见。
2. 编译缺 `#include <netdb.h>`：`struct addrinfo` 未定义。
3. fs 测试用 `O_WRONLY` 打开文件后又去读：写-only fd 上 read 返回 EBADF，
 改 `O_RDWR` 后通过。
4. DNS 测试没加 hints：`getaddrinfo("localhost")` 可能先返回 `::1`，再按
 `sockaddr_in` 解读就是错的；hints 限定 `AF_INET` 后通过。

### 上游测试：523/555 通过，32 个失败全部是环境原因

上游套件默认拒绝以 root 运行（`ctest` 直接报
`The libuv test suite cannot be run as root`，和 #13 sqlite 那个 root 权限
导致的环境问题同类），只好以 `nobody`（uid 65534）跑。又撞上两道环境墙：

- `/home` 目录对 nobody 不可进（权限位明明够，疑似 FUSE 挂载只放行挂载用户），
 动态链接的 `uv_run_tests` 在 nobody 下连 `libuv.so.1` 都解析不到；改用
 静态链接的 `uv_run_tests_a`（只动态链接 libc）。
- 测试用例用 `test/fixtures/...` 相对路径找 fixture，须从含该目录的 cwd
 启动；把 `uv_run_tests_a` + `test/fixtures` 拷到 `/tmp/libuv-run/`
 （`test/` 子目录结构照原样），以 nobody 从该目录运行。

结果：**523 通过，32 失败，0 个库缺陷**。失败分类（逐条核对过日志与源码）：

| 类别 | 数量 | 用例 | 原因 |
|---|---|---|---|
| UDP 全家 | 25 | `udp_*` 24 个 + `watcher_cross_stop`、`getsockname_udp` | 沙箱禁 UDP：`sendto` 报 EPERM，收发回调直接拿 error；`watcher_cross_stop` 等首个 recv 等不到，直接超时。#15 mongoose 补跑时已独立复现过 Python UDP `sendto` EPERM |
| fs_copyfile | 2 | `fs_copyfile`、`fs_copyfile_iouring` | 用例断言拷贝后文件 uid/gid 与源文件（root 所有的 fixture）相同；以 nobody 跑时拷贝归 nobody 所有，必然失败。想让它过只能以 root 跑，但套件又禁 root——沙箱里的死结，与库无关 |
| DNS | 2 | `getaddrinfo_fail`、`getaddrinfo_fail_sync` | 用例故意解析一个坏主机名、期望失败；沙箱 DNS 出口代理把坏名也解析成功了（#35 aiohttp 遇到过同类代理行为），期望的失败没发生 |
| TCP | 2 | `tcp_close_while_connecting`、`tcp_connect_timeout` | 用例连不可达 IP、期望取消/超时；沙箱出口代理把连接“接通”了（`tcp_connect_timeout` 的 status 是 0 而不是 `UV_ECANCELED`），行为与裸网不同 |
| 队列 | 1 | `queue_foreach_delete` | 用例对 cwd（`.`）调 `uv_fs_utime`；第一次跑时 cwd 是 root 所有的目录，nobody 没有属主权，`utime` 报 EPERM；换到 nobody 自己建的目录单独重跑后**通过**，已验证 |

### 构建与运行环境记录

- cmake 构建在 `$HOME/tmp-build/libuv-build`，`uv_run_tests` / `uv_run_tests_a` /
 `uv_run_benchmarks_a` 一次建成；benchmark 没跑。
- `ctest` 的两个用例（`uv_test`、`uv_test_a`）因 root 拒绝而 0 通过——不是库的问题，
 是 ctest 入口本身禁 root；实际用例是直接跑 `uv_run_tests_a` 跑完的。

## 1. 两种抽象：句柄（handle）与请求（request）

`docs/src/design.rst` 开篇就点明：libuv 只给用户两种抽象，配合事件循环使用。

- **句柄**：长寿命、归属某个 loop，如 `uv_tcp_t`、`uv_timer_t`、`uv_async_t`。
 `uv.h` 里用 X 宏枚举全部类型（`UV_HANDLE_TYPE_MAP`：ASYNC/CHECK/FS_EVENT/
 FS_POLL/HANDLE/IDLE/NAMED_PIPE/POLL/PREPARE/PROCESS/STREAM/TCP/TIMER/TTY/
 UDP/SIGNAL），`uv_handle_size()`/`uv_handle_type_name()` 都由同一张表生成，
 加类型不用改三处。
- **请求**：一次性，如 `uv_write_t`、`uv_fs_t`、`uv_work_t`（`UV_REQ_TYPE_MAP`：
 REQ/CONNECT/WRITE/SHUTDOWN/UDP_SEND/FS/WORK/GETADDRINFO/GETNAMEINFO/RANDOM）。
- 实现手法是 C 式“继承”：`UV_HANDLE_FIELDS` 宏嵌在每个结构体头部，
 子类即父类内存布局的前缀，`container_of`/`uv__queue_data`（`offsetof` 换算）
 在基类指针与子类之间来回转。`uv_stream_t` 就是 `UV_HANDLE_FIELDS` +
 `UV_STREAM_FIELDS`，`uv_tcp_t` 再叠加 `UV_TCP_PRIVATE_FIELDS`。

## 2. 事件循环长什么样：`uv_run` 的一圈

`src/unix/core.c` 的 `uv_run()`（`UV_RUN_DEFAULT`）：

```
先跑一次到期定时器（保持向后兼容）→ while (loop 活着 && 没人 stop):
 uv__run_pending() # 上一轮推迟的 I/O 回调
 uv__run_idle() # idle 句柄（每轮都跑）
 uv__run_prepare() # prepare 句柄（阻塞 I/O 之前）
 timeout = uv__backend_timeout() # 见下
 uv__io_poll(loop, timeout) # epoll_pwait，阻塞等 I/O
 最多 8 次 uv__run_pending() # 注释明说：防循环饿死
 uv__run_check() # check 句柄（阻塞 I/O 之后，prepare 的对偶）
 uv__run_closing_handles() # 两阶段关闭的收尾
 uv__update_time() + uv__run_timers()
```

- **活着的定义**（`uv__loop_alive`）：有 active 且 ref 的句柄，或 active 请求，
 或 pending 队列非空，或有正在关闭的句柄。四个条件任一成立 loop 就不退出。
- **超时怎么算**（`uv__backend_timeout`）：stop 中 / 无事可做 / 有 idle 句柄 /
 有待关闭句柄 → 0（不阻塞）；否则取最近一个定时器的到期时间，没定时器就 -1
 （无限阻塞）。`UV_RUN_ONCE` 只跑一圈，`UV_RUN_NOWAIT` 超时恒为 0。
- **时间只在固定点更新**：`uv__update_time` 在 poll 前后各调一次，循环中间
 `loop->time` 是缓存值——定时器比较用的都是这个缓存时间，这是“事件循环的
 now 是概念时间”而不是 wall clock。

## 3. loop 结构体：计数器就是生命周期

`uv_loop_s`（`include/uv.h:1986`）的核心字段：

- `active_handles`：ref 着的 active 句柄数；`active_reqs.count`：在途请求数。
 这两个计数器就是 `uv__loop_alive` 的依据。
- `handle_queue`：所有句柄的链表；`pending_queue`：推迟的 I/O 回调；
 `watcher_queue`：待向 epoll 重新注册的 watcher；`idle_handles` /
 `prepare_handles` / `check_handles` / `async_handles`：四类 loop watcher 队列；
 `timer_heap`：定时器最小堆（见 §5）；`closing_handles`：待收尾关闭的句柄链表；
 `wq` + `wq_mutex` + `wq_async`：线程池完成队列及其唤醒句柄。
- `uv_loop_init`（`src/unix/loop.c`）的顺序值得背：先 `memset` 整个 loop（只保留
 用户 `data`），再 `calloc` 一份 `internal_fields`（放 metrics、io_uring 控制块
 等），初始化堆和各队列，`uv__platform_loop_init`（Linux 上 `epoll_create1`
 + `uv__iou_init` 控制环），最后 `uv_async_init(&loop->wq_async, uv__work_done)`
 并立刻 `uv__handle_unref` + 打 `UV_HANDLE_INTERNAL`——**线程池的完成通知本身
 是个不占 loop 引用计数的 async 句柄**，否则 loop 永远退不出。
- `uv_loop_fork`：fork 后子进程里 epoll fd、eventfd、信号管道都要重建，
 所有 watcher 强制重新注册（`w->events = 0` 再挂回 `watcher_queue`）。

## 4. 句柄的生死：宏、ref 计数、两阶段关闭

句柄生命周期全是 `src/uv-common.h` 里的宏，没有函数调用开销：

- `uv__handle_init`：填 loop/type，flags 置 `UV_HANDLE_REF`，挂进
 `loop->handle_queue`。
- `uv__handle_start/stop`：置/清 `UV_HANDLE_ACTIVE`；只有同时带 `UV_HANDLE_REF`
 才增减 `loop->active_handles`。**ref 与 active 是两个独立位**：`uv_ref` /
 `uv_unref` 只改 REF 位，不改 ACTIVE 位——一个 unref 的 timer 照样触发回调，
 只是不再阻止 loop 退出。这是 Node 里“不让定时器拖住进程退出”的机制。
- `uv_close` 不立即释放：句柄先挂进 `loop->closing_handles`，下一轮
 `uv__run_closing_handles` 才调 `uv__finish_close`：`uv__handle_unref`、
 从 `handle_queue` 摘掉、调 `close_cb`。**关闭回调在 loop 线程、下一轮才发生**，
 所以 close 之后句柄内存还不能马上 free——回调里 free 才安全。
- `uv__io_t`（`include/uv/unix.h`）是 I/O 句柄的另一半：`fd`、`pevents`
 （想监听的掩码）、`events`（已向内核注册的掩码）、`pending_queue`、
 `watcher_queue`。`pevents` 与 `events` 分离是关键优化：`uv__io_start/stop`
 只改 `pevents` 并把 watcher 挂进 `watcher_queue`；真正调 `epoll_ctl` 是下轮
 `uv__io_poll` 开头批量做的，**掩码没变就直接短路，连系统调用都不发**。
 `watchers` 数组按 fd 索引，`maybe_resize` 用 `next_power_of_two(len+2)-2`
 扩容，数组末尾两个槽留给“假 watcher”链表和计数（`uv__platform_invalidate_fd`
 用的失效标记）。

## 5. 定时器：指针式二叉最小堆

`src/timer.c` + `src/heap-inl.h`：

- 定时器存在**二叉最小堆**里，堆节点是 `struct heap_node {left, right, parent}`，
 用指针不用数组。插入时按 `nelts+1` 的二进制算出“从根到最底层最左空位”的路径，
 逐层下钻再向上冒泡；删除时把最底层最左节点提到被删位置，先下沉再上浮。
 堆实现里特意留了损坏检测（注释：以少量性能换堆损坏检测，`-DNDEBUG` 可关）。
- 比较函数 `timer_less_than`：先比 `timeout`，同值比 `start_id`（每次
 `uv_timer_start` 从 `loop->timer_counter` 递增分配）——**同时间到期的定时器
 按 start 先后顺序触发**，行为确定。
- `uv_timer_start`：`clamped_timeout = loop->time + timeout`，溢出则钳到
 `(uint64_t)-1`；先 `uv_timer_stop` 再入堆（重 start 是先停后起）。
- `uv__run_timers` 的两段式很讲究：先把所有到期定时器从堆里摘出来放进临时
 `ready_queue`，再逐个 `uv_timer_again`（repeat 的重排）+ 调回调。**回调里
 stop/重 start 定时器不会干扰正在遍历的堆**，因为堆遍历已经结束了。
- `uv__next_timeout`：堆顶就是最近到期时间，`diff` 钳到 `INT_MAX`；堆空返回 -1
 （无限阻塞）。这就是 `uv__backend_timeout` 的输入。

## 6. Linux 后端：epoll + io_uring 两条线

`src/unix/linux.c` 的 `uv__io_poll`：

- 每轮先把 `watcher_queue` 里的 watcher 批量 `epoll_ctl`（ADD/MOD），
 `async_io_watcher`（eventfd）用**边沿触发**（`EPOLLET`），注释说明这样可以
 省掉每次唤醒都读一次 eventfd 的系统调用。
- 再 `epoll_pwait(epollfd, events[1024], timeout, sigmask)`；`nfds==0` 或 `-1`
 （EINTR）时重新算剩余超时再 poll——内核时钟和 loop 缓存时间可能有微小偏差。
- 事件分发是 `uv__io_cb` 的 switch：`UV__STREAM_IO` / `UV__UDP_IO` /
 `UV__ASYNC_IO` / `UV__SERVER_IO` / `UV__POLL_IO` / `UV__FS_EVENT` 等，
 每个 watcher 记住自己的回调类型。事件掩码先 `pevents | POLLERR | POLLHUP`
 过滤——**回调里 stop 掉的 watcher 不会再收到本轮已到来的事件**。
- io_uring 是第二条线（`src/unix/linux.c` 里的 `uv__iou`）：loop 初始化时
 `uv__iou_init(ctl, 256, 0)` 建一个控制环，`epoll_ctl` 的 ADD/MOD/DEL 可以
 先排进 io_uring 提交队列再批量提交（`uv__epoll_ctl_prep` /
 `uv__epoll_ctl_flush`）；文件系统操作（见 §8）也可以走 io_uring 而不是线程池。
 `loop->flags` 的 `UV_LOOP_ENABLE_IO_URING_SQPOLL`（`uv_loop_configure` 可开）
 让内核线程代为提交。**io_uring 在这里是加速器不是替代品**：epoll 仍是主事件源，
 io_uring 的完成事件也通过一个 ringfd 挂进同一个 epoll。

## 7. 流（stream）：写队列 + 完成队列分离

`src/unix/stream.c`，TCP/pipe/TTY 的公共父类：

- `uv_write` 只是把请求挂进 `stream->write_queue`（`write_queue_size` 累加），
 真正写在 `uv__write` 里：每次最多连写 **32 个请求**（注释：防“读得比写得快”
 的消费者把循环饿死），`uv__try_write`（`writev`）先试一把；写不完（EAGAIN）
 就 `uv__io_start(POLLOUT)` 等可写再续；部分写完要更新 `write_index`、
 `send_handle` 只发一次（`uv_write2` 传 fd 的情况）。
- 写完的请求不直接回调：先挪进 `write_completed_queue`，再由
 `uv__write_callbacks` 批量处理——**先 free 掉请求数据、再调用户回调**
 （源码注释原话），出错时 `bufs` 非空是唯一能告诉用户“写了多少字节”的途径
 （`uv_write_nwritten` 只在回调里有效）。
- 读：`uv_read_start(alloc_cb, read_cb)`，`alloc_cb` 由用户提供缓冲区
 （libuv 不替用户分配读缓冲）；EOF 时调 `uv__stream_eof`：停 POLLIN、
 `uv__handle_stop`、回调 `read_cb(stream, UV_EOF, buf)`。
- 监听：`uv__server_io` 里 `uv__accept` 拿到 fd 后先不急着交给用户，
 而是存在 `stream->accepted_fd`，调 `connection_cb`；用户在回调里调
 `uv_accept` 才把 fd 过户到新句柄；**用户没接之前，`uv__io_stop(POLLIN)`，
 不再 accept**——背压是天然的。`EMFILE`/`ENFILE` 时走 `uv__emfile_trick`：
 预留一个空闲 fd，关掉它腾出名额再 accept，负载过高时主动 shed load
 而不是直接报错。
- `uv_tcp_connect` 是异步的：`uv__stream_connect` 发起非阻塞 connect，
 完成靠 POLLOUT 通知；`uv_tcp_bind` 支持 `UV_TCP_REUSEPORT`
 （Linux 3.9+ 等，多进程分流 accept）。

## 8. 文件系统与线程池：POST 宏 + 快慢两队

`src/unix/fs.c` 的 `POST` 宏是所有 `uv_fs_*` 的统一出口：

- `cb == NULL`（同步调用）：直接在调用线程跑 `uv__fs_work`，返回 `req->result`。
- `cb != NULL`（异步调用）：`uv__req_register` + `uv__work_submit(...,
 UV__WORK_FAST_IO, uv__fs_work, uv__fs_done)`，结果回 loop 线程调 `cb`。
- **Linux 上先试 io_uring**：每个 `uv_fs_*` 的实现里先调对应的
 `uv__iou_fs_open/read_or_write/statx/fsync/...`，提交成功就走 io_uring
 完成路径；不支持/失败才落到线程池。`uv__fs_work` 是按 `req->fs_type`
 分发的大 switch，错误码统一由它写回 `req->result`。
- 线程池（`src/threadpool.c`）：
 - 默认 **4 个**工作线程（`default_threads[4]`），`UV_THREADPOOL_SIZE`
 环境变量可调，上限 1024，栈 8MB；`uv_once` 保证只初始化一次，
 fork 后 `pthread_atfork` 的 `reset_once` 把池状态清零（子进程里旧线程不存在）。
 - 两条队：普通队 `wq` + 慢 I/O 队 `slow_io_pending_wq`，中间夹一个
 `run_slow_work_message` 哨兵。慢 I/O（DNS、部分 fs）同时跑的上限是
 `(nthreads+1)/2`——**慢活不能把池占满，CPU 活永远有线程可用**。
 - 完成路径：worker 做完把请求挂进 `loop->wq`，再 `uv_async_send(&loop->wq_async)`
 唤醒 loop；loop 线程里的 `uv__work_done`（就是 §3 那个 wq_async 的回调）
 逐个调 `w->done(w, err)`。**用户回调永远在 loop 线程跑**，这是 libuv
 线程模型的核心承诺。
 - 取消（`uv_cancel`）：只有“还在队列里没开始跑”的请求能取消（`w->work != NULL`
 且队列非空），已开始跑的返回 `UV_EBUSY`；取消成功的请求把 `work` 换成
 `uv__cancelled`（一个 `abort()` 占位——走到它说明状态机错了），
 再经正常完成路径以 `UV_ECANCELED` 回调。`uv_cancel` 的注释还提醒：
 “worker 绝不能同时持有全局 mutex 和 loop-local mutex，否则和 cancel 死锁”。
- `uv_queue_work` 就是这套机制的用户版：`work_cb` 在池线程跑，
 `after_work_cb` 在 loop 线程跑；`uv_getaddrinfo`/`uv_getnameinfo`/
 `uv_random` 也是同样的 `uv__work` 包装。

## 9. 跨线程唤醒：uv_async_send 的无锁协议

`src/uv-common.c` 的 `uv_async_send` 是 libuv 里唯一被文档承诺线程安全的
唤醒原语，协议值得逐行读：

- `handle->pending` 一个 int 拆两用：**bit 0 是 pending 标志，bit 1+ 是
 busy 计数（每次在途 send 占 2）**。`uv__pending_cas`（seq_cst 的 CAS，
 C11 `stdatomic` 或 MSVC `InterlockedCompareExchange`）原子地
 `current + 3`（置 pending 位 + busy 计数加 1）；如果 pending 位已置，
 直接返回 0——**多次 send 合并成一次唤醒**。
- 置位成功后 `uv__async_notify`（Linux 上写 eventfd）唤醒 loop，
 再把 busy 计数减回去（release 语义的 `fetch_add(-2)`）。
- 回调侧用 seq_cst 的 `fetch_and` 清 pending 位，与 send 侧的 CAS 配对，
 保证 **send 之前的所有内存访问对回调可见**（注释原话：sequentially
 consistent）。`uv__async_spin` 则是关闭路径的等待：先 `fetch_or` 置位
 阻止新通知，再自旋 997 次（注释：997 是质数，“希望能抑制 sympathetic
 resonance”）等 busy 计数归零，不行就 `sched_yield`。
- 这套协议就是 #8 spdlog 异步日志“入队 + 唤醒消费者”的同款思想，
 只是这里用 eventfd + 原子位域实现，spdlog 用条件变量 + 队列。

## 10. 其他值得记的点

- **错误码**：全部是负的 `UV_E*`（`uv_errno_t`），与系统 errno 反号，
 `uv_strerror`/`uv_err_name` 靠 `UV_ERRNO_MAP` X 宏生成；`UV_EOF` 是
 libuv 自己的哨兵值，不是 errno。
- **分配器可换**：`uv_replace_allocator` 能替换 malloc/realloc/calloc/free，
 但 `uv__malloc` 失败时很多路径直接 `abort()`——libuv 假设 OOM 是致命的，
 不做优雅降级。
- **metrics**：`uv_loop_configure(UV_METRICS_IDLE_TIME)` 后 loop 统计
 `loop_count`、`events`、`events_waiting`、provider idle time；
 `uv__io_poll_prepare/check` 在 poll 前后打点。
- **子进程**：`uv_spawn`（`src/unix/process.c`，1300 行）用 `fork` + `exec`，
 stdio 重定向靠 pipe/socketpair，`UV_PROCESS_DETACHED` 等 flag；
 `uv__process_init` 在 loop 初始化时就装好 SIGCHLD 的收割逻辑
 （`UV_LOOP_REAP_CHILDREN` 会让 `uv__backend_timeout` 返回 0，
 即 loop 不敢在 poll 里睡死，等着收尸）。
- **信号**：`uv_signal_start` 用“自管道”（signal pipe）把信号转成 loop
 事件——信号处理函数里只写一个字节进管道，真正的回调在 loop 线程跑。
- **fs_event / fs_poll**：inotify（Linux）或轮询；`uv_fs_poll` 是“stat
 轮询 + 变化才回调”的廉价版。
- **测试套件（已跑，见“补跑结果”）**：`test/` 下 186 个 `test-*.c`，`test-list.h` 里
 493 个 `TEST_DECLARE`；测试二进制叫 `uv_run_tests`（CMake 目标，
 `LIBUV_BUILD_TESTS` 默认跟 `BUILD_TESTING` 走），`ctest` 里就一个
 `uv_test` 用例；另有 `uv_run_benchmarks_a`（`test/benchmark-*.c`，
 如 `benchmark-million-timers`、`benchmark-ping-pongs`）。
 构建命令（已执行）：
 `cmake -S ../libuv -B $HOME/tmp-build/libuv-build && cmake --build $HOME/tmp-build/libuv-build`。
 实测跑出的用例是 555 个（`uv_run_tests_a` 输出计数），523 通过、32 失败全是环境原因。
- **平台后端一览**：Linux 用 epoll，macOS/BSD 用 kqueue，SunOS 用 event ports，
 Windows 用 IOCP；`src/unix/` 与 `src/win/` 两套实现，共用 `src/uv-common.c`、
 `src/threadpool.c`、`src/timer.c`、`src/fs.c` 等跨平台部分。
 本次只读了 unix 后端；win 与 FreeRTOS（`src/rtos/freertos.c`）只确认了存在。

## 11. 对 目标 F103 仓库的价值

libuv 本身（线程、堆分配、epoll）上不了 F103，但**模式全能偷**：

- **事件循环分阶段**（timers → pending → idle → prepare → poll → check →
 closing）就是超级循环 + 中断的正规化版本：主循环也可以按
 “到期任务 → 待处理回调 → 睡眠等中断 → 收尾”分阶段，而不是一团 `while(1)`。
- **写队列 + 完成队列分离 + 32 次上限**：UART DMA 发送队列可以直接抄——
 发完的请求先放完成队列、回调里再 free，单次循环写超过 N 次就让出，
 防止发送饿死接收。#4 lwrb 的环形缓冲正好当这个写队列的底。
- **async 唤醒协议**：中断里只置一个标志位（bit 0）+ 写 eventfd，
 主循环收到再处理；多次中断合并成一次唤醒——F103 上 EXTI 回调置标志、
 主循环清标志，是同一套东西，只是这里用原子 CAS 保证了内存可见性。
- **快慢工作分离**：线程池里慢 I/O 最多占一半线程，类比到单片机就是
 “DMA 搬运与 CPU 计算分开排队”，别让一次大块 Flash 擦写堵住所有任务。
- **intrusive 双向链表**（`uv__queue`）：零分配、O(1) 插删，`queue.h`
 只有约 100 行，#4 lwrb 的队列也是这个路数，值得直接借鉴。
- **ref 计数决定 loop 生死**：句柄“是否阻止退出”与“是否活跃”是两个位，
 这对 F103 的低功耗模式有直接启发——外设“开着但不阻止休眠”就该是
 unref 状态，而不是靠全局标志位硬撑。

## 12. 诚实缺口

- 上游 32 个失败已逐条核对为环境原因，但没在裸网 / 非 root / 非沙箱条件下复核过；
 `fs_copyfile` 那类“只能以 root 跑才过、套件又禁 root”的用例，在本机无法证真。
- `src/unix/linux.c` 的 io_uring 部分（`uv__iou_*`，约 1000+ 行）只读了
 `uv__io_poll` 里的调用点，没逐行读完提交/完成环的实现。
- `src/unix/process.c`（spawn）、`src/unix/signal.c`、`src/unix/fs.c` 的
 `uv__fs_work` 分发、`src/unix/udp.c`（1549 行）、`src/unix/stream.c` 的
 读路径只读了结构与关键函数，没逐行读完。
- Windows 后端（`src/win/`，IOCP）与 FreeRTOS 后端只确认了存在，没读。
- `uv__emfile_trick` 的具体实现、`uv_metrics` 的统计细节没细读。
- benchmark（`uv_run_benchmarks_a` 已建成）没跑。
