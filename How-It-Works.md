[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/How-It-Works-zh-CN)  ·  [v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · `bea1e6d`](https://github.com/SELFEMO/privacy_watermark_codec/tree/bea1e6d0b7db7351ad60f065514a369a3fb55f45)

# How watermarking works

In **Decode**, select the watermarked file and its matching `.key` file or Mode C password. The pixels carry synchronization data and the encrypted message, so you can recover the text without the source image or evidence manifest. Keep the source for visual comparisons and the [manifest](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence) for file comparisons.

## Follow one bit through an image

1. **Describe the source.** The encoder computes a perceptual fingerprint of the image. Global and regional features let the decoder compare content after alignment. The message and its supporting data must fit the available blocks. If capacity runs out, try a shorter message or a larger source.
2. **Protect the message.** PBKDF2-HMAC-SHA256 derives key material from a secret and salt. New keys use 210,000 iterations. ChaCha20-Poly1305 encrypts the payload and supplies an authentication tag. The public header carries information such as the salt, dimensions, strength and payload length.
3. **Spread the bits.** BCH adds redundant bits for error correction. Interleaving spreads neighboring losses across codewords so a crop is less likely to erase a whole codeword. It cannot recreate unlimited lost data.
4. **Modify luminance.** The encoder processes 8 × 8 blocks with a three-level Haar discrete wavelet transform (DWT). It measures a difference between directional details at a coarse scale. Quantization index modulation (QIM) moves this value toward one of two sets of allowed values, one set for each bit. The decoder estimates which set is closer.
5. **Check the result.** Images must pass the RGB [quality gate](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters) of strictly more than 40 dB PSNR. Each new video frame also carries a clip identifier, position and total frame count. The app [reads back the finished clip](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/src/video.rs) to check frame timing, authenticated text, frame identity and quality. Even the lowest frame PSNR must exceed 40 dB.

## How recovery decides

The decoder first tries the observed orientation. An 8 × 8 block grid has 64 possible pixel offsets. Samples rank candidate offsets. A full header must pass its CRC. The decoder uses the header to align blocks, pools observations from different regions, corrects errors and checks the protected payload.

**Unknown image scan** can report a possible project watermark from its header. To read the text, use **Decode** with the matching credential. The decoder must validate the payload and authenticate decryption before displaying the text. The [visual verdict](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection) also considers geometry and fingerprint differences. A crop can leave the text readable while triggering **Modification detected**.

## Which reader to use

The desktop encoder writes the interleaved Haar profile (2). Use the current reader for new outputs. It also reads earlier single-level Haar (0), pyramid (1) and historical DCT files with their existing credentials. No manual format selection is needed. Older apps may miss new watermarks. Experimental pilot synchronization (3) is disabled in the desktop encoder. See [Recovery limits](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness) for the evidence behind that choice.

For implementation details, see the [Rust watermark core](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/crates/watermark-core/src/watermark.rs) and [architecture notes](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/PROJECT_OVERVIEW.md).

---

**Related guides**  ·  [Strength, quality and speed](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters)  ·  [Recovery limits](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness)  ·  [Development and releases](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
