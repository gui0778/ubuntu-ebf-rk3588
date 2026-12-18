# ubuntu-ebf-rk3588 项目指南

本仓库为 LubanCat 开发板构建 **Ubuntu 22.04（Jammy）ARM64 系统镜像**。它把 Rockchip Linux 6.1.172 内核、U-Boot、Ubuntu 根文件系统和板载硬件所需的驱动、固件及配置组合起来，输出服务器版和桌面版镜像。

理解这个项目的关键是区分两个阶段。**构建时按芯片系列选通用镜像，启动时由 U-Boot 识别具体板型。** 例如，LubanCat 5 和 5 V2 共用 RK3588 镜像，启动时各自加载不同的 Linux 设备树和外设配置。

本文依据 `22.04-panfrost` 分支（`87e4cfc87`）的源码和脚本整理。安装依赖、写入启动介质的说明见 [README.md](README.md)。

## 1. 目录速览

```text
ubuntu-ebf-rk3588/
├── build.sh                 构建入口，解析参数、读取目标、调度脚本
├── config/
│   ├── boards/              按芯片系列定义构建目标和镜像定制函数
│   └── uEnv/                每款板的主设备树名称和可选外设清单
├── scripts/                 编译、制作根文件系统、装配和压缩镜像
├── kernel-6.1/              Linux 内核源码、驱动、设备树和内核配置
├── u-boot/                  引导程序源码、板型识别和设备树插件加载逻辑
├── packages/                ARM64 预编译包、U-Boot 打包规则和启动固件
├── overlay/                 准备放入 Ubuntu 系统的配置、服务、工具和图片
├── README.md                项目概述、安装和编译说明
├── LICENSE                  仓库根目录的许可证
├── .gitattributes           指定 .deb 等文件使用 Git LFS
├── .gitignore               忽略构建目录、镜像和中间软件包
├── build/                   构建时生成，存放源码副本、缓存、日志和中间产物
└── images/                  打包时生成，存放压缩镜像和校验文件
```

初次阅读建议从 [build.sh](build.sh) 的 `build_board()` 开始。它展示了各阶段的依赖关系。要定位某个外设，先看对应的 [uEnv 配置](config/uEnv/)，再沿文件名查找内核中的设备树源码。

## 2. 构建目标与具体板型

`build.sh` 从 [config/boards/](config/boards/) 下的 `*.conf` 文件名获取合法目标。当前只有 [lubancat-generic-rk3576](config/boards/lubancat-generic-rk3576.conf) 和 [lubancat-generic-rk3588](config/boards/lubancat-generic-rk3588.conf) 两个目标。README 中的 `-b lubancat-4` 示例与当前分支不符，会触发 `unsupported board`。LubanCat 4 应使用 `-b lubancat-generic-rk3588`。

| 构建目标 | 板型配置 | Linux 主设备树（DTB） |
| --- | --- | --- |
| `lubancat-generic-rk3576` | [lubancat-3.uEnv](config/uEnv/lubancat-3.uEnv) | `rk3576-lubancat-3.dtb` |
| `lubancat-generic-rk3576` | [lubancat-3io.uEnv](config/uEnv/lubancat-3io.uEnv) | `rk3576-lubancat-3io.dtb` |
| `lubancat-generic-rk3588` | [lubancat-4.uEnv](config/uEnv/lubancat-4.uEnv) | `rk3588s-lubancat-4-v1.dtb` |
| `lubancat-generic-rk3588` | [lubancat-4io.uEnv](config/uEnv/lubancat-4io.uEnv) | `rk3588s-lubancat-4io.dtb` |
| `lubancat-generic-rk3588` | [lubancat-5.uEnv](config/uEnv/lubancat-5.uEnv) | `rk3588-lubancat-5.dtb` |
| `lubancat-generic-rk3588` | [lubancat-5-v2.uEnv](config/uEnv/lubancat-5-v2.uEnv) | `rk3588-lubancat-5-v2.dtb` |
| `lubancat-generic-rk3588` | [lubancat-5io.uEnv](config/uEnv/lubancat-5io.uEnv) | `rk3588-lubancat-5io.dtb` |

