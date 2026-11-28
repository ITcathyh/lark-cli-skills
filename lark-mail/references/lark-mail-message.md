# mail +message

> **前置条件：** 先阅读 [`../../lark-shared/SKILL.md`](../../lark-shared/SKILL.md) 了解认证、全局参数和安全规则。

读取指定邮件的完整内容，包括邮件头、正文（纯文本 + 可选 HTML）以及统一的 `attachments` 列表（涵盖普通附件和内嵌图片）。

CLI 分两阶段构建最终 JSON：
- 安全的邮件元数据字段直接透传
- 正文、附件和辅助字段由 shortcut 派生

本 skill 对应 shortcut `lark-cli mail +message`，内部步骤：
1. `GET /open-apis/mail/v1/user_mailboxes/{mailbox}/messages/{message_id}` — 获取完整邮件内容

## 命令

```bash
# 读取一封邮件（默认包含 HTML 正文）
lark-cli mail +message --message-id <message-id>
```

## 注意事项

- JSON 输出中 `body_html` 里的 `<` / `>` 可能显示为 `\u003c` / `\u003e`（JSON 安全转义，内容不变，`jq -r` 可还原）。
- `mail +message` 默认不再获取附件/图片下载 URL。这样可以保持邮件详情读取更轻量，调用方可按需单独请求 URL。
- 查看原始 HTML：

```bash
# jq -r 自动处理 JSON 转义，输出原始 HTML
lark-cli mail +message --message-id <id> --format json | jq -r '.data.body_html'
```

## 典型场景

### 读取邮件后回复

```bash
# 1. 读取邮件（仅纯文本，更小负载）
lark-cli mail +message --message-id <id> --html=false --format json

# 2. 发送回复
lark-cli mail +reply --message-id <id> --body "..."
```

### 按需获取附件或内嵌图片下载 URL

```bash
# 1. 读取邮件，从 .data.attachments[] 中获取附件 ID
lark-cli mail +message --message-id <id> --format json

# 2. 仅为需要的 ID 获取下载 URL
lark-cli schema mail.user_mailbox.message.attachments.download_url
lark-cli mail user_mailbox.message.attachments download_url \
  --params '{"user_mailbox_id":"me","message_id":"<id>","attachment_ids":["att_xxx","att_yyy"]}'
```

普通附件和内嵌图片使用同一个 `user_mailbox.message.attachments download_url` 原生 API（无 shortcut 封装），传入 `attachments[].id` 即可。

## 相关命令

- `lark-cli mail +thread` — 读取会话中所有邮件
- `lark-cli mail +reply` — 回复邮件
- `lark-cli mail +forward` — 转发邮件
- `lark-cli mail user_mailbox.message.attachments download_url` — 按需获取邮件附件/图片下载 URL
- `lark-cli mail user_mailbox.messages list` — 列出收件箱邮件（获取 `message_id`）
