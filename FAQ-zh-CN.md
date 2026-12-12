[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ)  ·  **简体中文**

# 常见问题

先确定问题发生在哪一步。定位原因前，保留原件、失败副本以及已经成功写出的文件。

## 安装与导入

**找不到适合本机的安装包怎么办？** 查看目标版本实际发布的附件。构建命令或源码压缩包不能说明对应安装包已经上传。Homebrew 找不到 Cask 时，先查看 Tap 中是否已有对应条目。见[安装与卸载](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation-zh-CN)。

**为什么编码能选 TIFF，解码却不能？** 两个页签的选择器范围不同。原件为 TIFF 时，解码请选择写入水印后的 PNG。扩展名清单见[功能与格式](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Features-zh-CN)。

**“图像像素数超过上限”是什么意思？** 用宽度乘高度，与像素上限比较。文件压缩后占用很小，展开后也可能是一张很大的位图。

| 操作 | 当前限制 |
| --- | --- |
| 图片嵌入 | 每边至少 256 像素、最多 65,535 像素，总计不超过 64,000,000 像素。满足尺寸后仍需检查文字容量。 |
| 图片提取 | 每边至少 128 像素，总计不超过 96,000,000 像素 |
| 图片扫描 | 总计不超过 96,000,000 像素，文件不超过 80,000,000 字节 |

写入前可改用尺寸合适的原件。已经带水印的图请先保留收到的原文件，再用副本尝试调整尺寸。

## 编码与读取

**文字很短，为什么也写不进去？** 短文字同样需要头部、指纹、认证和纠错空间。调整强度前先区分具体错误，见[参数与画质](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters-zh-CN)。

**扫描能找回密码吗？** 不能。公开头可以包含盐值，但不会给出解密密钥。请查找归档的配套密钥或密码，见[密钥与密码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management-zh-CN)。

**为什么没有深入恢复按钮？** 超时、未找到有效头或正文损坏时才会出现该入口。凭据错误和文件读取失败需要另行处理，见[解码与恢复](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)。

**文字正确，为什么还提示修改？** 检查裁剪、翻转或局部编辑。画面判读见[篡改检测与判读](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection-zh-CN)，逐字节比对见[证据清单](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence-zh-CN)。

## 视频与性能

**为什么视频在编码完成前就被拒绝？** 像素帧预算按宽 × 高 × 帧数计算，上限为 1920 × 1080 × 8,000。1080p 对应 8,000 帧，3840 × 2160 对应 2,000 帧。按每秒 30 帧估算，分别约为 267 秒和 67 秒。可在嵌入前缩短源视频或降低分辨率。磁盘可用空间还要另行考虑。

**FFmpeg 提示二进制缺失或哈希异常怎么办？** 打开 **FFmpeg 信息**，重新检测并检查两个工具。已安装的应用建议从项目发行页重新获取正确的软件包。源码环境请检查 Git LFS 文件、架构和执行权限，见[开发与发布](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development-zh-CN)。

**AppImage 打包中断怎么办？** 在 Linux 构建机上可通过 `npm run tauri:build:linux:appimage:diagnose` 定位缺少的依赖，并查看构建输出指向的 AppImage 日志。也可查看发行页是否已有适合系统的 DEB 或 RPM。

## 如何反馈可复现的问题

在 [Issues](https://github.com/SELFEMO/privacy_watermark_codec/issues) 提供应用版本、系统与处理器、安装方式、操作步骤、文件格式、尺寸或帧数，以及脱敏后的准确报错。说明未经修改的水印成品能否正常读取。不要上传真实密钥、密码、私密媒体或未脱敏的清单。

---

**相关章节**  ·  [快速开始](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started-zh-CN)  ·  [解码与恢复](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)  ·  [恢复能力与边界](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness-zh-CN)  ·  [开发与发布](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
