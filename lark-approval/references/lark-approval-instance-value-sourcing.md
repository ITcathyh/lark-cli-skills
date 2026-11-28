# 审批提单值来源

`approval_code`、`is_external`、`create_link` 来自 `approval approvals search`；控件 `id`、`type`、选项值、子控件结构来自 `approval approvals get` 的 `form`；节点 key、`need_approver`、`approver_chosen_multi` 来自 `node_list`。其余值的来源如下。

| 控件 | 值 | 来源 |
|------|----|------|
| 联系人 `contact` | `open_ids` | 姓名、邮箱或账号经 `lark-contact` 解析为 `open_id` |
| 部门 `department` | `open_department_id` | 用户直接提供，或经 `lark-openapi-explorer` 调通讯录接口查人员所属部门，取得 `open_department_id`；一个人可能属于多个部门 |
| 附件 `attachmentV2`、图片 `image` / `imageV2` | 文件上传后的 file code | `lark-cli approval` 没有上传命令，需由用户提供或另行上传取得 |
| 文档 `document` | `token`（文档 `document_id`） | 用户提供，或从飞书文档链接中提取 |
| 关联审批 `connect` | 关联实例的 `instance_code` | 用户提供，或从 `instances initiated` / `tasks query` 结果取得 |
| 地址 `address` | 地理库 `id` | 用户提供；本 skill 没有封装取得地理库 `id` 的命令 |

展示文案不是可提交值；单选/多选及控件组内的业务枚举值从 `approvals get` 返回的选项结构中取。
