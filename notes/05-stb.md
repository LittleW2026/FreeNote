# #5 nothings/stb —— 单头文件库合集（2026-12-11）

- 仓库：https://github.com/nothings/stb
- Star：**35,211**（2026-12-11 动手时 API 复核；队列建表时为 35,206）
- 许可证：**公共领域 + MIT 双许可**（仓库 LICENSE 原文；GitHub API 返回 NOASSERTION，以 LICENSE 原文为准）
- 语言：C（C89/C99 风格，C++ 也能用）
- 版本：无正式发版号，按提交计；克隆 commit `6b5799b`（2026-11-19）
- 规模：19 个库，共约 39,334 行 C 代码；本次精读 3 个文件，粗读其余

## 一句话收获

单头文件不是“把代码塞进一个 .h”，而是一套完整的减摩擦设计：`#define XXX_IMPLEMENTATION` 决定实现落在哪一个 .c、零依赖、可替换的 malloc、静态实现选项；代价是宏魔法（stb_ds 的取地址宏）会在数组键这种边角处翻车——连上游自己的单元测试都因此失败。

## 读了什么

| 文件 | 行数 | 读法 |
| --- | --- | --- |
| `docs/stb_howto.txt` | — | 全文。Sean Barrett 亲述单头文件库的 7 条设计守则 |
| `stb_ds.h` v0.98 | 1,942 | 全文。动态数组 + 哈希表 |
| `stb_image.h` v2.34 | 7,812 | API 文档全文 + `stbi__context` I/O 抽象 + `stbi__load_main` 分发 + PNG 解码全链（chunk 解析、zlib/inflate、滤波器、亚字节展开、16 位）+ 后处理；JPEG/BMP/GIF 等只读了分发与测试入口，未逐行读解码器 |
| `stb_image_write.h` v1.19 | 1,932 | PNG 写入路径（自带 zlib 压缩、滤波器选择、压缩等级全局变量）+ 往返测试 |
| `LICENSE`、`README.md`、`tests/` 目录 | — | 许可原文、库表、上游测试组织方式 |

没细读的如实记下：`stb_truetype.h`（5,321 行字体光栅化）、`stb_vorbis.c`（Ogg 解码）、`stb_voxel_render.h` 等 15 个库只看了 README 里的一行简介，没读实现。

## 核心理解

### 1. 单头文件模式（stb_howto.txt 的 7 条守则，作者原意）

- **`#define LIBRARY_IMPLEMENTATION`**：头文件分两段——声明段永远生效，实现段只在定义了该宏的**一个** .c 文件里展开。实现段不能被头文件保护宏再包一层，否则第二次 include（定义宏之后的那次）会直接空转。
- **零依赖**：只用 C 标准库；连 malloc 都包成宏（`STBI_MALLOC` / `STBDS_REALLOC`），用户可替换，还能传 context（目前 context 恒为 NULL，文档里自己都标了 TODO）。
- **允许静态实现**：可定义宏让实现全部 static，同一个工程里用两个不同版本/配置也不冲突。
- **C 优先**：不用 C++ 写实现，这样 C 工程和其他语言（Haskell 都有人写绑定）都能直接用。
- **私有符号加双下划线前缀**（如 `stbtt__`）：防用户代码撞名；作者承认双下划线按标准是保留给编译器的，但中间位置的双下划线实践中没编译器用。
- **许可证要“零摩擦”**：公共领域 + MIT 双许可，理由是任何带署名义务或传染性的许可都会让法务多问一句；代价是公共领域在美国等地不一定被承认，所以补了 MIT 兜底。
- **不回避 malloc**：作者坦言嵌入式用户最想要的就是“不用 malloc”，但他自己“几乎从不费这个事”，因为有些库实在做不到——诚实，不装。

### 2. stb_ds：动态数组与哈希表怎么做到的

