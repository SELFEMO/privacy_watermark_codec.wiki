[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence)  ·  **简体中文**

# 证据清单

证据清单用于回答一个具体问题：手里的文件是否与编码时登记的原件或水印成品一致？例如，仅改了文件名的交付 PNG 仍可匹配，而看起来一样的重新导出图可能不匹配。

## 找到对应记录

| 模式 | 清单位置 | 核验凭据 |
| --- | --- | --- |
| A | `pier_watermarked/pier_evidence_manifest.json` | 同目录的 `pier.key` |
| B | `watermarked_batch_…/batch_evidence_manifest.json` | `shared.key` |
| C | `custom_batch_…/batch_evidence_manifest.json` | 原密码或导出的 `custom.key` |

批次清单的 `entries` 记录成功项。可对照路径和成品文件名中的导入序号查找。若最终写入批次清单失败，已完成的媒体和现有密钥会保留。请保管好它们并记录本次失败。重新编码会生成另一份记录。

## 自行比对文件

1. 取一份可信、未经编辑的清单。根据 `inputPath` 和 `outputPath` 定位条目。
2. 用本机摘要工具计算手中文件的 SHA-256。以模式 A 为例，在 PNG 所在目录执行对应系统的一行命令。

| 系统 | 命令 |
| --- | --- |
| macOS | `shasum -a 256 "pier_watermarked.png"` |
| Linux | `sha256sum "pier_watermarked.png"` |
| Windows 命令提示符 | `certutil -hashfile "pier_watermarked.png" SHA256` |

3. 交付成品与 `outputSha256` 比较，原件与 `originalSha256` 比较，须核对完整摘要。`keyFileSha256` 对应已保存的密钥文件。图片条目还可包含 `psnr`，视频条目可包含 `frameCount`、`worstFrameIndex` 和 `worstFramePsnrDb`。

仅修改元数据也会导致摘要不匹配。查看画面差异时请参考[篡改检测与判读](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection-zh-CN)。手工比对结论依赖参考清单本身的可信度。

## 后端如何核验

1.0.1 注册了 Tauri 命令 `verify_evidence_manifest_cmd`。当前桌面界面显示清单路径，尚无独立核验表单。该命令分别返回两项结果。

- `manifestStatus` 表示持钥核验结果，取值为 `ok` 或 `mismatch`。软件序列化不含签名的清单字段，追加派生密钥并计算 SHA-256。密码核验使用记录的盐值和迭代次数。缺少派生信息的旧清单可能需要密钥文件。
- `selectedFileStatus` 取值为 `matches_original`、`matches_output`、`mismatch` 或 `not_checked`。匹配范围是这份清单中的**任意条目**。清单核验失败时，不应采信文件匹配结果。

请私下保管原始 JSON，路径可能暴露项目名与账户名。持钥者也能创建记录，仅凭该核验无法认定作者、可信时间或法律权属。

---

**相关章节**  ·  [密钥与密码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management-zh-CN)  ·  [篡改检测与判读](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Tamper-Detection-zh-CN)  ·  [隐私与存储](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
