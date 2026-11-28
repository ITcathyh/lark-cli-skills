# mail +template-update

> **前置条件：** 先阅读 [`../../lark-shared/SKILL.md`](../../lark-shared/SKILL.md) 了解认证、全局参数和安全规则。

更新已有的个人邮件模板（全量替换式更新）。

> **⚠️ 后端无乐观锁 → last-write-wins**。并发更新可能丢失最近的改动；CLI 在每次成功更新时会在 stderr 打印一条 warning 提示。

如需创建新模板，使用 [`lark-cli mail +template-create`](./lark-mail-template-create.md)。

## 命令

```bash
# 打印 patch 骨架并保存
lark-cli mail +template-update --as user --print-patch-template > /tmp/tpl-patch.json

# 用扁平 flag 改 subject + cc
lark-cli mail +template-update --as user --template-id 712345 \
  --set-subject '每周五发布' \
  --set-cc 'manager@example.com'

# 用 patch 文件做结构化更新（支持 is_plain_text_mode 翻回 false 等 tri-state 场景）
lark-cli mail +template-update --as user --template-id 712345 \
  --patch-file /tmp/tpl-patch.json
```

## 参数

- `--set-plain-text` 标为纯文本模式（置 true）。**不提供不会置 false**；要把 HTML 模板翻回 false，请用 `--patch-file` 的 `{"is_plain_text_mode": false}`。
- `--inline` 追加 inline 图片，不替换已有附件；最终模板为纯文本模式时会被拒绝。

## 合并策略

1. `GET` 当前模板完整内容
2. 先应用扁平 `--set-*` flag（非空即覆盖）
3. 再应用 `--patch-file`（非空字段覆盖）——patch-file 优先级高于扁平 flag
4. 重新扫描新正文中的 `<img>` 本地路径，上传到 Drive 并改写为 `cid:`
5. `--attach` 追加的新附件以新的 `emlProjectedSize` 独立计算 SMALL/LARGE
6. 附件按 `(id, cid)` 去重后 `PUT` 整个模板

> **所有原有附件保留**：只追加 `--attach` 新附件；如需删除已有附件，目前只能通过 `--patch-file` 的 `template_content` 改写正文去除相应 `<img>` 引用，或使用原生 API 整块重写。

## 返回值

成功返回：

```json
{
  "template": {
    "template_id": "712345",
    "name": "周报模板",
    "subject": "每周五发布",
    "template_content": "...",
    "is_plain_text_mode": false,
    "tos": [...],
    "attachments": [...],
    "create_time": "1714000000000"
  }
}
```

`--inspect` 返回同样结构；`--print-patch-template` 返回 patch JSON 骨架。

## 错误码速查

| errno | HTTP | 触发 |
|-------|------|------|
| `15080201 InvalidTemplateName` | 400 | `--set-name` 为空或超 100 字符 |
| `15080203 TemplateContentSizeLimit` | 400 | 更新后 `template_content` > 3 MB |
| `15080204 InvalidTemplateID` | 404 | `template_id` 不存在或不属于当前用户 |
| `15080207 InvalidTemplateParam` | 400 | 其他参数错误（含 `template_id` 无法 parseInt） |

## 所需 scope

`mail:user_mailbox.message:modify`, `mail:user_mailbox:readonly`

## 相关

- 创建模板：[`+template-create`](./lark-mail-template-create.md)
- 套用模板发信：在 `+send` / `+draft-create` / `+reply` / `+reply-all` / `+forward` 中使用 `--template-id`
- 删除模板（原生 API）：`lark-cli mail user_mailbox.templates delete --params '{"user_mailbox_id":"me","template_id":"<id>"}'`
