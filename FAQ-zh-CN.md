[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ)  ·  **简体中文**  ·  [v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · `bea1e6d`](https://github.com/SELFEMO/privacy_watermark_codec/tree/bea1e6d0b7db7351ad60f065514a369a3fb55f45)

# 常见问题

保留原件、收到的副本和已完成的输出，先从出错的环节排查。

## 安装与启动

**为什么同为 2.0.1，诊断中的工具却不一样？** [正式版](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)使用第三方工具，可能显示 `ffplay`。[`main` 的提交 `bea1e6d`](https://github.com/SELFEMO/privacy_watermark_codec/tree/bea1e6d0b7db7351ad60f065514a369a3fb55f45) 仍显示 2.0.1，打包时只包含自编译的 `ffmpeg` 与 `ffprobe` 8.1.4。请结合**诊断**和下载来源[区分版本并获取对应源码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg-zh-CN)。

**“自动更新”会安装新版本吗？** [诊断面板](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src/components/FfmpegPanel.vue)展示构建时的元数据。构建时同时声明更新清单地址和发布包签名，[该状态](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/src/release.rs)就显示为**已启用**。这项显示无法证明已下载更新或已验证签名，也不会执行安装。请沿用原来的[安装方式](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation-zh-CN)升级。

**Windows 图片右键菜单在哪里？** 右键点击图片，查找 **Privacy Watermark Codec**。NSIS 安装程序会为执行安装的用户注册菜单。MSI 不执行这些脚本。

**Windows 从源码构建时为什么找不到 `link.exe`？** Cargo 预检通过也可能缺少链接器。请检查[目标架构的 MSVC 生成工具和 Windows SDK](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/README.zh-CN.md#windows-构建环境)，然后重新打开命令提示符。运行已安装的应用无需这些构建工具。

**为什么 Mac 关闭窗口后仍在处理？** 红色关闭按钮和 Command-W 会隐藏窗口。点击程序坞图标即可返回。任务期间按 Command-Q 可调出退出确认。如果启动时提示应用已损坏，请按[安装说明](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation-zh-CN#macos)检查 DMG 和签名。

## Linux 桌面与 AppImage

**为什么 Dock 仍显示旧图标，或点击后打开开发版？** 先退出开发版。重复启动应用可能会唤起已有窗口。取消固定旧图标，从桌面菜单启动已安装的应用。必要时注销后重新登录。[Linux 清理命令](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/LINUX_BUILD.zh-CN.md#常见问题)只移除开发版入口。

**AppImage 挂载被拒绝怎么办？** 先用普通账户从桌面启动。也可在下载目录中尝试 `./privacy-watermark-codec-linux-x64.AppImage --appimage-extract-and-run`，文件名以实际下载为准。解包到临时目录后，FFmpeg 缓存位置可能改变。也可改用对应的 [DEB 或 RPM](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation-zh-CN#linux)，无需挂载 AppImage。

**空 PATH 下能启动吗？** [当前 Linux 入口](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/src/main.rs)会在 PATH 中缺少 `/usr/bin` 时追加 `/usr/bin:/bin`，以运行桌面辅助程序。FFmpeg 仍取自安装包。空 PATH 下挂载 AppImage 可能还需指定 `FUSERMOUNT_PROG=/usr/bin/fusermount3`。[离线运行记录](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/VALIDATION.md#linux-2026-12-25)也覆盖了无需 FUSE 的解包运行方式。

**GStreamer 提示缺少 `appsink` 怎么办？** 使用下载的 AppImage 时，可反馈具体文件名与报错，或改用对应的 DEB 或 RPM。自行打包时，请在构建机运行 `gst-inspect-1.0 appsink`，再检查包内是否有 `usr/lib/gstreamer-1.0/libgstapp.so`。

**AppImage 打包失败怎么办？** 在构建机运行 `npm run tauri:build:linux:appimage:diagnose`，如已生成 `pwc-appimage-build.log`，请一并查看。详见 [AppImage 依赖与工具预取](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/LINUX_BUILD.zh-CN.md#appimage)。

**在 Ubuntu 26.04 上需要修改键盘无障碍设置吗？** 无需修改。构建机上的 `libgtk-3-0t64` 版本为 `3.24.52-0ubuntu1` 且目标架构与本机一致时，打包脚本会自动将[修补后的 GTK 库](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/LINUX_BUILD.zh-CN.md#gtk-补丁与构建缓存)放入 AppImage，仅供该包使用。预取只下载打包工具，首次编译 GTK 仍需联网。

## 导入与尺寸限制

**拖入文件夹为什么会漏掉文件？** 媒体导入会追加支持的路径并跳过重复项。[文件夹遍历](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/src/drop_paths.rs)跳过符号链接和不可读目录，最多深入 32 层，单次递归导入上限为 10,000 个文件。可将较小的子文件夹分批拖入。密钥区接收 `.key` 或 `.json` 文件，输出区接收文件夹。

**为什么不能选择 TIFF 或 BMP 解码？** 编码和扫描允许选择这些源文件。解码时请选择带水印的 PNG。详见[功能与格式](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Features-zh-CN)。

**文件很小，为什么超限？** 像素数按展开后的宽度乘高度计算。扫描还会检查磁盘上的文件大小。

| 操作 | 限制 |
| --- | --- |
| 图片嵌入 | 每边 256 至 65,535 像素，总计不超过 64,000,000 像素 |
| 图片提取 | 每边至少 128 像素，总计不超过 96,000,000 像素 |
| 图片扫描 | 总计不超过 96,000,000 像素，文件不超过 80,000,000 字节 |

## 编码与读取

**编码成功后，为什么打不开输出目录？** 先确认结果中显示的路径仍然存在，也可以在文件管理器中直接打开。如果 `open` 或 `xdg-open` 返回非零退出状态，macOS 或 Linux 版会在点击[打开输出目录](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/src/commands.rs#L47-L75)后显示该状态。Windows 版只检查能否启动资源管理器。打开目录失败不会删除已导出的文件。

**文字很短，为什么也写不进去？** 水印头、指纹、认证和纠错数据也需要空间。容量和画质分别检查，实际 PSNR 必须高于 40 dB。调整[参数](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters-zh-CN)前请先查看具体报错。

**扫描能找回密码吗？** 不能。公开头可能含有盐值，请查找原密码或配套的[密钥文件](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management-zh-CN)。证据清单 JSON 无法解密水印。

**为什么没有深入恢复按钮？** 图片常规几何恢复的时间预算为 10 秒。超时、未找到有效头或正文损坏时，可对单个文件重试，深入恢复最多 60 秒。认证或读取失败时，请先检查凭据或文件是否可读。新编码的文件请使用更新后的解码器。详见[解码与恢复](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)。

**文字正确，为什么还提示修改？** 正文认证与画面检查各有用途。可按[篡改检测与判读](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection-zh-CN)排查裁剪、翻转或局部编辑。需要精确比对文件时请使用[证据清单](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence-zh-CN)。

## 视频与 FFmpeg

**为什么视频被拒绝？** 宽 × 高 × 帧数不得超过 1920 × 1080 × 8,000。按每秒 30 帧计算，1080p 约为 267 秒，3840 × 2160 约为 67 秒。可在嵌入前缩短源视频或降低分辨率。抽帧还需要可用磁盘空间。

**FFmpeg 不可用或校验失败怎么办？** 打开语言切换按钮旁的**诊断**，点击**重新检测**。

1. 核对**平台**与当前应用的架构。例如在 x64 上构建的 Windows ARM64 安装包，启动后应显示 `windows_arm64`。
2. 在**二进制与哈希**中查看每个工具的版本、路径与报错。`main` 构建请比对**运行时清单 SHA-256** 与**本机文件 SHA-256**。v2.0.1 正式版请比对**期望 SHA-256** 与**实际 SHA-256**。安装包和源码归档分别有自己的摘要。
3. **运行时可用**覆盖 `ffmpeg` 与 `ffprobe`。[视频处理入口](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/src-tauri/src/ffmpeg.rs)会先校验这两项。自编译安装包没有 `ffplay` 属于正常情况，无需手动补入。

**应该看到什么路径？** 下表的 `<platform>` 表示**诊断**中显示的平台，如 `linux_x64` 或 `linux_arm64`。

| 运行方式 | 预期目录 |
| --- | --- |
| Windows | 安装目录下的 `vendor/ffmpeg/<platform>/` |
| macOS | 应用包内的 `Contents/Resources/vendor/ffmpeg/<platform>/` |
| DEB 或 RPM | `/usr/lib/Privacy Watermark Codec/vendor/ffmpeg/<platform>/` |
| Linux Homebrew Cask | Cask 解包目录下的 `usr/lib/Privacy Watermark Codec/vendor/ffmpeg/<platform>/` |
| Linux AppImage | 可写数据目录下的 `PrivacyWatermarkCodecData/ffmpeg-cache/<platform>/` |
| `main` 开发版 | 工作副本中的 `src-tauri/vendor/ffmpeg/self-built/<platform>/` |

[Linux x64 实机验证](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/VALIDATION.md#linux-x64-homebrew-cask-201)中，2.0.1 发行包的 `ffmpeg`、`ffprobe` 和 `ffplay` 均来自 Cask 目录下的 `usr/lib/Privacy Watermark Codec/vendor/ffmpeg/linux_x64/`，三个 SHA-256 均与清单匹配。目录布局见 [v2.0.1 Cask 模板](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/.github/homebrew/privacy-watermark-codec.rb.in)。不同版本的工具列表和目录可能不同。

**Linux 上为什么提示找不到 Formula 或 Cask 未安装？** 本应用在 Linux 上使用 `--cask`。用 `brew list --cask --versions privacy-watermark-codec` 查看安装记录。系统包管理器安装的 DEB 不会出现在这里。首次安装或切换安装方式时，按 [Homebrew 安装步骤](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation-zh-CN#macos-和-linux-上的-homebrew)操作。

使用 AppImage 时，请检查[运行缓存](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/LINUX_BUILD.zh-CN.md#运行时验收)的写入权限与可用空间。若安装的资源缺失或变动，请重新安装来源可信、架构匹配的软件包。安装系统版 FFmpeg 或刷新源码清单都无法修复已安装的应用。

**为什么打包后开发清单没有变化？** [打包脚本](https://github.com/SELFEMO/privacy_watermark_codec/blob/bea1e6d0b7db7351ad60f065514a369a3fb55f45/scripts/build-release.mjs)在 Windows 和 Linux 上将各目标清单写到 `target/.tauri/ffmpeg/<platform>/`。macOS 使用临时目录中的签名副本生成清单。每个安装包都有自己的 `vendor/ffmpeg/manifest.json`。

**为什么开发版可运行，正式打包却停止了？** 开发模式在自编译目录缺失时可使用项目中的旧原件。正式打包需要已登记的目标工具、构建记录、许可文件和匹配的本地源码归档。请先恢复同一提交的 [Git LFS 文件](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development-zh-CN#准备-ffmpeg)。只刷新主机清单无法补回缺失的程序或归档。

**在哪里找 v2.0.1 的源码？** 应用源码可查看[正式版提交 `86901e6`](https://github.com/SELFEMO/privacy_watermark_codec/tree/86901e685fb94a092e15d22718841ca5fa717fdc)。原[发行附件](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)没有 8.1.4 归档。[FFmpeg 专页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg-zh-CN#获取匹配的源码)提供独立的 `main` 源码归档、完整校验值和旧版来源记录。

## 如何反馈可复现的问题

在 [Issues](https://github.com/SELFEMO/privacy_watermark_codec/issues) 中提供应用版本、系统与处理器、安装方式、操作步骤、文件格式、尺寸或帧数以及脱敏后的准确报错。说明未经修改的水印成品能否正常读取。不要提交真实密钥、密码、私密媒体、本机路径或未脱敏的清单。

---

**相关章节**  ·  [快速开始](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started-zh-CN)  ·  [解码与恢复](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)  ·  [恢复能力与边界](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness-zh-CN)  ·  [开发与发布](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