- **头在指针前面**：`T *a` 指向数据区，`a[-1]` 处藏一个 `stbds_array_header`（length、capacity、hash_table、temp）。`arrlen(a)` 就是读 `a[-1]`。代价：指针不稳定（realloc 会换地址），所以 API 全是宏，写回用户手里的左值；函数拿到指针必须把新指针返回。
- **动态数组翻倍增长**：`stbds_arrgrowf` 按 `max(2*cap, 4)` 扩容，均摊 O(1)；`arrdel` 用 memmove，`arrdelswap` 用末尾元素顶替做到 O(1)。
- **哈希表与数组是同一块内存**：哈希表的“表”就是元素数组本身，**第 0 个元素是默认值槽**（`hmget` 查不到键时返回 `foo[-1].value`，即 `hmdefault` 设的值）。所以 `hmlen = length - 1`，这也是文档警告 `hmget(T,k)->value = 5` 会误写默认值的根因。
- **分桶开放寻址**：每桶 8 个槽（32 位下一个桶正好 64 字节 = 一个缓存行），桶内并排存 `hash[8]` 与 `index[8]`——先比 hash 再比 key，探测时只扫 hash 数组，缓存友好。冲突用**二次探测**（步长 8、16、24…），槽位满 75% 翻倍、只剩 25% 缩小、墓碑超约 18.75% 重建；四组阈值方案（A1/A2/B1/C1）代码里全留着，注释贴着实测耗时，当前用 A2。
- **哈希函数分三档**：4 字节键用 Bob Jenkins 式 Wang 哈希变体，8 字节键用 Thomas Wang 64 位混合，别的长度用**弱化版 SipHash（1 轮 C + 1 轮 D）**；定义 `STBDS_SIPHASH_2_4` 可换标准 SipHash-2-4，代价是 4/8 字节键慢约 20%。字符串键另有专用哈希（左旋 9 位 + Wang 混合）。每张表建表时用 LCG 推进全局种子，防止哈希洪水。
- **宏的代价（本次最大发现，见下）**：为支持右值键，`hmget/hmput` 用 `__typeof__` + 复合字面量 `((T[1]){value})` 临时取地址；这招对数组类型键失效。

### 3. stb_image：一个解码器怎么接 9 种格式

- **I/O 抽象**：所有格式共享 `stbi__context`——内存、文件、回调三种来源统一成“带 128 字节缓冲的流 + refill”；`stbi__rewind` 只回退到初始缓冲，因为格式探测最多只看 92 字节。
- **分发顺序有讲究**：`stbi__load_main` 先试魔数明确的 PNG/BMP/GIF/PSD，再试容易误判的 JPEG/PNM，HDR 之后，TGA 最后（注释原话：”test tga last because it's a crappy test!”）。
- **PNG 全链**：先把所有 IDAT 块拼成一块连续内存再解 zlib（避免 PNG↔zlib 来回调）；inflate 是手写 DEFLATE：按规范建规范 Huffman 码（`stbi__zbuild_huffman`，9 位快表 + 慢路径），LSB 在先的位读取器；解压出原始扫描行后按行做 5 种滤波还原（None/Sub/Up/Avg/Paeth），只用两行 ping-pong 缓冲；1/2/4 位深度按位展开、灰度按表缩放到 0–255；16 位做大端转本机序；`req_comp` 在此后统一做通道增减（RGB→RGBA 补 alpha=255）。
- **后处理与安全**：16↔8 位转换、垂直翻转、尺寸乘法溢出检查（`stbi__mad3sizes_valid`）；作者在文件头明说：**安全优先请用 Wuffs**，stb_image 的安全 bug 是公开讨论且修得慢的，不适合解不可信输入。

## 验证结果（全部实测）

### 自写测试

| 程序 | 内容 | 结果 |
| --- | --- | --- |
| `test_image_verify.c` | stb_image 解码已知像素的 PNG（RGB 8 位含 None/Sub/Up 三种滤波、RGBA、16 位、1 位灰度、调色板、灰度 8 位）+ BMP 手写最小文件 + req_comp=4、stbi_info、截断/坏签名返回 NULL + stb_image_write 写 PNG 往返 | **34 项检查，0 失败** |
| `test_ds_verify.c`（Unity） | 动态数组 push/pop/翻倍增长/ins/del/delswap/addnptr；哈希表基础、10,000 条插入查找全对、删一半再插回、插入顺序迭代、字符串表、默认值 | **9 个测试，0 失败** |
| `test_pngsuite.c` | 上游回归对照：按 `tests/pngsuite/ref_results.csv` 解码全部 258 张（含 246 张有效图逐像素 FNV-1a 校验 + 12 张损坏图应被拒绝） | **258/258 通过** |

