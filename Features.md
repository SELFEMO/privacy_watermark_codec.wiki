[Home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)  /  **English**  ·  [简体中文](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Features-zh-CN)

# Features and formats

Choose a tab by the question you want to answer. Only **Encode** creates marked media.

| Task | Tab | What you get |
| --- | --- | --- |
| Attach a private reference | Encode | A marked copy, an evidence record on successful completion, and a key if the mode writes one |
| Read a message with credentials | Decode | Authenticated text when recoverable, integrity indicators and video timing findings |
| Inspect an image without credentials | Unknown image scan | Public header findings and readable metadata clues |
| Check the video tools | FFmpeg info | Bundled tools, paths, version and digest status |

## File selection in 1.0.1

| Tab | Image extensions | Video extensions |
| --- | --- | --- |
| Encode | PNG, JPG, JPEG, WebP, BMP, TIF, TIFF | MP4, MOV, MKV, AVI, WebM |
| Decode | PNG, JPG, JPEG, WebP | MP4, MOV, MKV, AVI, WebM |
| Unknown image scan | PNG, JPG, JPEG, WebP, BMP, TIF, TIFF | Images only |

These are the desktop selector lists. A container extension does not guarantee that the streams inside are readable. Image outputs are PNG, video outputs are MP4. The key selector accepts `.key` and JSON files containing the project's key structure.

## Work with a batch

- Click a selection area or drop files on it. Dropping a folder on a media area recursively adds matching files. Dropping a folder on **Choose output folder** sets the destination.
- Expand the imported list to remove an unwanted item. A single path-resolution operation stops at 10,000 files. If the app reports truncation, split the input folders.
- Results are paged at 50 items. Switching tabs keeps the current task visible. Choose **View task** to return. After cancelling, wait for the task to stop before beginning another.
- On Windows, the NSIS image menu can open **Encode privacy watermark**, **Decode and inspect** or **Keyless scan**. On any platform you can start inside the app.

If you see a filename but cannot open it, check the real format. Renaming an extension cannot convert a file.

---

**Related guides**  ·  [Encode images](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Image-Encoding)  ·  [Encode videos](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Video-Encoding)  ·  [Scan unknown images](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Scanning)  ·  [Strength, quality and speed](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Parameters)  ·  [Back to home](https://github.com/SELFEMO/privacy_watermark_codec/wiki/Home)
