---
name: lark-im
version: 1.0.0
description: "飞书即时通讯：发送/回复/搜索消息，管理群聊、成员、表情、加急、聊天附件、标记、Feed 置顶与标签；创建交互卡片及处理按钮回调。持续事件订阅转 lark-event，邮箱邮件转 lark-mail。"
metadata:
  requires:
    bins: ["lark-cli"]
  cliHelp: "lark-cli im --help"
---

# im (v1)

认证、身份、授权与输出契约先读 [`lark-shared`](../lark-shared/SKILL.md)。

## Core Concepts

- **Message**: A single message in a chat, identified by `message_id` (om_xxx). Supports types: text, post, image, file, audio, video, sticker, interactive (card), share_chat, share_user, merge_forward, etc.
- **Chat**: A group chat or P2P conversation, identified by `chat_id` (oc_xxx).
- **Thread**: A reply thread under a message, identified by `thread_id` (om_xxx or omt_xxx).
- **Reaction**: An emoji reaction on a message.
- **Flag**: A bookmark on a message or thread.
- **Feed Shortcut**: A chat pinned to the current user's feed sidebar, identified by `feed_card_id` (an `oc_xxx` open_chat_id for CHAT type).
- **Feed Group**: A tag that groups feed cards in the feed list, identified by `feed_group_id` (ofg_xxx). Members are feed cards, each identified by `feed_id` + `feed_type`. Two types: `normal` (members managed explicitly) and `rule` (members auto-derived from rules).

## Resource Relationships

```
Chat (oc_xxx)
├── Message (om_xxx)
│   ├── Thread (reply thread)
│   ├── Reaction (emoji)
│   └── Resource (image / file / video / audio)
└── Member (user / bot)
```

## Important Notes

### AppLink and Share Links

Prefer CLI-returned links: use `chat_app_link` to open joined conversations, `message_app_link` to open messages, and `share_link` to invite others to groups. If manually building a joined-conversation AppLink, use `https://<applink_host>/client/chat/open?openChatId=<oc_xxx>`, never `chatId=<oc_xxx>` or `lark://...chat_id=<oc_xxx>`.

### Identity and Token Mapping

身份选择与权限恢复按 [共享身份规则](../lark-shared/references/lark-shared-identity-and-permissions.md)。IM 还会校验当前操作者的群成员/群主/管理员身份、租户边界和应用可用范围；具体方法的限制见下方资源索引。

### Sender Name Resolution

When fetching messages (`+chat-messages-list`, `+threads-messages-list`, `+messages-mget`, `+messages-search`), the CLI shows a display name for both user and bot senders:

- **Server-provided name**: the read APIs return `sender_name` (plus the full-i18n `sender_i18n_names` map) on each message `sender`; the CLI surfaces it as the sender's `name` for users and bots alike. No name lookup and no extra permission are needed — **no contact scope** and no `application:bot.basic_info:read`.
- **Fallback to id**: when the server does not provide a name, the sender is shown by its id and the command still exits 0. There is no contact-directory fallback.

The raw `sender_name` is not duplicated in output (its value is in `name`); the full `sender_i18n_names` map (all locales) is preserved for consumers that need a specific language, alongside an optional `open_bot_id` (`ou_`) for bot senders aligned with the message-receive event channel. System messages (`msg_type: system`) have no sender name — that is normal, not an error.

### Default message enrichment (reactions / update_time)

The four message-pulling shortcuts (`+messages-mget`, `+chat-messages-list`, `+messages-search`, `+threads-messages-list`) automatically attach a `reactions` block and (for edited messages) `update_time` to each returned message — no separate `im.reactions.batch_query` call is needed. Pass `--no-reactions` to opt out. For the full contract (output shape, the `im:message.reactions:read` scope requirement, and the "missing field ≠ fetch failure" data rules), read [`references/lark-im-message-enrichment.md`](references/lark-im-message-enrichment.md).

### Compact message output (`--concise`)

Some message-listing shortcuts support `--concise` for compact Markdown output. Use it when the user asks for concise output or a smaller result/file; check `--help` for availability and do not combine it with an explicit `--format`, an enabled `--json`, or a non-empty `--jq`.

