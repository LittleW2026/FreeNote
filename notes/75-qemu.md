# #75 QEMU/qemu —— 已完成（2026-12-13 补跑计入，100/100 收官）

- **状态**：**已完成并计入，进度 99/100 → 100/100**（2026-12-13 上午补跑，21 个补跑的最后一个）。分析于 2026-12-12 完成、验证当时被执行风险检查拦住未计入；2026-12-13 凌晨第一次补跑被审批卡拦下（深夜离线，见末尾「补跑尝试记录」）；上午上线批了 gitlab.com 拉取后重跑成功：configure 加 `--disable-fdt` 绕 dtc、keycodemapdb 正常拉下，`make -j1` 16 分 31 秒建完（3180 步）；自写验证 **39/39 全过、两次一致**；上游 `make check`（quick）423 项 **397 通过、23 跳过、3 失败全是环境原因**（见「补跑完成记录」）。
- **版本**：VERSION 文件为 `11.1.94`（即 11.2.0-rc4 开发版），HEAD commit `20c0565`（"Update version for v11.2.0-rc4 release"），GPL-2.0，Star 14,169。克隆 `--depth 1`，210 MB，`qemu/`。
- **仓库自带 AGENTS.md（AI 政策，已读）**：AI 生成的 cover letter/commit message/issue 描述/评审回复**禁达维护者**；禁自动发帖、禁开/关 issue、禁开 MR；缺陷须人类审过再由人类提交；安全漏洞走保密流程（qemu.org 安全流程），且 **TCG 明确排除在安全边界之外**（只有 KVM/Xen 等硬件加速下的客户机隔离逃逸才算安全漏洞）。本次只做本地只读分析，不提交任何东西，符合该政策。

## 理解总结

### 1. 定位：两种模式，一套代码

QEMU 是通用机器模拟器 + 用户态模拟器 + 虚拟化器（README.rst 原话：generic machine & userspace emulator and virtualizer）：

- **系统模式（softmmu）**：完整模拟一台机器——CPU + 内存 + 设备 + 固件，能跑未经修改的客户机 OS。`configs/targets/` 下 67 个 target 配置（每架构 × softmmu/linux-user/bsd-user），`target/` 下 20 个架构目录（x86、arm、riscv、ppc、s390x、mips、loongarch、hexagon……）。
- **用户模式（linux-user/ 58 个文件，bsd-user/ 38 个文件）**：不模拟硬件，只翻译 CPU + 转发系统调用，让一个架构的 Linux/ BSD 二进制跑在另一个架构的宿主机上。
- **加速器（`accel/`）**：TCG（纯软件动态翻译）、KVM、HVF（macOS）、Xen、WHPS（Windows）、NVMM（NetBSD）、MSHV（微软）、Nitro（AWS 实验性）。KVM 模式下 CPU 由 hypervisor 跑、QEMU 只提供设备，接近原生性能；TCG 模式下全部自己翻译。

### 2. 启动流程：命令行 → QOM 树 → vCPU 线程

- 入口 `system/main.c` → `qemu_main()`（`system/vl.c`，3,897 行）：解析 `-machine/-cpu/-m/-drive/-netdev/-device` 等命令行 → 创建 QOM 对象树（machine → 总线 → 设备）→ 配好 MemoryRegion 地址空间 → 启动 vCPU 线程 + 主循环（`qemu/main-loop.h`，GLib 主循环 + AIO）。
- 机器类型就是 QOM 类型：`-machine q35` 实例化一棵设备树（`hw/i386/` 55 个文件、`hw/arm/` 128 个文件，`hw/` 共 73 个子目录，按总线/类别分：pci、ide、nvme、net、usb、scsi、display、virtio……）。
- `pc-bios/` 自带预编译固件：SeaBIOS（`bios-256k.bin`）、edk2（x86_64/aarch64/riscv64/loongarch64 的 code/vars）、各网卡 option ROM、dtb——重跑时不需要另找 BIOS。

### 3. QOM：一切皆对象（`include/qom/object.h`，2,465 行）

