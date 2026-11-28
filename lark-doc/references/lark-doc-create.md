# docs +create（创建飞书云文档）

从 XML（默认）或 Markdown 内容创建一个新的飞书云文档。XML 支持更丰富的 block；Markdown 适合导入现成 Markdown。语法见 [`lark-doc-xml.md`](lark-doc-xml.md) 与 [`lark-doc-md.md`](lark-doc-md.md)；Markdown 中的 XML 扩展标签按 XML 语法写。写入前可用 [`docs +script --command parse`](lark-doc-script.md) 在本地预检 XML 草稿。

## 命令

```bash
lark-cli docs +create --doc-format xml --content "@<XML 文件相对路径>"
```

## 返回值

```json
{
  "ok": true,
  "identity": "user",
  "data": {
    "document": {
      "document_id": "docx_token",
      "revision_id": 1,
      "url": "https://xxx.feishu.cn/docx/docx_token",
      "new_blocks": [
        { "block_id": "blkcnXXXX", "block_type": "whiteboard", "block_token": "boardXXXX" }
      ]
    },
    "warnings": [],
    "tips": ""
  }
}
```

- **`document.new_blocks`**：本次操作新增的 block 列表（如画板）。`block_id` 可用于 `docs +update` 的 `--block-id` 做精确编辑；`block_token` 是资源块（如画板）的 token，可交给 `lark-whiteboard` 等 skill 继续操作。
- **`warnings`**：服务端返回的警告列表；`ok=true` 时也要检查，按提示确认是否存在降级或未完全处理的内容。出现 warning 或局部资源失败时文档已经创建，再次 `+create` 会生成另一篇文档；局部修复用 [`+update`](lark-doc-update.md)。
- **`tips`**：服务端返回的后续处理建议；为空表示没有额外建议，非空本身不表示创建失败。
- **`permission_grant`**：仅以 bot 身份创建时返回。CLI 会尝试为当前 CLI 用户授予新文档的 `full_access`；`status` 为 `granted` 表示授权成功，`skipped` 表示没有可用的当前用户 `open_id`，`failed` 表示文档已创建但授权失败。`perm` 固定为 `full_access`，失败或跳过时按 `message` / `hint` 处理。自动授权不等于 owner 转移。

## 参数

|参数|说明|
|-|-|
|`--title`|XML 创建推荐在 `--content` 开头写 `<title>...</title>`；多个标题仅保留第一个|
|`--content`|不传 `--content` 时必须传 `--title`|
|`--parent-token`|新文档的父文件夹 token 或 wiki 节点 token；与 `--parent-position` 互斥|
|`--parent-position`|如 `my_library`；与 `--parent-token` 互斥|
|`--reference-map`|须与 `--content` 同用；用法见 [history](lark-doc-history.md)|
|`--doc-format`|与 `--content` 的格式一致；不要混用完整的 XML 与 Markdown 文档格式，Markdown 中允许使用文档已定义的 XML 扩展标签。|

## 需要回查文档

用 `lark-cli docs +fetch --doc "<document_id 或文档 URL>" --detail with-ids` 回查，若需要更多信息可查看 [`+fetch`](lark-doc-fetch.md)。
