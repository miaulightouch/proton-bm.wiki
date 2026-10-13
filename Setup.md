# Setup

## IIDX 27+

### Requirement

- PipeWire

The following minimal settings assume a Proton-BM build with native ASIO support, the default audio configuration, and no conflicting SpiceCfg or environment overrides. Audio playback is experimental.

| Mode | Spice2x arguments | Additional environment variables |
| --- | --- | --- |
| LDJ with WASAPI exclusive | `-iidxsounddevice wasapi` | None |
| TDJ with native ASIO | `-iidxtdj` | None |

Proton-BM enables PipeWire by default, defaults `PROTON_MMDEV_FAKE_EXCLUSIVE` to `0`, and registers its ASIO driver as `XONAR SOUND CARD(64)` by default. No ASIO enable switch or explicit `PROTON_ASIO_DEVICE_NAME` value is required.

LDJ needs explicit WASAPI selection because Spice2x otherwise detects the default Xonar registration and selects ASIO. For TDJ, `-iidxtdj` enables the cabinet mode; ASIO is selected by that same automatic detection. The TDJ command assumes a compatible monitor running at 120 Hz and needs no additional display workaround arguments.

If an existing prefix is configured to use another Wine audio driver, set `WINE_AUDIO_DRIVER=pipewire` for the WASAPI path.

Exclusive playback requires a session manager that honors exclusive requests. Deliberate manual PipeWire linking is outside the supported scope.

## REFLEC BEAT

Do not use the Linux variant of spice2x, or multitouch will not work.
