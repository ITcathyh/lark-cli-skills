# okr +comment-get

根据评论 ID 获取单条 OKR 评论，查看评论正文、状态、评论对象、引用关系和划词信息。

## 推荐命令

```bash
# 获取一条评论的简化正文和元数据。
lark-cli okr +comment-get --comment-id 7000000000000000001
```

comment-id 取自 [+comment-list](lark-okr-comment-list.md) 或 [+comment-detail](lark-okr-comment-detail.md)。返回中 selection.id 表示划词评论，status 为 solved 表示已解决，ref_comment_id 表示引用关系。

## 输出

```json
{
  "comment": {
    "id": "7000000000000000001",
    "target": {"target_type": "progress", "target_id": "3456789012345678901"},
    "commentator_id": "ou_xxx",
    "status": "open",
    "create_time": "2025-01-15 10:30:00",
    "update_time": "2025-01-15 10:30:00",
    "content": {"text": "进展不错", "mention": [], "docs": [], "images": []},
    "ref_comment_id": "7000000000000000000"
  },
  "style": "simple"
}
```

selection、solver_id、solved_time 和 ref_comment_id 按接口是否返回保留。

## 注意事项

- Objective/KeyResult 的划词评论通过 selection.id 归属于评论串；实体级评论没有 selection。
- 解决或重新打开请使用 [+comment-solve / +comment-reopen](lark-okr-comment-solve-reopen.md)。

## 参考

- [lark-okr](../SKILL.md) — OKR 命令、路由和通用约定
- [OKR 实体定义](lark-okr-entities.md) — Comment 字段与评论串规则
- [ContentBlock 格式](lark-okr-contentblock.md) — 评论正文格式
- [okr +comment-list](lark-okr-comment-list.md) — 查询目标下的评论
