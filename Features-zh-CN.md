[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Features)  ·  **简体中文**  ·  [正式版 v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 待发布 · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# 功能与格式

通过三个主标签处理媒体。检查视频工具时，请打开页头语言切换按钮旁的 **诊断**。

| 标签 | 任务与结果 | 图片选择范围 | 视频选择范围 |
| --- | --- | --- | --- |
| **编码水印** | 生成带水印的 PNG 或 MP4、证据清单和按模式导出的密钥 | PNG、JPG、JPEG、WebP、BMP、TIF、TIFF | MP4、MOV、MKV、AVI、WebM |
| **解码检测** | 用密钥或密码读取正文，查看完整性与视频时间轴 | PNG、JPG、JPEG、WebP | MP4、MOV、MKV、AVI、WebM |
| **未知图片扫描** | 无需凭据，检查公开水印头和可读关键词 | PNG、JPG、JPEG、WebP、BMP、TIF、TIFF | 不支持 |

表中列出应用内文件选择和拖放的扩展名。视频能否处理还取决于实际媒体流。密钥区接受本程序格式的 `.key` 或 `.json` 密钥文件。

## 检查视频工具

打开**诊断**会自动检查工具，也可点击**重新检测**。[v2.0.1 正式版](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)可能列出第三项工具 `ffplay`。从 `main` 构建的 v2.0.2 安装包只内置 8.1.4 版 `ffmpeg` 和 `ffprobe`。

1. 在 **运行状态** 下核对 **平台** 和 **FFmpeg 构建**。平台取决于启动的应用版本。例如，在 ARM64 电脑上运行 x64 版，应用仍使用 x64 工具。
2. 在**二进制与哈希**中查看各工具的路径和版本。v2.0.2 的**运行时清单 SHA-256** 应与**本机文件 SHA-256** 一致。macOS 补签前的**原件 SHA-256** 可以不同。
3. **运行时可用**表示两项视频工具通过检查。在 v2.0.2 中，打开 **FFmpeg 许可与源码** 可复制源码归档名及摘要，展开**许可文本**可查阅具体条款。详见[离线使用与源码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg-zh-CN)。

例如 Windows x64 安装版的路径应以 `vendor\ffmpeg\windows_x64\ffmpeg.exe` 结尾。Linux AppImage 可以显示[已校验的本地缓存路径](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage-zh-CN)。其他格式见[工具运行位置](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg-zh-CN#两个工具从哪里运行)。

## 组织一批文件

- 点击选择或拖放都会追加文件。同一路径只保留一次，Windows 忽略路径大小写，macOS 和 Linux 区分大小写。不同目录的同名文件可以共存。
- 将文件夹拖到媒体区可递归导入，最多向下 32 层，跳过符号链接。单次递归导入最多收集 10,000 个文件。若提示截断，请分批拖入较小的目录。将文件夹拖到 **选择输出文件夹** 则设置目标目录。
- 展开 **本次导入**，把指针移到文件名上查看完整路径。点击 **×** 移除单项，换一批前点击 **清除导入**。导入列表与结果均为每页 50 项。
- Windows 的 NSIS 安装版提供图片右键菜单 **Privacy Watermark Codec**。**编码隐私水印** 和 **检查隐私水印** 打开对应页，**无密钥扫描** 会自动开始。右键导入会替换目标页的媒体列表。正在运行任务或导入文件时，请稍后重新操作。

## 查看进度和取消任务

一次运行一个任务。切换标签后仍可在全局进度栏查看耗时、当前文件和计数。切回原标签查看结果。**已完成，部分结果异常** 时，请逐项查看失败原因、部分恢复结果或清单写入提示。遇到 **处理失败** 提醒时，阅读提示或展开 **诊断详情**。

点击 **取消任务** 后，等 **正在取消…** 结束再开始下一批。已完成的编码文件留在磁盘上，已显示的解码结果和已处理的扫描结果仍可在各自页面查看。开始同类新任务或退出应用前，请记下需要保留的界面结果。

## 窗口与偏好

- 通过 **中 / EN** 切换语言。**界面缩放** 默认 100%，每次调整 5 个百分点，最大 135%。点击 **重置** 回到 100%。应用在本机记住语言与缩放。
- **Windows 和 Linux** 使用窗口右上角的最小化、最大化或还原、关闭按钮。想让任务继续运行时请最小化。要中止任务，请先取消并等它停止再关闭。
- **macOS** 点击红色关闭按钮或按 **⌘W** 隐藏窗口。输入内容保留，任务继续运行。点击程序坞图标恢复窗口。
- 任务运行时从 macOS 应用菜单选择 **退出** 或按 **⌘Q**，可选 **继续处理** 或 **取消任务并退出**。后者等清理结束再退出。直接在程序坞图标的右键菜单中选择 **退出** 会跳过应用内确认。

---

**相关章节**  ·  [图片编码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Image-Encoding-zh-CN)  ·  [视频编码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Video-Encoding-zh-CN)  ·  [未知图片扫描](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Scanning-zh-CN)  ·  [参数与画质](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
