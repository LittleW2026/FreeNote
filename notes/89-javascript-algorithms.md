# #89 trekhleb/javascript-algorithms（JS 算法与数据结构）

## 状态：已完成并计入（2026-12-12 补跑）

- **进度 79/100 → 80/100**。#89 是 21 个只做分析未计入项目的补跑第一个（轻到重顺序）；2026-12-12 11:09 上线统一批准 21 个都跑、不用逐个问后开跑。补跑后未计入清单 21 → 20 个。
- **版本**：master，commit `85293e3`（"Remove Project Backers section"），MIT，Star 196,760。
- **原被拦点**：初次做时克隆成功（`github-lab/javascript-algorithms/`，66 MB 量级，HEAD `85293e3`），但随后一次 exec 结果被执行风险检查拦住，按先例只做只读分析、未计入。补跑复用原克隆，未重克。
- **分析日期**：2026-12-12；**补跑日期**：2026-12-12。

## 实测结果（补跑，2026-12-12）

- **装依赖**：`npm ci --ignore-scripts`（跳过 husky 的 prepare，避免动 git 配置；零原生依赖，无影响），637 个包，13 秒。走 npm 未走 yarn，符合清单预期。
- **自写验证**：按下面 10 项设计第 1–9 项写成 Jest 测试 `lab89-verify.test.js`（存档在本目录，运行时拷到克隆根目录、跑完撤掉，克隆保持干净），**34/34 全过、两次运行一致**。覆盖：链表（append/prepend/insert 负索引与越界/delete 删全部匹配/deleteHead/deleteTail 空表与单节点/reverse/find）、哈希表（set/get/has/delete/getKeys/getValues、更新不重复、'a'/'d' 在 3 桶表故意撞桶走链地址法）、堆（Min/Max poll 单调序、remove/find、`new Heap()` 抛错）、优先队列（优先级出队、changePriority、hasValue/findByValue）、图 + Dijkstra（6 顶点手算最短路 {A:0,B:1,C:3,D:4,E:7,F:Infinity}、前驱链、邻接矩阵逐格对照、有向边单向）、Trie（car/card/care 前缀词、suggest、删 car 留 card）、LRU（get 提升、超容驱逐、更新提升、容量 1 边界、未命中 undefined）、BloomFilter（insert 后 mayContain 真、3 哈希落在 [0,size)、大过滤器未插入词为假）、11 种排序共享用例（已排序/逆序/乱序/等值/单元素/空）+ 9 种负数 + 自定义比较器 + MergeSort 稳定性 + BubbleSort visitingCallback 计数（有序输入访问量 ≤ n，提前退出成立）。
- **上游全量**：`npm test`（jest --maxWorkers=2）**178 套件、587 测试全过**，约 18 秒；`npm run lint` 干净；`npm run coverage` 语句/函数/行 **100%**、分支 **98.56%**，过 100%/95% 阈值门（即 `npm run ci` 全绿）。coverage 首跑曾有 1 个套件未跑起（578/587），随后复跑两次均 178/178 全过，判为内存吃紧下 coverage 插桩的瞬时 worker 问题，环境问题非上游 bug，如实记录。
- **新发现（实测撞出来的）**：BucketSort 是 11 种排序里**唯一不继承 Sort 基类**的——裸函数 `BucketSort(arr, bucketsNum = 1)`，没有 compareCallback/visitingCallback，桶内排序直接用 RadixSort；默认 bucketsNum=1 时整仓退化成纯 RadixSort。自写验证第一版按类用法 `new BucketSort()` 直接抛 TypeError 才发现。API 不一致是教学仓的粗糙点，也说明 SortTester 的共享用例覆盖不到它（它的 __test__ 是单独写的）。
- **分析期推断的核对**：Dijkstra 不可达顶点距离 Infinity、LRU get 未命中返回 undefined（不是 -1）、Trie suggestNextCharacters 无此前缀返回 null、HashTable 撞桶链地址法、BubbleSort 有 swapped 提前退出——实测全部成立。优先队列重复 add、Dijkstra 负权、快排首元素 pivot 退化仍是读代码推断（自写验证未专门构造这三例，上游测试也不覆盖负权 Dijkstra），维持原判断。

## 项目是什么

JavaScript 算法与数据结构教学仓库（作者 Oleksii Trekhleb，trekhleb.dev）。不是可发布的库，是**给人读、给人练**的教材：每个算法/数据结构一个目录，里面是实现 + `__test__` + 一份带讲解和外链（常含 YouTube 视频）的 README，还有插图；根 README 再按“主题”和按“范式”（暴力、贪心、分治、动态规划、回溯、分支限界）各给一套索引。README 有 17 种语言翻译（含简体中文）。

