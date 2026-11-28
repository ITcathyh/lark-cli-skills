# mail +forward

> **前置条件：** 先阅读 [`../../lark-shared/SKILL.md`](../../lark-shared/SKILL.md) 了解认证、全局参数和安全规则。

转发指定邮件，自动处理：
- 主题前缀 `Fwd: `（已含前缀时不重复）
- 自动拼接标准 “Forwarded message” 区块（From/Date/Subject/To + 原文）
- 支持纯文本和 HTML 转发

本 skill 对应 shortcut：`lark-cli mail +forward`。

## 草稿或发送

按 [`lark-mail：草稿、发送与授权`](../SKILL.md#草稿发送与授权) 选择草稿或直接发送；复杂 HTML、本地图片或格式安全不确定时读 [HTML 规范](lark-mail-html.md)。

## 命令

```bash
# 转发邮件（默认保存为草稿）
lark-cli mail +forward --message-id <邮件ID> --to 'alice@example.com' --body '<p>FYI，请看下面原邮件。</p>'

# 转发时插入内嵌图片（相对路径自动解析）
lark-cli mail +forward --message-id <邮件ID> --to 'alice@example.com' --body '<p>详见图示：<img src="./logo.png" /></p>'
```

## 参数说明

- `--to` 必填。
- `--body` 支持 `<img src="./local.png" />` 相对路径自动解析为内嵌图片（仅支持相对路径，不支持绝对路径）。`--inline` 用于手动指定 CID。
- `--plain-text`：纯文本模式下也会自动追加纯文本签名（HTML 签名经 `PlainTextFromHTML` 转换，内联图片丢弃）。
- `--signature-id`：签名附加到转发正文与引用块之间。
- `--attach`：当附件导致 EML 总大小超过 25 MB 时，超出部分自动上传为超大附件（HTML 邮件插入下载卡片，纯文本邮件追加下载链接），单个文件上限 3 GB。
- `--bcc` 与 `--event-*` 不兼容（见 `+send` 日程邀请约束）。
- `--mailbox`：可通过 `accessible_mailboxes` 查询可用邮箱。

> **日程约束**：`--event-*` 与 `--send-time` 不可同时使用；`--to` 和 `--cc` 收件人自动成为日程参与者（ATTENDEE），`--bcc` 收件人不计入参与者。

## 返回值

默认（草稿模式）：
```json
{
  "ok": true,
  "data": {
    "draft_id": "草稿ID",
    "tip": "draft saved. To send: lark-cli mail user_mailbox.drafts send --params '{...}'"
  }
}
```

`--confirm-send` 模式：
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

## 转发整个会话

`+forward` 操作的是单封邮件（`--message-id`），但转发整个会话时应 forward **会话中最后一条消息**，因为邮件客户端会将完整的回复链嵌套在最新一条中。典型流程：

```bash
# 1. 用 +triage 或 +thread 找到会话
lark-cli mail +thread --thread-id <THREAD_ID> --html=false --format json

# 2. 取最后一条消息的 message_id
#    messages 按时间升序排列，最后一条 = messages[-1].message_id

# 3. 转发该消息
lark-cli mail +forward --message-id <最后一条的message_id> --to 'recipient@example.com' --body '请过目'
```

## 实现说明

- 自动拉取原邮件后构建转发内容。
- 纯文本模式下会生成标准转发头块并附上原文文本。
- HTML 模式下会生成结构化转发块并尽量保留原 HTML 正文。

## 编辑转发草稿

转发草稿正文含引用区：用 [`+draft-edit`](lark-mail-draft-edit.md) 的 `set_reply_body` op 只替换撰写部分并保留引用区；`set_body` 全量替换（会覆盖引用区）。

## 相关命令

- `lark-cli mail +send` — 发送新邮件
- `lark-cli mail +reply` — 回复邮件
- `lark-cli mail user_mailbox.messages get` — 查看邮件详情
