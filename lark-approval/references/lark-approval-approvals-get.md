# approval approvals get

获取单个审批定义详情（用户级只读操作）。适合在发起审批实例前，先确认审批名称、表单控件结构、选项值范围以及流程节点信息。

## 命令

```bash
lark-cli approval approvals get --params '{"approval_code":"<APPROVAL_CODE>"}' --as user
```

`approval_code` 通常来自 `approval approvals search` 的结果：

```bash
lark-cli approval approvals search --data '{"keyword":"请假"}' --as user
```

## form 的使用重点

`instances create` 需要的控件 `id`、`type`、选项值来自这里的 `form`：

| 字段 / 结构 | 说明 |
|------|------|
| `form[].id` | 控件 ID；后续创建实例时必须使用 |
| `form[].type` | 控件类型，例如 `input`、`date`、`radio`、`checkbox`、`fieldList` |
| `form[].value` / 选项定义 | 用来识别可选值范围、默认值或选项值 |
| 明细 / 子控件结构 | 用于识别 `fieldList`、控件组等复杂控件的子字段结构 |

**注意：`approvals.get.form` 不是 `instances.create` 可直接复用的 payload 模板。** 它是“定义快照”，主要用于识别字段结构与选项值范围。

`node_list` 给出节点 key 与是否需要补审批人，用法见 [`lark-approval-initiate.md`](lark-approval-initiate.md)；控件 `value` 结构见 [`lark-approval-instance-form-control-parameters.md`](lark-approval-instance-form-control-parameters.md)。
