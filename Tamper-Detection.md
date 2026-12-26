[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection-zh-CN)  ·  [v2.0.1 release](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 unreleased · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# Interpret changes

An authenticated message can survive a crop. The crop may still change the image fingerprint. When reviewing a dispute, write down **which message was recovered**, **what visual changes were flagged** and **whether the file matches the archived bytes** separately.

```mermaid
flowchart TD
  A["Decode a received copy"] --> B{"Authenticated text?"}
  B -->|No| C["Check credentials and recovery limits"]
  B -->|Yes| D["Record the recovered message"]
  D --> E["Review fingerprint and alignment"]
  E --> F{"Video?"}
  F -->|Yes| G["Review coverage and timeline ranges"]
  F -->|No| H["Compare the received picture with the original in an image viewer"]
  A --> I["Compare SHA-256 with a trusted manifest if available"]
```

## Read the image verdict

In **Decode**, read the verdict next to the filename, then expand **Inspection details**. If **Sync registration** reports a rotation, mirror or shear, take that into account when comparing the source and received copy in an external image viewer.

| Label | How to use it |
| --- | --- |
| No obvious tampering | The comparison found no clear change at its sensitivity. A different file encoding can still change the byte digest. |
| Suspicious change | The evidence is uncertain. Smooth gradients and near-equal brightness values can shift during quantization. Check a less processed copy. |
| Modification detected | A change or geometric transformation was flagged. Look for cropping, overlays or reorientation. The label alone cannot determine intent. |

The [details panel](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src/components/DecodePanel.vue) shows **Suspicious regions** as a count when present. It does not display a map or side-by-side pictures. **Corrected codewords** counts error-correction work on the message. It tells you nothing about the number of edits.

The value labeled **Key-bound check code** is the [distance between the image fingerprints](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/crates/watermark-core/src/watermark.rs). Even a distance of zero can coexist with a geometry change or a flagged region. To check the file digest, use the [evidence manifest](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence).

## Read the video timeline

Compare **Valid frames** (valid / actual) with **Declared total frames**. For clips with frame identities, repeated copies of the same original frame count once toward coverage. **Timeline anomaly ranges** shows up to eight ranges, followed by the number of additional ranges. Frame numbers start at 1. **Actual** refers to the received sequence and **original** to positions recorded in the watermark. With variable frame rates, a frame number alone cannot tell you the playback time.

| Observation | Example using frame identities A, B, C, D |
| --- | --- |
| Deletion | A, C, D leaves B missing. |
| Insertion | A, B, X, C, D has an extra position. |
| Replacement | A, X, C, D can indicate a replacement around B. Check neighboring frames. |
| Duplicate / out of order | A, B, B, C, D repeats B. A, C, B, D reverses two positions. |

These are illustrations. An unreadable frame alone cannot identify the edit. **Missing originals** already includes deletions and replacements. Do not add those counters a second time. A frame can retain its identity while its visual content changes.

**Partially recovered** means text was found but the [whole clip check](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/video.rs) did not pass. For example, `4/4` valid frames with four declared frames can still have an order error. Conversely, all frame identities can authenticate while the visual verdict reports **Modification detected**. Check content-modified, uncertain and transformed frame counts separately.

For older clips without frame identities, **Declared total frames** shows `-`. All remaining frames may authenticate, but the original order remains uncertain.

---

**Related guides**  ·  [Decode and recover](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding)  ·  [Evidence manifests](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence)  ·  [Recovery limits](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
