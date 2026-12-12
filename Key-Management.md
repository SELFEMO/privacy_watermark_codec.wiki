[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management-zh-CN)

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

## Hand over a password-protected copy

Choose **Mode C**, enter a unique password of at least **12 characters**, and decide whether to export a key. Turn off **Write .key file** if the password should be the only credential. Deliver the media, then send the exact password separately. In **Decode**, enter it with the key selection empty.

## Recover the right pairing

Select multiple independent keys together. The decoder uses the public salt in each watermark to find a matching key rather than relying on alphabetical order. Authentication still has to pass. A renamed key may work, while a different `shared.key` with the same name will fail.

Keep credentials in protected storage, indexed by job and batch. Never post them in an issue. If every valid credential is lost, the manifest and public salt cannot restore the note. To change access for future deliveries, encode from the originals with fresh credentials. Previously distributed copies and keys stay usable.

---

**Related guides**  ·  [Encode images](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Image-Encoding)  ·  [Decode and recover](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding)  ·  [Evidence manifests](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence)  ·  [Privacy and storage](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
