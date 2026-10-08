# Setup

## IIDX 27+

### Audio

PipeWire is required. Proton-BM selects it automatically when available.

### Audio Effects

**Built-in — experimental:** No extra files are needed. Some effects do not work correctly yet.

**Native:** Use Windows' x64 `dsdmo.dll`. Proton-BM does not include it.

1. Place `assets/dsdmo-register.bat` and `dsdmo.dll` beside `spice64.exe`.
2. Run the batch file in the game's prefix using winetricks/protontricks, or Faugus's **Edit → Tools → Run**.
3. Set `dsdmo=n` in the game's `WINEDLLOVERRIDES`, keeping other DLL overrides and separating entries with `;`. If none exists, set `WINEDLLOVERRIDES=dsdmo=n`.

To return to the built-in effects, remove the native effects override from `WINEDLLOVERRIDES`. If it is the only entry, remove the variable.

## REFLEC BEAT

Use the regular spice2x executable. Do not use the executable under `extra/linux`; it does not support touch input.
