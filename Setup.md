# Setup

## IIDX 27+

### Requirement

- PipeWire with a session manager that honors exclusive playback.
- TDJ: a compatible monitor running at 120 Hz.

With Proton-BM defaults, including ASIO name `XONAR SOUND CARD(64)`:

| Mode | Spice2x arguments | Extra ENV |
| --- | --- | --- |
| LDJ / WASAPI | `-iidxsounddevice wasapi` | None |
| TDJ / ASIO | `-iidxtdj` | None |

If the prefix overrides the Wine audio driver, add `WINE_AUDIO_DRIVER=pipewire` for WASAPI.

## REFLEC BEAT

Do not use the Linux variant of spice2x, or multitouch will not work.