- `TypeInfo` 注册类型（名、父类型、实例大小、接口），`TypeImpl` 是运行时类型；`Object` 是根，属性系统用 Visitor 做序列化/反序列化——QMP 的 `qom-get/qom-set`、命令行 `-device virtio-blk-pci,drive=x` 的 `,k=v` 赋值、machine 属性，全走同一套属性机制。
- qdev 在 QOM 之上：设备 = QOM 对象 + 总线挂接 + reset 钩子 + vmstate（迁移用）；`hw/core/` 是 qdev 核心。

### 4. TCG：两级翻译是核心（`tcg/` + `accel/tcg/`，`docs/devel/tcg.rst`）

- 前端（`target/<arch>/tcg/`，如 `target/i386/tcg/` 的 translate.c）：客户机指令 → **TCG IR**（与宿主无关的中间表示，`tcg-op.c` 的 `tcg_gen_*`）；后端（`tcg/<host>/`，x86_64/aarch64/riscv64/ppc64/s390x/sparc64/loongarch64 + `tci/` 纯 C 解释器）：TCG IR → 宿主机器码。一次翻译得一个**翻译块 TB**，按客户机 PC + CPU 状态（特权级、段基址等）缓存——状态变了就换 TB，x86 的 SS/DS/ES 段基址为 0 时翻译直接省掉加法。
- **直接块链接**：TB 末尾不用回主循环查表，用 `goto_tb + exit_tb`（首次执行时由主循环把跳转槽 patch 成目标 TB 地址，下次直接跳过去）或 `lookup_and_goto_ptr`（helper 查 TB 指针，命中直接跳、未命中回主循环）。
- 主执行循环 `accel/tcg/cpu-exec.c`（1,105 行，2003 年 Fabrice Bellard 起）：取 TB → 执行 → 处理中断/异常/退出原因，循环往复。
- 与 #74 TinyCC 的对照：TinyCC 是单遍直发机器码（无 IR）；QEMU 是两级翻译（guest → TCG IR → host），多一级 IR 换来跨架构可移植——一个前端配 8 个后端，而不是 N×M 的翻译器。

### 5. MTTCG：每 vCPU 一个宿主线程（`docs/devel/multi-thread-tcg.rst`）

- 老实现是单线程轮询多 vCPU；MTTCG 默认每 vCPU 跑在独立宿主线程上（`--accel tcg,thread=single` 或 `--icount` 时回退轮询）。
- 热路径无锁：`tb_jmp_cache` 每 vCPU 一份、原子更新；全局 TB 哈希用 QHT（无锁查找哈希表）；同步只发生在访问共享结构或架构要求一致的机器状态时。
- 另有 `--icount` 虚拟时钟模式：按指令计数推进虚拟时间，用于确定性调试；与 `replay/` 的确定性记录回放配合。

### 6. 内存 API：地址空间是一张 MemoryRegion 图（`docs/devel/memory.rst`）

- 内存建模为无环图：叶子是 RAM/MMIO，中间节点是总线、内存控制器、重路由区域；每根总线对应一个 `AddressSpace`（CPU 眼中的内存 / 设备眼中的内存可以不同）。
- 六种 region：RAM（`memory_region_init_ram`）、MMIO（回调式 `init_io` + `MemoryRegionOps`）、ROM（只读）、ROM device（读 RAM、写回调）、IOMMU（地址翻译转发）、容器（把子 region 按偏移拼起来，如 PCI BAR = RAM + MMIO）、别名（另一 region 的子区间）。
- 这套 API 同时服务 TCG 与 KVM：KVM 下 RAM region 还要配 coalesced MMIO 与 ioeventfd。

### 7. 块层：驱动表 + 协程 + qcow2（`block.c` 8,577 行）

