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
