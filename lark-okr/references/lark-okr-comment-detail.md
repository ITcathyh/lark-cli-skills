# okr +comment-detail

获取指定 OKR 周期下 Cycle、Objective、KeyResult 和 Progress 的全部评论，并按评论对象和评论串整理后按时间升序排列。该 shortcut 是跨多个 OKR 接口的聚合查询。

## 推荐命令

```bash
# 获取指定周期下所有 Cycle、Objective、KeyResult 和 Progress 的评论。
lark-cli okr +comment-detail --cycle-id 1234567890123456789
```

## 行为

- `--cycle-id` 取自 `+cycle-list`。shortcut 依次获取周期下的 Objective、每个 Objective 下的 KeyResult、每个 Objective/KeyResult 下的 Progress，以及四类对象的评论。
- 评论接口自动处理分页；任一底层请求失败时整体返回错误，不返回不完整结果。
- 评论串按首条评论的 create_time 升序排列，串内评论也按 create_time 升序排列。

## 输出

返回 JSON 的核心结构如下：

```json
{
  "cycle_id": "1234567890123456789",
  "comments": {
    "2345678901234567890": [
      [
        {
          "id": "7000000000000000001",
          "target": {"target_type": "objective", "target_id": "2345678901234567890"},
          "commentator_id": "ou_xxx",
          "status": "open",
          "create_time": "2025-01-15 10:30:00",
          "update_time": "2025-01-15 10:30:00",
          "selection": {"id": "8000000000000000001", "selected_text": "提升核心接口稳定性"},
          "content": {"text": "请补充指标", "mention": [], "docs": [], "images": []}
        }
      ]
    ]
  },
  "style": "simple"
}
```

- comments 第一层 key 是 target_id；value 是评论串数组；每个评论串是评论数组。
- simple 风格下 content 是 SemiPlainContent；richtext 风格下 content 是 ContentBlock。
- 评论时间戳会转换为可读日期时间；selection、状态和引用字段会保留。
- `comments` 会为周期遍历到的每个 target 保留一个 target_id key；即使该对象没有评论，对应 value 也会是空的评论串数组。

## 注意事项

- 这是聚合查询，接口调用次数取决于周期下的 Objective、KeyResult 和 Progress 数量。
- 该命令只读取评论，不会修改、解决或删除评论。

## 参考

- [lark-okr](../SKILL.md) — OKR 命令、路由和通用约定
- [OKR 实体定义](lark-okr-entities.md) — Cycle、Objective、KeyResult、Progress 和 Comment 的关系
- [ContentBlock 格式](lark-okr-contentblock.md) — ContentBlock 与 SemiPlainContent 格式
- [okr +cycle-detail](lark-okr-cycle-detail.md) — 获取周期下的 Objective 和 KeyResult
- [okr +progress-list](lark-okr-progress-list.md) — 获取 Objective 或 KeyResult 下的 Progress
