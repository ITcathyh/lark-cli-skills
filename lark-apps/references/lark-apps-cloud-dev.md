# lark-apps 云端会话开发

适用：让云端妙搭 Agent 生成或迭代应用，而不是把代码拉到本地开发。

## 核心流程

整个开发在云端进行：本地只负责「发消息 + 轮询状态」，不拉源码、不产出代码、不启动本地 dev server。所有 session/chat 命令都以用户身份执行（`--as user`）。

### 资源模型：app → session → turn

三层父子关系，下层都挂在上层之下：

- **app（应用资产）**：一个妙搭应用，由 `+create` 创建并拿到 `app_id`。`--app-type` 取 `frontend`（无数据库）或 `full_stack`（有数据库），见 SKILL.md「应用类型与开发路径」。
- **session（会话）**：一个 app 下的一段独立对话上下文，由 `+session-create` 创建并拿到 `session_id`。一个 app 可有多个 session；`is_active` 表示该 session 当前是否可写（可发起对话）。
- **turn（轮）**：一个 session 里的一轮交互 = 一条用户消息 + 妙搭 Agent 针对它的生成/迭代。`+chat` 发一条消息就发起一轮；轮的句柄是 `turn_id`，状态看 `latest_turn.status`。

### 执行模型：异步 + 轮询

`+chat` 把消息入队后**立即返回、不等生成完成，响应不带 `turn_id`**；本轮状态与轮询节奏全靠 `+session-get` 读 `latest_turn.status` / `is_streaming` / `next_poll_after_ms`。

`+session-get` 关键字段（全部 snake_case）：

- `is_streaming`：当前是否有一轮正在跑（`true`=还在生成）。
- `latest_turn.status`：最近一轮的状态，只有 `running` / `completed` / `failed` / `cancelled`。
- `latest_turn.turn_id`：最近一轮的句柄（`+session-stop --turn-id`、`+session-messages-list --turn-id` 用它）。
- `latest_turn.user_message`：本轮用户发的消息。
- `latest_turn.messages`：本轮完成后回看全貌的消息列表，按时序排列、每条带 `role`（`user` / `assistant` / `tool` 等）。它在本轮 running/初始化期可能为空——进行中的实时进展用 `+session-messages-list --turn-id <latest_turn.turn_id>` 读（running 期间即可读，续拉时把上次响应的 `next_page_token` 作 `--page-token` 只取新消息）。
- `queued_messages` / `queued_count`：还没开始跑、排在后面的消息。
- `next_poll_after_ms`：建议的下次轮询间隔（毫秒，固定值）。

状态语义：

- `is_streaming=true`、`building` / `running` / `streaming` 表示仍在生成。
- `is_streaming=false` 且 `latest_turn.status=completed` 表示本轮完成，可发下一条；这只说明云端生成结束，不等于已发布部署。
- `+session-stop --turn-id <turn_id>` 只停止正在运行的当前轮，不关闭会话；停完仍可继续 `+chat`。
- `+session-list` 只负责发现会话，不含执行状态；它返回空不等于无状态可查（session_id 也可能来自上下文）。会话进度用 `+session-get` 查，`+session-list` / `+release-list` 不能代替。

### 典型链路

```bash
# 1) 建 app，拿 app_id
lark-cli apps +create --name "待办应用" --app-type full_stack \
  --description "支持新增、完成、筛选待办"

# 2) 在该 app 下建 session，拿 session_id
lark-cli apps +session-create --app-id app_xxx

# 3) 发消息发起一轮（异步入队，立即返回，无 turn_id）
lark-cli apps +chat --app-id app_xxx --session-id sess_xxx --message "做一个待办清单页面"

# 4) 轮询本轮状态；完成后从 latest_turn.messages 读取结果
lark-cli apps +session-get --app-id app_xxx --session-id sess_xxx

# 找该 app 已有的会话
lark-cli apps +session-list --app-id app_xxx
```

## 初始化 vs 增量修改

`+chat` 单轮耗时取决于目标 app 是否**已初始化**（session 是新建的不代表 app 没初始化过）：

| 状态 | 服务端动作 | 单轮耗时 |
|---|---|---|
| 已初始化 → **增量修改** | 云端 Agent 在已有云端工作区上对**已提交代码**做局部修改，跳过方案设计与首次生成 | 通常分钟级 |
| 未初始化 → **首次初始化 + 生成** | 服务端跑完整的应用初始化流程：需求分析、技术方案、数据模型、UI 与后端代码生成、首版代码提交到云端工作区 | 视需求复杂度，**通常 20~50 分钟** |

已初始化的信号：本地存在该 app 的项目目录且 git commit 数 > 2；或应用在云端至少有一个已提交版本（`+session-get` 返回里出现已提交版本信息，或 `+list` 中该 app `is_published: true`）。初始化阶段 `+session-get` 可能长时间持续返回 `building` / `running`，属正常状态。
