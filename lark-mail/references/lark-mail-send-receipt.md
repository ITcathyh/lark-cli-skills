# mail +send-receipt

> **前置条件：** 先阅读 [`../../lark-shared/SKILL.md`](../../lark-shared/SKILL.md) 了解认证、全局参数和安全规则。

响应收到的已读回执请求。**本命令仅在对方邮件请求了已读回执（`READ_RECEIPT_REQUEST` 标签，系统 ID `-607`）时使用**，用于向原发件人发送一封短回复以告知"已阅读"。

本 skill 对应 shortcut：`lark-cli mail +send-receipt`。

## 回执条件

- 仅适用于 `label_ids` 含 `READ_RECEIPT_REQUEST` 的邮件；原邮件没有该标签时命令拒绝执行并报错。
- 回执会向原发件人披露已读状态，授权按 [共享确认规则](../../lark-shared/references/lark-shared-high-risk-approval.md)；仅阅读邮件不授权回执。

## 命令

```bash
# 标准用法：对指定 message-id 发回执
lark-cli mail +send-receipt --message-id <message-id> --yes
```

> **没有 `--body` 参数**：回执正文由命令自动生成，不可自定义；自由回复用 `mail +reply`。

## 行为细节

- **Subject**：按原邮件主题语言自动选前缀 —— <code>已读回执：&lt;原邮件主题&gt;</code>（zh）或 <code>Read receipt:&nbsp;&lt;原邮件主题&gt;</code>（en）。
- **正文**：自动生成纯文本 + HTML 双版本，包含原邮件主题、回执发件人地址、原邮件发送时间、阅读时间；语言随原邮件主题在 zh / en 间切换。
- **会话挂接**：自动设置 `In-Reply-To` 和 `References`，回执聚合到原邮件回复链。
- **系统回执标记**：命令带 `X-Lark-Read-Receipt-Mail` 头，后端据此打 `-608` 标签、在原会话清除"请求回执"状态；用 `+send` / `+reply` 手工拼的回执没有这个头，收信人看不到系统样式的回执。
- **即时发送**：不支持保存草稿；单次调用只回执一封。

## 返回值

```json
{
  "ok": true,
  "data": {
    "message_id":             "回执邮件的 message ID",
    "thread_id":              "挂到原会话的 thread ID",
    "receipt_for_message_id": "原邮件的 message ID"
  }
}
```

`message_id` 可用于后续 `send_status` 查询投递状态。

## 筛出请求回执的邮件

```bash
lark-cli mail +triage --folder INBOX --labels --format json \
  | jq '.messages[] | select((.labels // "") | split(",") | index("READ_RECEIPT_REQUEST")) | {message_id, subject, from}'
```

## 相关命令

- `lark-cli mail +message` — 拉单封邮件（在 `label_ids` 里检查 `READ_RECEIPT_REQUEST`）
- `lark-cli mail +send --request-receipt` — 反向：**请求**别人回执
- `lark-cli mail user_mailbox.messages send_status` — 查询回执邮件的投递状态
