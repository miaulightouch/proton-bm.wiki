# Setup

## Installation

Exit Steam before installing or updating Proton-BM.

Download a `.tar.xz` archive and its matching `.sha512sum` from the [latest release](https://github.com/miaulightouch/proton-bm/releases/latest). Choose `x86_64` for Intel/AMD systems, `x86_64_v3` only if your CPU supports x86-64-v3, or `arm64` for ARM64 systems.

Run the following in the download directory, replacing `archive` with the downloaded filename:

```bash
archive="proton-bm-11.0-20261005-4-slr-x86_64.tar.xz"
tools="$HOME/.local/share/Steam/compatibilitytools.d"

sha512sum -c "${archive%.tar.xz}.sha512sum" &&
mkdir -p "$tools" &&
tar -xJf "$archive" -C "$tools" &&
ln -sfnT "${archive%.tar.xz}" "$tools/Proton-BM"
```

For Flatpak Steam, set `tools` to `$HOME/.var/app/com.valvesoftware.Steam/data/Steam/compatibilitytools.d` instead.

The `Proton-BM` link selects the installed version. If `Proton-BM` is already a real directory, rename that directory before creating the link, keeping it as a backup. The link command refuses to replace a real directory. Keep any existing `user_settings.py` by copying it into the newly extracted version before switching the link.

### Proton-BM Latest wrapper

Install this wrapper once to add a fixed **Proton-BM Latest** entry in Steam:

```bash
mkdir -p "$tools/Proton-BM Latest" &&
cat > "$tools/Proton-BM Latest/compatibilitytool.vdf" <<'VDF'
"compatibilitytools"
{
  "compat_tools"
  {
    "Proton-BM Latest"
    {
      "install_path" "../Proton-BM"
      "display_name" "Proton-BM Latest"
      "from_oslist"  "windows"
      "to_oslist"    "linux"
    }
  }
}
VDF
```

The same manifest is available as `wrapper/compatibilitytool.vdf` in the source repository. The wrapper uses the complete Proton-BM installation, including its Steam Runtime requirement.

Restart Steam, open the game's **Properties → Compatibility**, enable **Force the use of a specific Steam Play compatibility tool**, and select **Proton-BM Latest**. Add a non-Steam game's Windows executable to Steam first.

To update, exit Steam, download the new archive and checksum, and repeat the first command block with the new filename. Keep the wrapper installed and restart Steam; the game keeps its **Proton-BM Latest** selection. The wrapper does not download updates or automatically choose among versioned installations. Keep the previous version directory if you want to switch back by changing the `Proton-BM` link.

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
