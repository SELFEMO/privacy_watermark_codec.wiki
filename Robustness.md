[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness-zh-CN)

# Recovery limits

The most informative comparison uses two files and the same credential. Decode the archived marked output first. Then decode the edited or forwarded copy. This separates a credential problem from a change introduced during delivery.

## What the decoder can try

| What changed | What may help | What still limits recovery |
| --- | --- | --- |
| Crop or added borders | Header phase, original dimensions and block-origin search | Missing pixels remove observations permanently. |
| Right-angle rotation or flip | Exact orientations including mirrors | Further compression can distort otherwise aligned blocks. |
| Small rotation or resizing | Block periodicity, scale and translation estimates, then more candidates in deep recovery | Resampling can erase the difference used to encode a bit. |
| Horizontal shear with padding | Straight boundaries can support a shear estimate | Arbitrary perspective and local warping are outside this model. |
| JPEG export or overlay | Regional votes, interleaving and error correction | Repeated exports or a large occlusion can overwhelm redundancy. |

## What was observed

These are **historical examples** from the [validation record](https://github.com/SELFEMO/privacy_watermark_codec/blob/main/VALIDATION.md), not a new 1.0.3 benchmark. The first three rows belong to one photo series. The JPEG rows use a different 1024 × 768 synthetic fixture.

| Sample | Payload authentication | Visual finding |
| --- | --- | --- |
| Unchanged marked photograph | Passed | No obvious change |
| Rotated about −2.923° and cropped | Passed | Modified |
| About 2° horizontal shear with white padding | Passed | Modified |
| Synthetic JPEG, quality 90 | Passed | No obvious change |
| Synthetic JPEG, quality 85 | Passed | Uncertain |

In that photo series the marked image and eight derivatives all yielded authenticated text. The unmarked JPG yielded no message. These observations do not establish a success rate for new photographs or a safe JPEG setting. The independent pilot experiment missed its recovery target. It remains disabled by default.

## If the received copy fails

Try the earliest available export without stretching or rotating it again. Use [deep recovery](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding) if offered. Preserve the failed file and record the transformation history. Re-encoding it with a new watermark would answer a different question. A timeout tells you the search ended, not that a watermark never existed.

---

**Related guides**  ·  [Decode and recover](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding)  ·  [Interpret changes](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection)  ·  [How watermarking works](https://github.com/SELFEMO/privacy_watermark_codec/wiki/How-It-Works)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
