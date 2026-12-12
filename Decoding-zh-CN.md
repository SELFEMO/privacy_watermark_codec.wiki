[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding)  ·  **简体中文**

# 解码与恢复

拿到水印图片或视频，并有权读取正文时，使用**解码检测**。原图和证据清单可留作后续比对，读取正文时无需提供。

## 批量读取

1. 在**选择已加水印图片或视频**中添加成品。保留收到的文件原样。
2. **每次使用一种凭据**。可选一份共享密钥、同时多选独立密钥，或输入原来的模式 C 密码。切换方式前清空另一个输入项。
3. 点击**开始解码与检测**。结果按单项处理进度陆续出现，展开目标文件的**检测详情**。
4. 查看正文，再读完整性标签。视频还要比较有效帧、声明总帧和时间轴异常。部分恢复的视频也可能读出文字。

```mermaid
flowchart TD
  A["水印副本和对应凭据"] --> B["标准恢复"]
  B --> C{"返回结果"}
  C -->|认证通过| D["读取正文，单独判读画面变化"]
  C -->|密钥不匹配| E["核对密钥或密码"]
  C -->|读取失败| F["检查媒体文件"]
  C -->|超时、无有效头或正文损坏| G["对该项尝试深入恢复"]
  G --> H{"认证通过吗？"}
  H -->|是| D
  H -->|否| I["索取改动更少的副本"]
```

## 什么时候值得重试

遇到超时、找不到有效水印头或正文损坏时，结果项会提供**深入恢复（最多 60 秒）**。它用当前凭据单独重试这一项，并在原位置更新结果。标准搜索预算为 10 秒。这些时间不涵盖所有文件读写与视频处理步骤。视频的失败帧共享整段视频的恢复预算。

遇到旋转或重压缩的副本，先直接读取收到的文件。需要时先做深入恢复，避免再次编辑。如果用同一把密钥能读归档 PNG，却读不了转发件，请索取更早的一份导出文件。

密钥不匹配时应核对凭据。文件读取失败时应先拿到可读副本。正文没有通过认证时，不能将其当作可信文字。

---

**相关章节**  ·  [密钥与密码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management-zh-CN)  ·  [篡改检测与判读](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection-zh-CN)  ·  [恢复能力与边界](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness-zh-CN)  ·  [常见问题](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
