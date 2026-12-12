[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/How-It-Works-zh-CN)

# How watermarking works

The decoder can read a message without the original photo because the marked pixels carry both synchronization data and an encrypted payload. The credential supplies the secret. Keep the original for comparison if a change is later disputed.

## Follow one bit through an image

1. **Describe the source.** The encoder computes a perceptual fingerprint of the image. Global and regional features let the decoder compare content after alignment. The payload representation has to fit the available blocks.
2. **Protect the message.** PBKDF2-HMAC-SHA256 derives key material from a secret and salt. New keys use 210,000 iterations. ChaCha20-Poly1305 encrypts the payload and supplies an authentication tag. The public header carries information such as the salt, dimensions, strength and payload length.
3. **Spread the bits.** BCH adds redundant bits for error correction. Interleaving spreads neighboring losses across codewords so a crop is less likely to erase a whole codeword. It cannot recreate unlimited lost data.
4. **Modify luminance.** The encoder processes 8 × 8 blocks with a three-level Haar discrete wavelet transform (DWT). It measures a difference between directional details at a coarse scale. Quantization index modulation (QIM) moves this value toward one of two sets of allowed values, one set for each bit. The decoder estimates which set is closer.
5. **Check the result.** Reconstructed RGB pixels must meet the [quality gate](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters). Video adds a clip identity, frame position and total count before embedding. The finished clip is read back after muxing.

## How recovery decides

The decoder first tries the observed orientation. An 8 × 8 block grid has 64 possible pixel offsets. Samples rank candidate offsets. A full header must pass its CRC. The decoder uses the header to align blocks, pools observations from different regions, corrects errors and checks the protected payload.

A strong synchronization score earns another check. Only a valid payload check and authenticated decryption allow the text to be returned. Content comparison then asks whether the aligned picture still resembles the embedded reference.

## Which reader to use

The current encoder uses the interleaved Haar profile (2). The reader retains support for the older single-level Haar (0), pyramid (1) and historical DCT formats. Older apps may not read a newly marked file. Experimental pilot synchronization (3) is off in the desktop encoder. See [Recovery limits](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness) for the evidence behind that choice.

For implementation details, start with [the Rust core](https://github.com/SELFEMO/privacy_watermark_codec/tree/main/crates/watermark-core/src) and [the architecture notes](https://github.com/SELFEMO/privacy_watermark_codec/blob/main/PROJECT_OVERVIEW.md).

---

**Related guides**  ·  [Strength, quality and speed](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters)  ·  [Recovery limits](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness)  ·  [Development and releases](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
