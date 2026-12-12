[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management)  ·  **简体中文**

# 密钥与密码

先决定谁应该能读哪些文件，再选择模式。拿到匹配的 `.key` 就能解密水印。即使最初使用密码，导出的密钥文件也包含可直接用于解密的派生密钥材料。

```mermaid
flowchart TD
  A{"要通过密码读取吗？"} -->|是| C["C · 自定义密码"]
  A -->|否| B{"整批共用一把密钥吗？"}
  B -->|是| D["B · 共享密钥"]
  B -->|否| E["A · 每个文件独立密钥"]
  C --> F{"要导出另一种读取凭据吗？"}
  F -->|是| G["像保管密码一样保护 custom.key"]
  F -->|否| H["妥善保存原始密码"]
```

| 模式 | 适合场景 | 输出与授权 |
| --- | --- | --- |
| A · 独立密钥 | 不同照片授权给不同收件人 | 每个子目录有自己的 `<文件名>.key`，只交付对应密钥。 |
| B · 共享密钥 | 团队统一管理一批作品 | `watermarked_batch_…` 中的 `shared.key` 可读整批。新批次会生成新密钥，即使文件名相同也不能混用。 |
| C · 自定义密码 | 双方有安全的密码传递渠道 | 勾选**生成 .key 文件**时，`custom_batch_…` 下才有 `custom.key`。匹配的密钥或密码均可用于解码。 |

## 如何用密码交付

选择**模式 C**，输入至少 **12 个字符**的独有密码，决定是否导出密钥。若希望只能凭密码读取，关闭**生成 .key 文件**。先交付媒体，再通过其他可信渠道传递准确的密码。接收者在**解码检测**里留空密钥选择，输入原密码。

## 如何找回配套关系

可以同时选择多份独立密钥。解码器会按水印公开头里的盐值寻找匹配密钥，文件排序无关，匹配后还要进行正文认证。改名后的原密钥可能仍然有效，同名但来自另一批的 `shared.key` 则无法通用。

按项目和批次在受保护的位置归档凭据，切勿公开贴到问题反馈中。如果所有有效凭据都丢失，清单和公开盐值无法还原正文。以后要调整授权，可用新凭据从原件重新编码。旧副本和旧密钥仍然有效。

---

**相关章节**  ·  [图片编码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Image-Encoding-zh-CN)  ·  [解码与恢复](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)  ·  [证据清单](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence-zh-CN)  ·  [隐私与存储](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
