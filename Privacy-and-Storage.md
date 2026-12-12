[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage-zh-CN)

# Privacy and storage

Media processing, password derivation and watermark recovery run on the local computer. Downloads, Homebrew and links to external sites use separate network services. A local workflow can still leave files in synced folders, backups and temporary storage.

## Plan the handoff

| Material | Who needs it? | What to protect |
| --- | --- | --- |
| Original and marked master | Archive owner | Keep unchanged copies so that future comparisons have a reference. |
| Delivery PNG or MP4 | Viewer | Anyone can view the visible image or video. Encryption protects the embedded message. |
| Key or password | Authorized reader | Keep it separate from the media. A public header and salt can be observed without this secret. |
| Evidence JSON | Reviewer | Paths, filenames, timestamps and digests may identify people or projects. |

Mode A writes the media and its key side by side. **Do not send that entire directory** when someone asks for a proof. Move a copy of the PNG alone into a delivery folder. Check your destination's sync settings before processing sensitive work.

## Find runtime data

The app first tries `PrivacyWatermarkCodecData` beside its executable. If that directory is not writable, it uses `privacy-watermark-codec/PrivacyWatermarkCodecData` under the platform's user data base.

| Platform | User data base |
| --- | --- |
| Windows | `%LOCALAPPDATA%`, otherwise `%USERPROFILE%\AppData\Local` |
| macOS | `~/Library/Application Support` |
| Linux | `$XDG_DATA_HOME` if set, otherwise `~/.local/share` |

`webview-data/` stores WebView state. `work/` holds temporary processing directories that can contain decoded frames. Some packages materialize FFmpeg tools under the runtime root. The **output folder** you choose in Encode is separate from this runtime policy.

## After cancellation or interruption

Wait for the task to stop and inspect completed entries. During normal cleanup the app attempts to remove its temporary work directory. An interrupted process can leave files behind. Quit the app before reviewing remnants. Check the exact directory and preserve all original files, completed outputs, credentials and manifests before removing any temporary data.

---

**Related guides**  ·  [Keys and passwords](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management)  ·  [Evidence manifests](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence)  ·  [Troubleshooting](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
