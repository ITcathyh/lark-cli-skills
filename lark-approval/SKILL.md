---
name: lark-approval
version: 1.2.0
description: "飞书审批：查询审批定义、待办/已办与实例，发起原生审批，执行同意、拒绝、转交、退回、撤回、催办、加签和抄送。不创建审批定义；普通任务待办走 lark-task。"
metadata:
  requires:
    bins: ["lark-cli"]
  cliHelp: "lark-cli approval --help"
---


先读 [lark-shared](../lark-shared/SKILL.md) 的公共执行规则。

审批操作显式使用 `--as user`。按下表读取命令 reference；当前 CLI 与文档冲突时查 `--help` / `schema`。

审批单据、审批待办/已办和审批实例属于本 skill；普通任务待办走 [lark-task](../lark-task/SKILL.md)。

## 选哪个命令

| 想做什么 | 命令 | 按需读取 reference                                                                  |
|---|---|---------------------------------------------------------------------------------|
| 搜可发起定义 | `approvals search` | [`lark-approval-approvals-search.md`](references/lark-approval-approvals-search.md) |
| 看审批定义详情/提单前确认表单与流程 | `approvals get` | [`lark-approval-approvals-get.md`](references/lark-approval-approvals-get.md)   |
| 发起原生审批实例/提交请假审批/提交报销审批/创建审批实例 | `instances create` | [`lark-approval-initiate.md`](references/lark-approval-initiate.md)             |
| 查/搜待办、已办 | `tasks query`（`topic`：1待办 2已办 17未读 18已读） | [`lark-approval-tasks-query.md`](references/lark-approval-tasks-query.md)       |
| 看表单/进度/当前节点 | `instances get` | [`lark-approval-instances-get.md`](references/lark-approval-instances-get.md)   |
| 同意审批 | `tasks approve` | [`lark-approval-tasks-approve.md`](references/lark-approval-tasks-approve.md)   |
| 拒绝审批 | `tasks reject` | [`lark-approval-tasks-reject.md`](references/lark-approval-tasks-reject.md)     |
| 转交审批 | `tasks transfer` | [`lark-approval-tasks-transfer.md`](references/lark-approval-tasks-transfer.md) |
| 加签审批 | `tasks add_sign` | [`lark-approval-tasks-add-sign.md`](references/lark-approval-tasks-add-sign.md) |
| 退回审批 | `tasks rollback` | [`lark-approval-tasks-rollback.md`](references/lark-approval-tasks-rollback.md) |
| 催办审批 | `tasks remind` | [`lark-approval-tasks-remind.md`](references/lark-approval-tasks-remind.md)     |
| 撤回已发起审批 | `instances cancel` | [`lark-approval-instances-cancel.md`](references/lark-approval-instances-cancel.md) |
| 给审批实例追加抄送 | `instances cc` | [`lark-approval-instances-cc.md`](references/lark-approval-instances-cc.md)     |
| 按定义/关键词查已发起审批 | `instances initiated` | [`lark-approval-instances-initiated.md`](references/lark-approval-instances-initiated.md) |

## 执行与状态变化

- 发起审批按 [提单工作流](references/lark-approval-initiate.md) 获取定义、表单与节点参数。
- 处理已有任务需要成对的 `instance_code` + `task_id`，来自 `tasks query`；表单、当前节点、退回目标和任务状态在 `instances get`。
- 写操作授权与确认 flag 按 [共享规则](../lark-shared/references/lark-shared-high-risk-approval.md)。
- `1395001` 表示任务状态异常或写前置校验失败，可能已被处理、状态改变或当前用户不再有操作资格；原参数重复提交不会改变结果，当前状态用 `instances get` 查看。

## 不在本 skill 范围

创建审批定义（走飞书客户端或审批管理后台）；三方定义发起（`is_external=true`，只能通过返回的 `create_link` 发起）；非审批类待办 → [`lark-task`](../lark-task/SKILL.md)；`approval` 域未封装的其他审批 OpenAPI → [`lark-openapi-explorer`](../lark-openapi-explorer/SKILL.md)
