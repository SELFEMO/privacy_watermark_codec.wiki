[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)  ·  [v2.0.1 release](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 unreleased · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# Decode and recover

In **Decode**, use the marked copy and its matching credential. You can leave the original and evidence manifest in the archive. Keep the received file unchanged to avoid another save, screenshot or transcode.

## Read a batch

1. Click **Choose watermarked media** or drop a folder. Select PNG, JPG, JPEG, WebP, MP4, MOV, MKV, AVI or WebM. Images need at least 128 pixels per side and at most 96,000,000 pixels total. See [Encode videos](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Video-Encoding) for the video tools and total pixel limit.
2. Selections and drops append files and skip duplicate paths. Expand **Current import** to remove entries or clear the list. When it includes video, **Advanced settings** offers **Video decode parallelism** from 1 to 8, initially 1.
3. Use **Choose key files** to add a shared key or several independent keys, or enter the original Mode C password. Typing a password clears the key list. Adding a key clears the password. For key import errors, see [Keys and passwords](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management).
4. Select **Decode and inspect**. Each completed file appears in its input position under **Inspection result**, with 50 entries per page. Starting a fresh batch resets this list.

If you select **Cancel task**, the status changes to **Task cancelled** when processing stops. Completed results stay in the list. An image or video interrupted by [cancellation](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/commands.rs#L976-L1016) adds no failure to the count. Cancelling a **Deep recovery** retry keeps the file’s previous result.

## Read the findings

The summary separates success, partial recovery and failure. **Partially recovered** means the app recovered the message but could not verify the entire video sequence. A frame may be missing, unreadable or out of order. **Not fully successful** in the progress bar combines partial recoveries and failures. Check the integrity label beside the filename separately. A readable message can survive edits.

Expand **Inspection details** for the file path and specific errors. Image details can include the key-bound check code, corrected codewords, sync registration and suspicious region count. For video, compare valid frames, actual frames and the declared total. The first eight timeline anomaly ranges are shown, followed by a count of any others.

```mermaid
flowchart TD
  A["Marked copy + matching credential"] --> B["Standard recovery"]
  B --> C{"Result"}
  C -->|Authenticated| D["Read text and inspect content separately"]
  C -->|Key mismatch| E["Check the key or password"]
  C -->|Read error| F["Check the actual media file"]
  C -->|Deep recovery offered| G["Try Deep recovery for that item"]
  G --> H{"Authenticated?"}
  H -->|Yes| D
  H -->|No| I["Request a less altered copy"]
```

## When to retry

**Deep recovery (up to 60 seconds)** is available for images after a timeout, missing header or corrupted payload. A video recovery timeout also allows a retry. This action uses the current credentials for that file only and updates the result in place. Standard geometry recovery allows up to 10 seconds. Failed frames eligible for recovery share one budget per clip. File access and frame extraction take additional time.

- **Authentication failed** — check the batch key or exact password before decoding again.
- **Unreadable media** — check the format and file integrity. For oversized images the app shows the actual pixel count and limit. Request a marked copy at its original size if possible.
- **A rotated, resized or recompressed copy fails** — try deep recovery on the received file before editing it again. If the archived PNG works with the same key, request an earlier export.

---

**Related guides**  ·  [Keys and passwords](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management)  ·  [Interpret changes](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection)  ·  [Recovery limits](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness)  ·  [Troubleshooting](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
