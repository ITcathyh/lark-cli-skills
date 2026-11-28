# minutes +todo

> 本命令操作妙记内的 AI 待办，不是飞书任务（Task）；妙记待办不走 `lark-cli task`。

对妙记中的待办做新增 / 更新 / 删除（单条或批量）。写操作。

本 skill 对应 shortcut：`lark-cli minutes +todo`（调用 `POST /open-apis/minutes/v1/minutes/{minute_token}/todo`）。

## 典型触发表达

- "给这条妙记加一条/多条待办"
- "把某条待办改成……"
- "标记某条待办为已完成 / 取消完成"
- "删除某条待办"

## 命令

```bash
# 单条：新增
lark-cli minutes +todo --minute-token obcnxxxxxxxxxxxxxxxxxxxx --operation add --todo "跟进预算审批" --is-done=false --as user

# 批量：混合增删改
lark-cli minutes +todo --minute-token obcnxxxxxxxxxxxxxxxxxxxx --as user --todos '[{"operation":"add","content":"新待办","is_done":false},{"operation":"update","todo_id":"1234567890","content":"已更新","is_done":true},{"operation":"delete","todo_id":"9876543210"}]'
```

## 单条模式

| `--operation` | 必填参数 | 禁止参数 |
|---------------|----------|----------|
| `add` | `--todo` + `--is-done` | `--todo-id` |
| `update` | `--todo-id` + `--todo` + `--is-done` | — |
| `delete` | `--todo-id` | `--todo`、`--is-done` |

## 批量模式：`--todos`

每条元素字段与 API `todo_items[]` 一致：

| JSON 字段 | add | update | delete |
|-----------|-----|--------|--------|
| `operation` | 必填 | 必填 | 必填 |
| `content` | 必填 | 必填 | 禁止 |
| `is_done` | 必填 | 必填 | 禁止 |
| `todo_id` | 禁止 | 必填 | 必填 |

数组顺序会原样写入请求体；端上展示顺序仍可能受完成状态分组影响。

## 核心约束

### 1. 待办 id 如何获取

`lark-cli minutes +detail --minute-tokens <token> --todo` 返回的每条待办带 `todo_id` 字段。

### 2. 负责人 / `@` 提及

妙记待办只有 `content` 和 `is_done`，没有独立的负责人字段。负责人以内联纯文本写进内容，如 `--todo "跟进预算审批 @王小明"`；接口不会把它转换成可点击的用户提及，字面 `@我` 也不会解析成当前用户。当前用户姓名可用 `lark-cli contact +get-user --as user` 取得。创建时的 `--as` 身份与负责人无关。

### 3. 所需权限

| 身份 | 所需 scope |
|------|-----------|
| user | `minutes:minutes:update` |

## 输出结果

```json
{
  "minute_token": "obcnxxxxxxxxxxxxxxxxxxxx",
  "count": 2,
  "updated": true
}
```

单条模式额外包含 `"operation": "add"`。

## 常见错误与排查

| 错误现象 | 解决方案 |
|---------|---------|
| `todos[i]` 校验失败 | 检查该条 `operation` 与字段组合 |
| `error.subtype` = `permission_denied` | 妙记资源无编辑权，需妙记所有者授权；不是 scope 问题，`auth login --scope` 无效 |
| `error.subtype` = `quota_exceeded` | 该妙记生成时 ASR/AI 额度已用尽，AI 待办未完整生成，改待办无法落库；额度详情在妙记详情页，CLI 无法补充额度，重试不会成功 |

## 相关场景
- [生成和修改妙记](../scenes/create-and-edit-minutes.md)
