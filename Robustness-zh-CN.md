[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness)  ·  **简体中文**

# 恢复能力与边界

最有用的对照是拿同一份凭据先读归档的水印成品，再读编辑过或转发过的副本。这样可以把凭据问题与交付过程中引入的变化区分开。

## 解码器会尝试什么

| 变化 | 可能起作用的机制 | 仍然存在的限制 |
| --- | --- | --- |
| 裁剪、增加边框 | 根据公开头相位、原始尺寸和图块原点搜索对齐 | 被裁掉的像素无法继续提供观测值。 |
| 直角旋转、翻转 | 尝试包含镜像的精确方向 | 后续压缩可能破坏已对齐的图块。 |
| 小角度旋转、缩放 | 估计图块周期、尺度和平移，深入恢复会扩大搜索 | 重采样可能抹掉携带信息的差值。 |
| 带补边的水平剪切 | 直线边界有助于估算剪切量 | 该模型不覆盖一般透视和局部扭曲。 |
| JPEG 导出、局部遮挡 | 分区投票、交织和纠错 | 多次导出或大范围遮挡可能耗尽冗余。 |

## 历史样本说明了什么

下表摘自[历史验证记录](https://github.com/SELFEMO/privacy_watermark_codec/blob/main/VALIDATION.md)，**未针对 1.0.1 重新跑分**。前三行来自同一张照片及其副本，后两行使用另一份 1024 × 768 合成样本。

| 样本 | 正文认证 | 画面判断 |
| --- | --- | --- |
| 未再处理的水印照片 | 通过 | 未发现明显修改 |
| 约 −2.923° 旋转并裁边 | 通过 | 已修改 |
| 约 2° 水平剪切并补白边 | 通过 | 已修改 |
| 合成图转 JPEG，质量 90 | 通过 | 未发现明显修改 |
| 合成图转 JPEG，质量 85 | 通过 | 不确定 |

该组水印照片及八张变换副本都提取出了经过认证的正文。未加水印的 JPG 没有提取出正文。由此无法推导新照片的成功率，也不能确定一个普遍安全的 JPEG 质量值。导频实验在独立样本上未达到恢复目标，因此默认关闭。

## 收到的副本读不出来怎么办

找尽可能早的导出版本，避免再次拉伸或旋转。有入口时可尝试[深入恢复](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)。保留失败文件并记录处理经过。重新写入新水印无法说明旧水印是否可恢复。超时只说明这一次搜索结束。

---

**相关章节**  ·  [解码与恢复](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)  ·  [篡改检测与判读](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection-zh-CN)  ·  [技术原理](https://github.com/SELFEMO/privacy_watermark_codec/wiki/How-It-Works-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
