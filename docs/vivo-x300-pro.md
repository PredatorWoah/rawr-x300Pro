# Vivo X300 Pro V2514 full-resolution RAW

Tested on PD2502BF_EX_A_17.1.20.8.W30, Android 17, using the debug app built from upstream 2a5b6e94. This profile is limited to V2514. The V2502A and V2502DA retain their existing routes.

In Photo mode, tap the selected lens a second time to reveal its variants. Choose H1x or H3.5x. Choose 1x or 3.5x in that same menu to return to the normal stream. Leave the phone steady until saving completes.

| Variant | Camera | Preview RAW16 | Still RAW16 |
| --- | --- | --- | --- |
| H1x | 2 | 4096 x 3072 | 8192 x 6144 |
| H3.5x | 3 | 4080 x 3072 | 8160 x 6144 |

## Capture path

- Use the existing vivoFullSize gate with keepTemplateEntries and the automatic companion stream. This temporarily changes a device-wide Vivo setting. Background the app normally after testing so the gate can restore the prior value.
- Keep ai_highresolution and is_pro_mode at 1 in session parameters and requests.
- Apply current_ui_module 16 and advance_fullsize 1 only to the decision and still requests. Setting those on the live RAW preview caused capture preparation failures. Module 16 came from observing the stock Pro camera.
- Keep the full-size stream alongside the normal RAW viewfinder with two buffers and a single still. The decision request lets the sensor settle before exposure.
- For both lenses, full-size captures returned seamlessMode 259, highResolutionDngType 1 and sensorMode 1. LibRaw reported BGGR, white 1023 and black 64. Each row and column was populated. Switching lenses and reopening the app retained both variants in the installed user profile.

## Limits

Stock Pro RAW and SuperRAW both selected a maximum of 8160 x 6144 on the telephoto. Stock Photo used a JPEG stream at 16320 x 12288. A successful stream configuration at that size does not establish RAW support. On this firmware, tests returned empty frames, incomplete frames with only a 4080 x 3072 or 8160 x 6144 corner populated, or a capture timeout. No 200 MP route is enabled. The ultrawide remains at its standard size.

For repeat tests check the actual decoded DNG dimensions, pixel coverage and sensor result together. Do not infer success from a filename, stream declaration or compressed byte count.

A forced-mode experiment restarted the camera provider. Neither of the two installed variants sets forceSensorMode. After recovery the stock camera and both RAWR variants captured successfully. The temporary setting was verified at its original value of zero.

## Low light on v0.5.2

The H variants can fall back to 12.5 MP even when selected. Check the DNG dimensions after capture. The lens name alone does not establish the output resolution.

In Settings > Capture > Auto Exposure, select Rawr AE, Low ISO for Shutter / ISO Balance and 1/8 for Slowest Shutter. This permits longer exposures and can increase motion blur. On the same dim scene, H3.5x saved 4080 x 3072 at ISO 505 and 60 ms with the defaults. It saved 8160 x 6144 at ISO 292 and 296 with 100 ms after the adjustment. H1x saved 8192 x 6144 at ISO 97 and 70 ms. This does not guarantee full resolution in deeper darkness.

For the Camera2 test, keep the still ISO at 640 with a 60 ms exposure. At preview ISO 640 both cameras filled four of sixteen tiles. With a preview at ISO 100, both filled all sixteen and returned seamlessMode 259. Switching from ISO 640 to a low-ISO preview before the still also worked. A decision result should be checked for applied sensitivity because some callbacks still report the preceding high ISO.

The local V2514 controller now waits for a decision result at ISO 100 or below (or the sensor minimum if higher). It proceeds on the sixth result or the existing timeout if the gain never settles. The official v0.5.2 binary does not contain this change.

## Debug build verification with 5a80625

Verified on `10BFC41EFF00203` (`V2514`, Android 17) using `com.rawr.camera.debug` built from `c22e324` (containing `5a80625`) with Windows `glslc` host support in `app/src/main/cpp/CMakeLists.txt` and Python fallback in `native/image_scopes/CMakeLists.txt`. All six DNG captures were decoded host-side with `native/tinydng` (full Lossless JPEG decode, 4x4 grid tile coverage, and same-channel / adjacent-pixel repetition checks):

| File | Lens | Decoded RAW | CFA | Coverage | Mean | Peak min–max | `adj_eq` | Decision / result |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `RAWR_20261226_125729_077.dng` | `UW` | `4080 x 3060` | GRBG | 16/16 | 117.8 | 74–1023 | 0.123 | standard |
| `RAWR_20261226_125737_268.dng` | `1x` | `4096 x 3072` | BGGR | 16/16 | 120.4 | 117–1023 | 0.079 | standard |
| `RAWR_20261226_125800_952.dng` | `H1x` | `8192 x 6144` | BGGR | 16/16 | 126.4 | 115–1023 | 0.010 | preview ISO 89; `seamlessMode=259`, `highResolutionDngType=1`, `sensorMode=1` |
| `RAWR_20261226_125812_886.dng` | `3.5x` | `4080 x 3072` | BGGR | 16/16 | 163.8 | 85–968 | 0.076 | standard |
| `RAWR_20261226_125837_738.dng` | `H3.5x` | `8160 x 6144` | BGGR | 16/16 | 161.6 | 87–921 | 0.069 | waited `317 → 317 → 317 → 50`; `seamlessMode=259`, `highResolutionDngType=1`, `sensorMode=1` |
| `RAWR_20261226_125845_048.dng` | `H3.5x` | `8160 x 6144` | BGGR | 16/16 | 161.8 | 94–924 | 0.063 | waited `317 → 317 → 317 → 50`; `seamlessMode=259`, `highResolutionDngType=1`, `sensorMode=1` |

