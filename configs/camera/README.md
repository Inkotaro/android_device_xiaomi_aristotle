# Xiaomi 13T (`aristotle`) Camera Stability & Quality Notes

## Applied Fixes (Stock HOS4 + `duchamp`/`plato` MTK Parity)
1. **Private & Aux Stream Access**:
   - `persist.vendor.camera.privapp.list=com.android.camera,org.lineageos.aperture,com.google.android.GoogleCamera`
   - `vendor.camera.aux.packagelist` covers Aperture, MiuiCamera, OpenCamera, and GCam variants (`GoogleCamera`, `MGC`, `snapcam`) so all rear sensors are accessible:
     - Main: **IMX707** (50 MP)
     - 2× Telephoto: **OV50D** (50 MP)
     - Ultrawide: **OV13B10** (12 MP)
     - Front: **IMX596** (20 MP)
2. **Stock HOS4 ISP & Extension Flags**:
   - `ro.camerax.extensions.enabled=true` — enables Xiaomi vendor CameraX extensions (Night, HDR, Bokeh) for AOSP/3rd-party apps.
   - `persist.sys.miui.camera.version=mtk`
   - `ro.camera.disableHeicUltraHDR=true` — avoids UltraHDR HEIC encoder crashes on MTK.
   - `vendor.mfll.release.time=500` — releases MFLL multi-frame low-light buffers cleanly to prevent OOM/hangs.
   - `ro.vendor.camera.enableLazyHal=false` — prevents `camerahalserver` teardown/re-init races.
   - `chmod 0666 /proc/ppb/ppb_camera_power` in `init.mt6895.rc` (from HOS4 `camerahalserver.rc`).
3. **Leica MiuiCamera Notes**:
   - Stock HOS4 `odm/etc/camera/{cameracustomize,cameraopt,cameraopt_reclaim}.json` replace HOS2's `camerabooster.json`.
   - When repackaging `MiuiCamera.apk` via `leica/patch_camera.py`, supply your own **private** keystore via `--keystore` and `CAMERA_KEYSTORE_PASSWORD` (do not commit keystores).
   - For non-Leica AOSP apps, **GCam** (e.g., LMC 8.4 / AGC with an `aristotle` XML tuning IMX707/OV50D/OV13B10/IMX596) provides the closest stock dynamic range and stability because it talks directly to Camera2/RAW instead of MIUI framework hooks.
