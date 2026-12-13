# #12 madler/zlib — 压缩库的祖师爷

- 仓库：https://github.com/madler/zlib
- 版本：**1.4.0.1**（commit `21c304a8`，2026-12-10；版本串是 `1.4.0.1-motley`）
- Star：**7,364**（队列核实数；本次未重新拉 API）
- 许可证：**Zlib 协议**（LICENSE 原文确认，GitHub API 未识别）
- 语言：C（C89 风格，纯 C + 可选汇编/SIMD 加速）
- 完成日期：2026-12-11
- 状态：**已完成，计入 9/100**

## 一句话收获

一个 `z_stream` + 三种包装（zlib / raw deflate / gzip）+ 一套 LZ77+哈夫曼引擎，
三十年不坏的原因是：**接口三十年没变、流式契约写死在 `z_stream` 里、
所有脏活（窗口滑动、哈希链、哈夫曼建树）都藏在实现内部**。

## 测试结果（全部实测，全过）

### 上游测试

`./configure && make && make test`：**三套全过**——静态库、共享库、64 位，
每套都跑 `test/example.c`（`uncompress` / `gzread` / `gzgets` / `inflate` /
`large_inflate` / `inflateSync` / 字典 inflate），最后都印
`*** zlib test OK ***`。

### 自写验证：97 项检查，0 失败

文件：`test_zlib_verify.c`（`make run` 重跑已验证），链接本地编译的
`../zlib/libz.a`。分组如下：

| 组 | 内容 | 检查数 |
| --- | --- | --- |
| 版本 | `zlibVersion() == ZLIB_VERSION` | 1 |
| 一次性 API | 空输入 / 文本 / 随机 / 全零，级别 0–9 全跑；`compressBound` 上界；9 级不劣于 1 级（文本） | 约 30 |
| 校验和 | adler32 / crc32 已知向量 + 增量计算 + `*_combine` | 9 |
| 流式 | 1 MB 混合数据，1024 字节喂入 / 64 字节取输出，往返 + 流 adler 一致 | 3 |
| 包装 | raw deflate（windowBits=-15）、gzip（+16）、raw 流错当 zlib 流 | 7 |
| 字典 | `Z_NEED_DICT`、正确字典恢复、错字典被拒 | 8 |
| gz 文件 | gzwrite/gzread/gzgets/gzseek 往返 200 KB | 10 |
| 错误 | 损坏 Adler 尾 → `Z_DATA_ERROR`；中间损坏 → 不被接受；截断流 → 不到 `Z_STREAM_END`；坏级别/坏 windowBits → `Z_STREAM_ERROR`；输出太小 → `Z_BUF_ERROR` | 8 |
| flush | `Z_SYNC_FLUSH` 中途可解出前半段；`Z_FULL_FLUSH` 往返正常 | 6 |
| Python 互通 | CPython `zlib` 压出的流 C 端解出；C 端压出的流 Python 解出 | 2 |

实测数字（10 万字节输入，级别 6）：
文本 13,486 B（13.5%）、随机数据 100,041 B（基本存不下，存入开销约 41 B）、
全零 120 B、空输入 8 B。1 MB 混合（半文本半随机）→ 567,274 B（56.7%）。

### 级别—速度—体积实测（10 MB 文本，minigzip，本机）

| 级别 | 体积 | 速度 |
| --- | --- | --- |
| 1 | 18.3% | 73 MB/s |
| 6（默认） | 12.9% | 21 MB/s |
| 9 | 11.9% | 3 MB/s |

9 级比 6 级慢 8 倍，只多压 1%——这就是 6 级当默认值的道理：**收益递减的拐点**。

## 核心理解（读完核心源码）

### 1. 接口：一根 `z_stream`，三种包装

`zlib.h` 里真正要理解的只有一个结构：`z_stream`（`next_in/avail_in/total_in/
next_out/avail_out/total_out/msg/state/zalloc/zfree/opaque/data_type/adler/
reserved`）。调用方只填输入输出指针和剩余量，库负责推进指针、更新总量；
`avail_in==0` 就喂、 `avail_out==0` 就取——**流式契约就是这两个量**。

三种包装由 `windowBits` 一个参数切换（`deflateInit2`/`inflateInit2`）：
- `15`：zlib 格式（RFC 1950：2 字节头 + deflate 流 + 4 字节 Adler-32）
- `-15`：裸 deflate（RFC 1951，无头无尾）
- `15+16`：gzip 格式（RFC 1952：10 字节头 + deflate 流 + CRC-32 + 原始长度）
- 压缩端 `wrap` 字段是 0/1/2 的三态，`read_buf` 里按 wrap 选 adler 还是 crc。

一次性的 `compress()`/`uncompress()` 只是薄壳：`compress.c` 全程只有
`deflateInit` + 循环 `deflate(Z_NO_FLUSH/Z_FINISH)`，连 `avail_out/avail_in`
的 uInt 上限（`max = (uInt)-1`）都替你处理了。`compressBound` 是纯算术：
`len + len/4096 + len/16384 + len/2^25 + 13`，对应 stored 块的开销。