On both `H3.5x` shots at preview ISO 317, `fullSizeDecisionReady()` held submission through three stale ISO 317 decision callbacks and fired immediately when ISO 50 appeared on the fourth result. All six decoded DNGs reported black ~64, white 1023, and 16/16 populated tiles with no 2x2 replication. After `ui stop`, `no_backup/` contained no recovery journal and `dumpsys media.camera` showed all 8 camera devices healthy with no active clients.

## Daylight telephoto tests

At ISO 64, Vivo Photo configured a 16320 x 12288 JPEG with module 29 and real200mp_switch_on enabled. Its sensorScenario was [3, 2], also observed in SuperRAW. Combining a 200 MP JPEG target with a 50 MP RAW target yielded 50 MP RAW. Requests for 200 MP RAW still failed coverage checks in daylight. The Ultra's F85 result was not reproduced.

## MT6993 sensor selection on PD2502

The two device files under /odm/etc/camera named scenario_table_s5khp9pd2502.xml and scenario_table_s5khp9ultrapd2502.xml both list FULL_16CELL as sensor mode 10 under PHOTO_DEFAULT and REMOSAIC. The 200 MP comment applies to the sensor readout. The REMOSAIC table separately lists FULL_BAYER mode 9 at 50 MP and FULL_4CELL mode 13 with the 50M hint. The ordinary 3RD_APP entry lists BIN mode 0. These mode numbers are distinct from Camera2 sensorScenario values. Hint 110 occurs under FORCE_CAMERA_CHOOSE only.

In /vendor/etc/camera/sensormode-selector/PD2502.json the ultra_highresolution branch uses camera scenario 511. The REMOSAIC selector specifies sensor scenario 4. Compare this with the actual 3.5x Photo results below.

| Stock output, portrait orientation | sensorScenario | sensorScenarioCustomHint | seamlessMode |
| --- | --- | --- | --- |
| JPEG 6144 x 8160 | [3, 2] | [3, 259] | [2, 3, 0] |
| JPEG 12288 x 16320 | [3, 2] | [3, 259] | [2, 3, 0] |

Both reported real200mp_switch_on=1. None of these values alone can discriminate the two outputs. No native 200 MP RAW was established. The Ultra-style module 74 decision timed out. A subsequent 50 MP diagnostic with a manually supplied requestId and the small YUV companion restarted the provider. The specific cause is unknown. Keep those experimental requests out of the profile. After recovery, all eight camera devices returned, the official app saved a decoded 8192 x 6144 DNG, and stock Photo saved both resolutions above.

A separate per-still replay of the stock Photo sensorScenario [3, 2] and sensorScenarioCustomHint [3, 259] with a 16320 x 12288 RAW target produced camera device error 4 and a provider restart. Do not replay this combination. The preceding 50 MP control covered all 16 tiles. Key 40 returned to 0, the recovery journal was empty, and the official v0.5.2 H3.5x recovery capture decoded to 8160 x 6144 at ISO 92. No experimental sensor overrides are included in the installed profile.

## Live stock 200 MP watch & HAL binary findings (Dec 2026)

### Stock camera live session (`cmd media.camera watch`)
- **Photo 200 MP (`3.5x`, `IMG_20261226_123150.jpg`, 55.25 MB):**
  - Streams: `1440 x 1080` `SurfaceTexture` (`0x35`) preview + `16320 x 12288` `BLOB/JPEG` (`0x33`) still. No RAW stream.
  - Tags: `com.vivo.current_ui_module=29`, `vivo.control.ai_highresolution=0`, `vivo.control.ultra_highresolution=1`, `vivo.control.real200mp_switch_on=1` (no `is_pro_mode`, no `advance_fullsize`).
  - Result: `com.mediatek.control.capture.seamless.remosaicenable=1` (even at ISO 743, 10 ms).
- **Pro High-Res 50 MP (`3.5x`, `IMG_20261226_123053.dng`, 100.3 MB):**
  - Streams: `1440 x 1080` preview + `8160 x 6144` `RAW_SENSOR` + `8160 x 6144` `JPEG`.
  - Tags: `com.vivo.current_ui_module=16`, `vivo.control.ai_highresolution=1`, `vivo.control.advance_fullsize=1`, `vivo.control.is_pro_mode=1`; returned `vivo.parameter.highResolutionDngType=1` at ISO 359.