### Opt-in resource auto-download (`--download-resources`)

`+chat-messages-list`, `+messages-mget`, and `+threads-messages-list` accept `--download-resources` to save eligible attachments into `./lark-im-resources/` and add a `resources` array to each message. It is off by default; stickers are not downloadable. A failed attachment is reported on that resource without aborting the message pull. Use [`+messages-resources-download`](references/lark-im-messages-resources-download.md) for one attachment. See [`references/lark-im-message-enrichment.md`](references/lark-im-message-enrichment.md) for the output contract.

**Folder resources** are containers, not files — a folder `file_key` cannot be downloaded directly. Expand it first with `lark-cli im files folder --recursive --file-key <folder_key> --srctype message --srcid <message_id>`, then download the files inside with [`+messages-resources-download`](references/lark-im-messages-resources-download.md).

### Card Messages (Interactive)

Card JSON syntax, structural constraints, and the send / reply / `messages patch` commands: [`references/card/lark-im-card-create.md`](references/card/lark-im-card-create.md).

Card messages (`interactive` type) are not yet supported for compact conversion in event subscriptions. The raw event data will be returned instead, with a hint printed to stderr.

`interactive` cards support callback events (`card.action.trigger`) — see [`references/lark-im-card-action-reply.md`](references/lark-im-card-action-reply.md).

### Audio Messages

`--audio` sends a voice message and supports only Opus audio files, for example `.opus` files or Ogg Opus (`.ogg`) files. For `mp3`, `wav`, or other non-Opus audio, either convert to `.opus` first and keep using `--audio`, or send the original file as an attachment with `--file`.

### Sending Doc Content as a Message

To send Lark doc content as a message, fetch the doc with `--doc-format im-markdown` (downgrades residual DocxXML fragments for IM) and pass the output to `--markdown`. Keep `<cite type="user">` tags in that output as-is.

### Flag Types

Flags support two layers:

- **Message-layer flag**: `(ItemTypeDefault, FlagTypeMessage)` — regular message bookmark
- **Feed-layer flag**: `(ItemTypeThread/ItemTypeMsgThread, FlagTypeFeed)` — thread as feed-layer bookmark

Item types for feed-layer flags:
- **ItemTypeThread** (4) = thread in a topic-style chat
- **ItemTypeMsgThread** (11) = thread in a regular chat

### Feed Shortcut

Feed shortcuts add chats to the current user's feed sidebar. They are distinct from flags:

- **Flag** = bookmark on a message/thread, scoped to the user's bookmark list.
- **Feed shortcut** = entry in the user's feed sidebar (currently only chats).

Key limits:
- Only **CHAT-type** (`feed_card_id` is `oc_xxx`) is exposed via OpenAPI; doc/app/subscription shortcuts exist internally but are not yet whitelisted.

## Shortcuts（推荐优先使用）

