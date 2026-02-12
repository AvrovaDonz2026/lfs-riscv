**RISC-V64 LFS 构建手记：musl + GCC 跨编译实验**

> 项目代号：Morphius-LFS-RV64  
> 构建日期：2026-01-28  
> Host 平台：Debian 12 x86_64  
> Target 平台：RISC-V64 (rv64gc/lp64d)  

---

## 1. 项目概述

本记录描述如何从 x86_64 Host 构建一个**最小可启动的 RISC-V64 Linux 系统**，使用 musl libc 替代 glibc，适用于嵌入式开发、教学或容器基础镜像。

**核心组件**：
- **C 库**：musl 1.2.5（静态链接友好，无 NSS 复杂度）
- **工具链**：GCC 13.2.0 + Binutils 2.42（通过 musl-cross-make）
- **用户态**：BusyBox 1.36.1（纯静态，单二进制）
- **内核**：Linux 6.6.10（含 VirtIO 驱动，适配 QEMU）
- **启动流程**：OpenSBI → Linux（直接加载，无 U-Boot 介入）

**为什么选择 musl？**
- 动态链接器体积 900KB vs glibc 8MB+
- 支持真正的全静态链接（glibc 静态链接有 NSS/DNS 残留依赖）
- 单库设计（无 lib64/lib32 目录污染）
- 符合 POSIX，适合系统底层构建

---

## 2. 前置条件

### 2.1 Host 系统依赖
```bash
sudo apt update
sudo apt install -y \
    build-essential \
    flex bison \
    bc \
    libgmp-dev libmpfr-dev libmpc-dev \
    qemu-system-misc \
    opensbi u-boot-qemu \
    e2fsprogs \
    wget git
```

**关键工具说明**：
- `flex/bison`：内核配置系统必需（Kconfig 的词法/语法分析）
- `bc`：内核构建时计算时钟频率
- `qemu-system-misc`：提供 `qemu-system-riscv64`
- `opensbi/u-boot-qemu`：RISC-V 固件（实际未使用 U-Boot，直接使用 `-kernel` 加载）

### 2.2 工作目录布局
```bash
export LFS=/mnt/lfs-riscv
mkdir -pv $LFS/{sources,rootfs,tools}
export PATH=$LFS/tools/bin:$PATH  # 交叉编译器最终位置
```

---

## 3. 交叉工具链构建（musl-cross-make）

