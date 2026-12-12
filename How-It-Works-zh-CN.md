[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/How-It-Works)  ·  **简体中文**

# 技术原理

解码时无需原图，因为水印成品的像素中同时携带了同步信息和加密载荷，解码凭据提供秘密材料。若日后要复核画面变化，仍应保留原图作为对照。

## 从一位信息看写入过程

1. **描述原图。** 编码器先计算感知指纹。全局与分区特征供解码器在对齐后比较内容。载荷表示需要适应可用图块的容量。
2. **保护正文。** PBKDF2-HMAC-SHA256 根据秘密材料和盐值派生密钥，新密钥默认迭代 210,000 次。ChaCha20-Poly1305 加密载荷并生成认证标签。公开头携带盐值、原始尺寸、强度、载荷长度等信息。
3. **分散写入。** BCH 通过冗余位纠正部分错误。交织将相邻区域的损失分散到多个码字中，降低一次裁剪抹掉完整码字的概率。丢失过多时仍可能无法恢复。
4. **调整亮度。** 编码器在 8 × 8 像素块上做三级 Haar 离散小波变换（DWT），计算粗尺度下不同方向细节的差值。量化索引调制（QIM）为 0 和 1 各准备一组允许值，将差值推向目标集合。解码时判断观测值更接近哪一组。
5. **检查成品。** 重建的 RGB 像素必须通过[画质门槛](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters-zh-CN)。视频在写入前还会加入片段身份、帧位置和总帧数，封装后再回读成品。

## 恢复时如何做出判断

解码器先尝试当前方向。8 × 8 的网格有 64 种可能的像素偏移，分散采样用于排列候选顺序。完整水印头须通过 CRC 校验。解码器按头部信息对齐图块，汇总多个分区的观测值，纠错并核验受保护的正文。

同步得分高的候选会进入后续检查。只有载荷校验和认证解密都通过，才会返回文字。随后进行内容比较，判断对齐后的画面与写入时的参考特征是否相近。

## 新旧文件如何读取

当前编码器默认使用交织 Haar 配置（2）。解码器仍支持早期一级 Haar（0）、金字塔（1）和历史 DCT 格式。旧软件可能读不出新编码的文件。实验性导频同步（3）在桌面编码中默认关闭，原因见[恢复能力与边界](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness-zh-CN)。

代码入口见 [Rust 核心](https://github.com/SELFEMO/privacy_watermark_codec/tree/main/crates/watermark-core/src) 和[项目结构说明](https://github.com/SELFEMO/privacy_watermark_codec/blob/main/PROJECT_OVERVIEW.md)。

---

**相关章节**  ·  [参数与画质](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters-zh-CN)  ·  [恢复能力与边界](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness-zh-CN)  ·  [开发与发布](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
