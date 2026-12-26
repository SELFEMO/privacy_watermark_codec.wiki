[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started)  ·  **简体中文**  ·  [正式版 v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 待发布 · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# 快速开始

首次使用可下载 [v2.0.1 正式安装包](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)，按[安装指南](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation-zh-CN)操作。下面的步骤也适用于[从源码构建的 v2.0.2](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development-zh-CN)。处理视频前可先[确认内置工具版本](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg-zh-CN)。

先用一张原尺寸照片 `harbor.jpg` 和一个可写的空文件夹试一次。目标是只凭成品和密钥读回交付编号。

## 1. 给照片写入交付编号

1. 打开 **编码水印**。已有其他文件时，先展开 **本次导入**，点击 **清除导入**。把照片拖到 **选择图片或视频**。
2. 把空文件夹拖到 **选择输出文件夹**。在 **水印文本** 中输入 `Studio North / Harbor / Proof 07`。
3. 保持 **模式 A · 独立密钥** 和默认强度 **8**，点击 **开始编码**。
4. 成功后点击 **打开输出目录**。在所选目录中打开 `harbor_watermarked/`。

```text
harbor_watermarked/
├── harbor_watermarked.png
├── harbor.key
└── harbor_evidence_manifest.json
```

PNG 用于交付，密钥用于解码，证据清单记录文件摘要。请一并归档，并另存原图。

## 2. 读回水印

在 **解码检测** 中把 `harbor_watermarked.png` 拖到 **选择带水印的媒体**，把 `harbor.key` 拖到 **选择密钥文件**，点击 **开始解码与检测**。无需提供原图或清单。将结果中的文字与刚才输入的编号逐字比较。

文件名旁显示完整性结论。展开 **检测详情** 查看持钥校验码和纠正码字数。即使能读出正文，画面也可能经过编辑，详见[篡改检测与判读](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection-zh-CN)。

## 3. 交付副本

如果对方只需查看照片，单独发送 PNG 即可。授权他人读取水印时，请通过另一条可信渠道发送密钥。保留未经聊天软件或编辑器重压缩的成品。

首次尝试失败时，先检查 PNG 和密钥是否来自同一子目录。若提示容量不足，缩短文字或改用更大的原图。只有图片、没有凭据时，可先做[未知图片扫描](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Scanning-zh-CN)。

---

**相关章节**  ·  [安装与卸载](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation-zh-CN)  ·  [图片编码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Image-Encoding-zh-CN)  ·  [解码与恢复](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)  ·  [密钥与密码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
