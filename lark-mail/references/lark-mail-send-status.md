# 发送投递状态

> **前置条件：** 先阅读 [`../../lark-shared/SKILL.md`](../../lark-shared/SKILL.md) 了解认证、全局参数和安全规则。

发送后查询投递状态，处理发送拦截与定时发送。命令选择见 [`../SKILL.md`](../SKILL.md) 的“命令选择”章节。

## 立即发送

发送响应含非空 `message_id` 时可查询投递状态：

```bash
lark-cli mail user_mailbox.messages send_status \
  --params '{"user_mailbox_id":"me","message_id":"<发送返回的 message_id>"}'
```

结果在 `details[]` 中按收件人列出，`status`：0=未知, 1=正在投递, 2=投递失败重试, 3=退信, 4=投递成功, 5=待审批, 6=审批拒绝。

## 定时发送

定时发送（`--send-time`）在预定时间前 `send_status` 只返回"待发送"。预定时间前可取消：

```bash
lark-cli mail user_mailbox.drafts cancel_scheduled_send --params '{"user_mailbox_id":"me","message_id":"<message_id>"}'
```

**取消后邮件会变回草稿**，可继续编辑或重新发送。定时发送中的邮件不能用撤回。

## 发送被拦截

发送响应含 `automation_send_disable_reason` / `automation_send_disable_reference` 时，邮件未真正发出，而是被邮箱自动化设置拦截：前者是原因，后者是草稿打开链接。此时没有投递状态可查。

## 发送已有草稿

已创建的草稿用 `user_mailbox.drafts send` 发送，无需重新创建：

```bash
lark-cli mail user_mailbox.drafts send --params '{"user_mailbox_id":"me","draft_id":"<draft_id>"}'
```

## 相关命令

- `lark-cli mail +send --confirm-send` — 发送新邮件。
- `lark-cli mail +reply --confirm-send` / `+reply-all --confirm-send` — 发送回复。
- `lark-cli mail +forward --confirm-send` — 发送转发。
