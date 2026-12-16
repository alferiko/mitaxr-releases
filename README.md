<p align="center">
  <img src="docs/images/mitavr.png" width="264" height="264" alt="Mita wearing a VR headset, the MitaXR icon">
</p>

<h1 align="center">MitaXR · 0.6.2</h1>

<p align="center">
  <a href="README.ru.md">Русский</a> · <strong>English</strong> ·
  <a href="https://github.com/alferiko/mitaxr-releases/releases/download/v0.6.2/MitaXR-0.6.2.apk"><strong>Download APK</strong></a> ·
  <a href="#mitaxr-cache-builder">Cache Builder</a> ·
  <a href="https://github.com/alferiko/mitaxr-releases/releases">Releases</a> ·
  <a href="SHA256SUMS.txt">SHA-256</a>
</p>

**MitaXR** is an unofficial standalone VR port of [MiSide](https://store.steampowered.com/app/2527500/MiSide/) for Meta Quest. The game runs on the headset without a gaming PC.

**0.6.2 is the first public release.** It includes automatic APK downloads, 34 launcher languages and a controller guide that reflects your selected controls. The port is still in development. Testing has focused on Meta Quest 3 with Touch controllers.

## In Mita’s room

Lean in for a closer look, point the flashlight with your hand or stir a cup of coffee with a Touch controller. You can play seated or standing, calibrate your height and choose between smooth and snap turning.

Hold both thumbsticks down for about a second without tilting them to calibrate your height. Open **Controls** in the launcher to change movement, turning and pointer settings.

## Installation

1. Download [MitaXR-0.6.2.apk](https://github.com/alferiko/mitaxr-releases/releases/download/v0.6.2/MitaXR-0.6.2.apk) and install it on the headset. If you have an earlier MitaXR build, install over it. With ADB, use `adb install -r MitaXR-0.6.2.apk`.
2. To download on Quest, open MitaXR, allow file access and sign in to the Steam account that owns **MiSide**. If you already have the game on a PC, you can [prepare the files offline](#mitaxr-cache-builder) instead.
3. Allow file access and wait for the launcher to prepare the files. Choose **Play MitaXR**.

## MitaXR Cache Builder

**[Windows x64 · ZIP](https://github.com/alferiko/mitaxr-releases/releases/download/cache-builder-0.6.2/MitaXR-CacheBuilder-windows-x64.zip)** · **[Linux x64 · TAR.GZ](https://github.com/alferiko/mitaxr-releases/releases/download/cache-builder-0.6.2/MitaXR-CacheBuilder-linux-x64.tar.gz)** · [SHA-256](https://github.com/alferiko/mitaxr-releases/releases/download/cache-builder-0.6.2/SHA256SUMS.txt)

This optional tool builds a Quest cache from your own Steam installation of MiSide (build **19029065**). Allow 5 GB of free space for the output. The tool works offline and includes no game files.

1. Extract the tool. Run `MitaXR-CacheBuilder.exe` on Windows or `./mitaxr-cache` on Linux. It searches your Steam libraries and asks for the MiSide folder if needed.
2. After **OK**, extract `mitaxr.zip` on your PC. To create the folder directly, run the tool with `--folder`.
3. Close MitaXR and copy the whole `mitaxr` folder to the root of Quest storage, including both hidden `.tsv` files. Merge folders to keep existing saves. Check that `/sdcard/mitaxr/Data/Version.txt` exists.
4. Open MitaXR, grant file access and let it prepare the scenes. If your Steam build is incompatible, use the download option on Quest.

## Releases and updates

Install 0.6.2 manually once. The launcher then checks for new releases when opened, at most once every six hours. **Automatic downloads are on by default.** Choose **Install update** and confirm in the headset’s system installer. If prompted, allow MitaXR to install apps.

Open **About** or select the version number to check manually or turn automatic downloads off. The launcher checks the APK size, SHA-256, package name, version and signing certificate before installation.

This repository hosts the APK, Cache Builder and documentation. Application source code and MiSide game files are excluded.

## Credits

- **AIHASTO** created MiSide.
- **Kir Alban Team** developed the Android port that MitaXR builds on.
- **[MiSideVR](https://github.com/MiSideLover/MiSideVR)** by MiSideLover and **[MiSide_VR](https://github.com/Glitchtest51/MiSide_VR)** by Glitchtest51 informed the VR adaptation.
- The launcher and Steam downloader are based on **HL2 Quest**.
