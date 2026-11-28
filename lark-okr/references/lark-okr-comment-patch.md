# okr +comment-patch

修改指定评论的正文。评论目标、划词定位、引用关系则一经创建不可修改。只支持 user 身份。

`--content` 是业务必填项：OpenAPI schema 中该字段可能表现为可选，但实际修改评论必须提供非空正文。

## 推荐命令

```bash
# 使用 simple 风格修改评论正文。
lark-cli okr +comment-patch --comment-id 7000000000000000004 --content '{"text":"更新后的评论"}'
```

comment-id 取自 [+comment-list](lark-okr-comment-list.md)、[+comment-detail](lark-okr-comment-detail.md) 或 [+comment-get](lark-okr-comment-get.md)。需要精确控制 @用户位置时用 richtext，见 [ContentBlock 格式](lark-okr-contentblock.md)。

## 输出

返回 JSON：

```json
{
  "comment": {
    "id": "7000000000000000004",
    "target": {"target_type": "progress", "target_id": "3456789012345678901"},
    "commentator_id": "ou_xxx",
    "status": "open",
    "create_time": "2025-01-15 10:30:00",
    "update_time": "2025-01-15 11:00:00",
    "content": {"text": "更新后的评论", "mention": [], "docs": [], "images": []}
  },
  "style": "simple"
}
```

simple 风格的 content 为 SemiPlainContent；richtext 风格的 content 为 ContentBlock。

## 注意事项

- patch 不会改变评论的 target、selection、ref_comment_id 或 status；改状态用 [+comment-solve / +comment-reopen](lark-okr-comment-solve-reopen.md)。
- simple 输入不支持 docs/images；需要富文本元素时使用 richtext。
- 空正文不允许提交；如需删除评论，请使用 [+comment-delete](lark-okr-comment-delete.md)，删除不可恢复。

## 参考

- [lark-okr](../SKILL.md) — OKR 命令、路由和通用约定
- [OKR 实体定义](lark-okr-entities.md) — Comment 字段与评论串规则
- [ContentBlock 格式](lark-okr-contentblock.md) — 评论正文格式
- [okr +comment-get](lark-okr-comment-get.md) — 获取更新前后的评论
- [okr +comment-delete](lark-okr-comment-delete.md) — 永久删除评论
