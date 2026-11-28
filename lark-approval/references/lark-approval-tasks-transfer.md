
# approval tasks transfer

转交一个审批任务给其他用户处理（用户级写操作）。需要成对的 `instance_code` + `task_id`，来自 `tasks query`。

## 命令

```bash
lark-cli approval tasks transfer \
  --data '{"instance_code":"<INSTANCE_CODE>","task_id":"<TASK_ID>","transfer_user_id":"ou_xxx","comment":"转交给你处理"}' \
  --params '{"user_id_type":"open_id"}' \
  --as user \
  --yes
```

- `transfer_user_id` 的 ID 类型须与 `--params` 的 `user_id_type` 一致。
- `tasks query` 返回 `tasks[].support_api_operate=false` 的任务可能不支持通过 API 处理。
