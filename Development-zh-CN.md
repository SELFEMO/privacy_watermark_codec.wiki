[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development)  ·  **简体中文**  ·  v2.0.1

# 开发与发布

本页使用 `main` 分支的 [v2.0.1 源码（`86901e6`）](https://github.com/SELFEMO/privacy_watermark_codec/tree/86901e685fb94a092e15d22718841ca5fa717fdc)。桌面应用、[Wiki](https://github.com/SELFEMO/privacy_watermark_codec/wiki) 和 [Homebrew Tap](https://github.com/SELFEMO/homebrew-tap) 分别维护 Git 历史。本地构建只需应用源码仓库。

## 跟踪一次请求

```mermaid
flowchart TD
  A["Vue 与 TypeScript 界面"] -->|任务 ID、路径与选项| B["Tauri 原生命令"]
  B --> C["Rust 媒体调度"]
  C -->|图片与视频帧| D["watermark-core 核心"]
  C -->|探测、抽帧、封装与回读| E["FFprobe 与 FFmpeg"]
  C --> F["媒体、密钥和证据文件"]
  C -->|进度与逐项结果| A
  A -->|按任务 ID 取消| B
```

| 要查的问题 | 代码入口 |
| --- | --- |
| 界面操作如何变成请求？ | [App.vue](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/src/App.vue) 负责导入，[useMediaTasks.ts](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/src/useMediaTasks.ts) 管理任务，[ipc.ts](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/src/ipc.ts) 调用 Tauri。 |
| 文件写到哪里？ | [commands.rs](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/src-tauri/src/commands.rs) 暂存并写出结果，[storage.rs](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/src-tauri/src/storage.rs) 管理工作目录，[evidence.rs](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/src-tauri/src/evidence.rs) 记录证据。 |
| 视频处理有什么不同？ | [video.rs](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/src-tauri/src/video.rs) 处理视频帧与对齐，[ffmpeg.rs](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/src-tauri/src/ffmpeg.rs) 选择和校验工具。 |
| 水印如何恢复？ | 从独立于 Tauri 的 [watermark-core](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/crates/watermark-core/src/lib.rs) 开始。 |

## 运行本页对应的版本

安装 Git 和 Git LFS、带 Cargo 的 Rust、带 npm 的 Node.js 以及本机所需的 [Tauri 原生依赖](https://v2.tauri.app/start/prerequisites/)。锁定的 Vite 版本要求 Node.js 满足 `^20.19.0 || >=22.12.0`。Windows 请使用命令提示符（`cmd.exe`）。下方 `git switch --detach` 将源码固定在本页对应的提交，若要跟随分支最新进度可跳过该行。

```sh
git lfs install
git clone --branch main https://github.com/SELFEMO/privacy_watermark_codec.git
cd privacy_watermark_codec
git switch --detach 86901e685fb94a092e15d22718841ca5fa717fdc
git lfs pull
npm ci
npm run desktop:dev
```

[package.json](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/package.json) 的 `allowScripts` 允许 `esbuild@0.28.1` 执行安装脚本，禁止 `fsevents` 执行安装脚本。如果 npm 提示授权，请先对照清单核实包名与版本。

`desktop:dev` 检查 Cargo 和项目文件，生成 FFmpeg 清单，再启动 Vite 和 Tauri。若 `127.0.0.1:1420` 已占用，请查看终端打印的实际地址。单独运行 `npm run dev` 只启动前端。Linux 开发模式正常退出时会移除临时桌面条目和图标，异常中断后如有残留可运行 `npm run linux:desktop:cleanup`。

## 准备 FFmpeg

为**每个目标平台**在 `src-tauri/vendor/ffmpeg/<平台>/` 中准备 `ffmpeg` 和 `ffprobe`。平台目录名为 `windows_x64`、`windows_arm64`、`macos_x64`、`macos_arm64`、`linux_x64` 或 `linux_arm64`。Windows 工具带 `.exe` 后缀，macOS 和 Linux 请检查执行权限。视频处理使用这两个工具。如果清单列出了 `ffplay`，也请保留对应文件，以便“诊断”检查全部三项。

本机工具缺失时，[清单生成脚本](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/scripts/generate-ffmpeg-manifest.mjs)可从 `PATH` 复制同时找到的两个工具。交叉构建需另备目标架构的二进制文件。发布构建会拒绝 Git LFS 指针、格式错误或架构不符的可执行文件。主动更换为可信工具后，可运行 `npm run ffmpeg:manifest`。如果文件意外变动，请先查明来源再重新生成摘要。

启动安装版前先退出开发版，避免单实例机制重新打开开发窗口。打开**诊断 → 重新检测**，核对平台、实际路径以及 SHA-256 的期望值和实际值。总状态只覆盖 `ffmpeg` 和 `ffprobe`，随包提供的 `ffplay` 需单独检查。[运行时查找逻辑](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/src-tauri/src/ffmpeg.rs)依据构建模式和应用的目标架构选择资源。安装包缺少工具时，不会转向源码、当前工作目录或系统 `PATH` 查找。

| 环境 | 预期资源位置 |
| --- | --- |
| Tauri 开发版 | 项目中的 `src-tauri/vendor/ffmpeg/<平台>/` |
| Windows 安装版 | 应用安装目录下的 `vendor/ffmpeg/<平台>/` |
| macOS 应用 | `Privacy Watermark Codec.app/Contents/Resources/vendor/ffmpeg/<平台>/` |
| Linux DEB 或 RPM | `/usr/lib/Privacy Watermark Codec/vendor/ffmpeg/<平台>/` |
| Linux Homebrew Cask | Cask 解包目录下的 `usr/lib/Privacy Watermark Codec/vendor/ffmpeg/<平台>/` |
| Linux AppImage | 从 `.pwcbin` 还原到[可写数据目录](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage-zh-CN)下的 `PrivacyWatermarkCodecData/ffmpeg-cache/<平台>/` |

[Linux Cask 解包时](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/.github/homebrew/privacy-watermark-codec.rb.in#L27-L36)保留 DEB 的目录结构。可执行文件位于 `usr/bin/privacy-watermark-codec`。应用从 `usr/lib/Privacy Watermark Codec/vendor/ffmpeg/` 读取 `manifest.json`，再按自身架构使用 `linux_x64/` 或 `linux_arm64/` 中的工具。

在 Apple 芯片上通过 Rosetta 运行 Intel 版时，诊断页应显示 `macos_x64`。

## 构建分发包

请先另存已有安装包。[发布脚本](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/scripts/build-release.mjs)默认清空 `release/`，保留编译缓存。请在对应操作系统的项目根目录执行命令。`npm run desktop:build` 按本机架构构建，产物对应各平台下表的第一行。双架构命令在构建第二组时保留第一组产物。

### Windows

在 x64 主机上使用 Visual Studio Build Tools 的“使用 C++ 的桌面开发”，勾选 MSVC x64/x86 工具和 Windows SDK。安装 Rust `x86_64-pc-windows-msvc` 工具链和 WebView2。交叉构建 ARM64 时再安装 MSVC ARM64/ARM64EC 工具，运行 `rustup target add aarch64-pc-windows-msvc`。构建 MSI 还需启用 Windows 的 VBScript 可选功能。

| 命令提示符（`cmd.exe`）中的命令 | 产物 |
| --- | --- |
| `npm run desktop:build:windows` | 本机架构的 NSIS |
| `npm run desktop:build:windows:all` | 先 x64 后 ARM64，仅生成两份 NSIS |
| `npm run tauri:build:windows:all` | 本机单一架构的 NSIS 和 MSI |
| `npm run tauri:build:windows:msi:x64` | 仅 x64 MSI，构建 ARM64 时将末尾改为 `:arm64` |

两种架构使用独立的构建目录 `target/.tauri/ffmpeg/windows_x64/` 和 `target/.tauri/ffmpeg/windows_arm64/`。每个目录包含两份文件。

- `manifest.json` 只记录该目标架构的工具信息与摘要。在 x64 上交叉构建 ARM64 时，脚本直接从 ARM64 二进制读取版本、构建参数和许可证，无需在构建机上运行它。
- `resources.json` 定义工具和清单的打包位置。[发布脚本](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/scripts/build-release.mjs)通过 `--config` 将其传给 Tauri。NSIS 和 MSI 都会将对应清单安装到 `vendor/ffmpeg/manifest.json`。

Windows 发布构建保留 `src-tauri/vendor/ffmpeg/manifest.json` 及其本地修改。`npm run desktop:dev` 和 `npm run ffmpeg:manifest` 仍会按主机架构刷新这份源码清单。

### macOS

双架构构建前运行 `rustup target add aarch64-apple-darwin x86_64-apple-darwin`。制作 DMG 需要访达桌面、`SetFile` 和支持 `create from`、`attach` 的 `diskutil image`。

| 命令 | 产物 |
| --- | --- |
| `npm run desktop:build:macos` | 本机架构的 APP 和 DMG |
| `npm run tauri:build:macos` | 仅本机架构的 APP |
| `npm run desktop:build:macos:all` | 先 ARM64 后 x64，各生成一组 APP 和 DMG |

脚本将目标架构的工具复制到临时目录，保留有效的上游签名，为未签名的副本签名后，在该目录生成清单。脚本为应用做临时签名并验证，再创建可写镜像，调用访达布置双语安装界面，随后压缩镜像。脚本以只读方式挂载成品，复核签名、架构和运行工具摘要。

卸载镜像后，脚本[将已验证的 DMG 复制到构建输出目录](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/scripts/build-release.mjs#L630-L637)。临时目录与构建输出目录可以位于不同磁盘卷。发布前请在访达中检查两份镜像的布局。

### Linux

Linux 构建指南提供 [English](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/LINUX_BUILD.md) 和[简体中文](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/LINUX_BUILD.zh-CN.md)两个版本，涵盖依赖、安装包检查与运行时验收。Linux 构建会刷新 `src-tauri/vendor/ffmpeg/manifest.json`，临时调整 `tauri.conf.json` 中的资源配置以选取目标架构的工具，打包后恢复配置。

| 命令 | 产物 |
| --- | --- |
| `npm run desktop:build:linux` | 本机架构的 DEB 和 RPM |
| `npm run desktop:build:linux:x64` 或 `npm run desktop:build:linux:arm64` | 指定架构的 DEB 和 RPM |
| `npm run desktop:build:linux:all` | 先 x64 后 ARM64，合计四份 DEB/RPM |
| `npm run tauri:build:linux` | 本机架构的 DEB 和 RPM，再尝试可选的 AppImage |
| `npm run tauri:build:linux:x64:all` 或 `npm run tauri:build:linux:arm64:all` | 在对应架构的主机上生成 DEB、RPM，并尝试 AppImage |
| `npm run tauri:build:linux:appimage -- --keep-release` | 本机架构的 AppImage。保留其他安装包，覆盖同名文件 |

**DEB 和 RPM** 是默认安装包，无需 AppImage 工具。在 Ubuntu 26.04 x64 上交叉构建 ARM64 前，先运行 `rustup target add aarch64-unknown-linux-gnu`，再运行 `bash scripts/prepare-linux-arm64.sh`。保留 `temp/linux-arm64/` 下的编译器和 sysroot。

**AppImage** 打包时会执行目标程序，请在架构匹配的 Linux 主机上构建。选择全部格式时，AppImage 失败后仍会保留已成功的安装包。单独构建 AppImage 时，失败会直接报错。脚本将媒体工具临时编码为 `.pwcbin`，避免 linuxdeploy 改写原件，打包后恢复原件。

- 在 Ubuntu 上安装 `patchelf binutils file dpkg-dev patch ninja-build gstreamer1.0-tools gstreamer1.0-plugins-base`。[Tauri 配置](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/src-tauri/tauri.conf.json)已启用 `bundleMediaFramework`。如缺少 `appsink`，在主机执行 `gst-inspect-1.0 appsink`，再检查镜像内是否有 `usr/lib/gstreamer-1.0/libgstapp.so`。
- 仅当目标架构与主机相同，且主机的 `libgtk-3-0t64` 版本恰为 `3.24.52-0ubuntu1` 时，AppImage 才使用 [GTK 键盘无障碍补丁](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/scripts/prepare-appimage-gtk.sh)。脚本为镜像单独编译 GTK 库，主机的 GTK 和无障碍设置保持不变。
- `npm run tauri:build:linux:appimage:prefetch` 预取打包工具。首次编译 GTK 仍需联网，后续构建复用 `target/.tauri/gtk-3.24.52-e6372d29/<arch>/libgtk-3.so.0`（`x64` 或 `arm64`）。`npm run clean` 和 `npm run clean:rust` 会清除此缓存，`npm run clean:release` 会保留它。

### 清理后构建

可先用 `npm run desktop:build:clean -- --dry-run` 预览。去掉 `--dry-run` 后，工作流会清理构建缓存和 `release/`，运行 `npm install --registry=https://registry.npmmirror.com`，再执行构建。`npm run desktop:dev:clean` 按相同步骤清理、安装后启动开发模式。

## 发布正式版并更新 Cask

1. 保持 npm、Rust 应用、`watermark-core` 和 Tauri 版本一致。例如，正式发布 `2.0.1` 时对应的标签为 `release-v2.0.1`。[Windows 工作流](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/.github/workflows/release.yml)由 `npm run tauri:build` 生成目标清单，已移除构建前独立执行的 `ffmpeg:manifest` 步骤。工作流会上传 x64 Actions 产物，仍需另行将安装包添加到 Releases。
2. 在应用仓库的 Actions Secrets 中设置 `HOMEBREW_TAP_TOKEN`。仅授予 Tap 仓库 Contents 读写权限，并允许推送到该仓库的 `main` 分支。
3. 将以下四份文件原名上传至发布草稿。等 GitHub 为每个附件提供 SHA-256 摘要后再发布。

```text
privacy-watermark-codec-macos-arm64.dmg
privacy-watermark-codec-macos-x64.dmg
privacy-watermark-codec-linux-arm64.deb
privacy-watermark-codec-linux-x64.deb
```

4. [Homebrew 工作流](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/.github/workflows/homebrew.yml)读取[默认分支的 Cask 模板](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/.github/workflows/homebrew.yml#L26-L30)。工作流跳过预发布版，核对标签对应的 Tauri 版本及四份摘要，只更新 `Casks/privacy-watermark-codec.rb`。缺少附件时保留原 Cask。补齐后在默认分支打开 **Actions → Update Homebrew Cask → Run workflow**，填写已发布的 `release_tag`。工作流拒绝降级或替换已固定的摘要，修正安装包应发布新的补丁版本。

## 各平台验证记录

提交 [`86901e6`](https://github.com/SELFEMO/privacy_watermark_codec/commit/86901e685fb94a092e15d22718841ca5fa717fdc) 的打包验证覆盖以下两项变更。其他验收的版本和环境见[项目平台记录](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/README.zh-CN.md#当前验证状态)及[早期媒体测试](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/VALIDATION.md)。

- **macOS DMG** — 临时目录位于单独的 APFS 卷，ARM64 和 x64 均完成跨卷构建。两份压缩镜像只读挂载后，包内应用均通过校验。
- **Linux Homebrew** — 在 macOS 上用 x64 和 ARM64 两组 DEB 目录样本执行模板解包步骤，两种架构的 `ffmpeg`、`ffprobe` 和 `ffplay` 路径及 SHA-256 摘要均匹配。

| 平台 | 已验证内容 | 验证范围限制 |
| --- | --- | --- |
| macOS v2.0.1 [`007b347d`](https://github.com/SELFEMO/privacy_watermark_codec/commit/007b347d5ecfb6fe561319fd613074aafdbf44aa) | 在 Apple 芯片上分别挂载两份 DMG。复制应用后，ARM64 版原生启动，x64 版通过 Rosetta 启动。诊断页显示三项工具均来自对应应用的 `Contents/Resources`，摘要匹配。 | 尚未在 Intel Mac 真机上验证 |
| Windows v2.0.1 | 在 Windows 11 x64 上生成 x64 和 ARM64 两份 NSIS，静态核对各自应用和三项工具的架构。x64 开发版已显示主窗口。 | 未运行 x64 安装程序。ARM64 真机安装和启动尚未验证。 |
| Linux x64 Homebrew Cask v2.0.1 | 2026-12-25 在 Ubuntu 26.04.1 上用 Homebrew 7.0.22 安装并通过桌面入口启动。GTK 加载图标，三项工具均从 Cask 目录执行，[诊断页与文件 SHA-256 一致](https://github.com/SELFEMO/privacy_watermark_codec/blob/main/VALIDATION.md#linux-x64-homebrew-cask-201)。 | 未验证 ARM64 真机、跨版本升级、Cask 卸载或媒体编解码。 |
| Linux x64 AppImage v2.0.1 | 在 Ubuntu 26.04 x64 上打包并启动，验证了 FFmpeg 摘要、GStreamer `appsink` 和 GTK 键盘无障碍修复。 | 仅覆盖该主机和格式 |
| Linux DEB 和 RPM | 既有记录覆盖 x64 DEB 安装启动、x64 RPM 本地转换安装后启动，以及在 Ubuntu 26.04 x64 上交叉构建 ARM64 安装包。 | 原生 RPM 发行版和 ARM64 真机仍待验证。这些记录不能证明 v2.0.1 的运行结果。 |

---

**相关章节**  ·  [安装与卸载](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation-zh-CN)  ·  [技术原理](https://github.com/SELFEMO/privacy_watermark_codec/wiki/How-It-Works-zh-CN)  ·  [恢复能力与边界](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness-zh-CN)  ·  [常见问题](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
