# IIDX Audio Effects

## Built-in effects — experimental

Proton-BM includes DirectSound effects without extra files. Some effects do not work correctly yet.

## Native effects

For 64-bit IIDX, native effects use matching x64 `dsdmo.dll` and `msdmo.dll` from Windows. Supply these files yourself; Proton-BM does not bundle them.

1. Close IIDX.
2. Download [register.bat](https://github.com/miaulightouch/proton-bm/blob/bm_11.0_20261001/main/natives/register.bat) into `natives/`, put both DLLs beside it, and keep the folder in that location.
3. In Faugus, open the IIDX entry's **Edit → Tools → Run** and select `natives/register.bat`. This registers the effects using the game's prefix and Proton runner.
4. Under **Tools → Launch Settings → Launch Arguments**, set `dsdmo=n` and `msdmo=n` in the existing `WINEDLLOVERRIDES` value. Separate entries with `;` and preserve the other DLL overrides. If there is no existing override, add:

   ```text
   WINEDLLOVERRIDES=dsdmo=n;msdmo=n
   ```

5. Restart IIDX.

To return to the built-in effects, change only `dsdmo=n` to `dsdmo=b`, keep the other overrides, and restart IIDX.
