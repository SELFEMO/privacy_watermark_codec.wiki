[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Scanning-zh-CN)  ·  [v2.0.1 release](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 unreleased · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# Scan unknown images

Use **Unknown image scan** when you have a picture without its key. It probes for the app's public watermark header and separately searches the file for readable keywords. The private message stays encrypted.

## Inspect the received file

1. Keep the file as received. Screenshots and editor exports can remove metadata and change the signal.
2. Click **Choose unknown images** or drop images or folders. Select PNG, JPG, JPEG, WebP, BMP, TIF or TIFF. This tab excludes video. Each image must fit both limits of **80,000,000 bytes** and **96,000,000 pixels**. If either side is shorter than 128 pixels, the scan skips the header probe and still checks keywords.
3. Further selections and drops add files and skip duplicate paths. Expand **Current import** to remove an entry or **Clear import**. Click **Scan privacy watermark**. On Windows, **Keyless scan** from the image context menu replaces the scan list and starts automatically.
4. Read **Scan feedback** in pages of 50. To stop early, select the global **Cancel task** button. The app shows the processed count and keeps results for those files. Starting another scan resets the feedback list.

```mermaid
flowchart TD
  A["Image"] --> B["Probe for a public watermark header"]
  A --> C["Look for readable metadata markers"]
  B --> D{"Valid public header?"}
  D -->|Yes| E["Report structure and request a key for text"]
  D -->|No| F["No header found in this pass"]
  C --> G["List keyword clues and excerpts separately"]
```

## Interpret the results

| What you see | Meaning and next step |
| --- | --- |
| **Trace found** | A public watermark header was detected. Check its algorithm, salt, payload bytes, route step, strength and any original dimensions. The message has yet to be authenticated. With authorization and credentials, use [Decode and recover](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding). |
| **Not detected** | This pass found no valid public header. Check the keyword list anyway. Cropping, resampling and other proprietary schemes can limit detection. |
| **Keyword clue, unverified** | Up to eight snippets can include C2PA, SynthID, ComfyUI or a Stable Diffusion parameter block. Review the context and use the appropriate provenance tool for verification. |
| **Failed** | Check the file size, pixel count, actual format and readability. Oversized images show the pixel count and limit. A failed scan gives no finding about the watermark. |

For example, a JPEG can show **Not detected** and still list a Stable Diffusion parameter block. A keyword alone cannot verify a provenance signature, identify an author or prove that a particular generator was used. Keep snippets containing prompts or identifying information private.

---

**Related guides**  ·  [Decode and recover](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding)  ·  [Interpret changes](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection)  ·  [Privacy and storage](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
