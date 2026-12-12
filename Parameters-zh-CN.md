[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters)  ·  **简体中文**

# 参数与画质

先用短编号和默认参数写一份参考成品，每次只改一个选项。强度影响写入后的像素，并行度影响本机同时处理多少工作。

| 参数 | 默认值 | 可选范围 | 生效位置 |
| --- | --- | --- | --- |
| 嵌入强度 | 8 | 3–20，步长 1 | **编码水印 → 高级设置** |
| 视频编码并行度 | 1 | 1–8 | 抽帧后的水印嵌入 |
| 视频解码并行度 | 1 | 1–8 | 本机逐帧检测，与发送端无关 |
| 恢复搜索 | 标准 | 标准 10 秒，深入 60 秒 | **解码检测**中符合条件的失败项 |

对应输入包含视频时才会显示视频滑条。笔记本可从 1 开始，磁盘读写顺畅且 CPU 仍有余量时尝试 2。如果出现频繁换页或磁盘争用，请调低并行度。实际工作线程数可能低于设定值。

## 读懂画质门槛

RGB PSNR 比较原始像素和嵌入后的像素。对 8 位 RGB 图像，MSE 是所有红、绿、蓝通道样本差值平方的平均数。

$$
\mathrm{PSNR}=10\log_{10}\left(\frac{255^2}{\mathrm{MSE}}\right)\ \mathrm{dB}
$$

未经取整的实际值必须**严格大于 40 dB**。界面显示 40.00 dB 可能经过四舍五入。视频由最差帧决定是否过关。PSNR 衡量写入引起的变化，不能用来推算恢复概率或证明作品归属。

画质不达标时，编码器可按步长 1 降低强度重试，图片降至 3，视频帧降至 4。视频初始值若选 3，仍从 3 开始，不会提高到 4。增强信号可能提高抗压缩能力，也会增加画面变化。

## 该调整容量还是画质？

- **容量不足**表示受保护的载荷放不下。可把一段说明换成短项目编号。文字的 UTF-8 字节数不同，认证和纠错也占空间，因此没有通用的字符上限。
- **PSNR 偏低**表示像素变化过大。降低请求强度、缩短文字或更换素材。
- **视频检测慢**可调整本机并行度。更改发送端的嵌入强度不会让现有视频读得更快。

---

**相关章节**  ·  [图片编码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Image-Encoding-zh-CN)  ·  [视频编码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Video-Encoding-zh-CN)  ·  [恢复能力与边界](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
