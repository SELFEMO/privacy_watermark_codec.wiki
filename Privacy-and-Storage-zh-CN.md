[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage)  ·  **简体中文**  ·  [正式版 v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 待发布 · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# 隐私与存储

媒体处理、密码派生和水印恢复均在本机完成。下载、使用 Homebrew 或打开外部链接会访问网络服务。同步目录或备份工具仍可能将原件、工作文件和凭据复制到其他设备。

## 如何选择交付内容

| 资料 | 保管与交付 |
| --- | --- |
| 原件和水印母版 | 保留未经后续处理的副本，供日后比对。 |
| 交付 PNG 或 MP4 | 只分享指定的成品。拿到文件的人可以直接观看画面，加密保护的是嵌入的文字。 |
| 密钥文件或密码 | 与成品分开发给获授权的读者。`.key` 含有解密材料，公开头可能暴露盐值。 |
| 证据 JSON | 包含路径、时间、摘要和发布元数据，分享前请审阅。保留未经改动的清单供验证。 |
| 截图和日志 | 反馈问题前请遮盖本机路径、扫描片段、恢复的正文和凭据。 |

## 去哪里找编码结果

至少一个文件编码成功后，在结果区点击**打开输出目录**。[输出位置](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/commands.rs)取决于密钥模式。以下为目录和文件名示例，发生重名时目录名可能带额外后缀。

| 密钥模式 | 打开的目录 | 需要保护的文件 |
| --- | --- | --- |
| 独立密钥 | 选定的输出目录 | 每个 `<文件名主体>_watermarked/` 下有成品、`<文件名主体>.key` 和 `<文件名主体>_evidence_manifest.json`。 |
| 共享密钥 | `watermarked_batch_<时间戳>/` | 同批成品共用 `shared.key` 和 `batch_evidence_manifest.json`。 |
| 自定义密码 | `custom_batch_<时间戳>/` | 成品与批次清单放在一起。仅开启**生成 .key 文件**时保存 `custom.key`，否则请妥善保管原密码。 |

**不要直接发送整个输出目录。** 将需要交付的成品单独复制到其他位置。即使批次清单写入失败，已经完成的媒体和密钥也可能保留在磁盘上。请查看结果并保留这些文件，详见[证据清单](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence-zh-CN)。

## 去哪里找运行数据

[存储模块](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/storage.rs)优先使用可执行文件旁的 `PrivacyWatermarkCodecData/`。该目录不可写时，在以下用户数据根目录下使用 `privacy-watermark-codec/PrivacyWatermarkCodecData/`。Linux 系统级安装常见这种情况。编码的输出目录由用户另行选择。

| 平台 | 用户数据根目录 |
| --- | --- |
| Windows | 优先 `%LOCALAPPDATA%`，否则 `%USERPROFILE%\AppData\Local` |
| macOS | `~/Library/Application Support` |
| Linux | 优先使用非空的 `$XDG_DATA_HOME`，否则 `~/.local/share` |

- `webview-data/` 是应用指定的 WebView 数据目录。界面会在本地保存语言和缩放偏好。
- `work/` 存放视频任务的临时工作目录，可能包含抽取的视频帧。
- `ffmpeg-cache/<平台>/` 存放从 Linux AppImage 的 `.pwcbin` 资源还原的工具。打开“诊断”时就可能生成缓存。[运行时](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/ffmpeg.rs)会复用与清单 SHA-256 一致的副本，重新还原缺失或已变动的文件，并在处理视频前校验工具。

### 为什么 AppImage 显示缓存路径？

只读挂载 AppImage 且未设置 `XDG_DATA_HOME` 时，x64 版通常从 `~/.local/share/privacy-watermark-codec/PrivacyWatermarkCodecData/ffmpeg-cache/linux_x64/` 运行还原后的工具。若已设置 `XDG_DATA_HOME`，它会替代 `~/.local/share`。ARM64 版使用 `linux_arm64` 子目录。解包后在可写目录中运行时，数据也可能保存在可执行文件旁。

`target/.tauri/` 存放构建机的 GTK 与打包工具缓存。清理它不会清除已安装应用的 FFmpeg 缓存。[对应源码归档](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FFmpeg-zh-CN#获取匹配的源码)单独提供，AppImage 直接从镜像还原两项工具，运行时无需下载归档。

## 取消、中断或卸载后

先等待任务停止。已完成的文件保留在磁盘上。应用正常结束任务时会尝试清理临时工作目录和暂存文件。异常退出后，`work/` 中可能留有视频帧，输出位置下的 `.pwc-tmp` 暂存目录中也可能留有媒体和密钥材料。

macOS 的红色关闭按钮和 Command-W 会隐藏窗口，任务继续运行。要退出应用，请使用应用菜单或 Command-Q。任务执行期间选择**取消任务并退出**会等待清理结束。通过程序坞菜单退出会跳过此确认。退出前请保存所需的界面结果。

退出应用后再检查残留。清理临时数据前先保留原件、成品、密钥和清单。[NSIS 卸载程序](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/windows/installer-hooks.nsh)会删除安装目录内的 `PrivacyWatermarkCodecData/`。用户数据目录和选定的输出目录请分别检查。

---

**相关章节**  ·  [密钥与密码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management-zh-CN)  ·  [证据清单](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence-zh-CN)  ·  [常见问题](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
