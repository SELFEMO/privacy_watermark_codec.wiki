[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters-zh-CN)  ·  [v2.0.1 release](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 unreleased · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# Strength, quality and speed

Start with a short identifier and the defaults. Save one reference output and change one setting at a time. Strength affects pixels. Parallelism controls how many frames the computer processes at once.

| Setting | Initial value | Range | Where it matters |
| --- | --- | --- | --- |
| Watermark text | Empty | Up to 800 Unicode scalar values, including at least one non-whitespace character | **Encode → Content and key**, shared by the whole batch |
| Key mode | A · Independent key | A, B, C | Mode C requires at least 12 Unicode scalar values and starts with **Write .key file** checked |
| Embedding strength | 8 | 3–20 in steps of 1 | **Encode → Advanced settings**, images and video |
| Video encode parallelism | 1 | 1–8 in steps of 1 | **Encode → Advanced settings**, embedding after extraction |
| Video decode parallelism | 1 | 1–8 in steps of 1 | **Decode → Advanced settings**, local frame inspection |
| Geometry recovery | Standard | Up to 10 s standard or 60 s deep | **Deep recovery** button on eligible failures |

The fields count Unicode scalar values. For example, `水` and `🌊` each count as one. A combined emoji can count as several. The text field truncates input after 800. Actual media capacity may be lower.

Video sliders appear when the corresponding input list contains a clip. Available CPUs cap parallelism, which stays local to the device. Start at 1. If the disk keeps up and the CPU has capacity, try 2. Lower the setting if paging or disk contention increases. Recovery limits do not cover all file access, extraction and initial inspection. Eligible failed frames share one recovery budget per clip.

## Read the quality threshold

For 8-bit RGB images, MSE is the mean squared difference between source and output across all red, green and blue samples.

$$
\mathrm{PSNR}=10\log_{10}\left(\frac{255^2}{\mathrm{MSE}}\right)\ \mathrm{dB}
$$

The unrounded value must be **strictly greater than 40 dB**. A passing value may round to 40.00 dB. For video, the worst frame read back from the finished clip determines the outcome. PSNR measures pixel change. It cannot predict recovery probability or establish ownership.

If embedding fails its quality check, the encoder retries in steps of 1 down to **3 for images** or **4 for video frames**. A video setting of 3 stays at 3. Greater strength may improve resistance to compression while increasing pixel changes.

## Choose an adjustment

- **Insufficient capacity** calls for a shorter identifier or a larger original. Messages of equal length can occupy different numbers of UTF-8 bytes. Authentication and error correction also take space.
- **Low PSNR** calls for lower strength, a shorter message or different media.
- **Slow video inspection** can benefit from changing local decode parallelism. You can use the existing clip.

---

**Related guides**  ·  [Encode images](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Image-Encoding)  ·  [Encode videos](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Video-Encoding)  ·  [Recovery limits](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
