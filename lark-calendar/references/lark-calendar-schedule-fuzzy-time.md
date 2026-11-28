# 模糊时间 / 无时间信息：suggestion + 批量查会议室

时间模糊（如"明天下午""下周找个时间"）或没有时间信息时，用 `+suggestion` 产出候选时间块。命令链总览见 [schedule-meeting.md](./lark-calendar-schedule-meeting.md)。

```bash
lark-cli calendar +suggestion \
  --start "<range_start>" \
  --end "<range_end>" \
  --attendee-ids "<ids>" \
  --duration-minutes <n> \
  --event-rrule "<rrule>"
```

- 编辑流改时间时，`--start` / `--end` 用期望的新时间范围，不用旧时间。
- 需要会议室时，可把全部候选时间块作为多个 `--slot` 一次传给 `+room-find`，得到每个时间块对应的可用会议室。

参数与返回见 [`lark-calendar-suggestion.md`](./lark-calendar-suggestion.md)、[`lark-calendar-room-find.md`](./lark-calendar-room-find.md)。