覆盖面（以根 README 为准，`src/` 目录结构已核对一致）：

- **数据结构 14 类**：链表、双向链表、队列、栈、双端队列、哈希表、堆（最大/最小）、优先队列、Trie、树（二叉搜索树、AVL、红黑树、线段树、Fenwick 树）、图（有向/无向）、并查集、布隆过滤器、LRU 缓存。
- **算法 14 组**：数学（位运算、斐波那契、欧几里得、筛法、快速幂、傅里叶变换等 20+）、集合（笛卡尔积、Fisher–Yates、幂集、排列组合、LCS/LIS/SCS、背包、最大子数组）、字符串（Hamming、回文、Levenshtein、KMP、Z 算法、Rabin-Karp、最长公共子串、正则匹配）、搜索（二分/插值/跳跃/线性）、排序（冒泡/选择/插入/堆/归并/快排原地+非原地/Shell/计数/基数/桶）、链表（正向/反向遍历）、树（DFS/BFS）、图（DFS/BFS、Kruskal、Dijkstra、Bellman-Ford、Floyd-Warshall、环检测、Prim、拓扑排序、割点、桥、欧拉路、哈密顿回路、强连通分量、TSP）、密码学（多项式哈希、栅栏、凯撒、Hill）、机器学习（k-NN、k-Means，另链到作者的 NanoNeuron 仓库）、图像处理（Seam Carving）、统计（加权随机）、未分类（汉诺塔、矩阵旋转、跳跃游戏、接雨水、N 皇后、骑士巡游等）。

## 工程实现（只读源码的理解）

### 三个贯穿全仓的共性抽象——这是本仓库真正的工程课

1. **`src/utils/comparator/Comparator.js`**：所有比较走它。构造可注入 `compareFunction`，默认只认 string/number（`a === b ? 0 : a < b ? -1 : 1`）；提供 `equal/lessThan/greaterThan/lessThanOrEqual/greaterThanOrEqual`；`reverse()` 原地反转比较方向。链表、堆、排序全靠它解耦“比较什么”和“怎么比较”。
2. **`src/algorithms/sorting/Sort.js`（排序基类，模板方法）**：构造接收 `callbacks`（`compareCallback`、`visitingCallback`，后者默认空函数）；`sort()` 在基类里直接抛错，强制子类实现。`visitingCallback` 是给可视化/复杂度计数留的钩子。
3. **`src/algorithms/sorting/SortTester.js`（一套测试桩测所有排序）**：导出的共享用例数组（已排序、逆序、乱序、等值、负数）+ `testSort/testNegativeNumbersSort/testSortWithCustomComparator/testSortStability/testAlgorithmTimeComplexity`。其中 `testAlgorithmTimeComplexity` 用 `jest.fn()` 计数 `visitingCallback` 被调次数，直接断言访问量级——把复杂度写进测试，是本仓最值得抄的测试手法。各排序的 `__test__` 基本就是调这套桩。

### 重点数据结构

- **LinkedList**（`src/data-structures/linked-list/LinkedList.js`）：`head`/`tail` 双指针；`prepend/append/insert/delete/find/deleteTail/deleteHead/fromArray/toArray/reverse` 全套；`delete` 删掉**全部**匹配节点并返回最后一个被删节点；`reverse` 三指针原地反转后交换 head/tail；`insert` 负索引当 0 处理，越界索引退化成 append；`deleteTail` 是 O(n) 回溯（单链表无 prev 指针的代价）。
- **HashTable**：默认 32 个桶，链地址法（每个桶一条 `LinkedList`）；另用 `keys` 对象做 O(1) 的 `has/getKeys`；哈希是**字符码求和**再取模——作者注释里明说只是演示，冲突很多，并给出了多项式哈希的改进公式。教学取舍，不是 bug。
- **Heap**：抽象基类，`new.target === Heap` 时直接抛错禁实例化；数组表示，`heapifyUp/heapifyDown`；`pairIsInCorrectOrder` 是模板方法（基类里抛错，Min/Max 子类实现，另有 `MinHeapAdhoc/MaxHeapAdhoc` 比较器版）；`remove` 先 `find` 全扫 O(n) 再逐个删、每次重定位下标。`peek/poll/add` 都是标准堆操作。
- **PriorityQueue extends MinHeap**：用 `Map` 存元素→优先级，`comparePriority` 按优先级比；`changePriority` 是 remove + add；`hasValue` 靠 `findByValue`。粗糙点：同一个值 `add` 两次会进堆两份（Map 只记一份优先级），Dijkstra 里靠 `hasValue` 守门才没踩到。
- **Graph**（`src/data-structures/graph/Graph.js`）：`vertices`/`edges` 两个字典；有向/无向只差在 `addEdge` 时边挂一个顶点还是两个；`getAdjacencyMatrix` 用 `Infinity` 表示无边；`reverse()` 把边逐条删掉、反向、重加；重复加顶点/边直接抛错。
- **Trie**：根节点字符是 `*`；节点带 `isCompleteWord` 标记；`deleteWord` 用 DFS 递归，删词时先取消末字符的完整词标记，只有“无孩子且不是完整词”的节点才真正摘掉。
- **LRUCache**：**没复用仓库的 LinkedList**，而是文件内自带一个双向链表节点类 + `head`/`tail` 两个哨兵；`nodesMap` 做 O(1) 定位；`get/set` 均摊 O(1)；`promote = evict + append`，超容时驱逐 `head.next`（最久未用）。`evict` 里单节点、头节点、尾节点、中间节点四种情况分开处理。
- **BloomFilter**：3 个哈希函数（djb2 变体、5381 种子的 djb2、sdbm 式），存储用闭包封装、只暴露 `getValue/setValue`；`mayContain` 只能回答“肯定不在”或“可能在”，不能删除元素。

