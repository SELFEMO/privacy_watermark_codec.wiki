[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection-zh-CN)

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
  F -->|No| H["Compare suspicious regions with the original"]
  A --> I["Compare SHA-256 with a trusted manifest if available"]
```

## Read the image verdict

Open **Inspection details** on the result. Review the original and inspected copy side by side. If registration reports a rotation or mirror, align the views before examining the indicated regions.

| Label | How to use it |
| --- | --- |
| No obvious tampering | The comparison found no clear change at its sensitivity. A different file encoding can still change the byte digest. |
| Suspicious change | The evidence is uncertain. Smooth gradients and near-equal brightness values can shift during quantization. Check a less processed copy. |
| Modification detected | A change or geometric transformation was flagged. Look for cropping, overlays or reorientation. The label alone cannot determine intent. |

**Corrected codewords** counts error-correction work on the message. It does not count edited regions. A suspicious region points to an area to inspect, not a pixel-accurate mask of an edit.

## Read the video timeline

First compare **valid / actual frames** with **declared total frames**. Then compare ranges on the received timeline (**actual**) with positions declared by the watermark (**original**). Frame positions and clock time can diverge with variable frame rates.

| Observation | Example using frame identities A, B, C, D |
| --- | --- |
| Deletion | A, C, D leaves B missing. |
| Insertion | A, B, X, C, D has an extra position. |
| Replacement | A, X, C, D can indicate a replacement around B. Check neighboring frames. |
| Duplicate / out of order | A, B, B, C, D repeats B. A, C, B, D reverses two positions. |

These are illustrations. An unreadable frame alone cannot identify the edit. **Missing originals** already includes deletions and replacements. Do not add those counters a second time. A frame can retain its identity while its visual content changes.

**Partially recovered** means text was found without full frame authentication. Older clips without timeline identity may authenticate every remaining frame while their original ordering remains uncertain.

---

**Related guides**  ·  [Decode and recover](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding)  ·  [Evidence manifests](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence)  ·  [Recovery limits](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
