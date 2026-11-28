# mail +decline-receipt

> **前置条件：** 先阅读 [`../../lark-shared/SKILL.md`](../../lark-shared/SKILL.md) 了解认证、全局参数和安全规则。

关闭收到邮件的已读回执请求 banner，**但不向发件人发送回执**。**本命令仅在对方邮件请求了已读回执（`READ_RECEIPT_REQUEST` 标签，系统 ID `-607`）时使用**。对齐飞书客户端上已读回执 banner 右侧的"不发送"按钮。

本 skill 对应 shortcut：`lark-cli mail +decline-receipt`。

## 与 `+send-receipt` 的区别

- `+send-receipt`：向发件人发一封已读回执。
- `+decline-receipt`（本命令）：只清除提示，发件人不会收到任何通知。

## 命令

```bash
# 标准用法
lark-cli mail +decline-receipt --message-id <message-id>
```

## 行为细节

- 先 `fetchFullMessage` 拉一遍原邮件校验：若 `label_ids` 中不含 `READ_RECEIPT_REQUEST`（也不含数字 `-607`），直接返回 `already_cleared: true`，**不发请求**，幂等。
- 标签存在时调 `PUT /user_mailboxes/<mailbox>/messages/<id>/modify`（`user_mailbox.message.modify`），body `{"remove_label_ids":["READ_RECEIPT_REQUEST"]}`。
- **不发任何外发邮件**：等价于飞书客户端"不发送"按钮——只清除本地标签，发件人不会收到任何通知。

## 返回值

标签已清除（无副作用）：

```json
{
  "ok": true,
  "data": {
    "message_id":             "原邮件 message ID",
    "decline_receipt_for_id": "原邮件 message ID",
    "declined":               false,
    "already_cleared":        true
  }
}
```

本次真正移除了标签：

```json
{
  "ok": true,
  "data": {
    "message_id":             "原邮件 message ID",
    "decline_receipt_for_id": "原邮件 message ID",
    "declined":               true
  }
}
```

## 注意

- 它只移除 `READ_RECEIPT_REQUEST` 一个标签，不改 `UNREAD`，不能当"标记已读"用。

## 相关命令

- `lark-cli mail +send-receipt` — 同意回执（发一封系统样式的已读回执邮件）
- `lark-cli mail +message` — 拉单封邮件（在 `label_ids` 里检查 `READ_RECEIPT_REQUEST`）
- `lark-cli mail +send --request-receipt` — 反向：**请求**别人回执
