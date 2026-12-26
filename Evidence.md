[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence-zh-CN)  ·  [v2.0.1 release](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 unreleased · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# Evidence manifests

A trusted manifest lets you check whether a file matches the bytes of a recorded source or watermarked output. Renaming a PNG preserves its digest. Re-exporting the same picture can change it.

## Locate the record

After at least one file succeeds, select **Open output folder** in **Encode**. Mode A opens the chosen folder. Follow the output path on the result to the individual file’s subfolder. Modes B and C open the batch folder and show the **Evidence manifest** path when available.

| Mode | Where to look | Credential |
| --- | --- | --- |
| A | `pier_watermarked/pier_evidence_manifest.json` | `pier.key` in that directory |
| B | `watermarked_batch_…/batch_evidence_manifest.json` | `shared.key` |
| C | `custom_batch_…/batch_evidence_manifest.json` | Original password or exported `custom.key` |

Mode A saves the media, key and manifest together for each successful item. A batch manifest covers successful items only. Match the input index in the output filename to the import order, including failed items. If writing the batch manifest fails, keep the completed media and any saved key. A new run creates a separate record.

## Read the JSON

The manifest records `generatedAt` in UTC, `hashAlgorithm`, `signatureAlgorithm`, `manifestSignature` and `release` metadata about updates and package signing. It includes `salt`, `kdfAlgorithm` and `iterations` for key derivation. It omits the password, decryption key and watermark text.

Each item in `entries` identifies the paths and `mediaType`. Images record `psnr` in dB. Videos record `frameCount`, the one-based `worstFrameIndex` and, when finite, `worstFramePsnrDb`. These values describe quality at encoding time.

## Compare a file yourself

1. Start with a trusted, unedited copy of the manifest. Locate the entry by `inputPath` and `outputPath`.
2. Calculate the SHA-256 of the file in hand with a local checksum tool. For the Mode A example, run the appropriate line in the directory containing the PNG.

| System | Command |
| --- | --- |
| macOS | `shasum -a 256 "pier_watermarked.png"` |
| Linux | `sha256sum "pier_watermarked.png"` |
| Windows Command Prompt | `certutil -hashfile "pier_watermarked.png" SHA256` |

3. Compare the full digest with `outputSha256` for the delivered file or `originalSha256` for the source. To check an archived `.key` file, hash it separately and compare with `keyFileSha256`. That field is `null` when Mode C exports no key.

A mismatch can result from changing metadata alone. For visual differences use [Interpret changes](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection). A digest comparison depends on the trustworthiness of the reference.

## What the backend verifies

The desktop interface has no manifest verification form. Integrations can call the [Tauri command `verify_evidence_manifest_cmd`](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/commands.rs) with `manifestPath`, either `keyFile` or `customPassword`, and optionally `selectedFilePath` for one media file. Read the [verification results](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/evidence.rs) separately.

- `manifestStatus` reports `ok` or `mismatch` for the key-bound check. `status` repeats that result. Password verification uses the stored derivation settings. Older records missing these settings may require the original key file.
- `selectedFileStatus` reports `matches_original`, `matches_output` or `mismatch` against **any entry** in the manifest. Use `selectedFileSha256` to locate the exact entry. Omitting the file returns `not_checked`. A manifest mismatch makes the file comparison unreliable.

Keep the original JSON private. Paths can expose project names and account names. A holder of the key can create a record. The check alone cannot establish authorship, a trusted timestamp or legal ownership.

---

**Related guides**  ·  [Keys and passwords](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management)  ·  [Interpret changes](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection)  ·  [Privacy and storage](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
