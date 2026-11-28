# approval instances get

获取单个审批实例详情（用户级只读操作）：审批表单、当前节点、任务列表、审批动态和整体状态。

## 命令

```bash
lark-cli approval instances get --params '{"instance_code":"<INSTANCE_CODE>"}' --as user
```

## 返回要点

- `current_nodes`：当前所在节点。
- `tasks`：每个任务的处理人与状态。
- `operation_records`：操作时间线（转交、加签、撤回、抄送等）。
