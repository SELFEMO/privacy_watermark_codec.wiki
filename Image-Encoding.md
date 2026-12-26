[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Image-Encoding-zh-CN)  ·  [v2.0.1 release](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 unreleased · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# Encode images

The whole batch receives the same message, such as `© Studio North · HBR-07`. Encode separate batches to give different recipients different identifiers.

## Prepare and encode

1. Keep the originals. Choose PNG, JPG, JPEG, WebP, BMP, TIF or TIFF. Each side must be 256–65,535 pixels, with at most 64,000,000 pixels total. A file at the minimum size can still lack capacity.
2. In **Encode → Choose images or videos**, select files or drop a folder. New paths are appended and duplicates skipped. Expand **Current import** to review the list. Use **Choose output folder** to set a separate writable destination.
3. Enter **Watermark text**. Include at least one non-whitespace character. The field keeps up to 800 Unicode scalar values. Start with a short identifier.
4. Select **Mode A · Independent key** for separate access, **Mode B · Shared key** for one archive or **Mode C · Custom password** for password access.
5. Leave **Advanced settings** at strength **8** for the first pass. Select **Start encoding**. Check each item's output path and PSNR or its failure message.

```mermaid
flowchart TD
  A["Original image + message + credential"] --> B["Compute the key-bound check code and encrypt"]
  B --> C{"Room for the protected message?"}
  C -->|No| D["Shorten the message or use a larger original"]
  C -->|Yes| E["Embed and measure RGB PSNR"]
  E -->|Above 40 dB| F["Write PNG and record the result"]
  E -->|At most 40 dB| G{"Lower strength available?"}
  G -->|Yes| E
  G -->|No| H["Report failure for this item"]
```

## Find the right files

**Open output folder** appears once the results include a successful file. For `pier.jpg` and `tide.jpg` in that order, the destination depends on the mode.

- **Mode A** opens your chosen folder. Look inside `pier_watermarked/` for `pier_watermarked.png`, `pier.key` and `pier_evidence_manifest.json`. The other photo has its own `tide_watermarked/` folder.
- **Mode B** opens the batch subfolder directly. When both photos succeed, expect this layout.

```text
watermarked_batch_YYYYMMDD_HHMMSS/
├── pier_1_watermarked.png
├── tide_2_watermarked.png
├── shared.key
└── batch_evidence_manifest.json
```

- **Mode C** opens `custom_batch_YYYYMMDD_HHMMSS/` with the same numbering and batch manifest as Mode B. If exported, the key is `custom.key`.

Numbers start at 1 and follow input positions. Spaces and other special characters become underscores. A folder name collision adds a suffix such as `_1` or `_2`. Follow the reported paths and decode a sample with the intended credential before delivery.

## Handle an incomplete batch

The app continues after individual failures. Cancellation preserves completed files. Modes B and C attempt to write a batch manifest covering successful items whenever at least one succeeds. If that write fails, the results show a separate warning and the app keeps the completed images and any exported key.

Retry only failed or unprocessed originals. For capacity errors, shorten the message or use a larger source. For quality errors, see [Strength, quality and speed](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters).

---

**Related guides**  ·  [Keys and passwords](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management)  ·  [Strength, quality and speed](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters)  ·  [Decode and recover](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding)  ·  [Evidence manifests](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
