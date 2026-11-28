# okr +comment-delete

永久删除一条评论。删除划词评论时只删除指定评论，不会删除同一 selection.id 下的其他评论。

`high-risk-write`，需 `--yes`；只支持 user 身份。

## 推荐命令
```bash
lark-cli okr +comment-delete --comment-id 7000000000000000004 --yes
```

comment-id 取自 [+comment-list](lark-okr-comment-list.md)、[+comment-detail](lark-okr-comment-detail.md) 或 [+comment-get](lark-okr-comment-get.md)。

## 输出

删除成功返回 JSON：
```json
{
  "deleted": true,
  "comment_id": "7000000000000000004"
}
```

## 注意事项

- 删除是单条评论级操作，即使评论属于划词评论串，也不会连带删除其他评论。
- 删除后不能使用 +comment-reopen 恢复；[+comment-solve](lark-okr-comment-solve-reopen.md) 可关闭讨论且可恢复。

## 参考

- [lark-okr](../SKILL.md) — OKR 命令、路由和通用约定
- [OKR 实体定义](lark-okr-entities.md) — Comment、评论串和状态规则
- [okr +comment-get](lark-okr-comment-get.md) — 删除前核对评论
- [okr +comment-solve / +comment-reopen](lark-okr-comment-solve-reopen.md) — 暂时解决和恢复评论