### HAL disassembly (`libvcf_core.so`, `libvcf_platform.so`, `libvivo.vas.adapter.vcf.so`, `libvivo.vaf.tunning.so`)
- `VASAdapterMetadataConvertVCF::getProRawCaptureControlInfo` (`0x1861e0`) enforces `preview_iso <= 500` (`0x1f4`) for 50 MP Pro RAW (`highResolutionDngType=1`, `seamlessMode=0x103` → `sensorScenario=4` `FULL_BAYER` mode 9).
- `DataConverter_V5::converterToScenario` (`libvcf_platform.so:0x378030`) maps `seamlessMode=0x300` (768) → `sensorScenario=3` (`MTK_SEAMLESS_FEATURE_SENSOR_SCENARIO_FULL_16CELL`, mode 10, `hint=0`).
- `SeamlessDecisionRule::processCaptureBuilder` (`libvcf_core.so:0x1fcdf4`) sets `seamlessMode=0x300` only when `sessionType == 0x304` or `0x1101` (not `0x600` Pro mode) and `VcfAlgoCaptureControlInfo->0x13 == 2` (`QUAD_4X4 200M`).
- `SceneParam::pRemosaic4x4Detect` (`libvivo.vaf.tunning.so:0xcc370`) requires `ultra_highresolution != 0`. With `real200mp_switch_on=1` it checks `luxIndex <= 200.0` and `adrcGain <= 2.3`; with `real200mp_switch_on=0` it checks `totalGain <= 4.0`, `expoTime <= 33 ms`, and `adrcGain < 2.3`.

### Safe Shot22 200 MP RAW probes (gate key 40 held until after `device.close()`, no synthetic keys)
| Probe | Preview | Key parameters | `sensorScenario` | `RAW_SENSOR 16320x12288` result |
| --- | --- | --- | --- | --- |
| `t22a` | YUV | `uiModule=29, aiHr=0, ultraHr=1, real200=1`, auto ISO 439, RAW only | `[3, 1]` | `COVERAGE=0/16` |
| `t22b` | YUV | Same + companion `JPEG 16320x12288` | `[3, 1]` | `COVERAGE=0/16` |
| `t22c` | YUV | Same + `ISO 100, 10 ms` | `[3, 1]` | `COVERAGE=0/16` |
| `t22d` | YUV | RAW only, `ISO 100, 10 ms`, `sensorScenario=[3,3], hint=[3,0]` | HAL overrode to `[3, 1]` | `COVERAGE=0/16` |
| `t22e` | YUV | `t22c` + `advance_fullsize=1` | — | Entered `RawShot` → `libremosaiclib_hp3.so` (`CHC_XTC_FW_V3::runDecodingNew+460`) and SIGSEGV'd (`memcpy(dst, NULL, 0x9000)`, missing 36 KB OTP data). Auto-recovered. |
| `t22f` | YUV | `t22e` with `noRaw=true, withJpeg=true` | — | Timed out at 15 s (no crash). |
| `t22g` | YUV | `real200=0, ISO 100, 10 ms, withJpeg=true`, `lux=545` | `[3, 1]` | `COVERAGE=0/16` |
| `t22h1–h3` | `ImageReader(PRIVATE)` | `uiModule=29` | — | `camerahalserver` SIGABRT (`P2S Init Condition Mismatch: MTKSession(1) vs FSP(0)`). Avoid `ImageReader(PRIVATE)`. |
| `t22i1–i2` | YUV | `EngineerRemosaicMode=1/2`, `real200=0, ISO 100, 10 ms`, `lux=542` | `[3, 1]` | `COVERAGE=0/16` |
| `t22j` | YUV | `uiModule=74, scenerySub=5, proRawOn=2, real200=0, lux=537` | `[3, 1]` | `COVERAGE=0/16` (`vivo.control.seamlessMode=[1]` reported) |
| `t22k` | YUV | `uiModule=29, proMode=1, real200=0, lux=245` | `[3, 1]` | `COVERAGE=0/16` |
| `t22s1` | `SurfaceTexture` | Exact stock tags (`uiModule=29, ultraHr=1, real200=1`) + `JPEG` | `[3, 1]` | `COVERAGE=0/16` |
| `t22s2` / `t22s2_raw` | `SurfaceTexture` | `real200=0, ISO 100, 10 ms` (with/without JPEG), `lux=502–529` | `[3, 1]` | `COVERAGE=0/16` |
| `t22s3` | `SurfaceTexture` | `uiModule=16, proMode=1, ultraHr=1, real200=0, lux=240` | unset | `COVERAGE=1/16` (12.5 MP `4080x3072` binned frame in top-left corner, peak 157) |

No safe combination produced genuine 200 MP RAW (`16320 x 12288`) on V2514; only 50 MP RAW (`H1x` `8192 x 6144`, `H3.5x` `8160 x 6144`) is supported and enabled.
