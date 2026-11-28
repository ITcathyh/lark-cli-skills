---
name: lark-task
version: 1.0.0
description: "飞书任务：管理任务、子任务、清单/分组、成员、提醒、附件及任务智能体主页和记录。审批待办走 lark-approval；妙记内的 AI 待办走 lark-meeting。"
metadata:
  requires:
    bins: ["lark-cli"]
  cliHelp: "lark-cli task --help"
---

# task (v2)

先读 [lark-shared](../lark-shared/SKILL.md) 的公共执行规则。

## 命令选择

先从下方索引选命令；没有匹配项或遇到 `unknown_subcommand` 时查 `lark-cli task --help`。原生命令用 `schema task.<resource>.<method>` 获取参数。

### 分组与清单

- 飞书任务语境中的“分组 / groups”对应 `sections`；任务清单对应 `tasklists`。
- “我的任务”下的分组：`task sections list --resource-type my_tasks --as user`，不传 `--resource-id`；某清单下的分组：`--resource-type tasklist --resource-id <tasklist_guid>`。
- 组内任务：`task sections tasks --section-guid <section_guid>`；分组名称到 `section_guid` 通过 `sections list` 返回的 `name` / `guid` 对应。详见 [分组操作参考](references/lark-task-sections.md)。

### 搜索与待办归属

- `+search` 按关键词搜索；只有时间、完成状态、创建人等范围条件时可用列表：我负责的 `+get-my-tasks`，我创建/关注/相关的 `+get-related-tasks`。
- 清单有名称关键词用 `+tasklist-search`；只有创建人/时间条件时用原生 `tasklists.list`，分页并按返回字段筛选。
- `+search` 不自动限定与我相关；需要时显式传当前用户 open_id 给 `--assignee`、`--creator` 或 `--follower`。
- 审批待办 → [lark-approval](../lark-approval/SKILL.md)；妙记/会议纪要内的 AI 待办、`minute_token` 或 `/minutes/` URL → [lark-meeting](../lark-meeting/SKILL.md) 的 `minutes +todo`。
- 飞书任务中心、清单、子任务、截止时间/提醒或 `client/todo/task?guid=` → 本 skill。

### 数据约束

- 只有设置了 `due`（截止时间）才能设置 `repeat_rule`（重复规则）和 `reminder`（提醒时间）。
- 同时设置 `start` 和 `due` 时，开始时间必须小于或等于截止时间。
- 应用身份（tenant_access_token）无法跨租户添加任务成员。
- 任务与清单的人员字段（负责人、创建人、owner、member 等）只返回 `id`（如 open_id），姓名通过 [lark-contact](../lark-contact/SKILL.md) 解析。

### Task GUID

- 用于更新/操作任务的 `guid` 是任务的全局唯一标识，不是客户端展示的任务编号（例如 `t104121` / `suite_entity_num`）。
- 任务 applink（`.../client/todo/task?guid=...`）和清单 applink 的 URL query 参数 `guid` 即对应的 task guid / `tasklist_guid`；`+update`、`+complete` 也可直接接收包含 `guid=` 的任务 applink。
- 清单内任务：`lark-cli task tasklists tasks --params '{"tasklist_guid":"<tasklist_guid>"}' --as user`，返回任务的 `guid`。
- `+update` 返回 `updated_fields` 和每个任务的服务端 `confirmed` 字段；`+complete` 返回 `status`、`completed_at`、`already_completed`，可据此确认写入结果。

| Shortcut | 说明 |
|----------|------|
| [`+create`](references/lark-task-create.md) | create a task |
| [`+update`](references/lark-task-update.md) | update task attributes |
| [`+set-ancestor`](references/lark-task-set-ancestor.md) | set or clear a task ancestor |
| [`+comment`](references/lark-task-comment.md) | add a comment to a task |
| [`+complete`](references/lark-task-complete.md) | mark a task as complete |
| [`+reopen`](references/lark-task-reopen.md) | reopen a completed task |
| [`+assign`](references/lark-task-assign.md) | assign or remove task members |
| [`+followers`](references/lark-task-followers.md) | manage task followers |
| [`+reminder`](references/lark-task-reminder.md) | manage task reminders |
| [`+get-my-tasks`](references/lark-task-get-my-tasks.md) | List tasks assigned to me |
| [`+get-related-tasks`](references/lark-task-get-related-tasks.md) | list tasks related to me |
| [`+search`](references/lark-task-search.md) | search tasks |
| [`+upload-attachment`](references/lark-task-upload-attachment.md) | upload a local file as an attachment to a task |
| [`+tasklist-create`](references/lark-task-tasklist-create.md) | create a tasklist and optionally add tasks |
| [`+tasklist-search`](references/lark-task-tasklist-search.md) | search tasklists |
| [`+tasklist-task-add`](references/lark-task-tasklist-task-add.md) | add tasks to a tasklist |
| [`+tasklist-members`](references/lark-task-tasklist-members.md) | manage tasklist members |

## API Resources

```bash
lark-cli schema task.<resource>.<method>   # 查看 --params / --data 参数结构
lark-cli task <resource> <method> [flags] # 调用 API
```
