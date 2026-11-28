# slides history（历史版本与回滚）

用于查看 Slides XML presentation 历史版本、按 `history_version_id` 回滚，以及查询回滚任务状态。

`entries[].edit_time` 是 UTC RFC3339 时间字符串（例如 `2026-06-22T12:24:45Z`）。

## ID 与匹配

- `+history-revert` 只接受 `history_version_id`（对应服务端 `minor_history.version`，必须大于 0），不能传 `revision_id`。
- `revision_id` 在历史列表里不唯一：同一个 `revision_id` 可能对应多条 `history_version_id`，且可能跨页出现。按 `revision_id` 或时间点定位时，在 `entries[]` 中按 `revision_id` / `edit_time` 筛选，`has_more=true` 时用 `page_token` 继续翻页。

## 命令

```bash
# 列出历史版本
lark-cli slides +history-list --presentation "<slides_url_or_token>" --page-size 20

# 发起回滚任务，立即返回 task_id
lark-cli slides +history-revert --presentation "<slides_url_or_token>" --history-version-id 42

# 查询回滚任务状态
lark-cli slides +history-revert-status --presentation "<slides_url_or_token>" --task-id "<task_id>"
```

## 异步语义

- `+history-revert` 立即返回 `task_id`，回滚在服务端异步执行；返回即表示任务已创建，再次调用会发起新的回滚。
- `status` 为 `running` 时，按响应中的 `poll_after_ms` 间隔调用 `+history-revert-status`；`done`、`partial_failed`、`failed` 为终态。
- 状态查询失败或超时不代表回滚失败，任务仍可能在运行。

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

`partial_failed` / `failed` 时，未恢复的块列在 `failed_block_tokens`。
