# approval tasks query

查询当前用户的审批任务列表，可用于查看待办、已办、知会等分组。只读操作，不会修改审批状态。

## 命令

```bash
# 查询待办审批
lark-cli approval tasks query --params '{"topic":"1"}' --as user
```

## 要点

- 返回的 `task_id` + `instance_code` 成对用于 `tasks approve` / `reject` / `transfer` / `add_sign` / `rollback`。
- 当前用户已发起的审批实例用 `instances initiated` 查；`tasks query` 按任务分组（`topic`）拉取。
- `keyword` 非空时走搜索链路，空或仅空格时保持普通列表链路；搜索排序和普通列表排序不同，按搜索服务结果为准。
