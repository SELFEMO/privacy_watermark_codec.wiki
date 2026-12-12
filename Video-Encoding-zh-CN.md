[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Video-Encoding)  ·  **简体中文**

# 视频编码

需要让每帧都带有文字和片中位置时，使用视频编码。长录像建议先取一段短片试用，成品体积可能明显大于源文件。

## 开始前

打开 **FFmpeg 信息**，点击**重新检测**，确认内置 `ffmpeg`、`ffprobe` 均可用且摘要匹配。工作盘要能存放临时 RGB 帧，目标盘要能存放成品 MP4，两者可能位于不同磁盘。

## 给短片写入水印

1. 在**编码水印**中加入 `demo.mov`，选择输出目录，输入 `Training / Session 04`，选择模式 A。
2. 展开**高级设置**，先将**视频编码并行度**保持为 1。该参数作用于抽帧后的嵌入阶段。
3. 点击**开始编码**。即使视频已经封装，也要等待成品回读结束。
4. 归档时保留 `demo_watermarked.mp4`、`demo.key` 和 `demo_evidence_manifest.json`。交付时单独发送 MP4。

```mermaid
flowchart TD
  A["探测各帧时间戳与持续时间"] --> B["依序提取 RGB 帧"]
  B --> C["逐帧嵌入正文、片段身份与帧位置"]
  C --> D["封装无损 RGB H.264 并复制可选音轨"]
  D --> E["逐帧回读成品 MP4"]
  E --> F{"帧数、时间、认证和 RGB 画质都达标吗？"}
  F -->|是| G["提交成品并报告最差帧"]
  F -->|否| H["该项失败，按提示定位出错阶段"]
```

## 怎样看待回读结果

逐帧时间戳用于保留可变帧率。编码器以 `libx264rgb` 和 CRF 0 无损保存**已经写入水印**的 RGB 帧，嵌入过程本身会改变像素。每一帧成品解码后与对应源帧相比都必须高于 40 dB。重点查看最低值及其帧号。

**常见问题**

- **嵌入完成后封装失败。** 软件会复制可选音轨。检查源音轨能否封装到 MP4，可用一段兼容的短片对照定位。
- **播放器打开后黑屏。** 先换支持 RGB H.264 的播放器。保留水印 MP4 原件，避免为了查看而转码覆盖。
- **重新导出的视频只能部分恢复。** 先解码归档副本，再按[篡改检测与判读](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection-zh-CN)比较认证帧数与异常区间。

---

**相关章节**  ·  [参数与画质](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters-zh-CN)  ·  [解码与恢复](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)  ·  [篡改检测与判读](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection-zh-CN)  ·  [隐私与存储](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
