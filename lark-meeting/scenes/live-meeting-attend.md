# 应用机器人参会与会中互动

应用机器人（`--as bot`）的入会、邀请、结束会议和离会。入会后读取事件、发送会中文本或表情、操作倒计时的命令与 [会中事件与会中互动](live-meeting-interact.md) 相同，统一使用 `--as bot` 和入会得到的 `meeting_id`。

## 选择入口

| 当前条件 | 起点 |
|---|---|
| 已有应用身份取得的 `meeting_id` | 直接使用 |
| 应用机器人可能已在会中 | `+meeting-list-active --as bot --user-id <user_open_id>` 发现会议 |
| 让机器人加入进行中的会议 | `+meeting-join --as bot` |
| 让机器人发起日程会议 | `+meeting-join --as bot --action start` |

只读取当前用户所在会议的事件不需要机器人入会，见 [会中事件与会中互动](live-meeting-interact.md) 的用户身份路径。

## 发现应用机器人已在参加的会议

```bash
lark-cli vc +meeting-list-active --as bot --user-id <user_open_id>
```

返回“目标用户正在参会且应用机器人也在同一会议”的会议；返回空不代表目标用户没有在开会。9 位会议号在结果中按 `meeting_no` 匹配。详见 [`lark-vc-meeting-list-active`](../references/lark-vc-meeting-list-active.md)。

## 发起或加入会议

输入是 9 位会议号，不是长整数 `meeting_id`。机器人入会对其他参会人可见。

```bash
# 发起日程会议并加入
lark-cli vc +meeting-join --as bot --meeting-number <9_digit_meeting_number> --action start

# 加入正在进行的会议
lark-cli vc +meeting-join --as bot --meeting-number <9_digit_meeting_number>
```

- 返回的 `meeting.id` 用于后续邀请、拉取事件、发送会中消息、操作倒计时、结束或离会。
- 应用机器人可以同时加入多场会议。
- 等候室 / 入会审批开启时，机器人可能需要主持人放行后才真正入会。

会议密码、等候室和异常恢复见 [`lark-vc-agent-meeting-join`](../references/lark-vc-agent-meeting-join.md)。

## 邀请参会人

输入是长数字 `meeting_id`，不是 9 位会议号。应用机器人必须已在目标 Calendar VC 中。

```bash
# 邀请指定用户
lark-cli vc +meeting-invite --as bot --meeting-id <meeting_id> --type SELECTED --open-ids <open_id>

# 邀请全部合格日程参会人
lark-cli vc +meeting-invite --as bot --meeting-id <meeting_id> --type ALL_SUGGESTED
```

邀请成功不代表参会人已入会。邀请类型、人数上限和结果语义见 [`lark-vc-agent-meeting-invite`](../references/lark-vc-agent-meeting-invite.md)。

## 结束会议

```bash
lark-cli vc +meeting-end --as bot --meeting-id <meeting_id> --yes
```

当前应用机器人必须是 Host；成功会结束整场会议，与机器人离会不同。见 [`lark-vc-agent-meeting-end`](../references/lark-vc-agent-meeting-end.md)。

## 离开会议

```bash
lark-cli vc +meeting-leave --as bot --meeting-id <meeting_id>
```

机器人必须当前在该会议中；离会对其他参会人可见，之后可再用 `+meeting-join` 重新入会。会后产物查询不依赖机器人在会中。见 [`lark-vc-agent-meeting-leave`](../references/lark-vc-agent-meeting-leave.md)。

## 应用身份权限配置检查

应用身份返回 `no permission`、`missing required scope(s)` 或 `missing_scopes` 时，`auth login` 无效（它只授予用户权限）：

1. 按 CLI 错误中的 `hint` 处理；返回的 `console_url` 是开通应用权限的入口。
2. 应用需开通对应权限，并已发布、安装到当前租户。入会和应用身份会议查询需要 `vc:meeting.bot.join:write`；会中发消息需要 `vc:meeting.message:write`；会中倒计时需要 `vc:meeting.interaction:write`。
3. 开放平台“权限可访问的数据范围”需保存为“按条件筛选”，条件为“会议的归属者 包含 与应用的可用范围一致”。
4. 上述配置均正确仍失败时，按服务端权限异常排查，CLI 返回的错误码和 `log_id` 是排查依据。

## 会后

已结束会议的搜索、参会人快照、智能纪要、逐字稿、妙记或录制见 [查询会议及其产物](query-meeting-and-artifacts.md)。
