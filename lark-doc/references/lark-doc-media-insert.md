
# docs +media-insert（文档末尾插入图片/文件）

把"创建空 block → 上传文件 → 设置 token"合并成一个命令，在**文档末尾**插入本地图片或文件；中途失败会自动回滚已创建的空 block。

## 命令

```bash
# 从剪切板直接插入（进程内存直传，不产生临时文件）
lark-cli docs +media-insert --doc doxcnXXX --from-clipboard

# 插入图片（默认）
lark-cli docs +media-insert --doc doxcnXXX --file ./image.png

# 插入文件（非图片）
lark-cli docs +media-insert --doc doxcnXXX --file ./spec.pdf --type file
```

图片是公开网络 URL 时，可不下载，直接用 `docs +update` 写入 `<img href="URL"/>`：

```bash
lark-cli docs +update --doc "<doc_id>" --command block_insert_after \
  --block-id "目标 block_id" \
  --content '<img href="https://example.com/photo.png"/>'
```

## 参数说明

- `--doc`：支持 `/docx/` URL、document_id 和 `/wiki/` URL（CLI 先解析 wiki 节点到底层 docx）
- `--file` 与 `--from-clipboard` 互斥；`--from-clipboard` 目前只产出 image
- `--align`：默认 `center`
- `--width` / `--height`：自动检测原图宽高比支持 PNG、JPEG、GIF；其他格式（WebP、BMP 等）须同时传 `--width` 和 `--height`

## 剪切板（仅 `--from-clipboard`）

| 平台 | 依赖 |
|------|------|
| macOS | osascript（内置） |
| Windows | PowerShell + System.Windows.Forms（内置） |
| Linux | `xclip` 或 `wl-paste` 或 `xsel` 任一；都没安装时报错会提示用发行版包管理器安装 |

剪切板为空、不是图片，或是 PNG/JPEG/GIF/WebP/BMP 以外的格式（如 TIFF）时，返回 `clipboard contains no image data`（或类似的平台错误）。

## 输出

命令成功后会输出 JSON，包含：`document_id`、`block_id`、`file_token`、`file_name`（剪切板路径下为 `clipboard.png`）、`type`。

## 参考

- [lark-doc-fetch](lark-doc-fetch.md) — 获取文档内容（可用于确认插入后的结果、以及提取媒体 token）
