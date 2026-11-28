# task +get-related-tasks

> **Note:** User identity only (`--as user`).
>
> **Pagination / Time Cursor:** `page_token` is the task `updated_at` cursor in microseconds. A start-time boundary converted to microseconds can be passed as `--page-token` to start from that point instead of scanning from the beginning. Pagination is capped at 40 pages (`--page-all` / `--page-limit`).

List tasks related to the current user.

## Recommended Commands

```bash
# List incomplete related tasks starting from a page token
lark-cli task +get-related-tasks --include-complete=false --page-token "1752730590582902"
```

> **Pagination Note for Client-side Filters:** When `--created-by-me` or `--followed-by-me` is used, filtering happens locally after each upstream related-task page is fetched. The returned `has_more` and `page_token` still describe the upstream cursor, so later pages may contain more matching tasks, or may contain none.
