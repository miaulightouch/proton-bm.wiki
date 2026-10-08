# dsdmo.dll

## Builtin effects

Proton-BM provides I3DL2 Reverb, Waves Reverb, ParamEq, Gargle, Echo, Chorus, Flanger, Compressor and Distortion. Reverbs use FAudio; the other effects use builtin DSP. Effects process mono or stereo PCM8, PCM16 and float32 audio in place, including full-width `WAVE_FORMAT_EXTENSIBLE` formats. Reverbs require 20–48 kHz.

Parameter changes preserve effect history; format changes and resets clear it. Presets, queued DMO processing, cloning and latency queries are unsupported. I3DL2 quality settings do not change processing. Effect output approximates Windows behavior and is not guaranteed to sound identical.

## Native effects

To use Microsoft's x64 effects, place matching, user-supplied `dsdmo.dll` and `msdmo.dll` beside `natives/register.bat`. These DLLs are not included in Proton-BM. Close the game and register them in its existing 64-bit Wine prefix or Proton compatdata.

For Wine, replace the paths below with your prefix and repository locations:

```sh
WINEPREFIX=/path/to/game-prefix wine cmd /c 'Z:\path\to\Proton-BM\natives\register.bat'
```

For Proton, use the game's compatdata root (the directory containing `pfx`), Proton runner and Steam installation:

```sh
STEAM_COMPAT_DATA_PATH=/path/to/game-compatdata \
STEAM_COMPAT_CLIENT_INSTALL_PATH=/path/to/Steam \
/path/to/Proton/proton run cmd /c 'Z:\path\to\Proton-BM\natives\register.bat'
```

Keep both DLLs in that folder, set the game's launch environment to `WINEDLLOVERRIDES="dsdmo=n;msdmo=n"`, and restart it. In Steam launch options, use `WINEDLLOVERRIDES="dsdmo=n;msdmo=n" %command%`. Registration alone does not set this permanently. Only `dsdmo.dll` needs registration; neither DLL needs copying to `system32`.

Native overrides bypass Proton-BM's builtin effects. Set `WINEDLLOVERRIDES="dsdmo=b"` to return to the builtin implementation.
