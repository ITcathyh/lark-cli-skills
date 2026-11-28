# 明确时间：room-find + freebusy

"明确时间"指确定的时间块：用户直接给出的时间（如"明天下午3点"）、编辑流中已定位日程的原始 start/end，或已选定的 `+suggestion` 时间块。命令链总览见 [schedule-meeting.md](./lark-calendar-schedule-meeting.md)。

## 查询会议室

```bash
lark-cli calendar +room-find \
  --slot "<start>~<end>" \
  --attendee-ids "<ids>" \
  --city "<city>" \
  --building "<building>" \
  --floor "<F2>" \
  --room-name "<room_name>"
```

参数与返回见 [`lark-calendar-room-find.md`](./lark-calendar-room-find.md)。

## 查询忙闲

```bash
# 单人 / 多人查忙：--user-id 可重复或逗号分隔；服务端已合并相邻/重叠忙碌区间
lark-cli calendar +freebusy --start "<start>" --end "<end>" --user-id "ou_a,ou_b"

# 直接求共同空闲：CLI 一次算出交集
lark-cli calendar +freebusy --start "<start>" --end "<end>" \
  --user-id "ou_a,ou_b,ou_c" --type common_free --min-duration 30m
```

bot 是虚拟身份，可并行多个会议、无忙闲语义，不需要查询其忙闲。
