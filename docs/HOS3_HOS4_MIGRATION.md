# HyperOS 3 / HyperOS 4 Migration Checklist (`aristotle`)

This tree defaults to `ARISTOTLE_VENDOR_BASELINE ?= hos2` so it remains bootable on `OS2.0.214.0.VMFMIXM` (Android 15).
When you have a HyperOS 3 (`OS3.0.x.WMFMIXM`/`WMFEUXM`, Android 16) or HyperOS 4 firmware dump:

## 1. Extract Blobs
```bash
ARISTOTLE_VENDOR_BASELINE=hos3 ./extract-files.py /path/to/hos3-dump
# or
ARISTOTLE_VENDOR_BASELINE=hos4 ./extract-files.py /path/to/hos4-dump
```
`extract-files.py` automatically:
- Keeps common fixups (`seclabel` stripping across all 10 vendor `.rc` files, `audio_device.xml` `SPK_OUT_DEVICE_CTRL_PRE_PMU` `aw_dev_0_prof=Music` fix, `AHardwareBuffer` version clearing, `libbase_shim`, `libaudioclient_shim`, `libcamera_ispinterface_shim`).
- Skips HOS2-only `-v31` KeyMint, `-v32` `libutils`, `-v33` `libstagefright_foundation`, and `tinyxml2-vendorcompat` shims.

## 2. Update Prebuilt Kernel & Modules
Replace from the target HOS3/4 `boot`, `vendor_boot`, `dtbo`, and `vendor_dlkm` images:
- `prebuilt/Image.gz`
- `prebuilt/dtb/`
- `prebuilt/dtbo.img`
- `prebuilt/kernel-uapi-headers.tar.gz`
- `prebuilt/modules/vendor_ramdisk/*.ko` + `modules.load` + `modules.load.recovery`
- `prebuilt/modules/vendor_dlkm/*.ko` + `modules.load`

Also check `init_boot` / `system_dlkm` / `odm_dlkm` layout changes in `modules.mk` and `BoardConfig.mk`.

## 3. Update `proprietary-files.txt`, VINTF & Build Flags
Already labeled in `sepolicy/vendor/file_contexts`, ready for the HOS3/4 dump:
- **KeyMint**: `vendor/bin/hw/android.hardware.security.keymint@1.0-service.mitee` → `@4.0-service.mitee` (check actual version in dump).
- **DisplayFeature**: HIDL `vendor.xiaomi.hardware.displayfeature@1.0-service` → AIDL `vendor.xiaomi.hardware.displayfeature_aidl-service`.
- **TouchFeature**: HIDL `vendor.xiaomi.hw.touchfeature@1.0-service` → `/odm/bin/hw/vendor.xiaomi.hw.touchfeature-service`.
- **Fingerprint**: `/vendor/bin/hw/mfp-daemon` → `/odm/bin/hw/mfp-daemon`.
- **VINTF**: copy/update `vintf/vendor/manifest.xml` (`target-level`), `vintf/vendor/compatibility_matrix.xml` (`<vendor-ndk>` / `<system-sdk>` from `31` to the dump's exact vendor API level), and the exact AIDL displayfeature/touchfeature manifest XMLs from the dump's `/vendor/etc/vintf/manifest/` and `/odm/etc/vintf/manifest/`.
- **Build props**: update `BuildDesc` and `BuildFingerprint` in `infinity_aristotle.mk` to match the target HOS3/4 firmware build.
- **Audio firmware check**: compare the dump's `vendor/firmware/aw882xx_acf.bin` header (`M12A` expected for Aristotle vs `M12` in the current HOS2 vendor tree) and `vendor/etc/smartpa_param/AW_DSP.bin`.

## 4. Build
```bash
export ARISTOTLE_VENDOR_BASELINE=hos3   # or hos4
lunch infinity_aristotle-userdebug
```
`BoardConfig.mk` and `device.mk` automatically switch to:
- `rootdir/fstab.mt6895.hos3` (retains `ext4` fallbacks for `*_dlkm`, `vendor_boot`/`init_boot`/`modem` emmc nodes, and `# zram` for `swapon_all`).
- Non-flattened APEX (drops `OVERRIDE_TARGET_FLATTEN_APEX := true`).
- Drops legacy HOS2 `-v31`/`-v32` compat packages.
