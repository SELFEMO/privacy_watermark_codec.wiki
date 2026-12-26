[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection)  ·  **简体中文**  ·  [正式版 v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 待发布 · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# 篡改检测与判读

裁剪后的图片仍可能读出经过认证的正文，同时画面指纹也可能发生变化。复核时分别记录**读出的文字、检测到的画面变化，以及收到的文件与归档件是否逐字节一致**。

```mermaid
flowchart TD
  A["解码收到的副本"] --> B{"有通过认证的正文吗？"}
  B -->|否| C["检查凭据与恢复边界"]
  B -->|是| D["记录读出的文字"]
  D --> E["检查指纹与配准结果"]
  E --> F{"是视频吗？"}
  F -->|是| G["检查有效帧覆盖和时间轴区间"]
  F -->|否| H["用看图软件对照原图与副本"]
  A --> I["如有可信清单，另行比对 SHA-256"]
```

## 判读图片

在「解码检测」页查看文件名旁的判断，再展开「检测详情」。若「同步配准」提示旋转、镜像或剪切，在外部看图软件中对照原图和副本时要考虑这些变化。

| 界面标签 | 如何使用 |
| --- | --- |
| 未发现明显篡改 | 当前灵敏度下没有明显变化。即使画面相似，重新编码也可能改变文件摘要。 |
| 存在可疑变化 | 结论仍不确定。平滑渐变和亮度近似的区域可能因量化而变化，建议找处理更少的副本对照。 |
| 检测到修改 | 检出了变化或几何变换。检查裁剪、覆盖和方向变化，仅凭这个标签无法推断修改意图。 |

[检测详情](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src/components/DecodePanel.vue)在有「疑似篡改分区」时只显示数量，界面没有区域标注图或原图对照视图。「纠正码字」反映恢复正文时的纠错情况，不能用来统计编辑次数。

界面上标为「持钥校验码」的数值实际是[两份画面指纹的距离](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/crates/watermark-core/src/watermark.rs)。即使距离为零，几何变化或分区差异仍可能触发提示。要核对文件摘要，请使用[证据清单](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence-zh-CN)。

## 判读视频时间轴

先将「有效帧」显示的有效帧数 / 实际帧数与「声明总帧」对照。有帧身份的视频中，同一原始帧重复出现只计一次有效帧。「时间轴异常区间」最多列出前 8 个区间，超出时提示剩余数量。帧号从 1 起算，「实际」指收到的视频中的位置，「原始」指水印记录的位置。可变帧率下，单凭帧号无法确定播放时间。

| 现象 | 以原始帧身份 A、B、C、D 为例 |
| --- | --- |
| 删除 | A、C、D 中缺少 B。 |
| 插入 | A、B、X、C、D 多了一个位置。 |
| 替换 | A、X、C、D 可能在 B 的位置发生替换，需结合前后帧检查。 |
| 重复或错序 | A、B、B、C、D 重复了 B。A、C、B、D 颠倒了两个位置。 |

上表是判读示意。单个不可读帧无法独立证明某种编辑。**原始缺失帧**已包含删除和替换，统计时不要重复相加。即便帧身份还在，画面内容也可能被修改。

「部分恢复」表示读到了文字，但[整段视频的认证](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/video.rs)未通过。例如，有效帧为 `4/4`、声明总帧为 4，仍可能存在错序。反过来，即使所有帧身份都通过认证，画面判断也可能显示「检测到修改」。请分别查看内容修改帧、不确定帧和几何变换帧的数量。

没有帧身份的历史视频在「声明总帧」处显示 `-`。即便现存帧全部通过认证，原始时序仍可能无法判定。

---

**相关章节**  ·  [解码与恢复](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)  ·  [证据清单](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence-zh-CN)  ·  [恢复能力与边界](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