每个 `.conf` 都由 Bash 加载。`BOARD_NAME` 用于菜单显示，`UBOOT_PACKAGE` 指向打包目录，`UBOOT_DEB_NAME` 用于查找生成的包，`OVERLAY_PREFIX` 用于匹配相机引擎包和检查通用 DTB。配置中的 `config_image_hook__<目标名>` 还负责写入音频设备命名规则并启用 ALSA 初始化服务。

## 3. 从源码到镜像

```text
build.sh
├── build-kernel.sh     →  内核包、头文件包
├── build-u-boot.sh     →  引导程序包
├── build-rootfs.sh     →  服务器版或桌面版基础根文件系统
└── config-image.sh     ←  以上三项产物、芯片配置、相机包和固件
    └── build-image.sh  ←  启动脚本和各板 uEnv
        └── images/     →  压缩镜像和 SHA-256 校验文件
```

`build.sh` 依次检查或生成前三项产物。`config-image.sh` 针对每个选定的版本装配根文件系统，并调用 `build-image.sh` 生成镜像。

| 脚本 | 主要工作 | 产物 |
| --- | --- | --- |
| [build-kernel.sh](scripts/build-kernel.sh) | 将内核复制到 `build/linux-rockchip/`，加载 `rockchip_linux_defconfig`，用 ARM64 工具链执行 `bindeb-pkg` | `build/linux-image-*.deb`、`build/linux-headers-*.deb` |
| [build-u-boot.sh](scripts/build-u-boot.sh) | 合并 U-Boot 源码和对应的 `debian/` 目录，调用 `dpkg-buildpackage` | `build/u-boot-lubancat-generic-*.deb` |
| [build-rootfs.sh](scripts/build-rootfs.sh) | 用 `debootstrap` 创建 Jammy 根文件系统，在 `chroot` 中安装软件、创建用户、配置服务 | `build/ubuntu-22.04-<版本>-arm64.rootfs.tar.xz` |
| [config-image.sh](scripts/config-image.sh) | 解开基础归档，执行配置钩子，安装 U-Boot、内核、头文件和 RKAIQ，复制 Mali 固件，更新 initramfs | 带目标名的临时 `.rootfs.tar`，制镜完成后删除 |
| [build-image.sh](scripts/build-image.sh) | 将镜像文件挂为 loop 设备，分区、写入引导程序、生成启动配置，最后压缩并校验 | `images/*.img.xz`、`images/*.img.xz.sha256` |

**服务器版和桌面版共用基础系统。** 公共部分包含 Ubuntu Server、SSH、NetworkManager、中文区域设置、上海时区、2 GiB 交换文件及板载工具。服务器版在这一阶段归档，制镜时另加 cloud-init 的 `meta-data` 和 `network-config`。桌面版继续安装 GNOME、GDM3、中文语言包、Mesa、Chromium 和 MPV，启用 Wayland，并移除 cloud-init。

## 4. 各模块如何配合

### 内核与设备树

- [rockchip_linux_defconfig](kernel-6.1/arch/arm64/configs/rockchip_linux_defconfig) 同时启用 RK3576 和 RK3588。两个目标共用内核包。
- [rockchip/](kernel-6.1/arch/arm64/boot/dts/rockchip/) 下的 `.dts` 描述具体板卡，`.dtsi` 提供可复用的硬件定义。[Makefile](kernel-6.1/arch/arm64/boot/dts/rockchip/Makefile) 列出要编译的主设备树。
- [rockchip/overlay/](kernel-6.1/arch/arm64/boot/dts/rockchip/overlay/) 下的设备树插件编译成 `.dtbo`，可单独启用 UART、I²C、SPI、显示屏或摄像头。新增插件还要登记到该目录的 [Makefile](kernel-6.1/arch/arm64/boot/dts/rockchip/overlay/Makefile)。
- 驱动可按硬件查找。显示和 GPU 在 [drivers/gpu/drm/](kernel-6.1/drivers/gpu/drm/)，视频编解码在 [drivers/video/rockchip/mpp/](kernel-6.1/drivers/video/rockchip/mpp/)，相机采集和 ISP 在 [drivers/media/platform/rockchip/](kernel-6.1/drivers/media/platform/rockchip/)。

