<p align="center">
  <img src="docs/assets/rawr-logo.png" alt="Rawr logo" width="200">
</p>

# Rawr

An Android RAW based camera application with GPU image processing, film simulation, JPEG/DNG
capture, video recording, and DNG renderer.

Requires RAW camera access and compatible Vulkan hardware. General device compatibility is not yet established.

## vivo X300 Pro (V2514) — Verified RAW Support

Tested on `PD2502BF_EX_A_17.1.20.8.W30` (Dimensity 9500 / MT6993, Android 17). Native **50 MP RAW DNG** works reliably on both the Main (`H1x`) and 3.5x Telephoto (`H3.5x`) lenses — including in indoor/dim light — alongside standard 12.5 MP RAW on UW, 1x, and 3.5x. Every captured DNG was fully decoded pixel-by-pixel with `native/tinydng` (16/16 populated tiles, black ≈ 64, white = 1023, no 2×2 upscaling/replication).

| Lens | Resolution | CFA | Status | Notes |
| --- | --- | --- | --- | --- |
| `UW` | `4080 x 3060` (12.5 MP) | GRBG | Working | 16/16 tiles verified |
| `1x` | `4096 x 3072` (12.5 MP) | BGGR | Working | 16/16 tiles verified |
| `3.5x` | `4080 x 3072` (12.5 MP) | BGGR | Working | 16/16 tiles verified |
| **`H1x`** | **`8192 x 6144` (50 MP)** | BGGR | **Working** | `seamlessMode=259`, `highResolutionDngType=1`, `sensorMode=1` |
| **`H3.5x`** | **`8160 x 6144` (50 MP)** | BGGR | **Working** | Verified at preview ISO 317 → settles to ISO 50 before capture |
| `200 MP RAW` | `16320 x 12288` (cam 3) | — | Blocked in HAL | Stock 200 MP is JPEG-only; RAW attempts yield `0/16`, `1/16`, or OTP crash |

- **How 50 MP RAW works (`H1x` / `H3.5x`):** In Photo mode, tap the selected `1x` or `3.5x` lens a second time to pick `H1x` or `H3.5x`. Under the hood, RAWR acquires Vivo's `vivoFullSize` gate (key 40, restored to `0` on close) and sends Pro High-Res tags (`ai_highresolution=1`, `is_pro_mode=1`, `current_ui_module=16`, `advance_fullsize=1` on decision/still). Because Vivo's HAL drops back to 12.5 MP above `preview_iso > 500` (`getProRawCaptureControlInfo`), commit `5a80625` (`fullSizeDecisionReady()`) waits up to 6 decision callbacks for `ISO <= 100` (or the sensor minimum) so stale high-ISO frames don't trigger a fallback. On live indoor tests at preview ISO 317, it waited three callbacks, fired on the fourth at ISO 50, and saved full `8160 x 6144` DNGs.
- **Why 200 MP RAW isn't enabled:** Live `cmd media.camera watch` confirmed the stock camera's 200 MP mode configures only `SurfaceTexture 1440x1080` + `JPEG 16320x12288` with **no RAW stream** (`ui_module=29`, `ultra_highresolution=1`, `real200mp_switch_on=1`). HAL disassembly (`libvcf_core.so`, `libvcf_platform.so`, `libvivo.vaf.tunning.so`) plus safe Camera2 probes showed 200 MP `RAW_SENSOR` requests either get overridden to `sensorScenario=[3,1]` (`0/16` empty buffer), populate only a 12.5 MP corner (`1/16`), or crash `vendor.vivo.hardware.camera3rd.provider@1.0-service` in `libremosaiclib_hp3.so` on a NULL 36 KB OTP pointer when `advance_fullsize=1` is forced.
- **Windows build fixes:** Added NDK `windows-x86_64` `glslc` selection in `app/src/main/cpp/CMakeLists.txt` and host Python fallback when `uv` is absent in `native/image_scopes/CMakeLists.txt`.

Full test tables, logcat traces, and HAL reverse-engineering notes are in [docs/vivo-x300-pro.md](docs/vivo-x300-pro.md).

## Build

Use JDK 17 and an Android SDK on macOS, Linux, or Windows (`uv` optional on Windows for `embed_spirv.py`). Install the pinned components:

```sh
sdkmanager 'platforms;android-36' 'build-tools;36.0.0' 'ndk;29.0.14206865' 'cmake;3.31.6'
export ANDROID_HOME=/path/to/android-sdk
./gradlew :app:assembleDebug
```

Debug APK: `app/build/outputs/apk/debug/app-debug.apk`.
Install explicitly with `adb install -r <apk>`. The debug application ID is
`com.rawr.camera.debug`; release uses `com.rawr.camera`.

See [build and signing](docs/build.md), [native architecture](app/src/main/cpp/ARCHITECTURE.md),
and [native modules](native/README.md).

## Checks

```sh
./gradlew :app:testDebugUnitTest :app:testReleaseUnitTest :app:lintDebug :app:lintRelease
cmake -S tests -B tmp/host-tests -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build tmp/host-tests --parallel 4
ctest --test-dir tmp/host-tests --output-on-failure
uv run --no-project tools/release/repository_hygiene.py
```

See [host tests](tests/README.md) for dependencies and sanitizers, and
[offline replay](docs/replay.md) for the retained MoltenVK tools and limitations.


## License

See [LICENSE](LICENSE), [NOTICE](NOTICE), and [third-party notices](THIRD_PARTY_NOTICES.md).
