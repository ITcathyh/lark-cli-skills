
# vc +meeting-events

查询一场正在进行的视频会议中的会中事件列表。会议结束后接口返回会议结束错误，会后内容改查会议产物。

本 skill 对应 shortcut：`lark-cli vc +meeting-events`（调用 `GET /open-apis/vc/v1/bots/events`）。

## 命令

```bash
lark-cli vc +meeting-events --as <same_identity> --meeting-id <id> --page-all --format pretty
```

## 核心约束

### 1. 输入必须是 meeting_id，不是 9 位会议号

`--meeting-id` 是会议的长数字 ID，来自 `+meeting-join` 返回体中的 `meeting.id` 或 `+meeting-list-active` 返回体中的 `meeting_id`。只有 9 位会议号时，在 `+meeting-list-active` 结果中按 `meeting_no` 匹配。

### 2. 身份与可见性

- 用户身份：读取当前用户作为参会人可见的会议。
- 应用身份：应用机器人必须当前在会中；应用机器人已离会或从未入会时返回 `10005 bot is not in meeting`。应用身份 active meeting 返回的是“目标用户在会中且应用机器人也在会中”的会议，不表示可以读取任意 `meeting_id`。
- 拿到 `meeting_id` 后换身份读取，常见结果是空列表、`no permission` 或 `bot is not in meeting`。
- 事件范围取决于应用机器人何时入会、何时离会，以及后端当前可见的会中事件范围。

### 3. 分页

- 不传 `--page-all` 时只查 1 页；`--page-all` 时 CLI 固定使用最大 `page_size=100`，内部有安全上限。`--page-size` 超出范围时 CLI 会自动夹紧。
- 响应出现 `has_more=true`、pretty 中的 `more available` 或非空 `page_token` 表示结果不完整，可用 `--page-token <returned_page_token>` 续拉。
- 最后返回的 `page_token` 可用于下次只拉取新增事件；不带 `--page-token` 从头拉取全部事件。
- 事件流是查询时的快照，会中新事件需要重新查询。

### 4. 输出格式

- `--format pretty`：当前身份和逐条时间线。正文文本做单行转义，真实换行显示为 `\n`。
- `--format json`：结构化契约，顶层包含 `meeting`、`identity`、`events`、`has_more`、`page_token`。`identity` 表示当前读取身份；事件 actor 统一含 `participant_type`、`role`、`label`；每条事件保留完整 `payload`，输出通常远大于 pretty。
- `--format ndjson`：输出事件行，并带 metadata 行，适合流式消费。

### 5. 共享内容

事件流中的共享事件（JSON 事件类型 `magic_share_started`；pretty 时间线按 `start_reason` 显示“开始共享”或“正在共享”）只带文档标题和 URL，不含文档内容；内容需要用对应的 Docs/Drive 命令读取。

### 6. 文档上下文事件

`document_context_changed` 是只读线索事件，`share_id`、`comment_id`、`element_token` 等完整字段只在 `--format json` 中可得。`vc +meeting-events` 不会查询评论、下载素材或写文件，后续 Drive/Docs 命令需另行调用。

#### 共享会话关联

`share_id` 标识一次共享会话：

1. `payload.magic_share_started_items[]` 携带 `share_id` 和 `share_doc`（文档 URL/title），建立 `share_id -> share_doc` 映射。同一 `share_id` 重复携带相同文档是幂等事件。
2. `document_context_changed_items[]` 通过自己的 `share_id` 对应到该映射。item 自带的 `share_doc` 当前不提供文档信息。
3. `payload.magic_share_ended_items[]` 用相同 `share_id` 标记该会话结束。
4. 增量拉取从会话中途开始时，本地没有对应映射；包含 `magic_share_started` 的完整事件流才有映射。

#### 字段合同

