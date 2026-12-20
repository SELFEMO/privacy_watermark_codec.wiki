<p align="center"><img src="https://raw.githubusercontent.com/wiki/SELFEMO/privacy_watermark_codec/assets/logo.png" width="112" height="112" alt="Privacy Watermark Codec"></p>
<h1 align="center">Privacy Watermark Codec<br>图隐私水印编解码器</h1>
<p align="center"><a href="https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started">English</a>　·　<a href="https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started-zh-CN">简体中文</a>　·　v2.0.1</p>

Add an encrypted note to a photo or video, read it back with a key or password, or scan an unfamiliar image for clues. The desktop app processes your files locally.

在图片或视频中写入加密水印，用密钥或密码读回文字，也可以扫描来源不明的图片。桌面应用在本机处理文件。

**[Quick start](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started) · [快速开始](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started-zh-CN)**　|　[Install](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation) · [安装](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation-zh-CN)　|　[Troubleshooting](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ) · [常见问题](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ-zh-CN)

> **v2.0.1** · This guide follows [revision `08f299e`](https://github.com/SELFEMO/privacy_watermark_codec/tree/08f299e664242e516c166a8a89eb8cdde358ad1b) on `codex/desktop-v2.0.1`. The [download center](https://selfemo.github.io/privacy_watermark_codec/?lang=en#download) lists installers from the latest stable release. Check the tag before downloading. If you need this exact revision, [build it from source](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development).
>
> 本手册对应 `codex/desktop-v2.0.1` 分支的[提交 `08f299e`](https://github.com/SELFEMO/privacy_watermark_codec/tree/08f299e664242e516c166a8a89eb8cdde358ad1b)。[下载中心](https://selfemo.github.io/privacy_watermark_codec/?lang=zh-CN#download)列出最新正式版的安装包，下载前请核对版本标签。需要与手册完全一致的版本时，请[从源码构建](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development-zh-CN)。

## Choose a task · 选择操作

| English | 简体中文 |
| --- | --- |
| **Encode** · Add images or videos, choose an output folder and enter your note. Use **Open output folder** after a successful export. | **编码水印** · 添加图片或视频，选择输出文件夹，输入水印文本。导出成功后点击**打开输出目录**。 |
| **Decode** · Add the marked copy and its key or password. Read the recovered text and inspect the integrity result separately. | **解码检测** · 添加带水印的成品，提供配套密钥或密码。分别查看提取的文字与完整性结果。 |
| **Unknown image scan** · Check an image for public watermark headers and metadata without a key. The private note stays encrypted. | **未知图片扫描** · 无需密钥即可检查图片中的公开水印头与元数据线索。水印正文仍保持加密。 |

**Working with video?** Open **Diagnostics** beside the language switcher. Check the [FFmpeg paths and hashes](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Features#check-the-video-tools) for your installed architecture.

**准备处理视频？** 点击页头语言切换旁的**诊断**，按照应用的目标架构[核对 FFmpeg 路径和摘要](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Features-zh-CN#检查视频工具)。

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
| Get help · 支持与开发 | [Troubleshooting](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ)<br>[Development and releases](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development) | [常见问题](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ-zh-CN)<br>[开发与发布](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development-zh-CN) |

---

[Website · 官网](https://selfemo.github.io/privacy_watermark_codec/)　·　[Source · 源码](https://github.com/SELFEMO/privacy_watermark_codec/tree/08f299e664242e516c166a8a89eb8cdde358ad1b)　·　[Releases · 下载](https://github.com/SELFEMO/privacy_watermark_codec/releases)　·　[Issues · 反馈](https://github.com/SELFEMO/privacy_watermark_codec/issues)
