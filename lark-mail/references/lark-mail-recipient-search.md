# mail recipient search

> **前置条件：** 先阅读 [`../../lark-shared/SKILL.md`](../../lark-shared/SKILL.md) 了解认证、全局参数和安全规则。

查找收件人邮箱地址，可搜索个人、企业邮件组、群邮件地址和外部联系人。

`query` 可以是人名（`"张三"`）、邮箱片段（`"@larkmail"`）或群名（`"项目群"`）。

## 命令

```bash
lark-cli mail multi_entity search --as user --data '{"query":"<关键词>"}'
```

## 结果类型

| `type` 值 | `tag` 示例 | 说明 |
|-----------|-----------|------|
| `user` / `chatter` | `chatter` | 个人用户 |
| `enterprise_mail_group` | `mail_group` | 企业邮件组 |
| `chat` / `group` | `chat_group_tenant` / `chat_group_normal` | 群聊（有群邮件地址） |
| `external_contact` | `external_contact` | 外部联系人 |

## 结果处理

- 只有带 `email` 字段的条目可作为收件人；`email` 传给发信 shortcut 的 `--to` / `--cc` / `--bcc`。
- 搜索是模糊匹配，单条结果也不代表精确命中。
- 用于区分候选的字段：`name`、`email`、`department`、`tag`、`display_name`、`type`、`member_count`（为空时省略）。

## 相关命令

- `lark-cli mail +send` — 新邮件收件人。
- `lark-cli mail +draft-create` — 新建草稿收件人。
- `lark-cli mail +draft-edit` — 编辑草稿收件人。
