# okr +comment-create

创建一条 OKR 评论，或回复已有的评论。只支持 user 身份。

## 推荐命令

```bash
# 在周期下创建实体级评论。
lark-cli okr +comment-create --target-type cycle --target-id 3456789012345678901 --content '{"text":"进展不错"}'

# 在 Objective 正文中创建划词评论。
lark-cli okr +comment-create --target-type objective --target-id 2345678901234567890 --content '{"text":"请补充数据"}' --select-all

# 在 KeyResult 的已有划词评论串中追加回复。
lark-cli okr +comment-create --target-type key_result --target-id 4567890123456789012 --content '{"text":"已回复"}' --ref-comment-id 7000000000000000004
```

“全局评论/周期评论”对应 Cycle 实体级评论。Objective/KeyResult 下不能创建实体级评论，只能创建划词评论。

## 评论场景参数组合

| 场景                           | target-type             | 必须传                                                        | 不能传                                                |
|--------------------------------|-------------------------|---------------------------------------------------------------|-------------------------------------------------------|
| 创建周期/进展实体级评论        | cycle 或 progress       | `--content`                                                   | `--selected-text`、`--select-all`、`--ref-comment-id` |
| 回复周期/进展已有评论          | cycle 或 progress       | `--content`、`--ref-comment-id`                               | `--selected-text`、`--select-all`                     |
| 创建 Objective/KR 划词评论     | objective 或 key_result | `--content`，并在 `--selected-text` / `--select-all` 中二选一 | `--ref-comment-id`                                    |
| 追加到 Objective/KR 划词评论串 | objective 或 key_result | `--content`、`--ref-comment-id`                               | `--selected-text`、`--select-all`                     |

ID 来源：Objective/KeyResult ID 取自 [+cycle-detail](lark-okr-cycle-detail.md)，Progress ID 取自 [+progress-list](lark-okr-progress-list.md)，已有评论的 comment-id 取自 [+comment-list](lark-okr-comment-list.md) 或 [+comment-get](lark-okr-comment-get.md)。

`--content` 必填；需要精确控制 @用户位置时用 richtext，见 [ContentBlock 格式](lark-okr-contentblock.md)。

`--selected-text` 只能命中正文中真实存在的连续纯文本片段，包含或跨越 mention 占位符时无法命中；有多处命中时选第一处，未匹配时回退为选择全文。

## 输出

创建成功返回 JSON：

```json
{
  "comment_id": "7000000000000000004",
  "selection_id": "8000000000000000002"
}
```

- comment_id 是新评论 ID。
- selection_id 只在创建划词评论时返回，用于识别评论串。
- 创建接口不直接返回完整 Comment；需要详情时使用 [+comment-get](lark-okr-comment-get.md)。

## 注意事项

- Objective/KeyResult 的 ref-comment-id 只用于定位已有划词串，不会在新评论的 ref_comment_id 字段建立引用关系。
- `--ref-comment-id` 必须传评论实体自身的 `id`，不能传 `selection.id`。`selection.id` 只用于识别同一个划词评论串；如果要回复某个划词串，应先从 +comment-list 或 +comment-detail 中找到该串内任意一条 Comment 的 `id`，再将这个 `id` 传给 `--ref-comment-id`。
- Progress/Cycle 是实体级评论；Progress 的 ref-comment-id 会建立普通评论之间的引用关系。
- 评论的 content 不支持 docs/images 字段

## 参考

- [lark-okr](../SKILL.md) — OKR 命令、路由和通用约定
- [OKR 实体定义](lark-okr-entities.md) — Comment、评论串和 target 类型
- [ContentBlock 格式](lark-okr-contentblock.md) — simple/richtext 输入格式
- [okr +comment-list](lark-okr-comment-list.md) — 查询已有评论和 selection.id
- [okr +comment-get](lark-okr-comment-get.md) — 获取评论详情
- [okr +comment-solve / +comment-reopen](lark-okr-comment-solve-reopen.md) — 管理评论状态
