[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/How-It-Works)  ·  **简体中文**  ·  [v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · `bea1e6d`](https://github.com/SELFEMO/privacy_watermark_codec/tree/bea1e6d0b7db7351ad60f065514a369a3fb55f45)

# 技术原理

在「解码检测」页选择水印成品，提供匹配的 `.key` 文件或模式 C 密码即可。成品像素中带有同步信息和加密正文，提取文字无需原图或证据清单。建议保留原图以复核画面变化，并保留[证据清单](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence-zh-CN)以比对文件摘要。

## 从一位信息看写入过程

1. **描述原图。** 编码器先计算感知指纹。全局与分区特征供解码器在对齐后比较内容。正文和附带信息需要放入可用图块中。容量不足时，可缩短正文或换用尺寸更大的原图。
2. **保护正文。** PBKDF2-HMAC-SHA256 根据秘密材料和盐值派生密钥，新密钥默认迭代 210,000 次。ChaCha20-Poly1305 加密载荷并生成认证标签。公开头携带盐值、原始尺寸、强度、载荷长度等信息。
3. **分散写入。** BCH 通过冗余位纠正部分错误。交织将相邻区域的损失分散到多个码字中，降低一次裁剪抹掉完整码字的概率。丢失过多时仍可能无法恢复。
4. **调整亮度。** 编码器在 8 × 8 像素块上做三级 Haar 离散小波变换（DWT），计算粗尺度下不同方向细节的差值。量化索引调制（QIM）为 0 和 1 各准备一组允许值，将差值推向目标集合。解码时判断观测值更接近哪一组。
5. **检查成品。** 图片的 RGB PSNR 必须严格高于 40 dB，详见[画质门槛](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters-zh-CN)。新编码的视频还会在每帧中写入片段标识、帧位置与总帧数。应用会[回读封装后的成品](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/src/video.rs)，逐帧核对时间、正文认证、帧身份与画质。最低一帧的 PSNR 也必须高于 40 dB。

## 恢复时如何做出判断

解码器先尝试当前方向。8 × 8 的网格有 64 种可能的像素偏移，分散采样用于排列候选顺序。完整水印头须通过 CRC 校验。解码器按头部信息对齐图块，汇总多个分区的观测值，纠错并核验受保护的正文。

「未知图片扫描」可根据水印头提示图片可能含有本项目水印。要读取文字，需在「解码检测」页提供匹配的凭据。只有载荷校验和认证解密都通过，才会显示文字。[画面判断](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection-zh-CN)还要考虑几何变化和指纹差异。例如，裁剪后的图片可能读出原有文字，同时显示「检测到修改」。

## 新旧文件如何读取

桌面编码器使用交织 Haar 配置（2）。新成品建议使用当前版本读取。早期一级 Haar（0）、金字塔（1）和历史 DCT 文件仍可用原凭据解码，无需手动选择格式。旧软件可能读不出新成品。实验性导频同步（3）在桌面编码中未启用，原因见[恢复能力与边界](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness-zh-CN)。

代码入口见 [Rust 水印核心](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/crates/watermark-core/src/watermark.rs)和[项目结构说明](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/PROJECT_OVERVIEW.md)。

---

**相关章节**  ·  [参数与画质](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters-zh-CN)  ·  [恢复能力与边界](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness-zh-CN)  ·  [开发与发布](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
