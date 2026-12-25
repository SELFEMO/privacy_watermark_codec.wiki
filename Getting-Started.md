[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started-zh-CN)  ·  [v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · `bea1e6d`](https://github.com/SELFEMO/privacy_watermark_codec/tree/bea1e6d0b7db7351ad60f065514a369a3fb55f45)

# Quick start

For your first watermark, use an [installer from v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1) or follow the [installation guide](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation). A [build from `main`](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development) can also display 2.0.1. The steps below apply to both. [Check which media tools you have](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg) before working with video.

Start with one full-resolution photograph named `harbor.jpg` and a writable empty folder. The goal is to read back a delivery reference using only the marked copy and its key.

## 1. Mark the photograph

1. Open **Encode**. If files are already selected, expand **Current import** and click **Clear import**. Drop the photo on **Choose images or videos**.
2. Drop the empty folder on **Choose output folder**. Enter `Studio North / Harbor / Proof 07` in **Watermark text**.
3. Keep **Mode A · Independent key** and the default strength of **8**. Select **Start encoding**.
4. When encoding finishes, select **Open output folder**. Open `harbor_watermarked/` inside the folder you chose.

```text
harbor_watermarked/
├── harbor_watermarked.png
├── harbor.key
└── harbor_evidence_manifest.json
```

The PNG is the delivery copy. The key lets you read the message. The evidence manifest records file digests. Archive all three and keep the original separately.

## 2. Read it back

In **Decode**, drop `harbor_watermarked.png` on **Choose watermarked media** and `harbor.key` on **Choose key files**. Select **Decode and inspect**. You can leave the original and manifest in the archive. Compare the recovered text with the reference above.

Read the integrity label beside the filename. Expand **Inspection details** to see the key-bound check code and corrected codeword count. A readable message can survive edits. See [Interpret changes](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection).

## 3. Deliver the copy

Send just the PNG to someone who only needs to view it. To authorize a recipient to read the note, send the key through a separate trusted channel. Keep an unchanged copy before a chat service or editor recompresses it.

If the first attempt fails, check that the PNG and key came from the same subfolder. For a capacity error, shorten the message or use a larger source. If you only have the image, start with [Scan unknown images](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Scanning).

---

**Related guides**  ·  [Installation and removal](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation)  ·  [Encode images](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Image-Encoding)  ·  [Decode and recover](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding)  ·  [Keys and passwords](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
