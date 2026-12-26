# HyperOS 3 / HyperOS 4 Migration Guide (`aristotle`)

This tree defaults to `ARISTOTLE_VENDOR_BASELINE ?= hos2` so it remains bootable on `OS2.0.214.0.VMFMIXM` (Android 15, Linux `5.10.236`).

## Verified HyperOS 4 Facts (`OS4.0.2.0.XMFEUXM`)
Extracted and SHA-256 verified from `aristotle_eea_global-ota_full-OS4.0.2.0.XMFEUXM-user-17.0-e778b7b844.zip`:
- **System / OTA**: Android 17 (SDK 37), `post-security-patch-level=2026-12-01`
- **Vendor / ODM**: `Xiaomi/aristotle_eea/aristotle:16/BP2A.250605.031.A3/OS4.0.2.0.XMFEUXM:user/release-keys` (`ro.vendor.build.version.sdk=36`, `ro.board.api_level=31`, `ro.board.api_frozen=true`)
- **Partition layout**: **no `init_boot` partition** — still `boot` (64 MB, v4), `vendor_boot` (64 MB, v4), `dtbo` (32 MB).
- **Kernel**: **Linux `6.12.69-android16-6-g0a1dc0413ec7-ab16271006-4k`**, LZ4-legacy compressed (**`Image.lz4`**, NOT `Image.gz`).
- **Kernel cmdline**: `bootopt=64S3,32N2,64N2 erofs.reserved_pages=64 bootconfig`
- **Bootconfig**: `kernel.rcu_nocbs=all`, `kernel.rcutree.enable_rcu_lazy=1`, `kernel.rcupdate.rcu_cpu_stall_cputime=1`
- **Vendor ABI**: 64-bit native `miodm_aristotle` (`ro.zygote=zygote64`, `ro.vendor.product.cpu.abilist=arm64-v8a`) with `.hbtf` translator files for legacy 32-bit `soundfx`.
- **VINTF**: `manifest version="9.0" target-level="202504"`, `system-sdk` `36`.
- **Top speaker (`aw_dev_0`)**: Official HOS4 `vendor/etc/audio_device.xml` switches **all 7** `aw_dev_0_prof` entries (Preload, `RCV_OUT` turnoff, `SPK_OUT` turnon/turnoff, `VOICE_SPK_OUT` turnoff, `speaker_output_top` turnon/turnoff) from `"Receiver"` to `"Music"`, keeping only `RCV_OUT_DEVICE_CTRL_PRE_PMU` turnon as `"Receiver"`. `aw882xx_acf.bin` and `AW_DSP.bin` are byte-identical to HOS2.
- **Wi-Fi**: HOS4 `wpa_supplicant.conf` adds `rsn_overriding=1`; `p2p_supplicant_overlay.conf` adds `p2p_go_vht=1`. Vendor props set `ro.hardware.wlan.vendor=mediatek`, `ro.hardware.wlan.chip=mt663x`, `ro.hardware.wlan.dbs=1`.