### 3.1 获取与配置
使用 [musl-cross-make](https://github.com/richfelker/musl-cross-make) 避免手动处理 GCC 三阶段构建和 C 库头文件问题。

```bash
cd $LFS/sources
git clone https://github.com/richfelker/musl-cross-make.git
cd musl-cross-make

# 创建配置文件
cat > config.mak << 'EOF'
TARGET = riscv64-linux-musl
OUTPUT = /mnt/lfs-riscv/tools
GCC_VER = 13.2.0
BINUTILS_VER = 2.42
MUSL_VER = 1.2.5
LINUX_VER = 6.6.10

# RISC-V 特定：rv64gc（64位，通用扩展集）+ lp64d（long/pointer 64-bit, double-float）
COMMON_CONFIG += CFLAGS="-O2" CXXFLAGS="-O2"
GCC_CONFIG += --disable-libquadmath --disable-libssp --disable-libitm
GCC_CONFIG += --enable-tls --with-arch=rv64gc --with-abi=lp64d

MAKEFLAGS = -j$(shell nproc)
EOF
```

### 3.2 源码准备（关键步骤）
`musl-cross-make` 不会自动下载源码，需手动放入 `sources/` 目录：

```bash
mkdir -p sources
cd sources

wget https://ftp.gnu.org/gnu/binutils/binutils-2.42.tar.xz
wget https://ftp.gnu.org/gnu/gcc/gcc-13.2.0/gcc-13.2.0.tar.xz
wget https://www.musl-libc.org/releases/musl-1.2.5.tar.gz
# Linux 内核用于生成头文件，可用已下载的副本
cp /path/to/linux-6.6.10.tar.xz ./

cd ..
```

### 3.3 构建与安装
```bash
make -j$(nproc)
make install
```

**验证工具链**：
```bash
$ /mnt/lfs-riscv/tools/bin/riscv64-linux-musl-gcc -v
Target: riscv64-linux-musl
gcc version 13.2.0

$ file /mnt/lfs-riscv/tools/bin/riscv64-linux-musl-gcc
ELF 64-bit LSB executable, x86-64...  # 注意这是 Host 上的可执行文件
```

---

## 4. 根文件系统（musl 陷阱与对策）

### 4.1 目录结构
musl 不使用 `/lib64`，所有库位于 `/lib`：

```bash
mkdir -pv $LFS/rootfs/{bin,sbin,lib,usr/bin,usr/sbin,etc,proc,sys,dev,tmp,run,root}
```

### 4.2 musl 动态链接器陷阱
**问题**：`ld-musl-riscv64.so.1` 在工具链中是**绝对路径符号链接**（`-> /lib/libc.so`），在 Host 上显示为 broken link。

**解决**：手动复制并重建链接：
```bash
# 复制实际库文件
cp /mnt/lfs-riscv/tools/riscv64-linux-musl/lib/libc.so $LFS/rootfs/lib/

# 创建相对符号链接（Target 系统内有效）
cd $LFS/rootfs/lib
ln -s libc.so ld-musl-riscv64.so.1
```

### 4.3 BusyBox 静态编译
使用 musl 可实现**真正的全静态链接**（glibc 静态编译仍有 NSS 残留）：

```bash
cd $LFS/sources
wget https://busybox.net/downloads/busybox-1.36.1.tar.bz2
tar -xjf busybox-1.36.1.tar.bz2
cd busybox-1.36.1

make ARCH=riscv CROSS_COMPILE=riscv64-linux-musl- defconfig

# 禁用 tc 工具（与较新内核头文件冲突）
sed -i 's/CONFIG_TC=y/# CONFIG_TC is not set/' .config

# 启用静态链接（关键）
sed -i 's/# CONFIG_STATIC is not set/CONFIG_STATIC=y/' .config

make ARCH=riscv CROSS_COMPILE=riscv64-linux-musl- -j$(nproc)

# 安装到 rootfs
make ARCH=riscv CROSS_COMPILE=riscv64-linux-musl- CONFIG_PREFIX=$LFS/rootfs install
```

**验证**：
```bash
$ file $LFS/rootfs/bin/busybox
ELF 64-bit LSB executable, UCB RISC-V, RVC, double-float ABI, 
version 1 (SYSV), statically linked, stripped
```

### 4.4 init 脚本
极简 init，适配串口控制台：

```bash
cat > $LFS/rootfs/init << 'EOF'
#!/bin/sh
mount -t proc none /proc
mount -t sysfs none /sys
mount -t devtmpfs devtmpfs /dev 2>/dev/null

echo "[*] LFS RISC-V64 (musl) booted"
echo "[*] Static BusyBox"
echo "[*] Architecture: $(uname -m)"

# 显式重定向 console（解决 job control 警告）
exec /bin/sh </dev/console >/dev/console 2>&1
EOF
chmod +x $LFS/rootfs/init
```

---

## 5. 内核构建（RISC-V 特定配置）

### 5.1 解压与配置
```bash
cd $LFS/sources
tar -xf musl-cross-make/sources/linux-6.6.10.tar.xz
cd linux-6.6.10

make ARCH=riscv CROSS_COMPILE=riscv64-linux-musl- defconfig
```

**关键配置追加**（确保 QEMU virt 平台驱动）：
```bash
cat >> .config << 'EOF'
CONFIG_VIRTIO_BLK=y          # 磁盘
CONFIG_VIRTIO_NET=y          # 网卡
CONFIG_VIRTIO_CONSOLE=y      # 控制台
CONFIG_HVC_RISCV_SBI=y       # SBI 控制台接口
CONFIG_SERIAL_8250=y         # 串口
CONFIG_SERIAL_8250_CONSOLE=y # 串口控制台
CONFIG_EXT4_FS=y             # 根文件系统
CONFIG_PCI=y                 # PCI 总线
CONFIG_VIRTIO_PCI=y          # VirtIO PCI 设备
EOF
```

### 5.2 编译
```bash
make ARCH=riscv CROSS_COMPILE=riscv64-linux-musl- -j$(nproc) Image
```

**产物位置**：`arch/riscv/boot/Image`（约 4-6MB，未压缩内核镜像）

---

## 6. 镜像制作与启动

### 6.1 创建 ext4 根文件系统
```bash
cd $LFS
dd if=/dev/zero of=lfs-musl-riscv64.img bs=1M count=256
sudo /usr/sbin/mkfs.ext4 lfs-musl-riscv64.img

mkdir -p /mnt/tmp-boot
sudo mount -o loop lfs-musl-riscv64.img /mnt/tmp-boot
sudo cp -a rootfs/* /mnt/tmp-boot/
sync
sudo umount /mnt/tmp-boot
```

### 6.2 QEMU 启动参数
**不使用 U-Boot**，直接使用 `-kernel` 加载 Linux，`-hda` 挂载根文件系统：

```bash
qemu-system-riscv64 \
    -machine virt \
    -m 512M \
    -smp 2 \
    -bios /usr/lib/riscv64-linux-gnu/opensbi/generic/fw_jump.bin \
    -kernel /mnt/lfs-riscv/sources/linux-6.6.10/arch/riscv/boot/Image \
    -hda /mnt/lfs-riscv/lfs-musl-riscv64.img \
    -append "root=/dev/vda rw console=ttyS0 init=/init" \
    -nographic
```

**启动流程解析**：
1. `fw_jump.bin`：OpenSBI 固件初始化 Hart，提供 SBI 调用接口
2. `-kernel Image`：OpenSBI 将控制权交给 Linux（无 U-Boot 阶段，简化调试）
3. Linux 挂载 `/dev/vda`（VirtIO 块设备）为根文件系统
4. 执行 `/init`（BusyBox）

**退出 QEMU**：按 `Ctrl+A` 松开后按 `X`

---

## 7. 验证与故障排查

### 7.1 预期启动日志
```
[    1.441693] clk: Disabling unused clocks
[    1.569739] EXT4-fs (vda): mounted filesystem ... r/w with ordered data mode
[    1.572323] VFS: Mounted root (ext4 filesystem) on device 254:0.
[    1.686105] Run /init as init process
[*] LFS RISC-V64 (musl) booted
[*] Static BusyBox
[*] Architecture: riscv64
/bin/sh: can't access tty; job control turned off
~ # ls
bin  dev  etc  init  lib  linuxrc  lost+found  proc  ... 
```

### 7.2 常见问题

| 现象 | 原因 | 解决 |
|------|------|------|
| `make: flex: not found` | 缺少词法分析器 | `apt install flex bison` |
| `tc.c: error: 'TCA_CBQ_MAX' undeclared` | BusyBox tc 与新版内核头冲突 | `.config` 中禁用 `CONFIG_TC` |
| `broken symbolic link to /lib/libc.so` | musl 动态链接器是绝对路径符号链接 | 复制 libc.so 后手动创建相对链接 |
| Kernel panic: VFS unable to mount root | 根设备名错误或驱动缺失 | 检查 `root=/dev/vda` 和 `CONFIG_VIRTIO_BLK=y` |
| `cannot execute /init: error -8` | init 脚本架构错误 | 确保使用 riscv64 交叉编译器重新编译 BusyBox |

### 7.3 静态链接验证
在 Target 系统内：
```bash
~ # ldd /bin/busybox
/bin/busybox: not a dynamic executable
~ # ls -la /lib/
ld-musl-riscv64.so.1 -> libc.so
libc.so
```

即使 `/lib` 存在，静态 BusyBox 也不依赖这些库，这保证了即使在动态库损坏时也能进入应急 shell。

---

## 8. 后续优化方向

### 8.1 动态链接转换
当前 BusyBox 为静态（约 1.5MB）。若需节省空间，可重建为动态链接：
```bash
# 重新编译，不加 CONFIG_STATIC
# 需确保 /lib/ld-musl-riscv64.so.1 和 libc.so 在 rootfs 中
```
动态 BusyBox 约 200KB + musl 共享库 900KB。

### 8.2 服务管理器
当前使用简陋的 shell 脚本作为 init。可替换为：
- **dinit**：轻量级，musl 原生支持
- **s6**：进程监督框架，适合容器
- **runit**：Void Linux 所用，成熟稳定

### 8.3 实用工具补全
下一阶段建议构建：
1. **bash**：替换 ash，支持完整脚本功能
2. **coreutils**：GNU 标准工具（BusyBox 兼容模式有局限）
3. **util-linux**：fdisk, mount, lsblk 等
4. **dropbear**：SSH 远程管理

## 附录：文件清单

| 文件/目录 | 大小 | 说明 |
|-----------|------|------|
| `/mnt/lfs-riscv/tools/` | ~300MB | 完整交叉工具链（Host 使用） |
| `/mnt/lfs-riscv/rootfs/` | ~2MB | 根文件系统内容 |
| `lfs-musl-riscv64.img` | 256MB | ext4 磁盘镜像（可压缩分发） |
| `arch/riscv/boot/Image` | ~5MB | 内核镜像（无 initramfs） |

**构建时间参考**（AMD Ryzen 5 3500C）：
- 工具链编译：12 分钟
- 内核编译：4 分钟
- BusyBox 编译：30 秒
- 总计：~20 分钟获得可启动系统

```bash
WARNING: Image format was not specified for '/mnt/lfs-riscv/lfs-musl-riscv64.img' and probing guessed raw.
Automatically detecting the format is dangerous for raw images, write operations on block 0 will be restricted.
Specify the 'raw' format explicitly to remove the restrictions.
OpenSBI v1.6
---
/ __ \                  / ____|  _ _   _|
| |  | |_ __   ___ _ __ | (___ | |_) || |
| |  | | '_ \ / _ \ '_ \ ___ |  _ < | |
| |__| | |) |  __/ | | |_) | |) || |
_/| ./ _|| ||/|____/_|
| |
|_|
Platform Name               : riscv-virtio,qemu
Platform Features           : medeleg
Platform HART Count         : 2
Platform IPI Device         : aclint-mswi
Platform Timer Device       : aclint-mtimer @ 10000000Hz
Platform Console Device     : uart8250
Platform HSM Device         : ---
Platform PMU Device         : ---
Platform Reboot Device      : syscon-reboot
Platform Shutdown Device    : syscon-poweroff
Platform Suspend Device     : ---
Platform CPPC Device        : ---
Firmware Base               : 0x80000000
Firmware Size               : 337 KB
Firmware RW Offset          : 0x40000
Firmware RW Size            : 81 KB
Firmware Heap Offset        : 0x4a000
Firmware Heap Size          : 41 KB (total), 2 KB (reserved), 13 KB (used), 25 KB (free)
Firmware Scratch Size       : 4096 B (total), 440 B (used), 3656 B (free)
Runtime SBI Version         : 2.0
Standard SBI Extensions     : ipi,pmu,srst,hsm,rfnc,time,base,legacy,dbcn
Experimental SBI Extensions : sse,fwft,dbtr
Domain0 Name                : root
Domain0 Boot HART           : 0
Domain0 HARTs               : 0*,1*
Domain0 Region00            : 0x0000000000100000-0x0000000000100fff M: (I,R,W) S/U: (R,W)
Domain0 Region01            : 0x0000000010000000-0x0000000010000fff M: (I,R,W) S/U: (R,W)
Domain0 Region02            : 0x0000000002000000-0x000000000200ffff M: (I,R,W) S/U: ()
Domain0 Region03            : 0x0000000080040000-0x000000008005ffff M: (R,W) S/U: ()
Domain0 Region04            : 0x0000000080000000-0x000000008003ffff M: (R,X) S/U: ()
Domain0 Region05            : 0x000000000c400000-0x000000000c5fffff M: (I,R,W) S/U: (R,W)
Domain0 Region06            : 0x000000000c000000-0x000000000c3fffff M: (I,R,W) S/U: (R,W)
Domain0 Region07            : 0x0000000000000000-0xffffffffffffffff M: () S/U: (R,W,X)
Domain0 Next Address        : 0x0000000080200000
Domain0 Next Arg1           : 0x0000000082200000
Domain0 Next Mode           : S-mode
Domain0 SysReset            : yes
Domain0 SysSuspend          : yes
Boot HART ID                : 0
Boot HART Domain            : root
Boot HART Priv Version      : v1.12
Boot HART Base ISA          : rv64imafdch
Boot HART ISA Extensions    : sstc,zicntr,zihpm,zicboz,zicbom,sdtrig,svadu
Boot HART PMP Count         : 16
Boot HART PMP Granularity   : 2 bits
Boot HART PMP Address Bits  : 54
Boot HART MHPM Info         : 16 (0x0007fff8)
Boot HART Debug Triggers    : 2 triggers
Boot HART MIDELEG           : 0x0000000000001666
Boot HART MEDELEG           : 0x0000000000f4b509
[    0.000000] Linux version 6.6.10 (root@morphius) (riscv64-linux-musl-gcc (GCC) 13.2.0, GNU ld (GNU Binutils) 2.42) #1 SMP Wed Jan 28 17:57:02 HKT 2026
[    0.000000] random: crng init done
[    0.000000] Machine model: riscv-virtio,qemu
[    0.000000] SBI specification v2.0 detected
[    0.000000] SBI implementation ID=0x1 Version=0x10006
[    0.000000] SBI TIME extension detected
[    0.000000] SBI IPI extension detected
[    0.000000] SBI RFENCE extension detected
[    0.000000] SBI SRST extension detected
[    0.000000] efi: UEFI not found.
[    0.000000] OF: reserved mem: 0x0000000080000000..0x000000008003ffff (256 KiB) nomap non-reusable mmode_resv1@80000000
[    0.000000] OF: reserved mem: 0x0000000080040000..0x000000008005ffff (128 KiB) nomap non-reusable mmode_resv0@80040000
[    0.000000] Zone ranges:
[    0.000000]   DMA32    [mem 0x0000000080000000-0x000000009fffffff]
[    0.000000]   Normal   empty
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x0000000080000000-0x000000008005ffff]
[    0.000000]   node   0: [mem 0x0000000080060000-0x000000009fffffff]
[    0.000000] Initmem setup node 0 [mem 0x0000000080000000-0x000000009fffffff]
[    0.000000] SBI HSM extension detected
[    0.000000] riscv: base ISA extensions acdfhim
[    0.000000] riscv: ELF capabilities acdfim
[    0.000000] percpu: Embedded 20 pages/cpu s41016 r8192 d32712 u81920
[    0.000000] Kernel command line: root=/dev/vda rw console=ttyS0 init=/init
[    0.000000] Dentry cache hash table entries: 65536 (order: 7, 524288 bytes, linear)
[    0.000000] Inode-cache hash table entries: 32768 (order: 6, 262144 bytes, linear)
[    0.000000] Built 1 zonelists, mobility grouping on.  Total pages: 129024
[    0.000000] mem auto-init: stack:all(zero), heap alloc:off, heap free:off
[    0.000000] Virtual kernel memory layout:
[    0.000000]       fixmap : 0xff1bfffffea00000 - 0xff1bffffff000000   (6144 kB)
[    0.000000]       pci io : 0xff1bffffff000000 - 0xff1c000000000000   (  16 MB)
[    0.000000]      vmemmap : 0xff1c000000000000 - 0xff20000000000000   (1024 TB)
[    0.000000]      vmalloc : 0xff20000000000000 - 0xff60000000000000   (16384 TB)
[    0.000000]      modules : 0xffffffff0157b000 - 0xffffffff80000000   (2026 MB)
[    0.000000]       lowmem : 0xff60000000000000 - 0xff60000020000000   ( 512 MB)
[    0.000000]       kernel : 0xffffffff80000000 - 0xffffffffffffffff   (2047 MB)
[    0.000000] Memory: 475772K/524288K available (9091K kernel code, 4975K rwdata, 4096K rodata, 2200K init, 482K bss, 48516K reserved, 0K cma-reserved)
[    0.000000] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=2, Nodes=1
[    0.000000] rcu: Hierarchical RCU implementation.
[    0.000000] rcu:     RCU restricting CPUs from NR_CPUS=64 to nr_cpu_ids=2.
[    0.000000] rcu:     RCU debug extended QS entry/exit.
[    0.000000]  Tracing variant of Tasks RCU enabled.
[    0.000000] rcu: RCU calculated value of scheduler-enlistment delay is 25 jiffies.
[    0.000000] rcu: Adjusting geometry for rcu_fanout_leaf=16, nr_cpu_ids=2
[    0.000000] NR_IRQS: 64, nr_irqs: 64, preallocated irqs: 0
[    0.000000] riscv-intc: 64 local interrupts mapped
[    0.000000] plic: plic@c000000: mapped 95 interrupts with 2 handlers for 4 contexts.
[    0.000000] riscv: providing IPIs using SBI IPI extension
[    0.000000] rcu: srcu_init: Setting srcu_struct sizes based on contention.
[    0.000000] clocksource: riscv_clocksource: mask: 0xffffffffffffffff max_cycles: 0x24e6a1710, max_idle_ns: 440795202120 ns
[    0.000117] sched_clock: 64 bits at 10MHz, resolution 100ns, wraps every 4398046511100ns
[    0.000296] riscv-timer: Timer interrupt in S-mode is available via sstc extension
[    0.012762] Console: colour dummy device 80x25
[    0.014935] Calibrating delay loop (skipped), value calculated using timer frequency.. 20.00 BogoMIPS (lpj=40000)
[    0.015134] pid_max: default: 32768 minimum: 301
[    0.018415] LSM: initializing lsm=capability,integrity
[    0.021140] Mount-cache hash table entries: 1024 (order: 1, 8192 bytes, linear)
[    0.021222] Mountpoint-cache hash table entries: 1024 (order: 1, 8192 bytes, linear)
[    0.066388] RCU Tasks Trace: Setting shift to 1 and lim to 1 rcu_task_cb_adjust=1.
[    0.067013] riscv: ELF compat mode supported
[    0.067465] ASID allocator using 16 bits (65536 entries)
[    0.069290] rcu: Hierarchical SRCU implementation.
[    0.069356] rcu:     Max phase no-delay instances is 1000.
[    0.073984] EFI services will not be available.
[    0.078240] smp: Bringing up secondary CPUs ...
[    0.110289] cpu1: Ratio of byte access time to unaligned word access is 6.96, unaligned accesses are fast
[    0.121430] smp: Brought up 1 node, 2 CPUs
[    0.151264] devtmpfs: initialized
[    0.165034] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 7645041785100000 ns
[    0.165339] futex hash table entries: 512 (order: 3, 32768 bytes, linear)
[    0.168483] pinctrl core: initialized pinctrl subsystem
[    0.177886] NET: Registered PF_NETLINK/PF_ROUTE protocol family
[    0.185519] DMA: preallocated 128 KiB GFP_KERNEL pool for atomic allocations
[    0.186707] DMA: preallocated 128 KiB GFP_KERNEL|GFP_DMA32 pool for atomic allocations
[    0.190249] audit: initializing netlink subsys (disabled)
[    0.199824] audit: type=2000 audit(0.184:1): state=initialized audit_enabled=0 res=1
[    0.208949] thermal_sys: Registered thermal governor 'step_wise'
[    0.212580] cpuidle: using governor menu
[    0.237969] cpu0: Ratio of byte access time to unaligned word access is 4.87, unaligned accesses are fast
[    0.262134] HugeTLB: registered 2.00 MiB page size, pre-allocated 0 pages
[    0.262188] HugeTLB: 28 KiB vmemmap can be freed for a 2.00 MiB page
[    0.268547] ACPI: Interpreter disabled.
[    0.269217] iommu: Default domain type: Translated
[    0.269263] iommu: DMA domain TLB invalidation policy: strict mode
[    0.272262] SCSI subsystem initialized
[    0.275708] usbcore: registered new interface driver usbfs
[    0.276081] usbcore: registered new interface driver hub
[    0.276303] usbcore: registered new device driver usb
[    0.294689] vgaarb: loaded
[    0.301475] clocksource: Switched to clocksource riscv_clocksource
[    0.304601] pnp: PnP ACPI: disabled
[    0.332467] NET: Registered PF_INET protocol family
[    0.334143] IP idents hash table entries: 8192 (order: 4, 65536 bytes, linear)
[    0.342413] tcp_listen_portaddr_hash hash table entries: 256 (order: 1, 8192 bytes, linear)
[    0.342623] Table-perturb hash table entries: 65536 (order: 6, 262144 bytes, linear)
[    0.342706] TCP established hash table entries: 4096 (order: 3, 32768 bytes, linear)
[    0.343075] TCP bind hash table entries: 4096 (order: 6, 262144 bytes, linear)
[    0.345415] TCP: Hash tables configured (established 4096 bind 4096)
[    0.347340] UDP hash table entries: 256 (order: 2, 24576 bytes, linear)
[    0.347940] UDP-Lite hash table entries: 256 (order: 2, 24576 bytes, linear)
[    0.349865] NET: Registered PF_UNIX/PF_LOCAL protocol family
[    0.357416] RPC: Registered named UNIX socket transport module.
[    0.357517] RPC: Registered udp transport module.
[    0.357534] RPC: Registered tcp transport module.
[    0.357548] RPC: Registered tcp-with-tls transport module.
[    0.357563] RPC: Registered tcp NFSv4.1 backchannel transport module.
[    0.357801] PCI: CLS 0 bytes, default 64
[    0.363371] workingset: timestamp_bits=46 max_order=17 bucket_order=0
[    0.376648] NFS: Registering the id_resolver key type
[    0.378302] Key type id_resolver registered
[    0.378366] Key type id_legacy registered
[    0.378850] nfs4filelayout_init: NFSv4 File Layout Driver Registering...
[    0.379018] nfs4flexfilelayout_init: NFSv4 Flexfile Layout Driver Registering...
[    0.380490] 9p: Installing v9fs 9p2000 file system support
[    0.384083] NET: Registered PF_ALG protocol family
[    0.384636] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 246)
[    0.384827] io scheduler mq-deadline registered
[    0.384933] io scheduler kyber registered
[    0.385104] io scheduler bfq registered
[    0.392521] pci-host-generic 30000000.pci: host bridge /soc/pci@30000000 ranges:
[    0.393681] pci-host-generic 30000000.pci:       IO 0x0003000000..0x000300ffff -> 0x0000000000
[    0.394319] pci-host-generic 30000000.pci:      MEM 0x0040000000..0x007fffffff -> 0x0040000000
[    0.394454] pci-host-generic 30000000.pci:      MEM 0x0400000000..0x07ffffffff -> 0x0400000000
[    0.395401] pci-host-generic 30000000.pci: Memory resource size exceeds max for 32 bits
[    0.396357] pci-host-generic 30000000.pci: ECAM at [mem 0x30000000-0x3fffffff] for [bus 00-ff]
[    0.398593] pci-host-generic 30000000.pci: PCI host bridge to bus 0000:00
[    0.398940] pci_bus 0000:00: root bus resource [bus 00-ff]
[    0.399060] pci_bus 0000:00: root bus resource [io  0x0000-0xffff]
[    0.399121] pci_bus 0000:00: root bus resource [mem 0x40000000-0x7fffffff]
[    0.399141] pci_bus 0000:00: root bus resource [mem 0x400000000-0x7ffffffff]
[    0.401288] pci 0000:00:00.0: [1b36:0008] type 00 class 0x060000
[    0.406301] pci 0000:00:01.0: [1af4:1001] type 00 class 0x010000
[    0.406620] pci 0000:00:01.0: reg 0x10: [io  0x0000-0x007f]
[    0.406704] pci 0000:00:01.0: reg 0x14: [mem 0x00000000-0x00000fff]
[    0.406823] pci 0000:00:01.0: reg 0x20: [mem 0x00000000-0x00003fff 64bit pref]
[    0.410041] pci 0000:00:01.0: BAR 4: assigned [mem 0x400000000-0x400003fff 64bit pref]
[    0.410396] pci 0000:00:01.0: BAR 1: assigned [mem 0x40000000-0x40000fff]
[    0.410454] pci 0000:00:01.0: BAR 0: assigned [io  0x0080-0x00ff]
[    0.424163] virtio-pci 0000:00:01.0: enabling device (0000 -> 0003)
[    0.550396] Serial: 8250/16550 driver, 4 ports, IRQ sharing disabled
[    0.566508] printk: console [ttyS0] disabled
[    0.571187] 10000000.serial: ttyS0 at MMIO 0x10000000 (irq = 13, base_baud = 230400) is a 16550A
[    0.573409] printk: console [ttyS0] enabled
[    0.631046] SuperH (H)SCI(F) driver initialized
[    0.659234] loop: module loaded
[    0.661397] virtio_blk virtio0: 2/0/0 default/read/poll queues
[    0.669323] virtio_blk virtio0: [vda] 524288 512-byte logical blocks (268 MB/256 MiB)
[    0.706599] e1000e: Intel(R) PRO/1000 Network Driver
[    0.706998] e1000e: Copyright(c) 1999 - 2015 Intel Corporation.
[    0.713782] usbcore: registered new interface driver uas
[    0.714878] usbcore: registered new interface driver usb-storage
[    0.717657] mousedev: PS/2 mouse device common for all mice
[    0.723970] goldfish_rtc 101000.rtc: registered as rtc0
[    0.725172] goldfish_rtc 101000.rtc: setting system clock to 2026-01-28T17:06:02 UTC (1769619962)
[    0.730863] syscon-poweroff poweroff: pm_power_off already claimed for sbi_srst_power_off
[    0.732214] syscon-poweroff: probe of poweroff failed with error -16
[    0.735239] sdhci: Secure Digital Host Controller Interface driver
[    0.735821] sdhci: Copyright(c) Pierre Ossman
[    0.736774] sdhci-pltfm: SDHCI platform and OF driver helper
[    0.738186] usbcore: registered new interface driver usbhid
[    0.738577] usbhid: USB HID core driver
[    0.739511] riscv-pmu-sbi: SBI PMU extension is available
[    0.740708] riscv-pmu-sbi: 16 firmware and 18 hardware counters
[    0.741170] riscv-pmu-sbi: Perf sampling/filtering is not supported as sscof extension is not available
[    0.747342] NET: Registered PF_INET6 protocol family
[    0.760991] Segment Routing with IPv6
[    0.761573] In-situ OAM (IOAM) with IPv6
[    0.762547] sit: IPv6, IPv4 and MPLS over IPv4 tunneling driver
[    0.767846] NET: Registered PF_PACKET protocol family
[    0.770201] 9pnet: Installing 9P2000 support
[    0.771001] Key type dns_resolver registered
[    0.840946] debug_vm_pgtable: [debug_vm_pgtable         ]: Validating architecture page table helpers
[    0.852850] clk: Disabling unused clocks
[    0.959240] EXT4-fs (vda): recovery complete
[    0.962433] EXT4-fs (vda): mounted filesystem c212a8c4-ebe9-4bce-bea8-33575ebb6790 r/w with ordered data mode. Quota mode: disabled.
[    0.964024] VFS: Mounted root (ext4 filesystem) on device 254:0.
[    0.966508] devtmpfs: mounted
[    1.030048] Freeing unused kernel image (initmem) memory: 2200K
[    1.036439] Run /init as init process
[*] LFS RISC-V64 (musl) booted
[*] Static BusyBox
[*] Architecture: riscv64
/bin/sh: can't access tty; job control turned off
~ # ps
PID   USER     TIME  COMMAND
1 0         0:00 /bin/sh
2 0         0:00 [kthreadd]
3 0         0:00 [pool_workqueue_]
4 0         0:00 [kworker/R-rcu_g]
5 0         0:00 [kworker/R-rcu_p]
6 0         0:00 [kworker/R-slub_]
7 0         0:00 [kworker/R-netns]
8 0         0:00 [kworker/0:0-pm]
9 0         0:00 [kworker/0:0H]
10 0         0:00 [kworker/0:1]
11 0         0:00 [kworker/u4:0]
12 0         0:00 [kworker/R-mm_pe]
13 0         0:00 [rcu_tasks_trace]
14 0         0:00 [ksoftirqd/0]
15 0         0:00 [rcu_sched]
16 0         0:00 [migration/0]
17 0         0:00 [cpuhp/0]
18 0         0:00 [cpuhp/1]
19 0         0:00 [migration/1]
20 0         0:00 [ksoftirqd/1]
21 0         0:00 [kworker/1:0-eve]
22 0         0:00 [kworker/1:0H-ev]
23 0         0:00 [kworker/u5:0-ev]
24 0         0:00 [kworker/u6:0-wr]
25 0         0:00 [kdevtmpfs]
26 0         0:00 [kworker/R-inet_]
27 0         0:00 [kworker/u5:1-ev]
28 0         0:00 [kauditd]
29 0         0:00 [kworker/1:1-eve]
30 0         0:00 [khungtaskd]
31 0         0:00 [oom_reaper]
32 0         0:00 [kworker/R-write]
33 0         0:00 [kcompactd0]
34 0         0:00 [kworker/R-kbloc]
35 0         0:00 [kworker/R-ata_s]
36 0         0:00 [watchdogd]
37 0         0:00 [kworker/R-rpcio]
38 0         0:00 [kworker/1:1H-kb]
39 0         0:00 [kworker/R-xprti]
40 0         0:00 [kswapd0]
41 0         0:00 [kworker/u6:1]
42 0         0:00 [kworker/R-nfsio]
43 0         0:00 [kworker/R-uas]
44 0         0:00 [kworker/R-mld]
45 0         0:00 [kworker/R-ipv6_]
46 0         0:00 [jbd2/vda-8]
47 0         0:00 [kworker/R-ext4-]
53 0         0:00 [kworker/u5:2-ev]
54 0         0:00 ps
~ # uname -a
Linux (none) 6.6.10 #1 SMP Wed Jan 28 17:57:02 HKT 2026 riscv64 GNU/Linux

```

---

**结语**  
此系统展示了 RISC-V 生态的成熟度：从开源工具链到 QEMU 仿真，再到 musl 的极简设计，构建一个可工作的 64 位 Linux 环境已无需痛Deal复杂的 glibc 交叉编译。这为后续内核开发、容器基础镜像或嵌入式固件提供了干净的起点。