| 路径 | 含义 |
| --- | --- |
| `payload.magic_share_started_items[].share_id/share_doc` | 一次共享会话与文档 URL/title 的映射；缺 `share_id` 时无法关联。 |
| `payload.magic_share_started_items[].start_reason` | `share_started` 或缺失表示真实开始；`share_detected` 表示开启 Agent 入会能力时发现已有共享。 |
| `payload.magic_share_ended_items[].share_id` | 结束同一 `share_id` 的共享会话。 |
| `payload.document_context_changed_items[]` | 按原序排列；pretty timeline 沿用统一时间排序。每项恰有一个已知 context 才生成 pretty 条目，未知/歧义项只保留 raw。 |
| `item.operator` | 当前 item 的 actor。 |
| `item.share_id` | 当前上下文所属共享会话。 |
| `item.share_doc.url/title` | 当前不作为文档元信息来源；文档 URL/title 只从同 `share_id` 的 `magic_share_started` 映射取得。 |
| `item.time` | Unix 毫秒字符串；缺失或非法时 timeline 回退到事件时间。 |
| `item.comment_focus.comment_id/focused` | `focused=true` 表示聚焦该评论；`false` 是清除焦点。 |
| `item.section_location.parent_titles/title/level` | pretty 的 `section_path` 按 parent 原序再追加 title，trim 后丢弃空段，以 ` > ` 连接；标题全空时不生成 pretty 条目。`level` 仅作诊断。该路径是本地展示派生，不写回 JSON/NDJSON。 |
| `item.element_preview.action/element_type/element_token/block_id` | 见下方元素预览。 |
| 事件公共 envelope | JSON/NDJSON 只有 `event_id/event_type/event_time/actors/payload`，没有顶层 `summary/section_path`。 |
| 事件 `payload` | 原始数据；未知字段保留，派生字段不会写回 payload。 |

#### 评论聚焦

用 `share_id` 映射得到的 `share_doc.url` 查询单条评论。完整 URL 由 shortcut 解析实际 `file_token/file_type`（含 Wiki 解包）；只有裸 token 时必须同时提供 `file_type`。

```bash
lark-cli drive +batch-query-comments \
  --as <same_identity> \
  --url "<share_doc.url>" \
  --comment-ids "<comment_focus.comment_id>" \
  --format json

lark-cli drive +batch-query-comments \
  --as <same_identity> \
  --token "<file_token>" \
  --type "<file_type>" \
  --comment-ids "<comment_focus.comment_id>" \
  --format json
```

该 shortcut 对应 `drive.file.comments.batch_query`：

- 返回的 `items[0].comment_id` 应与请求 ID 相等。
- `item.quote` 是引用位置；评论正文和回复在 `item.reply_list.replies`，其中第一条是根评论。
- 回复完整性看命中评论卡片的 `item.has_more`，不是外层评论分页。`item.has_more=true` 时内嵌列表被截断，用 `+list-replies` 从不带 `--page-token` 的第一页开始取完整回复：

```bash
lark-cli drive +list-replies \
  --as <same_identity> \
  --url "<share_doc.url>" \
  --comment-id "<comment_focus.comment_id>" \
  --page-size 100 \
  --format json
```

第一页 `items[0]` 是根评论，后续页的 `items[0]` 是普通回复；按页级 `has_more` / `page_token` 续拉。

#### 元素预览

| action | element_type | token 条件 | 命令 |
| --- | --- | --- | --- |
| `open` | `image` | `element_token` 非空 | `lark-cli docs +media-preview --as <same_identity> --token "<element_token>" --output "<path>"` |
| `open` | `whiteboard` | `element_token` 非空 | `lark-cli docs +media-download --as <same_identity> --type whiteboard --token "<element_token>" --output "<path>"` |
| `close` | `image`/`whiteboard` | 任意 | 无对应命令；pretty 只记录预览关闭 |
| 其他 | 任意 | 任意 | 没有受支持的命令；`element_type` 原值不是 `--type` 的合法取值 |

两个命令都会写入 `--output`。

## 返回结构

常见顶层字段：

| 字段 | 说明 |
|------|------|
| `meeting` | 会议身份与时间状态，包含 `id/topic/meeting_no/start_time/end_time/status` |
| `identity` | 当前读取身份，包含 `id/name/participant_type/label` |
| `events` | 结构化事件列表；每条事件沿用 `event_id/event_type/event_time/actors/payload` 公共 envelope，事件专属数据保留在 `payload` |
| `warnings` | 非阻断告警列表；事件列表本身仍可使用 |
| `has_more` | 是否还有下一页 |
| `page_token` | 下一页游标 |

事件 `event_type` 常见类型：

| event_type | 含义 |
|-----------|------|
| `participant_joined` | 有参会人加入会议 |
| `participant_left` | 有参会人离开会议 |
| `chat_received` | 收到会中聊天消息 |
| `transcript_received` | 收到转写文本 |
| `magic_share_started` | 开始共享，或开启 Agent 入会能力时发现已有共享；由 `start_reason` 区分 |
| `magic_share_ended` | 结束共享 |
| `document_context_changed` | 评论聚焦、章节定位或元素预览上下文变化 |
| `countdown_changed` | 会中倒计时被设置、延长、提前结束、关闭窗口，或自然结束、临近提醒 |

