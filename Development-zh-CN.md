[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development)  ·  **简体中文**  ·  [正式版 v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 待发布 · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# 开发与发布

本页对应 [`main` 的提交 `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)，版本为待发布的 v2.0.2。[已发布的 v2.0.1 安装包](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)来自 [`86901e6`](https://github.com/SELFEMO/privacy_watermark_codec/tree/86901e685fb94a092e15d22718841ca5fa717fdc)，使用较早的媒体工具。应用、[Wiki](https://github.com/SELFEMO/privacy_watermark_codec/wiki) 和 [Homebrew Tap](https://github.com/SELFEMO/homebrew-tap) 分别维护 Git 历史。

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
| 界面操作如何变成请求？ | [App.vue](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src/App.vue) 负责导入，[useMediaTasks.ts](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src/useMediaTasks.ts) 管理任务，[ipc.ts](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src/ipc.ts) 调用 Tauri。 |
| 文件写到哪里？ | [commands.rs](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/commands.rs) 暂存并写出结果，[storage.rs](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/storage.rs) 管理工作目录，[evidence.rs](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/evidence.rs) 记录证据。 |
| 视频处理有什么不同？ | [video.rs](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/video.rs) 处理视频帧与对齐，[ffmpeg.rs](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/ffmpeg.rs) 选择和校验工具。 |
| 水印如何恢复？ | 从独立于 Tauri 的 [watermark-core](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/crates/watermark-core/src/lib.rs) 开始。 |

## 运行本页对应的版本

准备 Git、Git LFS、Rust、Cargo、Node.js、npm 和当前系统所需的 [Tauri 原生依赖](https://v2.tauri.app/start/prerequisites/)。建议使用 Node.js 22.12 以上的 22.x 或 24.x。Windows 用命令提示符（`cmd.exe`），Linux 先[准备主机环境](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/LINUX_BUILD.zh-CN.md#准备主机环境)。如需跟随 `main` 最新进度，可跳过下方固定提交的命令。

```sh
git lfs install
git clone --branch main https://github.com/SELFEMO/privacy_watermark_codec.git
cd privacy_watermark_codec
git switch --detach 90b1a31db054966673ab39d1e95436ad8d13b2fb
git lfs pull
npm ci
npm run desktop:dev
```

[package.json](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/package.json) 的 `allowScripts` 允许 `esbuild@0.28.1` 执行安装脚本，禁止 `fsevents` 执行安装脚本。如果 npm 提示授权，请先对照清单核实包名与版本。

`desktop:dev` 检查 Cargo 和项目文件，生成 FFmpeg 清单，再启动 Vite 和 Tauri。若 `127.0.0.1:1420` 已占用，请查看终端打印的实际地址。单独运行 `npm run dev` 只启动前端。Linux 开发模式正常退出时会移除临时桌面条目和图标，异常中断后如有残留可运行 `npm run linux:desktop:cleanup`。

## 准备 FFmpeg

**从这个提交构建桌面应用时，可以直接使用项目编好的媒体工具。** Git LFS 提供六个目标的 12 个可执行文件及[共用源码归档](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg-zh-CN#获取匹配的源码)。若已取得普通 Git 文件，可以用下列命令只拉取六个目标所需的大文件。

```sh
git lfs pull --include="src-tauri/vendor/ffmpeg/self-built/**,src-tauri/vendor/ffmpeg/source/ffmpeg-corresponding-source-8.1.4.tar.xz" --exclude=""
```

- **开发运行**从 `src-tauri/vendor/ffmpeg/self-built/<platform>/` 读取工具。仅当该目录不存在时，开发版可使用 `src-tauri/vendor/ffmpeg/<platform>/` 中的旧原件。若目录里只有 LFS 指针，需拉取实际内容。`npm run ffmpeg:manifest` 按主机架构刷新开发清单。
- **正式打包**只读取目标架构已登记的自编译 `ffmpeg` 和 `ffprobe`，不从系统 PATH 补入程序，不把 `ffplay` 或源码归档装入应用。[清单脚本](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/generate-ffmpeg-manifest.mjs)核对文件格式、架构、编译配置、SHA-256 与许可文件。[源码核验](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/ffmpeg/sources.mjs)需要本地源码归档、锁文件、配方和相应记录。
- **使用安装版**无需 Git LFS 或源码归档。请先退出其他副本，再检查[诊断、资源路径与许可](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg-zh-CN)，避免单实例机制唤起另一个版本。

只检查指定目标时，可运行 `npm run ffmpeg:manifest:strict -- --target-platform windows_arm64 --bundle-manifest-dir target/.tauri/ffmpeg/windows_arm64`，更换目标时同步替换两处平台名。打包命令会自动执行严格检查，保留 `src-tauri/vendor/ffmpeg/manifest.json` 及其本地修改。

## 构建分发包

在项目根目录按构建机系统选择命令。[项目脚本](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/package.json)为三个系统分别提供双架构入口，没有 `desktop:build:all` 这条跨系统命令。`npm run desktop:build` 默认构建本机架构。[打包脚本](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/build-release.mjs)通常会清空 `release/`，请先另存需要保留的旧包。双架构命令在构建第二个目标时会保留第一个目标的产物。

| 构建机 | 命令 | `release/` 中的文件 |
| --- | --- | --- |
| Windows x64 | `npm run desktop:build:windows:all` | x64 与 ARM64 各一份 NSIS，共 2 个 EXE |
| macOS | `npm run desktop:build:macos:all` | ARM64 与 Intel 各一组，共 2 个 APP 和 2 个 DMG |
| Linux x64 | `npm run desktop:build:linux:all` | x64 与 ARM64 各一组，共 2 个 DEB 和 2 个 RPM |

### Windows

在 x64 主机上使用 Visual Studio Build Tools 的“使用 C++ 的桌面开发”，勾选 MSVC x64/x86 工具和 Windows SDK。安装 Rust `x86_64-pc-windows-msvc` 工具链和 WebView2。交叉构建 ARM64 时再安装 MSVC ARM64/ARM64EC 工具，运行 `rustup target add aarch64-pc-windows-msvc`。构建 MSI 还需启用 Windows 的 VBScript 可选功能。

| 命令提示符（`cmd.exe`）中的命令 | 产物 |
| --- | --- |
| `npm run desktop:build:windows` | 本机架构的 NSIS |
| `npm run tauri:build:windows:all` | 本机单一架构的 NSIS 和 MSI |
| `npm run tauri:build:windows:msi:x64` | 仅 x64 MSI，构建 ARM64 时将末尾改为 `:arm64` |

两种架构使用独立的构建目录 `target/.tauri/ffmpeg/windows_x64/` 和 `target/.tauri/ffmpeg/windows_arm64/`。每个目录包含两份文件。

- `manifest.json` 只记录目标架构的两项工具。交叉编译时会检查目标程序架构和内嵌的构建参数，无需在构建机上执行它们。
- `resources.json` 定义工具和清单的打包位置。[发布脚本](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/build-release.mjs)通过 `--config` 将其传给 Tauri。NSIS 和 MSI 都会将对应清单安装到 `vendor/ffmpeg/manifest.json`。二者还会在安装根目录放置主程序的 Apache-2.0 许可文件 `LICENSE`。

如需同时生成 MSI 和 NSIS，可运行 `npm run tauri:build:windows:all:x64` 或 `npm run tauri:build:windows:all:arm64`。这两个命令每次只处理一种架构。

### macOS

双架构构建前运行 `rustup target add aarch64-apple-darwin x86_64-apple-darwin`。制作 DMG 需要访达桌面、`SetFile` 和支持 `create from`、`attach` 的 `diskutil image`。

| 命令 | 产物 |
| --- | --- |
| `npm run desktop:build:macos` | 本机架构的 APP 和 DMG |
| `npm run tauri:build:macos` | 仅本机架构的 APP |

脚本复制目标架构的两项工具，给未签名的副本补签后计算运行时摘要，检查应用签名及包内 Mach-O 组件的架构。主程序许可位于 `Contents/Resources/LICENSE`。如需在后台只生成两份 APP，可先运行 `npm run tauri:build:macos:arm64`，再运行 `npm run tauri:build:macos:x64 -- --keep-release`。这两条命令不会打开访达。

制作 DMG 时，脚本先放入背景图、卷图标和 Applications 链接，再按完整内容创建镜像。访达会短暂打开并保存布局。脚本随后设置卷图标、压缩镜像并只读挂载验签。成品可跨卷复制到输出目录。

### Linux

Linux 构建指南提供 [English](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/LINUX_BUILD.md) 和[简体中文](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/LINUX_BUILD.zh-CN.md)两个版本，涵盖依赖、交叉编译和[安装包检查](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/LINUX_BUILD.zh-CN.md#安装包检查)。Linux 通过 `target/.tauri/ffmpeg/<platform>/manifest.json` 和 `resources.json` 选择目标资源，并把配置传给 Tauri，无需改写 `tauri.conf.json`。

| 命令 | 产物 |
| --- | --- |
| `npm run desktop:build:linux` | 本机架构的 DEB 和 RPM |
| `npm run desktop:build:linux:x64` 或 `npm run desktop:build:linux:arm64` | 指定架构的 DEB 和 RPM |
| `npm run tauri:build:linux` | 本机架构的 DEB 和 RPM，再尝试可选的 AppImage |
| `npm run tauri:build:linux:x64:all` 或 `npm run tauri:build:linux:arm64:all` | 在对应架构的主机上生成 DEB、RPM，并尝试 AppImage |
| `npm run tauri:build:linux:appimage -- --keep-release` | 本机架构的 AppImage。保留其他安装包，覆盖同名文件 |

**DEB 和 RPM** 是默认安装包，无需 AppImage 工具。在 Ubuntu 26.04 x64 上交叉构建 ARM64 前，先运行 `rustup target add aarch64-unknown-linux-gnu`，再运行 `bash scripts/prepare-linux-arm64.sh`。保留 `temp/linux-arm64/` 下的编译器和 sysroot。

**AppImage** 需在对应架构的 Linux 主机上构建，追加打包时用 `--keep-release`。多格式构建中，AppImage 失败后会保留已完成的 DEB 和 RPM。单独构建 AppImage 时会直接报告失败。脚本在构建目录内生成 `.pwcbin` 副本，避免 linuxdeploy 改写 FFmpeg 原件。

- 在 Ubuntu 上安装 `patchelf binutils file dpkg-dev gpgv patch ninja-build gstreamer1.0-tools gstreamer1.0-plugins-base`。[Tauri 配置](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/tauri.conf.json)已启用 `bundleMediaFramework`。如缺少 `appsink`，在主机执行 `gst-inspect-1.0 appsink`，再检查镜像内是否有 `usr/lib/gstreamer-1.0/libgstapp.so`。
- 仅当目标架构与主机相同，且主机的 `libgtk-3-0t64` 版本恰为 `3.24.52-0ubuntu1` 时，AppImage 才使用 [GTK 键盘无障碍补丁](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/prepare-appimage-gtk.sh)。脚本为镜像单独编译 GTK 库，主机的 GTK 和无障碍设置保持不变。解包前还会使用[上传者公钥](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/gtk-3.24.52-0ubuntu1.asc)核验 GTK 的 `.dsc` 签名。[linuxdeploy 补丁](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/linuxdeploy.patch)让插件按构建架构定位 GIO 模块。
- `npm run tauri:build:linux:appimage:prefetch` 预取打包工具。首次编译 GTK 仍需联网，后续构建复用 `target/.tauri/gtk-3.24.52-e6372d29/<arch>/libgtk-3.so.0`（`x64` 或 `arm64`）。`npm run clean` 和 `npm run clean:rust` 会清除此缓存，`npm run clean:release` 会保留它。

### 清理后构建

可先用 `npm run desktop:build:clean -- --dry-run` 预览。去掉 `--dry-run` 后，工作流会清理构建缓存和 `release/`，运行 `npm install --registry=https://registry.npmmirror.com`，再执行构建。`npm run desktop:dev:clean` 按相同步骤清理、安装后启动开发模式。

## 重新编译媒体工具

只有需要替换内置工具的维护者才需要此步骤。[编译配方](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/ffmpeg/README.md)使用 Apple 芯片 Mac 上的 Bash。准备 Xcode 命令行工具、macOS SDK、Node.js、Python 3、pkg-config、NASM、Meson、Ninja 和支持 XZ 的 tar。建议使用独立工作副本，登记命令会替换目标架构的两项工具及构建记录。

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

[源码锁](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/ffmpeg/sources.lock.json)固定 FFmpeg 8.1.4、x264、dav1d 1.5.5、zlib 1.4 及运行库源码。Mac 目标使用 Apple Clang。[交叉编译脚本](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/ffmpeg/cross.sh)为 Windows 使用 LLVM-MinGW，为 Linux 使用 Zig 和 musl。配方禁用网络协议、外部库自动探测和 `ffplay`。

若使用[完整对应源码归档](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg-zh-CN#获取匹配的源码)，解压后保留 `temp/ffmpeg/sources/` 和 `temp/ffmpeg/runtime-sources/`，准备所需工具链后执行选定目标的编译命令即可。归档已包含源码输入，可以跳过源码下载。产物位于 `temp/ffmpeg/out/<platform>/`。只在应用仓库中执行 `ffmpeg:install` 和 `ffmpeg:archive`。

手动触发的 [Build bundled FFmpeg 工作流](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/.github/workflows/ffmpeg.yml)编译六套媒体工具、准备归档，并定义各系统的原生媒体验证任务。构建桌面安装包仍需使用各系统自己的命令。

## 发布正式版并更新 Cask

1. npm、Rust 应用、`watermark-core` 和 Tauri 的版本已统一为 2.0.2。当前正式版仍为 [v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)。准备发布 v2.0.2 时，为选定的提交使用 `release-v2.0.2` 标签。[Windows 标签工作流](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/.github/workflows/release.yml)会上传 x64 Actions 构件，安装包需单独添加到 Release。
2. 为该标签创建正式版草稿。除安装包外，单独上传 [bundle.json](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/vendor/ffmpeg/source/bundle.json) 指定的 `ffmpeg-corresponding-source-8.1.4.tar.xz`，并在发布说明中写出归档的完整文件名。
3. 标签和草稿都已就绪后，登录 GitHub CLI，执行 `npm run ffmpeg:check-release -- release-v2.0.2`。[检查脚本](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/scripts/ffmpeg/check-release.mjs)用本地归档和标签内的记录核对源码附件的名称、上传状态与 SHA-256。安装包需要单独校验，脚本不会发布草稿。
4. 如需同步 Homebrew，在应用仓库中配置 `HOMEBREW_TAP_TOKEN`，授予其对 Tap 仓库的 Contents 读写权限，并允许推送到 Tap 的 `main` 分支。按原名上传下列四份安装包，等待 GitHub 提供每份文件的摘要后再发布。

```text
privacy-watermark-codec-macos-arm64.dmg
privacy-watermark-codec-macos-x64.dmg
privacy-watermark-codec-linux-arm64.deb
privacy-watermark-codec-linux-x64.deb
```

5. 发布正式版后，[Homebrew 工作流](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/.github/workflows/homebrew.yml)读取[默认分支的 Cask 模板](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/.github/workflows/homebrew.yml#L26-L30)。工作流跳过预发布版，核对标签对应的 Tauri 版本及四份摘要，只更新 `Casks/privacy-watermark-codec.rb`。缺少附件时保留原 Cask。补齐后在默认分支打开 **Actions → Update Homebrew Cask → Run workflow**，填写已发布的 `release_tag`。工作流拒绝降级或替换已固定的摘要，修正安装包应发布新的补丁版本。

## 各平台验证记录

### main 上的 v2.0.2 · 待发布

[v2.0.2 验证记录](https://github.com/SELFEMO/privacy_watermark_codec/blob/main/VALIDATION.md#v202-验证记录)对应[提交 `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/commit/90b1a31db054966673ab39d1e95436ad8d13b2fb) 的代码。六个系统与架构组合均通过了 FFmpeg 资源检查。下表分别说明真机运行与安装包校验覆盖的范围。

| 目标 | v2.0.2 验证结果 |
| --- | --- |
| Windows x64 | 维护者确认已完成 x64 真机验证。 |
| Linux x64 | 维护者确认已完成 x64 真机验证，未按安装包格式分别记录。 |
| Windows 与 Linux ARM64 | 已检查媒体资源，尚无该版本的 ARM64 真机记录。 |
| macOS ARM64 | 已在 Apple 芯片 Mac 上校验 APP 和 DMG。清空 PATH 后，包内 `ffmpeg` 生成了 3 帧 H.264 视频，`ffprobe` 成功读回。 |
| macOS Intel x64 | 已在 Apple 芯片 Mac 上校验 APP、DMG 和包内 x86_64 程序，尚无 Intel 真机运行记录。 |

两份 DMG 均通过布局、签名及包内资源检查。每份应用只在 `Contents/Resources/vendor/ffmpeg/` 下的 `macos_arm64/` 或 `macos_x64/` 目录中提供对应架构的两项工具。本地 DMG 的摘要见上方验证记录。

### 2026 年 12 月 25 日的本地构建 · 版本号 2.0.1

2026 年 12 月 25 日的 [Windows 验证](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/VALIDATION.md#windows-nsis-2026-12-25)和 [Linux 验证](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/VALIDATION.md#linux-2026-12-25)使用自编译 FFmpeg 8.1.4 的本地构建，版本号仍显示 2.0.1。记录中的文件摘要只对应当时验收的本地安装包。

| 目标 | 实测结果 | 范围限制 |
| --- | --- | --- |
| Windows x64 NSIS | Windows 11 已装 WebView2。应用进程 PATH 为空且 WebView2 联网受限时，成功编码和解码 12 帧视频，定位到删除的原始第 6 帧，并能删除新生成的密钥。 | 离线条件覆盖安装后的应用运行阶段。 |
| Windows ARM64 NSIS | 在 x64 主机上交叉构建，确认主程序和两个工具均为 ARM64，工具摘要与清单一致。 | 尚未在 ARM64 真机运行。 |
| Linux x64 DEB 和 RPM | Ubuntu 26.04.1 上的 DEB 及转换安装的 RPM 均完成离线视频处理，定位到 10 帧视频中删除的原始第 4 帧。 | 尚未在原生 RPM 发行版安装。 |
| Linux x64 AppImage | FUSE 挂载和解包运行均通过离线视频验证。挂载版复用已校验的缓存，能单独恢复被改动的 `ffprobe`。 | 未覆盖常规桌面的 FUSE 授权流程。 |
| Linux ARM64 DEB 和 RPM | 交叉构建后检查了 AArch64 可执行文件和工具摘要。 | 未在 ARM64 真机运行，未验证 ARM64 AppImage。 |

### 早期构建与已发布的 Cask

[`86901e6`](https://github.com/SELFEMO/privacy_watermark_codec/tree/86901e685fb94a092e15d22718841ca5fa717fdc) 阶段的打包检查覆盖了跨卷生成 DMG，以及用 x64、ARM64 两组 DEB 样本核对 Linux Cask 解包。[项目平台记录](https://github.com/SELFEMO/privacy_watermark_codec/blob/main/README.zh-CN.md#当前验证状态)区分了早期构建和新一轮验收。下列记录对应较早的三项工具布局。

| 平台 | 已验证内容 | 验证范围限制 |
| --- | --- | --- |
| macOS v2.0.1 [`007b347d`](https://github.com/SELFEMO/privacy_watermark_codec/commit/007b347d5ecfb6fe561319fd613074aafdbf44aa) | 在 Apple 芯片上分别挂载两份 DMG。复制应用后，ARM64 版原生启动，x64 版通过 Rosetta 启动。诊断页显示三项工具均来自对应应用的 `Contents/Resources`，摘要匹配。 | 尚未在 Intel Mac 真机上验证 |
| Linux x64 Homebrew Cask v2.0.1 | 2026-12-25 在 Ubuntu 26.04.1 上用 Homebrew 7.0.22 安装并通过桌面入口启动。GTK 加载图标，三项工具均从 Cask 目录执行，[诊断页与文件 SHA-256 一致](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/VALIDATION.md#linux-x64-homebrew-cask-201)。 | 未验证 ARM64 真机、跨版本升级、Cask 卸载或媒体编解码。 |

---

**相关章节**  ·  [安装与卸载](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation-zh-CN)  ·  [技术原理](https://github.com/SELFEMO/privacy_watermark_codec/wiki/How-It-Works-zh-CN)  ·  [恢复能力与边界](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness-zh-CN)  ·  [常见问题](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
