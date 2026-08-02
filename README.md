# Android Device Xiaomi Spinel - Prebuilt Kernel Tree

Prebuilt kernel tree for Redmi Note 15 4G (spinel).

Extracted from the OS2.0.212.0.VPGMIXM (Android 15) dump via
`.github/workflows/extract-kernel.yml`.

## Layout

```
Image.gz                # kernel image (gzip)
dtbo.img                # device tree overlay image
dtb.img                 # device tree image (concatenated, from vendor_boot)
modules_dlkm/           # vendor_dlkm kernel modules (.ko + modules.load)
modules_ramdisk/        # vendor_boot ramdisk kernel modules (.ko)
modules.load            # modules.load (vendor_dlkm)
modules.load.recovery   # modules.load.recovery (vendor_boot ramdisk)
modules.load.vendor_ramdisk   # modules.load (vendor_boot ramdisk)
kernel-headers/         # kernel UAPI headers (from kernel source, not dump)
```

## Usage

Place the tree at `device/xiaomi/spinel-kernel` via local manifest, e.g.:

```xml
<project name="<owner>/android_device_xiaomi_spinel-kernel"
         path="device/xiaomi/spinel-kernel" />
```

The device tree (`android_device_xiaomi_spinel`) references it as
`KERNEL_PATH` in `BoardConfig.mk` for `TARGET_PREBUILT_KERNEL`,
`TARGET_PREBUILT_DTB` and `BOARD_PREBUILT_DTBOIMAGE`.