### U-Boot 与本地软件包

[U-Boot 配置](u-boot/configs/) 中的 `lubancat-generic-*_defconfig` 选择引导程序自身使用的[设备树](u-boot/arch/arm/dts/)。传给 Linux 的 DTB 由内核工程生成。排查板型识别问题时看 U-Boot，排查 Linux 启动后的硬件描述时看内核设备树。

| 目录 | 作用 |
| --- | --- |
| [packages/u-boot-lubancat-rk3576/](packages/u-boot-lubancat-rk3576/) 和 [packages/u-boot-lubancat-rk3588/](packages/u-boot-lubancat-rk3588/) | `debian/targets.mk` 选择目标和 DDR、BL31、BL32 固件，`debian/rules` 生成并打包 `idbloader.img`、`u-boot.itb`、`rkspi_loader.img` |
| [packages/arm64/](packages/arm64/) | 两个版本共用的预编译包，包括 Rockchip MPP、RGA、FFmpeg、GStreamer 和 V4L 工具 |
| [packages/camera/](packages/camera/) | 制镜时按芯片系列选择 RKAIQ 相机引擎 |
| [packages/mesa/](packages/mesa/) | 桌面版 Mesa 26.2.3，提供 Panfrost 和 PanVK，环境变量见 [mesa-26.2.3.environment](overlay/etc/mesa-26.2.3.environment) |
| [packages/chromium-rkmpp/](packages/chromium-rkmpp/) | 桌面版 Chromium 及其配套软件包 |

### Ubuntu 系统定制

根目录的 [overlay/](overlay/) 存放用户空间文件。它与内核的设备树插件目录用途不同。构建脚本按需复制文件，**只把新文件放进 `overlay/` 不会自动装入镜像**。

| 路径 | 功能 |
| --- | --- |
| `overlay/etc/` | 网络、udev 权限、GDM、MPV、桌面偏好和 initramfs 更新配置 |
| `overlay/usr/lib/systemd/system/`、`overlay/usr/lib/scripts/` | 启动分区挂载、网卡 MAC 初始化、CPU/GPU 性能策略、音频初始化 |
| `overlay/usr/local/bin/` | `ebf-config` 查看设备树和硬件状态，`mac-lookup` 查询或管理网卡 MAC |
| `overlay/usr/share/` | ALSA、PulseAudio 配置及 initramfs 中的文件系统检查、蓝牙和 USB 支持 |
| `overlay/boot/firmware/`、`overlay/*.png` | 服务器版初始化数据、桌面版壁纸和启动图标 |

## 5. 镜像布局与开机过程

[build-image.sh](scripts/build-image.sh) 创建 GPT 分区表。首个分区从 16 MiB 开始，前方预留引导空间，常规路径把 `idbloader.img` 和 `u-boot.itb` 分别写到 32 KiB 和 8 MiB 偏移处。

| 分区 | 格式与范围 | 运行时挂载点 | 内容 |
| --- | --- | --- | --- |
| 1 · `system-boot` | ext4，16–528 MiB，共 512 MiB | `/boot/firmware` | `boot.scr`、`vmlinuz`、`initrd.img`、`dtbs/rockchip/`、`dtb/overlay/`、`uEnv/` |
| 2 · `writable` | ext4，从 528 MiB 到镜像末尾 | `/` | Ubuntu 根文件系统、用户数据和 `/swapfile` |

