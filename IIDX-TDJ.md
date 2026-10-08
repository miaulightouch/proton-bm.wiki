# IIDX TDJ

Use DXVK with the stock Spice `-iidxtdj` option. Set these variables for the launch:

```sh
STEAM_COMPAT_DATA_PATH=/path/to/game-compatdata \
STEAM_COMPAT_CLIENT_INSTALL_PATH=/path/to/Steam \
DXVK_CONFIG="d3d9.presentInterval=0;dxvk.maxFrameRate=120" \
DXVK_FRAME_RATE=120 \
/path/to/Proton/proton run /path/to/spice64.exe \
  -iidxtdj -w -iidxsounddevice wasapi
```

This disables D3D9 VSync and caps rendering at 120 FPS for that launch. A 60 Hz panel still displays at 60 Hz, and the target is not guaranteed if the hardware cannot sustain it.

Builds that include the helper provide `iidx-tdj.sh` at the package root. It applies the same settings while preserving any existing `DXVK_CONFIG` entries; use it in place of the manual environment variables.

For IIDX 31, keep the AVS model name as `LDJ`. Enable the matching **Force TDJ Mode** patch in Spice's Patch Manager and auto-apply it at startup when the game build requires it. Normal Patch Manager use applies this setting in memory; leave the **Overwrite game files** action unused.

Run from the game's directory. The compatdata path is the existing directory containing `pfx`; retain the game's other launch settings. In Faugus, add the package-root helper's full path after the existing environment variables in **Launch Arguments** when that helper is available. Without the helper, add the two variables from the example there. Add `-iidxtdj -w -iidxsounddevice wasapi` to **Game Arguments**, retaining the game's other options. Windowed TDJ provides a separate subscreen window; a physical touchscreen is optional. Audio channel routing and effects are covered in [Sound System](Sound-System) and [dsdmo.dll](dsdmo.dll).