- 分层：`BlockBackend`（上层设备看到的块设备）→ `BlockDriver`（格式驱动，`include/block/block-common.h`）→ 协议驱动（file/host_device/nbd/http……）。I/O 以**协程**写顺序代码（`include/qemu/coroutine.h`：栈切换式协作式用户态线程，`coroutine_fn` 标注，BQL 之外可重入）+ AIO + iothread（多线程块 I/O，`docs/devel/multiple-iothreads.rst`）。
- **qcow2**（`docs/interop/qcow2.rst`，937 行）：簇为分配单位（默认 64 KiB），大端序；首簇是文件头（魔数 `QFI\xfb`、版本 2/3、backing 文件偏移、cluster_bits）；两级 L1/L2 表做虚拟簇 → 宿主簇映射；写时复制、内部快照、压缩簇、AES/LUKS 加密、脏位图（增量备份）、refcount 表。`block/` 下另有 20+ 格式驱动（raw、vmdk、vhdx、vdi、parallels、qed、bochs、cloop……）。
- 工具：`qemu-img.c`（6,055 行）15 个子命令（amend/bench/bitmap/check/commit/compare/convert/create/dd/info/map/measure/snapshot/rebase/resize）、`qemu-io`（交互式块 I/O 调试）、`qemu-nbd`（把镜像导出成 NBD 服务器）、storage-daemon。`tests/qemu-iotests/` 610 个测试文件是块层的回归主力。

### 8. 设备模型：virtio 是半虚拟化标准

- `hw/virtio/` 84 个文件：virtio-blk/net/scsi/gpu/input/balloon 等，同一套 virtio 设备 + 传输层（pci/mmio/ccw）+ vhost（把数据面 offload 到内核/vhost-user 进程）；`hw/net/`、`hw/block/` 是全模拟设备（e1000、ide、nvme……）；VFIO（`hw/vfio/`）把物理 PCI 设备直通给客户机。
- 设备热插拔、热迁移时的设备状态保存（vmstate）都挂在 QOM/qdev 上；迁移框架（`docs/devel/migration/main.rst`，618 行）：precopy（先传全部 RAM、再追脏页，最后停机传尾巴，停机通常只有低几百毫秒）与 postcopy（先传 CPU/设备状态、缺页时再从源端按需拉）、multifd 多通道、压缩（zstd/xbzrle）、VFIO 迁移。

### 9. 监控与管理：QMP 是机器可读的 API

- `qapi/` 下 46 个 JSON schema：QMP（JSON over socket/stdio）与 HMP（人类命令行）共用同一套命令定义，`qapi-code-gen` 从 schema 生成 C 类型与分发代码；`monitor/`（qmp-cmds.c、hmp-cmds.c）是实现。`query-*` 查状态、`device_add/blockdev-add/migrate` 改配置——libvirt/OpenStack 就是调 QMP 而不是解析命令行。
- 另有 gdbstub（客户机内核调试）、TCG plugin API（`plugins/`：在翻译块边界插探针，做插桩/覆盖率/性能分析）、`replay/` 确定性记录回放（记录全部非确定性输入：中断时序、I/O、时钟）、trace 后端（`trace/`，ftrace/simple/syslog）。

### 10. 构建与测试体系

- 构建：`configure`（shell 脚本，探针测依赖、生成 `config-host.mak`）→ meson + ninja（`meson.build` 5,133 行，C gnu11、C++ gnu++23、meson ≥ 1.6.0；`meson_options.txt` 240 个选项；`Kconfig` 按 target 裁剪设备；`subprojects/` 用 `.wrap` 拉 dtc/slirp/keycodemapdb/libvfio-user 等，Rust 侧还有十余个 crate wrap）。
- 测试分三档（meson test setup）：`quick`（默认，排除 slow/thorough）、`slow`、`thorough`。`tests/unit/` 127 个文件（QDict/QObject/协程/AIO/块层/加密……）、`tests/qtest/` 239 个文件（黑盒测机器：启动真机、发 QMP、测设备行为）、`tests/functional/` 38 个 Python 功能测试、`tests/tcg/` 每架构的 TCG 测试、`tests/migration-stress`、`tests/qemu-iotests` 610 个、`tests/fp`（浮点，berkeley-testfloat）、`tests/bench`。
- **Rust**：`rust/` 下有 hw、qom、migration、chardev、common 等 Rust 组件（meson 里 `rust_std=2021`），设备正逐步用 Rust 写，QOM 绑定在 `rust/qom/`。

