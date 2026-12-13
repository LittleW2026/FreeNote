# #46 tokio-rs/tokio —— Rust 异步运行时

- 仓库：`tokio-rs/tokio`，MIT，Star **34,010**（队列核实值）
- 版本：**1.54.1**，克隆 commit `b1ad429`（`tokio: un-qualify size & align getters (#8888)`），`--depth 1`
- 完成日期：2026-12-11
- 工具链：Rust **1.100.1**（rustup，`~/.cargo`，#41 时装的）
- 克隆：`github-lab/tokio/`
- 自写验证：`46-tokio/src/main.rs` + `46-tokio/Cargo.toml`（path 依赖本地 tokio，features `full` + `test-util`）

## 一句话收获

tokio 不是“Rust 版 asyncio”，而是 Rust 语言缺的那半个运行时：Future 只是状态机，真正干活的是多线程 work-stealing 调度器（每 worker 本地 256 槽队列 + LIFO 槽 + 全局注入队列）+ mio/epoll 驱动 + 6 层时间轮，三者合起来才让 `async/await` 在多核上跑起来；理解了这三件套，就理解了 Rust 异步为什么长这样。

## 自写验证：28 项，0 失败

`cargo run --release`（`TMPDIR=$HOME/tmp-build`，`CARGO_TARGET_DIR=$HOME/tmp-build/tokio-verify-target`，`TOKIO_VERIFY_DIR=$HOME/tmp-build`），全部本地验证、零联网：

| # | 检查 | 结果 |
| --- | --- | --- |
| 01 | 多线程运行时 spawn 200 任务全部完成，且跑在多个线程上 | counter=200，distinct worker threads=4（第二遍跑是 3，属正常波动） |
| 02 | 运行时指标 `num_workers()` 与配置一致 | 4 |
| 03 | current_thread 运行时任务按生成顺序执行 | `[A, B]` |
| 04 | `yield_now` 交错：两个任务轮流推进 | 序列 A0 B0 B1 A1 A2 B2 B3 A3 A4 B4，交错成立 |
| 05 | `sleep(100ms)` 真实等待约 100ms | 101ms |
| 06 | `interval(100ms)` 3 个 tick 约 200ms（首 tick 立即） | 202ms |
| 07 | `timeout`：慢 future 报错、快 future 正常返回 | slow_err=true，fast=Ok(42) |
| 08 | mpsc 有界(2)：第三次 `try_send` 报 Full；FIFO；发送端全丢后 recv 得 None | 通过 |
| 09 | oneshot 传值；发送端丢弃后接收端报错 | Ok("hello") / Err |
| 10 | broadcast 两接收者同值；容量 2 发 4 条后旧接收者报 `Lagged(2)` | 通过 |
| 11 | watch 只保留最新值 | latest=3 |
| 12 | Mutex：50 任务 × 20 次递增 = 1000 | counter=1000 |
| 13 | Semaphore(2)：最大并发恰好 2 | max=2 |
| 14 | `spawn_blocking` 在阻塞池线程跑、返回 42 | 线程 ≠ 主线程 |
| 15 | `block_in_place` 阻塞 300ms 时其他任务 0ms 内跑完 | core 交接成立，总耗时 300ms |
| 16 | TCP 回环 echo：发 ping 收 ping | 通过 |
| 17 | JoinSet：5 任务求和 15；abort 后 JoinError 是 cancelled | 通过 |
| 18 | 任务 panic：JoinHandle 得 Err 且 `is_panic` | 通过 |
| 19 | 丢弃 JoinHandle **不**取消任务（detach），`abort()` 才取消 | detached 完成=true，aborted 完成=false |
| 20 | fs 写/读/元数据（目录在 $HOME 下） | 读回一致，len=8 |
| 21 | `select!` 快分支先赢 | winner=fast，51ms |
| 22 | `task_local` 两个任务各有自己的值 | a=1，b=2 |
| 23 | `Notify::notify_one` 唤醒等待者 | 通过 |
| 24 | `Barrier(3)` 会合，恰好 1 个 leader | leaders=1 |
| 25 | `time::pause` + `advance(10s)`：sleep(10s) 墙钟只走 24µs | 通过 |
| 26 | mpsc 无界 `try_recv` 空通道报 Empty | 通过 |
| 27 | 无连接时 `accept` 超时 | 通过 |
| 28 | `tokio::time::Instant` 单调 | 50ms 睡眠 delta=51ms |

## 上游测试（精选范围）：781 通过，0 失败

`cargo test -p tokio --features full`，`CARGO_TARGET_DIR=$HOME/tmp-build/tokio-target`：

