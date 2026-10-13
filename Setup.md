# Setup

> [!WARNING]
> WASAPI exclusive and ASIO playback also require exclusive access to the PipeWire output device.

## IIDX 27+

### Requirement

- PipeWire with a session manager that honors exclusive playback.

With Proton-BM, ASIO is enabled by default in IIDX 27+.

| Mode | Spice2x arguments |
| --- | --- |
| WASAPI exclusive | `-iidxsounddevice wasapi` |
| TDJ | `-iidxtdj` |

## REFLEC BEAT

Do not use the Linux variant of spice2x, or multitouch will not work.
