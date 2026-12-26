[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Scanning)  ·  **简体中文**  ·  [正式版 v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 待发布 · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# 未知图片扫描

只有图片、没有密钥时，打开 **未知图片扫描**。它会探测本程序的公开水印头，并单独查找文件中可读的关键词。扫描不会解密正文。

## 检查收到的文件

1. 保留收到的原文件。截图或经编辑器另存可能丢失元数据，也会改变水印信号。
2. 点击 **选择未知来源图片**，或拖入图片、文件夹。支持 PNG、JPG、JPEG、WebP、BMP、TIF、TIFF，不处理视频。每个文件最多 **80,000,000 字节**，图片最多 **96,000,000 像素**。任一边短于 128 像素时跳过公开头探测，仍会查找关键词。
3. 再次选择或拖入会追加并跳过重复路径。展开 **本次导入** 可移除单项或 **清除导入**。点击 **扫描隐私水印** 开始。Windows 图片右键菜单中的 **无密钥扫描** 会替换扫描列表并自动开始。
4. 在 **扫描反馈** 查看结果，每页 50 项。要提前停止，点击全局 **取消任务**。取消后会显示已处理项数和对应结果。下一次扫描会重置反馈列表。

```mermaid
flowchart TD
  A["图片"] --> B["探测公开水印头"]
  A --> C["查找可读的元数据标记"]
  B --> D{"公开头有效吗？"}
  D -->|是| E["报告结构，读取正文需凭据"]
  D -->|否| F["本次未发现有效头"]
  C --> G["单独列出关键词与上下文"]
```

## 如何判断结果

| 界面提示 | 含义与下一步 |
| --- | --- |
| **发现痕迹** | 检出了公开水印头。可查看算法、盐值、载荷字节数、步长、强度及可用的原始尺寸。正文尚未认证。获得授权和对应凭据后，按[解码与恢复](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)读取。 |
| **未检出** | 本次没有找到有效公开头。仍要查看关键词线索。裁剪、重采样和其他专有方案可能影响检测。 |
| **关键词线索，未经验证** | 最多展示 8 条关键词及上下文，例如 C2PA、SynthID、ComfyUI 或 Stable Diffusion 参数块。需用相应来源验证工具另行核实。 |
| **处理失败** | 先检查文件大小、像素数、实际格式和可读性。像素超限时可查看实际值和上限。失败项没有有效检测结论。 |

例如，一张 JPEG 可以显示 **未检出**，同时列出 Stable Diffusion 参数块。关键词本身无法验证来源签名、确定作者或证明使用了某种生成工具。若片段含提示词或身份信息，请避免公开分享。

---

**相关章节**  ·  [解码与恢复](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)  ·  [篡改检测与判读](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection-zh-CN)  ·  [隐私与存储](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
