# 读取会中事件与会中互动

围绕一场正在进行的会议读取事件或执行会中写操作，适用于用户身份和已在会中的应用身份。应用机器人入会/离会见 [应用机器人参会与会中互动](live-meeting-attend.md)；已结束会议和会后产物见 [查询会议及其产物](query-meeting-and-artifacts.md)。

## 发现进行中的会议

```bash
# 当前登录用户正在参加的会议
lark-cli vc +meeting-list-active --as user

# 目标用户正在参加、且应用机器人也在会中的会议
lark-cli vc +meeting-list-active --as bot --user-id <open_id>
```

- `--user-id` 必须是目标用户的 `ou_` open_id。
- 应用身份返回空不代表目标用户没有在开会，只代表没有找到目标用户与应用机器人同时在会中的会议。
- 9 位会议号在活跃会议结果中按 `meeting_no` 匹配。
- `meeting_id` 从哪种身份取得，后续读取事件、发送消息和操作倒计时就沿用哪种身份。

身份可见范围和会议号匹配见 [`lark-vc-meeting-list-active`](../references/lark-vc-meeting-list-active.md)。

## 读取会中事件

```bash
lark-cli vc +meeting-events --as <same_identity> --meeting-id <meeting_id> --page-all --format pretty
```

- 事件流是查询时的快照；保留返回的 `page_token` 可在下次只拉取新增事件。
- 需要精确结构化字段、文档上下文或转发到 IM 时使用 `--format json`。
- 会中事件不是已结束会议的参会人快照或会后产物。

事件类型、分页、共享内容与文档上下文（`share_id`、`comment_id`、`element_token`、`block_id` 的关联方式和后续命令）见 [`lark-vc-meeting-events`](../references/lark-vc-meeting-events.md)。

## 读取当前会议画面

```bash
lark-cli vc +meeting-screenshot --as <same_identity> --meeting-id <meeting_id>
```

返回服务端合成的当前会议画面（JPEG），可用于读取投屏中的网页地址、界面状态、报错、图表、幻灯片或摄像头画面；调用方不能指定截取区域。身份、输出文件和失败处理见 [`lark-vc-meeting-screenshot`](../references/lark-vc-meeting-screenshot.md)。

## 发送会中文本或表情

发送对会中参会人可见。

```bash
lark-cli vc +meeting-message-send --as <same_identity> --meeting-id <meeting_id> --msg-type text --text <message>
lark-cli vc +meeting-message-send --as <same_identity> --meeting-id <meeting_id> --msg-type reaction --emoji-type THUMBSUP
```

- reaction 只接受 Reference 中大小写敏感的完整 emoji key 列表。
- 重复发送会产生重复可见消息；幂等参数见 Reference。
- 会中消息不是绑定群或 IM 消息；后者用 `lark-im`。

文本、reaction 和权限规则见 [`lark-vc-meeting-message-send`](../references/lark-vc-meeting-message-send.md)。

## 操作会中倒计时

倒计时操作对会中参会人可见。

```bash
lark-cli vc +meeting-countdown --as <same_identity> --meeting-id <meeting_id> --action set --duration <minutes>
```

提前结束或关闭时不带时长、提醒点或结束音频参数。动作、提醒点和权限规则见 [`lark-vc-meeting-countdown`](../references/lark-vc-meeting-countdown.md)。

## 权限错误

- 用户身份调用活跃会议或事件查询时缺少 scope，按 CLI hint 补 `vc:meeting.meetingevent:read`；普通 scope 缺失不表示接口不支持用户身份。
- 应用身份权限错误见 [应用身份权限配置检查](live-meeting-attend.md#应用身份权限配置检查)。