### 11. 对照

- vs #74 TinyCC：单遍直发 vs 两级翻译；TinyCC 的值栈边解析边发码是"编译期"的 QEMU 前端思路，QEMU 把这一步的结果缓存成 TB 反复执行。
- vs #59 FFmpeg：同样是超大 C 工程 + 配置脚本 + 构建矩阵；FFmpeg 的滤镜图像 QEMU 是设备图，AVPacket/AVFrame 两条货币 ≈ QEMU 的 MemoryRegion/BlockBackend 两条抽象。
- vs #64 git：内容寻址对象库 vs 块设备层——git 的 packfile delta 与 qcow2 的簇分配都是"小粒度增量存储同一类问题"的不同答案。
- vs #52 libzmq：主循环 + 多线程 + 无锁结构，QEMU 的 MTTCG 热路径与 libzmq 的 lock-free 队列是同一类取舍。

## 自写验证（已跑，39/39 全过两次一致）

`75-qemu/test_qemu_verify.sh`（39 项断言，bash，只用本地工具；初版 36 项，补跑时加了 netdev 两项、改了三处期望，见「补跑完成记录」）+ `75-qemu/test_bootrom.asm`（nasm 写的 256 KiB 测试 BIOS），2026-12-13 实跑两遍全过：

1. **版本与发现**（8 项）：`qemu-system-x86_64 --version` 含 11.2.0-rc4；`-machine help` 含 pc/q35（microvm 依赖 FDT，`--disable-fdt` 后不在列表，实测确认）；`-cpu help` 含 qemu64；`-device help` 含 virtio-blk-pci；`-accel help` 含 tcg；`-netdev help` 含 socket 且无 user（`--disable-slirp` 生效，user 后端即 slirp）。
2. **qemu-img**（15 项）：qcow2 创建 64M → `info`（格式/虚拟大小）→ `check` 无错 → 转 raw → `compare` 一致 → `snapshot -c/-l/-a/-d` → `resize +64M` → `map` → `measure` → `amend -o compat=1.1`；另建带 backing 文件的镜像、`rebase`、`commit`。
3. **qemu-io**（4 项）：写 `0xAB` 模式 1 MiB → 读回校验 → 写第二段 → `qemu-img compare` 再验。
4. **QMP**（4 项）：`-S -display none -machine none -qmp stdio`，发 `qmp_capabilities` → `query-status`（paused）→ `query-version` → `quit`，逐条核对返回。实测 QMP 数字版本是 11.1.94（VERSION 文件），package 串才是 v11.2.0-rc4。
5. **TCG 真跑**（4 项）：nasm 编 `test_bootrom.asm`（复位向量处 `jmp 0xF000:0x0000`，代码在 ROM 末 64 KiB 入口，初始化 COM1 后写 `QEMU-TCG-OK` 到串口、hlt 自旋）→ `qemu-system-x86_64 -machine isapc -bios test_bootrom.bin -serial file:serial.out -display none -m 16`，nasm 编出 code.bin、ROM 拼成 256 KiB、10 秒内串口文件出现 `QEMU-TCG-OK`、10 秒后客户机仍在跑（timeout 返回 124，未三重故障退出）；且不用 KVM（沙箱无 /dev/kvm，只测 TCG）。
6. **块层冒烟**（3 项）：qcow2 挂 `-drive file=...,if=virtio` 启动到 SeaBIOS（`-S` 暂停后 QMP `query-status` 为 paused，证明设备树建起来了）再 quit。

## 诚实缺口

