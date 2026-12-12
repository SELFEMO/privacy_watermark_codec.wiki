[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started)  ·  **简体中文**

# 快速开始

先用一张照片的副本完成“写入 → 读回”，再处理整批作品。目标是仅凭成品和密钥，读出你写进照片的交付编号。

**准备**　[安装桌面应用](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation-zh-CN)，选一张有一定纹理的原尺寸照片，命名为 `harbor.jpg`，再准备一个可写的空文件夹。很小的图标可能放不下水印。

## 1. 给照片写入交付编号

1. 打开**编码水印**，把 `harbor.jpg` 拖到**选择图片或视频**区域。在**选择输出文件夹**中指定空目录。
2. 在**水印文本**中输入 `Studio North / Harbor / Proof 07`。这就是以后要读回的内容。
3. 保持**模式 A · 独立密钥**和默认强度 **8**，点击**开始编码**。
4. 检查该文件的处理结果。首次写入空目录时，示例文件结构如下。

```text
harbor_watermarked/
├── harbor_watermarked.png
├── harbor.key
└── harbor_evidence_manifest.json
```

PNG 是交付成品，密钥用来读取正文，清单记录文件摘要。原始照片也要保留。

## 2. 读回水印

打开**解码检测**，添加 `harbor_watermarked.png`，选择 `harbor.key`，点击**开始解码与检测**。将提取的文字与刚才输入的编号逐字比较。解码时无需提供 `harbor.jpg`。

展开**检测详情**，单独查看画面完整性结论。图片经过编辑后仍可能读出文字，判读方法见[篡改检测与判读](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection-zh-CN)。

## 3. 决定交付哪些文件

对方只需看图时，单独发送 PNG。需要授权对方读取正文时，通过独立的可信渠道传递密钥。聊天软件或编辑器可能重压缩图片，请先保留一份未经转换的成品。

**第一次没有成功时**，先核对选中的是否为输出 PNG 和配套密钥。若提示容量不足，换大图或缩短文字。手里只有一张来历不明的图片时，从[未知图片扫描](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Scanning-zh-CN)开始。

---

**相关章节**  ·  [安装与卸载](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation-zh-CN)  ·  [图片编码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Image-Encoding-zh-CN)  ·  [解码与恢复](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)  ·  [密钥与密码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
