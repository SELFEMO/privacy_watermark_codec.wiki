[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Key-Management)  ·  **简体中文**  ·  [正式版 v2.0.1](https://github.com/SELFEMO/privacy_watermark_codec/releases/tag/release-v2.0.1)  /  [main · v2.0.2 待发布 · `90b1a31`](https://github.com/SELFEMO/privacy_watermark_codec/tree/90b1a31db054966673ab39d1e95436ad8d13b2fb)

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

## 选择是否生成密钥文件

模式 A 和 B 必须写出密钥，**生成 .key 文件** 始终勾选。模式 C 可选，初始也勾选。若希望只凭密码读取，请在 **参数与执行** 中取消勾选。

选择 **模式 C · 自定义密码**，输入至少 **12 个 Unicode 标量值**的密码。完整保留大小写及空格。每批使用新的随机盐值，即使用同一密码再次编码，两批导出的 `custom.key` 也不可互换。先交付媒体，再通过另一条可信渠道传递原密码。

**从 `main` 构建的 Windows v2.0.2**为新生成的 `.key` 文件授予当前用户读取与删除权限。[2026 年 12 月 25 日的 x64 安装版实测](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/VALIDATION.md#x64-新生成的密钥文件权限)确认可以直接删除，写入和追加均被拒绝。这项[变更](https://github.com/SELFEMO/privacy_watermark_codec/blob/90b1a31db054966673ab39d1e95436ad8d13b2fb/crates/watermark-core/src/keyfile.rs)不会修改已有密钥或已发布的 v2.0.1 安装包。

## 在解码时配对

1. 在 **解码检测 → 选择密钥文件** 中选择或拖入一个或多个 `.key` 或 `.json` 密钥文件。请直接选文件，密钥区域不会递归查找文件夹。每次添加都会跳过重复路径。
2. 展开密钥区的 **本次导入**。用 **×** 移除单项，或点击 **清除全部密钥**。如果改用模式 C 密码，开始输入就会清空密钥列表。反过来，添加密钥会清空密码。
3. 多个独立密钥可乱序提供。应用按公开水印头中的盐值匹配，再认证正文。原密钥改名后仍可用，同名但来自另一批的 `shared.key` 无法通用。

**读取密钥文件失败** 时，先检查报错文件。应用在处理媒体前读取整组密钥，损坏的文件或误选的证据清单 JSON 会阻止整批启动。移除错误项后重新开始。若只有个别媒体认证失败，请核对相应批次的密钥或密码。

按项目和批次在受保护的位置归档凭据，切勿公开贴到问题反馈中。如果所有有效凭据都丢失，清单和公开盐值无法还原正文。以后要调整授权，可用新凭据从原件重新编码。旧副本和旧密钥仍然有效。

---

**相关章节**  ·  [图片编码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Image-Encoding-zh-CN)  ·  [解码与恢复](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Decoding-zh-CN)  ·  [证据清单](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Evidence-zh-CN)  ·  [隐私与存储](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Privacy-and-Storage-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