1. **识别板型。** [RK3576](u-boot/board/rockchip/evb_rk3576/evb_rk3576.c) 和 [RK3588](u-boot/board/rockchip/evb_rk3588/evb_rk3588.c) 的 U-Boot 代码读取 ADC 通道 2、3，在 `lubancat_variants` 表中匹配板型，设置 `lubancat_fdtfile` 和 `lubancat_uenv`。
2. **读取配置。** 制镜时，脚本给每份 `.uEnv` 加上公共启动参数，写成 `uEnv/uEnv-<板型>.txt`。启动时，`boot.scr` 优先读取对应文件，未读到时尝试 `ubuntuEnv.txt`。若 U-Boot 已选定主 DTB，它会覆盖文件中的 `fdtfile`。
3. **加载外设和内核。** [dtoverlay 命令](u-boot/cmd/dtoverlay.c) 逐行应用未注释的插件。任一插件失败，启动脚本会重新加载原始主 DTB，之前成功应用的插件也会失效。随后脚本把板型配置和 DTB 名写入设备树的 `/chosen`，加载内核和 initrd。
4. **挂载启动分区。** Linux 启动后，[lubancat-mount-boot](overlay/usr/local/sbin/lubancat-mount-boot) 根据内核参数 `lubancat.bootdev` 或根分区所在磁盘找到第一个分区。[board-detect.sh](overlay/usr/lib/scripts/board-detect.sh) 设置稳定的以太网 MAC、记录芯片 ID，并将 `/boot/firmware/ubuntuEnv.txt` 链接到当前板型配置。

### 在 LubanCat 5 上启用 UART3

在 [lubancat-5.uEnv](config/uEnv/lubancat-5.uEnv) 中找到下面一行并去掉行首的 `#`，重新制作镜像即可改变默认配置。若只调试已启动的板子，可以直接修改板上的 `/boot/firmware/uEnv/uEnv-lubancat-5.txt` 并重启。

```ini
dtoverlay=/dtb/overlay/rk3588-lubancat-uart3-m0-overlay.dtbo
```

对应的[插件源码](kernel-6.1/arch/arm64/boot/dts/rockchip/overlay/rk3588-lubancat-uart3-m0-overlay.dts) 启用 `uart3` 并选择 `uart3m0_xfer` 引脚组。启用前应核对引脚复用关系。若重启后多个外设同时失效，可在 U-Boot 串口日志中查看 `dtoverlay:` 的失败计数和文件路径。

## 6. 构建、缓存与排查

