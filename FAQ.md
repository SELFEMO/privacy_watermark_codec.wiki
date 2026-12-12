[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ-zh-CN)

# Troubleshooting

Start with the stage where the problem appeared. Keep your original file, the failed derivative and any completed output until you know which step needs attention.

## Opening and importing

**Why is there no installer for my machine?** Check the published assets for that exact version. A build command or source archive does not imply that the maintainer uploaded a package. If Homebrew cannot find the Cask, look for its entry in the tap before trying again. See [Installation and removal](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation).

**Why can I select TIFF when encoding but not decoding?** The selectors differ. For a TIFF source, choose the marked PNG when decoding. See [Features and formats](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Features) for the extension lists.

**What does “image too large” mean?** Compare width × height with the pixel limit. A small compressed file can expand into a large bitmap.

| Operation | Current limits |
| --- | --- |
| Embed an image | At least 256 px per side, at most 65,535 per side and 64,000,000 pixels. Capacity still depends on the message. |
| Extract from an image | At least 128 px per side and at most 96,000,000 pixels |
| Scan an image | At most 96,000,000 pixels and 80,000,000 file bytes |

Use a suitable source before embedding. For an already marked image, preserve the received file before experimenting with a resized copy.

## Writing and reading

**The message is short. Why does encoding fail?** Even a short message needs a header, fingerprint, authentication and redundancy. Check the exact error before adjusting strength. See [Strength, quality and speed](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters).

**Can a scan recover my password?** No. The public header can include a salt. It does not expose the decryption key. Search your archive for the matching key or password. See [Keys and passwords](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management).

**Why is there no deep recovery button?** The control appears for timeouts, missing headers and damaged payloads. A credential or file-read failure requires a different remedy. See [Decode and recover](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding).

**The text is correct but modification is reported.** Check for a crop, a flip or a local edit. Use [Interpret changes](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection) for visual evidence and [Evidence manifests](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence) for exact file comparisons.

## Video and performance

**Why is video rejected before encoding finishes?** The pixel-frame budget is width × height × frame count, capped at 1920 × 1080 × 8,000. That fits 8,000 frames at 1080p or 2,000 frames at 3840 × 2160. At 30 frames per second these are roughly 267 and 67 seconds. Shorten the source or lower its resolution before embedding. Disk capacity is a separate limit.

**Why does FFmpeg show a missing binary or a hash error?** Open **FFmpeg info**, refresh and check both executables. For an installed copy, obtain the correct package from the project. For a source checkout, check Git LFS files, architecture and executable permissions. See [Development and releases](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development).

**Why did an AppImage build stop?** On the Linux build machine, use `npm run tauri:build:linux:appimage:diagnose` to identify missing prerequisites. Check the AppImage log named by the build. A published DEB or RPM may be available for your distribution.

## Report a reproducible issue

Include the app version, OS and processor, installation method, operation, file type, dimensions or frame count, and the exact redacted error in [Issues](https://github.com/SELFEMO/privacy_watermark_codec/issues). Say whether an unaltered marked copy works. Never attach a real key, password, private media or an unredacted manifest.

---

**Related guides**  ·  [Quick start](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started)  ·  [Decode and recover](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding)  ·  [Recovery limits](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness)  ·  [Development and releases](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