### 重点算法

- **QuickSort（非原地版）**：克隆数组防改原数组；取**首元素当 pivot**；小于放左、等于放中、大于放右，递归后拼接。教学写法：有序输入会退化到 O(n²)，且每层分配三个新数组；另有 `QuickSortInPlace.js` 对照。
- **Dijkstra**（`src/algorithms/graph/dijkstra/dijkstra.js`）：`PriorityQueue` + `distances`/`previousVertices`/`visitedVertices` 三张表；起初全 `Infinity`、起点 0；每次 poll 最近顶点、松弛未访问邻居，变近就 `changePriority` 并记前驱。注意：**不做负权检查**，负权边会给出错误结果——这正是同仓 Bellman-Ford 存在的理由。
- **图算法全家桶**：Kruskal/Prim（最小生成树）、Bellman-Ford/Floyd-Warshall（最短路）、环检测（DFS 版 + 并查集版）、拓扑排序（DFS 法）、割点与桥（Tarjan DFS）、欧拉路（Fleury）、哈密顿回路、强连通分量（Kosaraju）、TSP（暴力）——图论教学几乎一网打尽。

### 测试与质量门

- `npm test` 就是 `jest`；`jest.config.js` 的 `coverageThreshold` 是全局 statements/functions/lines **100%**、branches **95%**，非常严；`testRegex` 匹配 `__test__/` 与 `.test/.spec`；`/* istanbul ignore next */` 只出现在 `Heap.pairIsInCorrectOrder` 这类“本应由子类实现”的抛错方法上。
- `npm run ci` = `npm run lint && npm run coverage`；lint 是 ESLint 8 + airbnb 配置；`prepare` 脚本挂 husky。
- `package.json`：**零运行时依赖**（只有 devDependencies：jest 30、eslint、babel、husky、pngjs）；`engines` 要求 node >= 22、npm >= 10（本机 node v24.22.1、npm 10.9.4，满足）；`main` 指向 `index.js`，但**仓库根目录并无 index.js**——再次证明它不是可发布库，是教学仓库。
- 另有 `src/playground/`（`playground.js` + `__test__` + README），给读者自己练手。

## 这个项目的意义、为什么这样做

- **意义**：196,760 stars 的 JS 算法第一教学仓。它的价值不在“代码能用”（没有一个生产项目会直接引它），在“**读得懂、能对照、能动手**”：统一目录结构（实现 + 测试 + 讲解 + 图）、统一抽象（Comparator、Sort 基类、SortTester）、双索引（按主题、按范式），把“学算法”这件事本身做成了产品。面试准备、教学、自学是它的三个真实用户群。
- **为什么是 JS**：零构建、零依赖、浏览器里就能跑，学习摩擦最低；ES6 class + module 刚好够表达这些结构，又不引入类型系统负担。
- **为什么每个算法配 README**：算法的难点在“为什么这样是对的”，不在代码本身；讲解、外链、复杂度分析、插图才是本体，代码只是附录。
- **教学取舍 vs 生产代码**：首元素 pivot 的快排、字符码求和的哈希、不检查负权的 Dijkstra、O(n) find 的堆删除——在生产里都是毛病，在教学里都是刻意的简化。读这个仓要分清哪部分是“为了讲明白”，哪部分是“工程上就该这样”（后者主要是 Comparator、SortTester、Heap 模板方法这三处）。

