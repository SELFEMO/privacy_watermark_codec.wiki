[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started-zh-CN)

# Quick start

Try a round trip with a copy of one photograph before you process a collection. The goal is to recover a short reference from the finished image using only the image and its key.

**You need** the [desktop app](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation), a full-resolution photo named `harbor.jpg` and a writable output folder. Use a photograph with some detail. A tiny logo may not have room for the message.

## 1. Mark the photograph

1. Open **Encode**. Drop `harbor.jpg` on **Choose images or videos**. Select an empty folder under **Choose output folder**.
2. Enter `Studio North / Harbor / Proof 07` in **Watermark text**. This is the message you want to read later.
3. Keep **Mode A · Independent key** and the default strength of **8**. Select **Start encoding**.
4. Check the result for this file. With a fresh output folder, expect this layout.

```text
harbor_watermarked/
├── harbor_watermarked.png
├── harbor.key
└── harbor_evidence_manifest.json
```

The PNG is the delivery copy. The key lets you read the message. The manifest records the file digests. Keep the original photo as well.

## 2. Read it back

Open **Decode**, add `harbor_watermarked.png`, choose `harbor.key` and select **Decode and inspect**. Compare the recovered text with the reference above. You do not need to supply `harbor.jpg` for decoding.

Open **Inspection details** and read the content verdict separately. A readable note can survive an edit. See [Interpret changes](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection).

## 3. Decide what to send

Send just the PNG to someone who only needs to view it. To let a recipient read the note, deliver the key through a separate trusted channel. Keep an unchanged copy of the output before a chat service or editor recompresses it.

**If the first attempt fails**, confirm that you selected the output PNG and its matching key. For a capacity error, try a larger source or a shorter note. If all you have is a received image, start with [Scan unknown images](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Scanning).

---

**Related guides**  ·  [Installation and removal](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation)  ·  [Encode images](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Image-Encoding)  ·  [Decode and recover](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding)  ·  [Keys and passwords](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
