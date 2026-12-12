[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Video-Encoding-zh-CN)

# Encode videos

Use video encoding when each frame needs to carry a message and its place in a clip. Try a short excerpt before committing a long recording. The output may be much larger than the original.

## Before starting

Open **FFmpeg info** and choose **Refresh**. Check that the bundled `ffmpeg` and `ffprobe` are available and match the recorded digests. Allow space for temporary RGB frames on the working volume and for the finished MP4 on the destination volume. These can be different drives.

## Mark a clip

1. Add `demo.mov` in **Encode**. Choose the output folder, enter `Training / Session 04` and select Mode A.
2. Expand **Advanced settings**. Start with **Video encode parallelism** at 1. This setting affects embedding after extraction.
3. Select **Start encoding**. Let the final verification finish even after the output video has been assembled.
4. Keep `demo_watermarked.mp4`, `demo.key` and `demo_evidence_manifest.json` together for archiving. Deliver the MP4 separately.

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

Frame timestamps preserve variable timing. The encoder uses `libx264rgb` at CRF 0 to preserve **marked** RGB frames. The watermark itself changes pixels. Every decoded output frame must exceed 40 dB against the corresponding decoded source frame. Inspect the lowest value and its frame number.

**Common problems**

- **Muxing fails** after embedding. The app copies optional audio streams. Check whether the source audio can be placed in MP4. Try a short compatible source to isolate the issue.
- **A player shows a blank picture.** Try a player supporting RGB H.264 before converting anything. Keep the original marked MP4 for inspection.
- **A re-export reads only partially.** Decode the archived copy first, then compare authentication counts and timeline ranges in [Interpret changes](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection).

---

**Related guides**  ·  [Strength, quality and speed](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters)  ·  [Decode and recover](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding)  ·  [Interpret changes](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection)  ·  [Privacy and storage](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
