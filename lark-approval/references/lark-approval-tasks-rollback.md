# approval tasks rollback

将一个审批任务退回到指定节点（用户级写操作）。需要成对的 `instance_code` + `task_id`（来自 `tasks query`）和目标节点 `node_ids`。

## 命令

```bash
# 退回到单个节点
lark-cli approval tasks rollback \
  --data '{"instance_code":"<INSTANCE_CODE>","task_id":"<TASK_ID>","node_ids":["<NODE_ID>"],"comment":"请补充附件后重新提交"}' \
  --as user \
  --yes
```

传多个候选节点 ID 以实际审批定义支持情况为准。

- `node_ids` 必填，不会自动退回上一步；发起节点 ID 为 `START`。可退回的目标因审批定义而异，节点信息见 `instances get`。
- `tasks query` 返回 `tasks[].support_api_operate=false` 的任务可能不支持通过 API 处理。