复现方式：`cd 05-stb && make run`（另有 `make upstream-check`，见下）。

### 上游自带单元测试失败——本次最有价值的发现

**`stbds_unit_tests()` 在本机失败。** 隔离复现（不跑任何自写测试，只调它一个函数，gcc 13，-O0 与 -O2 都一样）：

```
stb_ds.h:1894: stbds_unit_tests: Assertion `hmgets(map3, s.key).d == i*5' failed.
```

**根因（已用最小复现钉死，见 `ds_arraykey_repro.c`）**：`stbds_struct2` 的键是 `int key[2]`（数组类型）。插入走 `hmputs`（直接 `&(s).key`），正常；查找走 `hmgeti/hmgets` 宏，里面是：

```c
#define STBDS_ADDRESSOF(typevar, value) ((__typeof__(typevar)[1]){value})
```

对 `int[2]` 键展开成 `((int[2][1]){s.key})`——拿 decay 后的 `int*` 去初始化 `int[2]`，gcc 只报警告、值是错的，于是查不到已插入的条目（返回 -1 / 默认值 0）。绕过宏直接调底层 `stbds_hmget_key`，同样的键一次就查到（d=20）。结论：

- **哈希表引擎本身没问题**，坏的是宏那层对数组键的取地址把戏；
- 标量键（int）与字符串键（char*）不受影响——我的 10,000 条测试与字符串表测试全过；
- 这是上游 bug，不是本机环境问题：隔离进程、默认种子、-O0/-O2 均复现。

`make upstream-check` 会跑 `test_upstream_ds.c`（隔离复现）与 `ds_arraykey_repro.c`（最小复现），展示失败，不计入通过/失败。

### 诚实记录的缺口

- 没上真机、没跑 valgrind（本机没有）；内存泄漏只靠“每张解出的图都调了 `stbi_image_free`、每个容器都调了 free”人工保证。
- JPEG 只验证了分发能识别（pngsuite 里无 JPEG），没逐像素对照 JPEG 解码；GIF/HDR/PSD/PNM/TGA 没做像素对照。
- 上游 `tests/test_image.c` 的完整套件没跑（它依赖一批外部图片与交互式对比）；PNG 部分用 pngsuite 全量覆盖，等价性已够。
- `stb_truetype.h`、`stb_vorbis.c` 等其余 15 个库没读实现。

## 对 目标 F103 仓库的直接价值

- **stb_ds 可直接借鉴**：动态数组那套“头藏在指针前面 + 宏写回左值”的做法，是给 C 写泛型容器的最省事范本；哈希表的分桶/二次探测/墓碑重建是现成的嵌入式查表参考（但注意它用 malloc，F103 上要换成静态分配 + `STBDS_REALLOC` 替换——库本身留了替换口）。
- **stb_image 不适合上单片机**：它依赖 malloc、JPEG 里有浮点 IDCT、整库为桌面/游戏而生；对 F103 有用的是它的**结构**——`stbi__context` 那种“内存/文件/回调统一成流”的 I/O 抽象，正好套到 UART DMA 收发上；以及 PNG 滤波器那种“两行 ping-pong 缓冲还原”的省内存手法。
- **单头文件模式本身最值得偷**：以后自己的开源项目（F103 外设契约模板 + Unity harness）如果做成单头文件库，按 `stb_howto.txt` 的 7 条守则来，用户只要拷一个文件、`#define XX_IMPLEMENTATION` 就能用，摩擦最小；但要记住 stb_ds 的教训——宏魔法别玩过头，数组键这种边角一翻车，连作者自己的测试都挂。

## 文件清单

- `README.md`（本文件）
- `test_image_verify.c`、`test_ds_verify.c`、`test_pngsuite.c`、`Makefile`
- `gen_png.py`（纯标准库生成已知像素 PNG 的脚本）、`png/`（生成的测试图 + 往返图）
- `test_upstream_ds.c`、`ds_arraykey_repro.c`（上游 bug 的隔离复现与最小复现）
- 克隆：`../stb/`（`--depth 1`，commit `6b5799b`，2026-11-19）
