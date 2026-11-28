# approval tasks reject

拒绝一个审批任务（用户级写操作）。需要成对的 `instance_code` + `task_id`，来自 `tasks query`。

## 命令

```bash
lark-cli approval tasks reject \
  --data '{"instance_code":"<INSTANCE_CODE>","task_id":"<TASK_ID>","comment":"拒绝，信息不完整"}' \
  --as user \
  --yes
```

- `tasks query` 返回 `tasks[].support_api_operate=false` 的任务可能不支持通过 API 处理。
