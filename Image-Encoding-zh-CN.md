[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Image-Encoding)  ·  **简体中文**  ·  [正式版 v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 待发布 · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# 图片编码

同一次任务里的文件使用同一段文字，例如 `© Studio North · HBR-07`。要给不同收件人写入不同编号，请分批编码。

## 准备与写入

1. 保留原件。可选 PNG、JPG、JPEG、WebP、BMP、TIF、TIFF。每边须在 256 至 65,535 像素之间，总像素数不超过 64,000,000。达到尺寸下限也可能容量不足。
2. 在 **编码水印 → 选择图片或视频** 中多选或拖入文件夹。新文件会追加，重复路径会跳过。展开 **本次导入** 核对列表，再 **选择输出文件夹**，指定一个单独的可写目录。
3. 输入 **水印文本**。不能全为空白，输入框最多保留 800 个 Unicode 标量值。首次使用建议写短编号。
4. 按文件分开授权选 **模式 A · 独立密钥**，整批归档选 **模式 B · 共享密钥**，希望凭密码读取选 **模式 C · 自定义密码**。
5. 首次使用可保留 **高级设置** 中的强度 **8**。点击 **开始编码**，逐项查看输出路径、PSNR 或失败原因。

```mermaid
flowchart TD
  A["原图、文字与凭据"] --> B["生成持钥校验码并加密"]
  B --> C{"容量足够容纳受保护的正文吗？"}
  C -->|否| D["缩短文字或改用更大的原图"]
  C -->|是| E["嵌入并计算 RGB PSNR"]
  E -->|高于 40 dB| F["写出 PNG 并记录结果"]
  E -->|不高于 40 dB| G{"还能降低强度吗？"}
  G -->|能| E
  G -->|不能| H["报告此项失败"]
```

## 找到对应文件

只要一项成功，就能点击 **打开输出目录**。按顺序加入 `pier.jpg` 和 `tide.jpg` 时，打开的位置取决于模式。

- **模式 A** 打开所选目录。进入 `pier_watermarked/` 可见 `pier_watermarked.png`、`pier.key` 和 `pier_evidence_manifest.json`。另一张照片有自己的 `tide_watermarked/`。
- **模式 B** 直接打开本批次的子目录。两张都成功时，目录结构如下。

```text
watermarked_batch_YYYYMMDD_HHMMSS/
├── pier_1_watermarked.png
├── tide_2_watermarked.png
├── shared.key
└── batch_evidence_manifest.json
```

- **模式 C** 打开 `custom_batch_YYYYMMDD_HHMMSS/`。图片编号和批次清单与模式 B 相同。导出密钥时文件名为 `custom.key`。

序号从 1 开始，按导入位置分配。文件名中的空格等字符会替换为下划线。遇到同名目录会另建带 `_1`、`_2` 等后缀的目录。交付前请按界面显示的路径找到成品，用对应凭据试读。

## 处理未完成的批次

单张失败后应用继续处理后续图片。取消后已完成的文件保留。模式 B 和 C 有成功项时会尝试为这些文件写入批次清单。若清单写入失败，已完成的图片和已导出的密钥仍保留，结果区会单独提示。

只重试失败或未处理的原图。容量不足时缩短文字或换大图，画质不达标时参考[参数与画质](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters-zh-CN)。

---

**相关章节**  ·  [密钥与密码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management-zh-CN)  ·  [参数与画质](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters-zh-CN)  ·  [解码与恢复](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)  ·  [证据清单](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
