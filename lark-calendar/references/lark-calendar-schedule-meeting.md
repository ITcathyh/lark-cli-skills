# 预约/改约日程或会议、查询/搜索可用会议室的命令链

## 核心概念

- **会议室是日程的一种参与人（attendee / resource），不能脱离日程单独预定。**
- **`+room-find` 只接受确定时间块（`--slot start~end`），不做时间区间搜索。** 时间未确定时先用 `+suggestion` 取得候选时间块。

## 命令链与数据传递

| 步骤 | 命令 | 输出用于 |
|------|------|----------|
| 时间未确定（如"明天下午""下周"或无时间信息）时取候选时间块 | [`+suggestion`](./lark-calendar-suggestion.md) | 候选时间块 → `+room-find --slot`，或 `+create` / `+update` 的 `--start` / `--end` |
| 确定时间块下查忙闲 | `+freebusy`（多人共同空闲用 `--type common_free --min-duration <dur>`） | 判断该时间块是否冲突 |
| 确定时间块下查可用会议室 | [`+room-find`](./lark-calendar-room-find.md)（多个候选时间块可重复传 `--slot` 一次查询） | 选中的 `room_id`（`omm_`）→ `--attendee-ids` / `--add-attendee-ids` |
| 新建 / 编辑日程 | [`+create`](./lark-calendar-create.md) / [`+update`](./lark-calendar-update.md) | — |

- 编辑已有日程且不改时间时，`--slot` 取该日程当前 `start/end`；同时改时间和会议室时，`--slot` 取新时间。
- `+update` 的 `--start` / `--end` 必须同时传；只给新开始时间时，用原日程时长计算新的 end。
- `--add-attendee-ids` 是增量添加，不移除已有会议室；更换会议室需同时 `--remove-attendee-ids <旧 omm_>` 与 `--add-attendee-ids <新 omm_>`。
- bot 是虚拟身份，无忙闲语义，不传给 `+freebusy` / `+suggestion` / `+room-find`；群组（`oc_`）可直接作为 `+suggestion` 参与人。
- 重复性日程按 [重复性日程操作规范](./lark-calendar-recurring.md) 选择 `event_id` 与 `--apply-to`。

```bash
lark-cli calendar +create \
  --summary "..." \
  --start "<start>" \
  --end "<end>" \
  --attendee-ids "ou_xxx,oc_xxx,omm_xxx"

lark-cli calendar +update \
  --event-id "<event_id>" \
  --start "<start>" \
  --end "<end>" \
  --add-attendee-ids "omm_new_room"
```

## 参考

- [lark-calendar-schedule-clear-time.md](./lark-calendar-schedule-clear-time.md)
- [lark-calendar-schedule-fuzzy-time.md](./lark-calendar-schedule-fuzzy-time.md)
- [SKILL.md](../SKILL.md)