## 与 #36、#88 的对照

同属“算法合集”类：#36 TheAlgorithms/Python（多语言大杂烩、3,673 个 doctest）、#88 TheAlgorithms/C（一文件一算法、只依赖 libc、发现 6 个真 bug）。本仓与之相比：**结构最规整**（统一抽象 + 统一测试桩 + 统一讲解），但**教学味最重**——TheAlgorithms/C 的代码是“能直接用的实现”，这里的代码首先是“讲得清的例子”。三者合起来正好是三种组织算法知识的路子：按语言分仓（TheAlgorithms）、按文件堆（C）、按教学体系编（本仓）。

## 自写验证设计（补跑时已按此写成 lab89-verify.test.js 并跑通，34/34）

以下验证设计写于分析期，补跑时按此写成 Jest 测试执行（结果见上“实测结果”）：

1. 链表：append/prepend/insert/delete/deleteTail/deleteHead/reverse/toArray/fromArray，含空表、单节点、全删光、负索引、越界索引。
2. 哈希表：set/get/delete/has/getKeys/getValues；故意撞桶的键（如字符码和相同的键）验证链地址法；更新已存在键不重复插入。
3. 堆：MinHeap/MaxHeap 各一组 add/poll/peek/remove/find/isEmpty；验证 poll 顺序单调；验证 `new Heap()` 抛错。
4. 优先队列：add/poll 按优先级出队；changePriority 后顺序变化；hasValue/findByValue。
5. 图 + Dijkstra：小图（4–5 顶点）手算最短路对照；无向/有向各一例；不可达顶点距离保持 Infinity；`getAdjacencyMatrix` 对照手算矩阵。
6. Trie：addWord/doesWordExist/suggestNextCharacters/deleteWord，含前缀词（如 `car` 与 `card`）删一个留一个。
7. LRU：容量 2–3，get 提升、set 更新、超容驱逐最久未用；容量 1 的边界。
8. BloomFilter：insert 后 mayContain 为真；未插入的词大概率为假（只断言肯定不在的情形，不可断言假阳性不存在）；三个哈希值落在 [0, size)。
9. 排序：对 10 种排序各跑 SortTester 的共享用例（空/单元素/已排序/逆序/乱序/等值/负数/自定义比较器/稳定性），外加 `testAlgorithmTimeComplexity` 的访问次数断言。
10. 上游：`npm test` 全量（jest，低并行）；`npm run lint`；`npm run coverage` 对照 100%/95% 阈值；`npm run ci`。

## 诚实缺口

- 只精读了 Comparator、LinkedList、HashTable、Heap、PriorityQueue、Graph、Dijkstra、Trie、LRUCache、BloomFilter、QuickSort、Sort/SortTester、BucketSort；AVL/红黑树/线段树/Fenwick 树/并查集、其余排序与图算法、数学/字符串/集合各算法只核对了目录与根 README 索引，未逐行读实现——但上游 587 测试 + 100% 语句覆盖率全过，行为层面已被上游套件兜底。
- 未核对各子 README 的外链/视频是否有效；未验证 17 种语言翻译的同步程度；playground 只随上游套件跑过其自带测试。
- 未发现上游功能 bug（587 测试全过、自写 34 项全过）；“粗糙点”（BucketSort API 不一致、优先队列重复 add、Dijkstra 负权、快排退化）中 BucketSort 已实测确认，其余仍是读代码推断。
- coverage 首跑 1 套件未跑起的原因未深挖（复跑两次全过后按瞬时环境问题记录）；若后续补跑项目也出现 jest worker 消失，再统一排查内存。

## 补跑记录（原补跑清单，2026-12-12 已执行）

1. 克隆干净、HEAD `85293e3` ✔（复用原克隆，未重克）。
2. `npm ci --ignore-scripts` ✔（637 包 13 秒；未走 yarn）。
3. 按 10 项设计第 1–9 项写自写验证并跑通 ✔（34/34，两次一致）。
4. 上游 `npm test` 全量 ✔（178 套件 587 测试全过，--maxWorkers=2）；`npm run lint` ✔；`npm run coverage` ✔（100%/98.56%/100%/100%，过阈值门）。
5. 实测结果已补记本记录，状态改已完成，进度 79 → 80/100，lab README #89 行、PROGRESS.md 顶行/补跑清单/运行日志已同步。
