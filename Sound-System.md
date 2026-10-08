# Sound System

WASAPI exclusive playback uses Wine's PipeWire driver. Launch with `WINE_AUDIO_DRIVER=pipewire`. Proton-BM disables simulated exclusive mode by default; set `PROTON_MMDEV_FAKE_EXCLUSIVE=1` to use that fallback.

Playback uses two negotiated buffer periods. Refill events follow audio actually consumed by PipeWire. PipeWire still controls routing, channel mixing and sample-rate conversion. `WINEPIPEWIRE_RT=1` runs callbacks on PipeWire's audio processing thread; real-time priority depends on system permissions. The game's AVRT/MMCSS audio thread scheduling is unsupported.

Exclusive playback requires event callbacks, matching buffer duration and period, and full-buffer submissions. Exclusive recording and ASIO-to-Linux drivers are unsupported. If the output device disappears, the application must reopen it.

A game's multichannel output and the device's stereo output are different. Spice's `-downmix front` keeps FL and FR when the source has a valid channel mask, discarding the other channels. Audio carried only on discarded channels is lost. Without a source channel mask, Spice instead sums alternating channels into left and right.

WinMM matches audio devices by ID and can enumerate available devices even when no default device exists. DirectSound applies effects in the source format before sample-rate and channel conversion. See [dsdmo.dll](dsdmo.dll) for effects and native DLL setup.
