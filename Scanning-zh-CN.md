[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Scanning)  ·  **简体中文**

# 未知图片扫描

如果只有图片、没有密钥，**未知图片扫描**可以帮你判断下一步该查什么。它探测公开结构和可读线索，不解密私密正文。

## 检查收到的文件

1. 保留收到的原文件。截图或经编辑器另存可能清除元数据，也会改变水印信号。
2. 在**未知图片扫描**中选择图片或拖入文件夹。这个页签不处理视频。
3. 点击**扫描隐私水印**，先看总提示，再逐条查看**扫描反馈**。

```mermaid
flowchart TD
  A["图片"] --> B["探测公开水印头"]
  A --> C["查找可读的元数据标记"]
  B --> D{"公开头有效吗？"}
  D -->|是| E["报告结构，读取正文需凭据"]
  D -->|否| F["本次未发现有效头"]
  C --> G["单独列出关键词与上下文"]
```

| 发现 | 怎么理解，下一步做什么 |
| --- | --- |
| 公开水印头 | 可能包含算法、盐值、载荷大小和图像尺寸。获得发送者授权和凭据后进入[解码与恢复](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)。 |
| 关键词线索 | 检查到 C2PA、SynthID 或 Stable Diffusion 等字符串。阅读上下文，再用相应的来源验证工具核实。 |
| 未检出公开头 | 仍要看线索列表。重采样、裁剪、其他方案和专有信号都会限制本次探测。 |
| 扫描失败 | 检查格式、大小和文件可读性。扫描失败不能得出水印是否存在的结论。 |

例如，一张 JPEG 可能带有生成参数块，同时总提示显示未检出公开头。仅凭关键词无法验证来源签名，也不能认定作者或生成方式。若上下文包含提示词或身份信息，请避免公开分享。

---

**相关章节**  ·  [解码与恢复](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)  ·  [篡改检测与判读](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection-zh-CN)  ·  [隐私与存储](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
