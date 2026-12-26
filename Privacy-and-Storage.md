[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage-zh-CN)  ·  [v2.0.1 release](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 unreleased · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# Privacy and storage

Media processing, password derivation and recovery run locally. Downloads, Homebrew and external links use network services. A synchronized folder or backup can still copy originals, work files and credentials off the device.

## Choose what to share

| Material | Handling |
| --- | --- |
| Original and marked master | Archive unchanged copies for comparison. |
| Delivery PNG or MP4 | Share only the intended file. Anyone with it can see the picture or video. Encryption protects the embedded text. |
| Key file or password | Send separately to authorized readers. A `.key` contains decryption material. A public header may expose the salt. |
| Evidence JSON | Review before sharing. It records paths, timestamps, digests and release metadata. Retain the unchanged manifest for verification. |
| Screenshots and logs | Redact local paths, scan snippets, recovered text and credentials before reporting an issue. |

## Find encoded files

After one successful encode, choose **Open output folder** in the results. [Output placement](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/commands.rs) depends on the key mode. The names below are examples. A suffix may be added to avoid collisions.

| Key mode | Folder opened | Files to protect |
| --- | --- | --- |
| Independent | Your selected directory | Each `<stem>_watermarked/` contains its media, `<stem>.key` and `<stem>_evidence_manifest.json`. |
| Shared | `watermarked_batch_<timestamp>/` | The media share `shared.key` and `batch_evidence_manifest.json`. |
| Custom password | `custom_batch_<timestamp>/` | The batch manifest accompanies the media. `custom.key` is saved only with **Write .key file** enabled. Otherwise keep the original password. |

**Avoid sending the entire output folder.** Copy just the delivery file into a separate location. Batch manifest errors can leave completed media and a key on disk. Check the results and preserve those files. See [Evidence manifests](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence).

## Find runtime data

The [storage code](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/storage.rs) first tries `PrivacyWatermarkCodecData/` beside the executable. If it cannot write there, it uses `privacy-watermark-codec/PrivacyWatermarkCodecData/` under the user data base below. This is common for system-wide Linux installs. The output directory you selected is independent of this location.

| Platform | User data base |
| --- | --- |
| Windows | `%LOCALAPPDATA%`, otherwise `%USERPROFILE%\AppData\Local` |
| macOS | `~/Library/Application Support` |
| Linux | Nonempty `$XDG_DATA_HOME`, otherwise `~/.local/share` |

- `webview-data/` is the configured WebView data directory. The interface stores language and zoom preferences locally.
- `work/` holds temporary video workspaces that may contain extracted frames.
- `ffmpeg-cache/<platform>/` holds tools restored from Linux AppImage `.pwcbin` resources. Opening Diagnostics can create this cache. The [runtime](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/ffmpeg.rs) reuses copies matching the manifest SHA-256, restores missing or changed copies and checks the tools before video processing.

### Why does AppImage show a cache path?

On a read-only AppImage mount, an x64 build normally runs the restored tools from `~/.local/share/privacy-watermark-codec/PrivacyWatermarkCodecData/ffmpeg-cache/linux_x64/`. If you set `XDG_DATA_HOME`, that directory replaces `~/.local/share`. ARM64 uses `linux_arm64`. An extracted, writable copy may store its data beside the executable.

The GTK and packaging caches under `target/.tauri/` belong to the build machine. Clearing them does not clear the installed app’s FFmpeg cache. [The corresponding source archive](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg#get-the-matching-source) is a separate download. AppImage restores the two tools from its own contents without fetching the archive.

## After cancellation, interruption or removal

Wait for the task to stop. Completed files remain on disk. The app normally attempts to remove temporary workspaces and staged items. An abrupt exit can leave video frames under `work/` or media and key material in `.pwc-tmp` directories under the output location.

On macOS the red button and Command-W hide the window while tasks keep running. Use the app menu or Command-Q to quit. During a task, **Cancel Task and Quit** waits for cleanup. The Dock’s Quit action bypasses this confirmation. Save any results you need before quitting.

Quit before inspecting leftovers. Preserve originals, completed files, keys and manifests before removing temporary data. The [NSIS uninstaller](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/windows/installer-hooks.nsh) deletes `PrivacyWatermarkCodecData/` under the installation directory. Check user storage and the selected output folder separately.

---

**Related guides**  ·  [Keys and passwords](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management)  ·  [Evidence manifests](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence)  ·  [Troubleshooting](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
