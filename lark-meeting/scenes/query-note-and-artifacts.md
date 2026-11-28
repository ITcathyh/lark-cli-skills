# 基于 note_id 查询智能纪要及关联产物

应用身份查到 unified Note 时，按 [身份延续与切换](../SKILL.md#身份初始化与延续) 处理。

## 从智能纪要 Docx 查询关联链接

已有智能纪要 Docx URL/token 时，读取文档：

```bash
lark-cli docs +fetch --doc "<docx_url_or_token>" --doc-format markdown --as <source_identity>
```

返回结构中的关联信息：

- `<vc-transcribe-tab vc-node-id="...">`：`vc-node-id` 即 `note_id`。
- 标记为“文字记录”的 Docx URL：逐字稿文档。
- `/minutes/` 妙记 URL：路径最后一段是 `minute_token`，可用 `minutes +detail --minute-tokens "<minute_token>" --as <source_identity>` 读取顶层 `note_id`（可能为空）。
- `<cite type="doc" doc-id="..." file-type="...">`：共享文档 token。

## note_id 来源

Note 域只接受明确的 `note_id`：

- 用户直接提供的 `note_id`。
- `vc +detail` 从 `meeting_id` 返回的 `note_id`。
- `minutes +detail` 从 `minute_token` 返回的顶层 `note_id`。
- `docs +fetch` 返回的 `<vc-transcribe-tab vc-node-id="...">` 中的 `vc-node-id`。

Doc token、Docx URL、文档标题、正文或 backlink 都不是 `note_id`，也不能从中反推；没有明确 `vc-node-id` 的纪要文档只能按 Doc 处理。“逐字稿”或“文字记录”的 Docx 链接同样是 Doc。

## 查询关联产物标识

```bash
lark-cli note +detail --note-id <note_id> --as <source_identity>
```

| 字段 | 含义 | 后续操作 |
|---|---|---|
| `note_id` | Note 唯一标识 | 后续 Note 命令继续使用该值 |
| `note_display_type` | `normal` / `unified` / `unknown` | 决定逐字稿入口 |
| `note_doc_token` | AI 智能纪要正文 | 交给 Doc 读取正文，或交给 Drive 查询名称和 URL |
| `verbatim_doc_token` | `normal` 或部分 `unknown` Note 的独立逐字稿 Doc | 按下方展示类型规则使用 |
| `shared_doc_tokens` | 会中共享文档列表 | 查询元信息或正文 |

## 读取智能纪要正文

```bash
lark-cli docs +fetch --doc <note_doc_token> --doc-format markdown --as <source_identity>
```

返回 Markdown 中的第一个 `<whiteboard token="...">` 是智能纪要封面（可能没有）；正文中其他画板不是封面。下载封面：

```bash
lark-cli docs +media-download --type whiteboard --token <whiteboard_token> --output ./notes/<note_id>/cover --as <source_identity>
```

只需要文档名称或 URL 时，用 Drive 元信息接口，不必读取正文：

```bash
lark-cli drive metas batch_query --data '{"request_docs":[{"doc_type":"docx","doc_token":"<note_doc_token>"}],"with_url":true}' --as <source_identity>
```

## 读取逐字稿(文字记录)

逐字稿入口由 `note +detail` 返回的 `note_display_type` 决定，`verbatim_doc_token` 是否为空不足以判断：

| `note_display_type` | `verbatim_doc_token` | 入口 |
|---|---|---|
| `normal` | 有 | `lark-cli docs +fetch --doc <verbatim_doc_token> --doc-format markdown --as <source_identity>` |
| `unknown` | 有 | 同上 |
| `unknown` | 无 | 无法确定逐字稿入口，不能当作 unified 处理 |
| `unified` | — | `lark-cli note +transcript --note-id <note_id> --as user` |

`note +transcript` 自动获取完整分页并保存文件；目标文件已存在时需 `--overwrite` 才覆盖。

normal Note 逐字稿是 Doc 读取结果，unified Note 由 `note +transcript` 保存为 Markdown 或 plain text，Minutes Transcript 是妙记产物文本。三者的序列化格式不是统一契约，不能假设固定的“发言人 + 相对时间戳”行格式。

## 查询会中共享文档

`shared_doc_tokens` 是该 Note 关联的会中共享文档，不是逐字稿或 `meeting_note`：

- 名称或 URL：`drive metas batch_query`，每批最多 200 个 token。
- 正文：逐个 `docs +fetch --doc <shared_doc_token>`。
- 单个共享文档不存在或无权限不影响其他 token 的查询结果。

`meeting_note` 是 Calendar 日程上用户手工绑定的文档，不属于 Note 的 `shared_doc_tokens`，也不能通过 `note_id` 查询。
