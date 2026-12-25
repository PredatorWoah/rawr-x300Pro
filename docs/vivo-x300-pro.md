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
