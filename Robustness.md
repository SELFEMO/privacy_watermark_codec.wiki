[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness-zh-CN)  ·  [v2.0.1 release](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 unreleased · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# Recovery limits

Use the same credential to decode the archived watermarked output first, then the edited or forwarded copy. If only the copy fails, ask for the earliest available export. If both fail, check that the archive is the marked output and that the key or password belongs to it.

## What the decoder can try

| What changed | What may help | What still limits recovery |
| --- | --- | --- |
| Crop or added borders | Header phase, original dimensions and block-origin search | Missing pixels remove observations permanently. |
| Right-angle rotation or flip | Exact orientations including mirrors | Further compression can distort otherwise aligned blocks. |
| Small rotation or resizing | Block periodicity, scale and translation estimates, then more candidates in deep recovery | Resampling can erase the difference used to encode a bit. |
| Horizontal shear with padding | Straight boundaries can support a shear estimate | Arbitrary perspective and local warping are outside this model. |
| JPEG export or overlay | Regional votes, interleaving and error correction | Repeated exports or a large occlusion can overwhelm redundancy. |

## What was observed

These **historical examples** come from the 0.2.12 media tests in the [validation record](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/VALIDATION.md). They do not measure the performance of v2.0.1 or v2.0.2. The first three rows belong to one photo series. The JPEG rows use a different 1024 × 768 synthetic fixture.

| Sample | Payload authentication | Visual finding |
| --- | --- | --- |
| Unchanged marked photograph | Passed | No obvious change |
| Rotated about −2.923° and cropped | Passed | Modified |
| About 2° horizontal shear with white padding | Passed | Modified |
| Synthetic JPEG, quality 90 | Passed | No obvious change |
| Synthetic JPEG, quality 85 | Passed | Uncertain |

In that photo series the marked image and eight derivatives all yielded authenticated text. The unmarked JPG yielded no message. These observations do not establish a success rate for new photographs or a safe JPEG setting. The independent pilot experiment missed its recovery target. It remains disabled by default.

## If the received copy fails

1. On **Decode**, expand **Inspection details** for the failed item. Check the file path and the error. For an authentication failure, check the credential. For unreadable media, check the file and format.
2. When the task ends, keep the credential selected. A timeout, missing valid header or damaged payload can make **Deep recovery (up to 60 seconds)** available. Selecting it [retries that item](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src/useMediaTasks.ts) and updates its result in place. Save the first error beforehand if you need a record.
3. If recovery still fails, preserve the received file and its processing history. Try an earlier copy without stretching, rotating or watermarking it again.

[Standard image recovery](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/crates/watermark-core/src/recovery.rs) allows up to 10 seconds per image, deep recovery up to 60. With [video](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/video.rs), eligible failed frames share one 10- or 60-second geometry search after the first pass. Extracting frames and checking the full clip take additional time. A video may return **Partially recovered** if some text survives. A video timeout without recovered text can offer the same retry button.

A search can finish early when it runs out of candidates. A timeout means the search reached its limit. Neither outcome proves the file never carried a watermark. See [Decode and recover](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding) for the full workflow.

---

**Related guides**  ·  [Decode and recover](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding)  ·  [Interpret changes](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection)  ·  [How watermarking works](https://github.com/SELFEMO/privacy_watermark_codec/wiki/How-It-Works)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
