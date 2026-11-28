# task +search

> **Note:** User identity only (`--as user`).

Search tasks by keyword and optional filters.

## Recommended Commands

```bash
# Search incomplete tasks assigned to specific users
lark-cli task +search --assignee "ou_xxx,ou_yyy" --completed=false
```

If `--query` is omitted, at least one filter must be provided.
