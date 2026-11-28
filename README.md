# Actions-ImmortalWrt-Qmodem

[![Build](https://github.com/liuhrme/Actions-ImmortalWrt-Qmodem/actions/workflows/build.yml/badge.svg)](https://github.com/liuhrme/Actions-ImmortalWrt-Qmodem/actions/workflows/build.yml)

基于 ImmortalWrt **v24.10.6** 的 x86_64 精简固件，使用 **QModem stable v3.3.0 + 旧版 Lua 界面**，内置 **KVM + QEMU / 32 位兼容 / Open-Box 运行依赖**，通过 GitHub Actions 云端编译并输出 EFI 镜像。

> ## AI 构建声明
>
> **本仓库的固件配置（`.config`）、feeds 锁定、GitHub Actions 工作流和本文档均由 AI 助手（Qoder）生成。**
>
> - 构建配置来自对同一套 ImmortalWrt v24.10.6 环境的实际编译验证，QModem 部分参照仓库所有者旧项目 `Actions-ImmortalWrt_5G_modem` 的选择。
> - AI 生成的内容可能存在疏漏；固件未在所有硬件组合上实机验证，尤其是蜂窝模组拨号与短信功能。
> - 使用前请自行核对配置、备份数据，并对刷机风险负责。

---

## 1. 固件概览

| 项目 | 内容 |
| --- | --- |
| 基础版本 | ImmortalWrt v24.10.6（OpenWrt 24.10，Linux 6.6，opkg） |
| 目标平台 | x86_64 Generic，ext4 根文件系统 |
| 镜像类型 | `ext4-combined-efi`，EFI + BIOS 混合可启动 |
| 内核分区 | 32 MiB |
| 根分区 | 1024 MiB（1G） |
| 32 位支持 | 已开启内核 `IA32_EMULATION`（经目标内核补丁），可运行 32 位（i386）程序与 Docker 容器 |
| 虚拟化 | KVM（Intel / AMD）+ vhost-net + QEMU 9.1.3（`qemu-system-x86_64`），可直接创建/运行虚拟机 |
| 默认主题 | Argon 2.4.3（首次启动自动设为默认） |
| 包管理 | opkg |
| 系统语言 | 简体中文（基础界面 + 所选应用） |

### 预装组件

| 组件 | 说明 |
| --- | --- |
| **QModem stable v3.3.0** | 蜂窝模组管理与拨号，旧版 Lua 界面（`luci-app-qmodem`） |
| QModem SMS | `luci-app-qmodem-sms` + `sms-forwarder`，短信收发与转发 |
| **KVM + QEMU** | `kmod-kvm-x86` / `kmod-kvm-intel` / `kmod-kvm-amd` + `kmod-vhost-net`；`qemu-x86_64-softmmu`（提供 `qemu-system-x86_64`）、`qemu-img`、`qemu-bridge-helper` |
| **32 位兼容** | 内核 `IA32_EMULATION`，Docker 可直接运行 i386 镜像 |
| **Open-Box 运行依赖** | `kmod-tun`、`kmod-nft-queue`、`kmod-nft-nat`、`kmod-veth`、`ip-full`、`ca-bundle` |
| **dockerman（旧版 Lua）0.5.26** | 顶级「Docker」菜单，非 JS 版本 |
| samba4 | SMB 文件共享 |
| frpc | FRP 客户端 |
| argon 主题 | 默认 LuCI 主题 |

### 关于 Open-Box

**Open-Box 本体没有预装**。它是闭源专有软件，其许可证明确禁止把自有程序重新打包进固件镜像分发，因此本仓库只预装它运行所需的依赖。刷机后执行官方安装命令即可，详见 [5.3 节](#53-kvm32-位与-open-box)。

### 刻意未包含

- `daed` / `luci-app-daed` 及相关 BTF、eBPF 内核选项（本版已整体移除）
- Open-Box 二进制本体（许可证禁止重新打包，刷机后按官方脚本安装）
- `luci-app-qmodem-next`（JS 主界面）——与旧版主界面互斥，本固件只保留旧版
- `luci-app-qmodem-mwan` / `-ttl` / `-ttlfw4` / `-uplink` / `-voip` / `-monitor`
- `luci-app-openclash`
- `autocore` / `lm-sensors` / `libsensors`（lm-sensors 上游补丁在 GNU make 下失败）

---

## 2. 目录结构

```text
.
├── .config                     # 固件配置（可直接用于 make defconfig）
├── feeds.conf.default          # 锁定的 feed 提交，含 QModem stable
├── patches/                    # 目标内核补丁（开启 IA32 32 位兼容）
├── .github/workflows/build.yml # GitHub Actions 构建流程
├── .gitignore
└── README.md
```

---

## 3. 使用 GitHub Actions 构建

1. Fork 本仓库（或直接使用本仓库的 Actions）。
2. 打开 **Actions → Build ImmortalWrt 24.10.6 (QModem, KVM+QEMU, 32-bit) → Run workflow**。
3. 保持默认版本 `v24.10.6`，点击运行。
4. 首次全量编译在 4 核 GitHub Runner 上实测约 **2 小时**（含工具链、内核、Docker、KVM/QEMU、QModem；不同 Runner 负载会有浮动）。
5. 构建成功后会自动创建 GitHub Release（tag 形如 `v24.10.6-qmodem-kvm-r<run_number>`），并标记为 Latest；可直接从 [Releases](https://github.com/liuhrme/Actions-ImmortalWrt-Qmodem/releases/latest) 下载固件。
6. 该次运行页面的 artifact（`immortalwrt-v24.10.6-qmodem-kvm-efi`）同样保留 30 天，内含：
   - `immortalwrt-x86-64-generic-ext4-combined-efi.img.gz`
   - `sha256sums`
   - `*.manifest`
   - `config.buildinfo` / `version.buildinfo`
   - `build.log`（失败时另含 `logs/` 下的软件包编译日志）

> Release 与 artifact 上传使用仓库自带的 `GITHUB_TOKEN`，工作流已声明 `contents: write` 权限，无需额外配置 Secret。

> Runner 默认磁盘较小，工作流第一步会清理 Android SDK、.NET、CodeQL、hostedtoolcache 等目录以腾出空间，这是正常操作。
> 工作流设置了 350 分钟超时，低于 GitHub 单任务 6 小时上限。
> 构建步骤启用了 `pipefail`，`make` 失败会直接让任务失败，不会出现"日志报错但任务显示成功"的假成功。

### 3.1 最近一次成功构建

| 项目 | 内容 |
| --- | --- |
| Release | [v24.10.6-qmodem-kvm-r11](https://github.com/liuhrme/Actions-ImmortalWrt-Qmodem/releases/tag/v24.10.6-qmodem-kvm-r11)（Latest） |
| Actions Run | [46115013037](https://github.com/liuhrme/Actions-ImmortalWrt-Qmodem/actions/runs/46115013037) |
| 结果 | 成功（约 1 小时 20 分），自动发布到 Releases |
| 镜像 | `immortalwrt-x86-64-generic-ext4-combined-efi.img.gz`（149 MB） |
| SHA-256 | `fe697921a722be7ee8fa33d3b23c948d6c77a510557144ca79a635b78e9e4b99` |

产物校验结果：

- GPT 分区：32 MiB FAT16 `kernel` 分区 + 1024 MiB ext4 `rootfs` 分区，另含 BIOS boot 分区（EFI/BIOS 混合启动）
- 内核配置：`CONFIG_IA32_EMULATION=y`、`CONFIG_COMPAT=y`、`CONFIG_ARCH_MMAP_RND_COMPAT_BITS=8`、`CONFIG_KVM=m`、`CONFIG_KVM_INTEL=m`、`CONFIG_KVM_AMD=m`、`CONFIG_VHOST_NET=m`
- 包清单包含 `qmodem 3.3.0`、`luci-app-qmodem`、`luci-app-qmodem-sms`、`sms-forwarder`、`kmod-kvm-x86/intel/amd`、`kmod-vhost-net`、`qemu-x86_64-softmmu`、`qemu-img`、`qemu-bridge-helper`、`kmod-nft-queue`、`kmod-nft-nat`、`kmod-veth`、`ip-full`，且不含 `daed`
- `gzip -t` 报 `trailing garbage ignored` 属正常现象：镜像尾部附加了 ucert 签名（官方镜像同样如此）

历史记录参见 Release 列表；每次构建的 `sha256sums`、`kernel.config` 均随固件一同发布。

### 手动触发（命令行）

```sh
gh workflow run build.yml -f version=v24.10.6
gh run list
gh run watch
```

---

## 4. 本地构建

环境：Ubuntu 22.04 / 24.04 x86_64，建议 4 核以上、至少 30 GB 可用磁盘。

### 4.1 安装依赖

```sh
sudo apt-get update
sudo apt-get install -y build-essential flex bison g++ gawk \
  gcc-multilib g++-multilib gettext git libncurses-dev libssl-dev \
  python3-setuptools python3-pip rsync unzip zlib1g-dev file wget \
  bc ccache libtool automake autoconf pkg-config zstd cpio xxd
```

### 4.2 获取源码与 feeds

```sh
git clone --depth 1 --branch v24.10.6 \
  https://github.com/immortalwrt/immortalwrt.git openwrt
cd openwrt

# 使用本仓库锁定的 feeds
git clone https://github.com/liuhrme/Actions-ImmortalWrt-Qmodem.git build-config
cp build-config/feeds.conf.default feeds.conf.default

# 开启 32 位兼容（IA32_EMULATION）
patch -p1 -i build-config/patches/0001-x86-64-enable-ia32-emulation.patch

./scripts/feeds update -a
./scripts/feeds install -a

# 修复 QModem 对 Quectel MBIM CGPADDR 双栈格式的解析（否则连接状态恒为 No）
patch -p1 -d feeds/qmodem -i build-config/patches/0002-qmodem-cgpaddr-dualstack.patch
```

### 4.3 应用配置并编译

```sh
cp build-config/.config .config
make defconfig

# 可选：核对关键选项
grep -E 'CONFIG_PACKAGE_(qmodem|luci-app-qmodem|luci-app-qmodem-sms|sms-forwarder|kmod-kvm-x86|kmod-kvm-intel|kmod-kvm-amd|kmod-vhost-net|qemu-x86_64-softmmu|qemu-img|ip-full|luci-app-dockerman)=' .config

make -j$(nproc) download
make -j$(nproc)
```

产物位于：

```text
bin/targets/x86/64/immortalwrt-x86-64-generic-ext4-combined-efi.img.gz
```

---

## 5. 配置说明

### 5.1 版本与 feed 锁定

- ImmortalWrt：tag `v24.10.6`
- feeds 固定为 v24.10.6 官方 `feeds.conf.default` 中的提交：
  - packages `97af1398`
  - luci `adb3df4d`
  - routing `ae3329ee`
  - telephony `92892fa2`
- QModem 固定为 **stable 分支提交 `6032d22f`**（版本 3.3.0）

QModem 分支策略：

| 分支 | 定位 | 当前版本 |
| --- | --- | --- |
| `main` | 开发/社区测试线 | v3.4.0_rc3 |
| `stable` | 稳定维护线（仅 hotfix） | **v3.3.0（本固件）** |

### 5.2 QModem 选型

本固件选择 **旧版 Lua 界面**：

- `luci-app-qmodem`：模组信息、拨号概览/配置、AT 调试、高级设置
- `luci-app-qmodem-sms`：短信页面（依赖 `luci-app-qmodem` + `sms-forwarder`）
- `sms-tool_q`、`tom_modem`、`qmodem`：底层工具与守护进程

关键选项：

```text
CONFIG_PACKAGE_luci-app-qmodem_INCLUDE_ndisc6=y
CONFIG_PACKAGE_luci-app-qmodem_INCLUDE_vendor-qmi-wwan=y
CONFIG_PACKAGE_luci-app-qmodem_USE_TOM_CUSTOMIZED_QUECTEL_CM=y
CONFIG_PACKAGE_sms-forwarder=y
# CONFIG_PACKAGE_sms-forwarder-next is not set
```

注意事项：

- `sms-forwarder` 与 `sms-forwarder-next` 互斥，不能同时启用。
- `luci-app-qmodem`（Lua）与 `luci-app-qmodem-next`（JS）是两套主界面，不应同时安装。
- 需要 Quectel 厂商 QMI 驱动时保持 `INCLUDE_vendor-qmi-wwan=y`；通用驱动会缺少部分厂商 AT 能力。

本仓库额外应用 `patches/0002-qmodem-cgpaddr-dualstack.patch`：Quectel MBIM 的 `AT+CGPADDR` 返回 `"IPv4,IPv6十进制字节"`，v3.3.0 原解析会失败并导致 LuCI 显示「未连接」（实际已联网）。补丁改为从响应中可直接提取 IPv4。

### 5.3 KVM、32 位与 Open-Box

**KVM + QEMU**：固件已包含 `kmod-kvm-x86`、`kmod-kvm-intel`、`kmod-kvm-amd`、`kmod-vhost-net`，以及 `qemu-system-x86_64`、`qemu-img`、`qemu-bridge-helper`。CPU 需要在 BIOS/UEFI 中开启 VT-x / AMD-V，启动后确认：

```sh
ls -l /dev/kvm
dmesg | grep -i kvm
qemu-system-x86_64 --version
```

创建并启动一台虚拟机（qcow2 磁盘 + ISO 安装 + 用户态网络 + 串口控制台）：

```sh
mkdir -p /root/vm
qemu-img create -f qcow2 /root/vm/disk.qcow2 20G
qemu-system-x86_64 \
  -enable-kvm -cpu host -m 2048 -smp 2 \
  -drive file=/root/vm/disk.qcow2,if=virtio,cache=writeback \
  -cdrom /root/vm/installer.iso -boot d \
  -netdev user,id=n0 -device virtio-net-pci,netdev=n0 \
  -nographic
```

> 1G rootfs 装系统后余量有限，虚拟机磁盘建议放在外接盘或额外分区，并用 `-drive` 指过去。
> 桥接网络可配合 `qemu-bridge-helper` 和 `br-lan` 使用；Docker 里跑 QEMU/KVM 时用 `--device /dev/kvm` 即可。

**32 位支持**：通过 `patches/0001-x86-64-enable-ia32-emulation.patch` 在 x86/64 目标内核配置中启用 `CONFIG_IA32_EMULATION=y`（该符号不在 OpenWrt 的 Kconfig 声明中，直接写进 `.config` 会被 `make defconfig` 丢弃）。可以运行 i386 程序；Docker 示例：

```sh
docker run --rm --platform linux/386 i386/debian:bookworm uname -m
# 输出 i686 即表示 32 位容器正常
```

**Open-Box**：仅预装依赖（`kmod-tun`、`kmod-nft-queue`、`kmod-nft-nat`、`kmod-veth`、`ip-full`、`ca-bundle`）。Open-Box 本体为闭源专有软件，许可证禁止将其重新打包进固件镜像分发，因此请在刷机后于设备上执行官方安装命令（约需 256 MB 可用空间）：

```sh
sh -c 'u=https://raw.githubusercontent.com/liandu2024/Open-Box/main/scripts/install.sh; for p in "" https://ghfast.top/ https://gh-proxy.com/ https://gh.llkk.cc/; do if command -v curl >/dev/null 2>&1; then s=$(curl -fsSL --connect-timeout 5 --max-time 15 "$p$u" 2>/dev/null); else s=$(wget -qO- --timeout=15 "$p$u" 2>/dev/null); fi && case "$s" in "#!/bin/sh"*) printf "%s\n" "$s" | sh -n 2>/dev/null && { printf "%s\n" "$s" | sh -s -- "$@"; exit $?; };; esac; done; echo "下载安装脚本失败" >&2; exit 1' sh
```

安装完成后访问 `http://<路由器IP>:3036` 设置管理密码，LuCI 会出现「服务 → Open-Box」。依赖已在固件内，脚本通常无需再联网装包。

### 5.4 dockerman 与菜单

本固件使用旧版 Lua dockerman（0.5.26），菜单为顶级 `Docker`，保持上游默认排序（order 40），未做任何排序修改。

---

## 6. 刷写与首次启动

### 6.1 校验镜像

```sh
sha256sum immortalwrt-x86-64-generic-ext4-combined-efi.img.gz
```

与 Release / artifact 内的 `sha256sums` 对比。

### 6.2 写入 U 盘 / 硬盘

Linux：

```sh
gunzip -c immortalwrt-x86-64-generic-ext4-combined-efi.img.gz \
  | sudo dd of=/dev/sdX bs=4M status=progress conv=fsync
```

Windows / macOS：使用 balenaEtcher、Rufus（DD 模式）等工具直接写入 `.img.gz` 或解压后的 `.img`。

> 镜像是 EFI + BIOS 混合镜像：UEFI 与 Legacy 引导均可。
> 24.10 镜像的 `.gz` 末尾附带构建签名（ucert），`gzip -t` 会提示 `trailing garbage ignored`，属正常现象，解压数据完整。

### 6.3 首次启动

- 默认主题为 Argon（由 argon 的 uci-defaults 自动设置）。
- 默认管理地址通常为 `192.168.1.1`（ImmortalWrt 默认），如与旧系统冲突请提前确认。
- QModem 位于 `Modem → QModem`，短信位于其下的 `SMS` 页面。
- Docker 为顶级菜单 `Docker`。
- 需要代理时按 [5.3 节](#53-kvm32-位与-open-box) 安装 Open-Box。
- 从旧固件升级时建议 **不保留配置** 刷写，避免旧 UCI/短信数据库结构冲突。

---

## 7. 已知限制

1. **GitHub Runner 资源有限**：4 核 / 16 GB 内存，本次实测全量构建约 2 小时；磁盘通过清理系统目录腾出空间。若超时或磁盘不足，可改用自建 Runner 或本地构建。
2. **未实机验证**：蜂窝模组的拨号、短信、锁频等行为与具体型号、USB 模式、运营商相关，构建成功不代表功能全部可用。
3. **QModem 许可证**：QModem 采用带禁止商业使用条款的 MPL 2.0 衍生许可，使用与分发前请阅读其仓库 `LICENSE`。
4. **Open-Box 许可证**：Open-Box 为闭源专有软件，禁止重新打包分发；本固件只带依赖，安装请使用官方脚本。
5. **KVM 依赖硬件**：需在 BIOS/UEFI 开启 VT-x / AMD-V；嵌套虚拟化场景（如在虚拟机里跑本固件再开 KVM）需宿主机开启嵌套虚拟化。QEMU 已内置，但 OpenWrt 没有 libvirt/virt-manager，虚拟机通过 `qemu-system-x86_64` 命令行或 Docker 内的 libvirt 管理。
6. **32 位仅限用户态**：可运行 i386 容器/程序，但内核与系统本身仍是 x86_64，不能引导 32 位内核。
7. **CI 缓存**：ccache 首次为空，后续运行会明显加快；缓存上限 2 GB。

---

## 8. 常见问题

**Q：为什么 Open-Box 没有直接内置？**
A：Open-Box 是闭源专有软件，其许可证明确禁止把自有程序重新打包进固件镜像分发。本固件已预装全部运行依赖，刷机后执行官方安装脚本即可，无需再手动装 kmod。

**Q：32 位 Docker 容器怎么运行？**
A：内核已开启 `IA32_EMULATION`，拉取 i386 镜像时加 `--platform linux/386` 即可，例如 `docker run --rm --platform linux/386 i386/debian:bookworm uname -m`。

**Q：KVM 需要额外装什么？**
A：不需要再装。KVM 内核模块和 QEMU（`qemu-system-x86_64`、`qemu-img`、`qemu-bridge-helper`）都已内置，确认 BIOS 开启虚拟化后 `/dev/kvm` 即存在。

**Q：为什么不用 `luci-app-qmodem-next`？**
A：本仓库目标是旧版 Lua 界面与 24.10 的旧版 dockerman 保持一致。Next 是纯 JS 界面，官方推荐，但与旧界面互斥。

**Q：为什么 QModem 用 stable 而不是 main？**
A：stable 只接收 hotfix，版本为 v3.3.0；main 为 v3.4.0_rc3 开发测试线。追求稳定选 stable。

**Q：为什么没有 `qmodem-smsd`？**
A：v3.3.0 stable 的短信栈由 `sms-tool_q` + `sms-forwarder` + qmodem 后端组成，旧版短信界面不依赖独立的 smsd 包。

**Q：构建失败在下载阶段？**
A：上游源码偶发 404/超时。工作流会先并行下载，失败后回退单线程详细日志；重跑一次通常可恢复。

---

## 9. 致谢

- [ImmortalWrt](https://github.com/immortalwrt/immortalwrt)
- [QModem](https://github.com/FUjr/QModem)（Tom / FUjr）
- [Open-Box](https://github.com/liandu2024/Open-Box)（闭源，仅引用其官方安装方式）
- [luci-theme-argon](https://github.com/jerrykuku/luci-theme-argon)
- 原 Actions 配置参考：`liuhrme/Actions-ImmortalWrt_5G_modem`

---

## 10. AI 声明（补充）

本仓库不是手工逐行编写的项目：

- `.config`：AI 根据实际构建记录整理并精简。
- `feeds.conf.default`：AI 依据 ImmortalWrt v24.10.6 官方文件与 QModem stable 提交生成。
- `build.yml`：AI 编写，包含磁盘清理、ccache、下载回退、Release 发布与产物上传。
- `README.md`：AI 编写。

如发现配置错误或构建问题，欢迎提交 Issue 或直接修改后重跑 Actions。
