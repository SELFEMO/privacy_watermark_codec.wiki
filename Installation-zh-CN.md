[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation)  ·  **简体中文**

# 安装与卸载

打开 [GitHub Releases](https://github.com/SELFEMO/privacy_watermark_codec/releases)，在目标版本下展开 **Assets**，按系统和处理器选择安装包。源码压缩包用于开发。下文以 1.0.3 的产物命名规则为例，实际可下载的文件以该版本附件为准。

| 平台 | 选择 | 如何查看 |
| --- | --- | --- |
| macOS | Apple 芯片选 `arm64`，Intel 选 `x64` | 苹果菜单 → 关于本机 |
| Windows | `x64` 或 `arm64` | 设置 → 系统 → 系统信息 → 系统类型 |
| Linux | `x86_64` 对应 `x64`，`aarch64` 对应 `arm64` | `uname -m` |

## macOS

打开 `privacy-watermark-codec-macos-arm64.dmg` 或对应的 `x64` 镜像。将 **Privacy Watermark Codec** 拖到右侧的**应用程序**，复制完成后弹出镜像，再从“应用程序”启动。如果拿到的是独立 `.app`，先复制到“应用程序”。

1.0.3 的构建流程未配置 Developer ID 签名与公证。即使通过 Homebrew 安装，macOS 也可能阻止首次打开。请核实来源并参阅 [Apple 的说明](https://support.apple.com/zh-cn/102445)，保持系统安全保护开启。

### 通过 Homebrew 管理

仅在[独立 Tap](https://github.com/SELFEMO/homebrew-tap) 已提供指向实际发行版的 `Casks/privacy-watermark-codec.rb` 后使用。仓库中有发布工作流不代表已经上架。同一台 Mac 建议只选一种安装方式。

```sh
brew install --cask selfemo/tap/privacy-watermark-codec
brew upgrade --cask selfemo/tap/privacy-watermark-codec
brew uninstall --cask selfemo/tap/privacy-watermark-codec
```

三行依次用于安装、升级、卸载，按需执行其中一行。Cask 按处理器选择 DMG，Homebrew 核对 SHA-256。手动安装的应用在退出后可从“应用程序”移到废纸篓。

## Windows

打开对应架构的 NSIS `.exe`，选择安装语言，按向导为当前用户安装。NSIS 安装器还会添加图片右键菜单。如果该版本同时提供 MSI，选择一种安装格式即可。卸载时打开**设置 → 应用 → 已安装的应用**。

## Linux

运行 `uname -m` 查看处理器架构，再从发行附件中选择对应的安装包。

| CPU | Debian / Ubuntu | Fedora |
| --- | --- | --- |
| x86_64 | `privacy-watermark-codec-linux-x64.deb` | `privacy-watermark-codec-linux-x64.rpm` |
| aarch64 | `privacy-watermark-codec-linux-arm64.deb` | `privacy-watermark-codec-linux-arm64.rpm` |

通过系统软件包管理器打开并安装，卸载时也使用该管理器。若发行版附件提供 AppImage，在文件属性中允许作为程序执行，打开即可使用。退出后删除该 AppImage 文件即可移除程序。

**升级或卸载前**先备份媒体、密钥和证据清单，特别注意可执行文件旁的资料，详见[隐私与存储](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage-zh-CN)。安装后建议先完成[快速开始](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started-zh-CN)，处理视频前查看 **FFmpeg 信息**。

---

**相关章节**  ·  [快速开始](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Getting-Started-zh-CN)  ·  [功能与格式](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Features-zh-CN)  ·  [常见问题](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