- 集成测试 22 个文件，**607 通过、0 失败**：

| 文件 | 通过 |
| --- | --- |
| rt_threaded（多线程运行时） | 29 |
| rt_common（两调度器共用用例） | 142 |
| rt_basic（current_thread） | 12 |
| rt_metrics | 8 |
| task_join_set / task_abort / task_panic | 24 / 8 / 7 |
| task_yield_now | 0（该文件无用例，属空文件/门控，见下） |
| sync_mpsc / sync_broadcast / sync_oneshot / sync_mutex / sync_semaphore / sync_watch | 107 / 43 / 22 / 9 / 33 / 23 |
| time_sleep / time_interval / time_timeout | 27 / 15 / 8 |
| macros_select / macros_join | 45 / 14 |
| tcp_echo / tcp_stream | 1 / 10 |
| fs_file | 20 |

- 库内单元测试：**174 通过、0 失败**。
- 未跑：完整 190 个集成测试文件（按队列备注“范围验证”只跑与学习目标相关的子集）；tokio-stream、tokio-util、benches、stress-test、loom 测试（loom 需单独配置）、io-uring/taskdump 等 unstable 特性测试。

## 仓库结构

workspace，`resolver = "2"`，成员：`tokio`（本体）、`tokio-macros`（`#[tokio::main]`、`select!`、`join!` 等过程宏）、`tokio-stream`、`tokio-util`、`tokio-test`，另有 `benches`、`examples`、`stress-test`、`tests-integration`、`tests-build`。

`tokio/src/` 按功能分目录：`runtime/`（调度器 + 驱动 + 阻塞池）、`task/`、`sync/`、`time/`、`net/`、`fs/`、`io/`、`process/`、`signal/`、`macros/`。**默认 feature 全空**，`full` 开启除 `parking_lot` 外的全部功能——想用哪个功能就开哪个开关，这是 tokio 控制编译体积的第一道阀门。

## 核心理解

### 1. 总架构：三件套 + 一个任务系统

```
应用代码 async fn / Future（状态机，poll 驱动）
 │
 ▼
Runtime = Scheduler（谁来 poll） + Driver（等什么事件） + Blocking 池（同步活去哪）
 │
 ┌────┴────┬──────────┬───────────┐
 │ │ │ │
多线程调度器 current_thread mio/epoll 时间轮
(work-stealing) (单线程 VecDeque) (IO 驱动) (6 层 × 64 槽)
```

Rust 标准库没有运行时，tokio 就是把“事件循环 + 线程池 + 定时器 + 异步 IO”这套东西以库的形式补上。Future 本身不产生线程、不产生并发——它只是个能被 `poll` 的状态机；并发来自调度器把很多 Future 的 `poll` 交错执行，IO 等待来自驱动把线程 park 住等事件。

### 2. 多线程调度器：work-stealing（`runtime/scheduler/multi_thread/worker.rs`，1547 行）

- 每个 worker 一个线程 + 一个 `Core`：本地运行队列（固定 **256 槽**环形缓冲，`queue.rs`，生产者单线程 push、偷窃者多线程 steal，head 用 64 位宽整数防 ABA，见 issue #5041）、一个 **LIFO 槽**、一个 Parker。
- 另有一个**全局注入队列**（inject queue）：非 worker 线程 spawn 的任务、本地队列溢出的任务都进这里。
- 找活顺序（`Core::next_task`）：LIFO 槽 → 本地队列 → 每隔 `global_queue_interval` 个 tick 批取全局队列（一次取 `len/工人数 + 1`，只取一半容量、留一半给别人）→ 本地没活就**偷**：从随机 worker 起轮询偷一半进自己队列；只有不到一半 worker 在搜索时才允许偷，避免所有线程空转抢锁。
- **LIFO 槽是延迟优化**：刚被唤醒的任务最可能还热在缓存里，先跑它；但 ping-pong 式互相唤醒会饿死别人，所以每 tick 最多优先跑 **3 次**（`MAX_LIFO_POLLS_PER_TICK = 3`），超了就把 LIFO 槽关掉回退到 FIFO。
- 没活时 worker **park**：先抢 Driver 所有权（只有一个 worker 能持有 IO/time 驱动），在驱动上 `park`（epoll 等待 + 定时器截止），有事件或被 `unpark` 唤醒后把事件对应的任务批量推进自己本地队列（满了就溢到全局队列）。
- **关闭是两阶段**：先关 inject 队列 + `OwnedTasks` 唤醒全部 worker；各 worker 排空本地队列后进单线程收尾；两个集合各带一个 closed 位，缺一个都会漏任务或内存泄漏（worker.rs 顶部大段注释讲的就是这个）。
- `block_in_place`：把当前 Core 交给新线程继续跑（`maybe_move_runtime`），本线程去阻塞——这是“异步任务里能调阻塞代码”的逃生口，代价是多一个线程。
- 默认 worker 数 = `std::thread::available_parallelism`（本机 4）。

