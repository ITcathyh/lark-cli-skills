# approval instances initiated

查询当前用户已发起的审批实例列表（用户级只读操作），返回的 `instance_code` 供 `instances get` / `instances cancel` / `instances cc` 使用。

```bash
lark-cli approval instances initiated --params '{"definition_code":"<DEFINITION_CODE>","page_size":20}' --as user
```

`keyword` 非空时走搜索链路，空或仅空格时保持普通列表链路。

## 返回要点

- `definition_code` 与其他接口的 `approval_code` 是同一概念，可用于按定义筛选。
- `keyword` 搜索结果的排序与普通列表不同。
- `instance_status`：`1` 为进行中，`4` 为已撤销。
- `summaries`：实例摘要值，可辅助识别实例。
