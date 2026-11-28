# mail sent_messages recall

> **前置条件：** 先阅读 [`../../lark-shared/SKILL.md`](../../lark-shared/SKILL.md) 了解认证、全局参数和安全规则。

撤回已发送邮件，并查询异步撤回结果。

## 撤回条件

发送成功后，若发送响应中包含 `recall_available: true`，说明该邮件支持撤回（通常为 24 小时内已投递的邮件）。

- 定时发送中、尚未真正发出的邮件不能用撤回；应使用 `user_mailbox.drafts cancel_scheduled_send` 取消定时发送。
- 撤回是异步操作，`recall` 返回成功只表示请求已受理，实际结果必须通过 `get_recall_detail` 查询。

## 命令

```bash
# 1. 发送结果中确认可撤回
# data.recall_available == true

# 2. 发起撤回
lark-cli mail user_mailbox.sent_messages recall --as user \
  --params '{"user_mailbox_id":"me","message_id":"<message_id>"}'

# 3. 查询最终结果
lark-cli mail user_mailbox.sent_messages get_recall_detail --as user \
  --params '{"user_mailbox_id":"me","message_id":"<message_id>"}'
```

## 相关命令

- `lark-cli mail +send --confirm-send` — 发送新邮件，响应中可能包含 `recall_available`。
- `lark-cli mail +reply --confirm-send` — 发送回复，响应中可能包含 `recall_available`。
- `lark-cli mail +forward --confirm-send` — 发送转发，响应中可能包含 `recall_available`。
- `lark-cli mail user_mailbox.messages send_status` — 查询发送投递状态。
