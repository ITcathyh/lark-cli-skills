# mail +reply-all

> **前置条件：** 先阅读 [`../../lark-shared/SKILL.md`](../../lark-shared/SKILL.md) 了解认证、全局参数和安全规则。

回复全部会自动处理：
- 自动聚合原邮件发件人、原 To、原 Cc
- 自动排除当前用户地址，避免回给自己
- 自动维护会话头（`In-Reply-To` / `References`）

本 skill 对应 shortcut：`lark-cli mail +reply-all`。

## 草稿或发送

按 [`lark-mail：草稿、发送与授权`](../SKILL.md#草稿发送与授权) 选择草稿或直接发送；复杂 HTML、本地图片或格式安全不确定时读 [HTML 规范](lark-mail-html.md)。

## 命令

```bash
# 回复全部（默认保存为草稿）
lark-cli mail +reply-all --message-id <邮件ID> --body '<p><b>已完成</b>，详见下方说明。</p>'

# 回复全部时插入内嵌图片（相对路径自动解析）
lark-cli mail +reply-all --message-id <邮件ID> --body '<p>详见图示：<img src="./logo.png" /></p>'
```

## 参数说明

- `--body` 支持 `<img src="./local.png" />` 相对路径自动解析为内嵌图片（仅支持相对路径，不支持绝对路径）。`--inline` 用于手动指定 CID。
- `--plain-text`：纯文本模式下也会自动追加纯文本签名（HTML 签名经 `PlainTextFromHTML` 转换，内联图片丢弃）。
- `--signature-id`：签名附加到回复正文与引用块之间。
- `--attach`：当附件导致 EML 总大小超过 25 MB 时，超出部分自动上传为超大附件（HTML 邮件插入下载卡片，纯文本邮件追加下载链接），单个文件上限 3 GB。
- `--bcc` 与 `--event-*` 不兼容（见 `+send` 日程邀请约束）。
- `--remove`：按传入顺序处理。
- `--mailbox`：可通过 `accessible_mailboxes` 查询可用邮箱。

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

## 实现说明

- 自动收件人规则：原发件人优先进入 To，原 To/Cc 进入 Cc。
- 地址会去重（大小写不敏感）。
- 自动排除当前用户地址（enterprise email），并叠加 `--remove` 规则。
- 通过 raw EML 维护会话头并尽量复用原 `thread_id`。

## 相关命令

- `lark-cli mail +reply` — 仅回复发件人
- `lark-cli mail +forward` — 转发邮件
- `lark-cli mail user_mailbox.messages get` — 查看邮件详情
