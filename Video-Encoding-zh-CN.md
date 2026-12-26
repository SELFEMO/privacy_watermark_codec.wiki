[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Video-Encoding)  ·  **简体中文**  ·  [正式版 v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 待发布 · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# 视频编码

视频逐帧写入正文、片段标识和帧位置。先用一段短片试读，成品 MP4 可能明显大于源文件。

## 开始前

1. 打开**诊断**，确认显示**运行时可用**。应用在处理本地视频前会校验内置的 `ffmpeg` 和 `ffprobe`，断网后仍可使用，无需另装 FFmpeg。可查看[工具版本和路径](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg-zh-CN)，或按[常见问题](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ-zh-CN#视频与-ffmpeg)排查校验失败。
2. 可选 MP4、MOV、MKV、AVI、WebM。抽出的每帧须符合[图片编码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Image-Encoding-zh-CN)的尺寸和容量要求。编解码时单个视频累计最多 **16,588,800,000 像素**。分辨率固定时按宽 × 高 × 帧数计算，相当于 1920 × 1080 的 8,000 帧，或 3840 × 2160 的 2,000 帧。超限时缩短片段或降低分辨率。
3. 工作盘要能容纳抽取的源帧、写入水印的帧和成品回读帧。另为目标目录中的 MP4 预留空间。两者可能位于不同磁盘。

## 给短片写入水印

1. 在 **编码水印** 中加入 `demo.mov`，选择输出目录，输入 `Training / Session 04`，选择模式 A。
2. 展开 **高级设置**，首次使用可保留强度 **8** 和 **视频编码并行度** **1**。并行度范围为 1–8，只影响抽帧后的嵌入。
3. 点击 **开始编码**。封装后还需等待逐帧回读。点击 **取消任务** 会保留此前已完成的文件。
4. 成功后点击 **打开输出目录**，进入下列子目录。归档三份文件，交付时单独发送 MP4。

```text
demo_watermarked/
├── demo_watermarked.mp4
├── demo.key
└── demo_evidence_manifest.json
```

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

应用取第一路非封面视频流，以 `libx264rgb` 和 CRF 0 无损保存已写入水印的 RGB 帧。嵌入本身会改变像素。封装时复制可用音轨，不带入字幕或其他视频流。

应用逐帧核对显示时间戳，并检查末帧时长，以保留可变帧率。帧数、正文认证、片段标识和帧位置都须通过检查。每一帧成品解码后与对应源帧相比，RGB PSNR 都必须严格高于 40 dB。查看结果中的帧数、最差帧编号和最低 PSNR。

**常见问题**

- **嵌入完成后封装失败。** 软件会复制可选音轨。检查源音轨能否封装到 MP4，可用一段兼容的短片对照定位。
- **播放器打开后黑屏。** 先换支持 RGB H.264 的播放器。保留水印 MP4 原件，避免为了查看而转码覆盖。
- **重新导出的视频只能部分恢复。** 先解码归档副本，再按[篡改检测与判读](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection-zh-CN)比较认证帧数与异常区间。

---

**相关章节**  ·  [参数与画质](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters-zh-CN)  ·  [解码与恢复](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)  ·  [篡改检测与判读](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection-zh-CN)  ·  [隐私与存储](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
