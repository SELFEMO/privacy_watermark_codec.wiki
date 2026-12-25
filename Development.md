[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development-zh-CN)  ·  v2.0.1

# Development and releases

This guide uses the [v2.0.1 source at `86901e6`](https://github.com/SELFEMO/privacy_watermark_codec/tree/86901e685fb94a092e15d22718841ca5fa717fdc) on `main`. The desktop app, the [Wiki](https://github.com/SELFEMO/privacy_watermark_codec/wiki) and the [Homebrew tap](https://github.com/SELFEMO/homebrew-tap) have separate Git histories. Only the application checkout is needed for a local build.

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
| How does an action become a request? | [App.vue](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/src/App.vue) handles imports, [useMediaTasks.ts](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/src/useMediaTasks.ts) manages jobs and [ipc.ts](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/src/ipc.ts) calls Tauri. |
| Where do files go? | [commands.rs](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/src-tauri/src/commands.rs) stages outputs, [storage.rs](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/src-tauri/src/storage.rs) manages work directories and [evidence.rs](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/src-tauri/src/evidence.rs) records results. |
| Where does video differ? | [video.rs](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/src-tauri/src/video.rs) handles frames and alignment. [ffmpeg.rs](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/src-tauri/src/ffmpeg.rs) selects and verifies the tools. |
| How does recovery work? | Start at [watermark-core](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/crates/watermark-core/src/lib.rs), independent of Tauri. |

## Run this revision

Install Git with Git LFS, Rust with Cargo, Node.js with npm and the [Tauri native prerequisites](https://v2.tauri.app/start/prerequisites/). The locked Vite version requires Node.js `^20.19.0 || >=22.12.0`. Use Command Prompt (`cmd.exe`) on Windows. The detached checkout pins the revision documented here. Omit that line to follow the branch tip.

```sh
git lfs install
git clone --branch main https://github.com/SELFEMO/privacy_watermark_codec.git
cd privacy_watermark_codec
git switch --detach 86901e685fb94a092e15d22718841ca5fa717fdc
git lfs pull
npm ci
npm run desktop:dev
```

[package.json](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/package.json) allows the install script for `esbuild@0.28.1` and denies it for `fsevents` via `allowScripts`. If npm prompts about scripts, check the package and version against that list before granting permission.

`desktop:dev` checks Cargo and project files, generates the FFmpeg manifest and launches Vite with Tauri. Use the printed URL if `127.0.0.1:1420` is busy. `npm run dev` alone serves the frontend. On Linux, normal exit removes temporary desktop entries and icons. Use `npm run linux:desktop:cleanup` if an interrupted session leaves them behind.

## Prepare FFmpeg

Prepare `ffmpeg` and `ffprobe` for **each target** in `src-tauri/vendor/ffmpeg/<platform>/`. Use `windows_x64`, `windows_arm64`, `macos_x64`, `macos_arm64`, `linux_x64` or `linux_arm64`. Windows tools end in `.exe`. Check execute permissions on macOS and Linux. Video processing uses those two tools. Keep `ffplay` alongside them when the manifest lists it so **Diagnostics** can check all three.

The [manifest generator](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/scripts/generate-ffmpeg-manifest.mjs) can copy missing host tools from `PATH` when both are available. Cross-builds need target binaries. Release builds reject Git LFS pointers, incorrect executable formats and wrong architectures. After deliberately replacing trusted binaries, run `npm run ffmpeg:manifest`. Investigate unexpected changes before regenerating hashes.

Quit the development app before launching an installed copy so the single-instance guard does not reopen the development window. Open **Diagnostics → Refresh** and compare the platform, actual paths and expected and actual SHA-256 values. The overall status covers `ffmpeg` and `ffprobe`. Check `ffplay` separately when bundled. [Runtime lookup](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/src-tauri/src/ffmpeg.rs) uses the build mode and target CPU. A packaged app does not search the checkout, working directory or system `PATH` for missing tools.

| Environment | Expected resource location |
| --- | --- |
| Tauri development | `src-tauri/vendor/ffmpeg/<platform>/` in the checkout |
| Windows installer | `vendor/ffmpeg/<platform>/` under the installed app directory |
| macOS app | `Privacy Watermark Codec.app/Contents/Resources/vendor/ffmpeg/<platform>/` |
| Linux DEB or RPM | `/usr/lib/Privacy Watermark Codec/vendor/ffmpeg/<platform>/` |
| Linux Homebrew Cask | `usr/lib/Privacy Watermark Codec/vendor/ffmpeg/<platform>/` relative to the Cask staging directory |
| Linux AppImage | Tools restored from `.pwcbin` into `PrivacyWatermarkCodecData/ffmpeg-cache/<platform>/` under the [writable data directory](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage) |

The [Linux Cask extraction steps](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/.github/homebrew/privacy-watermark-codec.rb.in#L27-L36) preserve the DEB layout. The executable stays at `usr/bin/privacy-watermark-codec`. Under `usr/lib/Privacy Watermark Codec/vendor/ffmpeg/`, the app reads `manifest.json` and uses the tools in `linux_x64/` or `linux_arm64/` for its target CPU.

An Intel Mac app under Rosetta uses `macos_x64` even on Apple silicon.

## Build for distribution

Save existing installers elsewhere. The [release script](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/scripts/build-release.mjs) normally clears `release/` and retains compilation caches. Run commands at the project root on the matching OS. `npm run desktop:build` produces the first entry in your platform’s table for the host CPU. Dual builds keep the first set while building the second.

### Windows

On x64, select Desktop development with C++ in Visual Studio Build Tools, MSVC x64/x86 tools and a Windows SDK. Use Rust `x86_64-pc-windows-msvc` and WebView2. For ARM64 cross-builds add MSVC ARM64/ARM64EC tools and run `rustup target add aarch64-pc-windows-msvc`. MSI builds also need the Windows VBScript feature.

| Command in `cmd.exe` | Output |
| --- | --- |
| `npm run desktop:build:windows` | NSIS for the host architecture |
| `npm run desktop:build:windows:all` | x64 then ARM64, NSIS only |
| `npm run tauri:build:windows:all` | NSIS + MSI for one host architecture |
| `npm run tauri:build:windows:msi:x64` | x64 MSI only. Use `:arm64` instead for ARM64 |

Each target has its own build directory, `target/.tauri/ffmpeg/windows_x64/` or `target/.tauri/ffmpeg/windows_arm64/`.

- `manifest.json` describes one target. For an ARM64 cross-build on x64, the generator reads the version, build flags and license from the ARM64 binary without launching it on the build host.
- `resources.json` maps the target tools and manifest into the installer. The [release script](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/scripts/build-release.mjs) passes this file to Tauri with `--config`. Both NSIS and MSI install the selected manifest as `vendor/ffmpeg/manifest.json`.

Windows release builds preserve local edits to `src-tauri/vendor/ffmpeg/manifest.json`. Both `npm run desktop:dev` and `npm run ffmpeg:manifest` refresh that source manifest for the host.

### macOS

For both targets run `rustup target add aarch64-apple-darwin x86_64-apple-darwin`. DMG creation needs a Finder desktop, `SetFile` and `diskutil image` with `create from` and `attach` support.

| Command | Output |
| --- | --- |
| `npm run desktop:build:macos` | APP + DMG for the host architecture |
| `npm run tauri:build:macos` | Host APP only |
| `npm run desktop:build:macos:all` | ARM64 then x64, one APP + DMG pair per CPU |

The script copies the target’s tools to a temporary directory, preserves valid upstream signatures and signs unsigned copies before generating the manifest there. It signs the app ad hoc, verifies it, creates a writable image, uses Finder to lay out the bilingual installer and compresses it. It mounts the result read-only to recheck signatures, CPU and runtime hashes.

After ejecting the image, it [copies the verified DMG](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/scripts/build-release.mjs#L630-L637) to the build output. The temporary directory and build output can be on different volumes. Inspect both layouts in Finder before publishing.

### Linux

The Linux build guide covers dependencies, package inspection and runtime checks in [English](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/LINUX_BUILD.md) and [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/LINUX_BUILD.zh-CN.md). Linux builds refresh `src-tauri/vendor/ffmpeg/manifest.json`, temporarily select the target’s tools in `tauri.conf.json` and restore the configuration after packaging.

| Command | Output |
| --- | --- |
| `npm run desktop:build:linux` | Host DEB + RPM |
| `npm run desktop:build:linux:x64` or `npm run desktop:build:linux:arm64` | DEB + RPM for the selected CPU |
| `npm run desktop:build:linux:all` | x64 then ARM64, four DEB/RPM packages |
| `npm run tauri:build:linux` | Host DEB + RPM, then optional AppImage |
| `npm run tauri:build:linux:x64:all` or `npm run tauri:build:linux:arm64:all` | DEB, RPM and optional AppImage on a matching host |
| `npm run tauri:build:linux:appimage -- --keep-release` | Host AppImage. Keeps other packages and replaces any file of the same name |

**DEB and RPM** are the default installers and skip AppImage tools. For ARM64 cross-builds on Ubuntu 26.04 x64, run `rustup target add aarch64-unknown-linux-gnu` then `bash scripts/prepare-linux-arm64.sh`. Keep the compiler and sysroot under `temp/linux-arm64/`.

**AppImage** packaging runs target programs, so use a matching Linux host. When building all formats, an AppImage failure leaves completed installers available. A standalone AppImage build reports the failure directly. The script temporarily encodes the tools as `.pwcbin` to protect them from linuxdeploy and restores the originals after packaging.

- On Ubuntu install `patchelf binutils file dpkg-dev patch ninja-build gstreamer1.0-tools gstreamer1.0-plugins-base`. [Tauri configuration](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/src-tauri/tauri.conf.json) enables `bundleMediaFramework`. If `appsink` is missing, run `gst-inspect-1.0 appsink` on the host and check for `usr/lib/gstreamer-1.0/libgstapp.so` in the image.
- Only native AppImage builds with host `libgtk-3-0t64` exactly `3.24.52-0ubuntu1` use the [GTK keyboard accessibility fix](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/scripts/prepare-appimage-gtk.sh). The script builds a private library for the image and leaves host GTK and accessibility settings unchanged.
- `npm run tauri:build:linux:appimage:prefetch` downloads packaging helpers. The first GTK build still needs network access. Later builds reuse `target/.tauri/gtk-3.24.52-e6372d29/<arch>/libgtk-3.so.0` (`x64` or `arm64`). `npm run clean` and `npm run clean:rust` clear this cache. `npm run clean:release` preserves it.

### Clean builds

Preview with `npm run desktop:build:clean -- --dry-run`. Without `--dry-run` the workflow cleans build caches and `release/`, runs `npm install --registry=https://registry.npmmirror.com` and builds. `npm run desktop:dev:clean` follows the same steps for development startup.

## Publish a stable release and update the Cask

1. Align npm, the Rust app, `watermark-core` and Tauri versions. For version `2.0.1`, the stable release tag would be `release-v2.0.1`. The [Windows workflow](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/.github/workflows/release.yml) relies on `npm run tauri:build` to generate the target manifest, skipping the separate `ffmpeg:manifest` step. It uploads an x64 Actions artifact. Attach installers to Releases separately.
2. Set `HOMEBREW_TAP_TOKEN` in the app repository’s Actions secrets. Restrict Contents read/write access to the tap and allow pushes to its `main` branch.
3. Upload these four files under their original names to a draft. Wait for GitHub to report a SHA-256 digest for each before publishing.

```text
privacy-watermark-codec-macos-arm64.dmg
privacy-watermark-codec-macos-x64.dmg
privacy-watermark-codec-linux-arm64.deb
privacy-watermark-codec-linux-x64.deb
```

4. The [Homebrew workflow](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/.github/workflows/homebrew.yml) uses the [Cask template on the default branch](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/.github/workflows/homebrew.yml#L26-L30). It skips prereleases, checks the tagged Tauri version and four digests, then updates only `Casks/privacy-watermark-codec.rb`. Missing assets leave the previous Cask in place. After uploading missing files, run **Actions → Update Homebrew Cask → Run workflow** on the default branch with the published `release_tag`. Downgrades and changes to pinned digests are rejected. Publish corrected packages under a new patch version.

## Platform verification records

The packaging checks for [`86901e6`](https://github.com/SELFEMO/privacy_watermark_codec/commit/86901e685fb94a092e15d22718841ca5fa717fdc) covered two changes. See the [platform records](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/README.md#current-validation-status) and [earlier media tests](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/VALIDATION.md) for the versions and environments tested separately.

- **macOS DMGs** — Both ARM64 and x64 builds completed with the temporary directory on a separate APFS volume. Both compressed images passed the mounted app checks.
- **Linux Homebrew** — The template’s extraction steps ran on macOS with sample x64 and ARM64 DEB layouts. The paths and SHA-256 digests of `ffmpeg`, `ffprobe` and `ffplay` matched for both architectures.

| Platform | What was checked | Coverage limits |
| --- | --- | --- |
| macOS v2.0.1 [`007b347d`](https://github.com/SELFEMO/privacy_watermark_codec/commit/007b347d5ecfb6fe561319fd613074aafdbf44aa) | Both DMGs were mounted on Apple silicon. The copied apps launched natively for ARM64 and through Rosetta for x64. Diagnostics showed all three tools under each app’s `Contents/Resources` with matching hashes. | No native Intel Mac check |
| Windows v2.0.1 | Windows 11 x64 produced x64 and ARM64 NSIS installers. Static checks confirmed the CPU of each app and all three tools. The x64 development build displayed the main window. | The x64 installer was not run. ARM64 installation and launch on hardware remain unverified. |
| Linux x64 Homebrew Cask v2.0.1 | On 2026-12-25, Homebrew 7.0.22 installed the release on Ubuntu 26.04.1. The desktop entry launched the app, GTK loaded its icon, and all three tools ran from the Cask directory. [Diagnostics matched the file hashes](https://github.com/SELFEMO/privacy_watermark_codec/blob/main/VALIDATION.md#linux-x64-homebrew-cask-201). | ARM64 hardware, upgrades, Cask removal and media processing were outside this check. |
| Linux x64 AppImage v2.0.1 | Built and launched on Ubuntu 26.04 x64. Checks covered FFmpeg hashes, GStreamer `appsink` and the GTK keyboard accessibility fix. | Applies to this host and format |
| Linux DEB and RPM | Earlier records cover x64 DEB installation and launch, an x64 RPM launch after local conversion and installation, and ARM64 cross-builds on Ubuntu 26.04 x64. | Native RPM distribution and ARM64 hardware checks remain open. These records do not establish v2.0.1 runtime results. |

---

**Related guides**  ·  [Installation and removal](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation)  ·  [How watermarking works](https://github.com/SELFEMO/privacy_watermark_codec/wiki/How-It-Works)  ·  [Recovery limits](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness)  ·  [Troubleshooting](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
