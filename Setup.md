# Setup

> [!WARNING]
> WASAPI exclusive and ASIO playback also require exclusive access to the PipeWire output device.

## IIDX 27+

### Requirement

- PipeWire with a session manager that honors exclusive playback.

### Audio Mode

Different mode run with different backend, use WASAPI if ASIO bugged.

| Mode | Spice2x arguments | Note
| --- | --- | --- |
| ASIO | none | default
| WASAPI exclusive | `-iidxsounddevice wasapi` |  |

## REFLEC BEAT

Do not use the Linux variant of spice2x, or multitouch will not work.
