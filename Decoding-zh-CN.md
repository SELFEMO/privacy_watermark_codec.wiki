[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding)  ·  **简体中文**  ·  [正式版 v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 待发布 · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# 解码与恢复

在 **解码检测** 中提供带水印的成品和对应凭据即可读取正文。无需原图或证据清单。保留收到的文件原样，避免另存、截图或再次转码。

## 批量读取

1. 点击 **选择带水印的媒体** 或拖入文件夹。支持 PNG、JPG、JPEG、WebP 和 MP4、MOV、MKV、AVI、WebM。图片每边至少 128 像素，最多 96,000,000 像素。视频的工具要求和总像素限制见[视频编码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Video-Encoding-zh-CN)。
2. 选取或拖放会追加文件并跳过重复路径。展开 **本次导入** 可逐项移除或清空。列表含视频时，可在 **高级设置** 调整 **视频解码并行度**，默认 1，范围 1–8。
3. 点击 **选择密钥文件** 添加一份共享密钥或多份独立密钥，也可输入原来的模式 C 密码。输入密码会清空密钥列表，添加密钥会清空密码。导入密钥时报错请参考[密钥与密码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management-zh-CN)。
4. 点击 **开始解码与检测**。文件处理完就会在 **检测结果** 中按输入位置显示，每页 50 项。重新开始整批解码会重置该列表。

点击 **取消任务** 后，处理停止时会显示 **任务已取消**。已完成的结果会保留，[因取消而中断的图片或视频](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/commands.rs#L976-L1016)不计入失败数。取消单个文件的 **深入恢复** 时，该文件仍显示重试前的结果。

## 读懂结果

结果分为 **成功**、**部分恢复** 和 **失败**。部分恢复表示读出了视频正文，但整段视频未能通过校验。帧缺失、无法认证或顺序异常都可能导致这一结果。进度栏的 **未完全成功** 合计部分恢复和失败。另看文件名旁的完整性标签，正文可读也可能检测到修改。

展开 **检测详情** 查看路径与具体错误。图片可查看持钥校验码、纠正码字、同步配准和疑似篡改分区数量。视频可比较有效帧、实际帧数与声明总帧。时间轴异常最多展开前 8 个区间，其余显示数量。

```mermaid
flowchart TD
  A["水印副本和对应凭据"] --> B["标准恢复"]
  B --> C{"返回结果"}
  C -->|认证通过| D["读取正文，单独判读画面变化"]
  C -->|密钥不匹配| E["核对密钥或密码"]
  C -->|读取失败| F["检查媒体文件"]
  C -->|出现深入恢复按钮| G["对该项尝试深入恢复"]
  G --> H{"认证通过吗？"}
  H -->|是| D
  H -->|否| I["索取改动更少的副本"]
```

## 什么时候值得重试

图片恢复超时、找不到有效水印头或正文损坏时，可点 **深入恢复（最多 60 秒）**。视频恢复超时也可重试。按钮使用当前凭据单独处理该文件，在原位置更新结果。标准几何恢复最多 10 秒。视频中需要重试的帧共享整段恢复时间。文件读写、抽帧等步骤还会额外耗时。

- **密钥无法通过验证** 时，核对密钥所属批次或密码，再开始解码。
- **无法读取媒体** 时，检查文件格式和完整性。图片超限时界面显示实际像素数和上限，尽量索取未经放大的水印成品。
- **旋转、缩放或重压缩后无法恢复** 时，先对收到的文件尝试深入恢复。若同一密钥能读归档 PNG，请索取更早的副本。

---

**相关章节**  ·  [密钥与密码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management-zh-CN)  ·  [篡改检测与判读](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection-zh-CN)  ·  [恢复能力与边界](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness-zh-CN)  ·  [常见问题](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
