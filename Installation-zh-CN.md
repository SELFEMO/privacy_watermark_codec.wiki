[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation)  ·  **简体中文**  ·  [正式版 v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 待发布 · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# 安装与卸载

[v2.0.1 正式版](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)于 2026 年 12 月 20 日从 [`86901e6`](https://github.com/SELFEMO/privacy_watermark_codec/tree/86901e685fb94a092e15d22718841ca5fa717fdc) 发布。**Assets** 包含 2 个 Windows NSIS 安装程序、2 个 macOS DMG，以及 Linux 两种架构各一份 DEB 和 RPM。MSI 和 AppImage 属于可选构建格式，该版未发布这两种附件。

按运行应用的电脑选择安装包。v2.0.1 使用第三方媒体工具。v2.0.2 发布前，如需体验项目自编译的 FFmpeg 8.1.4，可[从 `main` 的 `90b1a31` 构建](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development-zh-CN)。两个版本都内置工具，安装应用并满足系统运行环境要求后即可离线处理本地视频。详见[版本、许可与源码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg-zh-CN)。

| 系统 | 如何查看 | 选择 |
| --- | --- | --- |
| macOS | 苹果菜单 → 关于本机 | Apple 芯片选 `arm64`，Intel 选 `x64` |
| Windows | 设置 → 系统 → 系统信息 → 系统类型 | x64 处理器选 `x64`，ARM64 处理器选 `arm64` |
| Linux | `uname -m` | `x86_64` 选 `x64`，`aarch64` 选 `arm64` |

**升级或卸载前**，先退出应用，把媒体、密钥和证据清单备份到安装目录之外。Windows 的 NSIS 卸载程序会删除安装目录下的 `PrivacyWatermarkCodecData` 文件夹。详见[隐私与存储](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage-zh-CN)。

## macOS

Apple 芯片 Mac 请选择原生 ARM64 版。若正在这类设备上运行 Intel 版，请在升级至 macOS 28 前换用 ARM64 版。详见 [Apple 的 Rosetta 说明](https://support.apple.com/zh-cn/102527)。

打开 `privacy-watermark-codec-macos-arm64.dmg` 或 `privacy-watermark-codec-macos-x64.dmg`。在访达中将 **Privacy Watermark Codec** 拖到**应用程序**，复制完成后弹出镜像，再从“应用程序”启动。手动安装的应用可在退出后移到废纸篓。

v2.0.1 正式版和[本地构建的 v2.0.2](https://github.com/SELFEMO/privacy_watermark_codec/blob/main/VALIDATION.md#v202-验证记录) 均采用临时签名（ad hoc），未配置 Apple Developer ID 签名或公证。如果系统无法验证开发者，先确认来源与文件完整性，再参阅 [Apple 的说明](https://support.apple.com/zh-cn/102445)。如果系统提示应用已损坏，请停止打开，检查处理器架构，将 DMG 的 SHA-256 与该版本对应附件的摘要比对，再验证已安装的应用。

```sh
codesign --verify --deep --strict --verbose=2 "/Applications/Privacy Watermark Codec.app"
```

请保持系统安全保护开启。摘要一致可以核对文件完整性，无法证明发布者身份。

## Windows

应用需要 WebView2 运行时。系统缺少该组件时，安装过程中可能需要联网获取。使用安装版无需 Rust 或 MSVC。

- **NSIS**（`privacy-watermark-codec-windows-x64.exe` 或 `privacy-watermark-codec-windows-arm64.exe`）可选英文或简体中文，为当前用户安装。请留意安装位置。如果路径位于 `C:\`，[安装脚本](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/src-tauri/windows/installer-hooks.nsh)会从 D 到 Z 依次寻找首个可用盘符。安装后可从图片右键菜单进入编码、解码和扫描。
- **MSI（可选源码构建）** 使用简体中文 WiX 安装程序，不执行上述 NSIS 脚本。详见 [Windows 构建](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development-zh-CN#windows)。

启动后打开**诊断**，查看**平台**。x64 安装包应显示 `windows_x64`，ARM64 安装包应显示 `windows_arm64`。校验失败时请按 [FFmpeg 排查步骤](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ-zh-CN#视频与-ffmpeg)检查。卸载时打开**设置 → 应用 → 已安装的应用**。

## Linux

按发行版和处理器选择 DEB 或 RPM。请确认系统提供 GTK 3 和 WebKitGTK 4.1。glibc 或 WebKitGTK 版本过旧可能导致应用无法启动。

| CPU | Debian / Ubuntu | Fedora |
| --- | --- | --- |
| x86_64 | `privacy-watermark-codec-linux-x64.deb` | `privacy-watermark-codec-linux-x64.rpm` |
| aarch64 | `privacy-watermark-codec-linux-arm64.deb` | `privacy-watermark-codec-linux-arm64.rpm` |

在下载目录中执行对应发行版的命令。下例使用 x64，ARM64 电脑请将文件名中的 `x64` 换成 `arm64`。

- **Debian / Ubuntu** — `sudo apt install ./privacy-watermark-codec-linux-x64.deb`
- **Fedora** — `sudo dnf install ./privacy-watermark-codec-linux-x64.rpm`

安装后用普通账户从桌面菜单启动。卸载前先退出应用，再用原包管理器移除。可按 [Linux 安装与卸载指南](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/LINUX_BUILD.zh-CN.md#安装与卸载)从下载的文件查询包名。

**AppImage（可选源码构建）** 需与运行设备架构匹配。在文件属性中允许作为程序执行，再用普通账户从桌面打开。退出后删除文件即可移除程序，FFmpeg 缓存仍可能留在[用户数据目录](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage-zh-CN)。挂载失败或图标未更新时，请参阅 [Linux 常见问题](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ-zh-CN#linux-桌面与-appimage)。

## macOS 和 Linux 上的 Homebrew

[v2.0.1 Cask 模板](https://github.com/SELFEMO/privacy_watermark_codec/blob/86901e685fb94a092e15d22718841ca5fa717fdc/.github/homebrew/privacy-watermark-codec.rb.in)在 macOS 上选择 DMG，在 Linux 上选择 DEB，两个平台均支持 ARM64 和 x64。Homebrew 安装的是 Tap 已发布的版本，可用架构和 SHA-256 摘要以[当前 Cask 配置](https://github.com/SELFEMO/homebrew-tap/blob/main/Casks/privacy-watermark-codec.rb)为准。

在 Linux 上，Homebrew 使用 `ar` 和 `tar` 解开 DEB。应用依赖系统的 GTK 3 和 WebKitGTK 4.1 运行库。模板会保留 Cask 解包目录内的 `usr/lib/Privacy Watermark Codec/vendor/ffmpeg/`。在**诊断**中，工具路径应指向该目录下与应用架构对应的 `linux_x64/` 或 `linux_arm64/`。

**Linux x64 实机记录** — [2.0.1 安装验证](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/VALIDATION.md#linux-x64-homebrew-cask-201)覆盖 Ubuntu 26.04.1 上的桌面启动、图标加载和三项媒体工具校验。从系统 DEB 切换时，先退出应用并用原包管理器移除旧包，再执行下方第一条命令。只有已由 Homebrew 安装的 Cask 才能用 `brew upgrade --cask` 升级。

下面三行依次用于**安装**、**升级**和**卸载**，按需执行一行。后续操作请沿用同一包管理器。

```sh
brew install --cask selfemo/tap/privacy-watermark-codec
brew upgrade --cask selfemo/tap/privacy-watermark-codec
brew uninstall --cask selfemo/tap/privacy-watermark-codec
```

若提示需要信任，请先审阅 Cask 内容，再决定是否运行 `brew trust --cask selfemo/tap/privacy-watermark-codec`。安装后可按[快速开始](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started-zh-CN)操作，处理视频前打开语言切换按钮旁的**诊断**。

---

**相关章节**  ·  [快速开始](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started-zh-CN)  ·  [功能与格式](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Features-zh-CN)  ·  [常见问题](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
