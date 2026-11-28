# mail +send

> **前置条件：** 先阅读 [`../../lark-shared/SKILL.md`](../../lark-shared/SKILL.md) 了解认证、全局参数和安全规则。

发送新邮件，支持：
- 纯文本或 HTML 正文
- 抄送/密送
- 本地文件附件（`--attach`）
- 内嵌图片（`--inline`，CID 可用随机字符串）

本 skill 对应 shortcut：`lark-cli mail +send`。

## 草稿或发送

按 [`lark-mail：草稿、发送与授权`](../SKILL.md#草稿发送与授权) 选择草稿或直接发送；复杂 HTML、本地图片或格式安全不确定时读 [HTML 规范](lark-mail-html.md)。

## 命令

```bash
# 保存为草稿（默认行为，不发送）
lark-cli mail +send --to 'alice@example.com' --subject '周报' \
  --body '<p>本周进展：</p><ul><li>完成 A 模块</li><li>修复 3 个 bug</li></ul>'

# 保存带内嵌图片的草稿（相对路径自动解析）
lark-cli mail +send --to 'alice@example.com' --subject '预览图' --body '<img src="./logo.png" />'
```

## 参数说明

- `--to` 必填。
- `--body` 支持 `<img src="./local.png" />` 相对路径自动解析为内嵌图片（仅支持相对路径，不支持绝对路径）。`--inline` 用于手动指定 CID。
- `--plain-text`：纯文本模式下也会自动追加纯文本签名（HTML 签名经 `PlainTextFromHTML` 转换，内联图片丢弃）。
- `--mailbox`：可通过 `accessible_mailboxes` 查询可用邮箱。

### 日程邀请约束

使用 `--event-*` 时需满足以下条件：

- `--event-summary`、`--event-start`、`--event-end` 必须同时出现或同时不出现
- 与 `--send-time` 互斥，不可同时使用（日程邀请必须立即发送，否则收件人可能在日程开始后才收到）
- 不可与 `--bcc` 同时使用：日程参会人（ATTENDEE）仅来自 To 和 Cc，Bcc 收件人不在参会人列表中、无法 RSVP，且该组合将导致邮件发送失败。需要邀请某人参加日程请用 `--to` 或 `--cc`；如只想告知而不邀请，请单独发一封无日程的邮件

## 返回值

**草稿模式（默认）：**

```json
{
  "ok": true,
  "data": {
    "draft_id": "草稿ID",
    "tip": "draft saved. To send: lark-cli mail user_mailbox.drafts send --params '{...}'"
  }
}
```

**发送模式（`--confirm-send`）：**

```json
{
  "ok": true,
  "data": {
    "message_id": "邮件ID",
    "thread_id": "会话ID"
  }
}
```

可选字段：

- `automation_send_disable_reason` / `automation_send_disable_reference`：发送被邮箱自动化设置拦截时返回的原因和草稿打开链接；此时邮件未发出
- `recall_available` / `recall_tip`：该邮件可撤回，撤回见 [lark-mail-recall](lark-mail-recall.md)

投递状态查询、定时发送与取消见 [lark-mail-send-status](lark-mail-send-status.md)。

## 实现说明

- **超大附件**：当附件导致 EML 总大小（headers + body + inline images + attachments，base64 编码后）超过 25 MB 时，超出的文件自动通过 `medias/upload_*` API 上传到云端。HTML 邮件插入与飞书客户端一致的下载卡片；纯文本邮件追加包含文件名、大小和下载链接的文本块。单个文件上限 3 GB，总附件数量上限 250 个。

## 相关命令

- `lark-cli mail +reply` — 回复邮件
- `lark-cli mail +reply-all` — 回复全部
- `lark-cli mail +forward` — 转发邮件
- `lark-cli mail user_mailbox.messages list` — 列出邮件
