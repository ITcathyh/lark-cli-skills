# drive +resolve-comment

> **前置条件：** 先阅读 [`../../lark-shared/SKILL.md`](../../lark-shared/SKILL.md) 了解认证、全局参数和权限处理。

用户说“把这条评论标记为已处理 / 已完成 / 关闭”对应本命令。

## 命令

```bash
# 推荐：完整 URL + 评论 ID
lark-cli drive +resolve-comment --url "https://example.larksuite.com/docx/<DOCX_TOKEN>" --comment-id '<id>'
```

## 输出

```json
{
  "file_token": "docx_token",
  "file_type": "docx",
  "comment_id": "<comment_id>",
  "action": "resolve",
  "is_solved": true,
  "updated": true
}
```

## 参考

- [lark-drive-restore-comment](lark-drive-restore-comment.md) -- 恢复（重新打开）评论
