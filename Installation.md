[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation-zh-CN)  ·  [v2.0.1 release](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 unreleased · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# Installation and removal

[v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1) was published on 20 December 2026 from [`86901e6`](https://github.com/SELFEMO/privacy_watermark_codec/tree/86901e685fb94a092e15d22718841ca5fa717fdc). **Assets** contains two Windows NSIS EXEs, two macOS DMGs and four Linux packages (DEB and RPM for each CPU). MSI and AppImage are build options outside this release.

Choose the file for the computer that will run the app. The v2.0.1 installers use third-party media tools. To try the project’s own FFmpeg 8.1.4 tools before v2.0.2 is published, [build `main` at `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development). Both versions process local video offline once the app and system runtimes are installed. See [versions, licenses and source](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg).

| System | Where to check | Choose |
| --- | --- | --- |
| macOS | Apple menu → About This Mac | `arm64` for Apple silicon, `x64` for Intel |
| Windows | Settings → System → About → System type | `x64` for x64-based PCs, `arm64` for ARM64 |
| Linux | `uname -m` | `x64` for `x86_64`, `arm64` for `aarch64` |

**Before upgrading or removing**, quit the app and back up media, keys and manifests outside the installation directory. The Windows NSIS uninstaller deletes its local `PrivacyWatermarkCodecData` folder. See [Privacy and storage](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage).

## macOS

On Apple silicon, choose the native ARM64 build. If you are using an Intel copy there, switch to ARM64 before upgrading to macOS 28. [Apple explains the limits on Rosetta](https://support.apple.com/en-us/102527).

Open `privacy-watermark-codec-macos-arm64.dmg` or `privacy-watermark-codec-macos-x64.dmg`. Drag **Privacy Watermark Codec** to **Applications** in Finder. Wait for the copy, eject the image and launch the installed app. To remove a manual installation, quit and move that app to the Trash.

The v2.0.1 release and the [local v2.0.2 builds](https://github.com/SELFEMO/privacy_watermark_codec/blob/main/VALIDATION.md#v202-验证记录) use ad hoc signing without Apple Developer ID or notarization. For an unidentified developer warning, check the source and integrity before following [Apple’s instructions](https://support.apple.com/en-us/102445). If macOS reports damage, stop. Check the architecture, compare the DMG’s SHA-256 with that exact release asset and verify the installed app.

```sh
codesign --verify --deep --strict --verbose=2 "/Applications/Privacy Watermark Codec.app"
```

Keep system protections enabled. A matching digest checks file integrity and cannot identify the publisher.

## Windows

The app requires WebView2. A missing runtime may need a separate download during setup. Running an installed copy requires neither Rust nor MSVC.

- **NSIS** (`privacy-watermark-codec-windows-x64.exe` or `privacy-watermark-codec-windows-arm64.exe`) offers English and Simplified Chinese and installs for the current user. Check the destination. If it starts on `C:\`, the [installer hook](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/src-tauri/windows/installer-hooks.nsh) looks for the first available drive from D through Z. It registers image context-menu actions for encoding, decoding and scanning.
- **MSI (optional source build)** uses the Simplified Chinese WiX installer and omits the NSIS hooks. See [Windows builds](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development#windows).

After launch, open **Diagnostics**. **Platform** should read `windows_x64` for the x64 package or `windows_arm64` for ARM64. See [FFmpeg checks](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ#video-and-ffmpeg) if the tools fail verification. Uninstall from **Settings → Apps → Installed apps**.

## Linux

Choose a DEB or RPM for your distribution and CPU. Check that GTK 3 and WebKitGTK 4.1 are available. Older glibc or WebKitGTK versions may prevent launch.

| CPU | Debian / Ubuntu | Fedora |
| --- | --- | --- |
| x86_64 | `privacy-watermark-codec-linux-x64.deb` | `privacy-watermark-codec-linux-x64.rpm` |
| aarch64 | `privacy-watermark-codec-linux-arm64.deb` | `privacy-watermark-codec-linux-arm64.rpm` |

From the download folder, run the command for your distribution. These examples use x64. Replace `x64` with `arm64` on ARM64.

- **Debian / Ubuntu** — `sudo apt install ./privacy-watermark-codec-linux-x64.deb`
- **Fedora** — `sudo dnf install ./privacy-watermark-codec-linux-x64.rpm`

Launch from the desktop menu as a regular user. Quit before removing the package with the same package manager. The [Linux installation and removal guide](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/LINUX_BUILD.md#installation-and-removal) shows how to read the package name from the downloaded file.

**AppImage (optional source build)** runs on a matching Linux architecture. Allow the file to run as a program in its properties, then open it from a regular desktop session. To remove it, quit and delete the file. The FFmpeg cache may remain in [user storage](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage). For mount errors or stale icons, see [Linux troubleshooting](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ#linux-desktop-and-appimage).

## Homebrew on macOS and Linux

The [v2.0.1 Cask template](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/.github/homebrew/privacy-watermark-codec.rb.in) selects a DMG on macOS and a DEB on Linux for ARM64 or x64. Homebrew installs the version published in the tap. Check the [live Cask](https://github.com/SELFEMO/homebrew-tap/blob/main/Casks/privacy-watermark-codec.rb) for available architectures and SHA-256 digests.

On Linux, Homebrew uses `ar` and `tar` to extract the DEB. The app needs GTK 3 and WebKitGTK 4.1. The template keeps the tools under `usr/lib/Privacy Watermark Codec/vendor/ffmpeg/` inside the Cask staging directory. In **Diagnostics**, look for `linux_x64/` or `linux_arm64/` there, depending on the installed app.

**Linux x64 installation** — The [2.0.1 verification record](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/VALIDATION.md#linux-x64-homebrew-cask-201) covers desktop launch, icon loading and all three media tools on Ubuntu 26.04.1. When switching from a system DEB, quit the app and remove that package with its original package manager before running the first command below. Use `brew upgrade --cask` only for an existing Homebrew installation.

Run just the line for **install**, **upgrade** or **uninstall**, respectively. Use the same package manager for subsequent changes.

```sh
brew install --cask selfemo/tap/privacy-watermark-codec
brew upgrade --cask selfemo/tap/privacy-watermark-codec
brew uninstall --cask selfemo/tap/privacy-watermark-codec
```

If prompted for trust, review the Cask before running `brew trust --cask selfemo/tap/privacy-watermark-codec`. After installation, try [Quick start](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started) and open **Diagnostics** beside the language switcher before processing video.

---

**Related guides**  ·  [Quick start](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started)  ·  [Features and formats](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Features)  ·  [Troubleshooting](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
