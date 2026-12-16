<p align="center">
  <img src="docs/images/mitavr.png" width="264" height="264" alt="Mita wearing a VR headset, the MitaXR icon">
</p>

<h1 align="center">MitaXR · 0.6.4</h1>

<p align="center">
  <a href="README.ru.md">Русский</a> · <strong>English</strong> ·
  <a href="https://github.com/alferiko/mitaxr-releases/releases/download/v0.6.4/MitaXR-0.6.4.apk"><strong>Download APK</strong></a> ·
  <a href="#mitaxr-cache-builder">Cache Builder</a> ·
  <a href="https://github.com/alferiko/mitaxr-releases/releases">Releases</a> ·
  <a href="SHA256SUMS.txt">SHA-256</a>
</p>

**MitaXR** is an unofficial standalone VR port of [MiSide](https://store.steampowered.com/app/2527500/MiSide/). The game runs on the headset without a gaming PC. You need to own MiSide on Steam.

## What’s new in 0.6.4

Try pulling the bottom can out of a stack, lifting a T-shirt by one corner or opening a cabinet door in the basement. You can now pick up more objects individually. Throws carry the speed and spin of your hand.

The character’s collar no longer blocks your view while walking. On Steam Frame, this update fixes a black screen when toggling FFR with MSAA enabled. [Read the full release notes](https://github.com/alferiko/mitaxr-releases/releases/tag/v0.6.4)

## Headsets and the universal OpenXR profile

The universal profile uses the headset’s eye positions and fields of view. MitaXR renders menus and loading screens separately for each eye and keeps Multiview during gameplay.

| Headset | Profile details |
|---|---|
| Meta Quest 2, Quest Pro and Quest 3S | Universal OpenXR profile with existing AppSW preferences preserved. |
| Valve Steam Frame via Lepton | Universal profile, Frame button bindings and adjusted loading panel distances. |
| PICO 4 and other standalone OpenXR headsets | Automatic selection of the generic profile. APK launch and button support depend on the OpenXR runtime. |
| Meta Quest 3 | Existing projection and built-in Touch models preserved. |

Desktop tests cover profile selection for Quest 2, Quest Pro, Quest 3S and PICO 4. These headsets still need on-device verification. Restart MitaXR after changing the headset’s IPD.

Where OpenXR supplies compatible controller models, MitaXR keeps the button markings and applies MiSide colors to the shells. Built-in Touch models serve as a fallback.

## In Mita’s room

Lean in for a closer look, point the flashlight with your hand or stir a cup of coffee with a Touch controller. You can play seated or standing, calibrate your height and choose between smooth and snap turning.

Hold both thumbsticks down for about a second without tilting them to calibrate your height. Open **Controls** in the launcher to change movement, turning and pointer settings.

## Installation

1. Download [MitaXR-0.6.4.apk](https://github.com/alferiko/mitaxr-releases/releases/download/v0.6.4/MitaXR-0.6.4.apk) and install it on your Quest. If you have an earlier MitaXR build, install over it. With ADB, use `adb install -r MitaXR-0.6.4.apk`.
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

**On Quest, you can update from 0.6.2 or 0.6.3 in the launcher.** The launcher checks for new releases when opened, at most once every six hours. Automatic downloads are on by default. Choose **Install update** and confirm in the headset’s system installer. If prompted, allow MitaXR to install apps. You can keep your current cache.

Open **About** or select the version number to check manually or turn automatic downloads off. The launcher checks the APK size, SHA-256, package name, version and signing certificate before installation.

**Steam Frame.** If you already have Lepton configured for MitaXR, end the session and replace `~/Applications/MitaXR/apk/base.apk` with the new APK. An installation inside a session is temporary. Data in a provisioned folder with the `.mitaxr-frame` marker persists across sessions.

This repository hosts the APK, Cache Builder and documentation. Application source code and MiSide game files are excluded.

## Credits

- **AIHASTO** created MiSide.
- **Kir Alban Team** developed the Android port that MitaXR builds on.
- **[MiSideVR](https://github.com/MiSideLover/MiSideVR)** by MiSideLover and **[MiSide_VR](https://github.com/Glitchtest51/MiSide_VR)** by Glitchtest51 informed the VR adaptation.
- The launcher and Steam downloader are based on **HL2 Quest**.
