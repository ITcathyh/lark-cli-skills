# mail +thread

> **前置条件：** 先阅读 [`../../lark-shared/SKILL.md`](../../lark-shared/SKILL.md) 了解认证、全局参数和安全规则。

读取指定会话中的所有邮件，按发送时间升序排列。每条邮件结构与 `+message` 相同。

在实现上，每个 `messages[]` 项与 `mail +message` 的构建方式一致：安全元数据字段直接透传，正文/附件辅助字段由 shortcut 派生。每条邮件使用统一的 `attachments[]` 列表，涵盖普通附件和内嵌图片。

本 skill 对应 shortcut `lark-cli mail +thread`，内部调用：
- `GET /open-apis/mail/v1/user_mailboxes/{mailbox}/threads/{thread_id}` — 获取会话中所有邮件的完整内容

## 命令

```bash
# 读取完整会话
lark-cli mail +thread --thread-id <thread-id>
```

## 注意事项

- JSON 输出中 `messages[].body_html` 里的 `<` / `>` 可能显示为 `\u003c` / `\u003e`（JSON 安全转义，内容不变，`jq -r` 可还原）。
- `mail +thread` 不再在读取会话时获取附件/图片下载 URL。如后续步骤需要 URL，请针对特定的 `message_id` 和 `attachment_ids` 调用原生附件 URL API。
- 与 `+message` 一样，普通附件和内嵌图片都出现在 `messages[].attachments[]` 中，使用同一个 `user_mailbox.message.attachments download_url` API。
- 查看某条邮件的原始 HTML：

```bash
lark-cli mail +thread --thread-id <thread_id> --format json | jq -r '.data.messages[0].body_html'
```

## 典型场景

### 读取会话

```bash
# 1. 从某封邮件获取 thread_id
lark-cli mail +message --message-id <id> --html=false --format json | jq '.data.thread_id'

# 2. 读取完整会话（仅纯文本）
lark-cli mail +thread --thread-id <thread_id> --html=false --format json
```

### 回复会话中最新一封邮件

```bash
# 获取最新一封邮件的 message_id
lark-cli mail +thread --thread-id <thread_id> --html=false --format json | \
  jq '.data.messages[-1].message_id'

# 回复
lark-cli mail +reply --message-id <last_message_id> --body "..."
```

## 相关命令

- `lark-cli mail +message` — 读取单封邮件
- `lark-cli mail +reply` — 回复邮件
- `lark-cli mail +forward` — 转发邮件
- `lark-cli mail user_mailbox.message.attachments download_url` — 按需获取邮件附件/图片下载 URL
- `lark-cli mail user_mailbox.messages list` — 列出收件箱邮件（获取 `thread_id`）
