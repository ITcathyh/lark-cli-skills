# docs history（历史版本与回滚）

用于查看 Docx 历史版本、按 `history_version_id` 回滚，以及查询回滚任务状态。

`entries[].edit_time` 是 RFC3339 时间字符串（例如 `2026-06-22T12:24:45Z`）。

## 回滚

- `+history-revert` 只接受 `+history-list` 返回的 `history_version_id`，不接受 `revision_id`。同一 `revision_id` 可能对应多条历史记录，且可能跨页；按 `has_more` / `page_token` 翻页，单页未命中不代表不存在。
- `+history-revert` 返回 `running` 时用 `task_id` 调 `+history-revert-status`。只有 `done` 表示成功。

### 无历史记录时按 revision_id 恢复正文

`+history-list` 没有目标 `revision_id` 的记录时，可读取该 revision 的正文再整篇覆盖：

1. `docs +fetch --doc "<doc>" --revision-id <revision_id> --scope full --detail full --format json` 读取目标版本；返回的 `revision_id` 应与目标一致，`content` 不应是 `<fragment>`。
2. `docs +fetch --doc "<doc>" --scope full --detail full --format json` 读取当前文档，取其 `revision_id` 作为 `current_revision_id`。
3. 移除目标 `content` 中旧的 block ID 并写入文件，执行 `docs +update --doc "<doc>" --command overwrite --revision-id <current_revision_id> --content @target.xml`。目标响应含非空 `reference_map` 时，写入文件并追加 `--reference-map @target-reference-map.json`。

`overwrite` 会重建正文和全部 block ID，不保证保留评论等非正文对象。返回 warning 或 `partial_success` 时先核验最新内容；发生 revision conflict 时不要再次覆盖。

## 命令

```bash
# 列出历史版本
lark-cli docs +history-list --doc "<docx_url_or_token>" --page-size 20

# 回滚到指定 history_version_id（默认等待 30000ms）
lark-cli docs +history-revert --doc "<docx_url_or_token>" --history-version-id 42

# 查询回滚任务状态
lark-cli docs +history-revert-status --doc "<docx_url_or_token>" --task-id "<task_id>"
```

## 参数

- `--doc`：Docx URL/token，或可解析为 Docx 的 wiki URL
- `--history-version-id`：必须大于 0

## 返回值要点

`+history-list` 返回：

```json
{
  "entries": [
    {
      "revision_id": 42,
      "history_version_id": "11",
      "edit_time": "2026-06-22T12:24:45Z",
      "type": 1,
      "name": "版本名",
      "description": "版本说明",
      "editor_ids": ["ou_xxx"]
    }
  ],
  "has_more": true,
  "page_token": "page_token"
}
```

`+history-revert` 返回：

```json
{
  "task_id": "task_xxx",
  "status": "running",
  "history_version_id": "11",
  "poll_after_ms": 10000
}
```

`+history-revert-status` 返回：

```json
{
  "status": "partial_failed",
  "history_version_id": "11",
  "failed_block_tokens": ["blk_xxx"]
}
```

`status` 可能是 `running`、`done`、`partial_failed`、`failed`。当状态是 `partial_failed` 或 `failed` 时，优先检查 `failed_block_tokens`。
