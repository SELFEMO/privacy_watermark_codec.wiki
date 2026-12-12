[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage)  ·  **简体中文**

# 隐私与存储

媒体处理、密码派生和水印恢复在本机完成。下载安装包、使用 Homebrew 或打开外部网站会访问相应的网络服务。本地处理仍可能在同步目录、备份和临时存储中留下副本。

## 交付前如何分开保存

| 资料 | 需要它的人 | 保管要点 |
| --- | --- | --- |
| 原件和水印母版 | 归档者 | 保留未经后续处理的副本，供将来比对。 |
| 交付 PNG 或 MP4 | 查看者 | 任何拿到文件的人都能看画面。加密保护的是嵌入的正文。 |
| 密钥或密码 | 获授权的读者 | 与媒体分开保存。没有凭据的人也有可能读到公开头和盐值。 |
| 证据 JSON | 复核者 | 路径、文件名、时间和摘要可能暴露个人或项目信息。 |

模式 A 将成品与密钥放在同一目录。只交付样片时，**不要把整个目录打包发送**。可单独复制 PNG 到交付目录。处理敏感资料前先查看目标目录是否自动同步。

## 在哪里找运行数据

程序优先使用可执行文件旁的 `PrivacyWatermarkCodecData`。该目录不可写时，会在系统用户数据根目录下使用 `privacy-watermark-codec/PrivacyWatermarkCodecData`。

| 平台 | 用户数据根目录 |
| --- | --- |
| Windows | 优先 `%LOCALAPPDATA%`，否则 `%USERPROFILE%\AppData\Local` |
| macOS | `~/Library/Application Support` |
| Linux | 设置了 `$XDG_DATA_HOME` 时优先使用，默认 `~/.local/share` |

`webview-data/` 存储 WebView 状态。`work/` 下的临时处理目录可能包含解码后的视频帧。部分安装包也会在运行数据目录下还原 FFmpeg 工具。用户在“编码水印”中选择的**输出文件夹**另行决定。

## 取消任务或程序中断后

等待任务停止，逐项查看已完成结果。正常清理时程序会尝试删除临时工作目录，进程异常退出则可能留下文件。检查残留前先退出应用，核实目录用途，保留原件、已完成的成品、凭据和清单，再清理确认无用的临时资料。

---

**相关章节**  ·  [密钥与密码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management-zh-CN)  ·  [证据清单](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence-zh-CN)  ·  [常见问题](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
