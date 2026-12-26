[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg-zh-CN)  ·  [v2.0.1 release](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 unreleased · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# FFmpeg, offline use and source code

**To process a local video, install the app for your processor.** It includes the tools that read the video and encode the result. Once the app and its system runtimes are installed, no first-run download, separate FFmpeg installation, PATH change or source archive is needed.

## Identify your copy

| Where you got the app | What to expect |
| --- | --- |
| [Published v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1), built from [`86901e6`](https://github.com/SELFEMO/privacy_watermark_codec/tree/86901e685fb94a092e15d22718841ca5fa717fdc) | Third-party builds. Diagnostics can list `ffmpeg`, `ffprobe` and `ffplay`. The release has eight installers and no project-built 8.1.4 source bundle. See [historical records and gaps](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/vendor/ffmpeg/history/v2.0.1/README.md). |
| [v2.0.2 on `main` · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb) | Unreleased. Each package includes the project’s own `ffmpeg` and `ffprobe` 8.1.4 for its CPU. The original tools, including `ffplay`, remain in the repository. |

The [download center](https://selfemo.github.io/privacy_watermark_codec/?lang=en#download) follows published releases. Homebrew installs the version in the [live Cask](https://github.com/SELFEMO/homebrew-tap/blob/main/Casks/privacy-watermark-codec.rb). To run the second row, see [Development and releases](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development).

## Check offline operation

1. Quit any other running copy, including a development build. Launch the installed app and select **Diagnostics → Refresh**.
2. Check **Platform** and **FFmpeg build**. The target is the architecture of the running app. In a current build, compare **Runtime manifest SHA-256** and **Local file SHA-256** for both tools. macOS may also show **Original SHA-256** when packaging added a signature.
3. Look for **Runtime ready**. For a practical check, encode a short local video, then [decode the exported MP4](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding) with its key or password. Compare the recovered text with the original note.

The tools process local files with network protocols disabled in the [self-build recipe](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/ffmpeg/build.sh). Downloading installers, obtaining build dependencies and installing a missing system runtime may require a connection. Windows still needs WebView2. Linux DEB and RPM installations need GTK 3 and WebKitGTK 4.1.

### Where the tools run

Replace `<platform>` with the key in Diagnostics. On Windows the filenames end in `.exe`.

| Environment | Location |
| --- | --- |
| Development | `src-tauri/vendor/ffmpeg/self-built/<platform>/` in the checkout |
| Windows | `vendor/ffmpeg/<platform>/` inside the installation folder |
| macOS | `Privacy Watermark Codec.app/Contents/Resources/vendor/ffmpeg/<platform>/` |
| Linux DEB or RPM | `/usr/lib/Privacy Watermark Codec/vendor/ffmpeg/<platform>/` |
| Linux Homebrew | `usr/lib/Privacy Watermark Codec/vendor/ffmpeg/<platform>/` relative to the Cask staging directory |
| Linux AppImage | `PrivacyWatermarkCodecData/ffmpeg-cache/<platform>/` in [writable storage](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage) |

AppImage restores encoded resources locally. The cache is checked against the manifest and reused when it matches. A packaged app resolves tools from its own resources, independently of the system FFmpeg and the project checkout. See [troubleshooting](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ#video-and-ffmpeg) for path or digest errors.

## Get the matching source

**For v2.0.2 at `90b1a31`**, use the [direct source download](https://media.githubusercontent.com/media/SELFEMO/privacy_watermark_codec/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/vendor/ffmpeg/source/ffmpeg-corresponding-source-8.1.4.tar.xz) or the [Git LFS file page](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/vendor/ffmpeg/source/ffmpeg-corresponding-source-8.1.4.tar.xz). The archive is 195,569,352 bytes (about 186.51 MiB). To retrieve just this LFS object in a checkout of the same revision, run the following from the repository root.

```sh
git lfs pull --include="src-tauri/vendor/ffmpeg/source/ffmpeg-corresponding-source-8.1.4.tar.xz" --exclude=""
```

The file is in `src-tauri/vendor/ffmpeg/source/`. A small text file starting with `version https://git-lfs.github.com/spec/v1` is a pointer. Retrieve the content before extracting it.

**Once v2.0.2 is published**, open **Diagnostics → FFmpeg license and source**. Look for the exact archive name under **Assets** on that release and compare its SHA-256. Until then, use the Git LFS link above. The [draft check](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/ffmpeg/check-release.mjs) requires the file name in the release notes. GitHub’s automatic **Source code** downloads can omit LFS content. The 8.1.4 archive cannot establish the sources of the older third-party binaries in v2.0.1.

### Verify the archive

Run the command for your OS from the directory containing `ffmpeg-corresponding-source-8.1.4.tar.xz`. Compare the result with [bundle.json](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/vendor/ffmpeg/source/bundle.json) for this revision.

| System | Command |
| --- | --- |
| Windows · `cmd.exe` | `certutil -hashfile ffmpeg-corresponding-source-8.1.4.tar.xz SHA256` |
| macOS | `shasum -a 256 ffmpeg-corresponding-source-8.1.4.tar.xz` |
| Linux | `sha256sum ffmpeg-corresponding-source-8.1.4.tar.xz` |

**SHA-256 for this archive at `90b1a31`**

```text
b79323b50bdaea7a09047585ceda34dd264ff9b63cc8a139c83acdfd2e367bae
```

The installer, each executable and the source archive have separate digests. This archive includes eight upstream archives and the 39 project files used to identify or rebuild all six targets. See the [source lock](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/ffmpeg/sources.lock.json) and [rebuild instructions](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/ffmpeg/README.md).

## Licenses and build records

The [desktop app and core library](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/LICENSE) use Apache-2.0. The self-built media tools use [GPL-3.0-or-later](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/vendor/ffmpeg/licenses/GPL-3.0.txt). The [notice](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/vendor/ffmpeg/LICENSE.txt), [component list](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/vendor/ffmpeg/distribution/dependencies.json) and [license texts](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/vendor/ffmpeg/licenses) identify the individual terms. In a packaged build, open `LICENSE.txt`, `licenses/` and `distribution/` alongside the media manifest under `vendor/ffmpeg/`. The AppImage cache contains the restored executables.

Each package includes `distribution/build-info.txt` under `vendor/ffmpeg/`. The corresponding build record is in `src-tauri/vendor/ffmpeg/self-built/<platform>/build-info.txt`. The [v2.0.2 checks](https://github.com/SELFEMO/privacy_watermark_codec/blob/main/VALIDATION.md#v202-验证记录) cover 15 media license files per Windows target, 11 per Linux target and 9 per macOS target.

The application’s Apache-2.0 license is [packaged separately](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/build-release.mjs).

| v2.0.2 package | Application license |
| --- | --- |
| Windows NSIS or MSI | `LICENSE` in the installation directory |
| macOS APP | `Contents/Resources/LICENSE` |
| Linux DEB | `/usr/share/doc/privacy-watermark-codec/copyright` |
| Linux RPM or AppImage | `/usr/share/licenses/privacy-watermark-codec/LICENSE` inside the package |

An AppImage also carries desktop components such as GTK and GStreamer. Check their licenses against the contents of that image separately.

Each target record lists the tool hashes, flags and license files. The shared recipe uses x264 for lossless RGB H.264, dav1d for AV1 decoding and zlib for PNG frames.

| System | x64 | ARM64 |
| --- | --- | --- |
| Windows | [`windows_x64`](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/vendor/ffmpeg/distribution/windows_x64.json) | [`windows_arm64`](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/vendor/ffmpeg/distribution/windows_arm64.json) |
| macOS | [`macos_x64`](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/vendor/ffmpeg/distribution/macos_x64.json) | [`macos_arm64`](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/vendor/ffmpeg/distribution/macos_arm64.json) |
| Linux | [`linux_x64`](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/vendor/ffmpeg/distribution/linux_x64.json) | [`linux_arm64`](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/vendor/ffmpeg/distribution/linux_arm64.json) |

[Build the desktop app](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development) · [Video encoding](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Video-Encoding) · [Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
