[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Development)  ·  **简体中文**

# 开发与发布

从[应用源码仓库](https://github.com/SELFEMO/privacy_watermark_codec)开始。桌面应用、[Wiki](https://github.com/SELFEMO/privacy_watermark_codec/wiki) 和 [Homebrew Tap](https://github.com/SELFEMO/homebrew-tap) 分别维护 Git 历史。本地构建只需应用源码仓库。

## 跟踪一次请求

```mermaid
flowchart TD
  A["Vue 与 TypeScript 界面"] -->|任务 ID、路径与选项| B["Tauri 原生命令"]
  B --> C["Rust 媒体调度"]
  C -->|图片与视频帧| D["watermark-core 核心"]
  C -->|探测、抽帧、封装与回读| E["FFprobe 与 FFmpeg"]
  C --> F["媒体、密钥和证据文件"]
  C -->|进度与逐项结果| A
  A -->|按任务 ID 取消| B
```

| 要查的问题 | 代码入口 |
| --- | --- |
| 界面操作怎样变成请求？ | `src/App.vue`、`src/types.ts` 和 `src-tauri/src/models.rs` 对应界面及请求字段 |
| 文件写到哪里？ | `commands.rs` 负责任务与输出，`storage.rs` 管理工作目录，`evidence.rs` 生成记录 |
| 视频处理有什么不同？ | `video.rs` 处理时间戳、逐帧任务与对齐，`ffmpeg.rs` 选择工具并核对摘要 |
| 什么决定水印能否恢复？ | `crates/watermark-core/src/` 内是独立于 Tauri 的 Rust 实现 |

## 准备开发环境

安装 Git LFS、带 npm 的 Node.js、带 Cargo 的 Rust，以及构建主机所需的 [Tauri 原生依赖](https://v2.tauri.app/start/prerequisites/)。从开发目录依次执行以下命令。

```sh
git lfs install
git clone https://github.com/SELFEMO/privacy_watermark_codec.git
cd privacy_watermark_codec
git lfs pull
npm ci
npm run desktop:dev
```

桌面命令会启动 Vite 和原生窗口。单独运行 `npm run dev` 只提供网页界面。若 1420 端口已被占用，请查看启动脚本打印的实际开发地址。

视频依赖 `src-tauri/vendor/ffmpeg/` 下与目标架构匹配的可执行文件，例如 `macos_arm64/ffmpeg` 和 `macos_arm64/ffprobe`。Git LFS 指针不能当作二进制文件。主动从可信来源替换工具后，运行 `npm run ffmpeg:manifest`。发布入口会按目标平台严格校验。若二进制文件无故发生变化，请先追查来源，不要直接刷新摘要。

## 构建分发包

在项目根目录选择适合的命令。若要保留旧包，请先另存。正常发布构建会清空 `release/`，保留编译缓存。

| 命令 | 预期输出 |
| --- | --- |
| `npm run desktop:build` | Windows 默认 NSIS，macOS 默认 APP 和 DMG，Linux 默认 AppImage |
| `npm run desktop:build:windows` | NSIS 安装包 |
| `npm run desktop:build:linux` | 目标为 DEB、RPM 和 AppImage，请核对实际完成的包 |
| `npm run tauri:build:macos` | 仅应用包 |
| `npm run desktop:build:macos:all` | 先 ARM64 后 Intel，保留两组 APP 和 DMG |

请在有 Finder 桌面的 Mac 上制作双语 DMG。双架构构建需要 `aarch64-apple-darwin` 和 `x86_64-apple-darwin` 两个 Rust 目标及配套媒体工具。1.0.1 已在本地完成 Apple 芯片版构建和挂载布局检查，本轮未确认 Intel、Windows 或 Linux 的构建结果。

## 发布 macOS 正式版

1. 保持应用、核心、npm 和 Tauri 版本一致。版本 `1.0.1` 的正式标签为 `release-v1.0.1`。Windows 标签工作流上传的是工作流产物，macOS 发行附件需要单独准备。
2. 在应用仓库的 Actions Secrets 中设置 `HOMEBREW_TAP_TOKEN`，将写权限限制在 Tap 仓库内容，并允许工作流更新默认分支。文档中不要填写真实令牌。
3. 检查两个镜像，将 `privacy-watermark-codec-macos-arm64.dmg` 和 `privacy-watermark-codec-macos-x64.dmg` 原名附到发行草稿。两份附件上传完毕后再发布。
4. Homebrew 工作流跳过预发布版，核对正式标签和两份资产摘要后，更新 `Casks/privacy-watermark-codec.rb`。确认 Actions 结果和 Tap 实际条目后再宣布可用。

更多平台命令见[构建说明](https://github.com/SELFEMO/privacy_watermark_codec/blob/main/README.zh-CN.md)，既往检查范围见[验证记录](https://github.com/SELFEMO/privacy_watermark_codec/blob/main/VALIDATION.md)。

---

**相关章节**  ·  [安装与卸载](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Installation-zh-CN)  ·  [技术原理](https://github.com/SELFEMO/privacy_watermark_codec/wiki/How-It-Works-zh-CN)  ·  [恢复能力与边界](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Robustness-zh-CN)  ·  [常见问题](https://github.com/SELFEMO/privacy_watermark_codec/wiki/FAQ-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
