[首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  [English](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Features)  ·  **简体中文**

# 功能与格式

先看要解决的问题，再选页签。只有**编码水印**会生成带水印的媒体副本。

| 目的 | 页签 | 能得到什么 |
| --- | --- | --- |
| 给作品加私密编号 | 编码水印 | 水印副本、成功写出的证据记录，以及按模式生成的密钥 |
| 用凭据读取正文 | 解码检测 | 可恢复时的认证正文、完整性提示及视频时间轴结果 |
| 没有凭据，想查线索 | 未知图片扫描 | 公开水印头和可读元数据线索 |
| 检查视频工具 | FFmpeg 信息 | 内置工具、路径、版本和摘要状态 |

## 1.0.1 文件选择范围

| 页签 | 图片扩展名 | 视频扩展名 |
| --- | --- | --- |
| 编码水印 | PNG、JPG、JPEG、WebP、BMP、TIF、TIFF | MP4、MOV、MKV、AVI、WebM |
| 解码检测 | PNG、JPG、JPEG、WebP | MP4、MOV、MKV、AVI、WebM |
| 未知图片扫描 | PNG、JPG、JPEG、WebP、BMP、TIF、TIFF | 仅图片 |

表格反映桌面端选择器的范围。容器扩展名受支持，内部音视频流仍可能无法读取。图片成品统一输出 PNG，视频成品输出 MP4。密钥选择器可读 `.key` 或符合项目密钥结构的 JSON 文件。

## 批量操作

- 点击选择区域或直接拖入文件。把文件夹拖到媒体区域会递归追加匹配的文件，拖到**选择输出文件夹**则设置保存位置。
- 展开导入列表，移除不需要的条目。单次路径解析最多接收 10,000 个文件，若出现截断提示，请按目录拆批。
- 结果每页 50 条。切换页签后仍可查看当前任务，点击**查看任务**返回。取消后请等待任务停止，再开始下一次操作。
- Windows 通过 NSIS 安装后，可从图片右键菜单选择**编码隐私水印**、**检查隐私水印**或**无密钥扫描**。所有平台均可在应用内操作。

文件名可见却打不开时，先确认文件的真实格式。仅修改扩展名无法转换文件。

---

**相关章节**  ·  [图片编码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Image-Encoding-zh-CN)  ·  [视频编码](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Video-Encoding-zh-CN)  ·  [未知图片扫描](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Scanning-zh-CN)  ·  [参数与画质](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters-zh-CN)  ·  [返回首页](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
