
# vc +detail

通过会议 ID 获取会议详情，包括基本信息、关联的纪要 ID（`note_id`）和妙记 Token（`minute_token`）。

## 命令

```bash
# 单个 / 批量（逗号分隔，最多 50 个）；--as bot 只能查应用有权限的会议
lark-cli vc +detail --meeting-ids <meeting_id1>,<meeting_id2>
```

## 输出字段

| 字段 | 说明 |
|------|------|
| `meeting_id` | 会议 ID |
| `meeting_no` | 会议 9 位号码 |
| `topic` | 会议主题 |
| `start_time` | 开始时间 |
| `end_time` | 结束时间 |
| `note_id` | 关联的纪要 ID。 |
| `minute_token` | 关联的妙记 Token。 |

## 相关场景
- [查询会议及其产物](../scenes/query-meeting-and-artifacts.md)
