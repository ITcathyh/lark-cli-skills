# 查询会议及其产物

已有 `note_id` 或 `minute_token` 时可直接从对应产物开始，无需绕回会议搜索。

## 定位会议

| 已有信息 | 操作 |
|---|---|
| `meeting_id` | 直接查询会议或关联产物 |
| `meeting_no` / 9 位会议号 | 用 `vc +search --query "<meeting_no>" --as <source_identity>` 搜索会议，从结果的 `id` 取得 `meeting_id`；`vc +search` 不支持批量会议号，多个需逐个解析 |
| Calendar `event_id` | 用 `calendar +meeting` 获取 `meeting_id` 和用户绑定的 `meeting_note` |
| `note_id` | [智能纪要场景](query-note-and-artifacts.md) |
| `minute_token` / 妙记 URL | [妙记场景](query-minutes-and-artifacts.md)；URL 取路径最后一段并去掉 query 参数 |

恰好 9 位纯数字是 `meeting_no`，即使用户称其为“会议 ID”。

没有标识时，用 `vc +search` 搜索已经结束的会议：

```bash
lark-cli vc +search --query <query> --start <start> --end <end> --format json --as <source_identity>
```

- 至少提供关键词、时间范围、组织者、参与者或会议室中的一个条件。
- `vc +search` 只返回已结束的会议；进行中的视频会议（含没有 `event_id` 的即时会议）用 `vc +meeting-list-active`，未来预约的会议在 lark-calendar 中按日程查询。
- 纪要文档标题不是会议关键词；只有纪要标题、没有其他会议线索时，用 Drive/Doc 搜索纪要文档。
- 根据 `has_more` 和 `page_token` 翻页。

搜索参数、日期语义和分页细节见 [`lark-vc-search`](../references/lark-vc-search.md)。

## 查询身份

`note +transcript` 仅支持用户身份；应用身份查到 unified Note 时，按 [身份延续与切换](../SKILL.md#身份初始化与延续) 处理。

## 获取参会人

查询“谁参加过、何时加入或离开、某人是否参会”时，读取会议的参会人快照：

```bash
lark-cli vc meeting get --params '{"meeting_id":"<meeting_id>","with_participants":true}' --as <source_identity>
```

这是服务端快照，不要求应用机器人入会，会议结束后也可以查询；会中事件不是完整的参会人列表。

## 获取会议产物标识

使用 `vc +detail` 获取会议关联的 `note_id` 和 `minute_token`：

```bash
lark-cli vc +detail --meeting-ids <meeting_id> --as <source_identity>
```

- Note 及其逐字稿会后通常直接对参会人可读；Minutes 包含原始音视频并受独立资源 ACL 控制，往往需要所有者授权或申请权限。
- Note 和 Minutes 的总结、待办等 AI 产物可能内容重叠。
- `meeting_note` 是 Calendar 日程上由用户绑定的 Doc，只能从 `event_id` 经 `calendar +meeting` 获取；它与 AI 智能纪要独立。

取得 `note_id` 后转 [智能纪要场景](query-note-and-artifacts.md)；取得 `minute_token` 后转 [妙记场景](query-minutes-and-artifacts.md)。从 `meeting_id` 或 Calendar `event_id` 补查录制时，用 [`vc +recording`](../references/lark-vc-recording.md) 取得 `minute_token`。

会议详情字段见 [`lark-vc-detail`](../references/lark-vc-detail.md)。