### 3. current_thread 调度器：一个线程 + 一个 VecDeque

`runtime/scheduler/current_thread/mod.rs`：没有 worker、没有偷窃，所有任务排在一个 `VecDeque` 里，一个线程按顺序 poll。`LocalSet` 挂在它上面跑 `!Send` 的任务。特点是**零跨线程同步开销、任务切换确定**，适合单线程服务和测试。代价：一个任务不 yield 就饿死所有人——所以 `yield_now` 和协作预算在这里最关键。

### 4. 任务：状态位机 + JoinHandle 的两条生死线

`runtime/task/state.rs`：任务头是一组原子状态位——`RUNNING`（正在被 poll）、`COMPLETE`（跑完且 future 已 drop，永不清除）、`CANCELLED`（要求尽快取消）、`JOIN_INTEREST`（还有 JoinHandle 在等）、`JOIN_WAKER`。谁能在什么时候碰哪块内存，全由这几个位的状态机定（文件头 100 多行注释就是这份契约）。

两条容易踩的线，实测钉死：

- **丢弃 JoinHandle ≠ 取消任务**：只是 detach，任务继续跑完（自写 19 项）。想取消必须调 `abort()`——它置 `CANCELLED` 位并唤醒任务，任务下次被轮询时被丢弃、不继续执行。
- **任务 panic 不会炸掉运行时**：panic 被捕获进 JoinHandle，`await` 得到 `Err(JoinError)`，`is_panic()` 为真（自写 18 项）。

`spawn` 的路径：`task::spawn` → `spawn_inner` → 建任务（future + 状态头 + vtable）→ 按“当前在 worker 线程上吗”决定进本地队列/LIFO 槽还是全局注入队列。

### 5. 协作式调度：预算 128，没抢占只有自觉

Rust 没有抢占式调度，tokio 靠**预算**防饿死（`task/coop/mod.rs`）：每个任务每次被 poll 分到 **128** 单位预算，库函数（`recv`、`read`、循环里的 `next` 等）在叶子 future 处扣预算，扣完就主动让出（返回 Pending、把任务重新排队）。`task::unconstrained` 可以退出这个机制——但那意味着你自己保证不饿死别人。

对照：这是 tokio 和 Go 的最大区别之一——Go 有抢占，tokio 全靠合作。所以“异步函数里写死循环不 yield”是 tokio 新手最经典的自杀方式。

### 6. 时间驱动：6 层 × 64 槽的哈希时间轮

`runtime/time/wheel/`：`NUM_LEVELS = 6`，每层 64 槽（`BITS_PER_LEVEL = 6`），最大跨度 2^36 毫秒 ≈ 2.2 年。`sleep` 就是往轮子里插一个 Entry，到期时驱动把它对应的任务唤醒。`interval` 首 tick 立即返回（自写 06 项实测 3 tick 201ms）。`test-util` feature 提供暂停时间：`pause()` + `advance()` 让 10 秒睡眠在 24µs 墙钟内走完（自写 25 项）——上游测试大量靠这个。

### 7. IO 驱动：mio + epoll，park 时才等事件

`runtime/driver.rs` 把 IO、时间、信号三条驱动合成一个 `Driver`；IO 层是 `mio::Poll`（Linux 上是 epoll）。`TcpListener::accept` 本质是：向 mio 注册 fd + waker，第一次 poll 返回 Pending，worker park 进 epoll，等连接到了驱动唤醒任务重新入队。**线程只在没活时才 park 等事件**，有活时一直在 poll 任务——这就是“事件驱动 + 任务队列”合二为一。

### 8. 同步原语：全是“挂起而不占线程”

- `mpsc` 有界通道 = **信号量许可 + 有界队列**（`sync/mpsc/bounded.rs`）：发送先拿许可，拿不到就挂起；这是背压的源头。无界版没有许可，发送永不挂起。
- `oneshot`：一次性单值；发送端丢弃 → 接收端 `RecvError`。
- `broadcast`：环形槽多接收者，落后了报 `Lagged(n)`（自写 10 项实测 `Lagged(2)`）。
- `watch`：只留最新值，适合配置/状态广播。
- `Mutex` / `RwLock` / `Semaphore`：与 `std::sync` 的区别是**等待时不占线程**——拿不到锁的任务挂起让出 worker，锁释放时被唤醒。`Semaphore` 的许可机制与 mpsc 有界通道是同一套 `batch_semaphore`。
- `Notify` / `Barrier`：条件唤醒与多任务会合（自写 23、24 项）。

