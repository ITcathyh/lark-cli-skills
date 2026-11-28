
# docs +media-preview（预览文档素材）

把文档中的图片、文件素材或评论图片保存到本地路径，便于打开查看。不支持画板；画板缩略图用 `docs +media-download --type whiteboard`。用户明确要下载时用 [`docs +media-download`](lark-doc-media-download.md)。

## 命令

```bash
# 预览图片/文件素材
lark-cli docs +media-preview --token "Z1Fjxxxxxxxx" --output ./asset
```

## token 从哪里来

- 若你是从文档内容里提取：`lark-doc-fetch` 返回的内容里可能包含：
  - 图片：`<img token="..." .../>`
  - 文件：`<source token="..." name="..."/>`

## 参考

- [lark-doc-fetch](lark-doc-fetch.md) — 获取文档内容（用于提取 token）
- [lark-doc-media-download](lark-doc-media-download.md) — 明确下载素材，或下载画板缩略图
