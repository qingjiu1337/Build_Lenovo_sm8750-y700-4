# Lenovo SM8750 内核构建项目

**`简体中文`** | [English](README-en.md)<br>

---

## 📖 项目简介

基于 **GitHub Actions** 的自动化内核编译工作流，面向 **Lenovo** 搭载 **SM8750** 平台的设备（TB322FC / Y700 四代等）。一键产出带 **BakaSU（原 ReSukiSU）**、**SUSFS**、**ADIOS 调度**、**ZRAM 增强**、**BBR 网络增强** 的 GKI 内核，并自动用 AOSP testkey 重签 `boot.img`。

**签名链路是自包含的**：骨架镜像、`avbtool.py`、测试密钥全部在本仓库内，签名过程不碰任何第三方仓库。签名以外的环节仍会访问外部资源，见 [外部依赖](#外部依赖)。

### ✨ 主要特性

- 🚀 **全自动化** - 云端编译，本地零环境
- 🔧 **BakaSU 集成** - 内核侧源码与管理器 APK 版本严格对齐
- ⚡ **ADIOS I/O 调度** - 内置补丁，构建时可选
- 🗜 **ZRAM 增强** - multi-comp + lz4hc 后端 + 默认 zstd，支持空闲页重压缩与写回
- 🌐 **BBR 网络增强** - 默认拥塞控制切 bbr，默认队列切 fq
- 📂 **NoMount（可选，默认关）** - VFS 层路径重定向元模块，不产生挂载、不污染 `/proc/mounts`
- 🔐 **AOSP testkey 签名** - 自动重签 `boot.img`，AVB 参数从官方骨架继承，**不需要解锁 BL**
- 🧩 **签名链路自包含** - 骨架、工具、密钥都在本仓库，无外部依赖

---

## 🎯 快速开始

### 步骤 1. Fork 本仓库

Fork 之后 **Releases 不会一起复制**。如果要用签名功能，需要按 [骨架来源](#骨架来源) 一节把 5 个骨架重新上传到你自己的仓库（或者直接用原仓库跑，签名产物照样能下）。

### 步骤 2. 运行工作流

1. 进入仓库 → **Actions** → 选择 `Build_Lenovo_sm8750`
2. 点 **Run workflow**，选内核版本、按需开关功能
3. 等待完成（实测 **6~8 分钟**，有无 ccache 差别约 1 分钟）
4. 在 **Artifacts** 里下载产物

### 📋 可用工作流

| 工作流 | 说明 |
|--------|------|
| [Build_Lenovo_sm8750.yml](.github/workflows/Build_Lenovo_sm8750.yml) | 完整内核编译 |
| [Clear_All_Workflow.yml](.github/workflows/Clear_All_Workflow.yml) | 清理运行记录与 ccache |

### 📦 产物说明

| 工件名 | 内容 |
|--------|------|
| `kernel_image_<版本>` | 裸 `Image`，未签名 |
| `Boot_<KSU版本>_<内核版本>_ReSukiSU_AOSP_Signed` | 已签名的 `boot.img`，96 MB，可直接 EDL 刷入 |
| `BakaSU_Manager_<版本>` | BakaSU 管理器 APK（勾选 `enable_ksu_apk` 时才有） |

> 工件名里的 `ReSukiSU` 是历史遗留命名，实际内核侧是 BakaSU。

---

## 📦 支持的内核版本

| 内核版本 | 对应固件 | `os_patch_level` | 源码来源 | 签名骨架 |
|---------|---------|------------------|---------|---------|
| 6.6.89 | ColorOS 16.0.400 OPD | `2025-06` | 上游 `common` release | `ColorOS_16_400_OPD_Boot` |
| 6.6.102 | TB322FC_1.5.10.096 | `2025-10` | 上游 `common` release | `TB322FC_1.5.10.096` |
| 6.6.118 | TB322_ZUXOS_1.5.10.183 | `2026-01` | 上游 `common` release | `TB322_ZUXOS_1.5.10.183` |
| 6.6.139 | TB322_ZUXOS_2.5.10.018 | `2026-11` | 本仓库 `common` release | `TB322_ZUXOS_2.5.10.018` |
| 6.6.144 | 无（AOSP 当前最高 GKI） | `2026-11` | AOSP `+archive` 直拉 | `TB322_ZUXOS_2.5.10.018`（复用） |

源码地址按 `src_asset` 分流：有预打包走 release，为空则直接从 `android.googlesource.com` 拉归档。

> **真机验证状态**：`6.6.118` 已刷入并确认正常开机；其余版本只完成构建与签名，尚未上机。刷机前请自行备份原 `boot.img`。

> 上游维护者已于 2026-11 停止更新，`6.6.139` 及之后的源码包由本仓库自行维护。

### 外部依赖

签名之外仍有外部资源参与，列清楚方便判断故障来源：

| 资源 | 来源 | 失败后果 |
|------|------|---------|
| 源码 89 / 102 / 118 | 上游 `qdykernel/Build_Lenovo_sm8750` 的 `common` release | 自动回退 AOSP 归档 |
| 源码 139 | 本仓库 `common` release | 自动回退 AOSP 归档 |
| 源码 144 | 仅 AOSP 归档 | 直接中止 |
| 公共 ccache | `showdo/Public_Ccache`（可用仓库变量 `PUBLIC_CACHE_REPO` 覆盖） | 无缓存，慢 1~2 分钟 |
| SUSFS 补丁 | `simonpunk/susfs4ksu` @ `f98f08223bbf` | 中止 |
| Unicode 补丁 | `ITxiao6666/Unicode_bypass_Fix` | 仅警告 |
| ADIOS 补丁 | 本仓库 `patch/adios_ioscheduler.patch` | 仅警告 |
| BakaSU 内核源码 | `Baka-SU/BakaSU` main | 中止 |
| BakaSU 管理器 APK | `nightly.link` 的官方 CI 产物 | 仅警告，跳过 APK |
| NoMount 元模块 ZIP | `maxsteeel/nomount` | 取不到时回退固定版本 v2.3.1 |
| 签名骨架 / 签名工具 | **本仓库**（Release + `scripts/avb/`） | 中止 |

### 关于 6.6.144

`android15-6.6` 分支的当前最高版本（上游 Linux LTS 已到 6.6.163，AOSP 只合到 144）。KMI 与 6.6.139 完全一致，vendor 模块可直接用。

- 无预打包源码，每次从 `android.googlesource.com` 直拉（约 238 MB，慢 1~2 分钟）
- 无对应官核固件，`CONFIG_LOCALVERSION` 沿用 6.6.139 的官方长格式，`uname -r` 为
  `6.6.144-android15-8-g5d4cdf2ffe45-ab16023396-4k`。**前缀 `6.6.144` 是真实版本**；后缀里的 `g5d4cdf2ffe45` / `ab16023396` 是 6.6.139 那次官方构建的 commit 与 build ID，不是 144 的
- `uname -v` 沿用 6.6.139 官方构建时间：`#1 SMP PREEMPT Wed Aug  5 22:41:46 UTC 2026`（`Aug` 与 `5` 之间是两个空格，与官方逐字一致）
- 历史上曾把 `SUBLEVEL` 临时改成 139 伪装成官方版本串，后按设备所有者要求还原为真实 144 前缀，记录见 workflow 中 `Set Kernel name` 步骤上方的注释

---

## 🔧 编译选项

| 参数 | 默认 | 说明 |
|------|------|------|
| `kernel_version` | `6.6.89` | 要编译的内核版本 |
| `custom_kernel_suffix` | 空 | 自定义内核名后缀，留空用官核值 |
| `custom_kernel_time` | 空 | 自定义编译时间，留空用官核值 |
| `enable_bbg` | 开 | BBG 基带守护 |
| `enable_Adios` | 开 | ADIOS I/O 调度器 |
| `enable_susfs` | 开 | SUSFS v2.4.0（`simonpunk/susfs4ksu` @ `f98f08223bbf`，`gki-android15-6.6` 分支），同时把 KSU 钩子切到 Inline Hook |
| `enable_ksu_apk` | 开 | 附带 BakaSU Manager APK，并把内核侧 KSU 源码对齐到同一版本提交 |
| `enable_zw_fix` | 开 | Unicode 零宽绕过修复（CVE-2024-43093 / CVE-2024-50089） |
| `enable_zram` | 开 | ZRAM 增强，详见下文 |
| `enable_bbr` | 开 | BBR 网络增强，详见下文 |
| `enable_nomount` | 关 | 内建 NoMount 元模块 |
| `enable_signed` | 开 | 用 AOSP testkey 重签 `boot.img` |
| `enable_release` | 关 | 把产物发布到 GitHub Releases |

### 失败策略

不是所有步骤都是"失败就红"，这点容易踩坑，明确写出来：

| 步骤 | 失败时 |
|------|--------|
| SUSFS 补丁 | **构建中止**（先按目标树自动适配上下文重试一次，仍失败才中止） |
| boot 签名 | **构建中止**（骨架缺失、`avbtool` 报错、digest 校验不过都算） |
| 源码获取 | 预打包失败会**自动回退** AOSP 归档；两者都失败才中止 |
| ADIOS / Unicode 补丁 | 只打 `::warning::`，构建继续 |
| BakaSU APK 下载 | 只打 `::warning::`，跳过 APK，内核照常构建 |

签名是刻意做成硬失败的：以前骨架取不到会"警告一下继续跑"，结果构建是绿的、Artifacts 里却没有 `Boot_*`，很容易误判成签好了。现在宁可红。

### ZRAM 增强

GKI 自带 `ZRAM=m` + `ZRAM_WRITEBACK` + `ZRAM_MULTI_COMP`，缺的是后端和默认值，开启后补齐：

```
CONFIG_CRYPTO_LZ4HC=y              # 第四种压缩后端
CONFIG_ZRAM_DEF_COMP_ZSTD=y        # 默认算法 lzo-rle → zstd
CONFIG_ZRAM_TRACK_ENTRY_ACTIME=y   # 空闲页重压缩的前提
CONFIG_ZSMALLOC_STAT=y             # select DEBUG_FS
CONFIG_ZRAM_MEMORY_TRACKING=y
```

运行时调优：

```bash
cat /sys/block/zram0/comp_algorithm      # 带 [] 的是当前算法
cat /sys/block/zram0/multi_comp          # 形如 "zstd lz4hc"

# 换 lz4hc 主压缩 + zstd 二级重压缩（需先 swapoff）
swapoff /dev/block/zram0
echo lz4hc > /sys/block/zram0/comp_algorithm
echo "lz4hc zstd" > /sys/block/zram0/multi_comp
mkswap /dev/block/zram0 && swapon /dev/block/zram0
```

> 没有 `ZRAM_TRACK_ENTRY_ACTIME`，`multi_comp` 的二级算法不会被触发。

### BBR 网络增强

GKI 本来就把 `TCP_CONG_BBR` 和 `NET_SCH_FQ` 编进去了，但默认拥塞控制仍是 cubic、默认 qdisc 仍是 fq_codel。开启后写入 `CONFIG_DEFAULT_BBR=y` + `CONFIG_DEFAULT_FQ=y`（都是 choice 成员，直接改 `CONFIG_DEFAULT_TCP_CONG` 字符串无效）。

```bash
sysctl net.ipv4.tcp_congestion_control   # 应为 bbr
sysctl net.core.default_qdisc            # 应为 fq
```

### NoMount（需手动勾选）

勾上 `enable_nomount` 后，会把 `maxsteeel/nomount` 的 `kernel/src` 拷进内核树（`fs/nomount`），打开 `CONFIG_NOMOUNT=y`，并附赠官方元模块 ZIP：

1. 先在 KernelSU / BakaSU 管理器里**卸载 meta-overlayfs**（同一时间只允许一个元模块）
2. 刷入 `NoMount-metamodule.zip`
3. 重启。内核侧已内建，脚本里 `nm version` 直接通过，不会 `insmod` 那个 `.ko`
4. 之后正常装模块，`system/` 下的文件由 VFS 重定向注入，`/proc/mounts` 里看不到新增挂载

ZIP 里的 `lkm/nomount.ko` 是给标准 GKI 用的，本内核用不到，留着方便换内核时复用。

> 该功能直接改 dcache 的 dentry 操作，属研究性质。不勾选时内核完全不含相关代码。

### ccache

构建会从公共缓存仓库拉预编译缓存。构建耗时超过 8 分钟时自动清理旧缓存，避免占用 GitHub 存储；也可手动跑 [Clear_All_Workflow](.github/workflows/Clear_All_Workflow.yml)。

---

## 🔐 boot.img 签名

`boot.img` 末尾有 AVB footer，签名密钥决定 bootloader 是否放行。联想这批设备的 AVB 链用的是 **AOSP 公开测试密钥**：

```
公钥 sha1: 2597c218aae470a130f61162feaae70afd97f011
算法:      SHA256_RSA4096
```

`vbmeta` 里 `boot` 是 **Chain Partition** 描述符（只校验公钥、不校验内容），所以用同一把密钥重签的 `boot.img` 可以直接刷，**不需要解锁 BL**，也**不需要动 vbmeta**。

签名参数必须从原 `boot.img` 继承，不能自己编：

| 参数 | 来源 |
|------|------|
| `partition_size` | 原 boot 分区大小（本机型 100663296） |
| `algorithm` | 原 AVB 算法 |
| `rollback_index` | 原 boot 的防回滚计数器 |
| `salt` | 原 boot 的 hash salt |
| `props` | 原 boot 的 os_version / fingerprint / security_patch |

### 骨架来源

5 个版本的官方 `boot.img` 骨架**全部托管在本仓库 Release**，构建时只从这里取：

| 内核版本 | release tag | rollback_index | 骨架内 `uname -r` |
|---|---|---|---|
| 6.6.89 | `ColorOS_16_400_OPD_Boot` | 0 | `6.6.89-android15-8-g14220ae4ce65-ab13680582-4k` |
| 6.6.102 | `TB322FC_1.5.10.096` | 1738713600 | `6.6.102-android15-8-g06bc416365ef-ab14559830-4k` |
| 6.6.118 | `TB322_ZUXOS_1.5.10.183` | 1738713600 | `6.6.118-android15-8-g350f378eb496-ab14943902-4k` |
| 6.6.139 | `TB322_ZUXOS_2.5.10.018` | 1738713600 | `6.6.139-android15-8-g5d4cdf2ffe45-ab16023396-4k` |
| 6.6.144 | `TB322_ZUXOS_2.5.10.018`（复用） | 1738713600 | 同上 |

每个都是 100663296 字节、`SHA256_RSA4096`、带完整 AVB footer。**取不到就直接失败，没有第三方回退**——删掉某个 release 的 `boot.img`，对应版本的构建就会变红，这是有意的。

### 工具来源

`avbtool.py` 和 `testkey_rsa4096.pem` 已 vendor 在 [`scripts/avb/`](scripts/avb/)，来源与许可见该目录的 README。构建不下载任何签名工具。

### 校验签好的镜像

```bash
python3 scripts/avb/avbtool.py info_image --image boot.img | grep -E "Image size|Public key|Algorithm|Rollback Index:|Salt|Prop:"
```

正常输出应满足：`Public key (sha1): 2597c218...`、`Image size: 100663296`、`Algorithm: SHA256_RSA4096`、`Rollback Index` 与上表一致、`fingerprint` 是目标固件。

### 刷入

⚠️ **本机型只能 9008/EDL 刷入**。即使分区可写、`dd` 能打开写句柄，bootloader 在正常启动路径上仍有额外校验，只有 EDL 写闪存能绕过。刷前务必备份原 `boot.img`。

---

## ➕ 添加新的内核版本

需要 **4 样东西**：源码包、官核 `uname` 后缀、官核编译时间、签名骨架。缺任何一样都产不出可用内核。

### 第 1 步：源码包

```bash
# 查 tag 对应 commit
git ls-remote --tags https://android.googlesource.com/kernel/common \
  'refs/tags/android15-6.6.139_r00*'

# 下载（+archive 接口，服务端从 git 对象打包）
curl -L --fail -o 2026-11.tar.gz \
  "https://android.googlesource.com/kernel/common/+archive/<commit>.tar.gz"

# 校验：顶层直接是 Makefile，无仓库前缀，行尾必须是 LF
tar -tzf 2026-11.tar.gz | head -3
tar -xzOf 2026-11.tar.gz Makefile | sed -n '1,5p' | xxd | head -2
```

⚠️ **不要在 Windows 上用 `git archive` 打包**——Git for Windows 会转成 CRLF，SUSFS 补丁会报 `different line endings` 直接中止。

然后传到本仓库 Release，tag 必须是 `common`，文件名是 `<os_patch_level>.tar.gz`：

```bash
gh release create common 2026-11.tar.gz \
  --repo <你的用户名>/Build_Lenovo_sm8750-y700-4 \
  --title "common-refs_heads_android15-6.6" --prerelease
```

（想跳过这步也可以：把 `src_asset` 留空，构建会直接从 AOSP 拉归档，只是慢 1~2 分钟。）

### 第 2 步：签名骨架

从设备 dump 出官方 `boot.img`：

```bash
adb shell su -c "dd if=/dev/block/by-name/boot_a of=/sdcard/boot.img"
adb pull /sdcard/boot.img
```

建一个以固件版本命名的 release：

```bash
gh release create <固件版本号> boot.img --repo <你的用户名>/Build_Lenovo_sm8750-y700-4 \
  --title "<固件版本号> boot.img（签名骨架）"
```

骨架必须**完整 96 MB、带 AVB footer**，不能截掉尾部，否则 `sign_boot.py` 读不到签名参数。

### 第 3 步：改 workflow 四处

搜索上一个版本号，照抄改四处：

| 位置 | 内容 |
|------|------|
| `options` | 加版本号 |
| 第一个 `case` | `os_patch_level` + `releases`（填第 2 步的 release tag）+ `src_asset` |
| 第二个 `case` | `DEFAULT_SUFFIX`（官核 `uname -r` 去掉 `6.6.x` 的部分） |
| 第三个 `case` | `KERNEL_TIME`（官核 `uname -v` 里的时间） |

后两个参数只能从骨架镜像里抠，不要凭记忆填：

```bash
python3 scripts/avb/avbtool.py info_image --image boot.img | grep -E "Rollback|Salt|Prop:"

python -c "
import struct, re
d = open('boot.img','rb').read()
ks = struct.unpack('<I', d[8:12])[0]            # header v3/v4: kernel_size @ offset 8
m = re.search(rb'Linux version [^\x00]{0,160}', d[4096:4096+ks])
print(m.group(0).decode('utf-8', 'replace'))
"
```

`DEFAULT_SUFFIX` 是 `6.6.139` 后面那一段（含 `-4k`），`KERNEL_TIME` 用 `uname -v` 的时间部分（注意 `Aug  5` 是两个空格）。

### 第 4 步：验证

跑一次构建，两个产物都要检查：

```bash
# 1. 内核版本串对不对
python -c "
import re
print(re.search(rb'Linux version [^\x00]{0,160}', open('kernel','rb').read()).group(0).decode())
"

# 2. 签名产物是否存在、参数是否继承正确
python3 scripts/avb/avbtool.py info_image --image boot.img | grep -E "Public key|Rollback|Salt|Prop:"
```

---

## 🐛 故障排除

### 1. SUSFS 补丁报「与当前内核树不匹配」

报错：`::error::SUSFS 补丁与当前内核树不匹配, 构建中止`，日志里是 `Hunk #1 FAILED at 101`。

**原因**：SUSFS v2.4.0 补丁（固定 commit `f98f08223bbf`）是对着较新的 `android15-6.6` 树生成的。`6.6.89` 的 `fs/proc/base.c` 没有 `#include <linux/dma-buf.h>`（该 include 到 6.6.102 才进 GKI），hunk 上下文多一行，匹配不上就判死。**只有 6.6.89 受影响**。

**处理**：工作流先原样 `dry-run`，失败后调用 `scripts/adapt_susfs_patch.py` 把目标树里根本不存在的上下文行剔掉再重试——只动上下文行，`+` / `-` 行不碰。102 及以上不会进这个分支。

手动复现：

```bash
patch -p1 --dry-run --forward < susfs.patch     # 失败
python3 scripts/adapt_susfs_patch.py susfs.patch .
patch -p1 --forward < susfs.patch               # 通过
```

### 2. 签名步骤失败

三种可能，报错里会直接说明：

| 报错 | 原因 | 解决 |
|------|------|------|
| `本仓库没有 <tag> 的 boot.img 骨架` | Release 里没这个资产 | 按「添加新版本」第 2 步补 |
| `boot 签名失败` | `avbtool` 报错或 digest 校验不过 | 看上面 `[FAIL]` 行；多半是骨架损坏或被截断 |
| `digest MISMATCH` | 骨架的 salt / 算法与实际不符 | 换一份完整的官方 `boot.img` |

### 3. 构建绿了但没有 `Boot_*` 产物

现在不会发生了——签名是硬失败。如果真遇到，先确认 `enable_signed` 是不是被关掉了。

### 4. 编译失败

- 网络问题导致依赖下载失败：重跑
- 缓存污染：跑 `Clear_All_Workflow` 后重编
- 源码冲突：看日志里具体哪个补丁步骤报错

### 日志标记

```
::error::   失败，构建中止
::warning:: 警告，构建继续（注意：可能是被跳过的功能）
[INFO]      签名参数 / 内核大小等信息
[CHECK]     digest 复核结果
[OK]        签名完成
```

---

## 🔗 相关资源

- [BakaSU 项目](https://github.com/Baka-SU/BakaSU)（原 ReSukiSU）
- [SUSFS 项目](https://gitlab.com/simonpunk/susfs4ksu)
- [AOSP 通用内核](https://android.googlesource.com/kernel/common)

---

## 📜 许可证

本项目采用 **GPL-3.0**。`scripts/avb/avbtool.py` 为 AOSP 原文件，MIT 许可，版权头保留未动。

```
Copyright (C) 2024 qdykernel
Modifications Copyright (C) 2026 qingjiu1337

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.
```
