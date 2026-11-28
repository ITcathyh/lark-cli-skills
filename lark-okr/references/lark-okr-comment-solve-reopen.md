# okr +comment-solve / +comment-reopen

解决/重新打开一条评论。实体级评论按单条评论处理；划词评论则是操作整个评论串。只支持 user 身份。

## 推荐命令

```bash
# 解决实体级评论或整个划词评论串。
lark-cli okr +comment-solve --comment-id 7000000000000000004

# 重新打开已解决的实体级评论或划词评论串。
lark-cli okr +comment-reopen --comment-id 7000000000000000004
```

comment-id 取自 [+comment-list](lark-okr-comment-list.md)、[+comment-detail](lark-okr-comment-detail.md) 或 [+comment-get](lark-okr-comment-get.md)；评论带 selection.id 时，solve/reopen 影响同一 selection.id 下的全部评论，实际受影响的评论见返回的 affected_comments。

## 输出

返回 JSON：

```json
{
  "affected_comments": [
    {
      "id": "7000000000000000004",
      "target": {
        "target_type": "objective",
        "target_id": "2345678901234567890"
      },
      "commentator_id": "ou_xxx",
      "status": "solved",
      "create_time": "2025-01-15 10:30:00",
      "update_time": "2025-01-15 11:30:00",
      "selection": {
        "id": "8000000000000000001",
        "selected_text": "提升核心接口稳定性"
      },
      "content": {
        "text": "请补充指标", "mention": [], "docs": [], "images": []
      }
    }
  ],
  "style": "simple"
}
```

- +comment-solve 成功后 affected_comments 的 status 通常为 solved；+comment-reopen 成功后通常为 open。
- simple 风格返回 SemiPlainContent；richtext 风格返回 ContentBlock。

## 注意事项

- 划词评论按评论串解决/重开，但 [+comment-delete](lark-okr-comment-delete.md) 仍然只删除单条评论。
- 解决不是删除，之后可以用 +comment-reopen 恢复；删除后不可恢复。

## 参考

- [lark-okr](../SKILL.md) — OKR 命令、路由和通用约定
- [OKR 实体定义](lark-okr-entities.md) — Comment、评论串和状态规则
- [ContentBlock 格式](lark-okr-contentblock.md) — affected_comments 正文格式
- [okr +comment-get](lark-okr-comment-get.md) — 获取状态和 selection.id
- [okr +comment-delete](lark-okr-comment-delete.md) — 永久删除单条评论
