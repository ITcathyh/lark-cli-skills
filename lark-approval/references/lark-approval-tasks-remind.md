# approval tasks remind

对审批实例中的指定任务发起催办（用户级写操作）。`instance_code` 与要催办的 `task_ids` 来自 `tasks query` 或 `instances get`。

## 命令

```bash
lark-cli approval tasks remind \
  --data '{"instance_code":"<INSTANCE_CODE>","task_ids":["<TASK_ID>"],"comment":"请尽快审批该单据"}' \
  --as user \
  --yes
```

- `task_ids` 必须都属于该 `instance_code` 的实例。
