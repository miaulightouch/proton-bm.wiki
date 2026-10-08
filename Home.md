# Proton-BM

Proton-BM adds Bemani-focused compatibility improvements to Proton-CachyOS. See [IIDX TDJ](IIDX-TDJ) for an optional 120 FPS setup, [Sound System](Sound-System) for audio behavior and setup, and [dsdmo.dll](dsdmo.dll) for DirectSound effects and optional native DLLs.

## Multitouch

Windows 8 pointer input is available on XWayland and Wayland. Pointer history contains only the current frame. Touch injection, gestures and some extended device queries are unsupported.

## Media Playback

ASF playback uses the existing GStreamer reader to handle WMA/WMV packet and seeking compatibility. Decoding requires GStreamer and the appropriate codec plugins; WMA decoding is already available upstream. DirectShow accepts both `VideoInfo` and `VideoInfo2` video formats, including ASF sources, and allocates frame buffers for the negotiated image size.

## Shader Compatibility

The shader compiler handles the Shader Model 2 `sincos` instruction across supported SM2 profiles. This applies to both Wine's bundled compiler and the external vkd3d compiler.
