[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation-zh-CN)

# Installation and removal

Open [GitHub Releases](https://github.com/SELFEMO/privacy_watermark_codec/releases) and expand **Assets** on the version you want. Pick an installer by operating system and processor. The source archives contain development files. Asset names below describe the build conventions for 1.0.3. Availability depends on what the maintainer attached.

| Platform | Choose | Where to check |
| --- | --- | --- |
| macOS | `arm64` for Apple silicon, `x64` for Intel | Apple menu → About This Mac |
| Windows | `x64` or `arm64` | Settings → System → About → System type |
| Linux | `x64` for `x86_64`, `arm64` for `aarch64` | `uname -m` |

## macOS

Open `privacy-watermark-codec-macos-arm64.dmg` or its `x64` counterpart. Drag **Privacy Watermark Codec** onto **Applications**. Wait for the copy, eject the image and launch the copy in Applications. If you receive a standalone `.app`, copy it to Applications first.

The 1.0.3 build process has no configured Developer ID signing or notarization. macOS may block first launch, including after Homebrew installation. Check the source and [Apple's guidance](https://support.apple.com/en-us/102445). Leave system protections enabled.

### Homebrew option

Use these commands only once [the tap](https://github.com/SELFEMO/homebrew-tap) contains `Casks/privacy-watermark-codec.rb` for a published release. The workflow alone does not establish availability. Use one installation method per Mac.

```sh
brew install --cask selfemo/tap/privacy-watermark-codec
brew upgrade --cask selfemo/tap/privacy-watermark-codec
brew uninstall --cask selfemo/tap/privacy-watermark-codec
```

Run only the line for the action you want. The Cask selects the processor-specific DMG and Homebrew checks its SHA-256. To remove a manual installation, quit the app and move its copy in Applications to the Trash.

## Windows

Open the downloaded NSIS `.exe` for your processor. Select the installer language and follow the prompts for your account. The NSIS installer adds image context-menu actions. If a release provides an MSI, choose one installer format. Remove the app from **Settings → Apps → Installed apps**.

## Linux

Use `uname -m` to select the matching installer from the release assets.

| CPU | Debian / Ubuntu | Fedora |
| --- | --- | --- |
| x86_64 | `privacy-watermark-codec-linux-x64.deb` | `privacy-watermark-codec-linux-x64.rpm` |
| aarch64 | `privacy-watermark-codec-linux-arm64.deb` | `privacy-watermark-codec-linux-arm64.rpm` |

Open a DEB or RPM with your distribution's package manager and use that manager to remove it. For AppImage, allow the file to run as a program in its properties and open it. Quit the app before removing the AppImage file.

**Before upgrading or removing**, back up media, keys and manifests, especially anything beside the executable. See [Privacy and storage](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage). After installation, try [Quick start](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started) and check **FFmpeg info** before processing video.

---

**Related guides**  ·  [Quick start](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started)  ·  [Features and formats](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Features)  ·  [Troubleshooting](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
