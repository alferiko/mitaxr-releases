<p align="center">
  <img src="docs/images/mitavr.png" width="264" height="264" alt="Mita wearing a VR headset, the MitaXR icon">
</p>

<h1 align="center">MitaXR · 0.6.2</h1>

<p align="center">
  <a href="README.ru.md">Русский</a> · <strong>English</strong> ·
  <a href="https://github.com/alferiko/mitaxr-releases/releases/download/v0.6.2/MitaXR-0.6.2.apk"><strong>Download APK</strong></a> ·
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
2. Open MitaXR and allow file access when prompted. On first setup, connect to the internet and sign in with the Steam account that owns **MiSide**.
3. Wait for the launcher to download, verify and prepare the game files. Once the files are ready, choose **Play MitaXR**. You can play again without signing back in.

## Releases and updates

Install 0.6.2 manually once. The launcher then checks for new releases when opened, at most once every six hours. **Automatic downloads are on by default.** Choose **Install update** and confirm in the headset’s system installer. If prompted, allow MitaXR to install apps.

Open **About** or select the version number to check manually or turn automatic downloads off. The launcher checks the APK size, SHA-256, package name, version and signing certificate before installation.

This repository contains release documentation and APK downloads only. Application source code and MiSide game files are excluded.

## Credits

- **AIHASTO** created MiSide.
- **Kir Alban Team** developed the Android port that MitaXR builds on.
- **[MiSideVR](https://github.com/MiSideLover/MiSideVR)** by MiSideLover and **[MiSide_VR](https://github.com/Glitchtest51/MiSide_VR)** by Glitchtest51 informed the VR adaptation.
- The launcher and Steam downloader are based on **HL2 Quest**.
