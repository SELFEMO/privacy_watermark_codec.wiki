[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management-zh-CN)  ·  [v2.0.1 release](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 unreleased · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# Keys and passwords

Choose the mode by deciding who should be able to read which files. Anyone with the matching `.key` can decrypt the watermark. The file contains derived key material, even when you used a password.

```mermaid
flowchart TD
  A{"Read with a password?"} -->|Yes| C["C · Custom password"]
  A -->|No| B{"One credential for the entire batch?"}
  B -->|Yes| D["B · Shared key"]
  B -->|No| E["A · Independent key per file"]
  C --> F{"Export a second way to read it?"}
  F -->|Yes| G["Protect custom.key as carefully as the password"]
  F -->|No| H["Keep the exact password securely"]
```

| Mode | Best fit | Output and access |
| --- | --- | --- |
| A · Independent | Photos licensed to different people | Each item directory has its own `<name>.key`. Give each recipient only the relevant key. |
| B · Shared | One team managing one archive | One `shared.key` in `watermarked_batch_…` opens that batch. A new batch generates another key even if the filename repeats. |
| C · Custom | Two parties with a secure way to share a password | The `custom_batch_…` folder contains `custom.key` only if **Write .key file** is enabled. Either the matching key or the password can be used. |

## Decide whether to write a key file

Modes A and B require a key file and keep **Write .key file** checked. Mode C makes it optional and starts with the box checked. For password-only access, clear the box under **Parameters and run**.

Select **Mode C · Custom password** and use at least **12 Unicode scalar values**. Preserve capitalization and spaces. Each batch gets a fresh random salt. Two batches encoded with the same password still have different, noninterchangeable `custom.key` files. Deliver the media, then send the exact password through a separate trusted channel.

**Windows builds of v2.0.2 on `main`** grant the current user read and delete permissions on newly created `.key` files. The [25 December 2026 x64 installation check](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/VALIDATION.md#x64-新生成的密钥文件权限) confirmed that direct deletion worked while writing and appending were denied. The [change](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/crates/watermark-core/src/keyfile.rs) leaves existing keys and the published v2.0.1 installer unchanged.

## Pair credentials in Decode

1. Under **Decode → Choose key files**, select or drop one or more `.key` or `.json` key files. Choose files directly. The key area skips duplicate paths and does not search folders recursively.
2. Expand **Current import** in the key area. Use **×** to remove one entry or **Clear all keys** to start over. Typing a Mode C password clears the key list. Adding a key clears the password.
3. Supply independent keys in any order. The app matches the public salt in each header and then authenticates the message. A renamed original key can work. Another batch's `shared.key` cannot substitute for it.

If the app cannot read a key file, check the file named in the error. It loads all keys before processing media. A damaged file or an evidence manifest selected as a JSON key can block the entire batch. Remove that entry and start again. If only certain files fail authentication, check their batch credentials.

Keep credentials in protected storage, indexed by job and batch. Never post them in an issue. If every valid credential is lost, the manifest and public salt cannot restore the note. To change access for future deliveries, encode from the originals with fresh credentials. Previously distributed copies and keys stay usable.

---

**Related guides**  ·  [Encode images](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Image-Encoding)  ·  [Decode and recover](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding)  ·  [Evidence manifests](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence)  ·  [Privacy and storage](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
