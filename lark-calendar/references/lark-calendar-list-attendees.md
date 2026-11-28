# calendar +list-attendees

列出单个日程的参与人（用户 / 会议室 / 群 / 三方邮箱）。只读。

## 命令

```bash
# 查看指定日历（默认primary）下某日程的全部类型参与人和会议室
lark-cli calendar +list-attendees --calendar-id <calendar_id> --event-id <event_id>

# 只看会议室
lark-cli calendar +list-attendees --event-id <event_id> --type resource
```

## 提示

- `type=chat` 的群参与人**不返回 `rsvp_status`**（群本身没有群级 RSVP 状态）。需要群成员的 RSVP 请走原生 OpenAPI。
