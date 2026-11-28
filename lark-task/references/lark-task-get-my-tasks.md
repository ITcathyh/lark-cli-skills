# task +get-my-tasks

`--query` matches the task summary (exact match first, then partial match), so a task known only by name can be located here.

> **Note:** User identity only (`--as user`). User fields (assignee, creator, etc.) only contain an `id` (e.g. open_id).

List tasks assigned to the current user, with support for filtering by completion status, creation time, and due date.

> **Pending vs all tasks:** When `--complete` is not provided, the result contains **both completed and incomplete tasks**; `--complete=false` returns only incomplete tasks.

## Recommended Commands

```bash
# Search for a specific task by name
lark-cli task +get-my-tasks --query "Lobster No. 1"

# Pending-only with a due-date upper bound (e.g. end of today / this week)
lark-cli task +get-my-tasks --complete=false --due-end "2026-03-27T23:59:59+08:00"
```
