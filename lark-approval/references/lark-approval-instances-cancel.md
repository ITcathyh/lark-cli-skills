# approval instances cancel

撤回一个已发起的审批实例（用户级写操作）。`instance_code` 来自 `instances initiated` 或 `tasks query`。

## 命令

```bash
lark-cli approval instances cancel \
  --data '{"instance_code":"<INSTANCE_CODE>"}' \
  --as user \
  --yes
```

- 撤回的是审批实例，只需要 `instance_code`，不需要 `task_id`。
- 已通过、已拒绝、已撤销或已终止的实例通常无法再撤回。
