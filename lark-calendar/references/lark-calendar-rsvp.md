# calendar +rsvp


回复指定的日程，更新当前用户的 RSVP 状态（接受、拒绝或待定）。

## 命令

```bash
lark-cli calendar +rsvp --event-id evt_xxx --rsvp-status accept
```

## 提示

- 只能回复你被邀请的日程。
- 调用前通常需要通过 `+agenda` 等命令获取到具体的 `event-id`。

## 参考

- [lark-calendar](../SKILL.md) -- skill 入口与路由