### 2. 压缩引擎：LZ77 找重复 + 哈夫曼编码，两个分离的阶段

deflate 是两段式流水线：**先找重复（LZ77），再编码（哈夫曼）**。
`deflate.c` 只负责第一段，`trees.c` 只负责第二段，中间以
`_tr_tally(dist, litlen)` 记频次、`_tr_flush_block` 落盘。

**窗口与哈希（deflate.c）**：
- 32 KB 滑动窗口（`w_size = 1 << w_bits`，默认 15 → 32768），`window` 数组是
  `2*w_size`，满了就把上半段拷到下半段（`fill_window` + `slide_hash`）。
- 三字节滚动哈希：`UPDATE_HASH(h,c) = ((h << hash_shift) ^ c) & hash_mask`，
  `head[hash]` 存最新位置，`prev[pos & w_mask]` 串起哈希链——同一个哈希值的
  旧串排成链表，`longest_match` 沿链往回找，`max_chain_length` 封顶。
- `MIN_MATCH=3`，`MAX_MATCH=258`：258 这个怪数是 DEFLATE 格式的上限
  （长度码 285 的基数 258）；`MIN_LOOKAHEAD = MAX_MATCH+MIN_MATCH+1`。

**五种压缩函数，按级别/策略选（`configuration_table`）**：
- `deflate_stored`（级别 0）：只存不压。
- `deflate_fast`（级别 1–3）：找到匹配立刻发，不回头看——快。
- `deflate_slow`（级别 4–9）：**惰性匹配**——这次找到匹配先不发，等下一个
  位置，若下一个匹配更长，就把这次的匹配截成一个字面量。级别越高
  `good_match/nice_match/max_chain` 越大，搜得越远（级别 9 链长 4096）。
- `deflate_rle`（策略 Z_RLE）：只找距离为 1 的游程，不维护哈希表。
- `deflate_huff`（策略 Z_HUFFMAN_ONLY）：只做字面量哈夫曼，不找匹配。

**哈夫曼（trees.c）**：`_tr_flush_block` 每攒够一个块就做三选一：
`stored_len + 4 <= opt_lenb` → 存成 stored 块；`static_lenb == opt_lenb` →
  用固定哈夫曼表；否则建动态树。`build_tree` 是标准做法：频率进最小堆，
  反复合并两个最不频繁的节点（`pqdownheap`），`gen_bitlen` 算码长（超长时
  按 Okumura 的方法重算），`gen_codes` 按规范编码分配码字；动态树本身还要
  再编一棵“码长树”（`build_bl_tree`，`bl_order` 顺序发送）。块多大？
  `LIT_BUFSIZE`（默认 16384 个符号）攒满或 flush 时落盘。

**校验和**：zlib 格式用 Adler-32（`adler = a + (s2<<16)`，`a` 是字节和，
`s2` 是 `a` 的前缀和，模 65521——最大的小于 65536 的素数）；gzip 用
CRC-32。`adler32.c` 的核心技巧是 **NMAX 分块**：`NMAX=5552` 是保证
`255*n*(n+1)/2 + (n+1)*(BASE-1) <= 2^32-1` 的最大 n，块内只加不模，
块尾模一次；大输入还走 SIMD（SSSE3/AVX2/NEON/ARM CRC 指令，按 CPU 动态选）。
CRC-32 则是查表 + 多路并行（braided，`crc32_braid`）。

### 3. 解压：一个大状态机 + 快路径

`inflate()`（`inflate.c`）是约 700 行的 `switch (state)`，状态：
`HEAD → FLAGS → TIME → OS → EXLEN → EXTRA → NAME → COMMENT → HCRC →
DICTID → DICT → TYPE → TYPEDO → STORED/COPY/TABLE/LENLENS/CODELENS →
LEN/LENEXT/DIST/DISTEXT/MATCH/LIT → CHECK → LENGTH → DONE`，另有 `BAD/MEM/SYNC`。
关键是 **`LOAD()` / `RESTORE()` 宏**：位缓冲（`hold`/`bits`）和指针只在函数
入口/出口与 `z_stream` 同步，中间全用局部变量跑——输入不够或输出满了就
`RESTORE` 后返回，下次调用从同一状态续跑。这就是“流式”的实现手法。
`inffast.c` 的 `inflate_fast` 是快路径：输入输出都充足时，查表解码、
整段拷匹配，不经过状态机。

安全是写进注释里的设计目标：`zlib.h` 说“解码器检查压缩数据的一致性，
即使输入损坏，库也绝不崩溃”。实测也印证：中间损坏的流返回
`Z_DATA_ERROR` 而不是崩掉；ChangeLog 里 1.4 这一版还修了一串 CVE
（如 CVE-2026-85091 gzwrite 缓冲区溢出、CVE-2026-4738 `infback9` 越界）。

### 4. gz 文件层

