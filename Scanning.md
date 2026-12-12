[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Scanning-zh-CN)

# Scan unknown images

**Unknown image scan** helps you decide what to investigate when you have a picture but no key. It examines public structure and readable clues without decrypting a private note.

## Inspect the received file

1. Save the file as received. Taking a screenshot or saving through an editor can lose metadata and change the signal.
2. In **Unknown image scan**, select images or drop a folder. Video is outside this tab's scope.
3. Select **Scan privacy watermark**. Read the headline and the individual entries under **Scan feedback**.

```mermaid
flowchart TD
  A["Image"] --> B["Probe for a public watermark header"]
  A --> C["Look for readable metadata markers"]
  B --> D{"Valid public header?"}
  D -->|Yes| E["Report structure and request a key for text"]
  D -->|No| F["No header found in this pass"]
  C --> G["List keyword clues and excerpts separately"]
```

| Finding | Interpretation and next step |
| --- | --- |
| Public header | Fields may include algorithm, salt, payload size and dimensions. Ask the sender for authorized credentials and use [Decode and recover](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding). |
| Keyword clue | A string such as C2PA, SynthID or Stable Diffusion was found in the inspected content. Review the excerpt and consult the relevant provenance tool. |
| No header detected | Check the clue list anyway. Resampling, cropping, unsupported schemes and proprietary signals limit what this scan can detect. |
| Scan failed | Check the file type, size and readability. A failed scan gives no finding about the watermark. |

For example, a JPEG can show a generation parameter block while the header summary reports no detection. A keyword does not verify a signed provenance record or establish who made a picture. Keep excerpts private if they contain prompts or identifying metadata.

---

**Related guides**  ·  [Decode and recover](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding)  ·  [Interpret changes](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection)  ·  [Privacy and storage](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
