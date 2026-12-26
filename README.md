# Xiaomi 13T (`aristotle`) Device Tree — HyperOS 4 / Evolution X

## Specifications
- **Device**: Xiaomi 13T
- **Codename**: `aristotle`
- **SoC**: MediaTek MT6895 (Dimensity 8200 Ultra)
- **Firmware Baseline (`hos4` branch)**: HyperOS 4 (`OS4.0.2.0.XMFEUXM`, Android 16 vendor SDK 36 / Android 17 OTA SDK 37, Linux `6.12.69-android16-6`)
- **Supported Targets**:
  - **Evolution X**: `evolution_aristotle` (`lunch evolution_aristotle-userdebug`)
  - **Infinity-X**: `infinity_aristotle` (`lunch infinity_aristotle-userdebug`)
- **Vendor Baseline Switch**: `ARISTOTLE_VENDOR_BASELINE` (`hos4` default on this branch, `hos3`, `hos2`)

## Key Changes on `hos4`
- **Audio & Top Speaker**: Official HOS4 `audio_device.xml` (`aw_dev_0_prof=Music` across all 7 speaker/preload/turnoff paths), AIDL `audio_effects_config.xml`, and consolidated stock Xiaomi AIDL Dolby (`dolby/` MotoDolby HIDL and `vendor/lunaris/dolby` removed on `hos4`).
- **Wi-Fi**: 2.4/5 GHz only (6 GHz overlay disabled), `config_wifi_fast_bss_transition_enabled=false`, `hs20=1`, `pmf=1`, `sae_pwe=2`, `rsn_overriding=1`, `p2p_go_vht=1`.
- **Camera**: See [configs/camera/README.md](configs/camera/README.md) for the Xiaomi MTK parity/stability changes and GCam/Aperture notes.
- **Security**: Committed `leica-signing/` keystore removed from HEAD and ignored via `.gitignore`. *(Key history remains on earlier branches — rotate keys and purge history if distributing publicly.)*

See [docs/HOS3_HOS4_MIGRATION.md](docs/HOS3_HOS4_MIGRATION.md) for full HOS2 → HOS4 details.
