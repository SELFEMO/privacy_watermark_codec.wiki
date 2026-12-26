[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence)  ·  **简体中文**  ·  [正式版 v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 待发布 · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

# 证据清单

有了可信清单，就能核对手里的文件是否与编码时登记的原件或水印成品逐字节一致。仅给交付的 PNG 改名不会改变摘要，重新导出相同画面则可能改变摘要。

## 找到对应记录

至少有一个文件成功后，在「编码水印」页点击「打开输出目录」。模式 A 打开所选目录，按结果中显示的成品路径进入对应子目录。模式 B 和 C 直接打开批次目录，清单写入成功后，结果中还会显示「证据清单」路径。

| 模式 | 清单位置 | 核验凭据 |
| --- | --- | --- |
| A | `pier_watermarked/pier_evidence_manifest.json` | 同目录的 `pier.key` |
| B | `watermarked_batch_…/batch_evidence_manifest.json` | `shared.key` |
| C | `custom_batch_…/batch_evidence_manifest.json` | 原密码或导出的 `custom.key` |

模式 A 将每个成功项的媒体、密钥与清单一起保存。批次清单只记录成功项，成品文件名中的序号按导入顺序计算，包含失败项所占的位置。若批次清单写入失败，请保存已完成的媒体和已导出的密钥。重新编码会生成另一份记录。

## 阅读清单内容

清单记录 UTC 生成时间 `generatedAt`、摘要算法 `hashAlgorithm`、认证算法 `signatureAlgorithm`、清单校验值 `manifestSignature`，以及更新和安装包签名相关的 `release` 信息。`salt`、`kdfAlgorithm` 和 `iterations` 用于密钥派生。清单中不保存密码、解密密钥或水印正文。

`entries` 中每项包含路径和媒体类型 `mediaType`。图片的 `psnr` 以 dB 为单位。视频记录帧数 `frameCount`、从 1 起算的最低画质帧序号 `worstFrameIndex`，并在数值有限时记录该帧的 `worstFramePsnrDb`。这些画质数据反映编码时的成品质量。

## 自行比对文件

1. 取一份可信、未经编辑的清单。根据 `inputPath` 和 `outputPath` 定位条目。
2. 用本机摘要工具计算手中文件的 SHA-256。以模式 A 为例，在 PNG 所在目录执行对应系统的一行命令。

| 系统 | 命令 |
| --- | --- |
| macOS | `shasum -a 256 "pier_watermarked.png"` |
| Linux | `sha256sum "pier_watermarked.png"` |
| Windows 命令提示符 | `certutil -hashfile "pier_watermarked.png" SHA256` |

3. 交付成品与 `outputSha256` 比较，原件与 `originalSha256` 比较，须核对完整摘要。核对存档的 `.key` 文件时，另算该文件的摘要并与 `keyFileSha256` 比较。模式 C 未导出密钥时，此字段为 `null`。

仅修改元数据也会导致摘要不匹配。查看画面差异时请参考[篡改检测与判读](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection-zh-CN)。手工比对结论依赖参考清单本身的可信度。

## 后端如何核验

桌面界面没有清单核验表单。集成方可调用 [Tauri 命令 `verify_evidence_manifest_cmd`](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/commands.rs)，传入 `manifestPath` 和 `keyFile` 或 `customPassword`，另可通过 `selectedFilePath` 指定一个待比对的媒体文件。[核验结果](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/src-tauri/src/evidence.rs)需要分开看。

- `manifestStatus` 表示持钥核验结果，取值为 `ok` 或 `mismatch`。`status` 与它相同。密码核验使用清单中的派生参数。缺少这些信息的旧清单可能需要原密钥文件。
- `selectedFileStatus` 返回 `matches_original`、`matches_output` 或 `mismatch`，匹配范围是清单中的**任意条目**。可用 `selectedFileSha256` 定位具体条目。未指定文件时返回 `not_checked`。清单核验失败时，不应采信文件匹配结果。

请私下保管原始 JSON，路径可能暴露项目名与账户名。持钥者也能创建记录，仅凭该核验无法认定作者、可信时间或法律权属。

---

**相关章节**  ·  [密钥与密码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management-zh-CN)  ·  [篡改检测与判读](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection-zh-CN)  ·  [隐私与存储](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
