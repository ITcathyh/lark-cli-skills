# 审批提单

`instances create` 需要 `approval_code`、按定义组装的 `form` 和节点审批人参数。控件 `value` 结构见 [控件参数](lark-approval-instance-form-control-parameters.md)，各值的来源见 [值来源](lark-approval-instance-value-sourcing.md)。人员参数用 open_id，姓名/邮箱通过 lark-contact 解析。

## 1. 搜索可发起审批定义

```bash
lark-cli approval approvals search --data '{"keyword":"请假"}'
```

目标定义 `is_external=true` 时是三方定义，不能走原生 `instances create`，只能通过返回的 `create_link` 发起。

## 2. 获取审批定义详情

```bash
lark-cli approval approvals get \
  --params '{"approval_code":"7C468A54-8745-2245-9675-08B7C63E7A85"}'
```

返回中：

- `approval_name`: 审批定义名称。
- `form`: 表单定义快照，用于识别控件 `id`、`type`、选项值范围以及明细子控件结构；不是创建实例时可直接原样提交的 payload 模板。
- `node_list`: 流程节点信息，是 `node_approver_list` / `node_cc_list` 的 key 与是否必须补审批人的来源。

## 3. 组装 `form`

`instances create --data.form` 是可选字段；传入时必须是压缩转义后的 JSON 数组字符串。定义包含需要提交的控件时必须传入。

- 每个控件至少包含 `id`、`type`、`value`；定义快照里的其他字段不能照搬。
- 单选/多选控件提交的是选项 `value`，取自 `approvals.get.form` 的选项定义。
- `contact`、`department`、`fieldList`、`dateInterval`、`amount`、`telephone`、`document` 等控件的 `value` 结构各不相同，按 [控件参数](lark-approval-instance-form-control-parameters.md) 组装。
- 创建实例 API 不支持的控件见 [控件参数](lark-approval-instance-form-control-parameters.md) 中「审批实例 API 不支持的控件」（如 `text`、`account`、`serialNumber`、`tripGroup`、`remedyGroupV2`）；定义含这些控件时不能仅通过 API 完整提单。

### 高频控件速查

- `input` / `textarea`: `value` 是字符串
- `date`: `value` 是 RFC3339 时间字符串
- `dateInterval`: `value` 是对象，包含 `start` / `end` / `interval`
- `radio` / `radioV2`: `value` 是单个选项值，取定义详情里的 `option.value`；关联外部选项时传 `options.id`
- `checkbox` / `checkboxV2`: `value` 是选项值数组
- `number`: `value` 是数字
- `amount`: `value` 是数字，还要带 `currency`
- `formula`: `value` 必须与定义中的公式结果匹配，否则会报错
- `contact`: `open_ids` 传 open_id 数组（`value` 字段对应 user_id）
- `connect`: `value` 是关联审批实例 `instance_code` 数组
- `document`: `value` 是对象，至少含 `token` 和 `type=docx`
- `attachmentV2` / `image` / `imageV2`: `value` 是上传文件后得到的 file code 数组
- `fieldList`: `value` 是二维数组，子项继续按各自控件类型组装
- `department`: `value` 是对象数组，元素字段名为 `open_id`，其值填写部门的 `open_department_id`
- `telephone`: `value` 是对象，包含 `countryCode` 和 `nationalNumber`
- `address`: `value` 是对象数组，至少包含地理库 `id`，可选 `detailAddress`

`leaveGroupV2`、`workGroup`、`outGroup`、`shiftGroup` 等控件组内部嵌套 `radioV2`、`date`、`fieldList`、`image`、`contact` 等子控件，不能当成普通字符串或扁平对象提交；子控件 ID 从 `approvals.get.form` 取，`value` 按 [控件参数](lark-approval-instance-form-control-parameters.md) 中对应控件组的示例组装。

## 4. 组装节点参数

从 `node_list` 推导：

- 节点 `need_approver=true` 时，必须在 `node_approver_list` 中补该节点的审批人。
- `key` 优先取 `custom_node_id`；不存在时用 `node_id`。
- `value` 是审批人 `open_id` 列表。
- `approver_chosen_multi=false` 的节点只允许一个审批人 `open_id`。
- `node_cc_list` 可选，`key/value` 规则与 `node_approver_list` 相同。

## 5. 创建审批实例

```bash
lark-cli approval instances create \
  --data '{
    "approval_code":"7C468A54-8745-2245-9675-08B7C63E7A85",
    "form":"[{\"id\":\"widget1\",\"type\":\"input\",\"value\":\"请假半天\"}]",
    "node_approver_list":[
      {
        "key":"manager_node_id",
        "value":["ou_xxx"]
      }
    ]
  }' \
  --as user \
  --yes
```

成功返回 `instance_code` 与 `instance_link`。字段全集以 `lark-cli schema approval.instances.create` 为准。
