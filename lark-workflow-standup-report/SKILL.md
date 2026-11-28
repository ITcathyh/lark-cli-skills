---
name: lark-workflow-standup-report
version: 1.0.0
description: "汇总指定日期或时间范围的飞书日程与未完成任务，生成开工/站会摘要。仅查日程走 lark-calendar；仅查任务走 lark-task。"
metadata:
  requires:
    bins: ["lark-cli"]
---

# 日程待办摘要

先读 [lark-shared](../lark-shared/SKILL.md) 的公共执行规则。两条命令都用 `--as user`，参数细节见 [lark-calendar](../lark-calendar/SKILL.md) 的 `+agenda` 与 [lark-task](../lark-task/references/lark-task-get-my-tasks.md)。

```bash
lark-cli calendar +agenda --as user --start "2026-03-26T00:00:00+08:00" --end "2026-03-26T23:59:59+08:00"
lark-cli task +get-my-tasks --as user --complete=false --due-end "2026-03-27T23:59:59+08:00"
```

- `+agenda` 的 `--start` / `--end` 只接受 ISO 8601（`2026-01-01` 或带时区时刻）和 Unix timestamp，不认 `tomorrow` 这类自然语言；`--start` 默认今天，`--end` 默认 `--start` 当天结束。
- `+agenda` 返回的 `start_time` / `end_time` 含 Unix timestamp 与 `timezone`；`self_rsvp_status` 取值 `accept` / `decline` / `needs_action` / `tentative`。
- `+get-my-tasks` 不带 `--complete` 时已完成和未完成都返回；带 `--due-end` 时不含无截止日期的任务。
