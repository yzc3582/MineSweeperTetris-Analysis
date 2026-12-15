# `.trash` 半清理保留区

本目录保存按清理规则进行“半清理”的原作者自创但较次要的文件（例如仅用于处理视频的脚本、BUG 测试包与日志）。这些文件不参与主程序编译，但仍属于原作者内容，因此不直接删除，而是保留在 `.trash/` 中。

## 半清理是什么

- **完整清理**直接删除与编译无关的外部套件、生成的中间产物、媒体素材等；
- **半清理**针对“属于不清理内容，但没那么重要”的文件：将文件从仓库原路径移动到 `.trash/`，保持原相对目录结构，并删除空的原目录；
- 原路径会登记到根目录 `.gitignore` 的 `# 半清理` 段，避免同步上游时重新出现；
- `.trash/` 本身不被 `.gitignore` 忽略，会随仓库提交，以便保留原作者内容并支持恢复；
- 根目录 `README.md` 描述当前仓库状态，本文件说明 `.trash/` 的保留内容及来源。

## 当前保留文件

| `.trash/` 中路径 | 原路径 | 用途 | 来源轮次 |
| --- | --- | --- | --- |
| `.trash/video/0/ffmpeg_make.bat` | `video/0/ffmpeg_make.bat` | 原作者用于视频合成/裁剪的 ffmpeg 批处理脚本 | `clean/half/video` |
| `.trash/video/1/裁剪.bat` | `video/1/裁剪.bat` | 原作者视频裁剪批处理脚本 | `clean/half/video` |
| `.trash/video/rush/裁剪.bat` | `video/rush/裁剪.bat` | MineSweeper Rush 视频裁剪批处理脚本 | `clean/half/video` |