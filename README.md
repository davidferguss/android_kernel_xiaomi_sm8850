# Kernel for POCO F8 Ultra / Redmi K90 Pro Max (myron)

Qualcomm SM8850 (canoe) kernel, built from source for PixelOS 17 (Android 17).

Release string: `6.12.97-android16-7-gfd16b21e2b97-4k-Skyline`

## Repositories

Use the `pixelos-17` branch in all three. They must be built together.

| Repository | Contents |
|---|---|
| [android_kernel_xiaomi_sm8850](https://github.com/davidferguss/android_kernel_xiaomi_sm8850/tree/pixelos-17) | Qualcomm and Xiaomi kernel code, built-in and in-tree drivers, `myron` build targets (this repository) |
| [android_kernel_xiaomi_sm8850-modules](https://github.com/davidferguss/android_kernel_xiaomi_sm8850-modules/tree/pixelos-17) | External modules: graphics, display, camera, audio, WLAN, Bluetooth, touch, fingerprint, video, NFC |
| [android_kernel_xiaomi_sm8850-devicetrees](https://github.com/davidferguss/android_kernel_xiaomi_sm8850-devicetrees/tree/pixelos-17) | Device trees |

The core kernel is Google's unmodified GKI, `kernel/common` branch `android16-6.12-2026-12` (commit `fd16b21e2b97`). It is not stored here; `repo` downloads it. That is where the 6.12.97 version comes from, so the version in this repository's own `Makefile` does not matter.

## Firmware requirement

The phone must be running **HyperOS 4 (Android 17) firmware**. This kernel was tested with global OS4.0.2.0.XPMMIXM. On Android 16 firmware (OS3.0.303) it hangs at the boot logo.

## Building

The kernel is built with Kleaf (Bazel) as part of the ROM. You need a working PixelOS 17 tree and device and vendor trees for myron. The build was tested on Ubuntu 24.04.

Run every command from the root of the ROM tree.

### 1. Add the GKI and its toolchain

PixelOS ships a manifest for kernel 6.12 but does not enable it. Copy it and move it to the December 2026 GKI:

```bash
mkdir -p .repo/local_manifests
sed -e 's/android16-6.12-2026-06/android16-6.12-2026-12/g' \
    -e 's/45977ff0bb27e608bdf6357438d69ccaccddf2d8/15951b206b7cbe4ffa08c7896d4951a56853e4ba/' \
    -e 's/b19861150ed8d9d858e8999684f2160501e2dfd8/76966d4630d162be839165f37e349961a5724bac/' \
    .repo/manifests/snippets/kernel-6.12.xml > .repo/local_manifests/kernel-6.12.xml
grep kernel/common\" .repo/local_manifests/kernel-6.12.xml
```

The last command must show `android16-6.12-2026-12`. If it does not, the PixelOS manifest has changed since this was written: set that revision by hand.

### 2. Add the three kernel repositories

Create `.repo/local_manifests/myron-kernel.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
  <remote name="myron-kernel" fetch="https://github.com/davidferguss" />
  <project path="kernel/platform/kernel-6.12/vendor/xiaomi/sm8850" name="android_kernel_xiaomi_sm8850" remote="myron-kernel" revision="pixelos-17" />
  <project path="kernel/platform/kernel-6.12/vendor/xiaomi/sm8850-modules" name="android_kernel_xiaomi_sm8850-modules" remote="myron-kernel" revision="pixelos-17" />
  <project path="kernel/platform/kernel-6.12/vendor/xiaomi/sm8850-devicetrees" name="android_kernel_xiaomi_sm8850-devicetrees" remote="myron-kernel" revision="pixelos-17" />
</manifest>
```

If your device tree's `lineage.dependencies` or another manifest already adds these paths, remove those entries first. Then sync:

```bash
repo sync -c -j8
```

The kernel platform takes about 22 GB on disk.

### 3. Configure the device tree

`BoardConfigCommon.mk` in `device/xiaomi/sm8850-common` needs:

```make
TARGET_KERNEL_PLATFORM_TARGET := $(PRODUCT_DEVICE)_perf
TARGET_KERNEL_SOURCE := vendor/xiaomi/sm8850
TARGET_KERNEL_VERSION := 6.12
TARGET_KERNEL_BAZEL_FLAGS := --defconfig_fragment=//$(TARGET_KERNEL_SOURCE):arch/arm64/configs/skyline.fragment
```

The last line only adds `-Skyline` to the kernel name; leave it out to build without it. If you write your own suffix, keep the `6.12.97-android16-7` prefix, because Android reads it to check the kernel's compatibility.

In trees based on xt0032rus's, the source-built kernel must also be turned on with `TARGET_OPT_IN_OSS_KERNEL := true`.

### 4. Build

```bash
. build/envsetup.sh
lunch custom_myron-cp2a-userdebug
m kernel
```

Check the result:

```bash
strings out/target/product/myron/obj/KERNEL_OBJ/Image | grep -m1 "Linux version"
```

To build the whole ROM, with the kernel and its modules included:

```bash
m pixelos
```

Install the kernel as part of the ROM zip. The kernel, its modules and the device trees have to match, so flashing only `boot.img` over another build can leave the phone stuck at the logo.

## Changes in this branch

The base is xt0032rus's `lineage-24.0` branch (`e0a622a032fd`). On top of it, only this repository has changes:

- **Revert "ufs: Specify the RPMB reply buffer size when creating BSG queue"**: that commit needs a patched GKI; the revert lets the kernel build against Google's unmodified one.
- **arm64: configs: Add Skyline local version fragment**: the kernel name.

## Credits

- [xt0032rus](https://github.com/xt0032rus): the branch this one is based on, and fixes for myron
- [lolipuru](https://github.com/lolipuru): myron support, charging, MiTEE and UFS work, and the import of Xiaomi's drivers
- [AdarshGrewal](https://github.com/AdarshGrewal): Xiaomi thermal interface driver
- chandu078: modules and device tree work for canoe
- [LineageOS](https://github.com/LineageOS): kernel platform manifest and Kleaf integration in the build system
- [PixelOS](https://github.com/PixelOS-AOSP): the ROM this kernel is built for
- Google: Android Generic Kernel Image and Kleaf
- Qualcomm / CodeLinaro: SM8850 platform sources
- Xiaomi: published kernel sources

The full authorship of each change is in the git history.

## License

The kernel is licensed under GPL-2.0; see [COPYING](COPYING). Some files and external modules carry other licenses, stated in their headers or in the `LICENSE` and `NOTICE` files next to them.
