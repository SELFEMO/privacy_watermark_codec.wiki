[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)

# Decode and recover

Use **Decode** when you have a marked image or clip and permission to read its watermark. A source image and evidence manifest are optional references for later comparisons.

## Read a batch

1. Add the marked media to **Choose watermarked images or videos**. Keep the original received copy unchanged.
2. Supply **one kind of credential**. Choose a shared key, select multiple independent keys together, or enter the original Mode C password. Clear the other field before switching.
3. Select **Decode and inspect**. Results appear as individual items complete. Expand **Inspection details** for the file in question.
4. Read the text and check the integrity label. For video, compare valid frames, declared total and any timeline anomalies. A partially recovered clip can contain readable text.

```mermaid
flowchart TD
  A["Marked copy + matching credential"] --> B["Standard recovery"]
  B --> C{"Result"}
  C -->|Authenticated| D["Read text and inspect content separately"]
  C -->|Key mismatch| E["Check the key or password"]
  C -->|Read error| F["Check the actual media file"]
  C -->|Timeout, missing header or damaged payload| G["Try Deep recovery for that item"]
  G --> H{"Authenticated?"}
  H -->|Yes| D
  H -->|No| I["Request a less altered copy"]
```

## When to retry

**Deep recovery (up to 60 seconds)** appears for a timeout, missing header or corrupt payload. It retries that item with the currently selected credentials and updates its result in place. The standard search has a 10-second budget. Neither limit covers every I/O and video processing step. Failed video frames share one recovery budget per clip.

For a rotated or recompressed copy, first try the received file directly. If needed, use deep recovery before applying another edit. If the archived PNG decodes with the same key and the derivative does not, request an earlier export.

A key mismatch calls for a credential check. An unreadable file calls for a readable copy. A failed authentication cannot supply trustworthy text.

---

**Related guides**  ·  [Keys and passwords](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management)  ·  [Interpret changes](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection)  ·  [Recovery limits](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness)  ·  [Troubleshooting](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