完整制镜需要 Linux 主机、root 权限、网络连接及 loop 设备。先按 [README 的编译说明](README.md#编译) 安装依赖并拉取 Git LFS 文件。x86_64 主机还需启用 `qemu-aarch64` 的 binfmt 支持，ARM64 主机可原生创建根文件系统。

```bash
# 交互选择并保存到 build/.board，然后构建该系列的两个版本
sudo ./build.sh config
sudo ./build.sh all

# 或直接指定本次目标和版本，无需预先执行 config
sudo ./build.sh -b lubancat-generic-rk3588 desktop
sudo ./build.sh -b lubancat-generic-rk3576 server
```

构建日志位于 `build/logs/build-<时间戳>.log`。以 RK3588 桌面版为例，最终文件为 `images/ubuntu-22.04-desktop-arm64-lubancat-generic-rk3588.img.xz`，同目录还有追加 `.sha256` 后缀的校验文件。

### 如何重新构建 rootfs

修改默认账户、预装软件或桌面壁纸后，需要重新生成对应版本的基础 rootfs。构建脚本按归档文件是否存在判断缓存。以下命令在 **Ubuntu 构建主机的项目根目录**执行。先确认修改已同步到该主机，并等正在运行的构建结束，因为各版本共用 `build/rootfs/` 工作目录。

**重建可烧录的 RK3588 桌面镜像**，只需删除桌面版归档并重新制镜。已有的内核包和 U-Boot 包会被复用。

```bash
sudo rm -f -- build/ubuntu-22.04-desktop-arm64.rootfs.tar.xz &&
sudo ./build.sh -b lubancat-generic-rk3588 desktop
```

完成后，基础归档位于 `build/ubuntu-22.04-desktop-arm64.rootfs.tar.xz`，可烧录镜像位于 `images/ubuntu-22.04-desktop-arm64-lubancat-generic-rk3588.img.xz`。

**重建服务器镜像**时，使用服务器版自己的缓存和构建参数。默认账户等共用设置若要在两个版本都生效，请依次重建这两个版本。

```bash
sudo rm -f -- build/ubuntu-22.04-server-arm64.rootfs.tar.xz &&
sudo ./build.sh -b lubancat-generic-rk3588 server
```

**只需要基础 rootfs 归档**时，可以直接调用 [build-rootfs.sh](scripts/build-rootfs.sh)。例如，仅重建桌面版归档可执行以下命令。服务器版则使用 `server` 对应的归档路径，并将环境变量改为 `SERVER_ONLY=Y`。

```bash
sudo rm -f -- build/ubuntu-22.04-desktop-arm64.rootfs.tar.xz &&
sudo env DESKTOP_ONLY=Y ./scripts/build-rootfs.sh
```

**验证默认账户**可直接读取归档中的 `/etc/passwd`。以下命令用于桌面版，服务器版将文件名中的 `desktop` 改为 `server`。输出以 `tcy:` 开头且包含 `/home/tcy:/bin/bash`，即表示新账户已写入该归档。

```bash
tar -xJOf build/ubuntu-22.04-desktop-arm64.rootfs.tar.xz ./etc/passwd | grep '^tcy:'
```

### 内核配置阶段出现 `flex: not found`

首次执行 `sudo ./build.sh all` 时，`find` 可能先提示找不到 `build/linux-image-*.deb`。这表示尚无可复用的内核包，脚本会接着编译内核。若随后看到下面两行，失败点在 `rockchip_linux_defconfig` 阶段：构建主机缺少 `flex`，无法生成 Kconfig 的词法分析器。

```text
  LEX     scripts/kconfig/lexer.lex.c
/bin/sh: 1: flex: not found
```

在运行 `build.sh` 的 Ubuntu 主机上，从项目根目录执行以下命令，补齐 Kconfig 所需的 `flex` 和 `bison` 后重试。脚本会沿用 `build/.board` 中已保存的板型，此次重试无需执行 `clean` 或重新选板。

```bash
sudo apt-get update &&
sudo apt-get install -y flex bison &&
sudo ./build.sh all
```

### 内核配置阶段找不到 `aarch64-linux-gnu-gcc`

如果日志已出现 `HOSTLD scripts/kconfig/conf`，随后报告 `C compiler 'aarch64-linux-gnu-gcc' not found`，说明主机上的 Kconfig 工具已编译完成，但脚本找不到用于构建 ARM64 内核的 GCC。[内核构建脚本](scripts/build-kernel.sh) 显式设置了 `CROSS_COMPILE=aarch64-linux-gnu-`。对应的 Ubuntu 安装包名为 `gcc-aarch64-linux-gnu`。

在 Ubuntu 构建主机的项目根目录执行以下命令。验证命令应输出 `aarch64-linux-gnu`，随后构建会沿用已保存的板型。

```bash
sudo apt-get update &&
sudo apt-get install -y gcc-aarch64-linux-gnu &&
aarch64-linux-gnu-gcc -dumpmachine &&
sudo ./build.sh all
```

### 修改源码后的缓存处理

**`all` 会复用已有产物。** 脚本主要按文件是否存在判断缓存，修改源码后应按改动范围决定重建哪些部分。

| 改动 | 如何让改动生效 |
| --- | --- |
| 只改 `config/uEnv/*.uEnv` 或 `scripts/build-image.sh` | 重新执行对应版本的镜像构建，已有内核包和基础 rootfs 可复用 |
| 改内核驱动、配置、DTS 或设备树插件源码 | 先执行 `sudo ./build.sh kernel`，再构建镜像。多个版本的包并存时，脚本按文件名排序取最后一个 |
| 改 U-Boot 源码或 `debian/` 打包规则 | `uboot` 只在工作目录不存在时复制源码。先清理旧的 `build/u-boot-lubancat-rk*/` 对应副本，再执行 `sudo ./build.sh uboot` 和镜像构建 |
| 改基础软件、桌面包或由 `build-rootfs.sh` 复制的文件 | 清理相应的 `build/ubuntu-22.04-<版本>-arm64.rootfs.tar.xz` 缓存，再构建该版本 |
| 改相机包、音频配置钩子或 `config-image.sh` | 重新构建镜像，脚本会再次解包基础 rootfs 并应用定制 |

以上省略 `-b` 的命令使用已保存的目标。`sudo ./build.sh clean` 会删除整个 `build/` 及其中的日志和缓存，若已有目标则重写 `build/.board`。它会保留 `images/` 中的镜像。
