[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness)  ·  **简体中文**  ·  [正式版 v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 待发布 · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# 恢复能力与边界

用同一份凭据先读归档的水印成品，再读编辑过或转发过的副本。若只有副本失败，可索取尽可能早的导出版本。若两份都失败，先确认归档件确实是水印成品，再核对密钥或密码是否匹配。

## 解码器会尝试什么

| 变化 | 可能起作用的机制 | 仍然存在的限制 |
| --- | --- | --- |
| 裁剪、增加边框 | 根据公开头相位、原始尺寸和图块原点搜索对齐 | 被裁掉的像素无法继续提供观测值。 |
| 直角旋转、翻转 | 尝试包含镜像的精确方向 | 后续压缩可能破坏已对齐的图块。 |
| 小角度旋转、缩放 | 估计图块周期、尺度和平移，深入恢复会扩大搜索 | 重采样可能抹掉携带信息的差值。 |
| 带补边的水平剪切 | 直线边界有助于估算剪切量 | 该模型不覆盖一般透视和局部扭曲。 |
| JPEG 导出、局部遮挡 | 分区投票、交织和纠错 | 多次导出或大范围遮挡可能耗尽冗余。 |

## 历史样本说明了什么

下表摘自[历史验证记录](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/VALIDATION.md)中的 **0.2.12 媒体样本**，不能用作 v2.0.1 或 v2.0.2 的实测结果。前三行来自同一张照片及其副本，后两行使用另一份 1024 × 768 合成样本。

| 样本 | 正文认证 | 画面判断 |
| --- | --- | --- |
| 未再处理的水印照片 | 通过 | 未发现明显修改 |
| 约 −2.923° 旋转并裁边 | 通过 | 已修改 |
| 约 2° 水平剪切并补白边 | 通过 | 已修改 |
| 合成图转 JPEG，质量 90 | 通过 | 未发现明显修改 |
| 合成图转 JPEG，质量 85 | 通过 | 不确定 |

该组水印照片及八张变换副本都提取出了经过认证的正文。未加水印的 JPG 没有提取出正文。由此无法推导新照片的成功率，也不能确定一个普遍安全的 JPEG 质量值。导频实验在独立样本上未达到恢复目标，因此默认关闭。

## 收到的副本读不出来怎么办

1. 在「解码检测」页展开失败项的「检测详情」，查看路径和错误。若凭据验证失败，先核对密钥或密码。若媒体无法读取，先检查文件和格式。
2. 等当前任务结束，保留解码凭据。恢复超时、未找到有效水印头或正文损坏时，结果中可能出现「深入恢复（最多 60 秒）」。点击后[仅重试这一项](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src/useMediaTasks.ts)，新结果会更新到原位置。若要留存首次错误，请在重试前记录。
3. 若仍然失败，保留收到的文件和处理记录，另找较早的副本尝试，避免再次拉伸、旋转或写入水印。

[图片标准恢复](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/crates/watermark-core/src/recovery.rs)每张最多 10 秒，深入恢复每张最多 60 秒。[视频](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/video.rs)首轮逐帧检查结束后，需要重新配准的失败帧共享整段视频的 10 秒或 60 秒搜索时间。抽帧、首轮检查等另需时间。部分帧读出文字时，视频可能显示「部分恢复」。若超时且未读出文字，视频也可能出现深入恢复按钮。

候选用尽时搜索可提前结束。超时说明本次搜索达到时限。两种结果都无法证明文件从未带过水印。完整操作见[解码与恢复](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)。

---

**相关章节**  ·  [解码与恢复](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)  ·  [篡改检测与判读](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection-zh-CN)  ·  [技术原理](https://github.com/SELFEMO/privacy_watermark_codec/wiki/How-It-Works-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