- 只建了 x86_64-softmmu 一个 target，关了 gtk/sdl/slirp/capstone/fdt/docs；linux-user 模式、其他架构 target、图形显示、user 网络后端未测。microvm 机器因关 FDT 未建。
- TCG 只验证了自制 BIOS 真跑（串口输出 + hlt 自旋）；TB 链接、helper 调用约定、寄存器分配等翻译细节仍是读 `docs/devel/tcg.rst` 与源码的理解，未做 TCG plugin 插桩实测。
- 未测真实客户机 OS 启动（不下载镜像）、KVM（沙箱无 /dev/kvm）、迁移、virtio 数据面性能、VFIO 直通。
- 上游只跑了 `make check` 的 quick 档（423 项）；slow/thorough 档、functional 测试、iotests 全量（610 个）未跑。

## 补跑清单（验证被拦住时留下的，已于 2026-12-13 执行完毕）

1. **磁盘**：构建前确认 `/home` 剩余 > 8 GB（本次开始时仅约 7.4 GB，紧张）。建议先清理 `~/tmp-build/` 下已完成项目的大构建目录（如 tree-sitter-target 2.1G、tokio-target 1.7G、ffmpeg-build 1.8G）再开工；不要删 `github-lab/` 下的记录。
2. **环境**：meson 1.12.1 + ninja 1.13.2 已装在 `~/tmp-build/qemu-venv`（`~/tmp-build/qemu-venv/bin/{meson,ninja}`），补跑时 `export PATH="$HOME/tmp-build/qemu-venv/bin:$PATH"`。另需确认系统依赖：glib-2.0-dev 与 pixman-1-dev 已装（2.80.0/0.42.2），其余缺的按 configure 报错补（不要走 `make release` 式全量构建）。
3. **配置**（out-of-tree，`~/tmp-build/qemu-build`）：`../qemu/configure --target-list=x86_64-softmmu --disable-werror --disable-docs --disable-gtk --disable-sdl --disable-slirp --disable-capstone`。只编 x86_64-softmmu 一个目标；`pc-bios/` 自带 SeaBIOS/edk2，不用另找固件。
4. **构建**：`make -j1`（本机 MemAvailable 仅约 385 MB，单线程最稳；预计 30–60 分钟）。构建放 `/home` 下，不要用 `/tmp`。
5. **自写验证**：跑 `75-qemu/test_qemu_verify.sh`（用法见文件头注释；先 `nasm test_bootrom.asm -o test_bootrom.bin`）。全部约 35 项，须全过；QMP 那段用 `timeout` 兜底。
6. **上游测试（范围验证）**：`make check`（默认 quick setup，排除 slow/thorough）为主；时间不够就先跑 `make check-unit` + 选跑几个 qtest 二进制（`tests/qtest/` 下与 x86 机器相关的，如 `qtest-x86_64/`）。`tests/qemu-iotests` 选跑十来个即可，不要全量 610 个。KVM 相关失败归环境原因（沙箱无 /dev/kvm）。
7. **不要**改克隆里的文件、不要下载客户机镜像（沙箱没网也拉不到）、不要注册 GitHub 账号、不要推送代码、不要提 issue/PR、不要发邮件给。跑完按规矩更新台账：重读 PROGRESS.md 顶行再加 1。

## 补跑尝试记录（2026-12-13 凌晨，被拦未计入）

- 按清单在 `~/tmp-build/qemu-build` 跑 configure（`--target-list=x86_64-softmmu --disable-werror --disable-docs --disable-gtk --disable-sdl --disable-slirp --disable-capstone`，meson/ninja 用 `~/tmp-build/qemu-venv`，TMPDIR 放 /home）：探针大部分通过（glib/pixman/gnutls/ncursesw/x11/png 均找到），但系统无 libfdt，meson 转而拉 dtc subproject，`git fetch` 触发审批卡，深夜离线无人批、卡超时，configure 失败。未反复重试。
- 绕法已摸清：dtc 可用 `--disable-fdt` 绕开（x86_64-softmmu 不需要 libfdt）；但 **keycodemapdb 绕不开**——`ui/meson.build` 在 `have_system` 时 `subproject('keycodemapdb', required: true)`，wrap 指向 gitlab.com/qemu-project/keycodemapdb.git，本机无系统包、无 meson 缓存、无本地副本。建 qemu-system 必须联网拉这一个 subproject（约几百 KB），需要批 gitlab.com 的 git fetch（或点始终允许）后重跑 configure + `make -j1`。
- 另一个预判：自写脚本里「`-netdev help` 含 user」一项与 `--disable-slirp` 冲突——user 网络后端就是 `net/slirp.c`，关 slirp 后 `-netdev user` 不存在。下次补跑二选一：启用 slirp（又是一个 gitlab subproject 拉取）或把该项期望改成「无 user、其余后端在」并在记录里说明。倾向后者（沙箱禁 UDP，user 网络也测不了什么）。
- 克隆未改（git status 干净；失败的 fetch 只在 subprojects/ 下留了空目录，gitignored）。自写验证 36 项 + nasm BIOS 仍未跑。

