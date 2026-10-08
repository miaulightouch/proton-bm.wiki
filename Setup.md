# Setup

## IIDX 27+

### Requirement

- PipeWire

### Audio Effects

- **Built-in (experimental):** No setup needed. Some effects do not work properly.
- **Native:**

  1. Place `assets/dsdmo-register.bat` and the x64 `dsdmo.dll` beside `spice64.exe`.
  2. Run the batch file in the game's prefix using winetricks/protontricks, or Faugus's **Edit → Tools → Run**.
  3. Set `WINEDLLOVERRIDES=dsdmo=n`.

  To return to the built-in effects, set `WINEDLLOVERRIDES=dsdmo=b`.

## REFLEC BEAT

Do not use the Linux variant of spice2x, or multitouch will not work.
