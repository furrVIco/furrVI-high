# FurrVI HIGH

The **HIGH** (visuals) build of [FurrVI](https://github.com/furrVIco): enhanced lighting and reflections for the best look. It needs an **NVIDIA RTX** GPU.

The host is TrustNo1's VIctory-NVIDIA, with DLSS through NVIDIA Streamline and scene lighting: nights stay dark, lamps light up, and you get reflections and water volumetrics. Ray tracing is optional.

## Install

Use the **FurrVI launcher**:

1. Pick **HIGH**.
2. Click **Download**.
3. Click **Play**.

The launcher takes the latest release from this repository. It adds the FurrVI mod menu and the emotes to your game, then starts this build's `Launch-FurrVI.ps1` with your game folder.

You need your own copy of the game: no game files are included here. Your saves and settings live in `%LOCALAPPDATA%\FurrVI\high`, so updating or deleting the build keeps them.

## Releases

Each release has two zips:

| Zip | What it is |
|---|---|
| `furrVI-high-<version>.zip` | the build the launcher downloads |
| `furrVI-high-<version>-source.zip` | the complete source of the host as built |

## Licence

- **Host and `viper.exe`:** GPL-3.0-or-later; see `LICENSE` and each build's `LICENSES` and `SOURCE.txt`.
- **`bin\streamline\`:** NVIDIA's Streamline/DLSS runtime, redistributed under NVIDIA's licences, which are included beside the files.