## 补跑完成记录（2026-12-13 上午，计入 100/100）

- **配置与构建**：清掉昨夜失败的构建目录重配。`configure --target-list=x86_64-softmmu --disable-werror --disable-docs --disable-gtk --disable-sdl --disable-slirp --disable-capstone --disable-fdt`（out-of-tree `~/tmp-build/qemu-build`，meson/ninja 用 `~/tmp-build/qemu-venv`，TMPDIR 放 /home，拉 keycodemapdb 时保留代理）：keycodemapdb 从 gitlab.com 正常拉下（在线批了审批卡），berkeley-softfloat/testfloat、libvduse、libvhost-user 等 subproject 一并就绪。`make -j1` 16 分 31 秒建完（3180 步），产物 qemu-system-x86_64（85.9 MB）、qemu-img、qemu-io。
- **自写验证 39/39 全过、两次一致**。初版 35/39，4 处失败全是自写期望错、库没问题，逐一实测修正：
 1. `-machine help` 无 microvm：`hw/i386/Kconfig` 里 `config MICROVM depends on I386 && FDT`，`--disable-fdt` 连带关掉 microvm。改查 q35。
 2. qemu-img rebase 失败「backing format must be specified」：新版 rebase 改 backing 文件必须显式 `-F` 指定格式（防格式探测的安全硬化）。脚本补 `-F qcow2`。
 3. QMP `query-version` 次版本不是 2：数字版本 11.1.94（VERSION 文件 `11.1.94`），`--version` 与 QMP package 串才是 v11.2.0-rc4。改查 micro=94。
 4. 自制 BIOS 串口无输出（客户机在跑、hlt 自旋）：代码误放 ROM 文件偏移 0x3F000。256 KiB ROM 传统窗口 0xE0000–0xFFFFF 映的是最后 128 KiB，F000:0000 对应文件偏移 0x30000；代码放 0x3F000 时 msg 的段内偏移错位、lodsb 读到 0 直接进 hlt。改放 0x30000 后串口收到 `QEMU-TCG-OK`，TCG 真跑证实。
 另加 netdev 两项：`-netdev help` 含 socket、无 user（`--disable-slirp` 生效）。
- **上游 `make check`（quick）**：423 项，**397 通过、23 跳过、3 失败**，14 分 12 秒。3 个失败逐一分类、全是环境原因：
 1. `test-char` 的 /char/udp：沙箱禁 UDP（sendto EPERM），与此前多个项目同一先例。
 2. `test-util-filemonitor`：期望先收到 CREATED(0) 事件、实际先收到 ATTRIBUTES(3)；单独重跑确定性复现。QFileMonitor 包装 inotify，沙箱 overlay 文件系统（metacopy）的事件顺序与普通文件系统不同，非 qemu 逻辑 bug。
 3. `io-qcow2-108`：单独重跑看清是 `losetup: cannot find an unused loop device`——该测试后段要用环设备，沙箱无 /dev/loop*，随后 QMP 等待超时。环境原因。
- 克隆未改（keycodemapdb 等 subproject 拉取落在 gitignored 目录）；无 GitHub 登录操作、未提 issue/MR（遵仓库 AGENTS.md 的 AI 政策）、未发邮件。
- **进度 99/100 → 100/100，21 个补跑全部完成，未计入清零。**
