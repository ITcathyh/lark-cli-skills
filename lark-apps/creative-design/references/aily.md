# Aily 工具差异

在 **Aily** 中运行 [`../creative-design.md`](../creative-design.md) 时的工具差异：

| 能力 | Aily 工具 |
|---|---|
| 加载媒介参考 | `get_skills("<name>")`（如 `get_skills("make-a-deck")`）；取不到时直接读本目录 `references/<name>.md` |
| 图片生成 | `aily-image-generate_workbench`（Seedream V4.5）：文生图、图生图、信息图、图片编辑、组图（一次生成多张风格统一的序列） |
| 图片搜索 | `doubao_image_search` |
| 文档解析（docx / pdf / xlsx / ppt） | 原生「解析二进制文件」；PDF 也可用 `aily-pdf` |
| 交付 | `submit` 并给出绝对本地文件路径 |
| 跨轮次保留项目上下文 | `aily-work-memory` |

- 生成 / 搜索到的图片先落到本地，再 `lark-cli apps +file-upload` 上传后引用返回地址，不提交 git。
- `agent` 的 `slide` 子类型生成的是**飞书幻灯片**，与本 skill 基于 `deck-stage.js` 的 HTML deck 是两条不同路径。
