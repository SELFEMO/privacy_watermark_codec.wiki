[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ-zh-CN)  ·  [v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · `bea1e6d`](https://github.com/SELFEMO/privacy_watermark_codec/tree/bea1e6d0b7db7351ad60f065514a369a3fb55f45)

# Troubleshooting

Keep the original, the received copy and any completed output. Start with the stage that failed.

## Installation and launch

**Why do two copies show 2.0.1 but list different tools?** The [published build](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1) uses third-party tools and can show `ffplay`. [`main` at `bea1e6d`](https://github.com/SELFEMO/privacy_watermark_codec/tree/bea1e6d0b7db7351ad60f065514a369a3fb55f45) still displays 2.0.1 but packages only self-built `ffmpeg` and `ffprobe` 8.1.4. Check **Diagnostics** and the original download source. [Compare builds and get the matching source](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg).

**Does “Automatic update” install new versions?** [Diagnostics](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src/components/FfmpegPanel.vue) displays build metadata. [The flag](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/src/release.rs) reads **Enabled** when the build declares both an update manifest URL and a package signature. It does not confirm a download, verify a signature or install an update. Upgrade through your original [installation method](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation).

**Where is the Windows image menu?** Right-click an image and look for **Privacy Watermark Codec**. The NSIS installer registers the menu for the installing user. The MSI skips those hooks.

**Why can’t a Windows source build find `link.exe`?** Passing the Cargo check does not confirm that the linker is installed. Check the [MSVC tools for the target CPU and the Windows SDK](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/README.md#windows-build-prerequisites), then reopen Command Prompt. These build tools are unnecessary for running an installed copy.

**Why is my Mac still processing after I close the window?** The red button and Command-W hide it. Click the Dock icon to return. Use Command-Q for the task confirmation. If macOS reports a damaged application on launch, follow the [DMG and signature checks](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation#macos).

## Linux desktop and AppImage

**Why does the Dock show an old icon or open the development build?** Quit the development instance first. A second launch can bring its window forward. Unpin the old icon and open the installed copy from the desktop menu. If needed, sign out and back in. The [Linux cleanup commands](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/LINUX_BUILD.md#troubleshooting) only remove development entries.

**What if the AppImage mount is denied?** Try a regular desktop session. From the download folder, try `./privacy-watermark-codec-linux-x64.AppImage --appimage-extract-and-run` with your actual filename. The temporary directory can change the FFmpeg cache location. A matching [DEB or RPM](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation#linux) also works without an AppImage mount.

**Can I start the app with an empty PATH?** In [current Linux builds](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/src/main.rs), startup appends `/usr/bin:/bin` if `/usr/bin` is missing so desktop helpers can run. FFmpeg still comes from the package. A FUSE mount can require `FUSERMOUNT_PROG=/usr/bin/fusermount3` when PATH is empty. The [offline checks](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/VALIDATION.md#linux-2026-12-25) also covered extraction without FUSE.

**What if GStreamer reports a missing `appsink`?** For a downloaded AppImage, report the exact package and error or use the matching DEB or RPM. If packaging it yourself, check `gst-inspect-1.0 appsink` on the build host and `usr/lib/gstreamer-1.0/libgstapp.so` inside the package.

**What if packaging fails?** On the build host, run `npm run tauri:build:linux:appimage:diagnose` and check `pwc-appimage-build.log` if generated. See [AppImage dependencies and tool prefetch](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/LINUX_BUILD.md#appimage).

**Do I need to change keyboard accessibility settings on Ubuntu 26.04?** No. When the build host has `libgtk-3-0t64` version `3.24.52-0ubuntu1` and the target matches the host architecture, packaging automatically includes a [patched GTK library](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/LINUX_BUILD.md#gtk-and-build-caches) in the AppImage alone. Tool prefetch covers packaging helpers. The first GTK build still needs network access.

## Import and size limits

**Why did dropping a folder skip files?** Media imports append supported paths and skip duplicates. [Folder traversal](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/src/drop_paths.rs) skips symlinks and unreadable directories, descends up to 32 levels and limits recursive imports to 10,000 files. Drop smaller subfolders separately. The key area accepts `.key` or `.json` files. The output area takes a folder.

**Why can’t I decode a TIFF or BMP?** The encode and scan selectors accept these sources. To decode, select the marked PNG. See [Features and formats](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Features).

**Why is a small file too large?** For pixel limits, multiply the decoded width by height. Scanning also checks the file size on disk.

| Operation | Limits |
| --- | --- |
| Embed an image | 256–65,535 pixels per side and at most 64,000,000 pixels |
| Extract from an image | At least 128 pixels per side and at most 96,000,000 pixels |
| Scan an image | At most 96,000,000 pixels and 80,000,000 bytes |

## Writing and reading

**The export succeeded. Why won’t the output folder open?** Check that the path shown in the results still exists. You can open it directly in your file manager. On macOS and Linux, [Open output folder](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/src/commands.rs#L47-L75) reports a nonzero exit status from `open` or `xdg-open`. On Windows the app checks whether it can start Explorer. An error opening the folder leaves exported files in place.

**Why can a short message fail?** Headers, fingerprints, authentication and error correction take space too. Capacity and image quality are separate checks. The actual PSNR must exceed 40 dB. Check the error before changing [parameters](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters).

**Can a scan recover a password?** No. A public header may include a salt. Find the original password or matching [key file](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management). Evidence JSON files cannot decrypt the watermark.

**Why is Deep recovery missing?** Standard image geometry recovery has a 10-second budget. A timeout, missing valid header or damaged payload offers a single-item retry with up to 60 seconds. For authentication or read errors, check credentials or file accessibility first. Use an updated reader for new encodes. See [Decode and recover](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding).

**The text is correct but modification is reported.** Text authentication and visual checks answer different questions. Look for cropping, flipping or local edits in [Interpret changes](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection). Use [Evidence manifests](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence) for exact file comparisons.

## Video and FFmpeg

**Why is my video rejected?** Width × height × frames cannot exceed 1920 × 1080 × 8,000. At 30 fps that allows about 267 seconds at 1080p or 67 seconds at 3840 × 2160. Shorten the source or reduce its resolution before embedding. Extracted frames also require free disk space.

**Why is FFmpeg unavailable or failing verification?** Open **Diagnostics → Refresh** beside the language switcher.

1. Check **Platform** against the app you launched. For example, an ARM64 Windows package built on x64 should show `windows_arm64`.
2. In **Binaries and hashes**, check the version, path and error for each tool. On `main` compare **Runtime manifest SHA-256** with **Local file SHA-256**. On v2.0.1 compare **Expected SHA-256** with **Actual SHA-256**. The installer and source archive each have their own digest.
3. **Runtime ready** covers `ffmpeg` and `ffprobe`. The [video path](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/src/ffmpeg.rs) verifies both before processing. Missing `ffplay` is expected in the self-built packages. Do not copy a third executable into the app.

**Which path should I see?** In the table, `<platform>` is the value displayed in **Diagnostics**, such as `linux_x64` or `linux_arm64`.

| App | Expected directory |
| --- | --- |
| Windows | `vendor/ffmpeg/<platform>/` under the installation folder |
| macOS | `Contents/Resources/vendor/ffmpeg/<platform>/` inside the app |
| DEB or RPM | `/usr/lib/Privacy Watermark Codec/vendor/ffmpeg/<platform>/` |
| Linux Homebrew Cask | `usr/lib/Privacy Watermark Codec/vendor/ffmpeg/<platform>/` relative to the Cask staging directory |
| Linux AppImage | `PrivacyWatermarkCodecData/ffmpeg-cache/<platform>/` in writable storage |
| Development on `main` | `src-tauri/vendor/ffmpeg/self-built/<platform>/` in the checkout |

In the [Linux x64 installation check](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/VALIDATION.md#linux-x64-homebrew-cask-201), the 2.0.1 release ran `ffmpeg`, `ffprobe` and `ffplay` from `usr/lib/Privacy Watermark Codec/vendor/ffmpeg/linux_x64/` inside the Cask directory. All three SHA-256 hashes matched the manifest. See the [v2.0.1 Cask template](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/.github/homebrew/privacy-watermark-codec.rb.in) for the layout. Tool lists and paths can vary by version.

**Why does Homebrew report a missing formula or an uninstalled Cask on Linux?** This app uses `--cask` on Linux. Check `brew list --cask --versions privacy-watermark-codec`. A DEB installed by the system package manager will not appear there. For a first installation or a switch from a DEB, follow the [Homebrew installation steps](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation#homebrew-on-macos-and-linux).

For AppImage, check write access and free space in the [runtime cache](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/LINUX_BUILD.md#runtime-checks). If installed resources are missing or changed, reinstall a trusted package for your CPU. Installing system FFmpeg or refreshing the source manifest won’t repair an installed copy.

**Why did packaging leave my development manifest unchanged?** [The packaging script](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/scripts/build-release.mjs) writes separate manifests under `target/.tauri/ffmpeg/<platform>/` on Windows and Linux. macOS stages the signed copies in a temporary directory. Each app receives its own `vendor/ffmpeg/manifest.json`.

**Why does development work while packaging stops?** Development can use the original project tools when the self-built directory is absent. Packaging needs the registered target pair, build metadata, licenses and matching local source archive. Restore [the Git LFS files](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development#prepare-ffmpeg) for the same revision. Refreshing the host manifest alone cannot repair a missing binary or source archive.

**Where is the source for v2.0.1?** The app source is at [`86901e6`](https://github.com/SELFEMO/privacy_watermark_codec/tree/86901e685fb94a092e15d22718841ca5fa717fdc). The original [release assets](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1) do not contain the 8.1.4 bundle. The [FFmpeg guide](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg#get-the-matching-source) links the separate `main` archive, the full digest and the older provenance records.

## Report a reproducible issue

Include the app version, OS and CPU, installation method, operation, file format, dimensions or frame count and exact redacted error in [Issues](https://github.com/SELFEMO/privacy_watermark_codec/issues). Say whether an unaltered marked copy works. Omit real keys, passwords, private media, local paths and unredacted manifests.

---

**Related guides**  ·  [Quick start](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started)  ·  [Decode and recover](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding)  ·  [Recovery limits](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness)  ·  [Development and releases](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