## HOS4 HAL & Module Changes (vs HOS2)
| Subsystem | HOS2 | HOS4 (`OS4.0.2.0.XMFEUXM`) |
|---|---|---|
| Audio HAL | HIDL `audio@7.1-impl-mediatek` | AIDL `android.hardware.audio.service-aidl.mediatek` + `audio_effects_config.xml` |
| Audio SmartPA kmod | `snd-soc-aw882xxV11.ko` | `snd-soc-aw882xx.ko` + `mtk-scp-audiocommon.ko` + `snd-soc-mtk-scp-ultra.ko` |
| GPU kmods | `mali_kbase_mt6895.ko` | `mali_kbase_mt6895_a16w.ko`, `mali_mgm_mt6895_a16w.ko`, `mali_prot_alloc_mt6895_a16w.ko` |
| Touch / FP kmods | `goodix_core.ko`, `xiaomi_touch.ko` | `goodix_core_aristotle.ko`, `xiaomi_touch_aristotle.ko`, `touch_boost.ko`, `mtk_ioctl_touch_boost.ko` |
| Graphics / HWC | `composer@2.3`, `allocator@4.0` | `composer@3.4` (`ro.vendor.composer_version=3.4`), `allocator-V2-service-mediatek.mt6895`, `mapper.mediatek.xml` |
| Security / KeyMint | `keymint@1.0-service.mitee` + `-v31` shims | `keymint@4.0-service.mitee`, `gatekeeper-service.mitee`, `identity-service.mitee@5.0` |
| DisplayFeature | HIDL `@1.0-service` | AIDL `vendor.xiaomi.hardware.displayfeature_aidl-service` (`ro.vendor.mtk.pq.aidl=true`, `sys.displayfeature_hidl=false`) |
| TouchFeature | HIDL `@1.0-service` | `/odm/bin/hw/vendor.xiaomi.hw.touchfeature-service` (AIDL) |
| Fingerprint | `/vendor/bin/hw/mfp-daemon` | `/odm/bin/hw/mfp-daemon` (`AHBF-V4-service.xml`, `fod-aidl.xml`) |
| Wi-Fi / Supplicant | HIDL `wifi@1.5` / `supplicant@1.4` / `hostapd@1.3` | AIDL `wifi@V3` / `supplicant@V4` / `hostapd@V3` |
| Dolby | `vendor.dolby_3_8_5.*` + `libswdap_3_8_5.so` | `vendor.dolby.dms.service`, `vendor.dolby.media.c2-default-service-dax`, AIDL soundfx (`libswdapaidl.so`, `libdlbvolaidl.so`, `libswspatializeraidl.so`, `libswgamedapaidl.so`, `libmisoundfx_mtk_aidl.so`, `libspatializermtkaidl.so`) |

## Steps to Switch to HyperOS 3 / HyperOS 4
1. **Extract blobs**:
   ```bash
   ARISTOTLE_VENDOR_BASELINE=hos4 ./extract-files.py /path/to/hos4-dump
   # (or ARISTOTLE_VENDOR_BASELINE=hos3 for HyperOS 3)
   ```
   `extract-files.py` keeps common fixups (`seclabel` stripping on all 10 vendor `.rc` files, full 7-line `audio_device.xml` `aw_dev_0_prof=Music` fix, `AHardwareBuffer` version clearing, shims) and skips HOS2-only `-v31`/`-v32`/`-v33`/`tinyxml2-vendorcompat` shims.
2. **Replace prebuilt kernel & modules**:
   - `prebuilt/Image.lz4` (HOS4) or `Image.gz` (HOS3)
   - `prebuilt/dtb/`, `prebuilt/dtbo.img`, `prebuilt/kernel-uapi-headers.tar.gz`
   - `prebuilt/modules/vendor_ramdisk/*.ko` + `modules.load` (194) + `modules.load.recovery` (201)
   - `prebuilt/modules/vendor_dlkm/*.ko` + `modules.load`
3. **Update `proprietary-files.txt`, VINTF & props**:
   - Switch `vintf/vendor/manifest.xml` (`target-level="202504"`), `vintf/vendor/compatibility_matrix.xml` (`<system-sdk> 36`), and copy the AIDL manifests from `/vendor/etc/vintf/manifest/` and `/odm/etc/vintf/manifest/`.
   - Copy `audio_effects_config.xml` (AIDL) for HOS4.
   - Update `BuildDesc` / `BuildFingerprint` in `infinity_aristotle.mk` to match the target firmware build.
   - Remove `libnetd_close_range_compat` once running the Linux `6.12` kernel (which natively supports `CLOSE_RANGE_CLOEXEC`).
4. **Build**:
   ```bash
   export ARISTOTLE_VENDOR_BASELINE=hos4   # or hos3
   lunch infinity_aristotle-userdebug
   ```
