# Lenovo SM8750 Kernel Build

[简体中文](README.md) | **`English`**<br>

---

## 📖 Overview

A GitHub Actions workflow that builds GKI kernels for **Lenovo** devices on the **SM8750** platform (TB322FC / Y700 Gen 4 and friends). One run produces a kernel with **BakaSU** (formerly ReSukiSU), **SUSFS**, **ADIOS I/O scheduler**, **ZRAM enhancements** and **BBR**, then re-signs `boot.img` with the AOSP testkey.

The **signing chain is self-contained**: skeleton images, `avbtool.py` and the test key all live in this repository, and signing touches no third-party repo. Everything else in the build still fetches external resources — see [External dependencies](#external-dependencies).

### ✨ Features

- 🚀 **Fully automated** — builds in the cloud, nothing to install locally
- 🔧 **BakaSU integration** — kernel-side source pinned to the same version as the manager APK
- ⚡ **ADIOS I/O scheduler** — bundled patch, toggleable
- 🗜 **ZRAM enhancements** — multi-comp + lz4hc backend + zstd by default, idle-page recompression and writeback
- 🌐 **BBR** — default congestion control `bbr`, default qdisc `fq`
- 📂 **NoMount (optional, off by default)** — VFS-level path redirection, creates no mounts and never shows up in `/proc/mounts`
- 🔐 **AOSP testkey signing** — `boot.img` re-signed with AVB parameters inherited from the official skeleton, **no bootloader unlock required**
- 🧩 **Self-contained signing** — skeletons, tools and key are all in this repo

---

## 🎯 Quick Start

### Step 1. Fork

**Releases are not copied when you fork.** To use signing you must re-upload the 5 skeletons to your own repo (see [Where the skeletons live](#where-the-skeletons-live)), or just run the workflow in the original repo and download the signed artifacts from there.

### Step 2. Run the workflow

1. **Actions** → `Build_Lenovo_sm8750`
2. **Run workflow**, pick a kernel version and toggle the features you want
3. Wait — **6–8 minutes** in practice, ccache makes about a 1-minute difference
4. Download from **Artifacts**

### 📋 Workflows

| Workflow | Purpose |
|----------|---------|
| [Build_Lenovo_sm8750.yml](.github/workflows/Build_Lenovo_sm8750.yml) | Full kernel build |
| [Clear_All_Workflow.yml](.github/workflows/Clear_All_Workflow.yml) | Clean run history and ccache |

### 📦 Artifacts

| Artifact | Contents |
|----------|----------|
| `kernel_image_<version>` | Raw `Image`, unsigned |
| `Boot_<KSUVER>_<kernel>_ReSukiSU_AOSP_Signed` | Signed `boot.img`, 96 MB, EDL-flashable |
| `BakaSU_Manager_<version>` | BakaSU manager APK (only when `enable_ksu_apk` is on) |

> The `ReSukiSU` in the artifact name is legacy naming; the kernel side is BakaSU.

---

## 📦 Supported Kernels

| Kernel | Firmware | `os_patch_level` | Source | Signing skeleton |
|--------|----------|------------------|--------|------------------|
| 6.6.89 | ColorOS 16.0.400 OPD | `2025-06` | upstream `common` release | `ColorOS_16_400_OPD_Boot` |
| 6.6.102 | TB322FC_1.5.10.096 | `2025-10` | upstream `common` release | `TB322FC_1.5.10.096` |
| 6.6.118 | TB322_ZUXOS_1.5.10.183 | `2026-01` | upstream `common` release | `TB322_ZUXOS_1.5.10.183` |
| 6.6.139 | TB322_ZUXOS_2.5.10.018 | `2026-11` | this repo's `common` release | `TB322_ZUXOS_2.5.10.018` |
| 6.6.144 | none (newest AOSP GKI) | `2026-11` | AOSP `+archive` | `TB322_ZUXOS_2.5.10.018` (reused) |

Source location is driven by `src_asset`: a prebuilt tarball if set, otherwise a direct `android.googlesource.com` archive.

> **On-device status**: `6.6.118` has been flashed and confirmed booting normally. The other versions are built and signed but not yet flashed. Back up your original `boot.img` before flashing.

> The upstream maintainer stopped updating in 2026-11; source tarballs for 6.6.139 and later are maintained here.

### External dependencies

Outside of signing the build still reaches external resources. Listed here so failures are easy to trace:

| Resource | Source | On failure |
|----------|--------|-----------|
| Source 89 / 102 / 118 | upstream `qdykernel/Build_Lenovo_sm8750` `common` release | falls back to the AOSP archive |
| Source 139 | this repo's `common` release | falls back to the AOSP archive |
| Source 144 | AOSP archive only | aborts |
| Public ccache | `showdo/Public_Ccache` (override with repo variable `PUBLIC_CACHE_REPO`) | no cache, 1–2 minutes slower |
| SUSFS patch | `simonpunk/susfs4ksu` @ `f98f08223bbf` | aborts |
| Unicode patch | `ITxiao6666/Unicode_bypass_Fix` | warning only |
| ADIOS patch | this repo's `patch/adios_ioscheduler.patch` | warning only |
| BakaSU kernel source | `Baka-SU/BakaSU` main | aborts |
| BakaSU manager APK | official CI output via `nightly.link` | warning only, APK skipped |
| NoMount metamodule ZIP | `maxsteeel/nomount` | falls back to pinned v2.3.1 |
| Signing skeletons / tools | **this repo** (Releases + `scripts/avb/`) | aborts |

### About 6.6.144

The current top of the `android15-6.6` branch (upstream LTS is at 6.6.163, AOSP only merges up to 144). KMI is identical to 6.6.139, so vendor modules work unchanged.

- No prebuilt source; each build pulls ~238 MB from `android.googlesource.com` (1–2 minutes slower)
- No matching official firmware, so `CONFIG_LOCALVERSION` keeps the 6.6.139 long format and `uname -r` reports
  `6.6.144-android15-8-g5d4cdf2ffe45-ab16023396-4k`. **The `6.6.144` prefix is the real version**; `g5d4cdf2ffe45` / `ab16023396` come from the official 6.6.139 build, not 144's
- `uname -v` reuses the official 6.6.139 build time: `#1 SMP PREEMPT Wed Aug  5 22:41:46 UTC 2026` (two spaces between `Aug` and `5`, byte-identical to official)
- History: `SUBLEVEL` was temporarily rewritten to 139 to impersonate the official version string; it was reverted to the real 144 prefix at the device owner's request. See the comment block above the `Set Kernel name` step

---

## 🔧 Options

| Input | Default | Description |
|-------|---------|-------------|
| `kernel_version` | `6.6.89` | Kernel version to build |
| `custom_kernel_suffix` | empty | Custom `uname -r` suffix; empty = official value |
| `custom_kernel_time` | empty | Custom build timestamp; empty = official value |
| `enable_bbg` | on | BBG baseband guard |
| `enable_Adios` | on | ADIOS I/O scheduler |
| `enable_susfs` | on | SUSFS v2.4.0 (`simonpunk/susfs4ksu` @ `f98f08223bbf`, branch `gki-android15-6.6`); also switches KSU hooks to Inline Hook |
| `enable_ksu_apk` | on | Bundle the BakaSU manager APK and pin kernel-side KSU to the same version |
| `enable_zw_fix` | on | Unicode zero-width bypass fix (CVE-2024-43093 / CVE-2024-50089) |
| `enable_zram` | on | ZRAM enhancements, see below |
| `enable_bbr` | on | BBR, see below |
| `enable_nomount` | off | Build in the NoMount metamodule |
| `enable_signed` | on | Re-sign `boot.img` with the AOSP testkey |
| `enable_release` | off | Publish artifacts to GitHub Releases |

### Failure policy

Not every step fails the build when it breaks — this is easy to trip over, so it is spelled out:

| Step | On failure |
|------|-----------|
| SUSFS patch | **Build aborts** (first retries with context adapted to the target tree, aborts only if that still fails) |
| boot signing | **Build aborts** (missing skeleton, `avbtool` error, digest mismatch all count) |
| Source fetch | **Automatic fallback** to the AOSP archive; aborts only if both fail |
| ADIOS / Unicode patches | `::warning::` only, build continues |
| BakaSU APK download | `::warning::` only, APK skipped, kernel still built |

Signing is deliberately hard-failing. It used to warn and carry on, which produced green builds whose artifacts contained no `Boot_*` — easy to mistake for success. Now it goes red instead.

### ZRAM enhancements

GKI already ships `ZRAM=m` + `ZRAM_WRITEBACK` + `ZRAM_MULTI_COMP`; what is missing is the backends and defaults. Enabling this adds:

```
CONFIG_CRYPTO_LZ4HC=y              # fourth compression backend
CONFIG_ZRAM_DEF_COMP_ZSTD=y        # default algorithm lzo-rle -> zstd
CONFIG_ZRAM_TRACK_ENTRY_ACTIME=y   # prerequisite for idle-page recompression
CONFIG_ZSMALLOC_STAT=y             # selects DEBUG_FS
CONFIG_ZRAM_MEMORY_TRACKING=y
```

Runtime tuning:

```bash
cat /sys/block/zram0/comp_algorithm      # current algorithm is in []
cat /sys/block/zram0/multi_comp          # e.g. "zstd lz4hc"

# switch to lz4hc primary + zstd secondary (swapoff first)
swapoff /dev/block/zram0
echo lz4hc > /sys/block/zram0/comp_algorithm
echo "lz4hc zstd" > /sys/block/zram0/multi_comp
mkswap /dev/block/zram0 && swapon /dev/block/zram0
```

> Without `ZRAM_TRACK_ENTRY_ACTIME` the secondary algorithm of `multi_comp` never triggers.

### BBR

GKI compiles in `TCP_CONG_BBR` and `NET_SCH_FQ` already, but the defaults remain cubic / fq_codel. Enabling this writes `CONFIG_DEFAULT_BBR=y` + `CONFIG_DEFAULT_FQ=y` (both are choice members; editing the `CONFIG_DEFAULT_TCP_CONG` string has no effect).

```bash
sysctl net.ipv4.tcp_congestion_control   # expect bbr
sysctl net.core.default_qdisc            # expect fq
```

### NoMount (opt-in)

With `enable_nomount` on, `maxsteeel/nomount`'s `kernel/src` is copied into the tree (`fs/nomount`), `CONFIG_NOMOUNT=y` is set, and the official metamodule ZIP ships alongside:

1. Uninstall **meta-overlayfs** in KernelSU / BakaSU first (only one metamodule at a time)
2. Flash `NoMount-metamodule.zip`
3. Reboot. The kernel has it built in, so `nm version` passes immediately and the `.ko` is never `insmod`ed
4. Install modules as usual — files under `system/` are injected via VFS redirection and no new mount appears in `/proc/mounts`

The `lkm/nomount.ko` inside the ZIP targets stock GKI; this kernel does not need it.

> It manipulates dcache dentries and is research-grade. When not selected, none of the code is compiled in.

### ccache

Builds pull a prebuilt cache from a public cache repo. If a build takes longer than 8 minutes, old caches are pruned automatically; you can also run [Clear_All_Workflow](.github/workflows/Clear_All_Workflow.yml).

---

## 🔐 boot.img Signing

`boot.img` carries an AVB footer; the signing key decides whether the bootloader accepts it. These Lenovo devices chain to the **AOSP public test key**:

```
public key sha1: 2597c218aae470a130f61162feaae70afd97f011
algorithm:       SHA256_RSA4096
```

In `vbmeta` the `boot` entry is a **Chain Partition** descriptor (verifies the public key only, not the content), so a `boot.img` re-signed with the same key flashes directly — **no bootloader unlock**, and **no vbmeta changes**.

Signing parameters must be inherited from the original `boot.img`, never invented:

| Parameter | Source |
|-----------|--------|
| `partition_size` | Original boot partition size (100663296 on this device) |
| `algorithm` | Original AVB algorithm |
| `rollback_index` | Original anti-rollback counter |
| `salt` | Original hash salt |
| `props` | Original os_version / fingerprint / security_patch |

### Where the skeletons live

All 5 skeletons are **hosted in this repository's Releases** and the build pulls them only from here:

| Kernel | release tag | rollback_index | `uname -r` inside the skeleton |
|---|---|---|---|
| 6.6.89 | `ColorOS_16_400_OPD_Boot` | 0 | `6.6.89-android15-8-g14220ae4ce65-ab13680582-4k` |
| 6.6.102 | `TB322FC_1.5.10.096` | 1738713600 | `6.6.102-android15-8-g06bc416365ef-ab14559830-4k` |
| 6.6.118 | `TB322_ZUXOS_1.5.10.183` | 1738713600 | `6.6.118-android15-8-g350f378eb496-ab14943902-4k` |
| 6.6.139 | `TB322_ZUXOS_2.5.10.018` | 1738713600 | `6.6.139-android15-8-g5d4cdf2ffe45-ab16023396-4k` |
| 6.6.144 | `TB322_ZUXOS_2.5.10.018` (reused) | 1738713600 | same as above |

Each is 100663296 bytes, `SHA256_RSA4096`, with a complete AVB footer. **There is no third-party fallback** — deleting a release's `boot.img` turns that version's build red, intentionally.

### Where the tools live

`avbtool.py` and `testkey_rsa4096.pem` are vendored in [`scripts/avb/`](scripts/avb/); see the README there for provenance and licensing. The build downloads no signing tools.

### Verifying a signed image

```bash
python3 scripts/avb/avbtool.py info_image --image boot.img | grep -E "Image size|Public key|Algorithm|Rollback Index:|Salt|Prop:"
```

Expected: `Public key (sha1): 2597c218...`, `Image size: 100663296`, `Algorithm: SHA256_RSA4096`, a `Rollback Index` matching the table above, and a `fingerprint` belonging to the target firmware.

### Flashing

⚠️ **This device can only be flashed via 9008/EDL.** Even with a writable partition and a working `dd` handle, the bootloader performs extra verification on the normal boot path; only EDL bypasses it. Back up the original `boot.img` first.

---

## ➕ Adding a New Kernel Version

You need **4 things**: source tarball, official `uname` suffix, official build time, and a signing skeleton. Miss any one and you get an unusable kernel.

### Step 1. Source tarball

```bash
# find the commit behind a tag
git ls-remote --tags https://android.googlesource.com/kernel/common \
  'refs/tags/android15-6.6.139_r00*'

# download via the +archive endpoint (server-side packing)
curl -L --fail -o 2026-11.tar.gz \
  "https://android.googlesource.com/kernel/common/+archive/<commit>.tar.gz"

# verify: top level is Makefile with no repo prefix, line endings must be LF
tar -tzf 2026-11.tar.gz | head -3
tar -xzOf 2026-11.tar.gz Makefile | sed -n '1,5p' | xxd | head -2
```

⚠️ **Never use `git archive` on Windows** — Git for Windows converts to CRLF and the SUSFS patch aborts with `different line endings`.

Upload it as a release tagged `common`, filename `<os_patch_level>.tar.gz`:

```bash
gh release create common 2026-11.tar.gz \
  --repo <you>/Build_Lenovo_sm8750-y700-4 \
  --title "common-refs_heads_android15-6.6" --prerelease
```

(You can skip this: leave `src_asset` empty and the build pulls from the AOSP archive, 1–2 minutes slower.)

### Step 2. Signing skeleton

Dump the official `boot.img` from the device:

```bash
adb shell su -c "dd if=/dev/block/by-name/boot_a of=/sdcard/boot.img"
adb pull /sdcard/boot.img
```

Publish it as a release named after the firmware version:

```bash
gh release create <firmware> boot.img --repo <you>/Build_Lenovo_sm8750-y700-4 \
  --title "<firmware> boot.img (signing skeleton)"
```

The skeleton must be the **full 96 MB with its AVB footer** — truncating the tail leaves `sign_boot.py` unable to read the signing parameters.

### Step 3. Edit the workflow in four places

Search for the previous version number and copy it:

| Location | What to set |
|----------|-------------|
| `options` | add the version |
| first `case` | `os_patch_level` + `releases` (the tag from step 2) + `src_asset` |
| second `case` | `DEFAULT_SUFFIX` (official `uname -r` minus the `6.6.x` prefix) |
| third `case` | `KERNEL_TIME` (the time part of the official `uname -v`) |

Both values must be extracted from the skeleton image, never typed from memory:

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

`DEFAULT_SUFFIX` is everything after `6.6.139` (including `-4k`); `KERNEL_TIME` is the time from `uname -v` (note the double space in `Aug  5`).

### Step 4. Verify

Run a build and check both artifacts:

```bash
# 1. is the kernel version string right?
python -c "
import re
print(re.search(rb'Linux version [^\x00]{0,160}', open('kernel','rb').read()).group(0).decode())
"

# 2. does the signed image exist and carry the right parameters?
python3 scripts/avb/avbtool.py info_image --image boot.img | grep -E "Public key|Rollback|Salt|Prop:"
```

---

## 🐛 Troubleshooting

### 1. SUSFS patch reports "does not match the kernel tree"

Error: `::error::SUSFS 补丁与当前内核树不匹配, 构建中止`, with `Hunk #1 FAILED at 101` in the log.

**Cause**: the SUSFS v2.4.0 patch (pinned at `f98f08223bbf`) targets a newer `android15-6.6` tree. `fs/proc/base.c` in `6.6.89` has no `#include <linux/dma-buf.h>` (that include only landed by 6.6.102), so the hunk carries one context line too many and fails. **Only 6.6.89 is affected.**

**Handling**: the workflow dry-runs the patch as-is, and on failure calls `scripts/adapt_susfs_patch.py` to drop context lines that do not exist in the target tree, then retries. Only context lines are touched; `+` / `-` lines are never modified. 6.6.102 and newer never enter that branch.

Manual reproduction:

```bash
patch -p1 --dry-run --forward < susfs.patch     # fails
python3 scripts/adapt_susfs_patch.py susfs.patch .
patch -p1 --forward < susfs.patch               # passes
```

### 2. Signing step fails

Three possibilities, and the error says which:

| Error | Cause | Fix |
|-------|-------|-----|
| `本仓库没有 <tag> 的 boot.img 骨架` | asset missing from Releases | add it per step 2 above |
| `boot 签名失败` | `avbtool` error or digest check failed | inspect the `[FAIL]` line; usually a corrupt or truncated skeleton |
| `digest MISMATCH` | skeleton's salt/algorithm do not match reality | replace with a complete official `boot.img` |

### 3. Build is green but there is no `Boot_*` artifact

This should no longer happen — signing is hard-failing. If you see it, check whether `enable_signed` was turned off.

### 4. Compilation failure

- Dependency download failures: re-run
- Cache corruption: run `Clear_All_Workflow`, then rebuild
- Source conflicts: find the failing patch step in the log

### Log markers

```
::error::   failure, build aborts
::warning:: warning, build continues (the feature may have been skipped)
[INFO]      signing parameters / kernel sizes
[CHECK]     digest verification result
[OK]        signing complete
```

---

## 🔗 Related

- [BakaSU](https://github.com/Baka-SU/BakaSU) (formerly ReSukiSU)
- [SUSFS](https://gitlab.com/simonpunk/susfs4ksu)
- [AOSP common kernel](https://android.googlesource.com/kernel/common)

---

## 📜 License

**GPL-3.0**. `scripts/avb/avbtool.py` is an unmodified AOSP file under MIT; its copyright header is preserved.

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