### Forwarding meeting chat and reactions to IM

pretty/Markdown 输出中的 reaction 只是文本，IM 侧不会把它识别为表情；可渲染的 reaction 需要从 `--format json` 的结构化事件构造 Feishu `post` 内容。

对 `event_type == "chat_received"` 的事件逐项处理 `payload.chat_received_items`：

- `message_type == 3` 是会中 reaction；构造 IM `post` 内容时，以 [`lark-im` reaction emoji 列表](../../lark-im/references/lark-im-reactions.md) 作为 IM `emotion` 白名单。白名单内的 key 写成 `{"tag":"emotion","emoji_type":"<content>"}`，例如 `JIAYI`、`THUMBSUP`、`OK`。
- 对不在 IM reaction emoji 白名单内的 reaction key，保留原始 key 但写成文本节点，例如 `{"tag":"text","text":"[<content>]"}`；不应直接写入 `emotion.emoji_type`，否则 IM 发送会失败。
- `content` 是原始 reaction key，大小写敏感，按原值与白名单比对。
- 其他聊天消息写成文本节点：`{"tag":"text","text":"<content>"}`。
- 发送用 `im +messages-send --msg-type post --content '<post-json>'`；`--markdown` 不能承载 `emotion` 节点。
- IM 返回 `message_content_emotion_tag's emoji_type is invalid` 时，是其中某个 reaction key 不在 IM 白名单内。

## pretty 输出示例

```text
会议主题：张三的视频会议
会议时间：2026-04-17 15:28:52（进行中）

[00:00:33] 明日之虾BOE(ou_xxx) 加入了会议
[00:00:41] 张三(ou_xxx): [text] 6666
[00:00:44] 张三(ou_xxx) 开始共享《智能纪要：飞书20251022-140223 2026年3月9日》
           URL: https://...
[00:01:32] 张三(ou_xxx): [reaction] JIAYI
```

## 常见错误与排查

| 错误现象 | 根本原因 | 解决方案 |
|---------|---------|---------|
| `--meeting-id is required` | 未传入 `--meeting-id` | 传入长数字 `meeting.id` |
| `10005 bot is not in meeting` | 使用应用身份读取，但应用机器人当前不在会中 | `meeting_id` 来自用户身份发现时用 `--as user` 读取；应用身份读取需要应用机器人在会中。参会人快照用 `vc meeting get`（见下方提示） |
| 用户身份无权限 / 不可见 | 当前用户不是该会议的可见参与者，或 `meeting_id` 不是从用户身份路径获得 | 确认 `meeting_id` 来自 `+meeting-list-active --as user`；应用身份可读的 `meeting_id` 来自 `+meeting-list-active --as bot --user-id <user_open_id>` 或应用机器人入会 |
| `20001 meeting_status_MEETING_END` | 会议已经结束 | 会后产物用 `vc +detail --meeting-ids <meeting.id>` 取得 `note_id` / `minute_token`；参会人用 `vc meeting get` |
| `20002 meeting not exist` | `meeting_id` 错误，或会议实例当前已不可获取（常见于把 9 位会议号当 meeting_id 传） | 确认传入的是长数字 `meeting_id`，不是 9 位会议号 |
| 应用身份权限不足 | 应用权限、租户安装或权限可访问的数据范围未配置完整 | 见 [应用身份权限配置检查](../scenes/live-meeting-attend.md#应用身份权限配置检查)；需要 `vc:meeting.bot.join:write` |
| `HTTP 404` / `HTTP 500` | 服务端当前无法找到或处理该会议实例 | 换一个正在进行且 bot 可见的 meeting_id，或排查后端问题 |

## 提示

- 这是会中事件流查询，不能搜历史会议；搜历史会议用 `+search`。
- 查询"谁参加过某会议"用 `vc meeting get --params '{"meeting_id":"<id>","with_participants":true}'`：参会人快照 API，不依赖 bot 是否参会，对已结束会议也可查；会中事件不是完整参会人列表。

## 相关场景
- [会中事件与会中互动](../scenes/live-meeting-interact.md)
- [应用机器人参会与会中互动](../scenes/live-meeting-attend.md)
