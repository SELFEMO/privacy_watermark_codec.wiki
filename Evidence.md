[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence-zh-CN)

# Evidence manifests

Use an evidence manifest to answer a specific question. Does the file in hand match an original or a marked output recorded during encoding? For example, a renamed delivery PNG can still match, while a visually identical re-export may differ.

## Locate the record

| Mode | Where to look | Credential |
| --- | --- | --- |
| A | `pier_watermarked/pier_evidence_manifest.json` | `pier.key` in that directory |
| B | `watermarked_batch_…/batch_evidence_manifest.json` | `shared.key` |
| C | `custom_batch_…/batch_evidence_manifest.json` | Original password or exported `custom.key` |

In a batch, inspect `entries` for successful items. Check the paths and the input index in the output filename. If writing the batch manifest fails, completed media and the existing key are retained. Keep them and record the failure. A later encoding run produces a separate record.

## Compare a file yourself

1. Start with a trusted, unedited copy of the manifest. Locate the entry by `inputPath` and `outputPath`.
2. Calculate the SHA-256 of the file in hand with a local checksum tool. For the Mode A example, run the appropriate line in the directory containing the PNG.

| System | Command |
| --- | --- |
| macOS | `shasum -a 256 "pier_watermarked.png"` |
| Linux | `sha256sum "pier_watermarked.png"` |
| Windows Command Prompt | `certutil -hashfile "pier_watermarked.png" SHA256` |

3. Compare the full digest with `outputSha256` for the delivered file or `originalSha256` for the source. `keyFileSha256` applies to a saved key file. An image entry can include `psnr`. Video entries can include `frameCount`, `worstFrameIndex` and `worstFramePsnrDb`.

A mismatch can result from changing metadata alone. For visual differences use [Interpret changes](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection). A digest comparison depends on the trustworthiness of the reference.

## What the backend verifies

Version 1.0.1 registers the Tauri command `verify_evidence_manifest_cmd`. The desktop UI displays manifest paths but has no dedicated verification form. The command returns two separate findings.

- `manifestStatus` is `ok` or `mismatch` for the key-bound check. The app serializes the unsigned manifest fields, appends the derived key and computes SHA-256. Password verification uses the recorded salt and iteration count. An older record without derivation data can require the key file.
- `selectedFileStatus` is `matches_original`, `matches_output`, `mismatch` or `not_checked`. A match can be against **any** entry in that manifest. Do not rely on the file match if the manifest check failed.

Keep the original JSON private. Paths can expose project names and account names. A holder of the key can create a record. The check alone cannot establish authorship, a trusted timestamp or legal ownership.

---

**Related guides**  ·  [Keys and passwords](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management)  ·  [Interpret changes](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection)  ·  [Privacy and storage](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
