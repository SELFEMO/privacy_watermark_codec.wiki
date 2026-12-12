[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Image-Encoding-zh-CN)

# Encode images

For a photographer delivering proofs, the useful identifier might be a job number such as `© Studio North · HBR-07`. Put a different recipient code on each copy by encoding separate batches. The text box applies to the whole current selection.

## Prepare and encode

1. Keep the originals. Pick one full-size image first, or prepare a folder of photos with similar dimensions.
2. In **Encode**, add the files. Expand the list to catch unintended subfolders. Choose a separate, writable output folder.
3. Enter a short, nonempty message. Choose **Independent key** for separate access, **Shared key** for a single archive or **Custom password** for password access.
4. Leave **Advanced settings** at the defaults for the first pass. Select **Start encoding** and inspect each result, including any failures.

```mermaid
flowchart TD
  A["Original image + message + credential"] --> B["Fingerprint and encrypt"]
  B --> C{"Room for the protected message?"}
  C -->|No| D["Shorten the message or use a larger original"]
  C -->|Yes| E["Embed and measure RGB PSNR"]
  E -->|Above 40 dB| F["Write PNG and record the result"]
  E -->|At most 40 dB| G{"Lower strength available?"}
  G -->|Yes| E
  G -->|No| H["Report failure for this item"]
```

## Find the right files

For `pier.jpg` and `tide.jpg` in that order, Mode A creates separate `pier_watermarked/` and `tide_watermarked/` folders. Each holds a PNG, its own key and its own manifest. Mode B groups both photos into one dated directory.

```text
watermarked_batch_YYYYMMDD_HHMMSS/
├── pier_1_watermarked.png
├── tide_2_watermarked.png
├── shared.key
└── batch_evidence_manifest.json
```

The index reflects input order. Names are sanitized and existing directories can change the final path. Use the path reported by the app. Decode one output with the intended credential before sending copies.

**One file fails while others succeed?** Keep completed items. Retry only the affected source. A small image may need a shorter message even when another file holds the same text. For a quality error, see [Strength, quality and speed](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters).

---

**Related guides**  ·  [Keys and passwords](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management)  ·  [Strength, quality and speed](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters)  ·  [Decode and recover](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding)  ·  [Evidence manifests](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
