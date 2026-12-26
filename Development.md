[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development-zh-CN)  ·  [v2.0.1 release](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 unreleased · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# Development and releases

This guide follows [`main` at `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb), the unreleased v2.0.2 source. The [published v2.0.1 installers](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1) came from [`86901e6`](https://github.com/SELFEMO/privacy_watermark_codec/tree/86901e685fb94a092e15d22718841ca5fa717fdc) and use earlier media tools. The app, [Wiki](https://github.com/SELFEMO/privacy_watermark_codec/wiki) and [Homebrew tap](https://github.com/SELFEMO/homebrew-tap) have separate Git histories.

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
| How does an action become a request? | [App.vue](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src/App.vue) handles imports, [useMediaTasks.ts](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src/useMediaTasks.ts) manages jobs and [ipc.ts](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src/ipc.ts) calls Tauri. |
| Where do files go? | [commands.rs](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/commands.rs) stages outputs, [storage.rs](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/storage.rs) manages work directories and [evidence.rs](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/evidence.rs) records results. |
| Where does video differ? | [video.rs](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/video.rs) handles frames and alignment. [ffmpeg.rs](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/ffmpeg.rs) selects and verifies the tools. |
| How does recovery work? | Start at [watermark-core](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/crates/watermark-core/src/lib.rs), independent of Tauri. |

## Run this revision

Install Git, Git LFS, Rust with Cargo, Node.js with npm and the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/) for the host. Use Node.js 22.12+ or 24, and Command Prompt (`cmd.exe`) on Windows. On Linux, [install the native dependencies](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/LINUX_BUILD.md#prepare-the-host) first. Omit the detached checkout if you want the tip of `main`.

```sh
git lfs install
git clone --branch main https://github.com/SELFEMO/privacy_watermark_codec.git
cd privacy_watermark_codec
git switch --detach 90b1a31db054966673ab39d1e95436ad8d13b2fb
git lfs pull
npm ci
npm run desktop:dev
```

[package.json](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/package.json) allows the install script for `esbuild@0.28.1` and denies it for `fsevents` via `allowScripts`. If npm prompts about scripts, check the package and version against that list before granting permission.

`desktop:dev` checks Cargo and project files, generates the FFmpeg manifest and launches Vite with Tauri. Use the printed URL if `127.0.0.1:1420` is busy. `npm run dev` alone serves the frontend. On Linux, normal exit removes temporary desktop entries and icons. Use `npm run linux:desktop:cleanup` if an interrupted session leaves them behind.

## Prepare FFmpeg

**Building the app from this revision does not require recompiling FFmpeg.** Git LFS supplies the twelve native executables and the [shared source archive](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg#get-the-matching-source). For a checkout that already has the ordinary Git files, this narrower download covers all six targets.

```sh
git lfs pull --include="src-tauri/vendor/ffmpeg/self-built/**,src-tauri/vendor/ffmpeg/source/ffmpeg-corresponding-source-8.1.4.tar.xz" --exclude=""
```

- **Development** reads `src-tauri/vendor/ffmpeg/self-built/<platform>/`. If that directory is absent, it can use the original tools in `src-tauri/vendor/ffmpeg/<platform>/`. A directory containing only LFS pointers needs an LFS pull. `npm run ffmpeg:manifest` refreshes the development manifest for the host.
- **Packaging** selects the target’s registered `ffmpeg` and `ffprobe` without consulting the system PATH. The installer excludes `ffplay` and the source archive. The [generator](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/generate-ffmpeg-manifest.mjs) checks the target binary format, CPU, configuration and SHA-256 against the distribution record and checks the license files. [Source verification](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/ffmpeg/sources.mjs) requires the local archive, lock, recipes and recorded materials.
- **Running an installed app** needs neither Git LFS nor the source archive. See [Diagnostics, paths and licenses](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg). Quit other copies before checking to avoid reopening a different build.

To check one target without packaging the desktop app, run `npm run ffmpeg:manifest:strict -- --target-platform windows_arm64 --bundle-manifest-dir target/.tauri/ffmpeg/windows_arm64`. Replace both occurrences of the target key together. The packaging commands run the strict checks automatically and leave `src-tauri/vendor/ffmpeg/manifest.json` unchanged.

## Build for distribution

Run the command for your build host in the project root. [Available scripts](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/package.json) include one dual-architecture command per OS. There is no `desktop:build:all` command. `npm run desktop:build` defaults to the host CPU. Save earlier installers before you build because the [packaging script](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/build-release.mjs) normally clears `release/`. Each dual build keeps the first target while building the second.

| Build host | Command | Files in `release/` |
| --- | --- | --- |
| Windows x64 | `npm run desktop:build:windows:all` | x64 and ARM64 NSIS · 2 EXEs |
| macOS | `npm run desktop:build:macos:all` | ARM64 and Intel · 2 APPs and 2 DMGs |
| Linux x64 | `npm run desktop:build:linux:all` | x64 and ARM64 · 2 DEBs and 2 RPMs |

### Windows

On x64, select Desktop development with C++ in Visual Studio Build Tools, MSVC x64/x86 tools and a Windows SDK. Use Rust `x86_64-pc-windows-msvc` and WebView2. For ARM64 cross-builds add MSVC ARM64/ARM64EC tools and run `rustup target add aarch64-pc-windows-msvc`. MSI builds also need the Windows VBScript feature.

| Command in `cmd.exe` | Output |
| --- | --- |
| `npm run desktop:build:windows` | NSIS for the host architecture |
| `npm run tauri:build:windows:all` | NSIS + MSI for one host architecture |
| `npm run tauri:build:windows:msi:x64` | x64 MSI only. Use `:arm64` instead for ARM64 |

Each target has its own build directory, `target/.tauri/ffmpeg/windows_x64/` or `target/.tauri/ffmpeg/windows_arm64/`.

- `manifest.json` records the target pair. Cross-builds check its architecture and embedded build flags without running the target tools.
- `resources.json` maps the target tools and manifest into the installer. The [release script](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/build-release.mjs) passes this file to Tauri with `--config`. Both NSIS and MSI install the selected manifest as `vendor/ffmpeg/manifest.json`. Both also install the application’s Apache-2.0 `LICENSE` in the installation root.

For MSI and NSIS together, run `npm run tauri:build:windows:all:x64` or `npm run tauri:build:windows:all:arm64`. Each command handles one CPU.

### macOS

For both targets run `rustup target add aarch64-apple-darwin x86_64-apple-darwin`. DMG creation needs a Finder desktop, `SetFile` and `diskutil image` with `create from` and `attach` support.

| Command | Output |
| --- | --- |
| `npm run desktop:build:macos` | APP + DMG for the host architecture |
| `npm run tauri:build:macos` | Host APP only |

The script stages a copy of the target pair, signs any unsigned tools and calculates the runtime digests. It checks signatures and CPU support in the app, including the bundled Mach-O components. The app includes the project license at `Contents/Resources/LICENSE`. For a background build that leaves Finder closed, use `npm run tauri:build:macos:arm64` followed by `npm run tauri:build:macos:x64 -- --keep-release`. These commands produce APPs only.

For DMGs, the script stages the background, volume icon and Applications link before sizing the image. It briefly opens Finder to save the layout, applies the volume icon, compresses the image and mounts it read-only for verification. The verified DMG can be copied to a different volume.

### Linux

See the [English](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/LINUX_BUILD.md) or [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/LINUX_BUILD.zh-CN.md) Linux build guide for host packages, cross-compilation and [package inspection](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/LINUX_BUILD.md#package-inspection). Linux uses `target/.tauri/ffmpeg/<platform>/manifest.json` and `resources.json` to select the target resources. It passes the configuration to Tauri without editing `tauri.conf.json`.

| Command | Output |
| --- | --- |
| `npm run desktop:build:linux` | Host DEB + RPM |
| `npm run desktop:build:linux:x64` or `npm run desktop:build:linux:arm64` | DEB + RPM for the selected CPU |
| `npm run tauri:build:linux` | Host DEB + RPM, then optional AppImage |
| `npm run tauri:build:linux:x64:all` or `npm run tauri:build:linux:arm64:all` | DEB, RPM and optional AppImage on a matching host |
| `npm run tauri:build:linux:appimage -- --keep-release` | Host AppImage. Keeps other packages and replaces any file of the same name |

**DEB and RPM** are the default installers and skip AppImage tools. For ARM64 cross-builds on Ubuntu 26.04 x64, run `rustup target add aarch64-unknown-linux-gnu` then `bash scripts/prepare-linux-arm64.sh`. Keep the compiler and sysroot under `temp/linux-arm64/`.

**AppImage** must be built on a host matching the target CPU. Append it with `--keep-release`. A multi-format build keeps completed DEB/RPM packages if this optional stage fails. The standalone command reports the failure. The script generates `.pwcbin` copies in the build directory so linuxdeploy leaves the original FFmpeg executables intact.

- On Ubuntu install `patchelf binutils file dpkg-dev gpgv patch ninja-build gstreamer1.0-tools gstreamer1.0-plugins-base`. [Tauri configuration](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/tauri.conf.json) enables `bundleMediaFramework`. If `appsink` is missing, run `gst-inspect-1.0 appsink` on the host and check for `usr/lib/gstreamer-1.0/libgstapp.so` in the image.
- Only native AppImage builds with host `libgtk-3-0t64` exactly `3.24.52-0ubuntu1` use the [GTK keyboard accessibility fix](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/prepare-appimage-gtk.sh). The script builds a private library for the image and leaves host GTK and accessibility settings unchanged. The [uploader key](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/gtk-3.24.52-0ubuntu1.asc) verifies the GTK `.dsc` before extraction. The [linuxdeploy patch](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/linuxdeploy.patch) locates GIO modules for the build architecture.
- `npm run tauri:build:linux:appimage:prefetch` downloads packaging helpers. The first GTK build still needs network access. Later builds reuse `target/.tauri/gtk-3.24.52-e6372d29/<arch>/libgtk-3.so.0` (`x64` or `arm64`). `npm run clean` and `npm run clean:rust` clear this cache. `npm run clean:release` preserves it.

### Clean builds

Preview with `npm run desktop:build:clean -- --dry-run`. Without `--dry-run` the workflow cleans build caches and `release/`, runs `npm install --registry=https://registry.npmmirror.com` and builds. `npm run desktop:dev:clean` follows the same steps for development startup.

## Rebuild the media tools

Only maintainers replacing the bundled tools need this step. The [recipe](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/ffmpeg/README.md) runs in Bash on Apple silicon. Prepare Xcode command line tools, the macOS SDK, Node.js, Python 3, pkg-config, NASM, Meson, Ninja and tar with XZ support. Use a separate checkout for this work. The registration command replaces a target’s saved pair and build record.

```bash
npm run ffmpeg:fetch
bash scripts/ffmpeg/cross.sh fetch
for platform in macos_arm64 macos_x64 windows_x64 windows_arm64 linux_x64 linux_arm64
do
  bash scripts/ffmpeg/build.sh "$platform" || exit 1
  npm run ffmpeg:install -- "$platform" || exit 1
done
npm run ffmpeg:archive
```

The [source lock](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/ffmpeg/sources.lock.json) covers FFmpeg 8.1.4, x264, dav1d 1.5.5, zlib 1.4 and runtime sources. The [cross toolchains](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/ffmpeg/cross.sh) use LLVM-MinGW for Windows and Zig with musl for Linux. Apple Clang builds the Mac targets. The build disables networking, external library autodetection and `ffplay`.

To rebuild from the [corresponding source archive](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg#get-the-matching-source), extract it, retain `temp/ffmpeg/sources/` and `temp/ffmpeg/runtime-sources/` and run the build command for your target. The included inputs replace the source fetch. Prepare the toolchains separately. Outputs go to `temp/ffmpeg/out/<platform>/`. Use `ffmpeg:install` and `ffmpeg:archive` only in the application repository.

The manual [Build bundled FFmpeg workflow](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/.github/workflows/ffmpeg.yml) builds the six tool pairs, prepares an archive and defines native media checks. Desktop installers have separate build commands.

## Publish a stable release and update the Cask

1. The npm package, Rust app, `watermark-core` and Tauri now declare 2.0.2. [v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1) remains the current release. When preparing v2.0.2 for publication, use `release-v2.0.2` for the approved revision. The [Windows tag workflow](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/.github/workflows/release.yml) uploads an x64 Actions artifact. Attach the release installers separately.
2. Create a stable release draft for that tag. Attach the installers and the separate `ffmpeg-corresponding-source-8.1.4.tar.xz` archive specified in [bundle.json](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/vendor/ffmpeg/source/bundle.json). Include the archive’s full file name in the release notes.
3. Once the tag and draft exist, sign in to GitHub CLI and run `npm run ffmpeg:check-release -- release-v2.0.2`. The [check](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/ffmpeg/check-release.mjs) compares the local archive and tagged metadata with the uploaded file’s name, state and SHA-256. Verify the installers separately. The draft stays unpublished.
4. For Homebrew, configure `HOMEBREW_TAP_TOKEN` in the application repository with Contents read/write permission on the tap and permission to push to its `main` branch. Upload all four files below under their original names. Wait for GitHub to provide each digest before publishing.

```text
privacy-watermark-codec-macos-arm64.dmg
privacy-watermark-codec-macos-x64.dmg
privacy-watermark-codec-linux-arm64.deb
privacy-watermark-codec-linux-x64.deb
```

5. After publication, the [Homebrew workflow](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/.github/workflows/homebrew.yml) uses the [Cask template on the default branch](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/.github/workflows/homebrew.yml#L26-L30). It skips prereleases, checks the tagged Tauri version and four digests, then updates only `Casks/privacy-watermark-codec.rb`. Missing assets leave the previous Cask in place. After uploading missing files, run **Actions → Update Homebrew Cask → Run workflow** on the default branch with the published `release_tag`. Downgrades and changes to pinned digests are rejected. Publish corrected packages under a new patch version.

## Platform verification records

### v2.0.2 on main · unreleased

The [v2.0.2 validation record](https://github.com/SELFEMO/privacy_watermark_codec/blob/main/VALIDATION.md#v202-验证记录) covers the code in [`90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/commit/90b1a31db054966673ab39d1e95436ad8d13b2fb). The FFmpeg resource checks cover all six OS and CPU combinations. The following results describe the hardware and packages actually checked.

| Target | Evidence for v2.0.2 |
| --- | --- |
| Windows x64 | The maintainer confirmed testing on an x64 computer. |
| Linux x64 | The maintainer confirmed testing on an x64 computer. Results were not split by package format. |
| Windows and Linux ARM64 | Media resources checked. No ARM64 device results recorded for this version. |
| macOS ARM64 | APP and DMG checked on Apple silicon. With an empty PATH, the bundled `ffmpeg` encoded a three-frame H.264 clip and `ffprobe` read it. |
| macOS Intel x64 | APP and DMG checked on Apple silicon, including the x86_64 executables. No native Intel run recorded. |

Both DMGs passed the layout, signature and package checks. Each app contains the matching pair under `Contents/Resources/vendor/ffmpeg/macos_arm64/` or `macos_x64/`. The local DMG digests are in the validation record above.

### Local builds from 25 December 2026 · version 2.0.1

The following [Windows](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/VALIDATION.md#windows-nsis-2026-12-25) and [Linux](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/VALIDATION.md#linux-2026-12-25) checks on 2026-12-25 used local builds with the project’s FFmpeg 8.1.4. Both still reported version 2.0.1. The recorded file hashes apply to those local builds.

| Target | Observed result | Limit |
| --- | --- | --- |
| Windows x64 NSIS | Installed on Windows 11 with WebView2. With empty process PATH and restricted WebView2 networking, encoded and decoded 12 frames, located missing frame 6 and deleted a newly generated key. | The test covered the app after installation. |
| Windows ARM64 NSIS | Cross-built on x64. The app and both tools matched ARM64 and the tool digests matched the manifest. | No native ARM64 run. |
| Linux x64 DEB and RPM | On Ubuntu 26.04.1, the DEB and a converted RPM completed offline video processing and located missing frame 4 of 10. | Native installation on an RPM distribution remains unverified. |
| Linux x64 AppImage | Both FUSE-mounted and extracted runs processed the video offline. The mounted run reused verified cache files and restored a changed `ffprobe`. | Normal desktop FUSE authorization was outside this check. |
| Linux ARM64 DEB and RPM | Cross-built and checked the AArch64 executables and hashes. | No ARM64 device run or ARM64 AppImage test. |

### Earlier builds and the published Cask

The earlier [`86901e6`](https://github.com/SELFEMO/privacy_watermark_codec/tree/86901e685fb94a092e15d22718841ca5fa717fdc) packaging checks covered cross-volume DMG creation and Linux Cask extraction from x64 and ARM64 DEB samples. The [platform records](https://github.com/SELFEMO/privacy_watermark_codec/blob/main/README.md#current-validation-status) distinguish previous builds from the newer tests. The following checks used the earlier three-tool layout.

| Platform | What was checked | Coverage limits |
| --- | --- | --- |
| macOS v2.0.1 [`007b347d`](https://github.com/SELFEMO/privacy_watermark_codec/commit/007b347d5ecfb6fe561319fd613074aafdbf44aa) | Both DMGs were mounted on Apple silicon. The copied apps launched natively for ARM64 and through Rosetta for x64. Diagnostics showed all three tools under each app’s `Contents/Resources` with matching hashes. | No native Intel Mac check |
| Linux x64 Homebrew Cask v2.0.1 | On 2026-12-25, Homebrew 7.0.22 installed the release on Ubuntu 26.04.1. The desktop entry launched the app, GTK loaded its icon, and all three tools ran from the Cask directory. [Diagnostics matched the file hashes](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/VALIDATION.md#linux-x64-homebrew-cask-201). | ARM64 hardware, upgrades, Cask removal and media processing were outside this check. |

---

**Related guides**  ·  [Installation and removal](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation)  ·  [How watermarking works](https://github.com/SELFEMO/privacy_watermark_codec/wiki/How-It-Works)  ·  [Recovery limits](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness)  ·  [Troubleshooting](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
