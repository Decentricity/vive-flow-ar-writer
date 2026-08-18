# Vive Flow AR Writer

A horizon-locked writer for the [HTC Vive Flow](https://www.vive.com/us/product/vive-flow/specs/).

This is **AR Writer**, grown from [Flow HUD](https://github.com/Decentricity/vive-flow-hud): the same dual-eye passthrough visor, plus a black text box that is pinned to the artificial horizon and rotates with your head. Native Android `EditText` cannot do that, so the box is drawn on the canvas. A Bluetooth keyboard types into it.

HUE tile: **AR Writer**.

<p align="center">
  <img src="docs/ar-writer.jpg" alt="AR Writer dual-eye HUD with horizon-locked lorem ipsum box" width="100%">
</p>

## Run

```bash
export ANDROID_SDK_ROOT=/path/to/sdk
./build.sh
SERIAL=FA22B2S00442
adb -s "$SERIAL" install -r ar-writer.apk
adb -s "$SERIAL" shell pm grant com.decentricity.arwriter android.permission.CAMERA
adb -s "$SERIAL" shell am start -n com.decentricity.arwriter/.MainActivity
```

Pair a Bluetooth keyboard on the glasses, then type. Backspace and Enter work. The box stays selected so keys do not fall through to the rest of the HUD.

Volume **up** is primary click, volume **down** is secondary. The reticle (view center) is the pointer and plays a click pulse. Hook `onGazeClick(boolean primary)` to hit-test the text box or anything else; see [Flow HUD](https://github.com/Decentricity/vive-flow-hud#gaze-mouse).

Treat the Flow as an untrusted Android 9 display. Do not put secrets on it.

## Layout

| Path | |
| --- | --- |
| `src/com/decentricity/arwriter/MainActivity.java` | Dual-eye HUD, horizon, canvas text box, keyboard |
| `src/com/decentricity/arwriter/CameraBank.java` | Two Camera2 preview streams |
| `AndroidManifest.xml` | `VRAPP` launcher entry |

Stereo HIT, camera letterbox, and live (unsmoothed) horizon math are the same as Flow HUD. MIT license.