| Shortcut | 说明 |
|----------|------|
| [`+chat-create`](references/lark-im-chat-create.md) | 建群或话题群（`--chat-mode group|topic`），可设公开/私有、邀请成员和机器人、指定机器人管理员 |
| [`+chat-list`](references/lark-im-chat-list.md) | 列当前身份所在的会话，默认只含群；`--types=p2p,group` 含单聊（仅 user）；`--exclude-muted` 仅 user |
| [`+chat-members-list`](references/lark-im-chat-members-list.md) | 列群成员，分 `users[]` / `bots[]` 返回；`--member-types` 过滤；服务端截断时返回 `truncations[]` |
| [`+chat-messages-list`](references/lark-im-chat-messages-list.md) | 列群聊或单聊消息；接受 `--chat-id` 或 `--user-id`（自动解析单聊 chat_id），支持时间范围与 `--order` |
| [`+chat-search`](references/lark-im-chat-search.md) | 按 `--query` 关键词和/或 `--member-ids` 搜可见群，例如按群名查 chat_id；`--exclude-muted` 仅 user |
| [`+chat-update`](references/lark-im-chat-update.md) | 改群名或群描述 |
| [`+message-read-users`](references/lark-im-message-read-status.md) | 列一条消息的已读用户；两种身份所需 scope 不同 |
| [`+messages-edit`](references/lark-im-messages-edit.md) | 编辑消息内容（text/post，含附件区）；仅 bot，user 身份会被服务端拒绝 |
| [`+messages-mget`](references/lark-im-messages-mget.md) | 按 ID 批量取消息，最多 50 个 `om_`，补发送者名、展开话题回复 |
| [`+messages-read-status`](references/lark-im-message-read-status.md) | 批量查当前用户是否已读 1–50 条消息；仅 user，返回可读条目和无效 ID |
| [`+messages-reply`](references/lark-im-messages-reply.md) | 回复消息，支持话题内回复、text/markdown/post/媒体和幂等键 |
| [`+messages-resources-download`](references/lark-im-messages-resources-download.md) | 下载消息里的图片或文件；文件夹不能直接下载，先用 `im files folder --recursive` 展开再逐个下载 |
| [`+messages-search`](references/lark-im-messages-search.md) | 跨会话搜消息，按会话、发送者、附件、时间过滤；`--page-all` / `--page-limit` 自动翻页 |
| [`+messages-send`](references/lark-im-messages-send.md) | 向群或用户发消息，支持 text/markdown/post/媒体和幂等键 |
| [`+threads-messages-list`](references/lark-im-threads-messages-list.md) | 列话题内消息；接受 `om_` / `omt_`，自动解析 thread_id，支持 `--order` |
| [`+flag-create`](references/lark-im-flag-create.md) | 给消息加标记；仅 user；默认消息层，`--flag-type feed` 为 feed 层 |
| [`+flag-cancel`](references/lark-im-flag-cancel.md) | 取消标记；不传 `--flag-type` 时尽量同时取消消息层和 feed 层 |
| [`+flag-list`](references/lark-im-flag-list.md) | 列标记；仅 user；`--page-all` 受 `--page-limit` 限制（默认 20，最多 1000），`has_more=true` 表示结果不全 |
| [`+feed-shortcut-create`](references/lark-im-feed-shortcut-create.md) | 把群加入 Feed 置顶；仅 user，仅 `oc_` 群，每次最多 10 个，`--head` / `--tail` 控制位置，部分失败返回 `ok:false` 明细 |
| [`+feed-shortcut-remove`](references/lark-im-feed-shortcut-remove.md) | 移除 Feed 置顶；仅 user，每次最多 10 个，移除不存在的置顶视为成功 |
| [`+feed-shortcut-list`](references/lark-im-feed-shortcut-list.md) | 列一页 Feed 置顶；仅 user；默认补群详情，`--no-detail` 跳过并免去 `im:chat:read` scope |
| [`+feed-group-list`](references/lark-im-feed-group-list.md) | 列 Feed 标签分组；仅 user |
| [`+feed-group-list-item`](references/lark-im-feed-group-list-item.md) | 列某个标签分组里的会话卡片；仅 user，补 chat_name |
| [`+feed-group-query-item`](references/lark-im-feed-group-query-item.md) | 按 ID 查标签分组里的指定卡片；仅 user，补 chat_name |

## API Resources

### messages

  - `read_status` — [ref](references/lark-im-message-read-status.md)
  - `read_users` — [ref](references/lark-im-message-read-status.md)
  - `patch` — [ref](references/card/lark-im-card-create.md)

### reactions

  - `batch_query` — [ref](references/lark-im-reactions.md)
  - `create` — [ref](references/lark-im-reactions.md)
  - `delete` — [ref](references/lark-im-reactions.md)
  - `list` — [ref](references/lark-im-reactions.md)

### feed.groups

  - `batch_add_item` — [ref](references/lark-im-feed-groups.md)
  - `batch_query` — [ref](references/lark-im-feed-groups.md)
  - `batch_remove_item` — [ref](references/lark-im-feed-groups.md)
  - `create` — [ref](references/lark-im-feed-groups.md)
  - `delete` — [ref](references/lark-im-feed-groups.md)
  - `update` — [ref](references/lark-im-feed-groups.md)
