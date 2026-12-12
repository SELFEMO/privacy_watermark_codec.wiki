[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters-zh-CN)

# Strength, quality and speed

Start with a short identifier and the defaults. Save one reference output, then change a single control at a time. Strength changes the pixels. Parallelism changes how much work the computer attempts at once.

| Setting | Default | Range | Where it matters |
| --- | --- | --- | --- |
| Embedding strength | 8 | 3–20 in steps of 1 | **Encode → Advanced settings** |
| Video encode parallelism | 1 | 1–8 | Frame embedding after extraction |
| Video decode parallelism | 1 | 1–8 | Local frame inspection, independent of the sender |
| Recovery search | Standard | 10 s standard, 60 s deep | Eligible failed results in **Decode** |

The video sliders appear when the corresponding input includes video. Start at 1 on a laptop. If the disk is keeping up and the CPU is underused, try 2. Lower it if the machine begins swapping or competing for disk access. The runtime may use fewer workers than requested.

## Read the quality gate

RGB PSNR compares the original pixels with the marked pixels. For 8-bit RGB, MSE is the mean squared difference across all red, green and blue samples.

$$
\mathrm{PSNR}=10\log_{10}\left(\frac{255^2}{\mathrm{MSE}}\right)\ \mathrm{dB}
$$

The unrounded value must be **strictly greater than 40 dB**. A displayed 40.00 dB can hide rounding. For video the lowest frame value decides the outcome. PSNR measures the embedding change, not recovery probability or proof of ownership.

On a quality failure the encoder can retry in steps of 1 down to 3 for images or 4 for video frames. A video setting of 3 stays at 3. Increasing strength can help a signal survive compression but uses more of the quality budget.

## Capacity or quality?

- **Insufficient capacity** means the protected payload does not fit. Try a short job number in place of a paragraph. UTF-8 byte counts vary and the payload also contains authentication and correction data. A fixed character allowance would be misleading.
- **Low PSNR** means the visual change is too large. Lower the requested strength, shorten the message or choose another source.
- **Slow video inspection** calls for a local parallelism adjustment. Changing the sender's strength cannot speed up an existing clip.

---

**Related guides**  ·  [Encode images](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Image-Encoding)  ·  [Encode videos](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Video-Encoding)  ·  [Recovery limits](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
