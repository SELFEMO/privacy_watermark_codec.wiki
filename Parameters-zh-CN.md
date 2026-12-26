[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters)  ·  **简体中文**  ·  [正式版 v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 待发布 · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# 参数与画质

先用短编号和默认参数写一份参考成品，每次只改一个选项。强度影响写入后的像素，并行度决定本机同时处理多少帧。

| 参数 | 初始值 | 范围 | 位置和用途 |
| --- | --- | --- | --- |
| 水印文本 | 空 | 最多 800 个 Unicode 标量值，不能全为空白 | **编码水印 → 内容与密钥**，整批共用 |
| 密钥模式 | A · 独立密钥 | A、B、C | 模式 C 密码至少 12 个 Unicode 标量值，默认勾选 **生成 .key 文件** |
| 嵌入强度 | 8 | 3–20，步长 1 | **编码水印 → 高级设置**，图片和视频通用 |
| 视频编码并行度 | 1 | 1–8，步长 1 | **编码水印 → 高级设置**，用于抽帧后的嵌入 |
| 视频解码并行度 | 1 | 1–8，步长 1 | **解码检测 → 高级设置**，用于本机逐帧检测 |
| 几何恢复 | 标准 | 标准最多 10 秒，深入最多 60 秒 | 可重试的失败项提供 **深入恢复** 按钮 |

输入框按 Unicode 标量值计数。例如 `水` 和 `🌊` 各计 1，组合表情可能占多个。超过 800 的文本会被截断。这个输入上限不保证每张图片都能容纳这么多文字。

对应列表包含视频时才显示视频滑条。并行度受可用 CPU 数限制，不写入水印。先用 1，磁盘顺畅且 CPU 仍有余量时尝试 2。若出现频繁换页或磁盘争用，请调低。几何恢复时间不含全部读写、抽帧和初次检测，视频中需要重试的帧共享整段恢复时间。

## 读懂画质门槛

对 8 位 RGB 图像，MSE 是原图与成品之间所有红、绿、蓝通道样本差值平方的平均数。

$$
\mathrm{PSNR}=10\log_{10}\left(\frac{255^2}{\mathrm{MSE}}\right)\ \mathrm{dB}
$$

未经取整的实际值必须**严格大于 40 dB**。通过的结果也可能四舍五入显示为 40.00 dB。视频由回读成品中最差的一帧决定是否过关。PSNR 衡量像素变化，不能推算恢复概率或证明作品归属。

嵌入时画质不达标，编码器每次降低 1 级重试。图片最低降到 **3**，视频帧最低降到 **4**。如果手动选了 3，视频也按 3 开始，不会自动升至 4。增强信号可能提高抗压缩能力，也会增加画面变化。

## 怎么调整

- **容量不足** 时把长段文字换成短编号，或换用更大的原图。相同字符数的文字可能占用不同的 UTF-8 字节数，认证和纠错也需要空间。
- **PSNR 偏低** 时降低强度、缩短文字或更换素材。
- **视频检测慢** 时调整本机解码并行度。无需重新编码。

---

**相关章节**  ·  [图片编码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Image-Encoding-zh-CN)  ·  [视频编码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Video-Encoding-zh-CN)  ·  [恢复能力与边界](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