`gzlib.c`/`gzread.c`/`gzwrite.c` 是在 deflate/inflate 之上的 stdio 风格壳：
`gzopen` → `gzread`/`gzwrite` → `gzclose`，内部用 `gz_state` 管缓冲、
`gzseek` 支持在压缩流里前后跳（往前跳要重放、往后跳要解压并丢弃），
`gzgets` 逐行读。写文件时先攒 `gzwrite` 的缓冲再喂 deflate；读文件时
`gzread` 先解压到内部缓冲再拷给调用方。**注意**：`gzread` 读到文件尾
返回 0 并不代表出错，要看 `gzerror`。

### 5. 内存与分配

默认 `zalloc/zfree` 就是 malloc/free（`zutil.c`），但 `z_stream` 允许调用方
注入自己的分配函数（`opaque` 透传）。这就是为什么嵌入式项目能用 zlib：
换掉分配器就能进静态内存。`deflateInit2` 的 `memLevel`（1–9，默认 8）
控制内部哈希表大小，`memLevel` 越小内存越少、压缩率越低。

## 发现的边角（已实测）

1. **adler32 的 0 不是“初始值”**：只有 `buf == Z_NULL` 时返回 1；
   传 `adler=0` 配真实缓冲就是从 0 开始算。正确初始值是 `1L`。我第一次
   按 `adler32(0L, "abc", 3)` 写期望值得 0x024a0126，和手算的 0x024d0127
   对不上，查源码才确认是我的测试错、库没错——`adler32.c` 里
   `if (buf == Z_NULL) return 1L` 在长度分支之后，`len==0` 且 buf 非空时
   直接返回 `adler | (sum2<<16)`，即 0。
2. **错字典时 `inflateSetDictionary` 本身就报错**：它先拿字典的 adler
   和流里存的字典 adler 对，对不上直接回 `Z_DATA_ERROR`，之后再
   `inflate` 仍是 `Z_NEED_DICT`。我第一次写成期望 `Z_OK`，错了。
3. **`DEF_MEM_LEVEL` 不是公开宏**：它在 `zutil.h`（内部头文件），公开
   API 的调用方直接传 `8`。第一次编译报错才发现。
4. **损坏的流可能解出比原数据更多的输出**：中间一个字节损坏后，解码器
   可能把长度码解得很大，输出会撑满给定的缓冲——自写测试里要给够输出
   空间（或处理 `Z_BUF_ERROR`），否则会误判成“库没报错”。
5. **级别 0 不是“不压”那么简单**：它走 stored 块，100 KB 文本压完是
   输入 + 约 16 字节开销（两个 stored 块头 + zlib 头尾），不是原样输出。
6. 版本串 `1.4.0.1-motley`：这是 1.4（2026-11-04）之后的开发快照，
   ChangeLog 顶部 1.4.0.1 还是空条目；1.4 这一版以安全修复为主。

## 对 F103 的价值

- **流式接口就是为资源受限准备的**：`z_stream` 的“喂多少、取多少”契约，
  和 UART DMA 环形缓冲是同一套思想——小缓冲、分块、绝不假设一次能处理完。
  #4 lwrb 的 SPSC 环形缓冲正好能当 deflate/inflate 的输入输出缓冲。
- **内存可控**：`memLevel` 调小 + 自定义 `zalloc` 换静态分配，就能进单片机；
  32 KB 窗口是上限，`MAX_WBITS` 编译期可砍到 9（512 字节窗口）。
- **协议拼帧的对照**：zlib 头（CMF/FLG 校验和能被 31 整除）+ 尾 Adler
  的“头校验、尾校验”结构，和串口协议的“帧头校验 + 帧尾 CRC”是同一范式。
- **不要直接上 F103 的是**：默认配置要几十 KB RAM（窗口 32 KB + 哈希表），
  且 gzip 文件层依赖 stdio/文件系统；裸 deflate + 小窗口才是单片机形态。
- 对自研开源项目的直接借鉴：**接口三十年不变的秘诀**——公共结构只暴露
  调用方必须填的字段，内部状态藏在不透明指针后；所有可变策略（级别、
  窗口、内存、包装）都收敛到 `Init2` 的几个参数里。

## 诚实缺口

- `infback.c`（回调式 inflate）、`contrib/`（minizip 等）、`examples/` 只扫过，
  没细读；`inffast.c` 的查表解码只读了结构，没逐行抠。
- 没跑 valgrind/ASan；没测多线程（zlib 本身是线程安全的，前提是每个流
  各自独立、自定义分配器线程安全——只读了文档，没实测）。
- CMake 构建没跑（只跑了 `./configure` 路线）；Windows/VMS 的分支没看。
- 性能数据只在共享 CPU 上测了一次，仅作量级参考。

## 记录位置

- 本记录：`github-lab/12-zlib/README.md`
- 自写验证 + Makefile：`github-lab/12-zlib/test_zlib_verify.c`、
  `github-lab/12-zlib/Makefile`（`make run` 从头重跑已验证：
  97/97 通过 + Python 双向互通）
- Python 互通脚本：`github-lab/12-zlib/gen_interop.py`、
  `github-lab/12-zlib/check_interop.py`
- 克隆：`github-lab/zlib/`（`--depth 1`，commit `21c304a8`）
- 上游构建在 `github-lab/zlib/`（`./configure && make`，
  `make test` 三套全过）
