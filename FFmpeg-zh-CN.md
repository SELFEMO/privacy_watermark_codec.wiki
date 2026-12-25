[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg)  ·  **简体中文**  ·  [v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · `bea1e6d`](https://github.com/SELFEMO/privacy_watermark_codec/tree/bea1e6d0b7db7351ad60f065514a369a3fb55f45)

# FFmpeg、离线使用与对应源码

**只想处理本地视频，安装与电脑架构匹配的应用即可。** 安装包已带齐读取视频和编码成品所需的工具。应用及系统运行库就绪后，无需另装 FFmpeg、配置 PATH、首次联网下载组件或获取源码包。

## 判断自己使用的版本

| 获取方式 | 可识别的特征 |
| --- | --- |
| [已发布的 v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)，对应[提交 `86901e6`](https://github.com/SELFEMO/privacy_watermark_codec/tree/86901e685fb94a092e15d22718841ca5fa717fdc) | 使用第三方构建，诊断页可能列出 `ffmpeg`、`ffprobe` 和 `ffplay`。该版有 8 份安装包，未提供项目自编译工具的 8.1.4 源码归档。可查阅[旧版来源记录与待核实项](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/vendor/ffmpeg/history/v2.0.1/README.md)。 |
| [`main` 分支提交 `bea1e6d`](https://github.com/SELFEMO/privacy_watermark_codec/tree/bea1e6d0b7db7351ad60f065514a369a3fb55f45) | 应用仍显示 2.0.1。正式打包只带与应用架构匹配的自编译版 `ffmpeg` 和 `ffprobe` 8.1.4。仓库保留旧工具和 `ffplay` 原件。 |

[官网下载中心](https://selfemo.github.io/privacy_watermark_codec/?lang=zh-CN#download)跟随正式发行版。Homebrew 安装的是[当前配方](https://github.com/SELFEMO/homebrew-tap/blob/main/Casks/privacy-watermark-codec.rb)指定的版本。需要第二行的功能时，请按[开发与发布](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development-zh-CN)从源码构建。

## 核对离线运行

1. 完全退出其他正在运行的副本，包括开发版。启动安装版，打开**诊断**，点击**重新检测**。
2. 核对**平台**与 **FFmpeg 构建**。平台表示正在运行的应用架构。当前源码构建中，请分别比较两个工具的**运行时清单 SHA-256** 和**本机文件 SHA-256**。macOS 打包补签时还会显示**原件 SHA-256**。
3. 确认显示**运行时可用**。如需实际验证，可在断网后编码一段本地短视频，用对应的密钥或密码[解码输出的 MP4](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)，对照读回的水印正文。

[自编译配方](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/scripts/ffmpeg/build.sh)禁用了媒体工具的网络协议。下载安装包、准备构建依赖及安装缺少的系统运行库仍可能需要联网。Windows 需要 WebView2，Linux 的 DEB 和 RPM 安装版需要 GTK 3 和 WebKitGTK 4.1。

### 两个工具从哪里运行

将 `<platform>` 换成诊断页显示的平台名。Windows 下的工具带 `.exe` 后缀。

| 运行方式 | 位置 |
| --- | --- |
| 开发版 | 工作副本中的 `src-tauri/vendor/ffmpeg/self-built/<platform>/` |
| Windows | 安装目录下的 `vendor/ffmpeg/<platform>/` |
| macOS | `Privacy Watermark Codec.app/Contents/Resources/vendor/ffmpeg/<platform>/` |
| Linux DEB 或 RPM | `/usr/lib/Privacy Watermark Codec/vendor/ffmpeg/<platform>/` |
| Linux Homebrew | Cask 解包目录下的 `usr/lib/Privacy Watermark Codec/vendor/ffmpeg/<platform>/` |
| Linux AppImage | [可写数据目录](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage-zh-CN)下的 `PrivacyWatermarkCodecData/ffmpeg-cache/<platform>/` |

AppImage 在本地把包内资源还原为可执行文件，摘要匹配时会复用缓存。安装版从自身资源目录获取工具，不依赖系统 FFmpeg 或项目工作副本。路径或摘要异常时请查看[常见问题](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ-zh-CN#视频与-ffmpeg)。

## 获取匹配的源码

**当前 `main` 提交 `bea1e6d`** 可[直接下载源码归档](https://media.githubusercontent.com/media/SELFEMO/privacy_watermark_codec/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/vendor/ffmpeg/source/ffmpeg-corresponding-source-8.1.4.tar.xz)，也可以打开 [Git LFS 文件页](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/vendor/ffmpeg/source/ffmpeg-corresponding-source-8.1.4.tar.xz)。文件大小为 195,569,352 字节，约 186.51 MiB。若已检出同一提交，可在仓库根目录只拉取这个 LFS 对象。

```sh
git lfs pull --include="src-tauri/vendor/ffmpeg/source/ffmpeg-corresponding-source-8.1.4.tar.xz" --exclude=""
```

文件位于 `src-tauri/vendor/ffmpeg/source/`。如果拿到的只是一个以 `version https://git-lfs.github.com/spec/v1` 开头的小文本文件，它是 LFS 指针，需先拉取实际内容再解压。

**对于采用自编译工具的后续发行版**，请打开**诊断 → FFmpeg 许可与源码**，在对应版本的 Release **Assets** 中找到同名附件并核对摘要。[草稿检查](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/scripts/ffmpeg/check-release.mjs)还要求发布说明写出文件名。GitHub 自动生成的 **Source code** 压缩包可能缺少 LFS 内容。8.1.4 归档不能用于证明已发布 v2.0.1 中第三方二进制的来源。

### 校验归档

进入 `ffmpeg-corresponding-source-8.1.4.tar.xz` 所在目录，按操作系统选择一条命令，将输出与当前提交的 [bundle.json](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/vendor/ffmpeg/source/bundle.json) 比较。

| 系统 | 命令 |
| --- | --- |
| Windows · `cmd.exe` | `certutil -hashfile ffmpeg-corresponding-source-8.1.4.tar.xz SHA256` |
| macOS | `shasum -a 256 ffmpeg-corresponding-source-8.1.4.tar.xz` |
| Linux | `sha256sum ffmpeg-corresponding-source-8.1.4.tar.xz` |

**提交 `bea1e6d` 对应的源码归档 SHA-256**

```text
b79323b50bdaea7a09047585ceda34dd264ff9b63cc8a139c83acdfd2e367bae
```

应用安装包、两个工具和源码归档分别有自己的摘要。这个归档包含 8 份上游源码归档和 39 份项目文件，覆盖六个目标。详见[源码版本锁](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/scripts/ffmpeg/sources.lock.json)和[重建说明](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/scripts/ffmpeg/README.md)。

## 许可证与分发记录

[桌面应用和核心库](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/LICENSE)采用 Apache-2.0，自编译的媒体工具采用 [GPL-3.0-or-later](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/vendor/ffmpeg/licenses/GPL-3.0.txt)。各组件的条款见[许可声明](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/vendor/ffmpeg/LICENSE.txt)、[依赖清单](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/vendor/ffmpeg/distribution/dependencies.json)和[许可原文](https://github.com/SELFEMO/privacy_watermark_codec/tree/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/vendor/ffmpeg/licenses)。安装包内可在 `vendor/ffmpeg/` 的运行清单旁找到 `LICENSE.txt`、`licenses/` 和 `distribution/`。AppImage 缓存目录存放还原后的可执行文件。

安装版的媒体目录还包含 `distribution/build-info.txt`。仓库中各目标的编译记录位于 `src-tauri/vendor/ffmpeg/self-built/<platform>/build-info.txt`。Linux 的 DEB 将应用许可放在 `/usr/share/doc/privacy-watermark-codec/copyright`，RPM 和 AppImage 则放在包内的 `/usr/share/licenses/privacy-watermark-codec/LICENSE`。详见[安装包检查记录](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/VALIDATION.md#构建和包内文件)。

各目标的记录列出了工具原件摘要、构建参数和随包许可。共用配方使用 x264 进行无损 RGB H.264 编码，使用 dav1d 解码 AV1，并使用 zlib 处理 PNG 帧。

| 系统 | x64 | ARM64 |
| --- | --- | --- |
| Windows | [`windows_x64`](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/vendor/ffmpeg/distribution/windows_x64.json) | [`windows_arm64`](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/vendor/ffmpeg/distribution/windows_arm64.json) |
| macOS | [`macos_x64`](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/vendor/ffmpeg/distribution/macos_x64.json) | [`macos_arm64`](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/vendor/ffmpeg/distribution/macos_arm64.json) |
| Linux | [`linux_x64`](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/vendor/ffmpeg/distribution/linux_x64.json) | [`linux_arm64`](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/vendor/ffmpeg/distribution/linux_arm64.json) |

[构建桌面应用](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development-zh-CN) · [视频编码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Video-Encoding-zh-CN) · [首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
