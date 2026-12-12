[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development-zh-CN)

# Development and releases

Start in the [application repository](https://github.com/SELFEMO/privacy_watermark_codec). The desktop app, the [Wiki](https://github.com/SELFEMO/privacy_watermark_codec/wiki) and the [Homebrew tap](https://github.com/SELFEMO/homebrew-tap) have separate Git histories. Only the application checkout is needed for a local build.

## Follow a request

```mermaid
flowchart TD
  A["Vue + TypeScript interface"] -->|Task ID, paths and options| B["Tauri commands"]
  B --> C["Rust media orchestration"]
  C -->|Images and video frames| D["watermark-core"]
  C -->|Probe, extract, mux and read back| E["FFprobe and FFmpeg"]
  C --> F["Media, keys and evidence files"]
  C -->|Progress and per-file results| A
  A -->|Cancel by task ID| B
```

| Question | Start with |
| --- | --- |
| How does an action become a request? | `src/App.vue`, `src/types.ts` and `src-tauri/src/models.rs` for UI and request fields |
| Where does a file go? | `commands.rs` for jobs and output, `storage.rs` for work directories, `evidence.rs` for the record |
| Where does video differ? | `video.rs` for timestamps, frame processing and alignment, `ffmpeg.rs` for tool selection and hashes |
| What determines recovery? | `crates/watermark-core/src/` for the Rust implementation independent of Tauri |

## Set up a checkout

Install Git LFS, Node.js with npm, Rust with Cargo and the [Tauri native prerequisites](https://v2.tauri.app/start/prerequisites/) for the build host. Run from a development directory.

```sh
git lfs install
git clone https://github.com/SELFEMO/privacy_watermark_codec.git
cd privacy_watermark_codec
git lfs pull
npm ci
npm run desktop:dev
```

The desktop command starts Vite and the native shell. `npm run dev` alone serves the web interface. Check the development URL printed by the launcher if port 1420 is occupied.

Video requires executables for the target under `src-tauri/vendor/ffmpeg/`, for example `macos_arm64/ffmpeg` and `macos_arm64/ffprobe`. A Git LFS pointer is not an executable. After intentionally replacing tools from a trusted source, run `npm run ffmpeg:manifest`. The release entry performs strict target checks. Do not regenerate digests to accept an unexplained binary change.

## Build for distribution

Run one matching command at the project root. Save previous packages elsewhere first. A normal release build clears `release/` while retaining compilation caches.

| Command | Intended result |
| --- | --- |
| `npm run desktop:build` | Builds NSIS on Windows, APP and DMG on macOS, or AppImage on Linux |
| `npm run desktop:build:windows` | NSIS installer |
| `npm run desktop:build:linux` | DEB, RPM and AppImage targets. Check which packages actually completed. |
| `npm run tauri:build:macos` | Application bundle only |
| `npm run desktop:build:macos:all` | ARM64 followed by Intel, retaining both APP/DMG pairs |

Use a Mac with Finder for the bilingual DMG layout. The dual build requires the `aarch64-apple-darwin` and `x86_64-apple-darwin` Rust targets and matching media tools. For 1.0.1 the local Apple silicon build and mounted installer layout were checked. This does not confirm Intel, Windows or Linux builds for this version.

## Publish a stable macOS release

1. Keep the app, core, npm and Tauri versions aligned. For version `1.0.1` the stable tag is `release-v1.0.1`. The Windows tag workflow uploads a workflow artifact, separate from the macOS release attachments.
2. Before publishing, set `HOMEBREW_TAP_TOKEN` in the application repository's Actions secrets. Limit write access to the tap's contents and allow the workflow to update its default branch. Keep the value out of documentation.
3. Inspect both disk images. Attach `privacy-watermark-codec-macos-arm64.dmg` and `privacy-watermark-codec-macos-x64.dmg` under their original names to a draft release. Publish after both uploads finish.
4. The Homebrew workflow skips prereleases. It checks the stable tag and both asset digests, then updates `Casks/privacy-watermark-codec.rb`. Check the Actions result and the tap entry before announcing availability.

Consult the [build reference](https://github.com/SELFEMO/privacy_watermark_codec/blob/main/README.md) for platform-specific commands and the [validation record](https://github.com/SELFEMO/privacy_watermark_codec/blob/main/VALIDATION.md) for the scope of past checks.

---

**Related guides**  ·  [Installation and removal](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation)  ·  [How watermarking works](https://github.com/SELFEMO/privacy_watermark_codec/wiki/How-It-Works)  ·  [Recovery limits](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness)  ·  [Troubleshooting](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
