[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Image-Encoding)  ·  **简体中文**

# 图片编码

给摄影作品留交付编号时，可以写 `© Studio North · HBR-07`。同一次任务里的文件使用同一段文字。若要给不同收件人写不同编号，请分批编码。

## 准备与写入

1. 保留原件。先选一张原尺寸照片，或准备一组尺寸接近的照片。
2. 在**编码水印**中添加文件，展开列表检查是否误收了子目录，另选一个可写的输出文件夹。
3. 写入简短、非空的文字。需要分开授权选**独立密钥**，整批归档选**共享密钥**，希望凭密码读取选**自定义密码**。
4. 首次使用可保留**高级设置**默认值。点击**开始编码**，逐项查看结果和失败原因。

```mermaid
flowchart TD
  A["原图、文字与凭据"] --> B["计算指纹并加密"]
  B --> C{"容量足够容纳受保护的正文吗？"}
  C -->|否| D["缩短文字或改用更大的原图"]
  C -->|是| E["嵌入并计算 RGB PSNR"]
  E -->|高于 40 dB| F["写出 PNG 并记录结果"]
  E -->|不高于 40 dB| G{"还能降低强度吗？"}
  G -->|能| E
  G -->|不能| H["报告此项失败"]
```

## 找到对应文件

按顺序加入 `pier.jpg` 和 `tide.jpg`。模式 A 分别创建 `pier_watermarked/` 与 `tide_watermarked/`，每个目录包含 PNG、各自的密钥和清单。模式 B 将两张照片放在一个带时间的目录里。

```text
watermarked_batch_YYYYMMDD_HHMMSS/
├── pier_1_watermarked.png
├── tide_2_watermarked.png
├── shared.key
└── batch_evidence_manifest.json
```

序号对应导入顺序。特殊字符可能替换为下划线，已有同名目录时实际路径也会变化。请以软件显示的路径为准。交付前用预期的凭据试读一张输出图。

**只有一张失败怎么办？** 保留成功项，单独重试失败的原图。同样一段文字能写进大图，在小图上可能要缩短。若提示画质不达标，见[参数与画质](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters-zh-CN)。

---

**相关章节**  ·  [密钥与密码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management-zh-CN)  ·  [参数与画质](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters-zh-CN)  ·  [解码与恢复](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)  ·  [证据清单](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
