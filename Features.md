[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Features-zh-CN)  ·  [v2.0.1 release](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 unreleased · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# Features and formats

Use the three main tabs to work with media. Open **Diagnostics** beside the language switcher to check the video tools.

| Tab | Task and result | Image selection | Video selection |
| --- | --- | --- | --- |
| **Encode** | Produce a marked PNG or MP4, an evidence manifest and any keys the mode exports | PNG, JPG, JPEG, WebP, BMP, TIF, TIFF | MP4, MOV, MKV, AVI, WebM |
| **Decode** | Read the message with a key or password and inspect integrity and video timing | PNG, JPG, JPEG, WebP | MP4, MOV, MKV, AVI, WebM |
| **Unknown image scan** | Look for a public header and readable keywords without credentials | PNG, JPG, JPEG, WebP, BMP, TIF, TIFF | Images only |

The table lists extensions for file selection and drag and drop inside the app. Video support also depends on the streams in the container. The key area accepts `.key` or `.json` files in the app's key format.

## Check the video tools

Open **Diagnostics** and select **Refresh** to repeat the automatic check. The [published v2.0.1 build](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1) can list a third tool, `ffplay`. Packages built from v2.0.2 on `main` include only `ffmpeg` and `ffprobe` 8.1.4.

1. Under **Runtime status**, check **Platform** and **FFmpeg build**. The platform follows the app you launched. An x64 build on an ARM64 computer still uses x64 tools.
2. In **Binaries and hashes**, check each tool’s path and version. In v2.0.2, **Runtime manifest SHA-256** and **Local file SHA-256** should match. A signed macOS copy can have a different **Original SHA-256**.
3. **Runtime ready** covers both video tools. In v2.0.2, open **FFmpeg license and source** to copy the source archive name and digest or expand **License text**. See [offline use and source](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg).

An installed Windows x64 app should report a path ending in `vendor\ffmpeg\windows_x64\ffmpeg.exe`. Linux AppImage can show a [verified local cache](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage). See [tool locations](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg#where-the-tools-run) for other formats.

## Organize a batch

- Clicking to select files and dropping them both add to the current list. The app skips duplicate paths, ignoring case on Windows and preserving case on macOS and Linux. Files with identical names in different folders can coexist.
- Drop a folder on a media area to include subfolders up to 32 levels deep. Recursive import skips symbolic links and collects up to 10,000 files per drop. If the list is truncated, drop smaller folders in batches. Dropping a folder on **Choose output folder** sets the destination.
- Expand **Current import** and hover over a name to see its full path. Use **×** to remove one entry or **Clear import** before replacing the list. Import and result lists show 50 entries per page.
- On Windows, the NSIS installer adds **Privacy Watermark Codec** to the image context menu. **Encode privacy watermark** and **Decode and inspect** open their respective tabs. **Keyless scan** starts automatically. Context menu imports replace the target media list. If the app is busy importing or processing, try again when it finishes.

## Follow or cancel a task

Run one task at a time. The global progress bar keeps elapsed time, current file and counts visible across tabs. Return to the original tab for results. For **Completed with issues**, check individual errors, partial recoveries or a manifest warning. A **Failed** alert shows a message or expandable **Diagnostic details**.

After selecting **Cancel task**, wait for cancellation to finish before starting another batch. Completed encodes stay on disk. Decode results already displayed and scans already processed remain on their respective pages. Record any findings you need before starting the same type of task again or quitting.

## Window controls and preferences

- Switch languages with **中 / EN**. **UI zoom** starts at 100% and goes up to 135% in five-point steps. **Reset** returns to 100%. The app stores language and zoom locally.
- **Windows and Linux** have minimize, maximize or restore, and close controls at the top right. Minimize to keep a task running. To stop it, cancel and wait before closing.
- **macOS** hides the window when you click the red close button or press **⌘W**. Inputs stay in place and tasks continue. Click the Dock icon to restore the window.
- During a task, choosing **Quit** from the macOS app menu or pressing **⌘Q** offers **Continue Processing** or **Cancel Task and Quit**. The latter waits for cleanup. Choosing **Quit** from the Dock icon's context menu skips the app's confirmation.

---

**Related guides**  ·  [Encode images](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Image-Encoding)  ·  [Encode videos](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Video-Encoding)  ·  [Scan unknown images](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Scanning)  ·  [Strength, quality and speed](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
