# approval instances cc

给一个审批实例追加抄送人（用户级写操作）。`instance_code` 来自 `instances initiated` 或 `tasks query`。

## 命令

```bash
lark-cli approval instances cc \
  --data '{"instance_code":"<INSTANCE_CODE>","cc_user_ids":["ou_xxx"],"comment":"抄送给你知悉"}' \
  --params '{"user_id_type":"open_id"}' \
  --as user \
  --yes
```

- 抄送的是审批实例，只需要 `instance_code`，不需要 `task_id`。
- `cc_user_ids` 的 ID 类型须与 `--params` 的 `user_id_type` 一致。
