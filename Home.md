<p align="center"><img src="https://raw.githubusercontent.com/wiki/SELFEMO/privacy_watermark_codec/assets/logo.png" width="112" height="112" alt="Privacy Watermark Codec"></p>
<h1 align="center">Privacy Watermark Codec<br>图隐私水印编解码器</h1>
<p align="center"><a href="https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started">English</a>　·　<a href="https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started-zh-CN">简体中文</a>　·　v2.0.1 · main v2.0.2</p>

Add an encrypted note to a photo or video, read it back with a key or password, or scan an unfamiliar image for clues. The desktop app processes your files locally.

在图片或视频中写入加密水印，用密钥或密码读回文字，也可以扫描来源不明的图片。桌面应用在本机处理文件。

**[Quick start](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started) · [快速开始](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started-zh-CN)**　|　[Install](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation) · [安装](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation-zh-CN)　|　[Troubleshooting](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ) · [常见问题](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ-zh-CN)

## Which build do I have? · 我用的是哪个版本？

**v2.0.1** is the current release. **v2.0.2** is available to build from source. Both include video tools for offline use.

当前正式版为 **v2.0.1**。**v2.0.2** 尚未发布，可从源码构建。两者都内置媒体工具，安装后可离线处理视频。

| Build · 版本 | English | 简体中文 |
| --- | --- | --- |
| [v2.0.1 · 2026-12-20](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1) | Eight installers built from [`86901e6`](https://github.com/SELFEMO/privacy_watermark_codec/tree/86901e685fb94a092e15d22718841ca5fa717fdc). The release uses third-party FFmpeg tools. Its assets do not include the new 8.1.4 source archive. | [`86901e6`](https://github.com/SELFEMO/privacy_watermark_codec/tree/86901e685fb94a092e15d22718841ca5fa717fdc) 对应的 8 份安装包使用第三方 FFmpeg，发行附件中没有新版 8.1.4 源码包。 |
| [main · v2.0.2 · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb) | [Build from source](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development) for the project’s own `ffmpeg` and `ffprobe` 8.1.4. Packages omit `ffplay`. | [从源码构建](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development-zh-CN)可使用项目自编译的 `ffmpeg` 和 `ffprobe` 8.1.4。安装包不含 `ffplay`。 |

[Download center](https://selfemo.github.io/privacy_watermark_codec/?lang=en#download) · [下载中心](https://selfemo.github.io/privacy_watermark_codec/?lang=zh-CN#download)　|　[FFmpeg, licenses and source](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg) · [FFmpeg、许可与源码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg-zh-CN)

[Platform checks](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development#platform-verification-records) · [各平台验证记录](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development-zh-CN#各平台验证记录)

## Choose a task · 选择操作

| English | 简体中文 |
| --- | --- |
| **Encode** · Add images or videos, choose an output folder and enter your note. Use **Open output folder** after a successful export. | **编码水印** · 添加图片或视频，选择输出文件夹，输入水印文本。导出成功后点击**打开输出目录**。 |
| **Decode** · Add the marked copy and its key or password. Read the recovered text and inspect the integrity result separately. | **解码检测** · 添加带水印的成品，提供配套密钥或密码。分别查看提取的文字与完整性结果。 |
| **Unknown image scan** · Check an image for public watermark headers and metadata without a key. The private note stays encrypted. | **未知图片扫描** · 无需密钥即可检查图片中的公开水印头与元数据线索。水印正文仍保持加密。 |

**Working with video?** Once the app and its system prerequisites are installed, it can process local video offline. The app includes the tools it needs. No separate FFmpeg installation or PATH change is required.

**准备处理视频？** 安装应用并满足系统运行环境要求后，即可离线处理本地视频。所需工具已随包提供，无需另装 FFmpeg 或配置 PATH。

> **Before sharing** · Send the marked media separately. Keep the original, key and evidence manifest private. Anyone with the matching `.key` file can read the note.
>
> **交付前** · 单独发送水印成品，妥善保管原件、密钥和证据清单。持有配套 `.key` 文件的人可以读出水印正文。

## Handbook · 完整手册

| Topic · 主题 | English | 简体中文 |
| --- | --- | --- |
| Get started · 开始使用 | [First watermark](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started)<br>[Install or remove the app](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation)<br>[Features and file formats](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Features) | [快速开始](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started-zh-CN)<br>[安装与卸载](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation-zh-CN)<br>[功能与格式](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Features-zh-CN) |
| Encode · 写入水印 | [Images](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Image-Encoding)<br>[Videos](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Video-Encoding)<br>[Keys and passwords](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management)<br>[Strength, quality and speed](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters) | [图片编码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Image-Encoding-zh-CN)<br>[视频编码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Video-Encoding-zh-CN)<br>[密钥与密码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management-zh-CN)<br>[参数与画质](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters-zh-CN) |
| Read and inspect · 读取与检查 | [Decode and recover](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding)<br>[Scan unknown images](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Scanning)<br>[Interpret changes](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection)<br>[Evidence manifests](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence) | [解码与恢复](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)<br>[未知图片扫描](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Scanning-zh-CN)<br>[篡改检测与判读](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection-zh-CN)<br>[证据清单](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence-zh-CN) |
| Understand the results · 理解结果 | [Recovery limits](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness)<br>[How it works](https://github.com/SELFEMO/privacy_watermark_codec/wiki/How-It-Works)<br>[Privacy and storage](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage) | [恢复能力与边界](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness-zh-CN)<br>[技术原理](https://github.com/SELFEMO/privacy_watermark_codec/wiki/How-It-Works-zh-CN)<br>[隐私与存储](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage-zh-CN) |
| Get help · 支持与开发 | [FFmpeg and source](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg)<br>[Troubleshooting](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ)<br>[Development and releases](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development) | [FFmpeg 与源码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg-zh-CN)<br>[常见问题](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ-zh-CN)<br>[开发与发布](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development-zh-CN) |

---

[Website · 官网](https://selfemo.github.io/privacy_watermark_codec/)　·　[main · v2.0.2 源码](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)　·　[Releases · 下载](https://github.com/SELFEMO/privacy_watermark_codec/releases)　·　[Issues · 反馈](https://github.com/SELFEMO/privacy_watermark_codec/issues)