### 9. 阻塞池：同步代码的隔离区

`runtime/blocking/pool.rs`：默认最多 **512** 个线程（`Builder::max_blocking_threads`，默认 512）。`spawn_blocking` 把闭包丢过去跑，跑完把结果送回异步任务。文件 IO（`tokio::fs`）内部就是走这条路——磁盘 IO 没有像网络那样的 epoll 通知，只能用线程等。规则：**CPU 密集或阻塞调用必须进阻塞池，别在异步任务里直接干**。

### 10. 对照：aiohttp/asyncio、libuv、requests

| 维度 | tokio | aiohttp + asyncio（#35） | libuv（#14） | requests（#21） |
| --- | --- | --- | --- | --- |
| 语言与运行时 | Rust，库即运行时 | Python，asyncio 是解释器自带事件循环 | C，库提供事件循环 | Python，同步阻塞 |
| 并发模型 | 多线程 work-stealing + Future | 单线程事件循环 + 协程（GIL） | 单线程事件循环 + 线程池 | 每请求一线程/阻塞 |
| IO 等待 | mio/epoll + Waker | selectors + 回调/await | epoll/kqueue/IOCP + 回调 | socket 阻塞读 |
| 取消 | abort 置位 + 下次 poll 丢弃 | `Task.cancel()` 抛 CancelledError | uv_close + 回调 | 无（只能等超时） |
| 背压 | mpsc 许可、coop 预算 | asyncio.Queue maxsize、流控水位 | 流式回调 + 缓冲区 | 无（读多少算多少） |
| 类型安全 | 编译期 Send/Sync 检查 | 运行时约定 | 手动管理 | —— |

关键差别：**asyncio/libuv 默认是单循环**，多核要靠多进程；**tokio 默认就是多线程**，一个 Runtime 吃满多核。代价是 Rust 要求 Future 是 `Send` 才能跨 worker——`!Send` 的任务只能待在 `LocalSet` 里。

## 对自研项目的意义

- #35 的结论是“aiohttp 是下载器合适的底座”，那是 Python 路线；**Rust 路线对应的底座就是 tokio**（+ hyper/reqwest 做 HTTP）。如果自研下载器走 Rust，tokio 的多线程 work-stealing 天生适合“多连接并发下载 + 落盘写回”，`spawn_blocking` 兜底同步文件 IO，mpsc 有界通道做下载任务分发与背压。
- tokio 本身也示范了“库怎么长成平台”：feature 门控裁剪、workspace 拆 crate、过程宏只做语法糖、核心只留调度器+驱动+任务三件套。做自己的工具时，照这个分层抄作业比照抄代码有用。

## 构建踩坑

1. **/tmp 只有 512 MB**：cargo 构建必须设 `TMPDIR=$HOME/tmp-build`、`CARGO_TARGET_DIR=$HOME/tmp-build/...`，否则死在磁盘空间上（与 #40、#41、#43、#44、#45 同一个坑）。
2. **不能在运行时里再建运行时**：在 `#[tokio::main]` 的异步函数里调 `Builder::build()` + `block_on` 会直接 panic（`Cannot start a runtime from within a runtime`）。自写 03、04、25 三项改成包进 `spawn_blocking` 里跑才通过。
3. **`time::pause()` 只支持 current_thread 运行时**：在多线程运行时调会 panic，自写 25 项因此也挪进了 current_thread。
4. **丢弃 JoinHandle 不取消任务**（见上，自写 19 项）——新手最容易误解的一点。

## 诚实缺口

- 上游只跑了精选范围（22 个集成测试文件 + 库内单元测试），完整 190 个集成测试文件没跑；`tokio-stream`、`tokio-util` 只扫了结构没跑测试；benches、stress-test 没跑。
- `io-uring`、`taskdump` 等 unstable 特性（需 `--cfg tokio_unstable`）没碰；loom 并发模型检查没跑；`signal`、`process` 模块只读了结构没实测。
- 没跑性能基准（没和 asyncio/libuv 做同机对照跑分）；没测 TLS（tokio 本身不带 TLS，靠 tokio-rustls）；没测 `LocalSet` 的 `!Send` 任务。
- 上游测试 0 失败，未发现上游 bug；按既定规矩，不提 issue/PR。
