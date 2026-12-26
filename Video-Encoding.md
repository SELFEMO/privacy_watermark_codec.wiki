[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Video-Encoding-zh-CN)  ·  [v2.0.1 release](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 unreleased · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# Encode videos

Video encoding embeds the text, clip identity and frame position in each frame. Try a short excerpt first. The MP4 can be considerably larger than the source.

## Before starting

1. Open **Diagnostics** and check for **Runtime ready**. The app verifies its bundled `ffmpeg` and `ffprobe` before processing local video offline. A separate FFmpeg installation is unnecessary. See [tool versions and paths](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg) or [resolve a failed check](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ#video-and-ffmpeg).
2. Choose MP4, MOV, MKV, AVI or WebM. Each extracted frame must meet the size and capacity requirements for [image encoding](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Image-Encoding). Both encoding and decoding allow at most **16,588,800,000 pixels** across one clip. At constant resolution, multiply width × height × frame count. This allows 8,000 frames at 1920 × 1080 or 2,000 at 3840 × 2160. Shorten the clip or reduce its resolution if it exceeds the limit.
3. Allow space on the working volume for extracted, marked and verification frames. Reserve space for the MP4 in the output folder as well. These can be different drives.

## Mark a clip

1. Add `demo.mov` in **Encode**. Choose the output folder, enter `Training / Session 04` and select Mode A.
2. Expand **Advanced settings**. Start at strength **8** and **Video encode parallelism** of **1**. The 1–8 setting affects only embedding after extraction.
3. Select **Start encoding**. Wait for frame verification after muxing finishes. **Cancel task** preserves files completed earlier in the batch.
4. After success, select **Open output folder** and enter the subfolder shown below. Archive all three files and deliver the MP4 separately.

```text
demo_watermarked/
├── demo_watermarked.mp4
├── demo.key
└── demo_evidence_manifest.json
```

```mermaid
flowchart TD
  A["Probe frame timestamps and duration"] --> B["Extract RGB frames in order"]
  B --> C["Embed text, clip identity and frame position"]
  C --> D["Mux lossless RGB H.264 and optional copied audio"]
  D --> E["Read the finished MP4 frame by frame"]
  E --> F{"Count, timing, authentication and RGB quality pass?"}
  F -->|Yes| G["Commit the output and report the worst frame"]
  F -->|No| H["Fail this item and inspect the reported stage"]
```

## What the checks mean

The app takes the first video stream excluding cover art. It uses `libx264rgb` at CRF 0 to preserve the marked RGB frames losslessly. Embedding itself changes pixels. The MP4 includes copied audio when present and omits subtitles and additional video streams.

The app checks each presentation timestamp and the final frame duration to preserve variable timing. It verifies the frame count, authenticated text, clip identity and frame position. Each decoded output frame must exceed 40 dB RGB PSNR against the corresponding decoded source frame. Look for the frame count, worst frame number and lowest PSNR in the results.

**Common problems**

- **Muxing fails** after embedding. The app copies optional audio streams. Check whether the source audio can be placed in MP4. Try a short compatible source to isolate the issue.
- **A player shows a blank picture.** Try a player supporting RGB H.264 before converting anything. Keep the original marked MP4 for inspection.
- **A re-export reads only partially.** Decode the archived copy first, then compare authentication counts and timeline ranges in [Interpret changes](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection).

---

**Related guides**  ·  [Strength, quality and speed](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters)  ·  [Decode and recover](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding)  ·  [Interpret changes](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection)  ·  [Privacy and storage](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
