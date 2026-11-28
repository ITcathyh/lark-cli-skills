# apps automation 触发器命令族

管理妙搭应用的自动化触发器（定时 / 记录变更 / Webhook / 飞书审批四类）。全部操作需 `--as user`（AuthType: user）。`--help` 是参数细节的完整来源；本文件只记录不看就会做错的领域规则。

## 何时用（路由锚点）

**用户消息里出现「妙搭应用名 / app_id」+ 以下任一意图时用本命令族，不是 lark-event 或 lark-openapi-explorer：**

- 「（每天 / 定时 / 每 N 小时 / 每周 X）自动跑 / 自动触发 / 定时同步」→ `+automation-create --trigger-type cron`
- 「数据表 / 记录 / 表里 X 字段（新增 / 更新 / 删除 / 变化）时（触发 / 通知 / 处理）」→ `+automation-create --trigger-type record-change`
- 「（webhook / 外部回调 / 外部系统调用 / HTTP 触发）」→ `+automation-create --trigger-type webhook`
- 「（审批 / 报销 / 请假 / 出差）（通过 / 拒绝 / 提交 / 撤回）后自动 X」→ `+automation-create --trigger-type feishu-approval`
- 「这个应用配了哪些（自动化 / 触发器 / 定时任务）」→ `+automation-list`
- 「（暂停 / 停用 / 先别自动跑 / 关掉自动触发）某个（触发器 / 定时任务 / 自动化）」→ `+automation-disable`（不是 update 改条件；CLI 不提供删除）
- 「启用 / 启动已有 trigger」→ `+automation-enable`
- 「换 / 重置 webhook 回调地址 / URL」→ `+automation-update --reset-url --app-env <preview|runtime>`
- 「换 / 重置 / 轮换 webhook token / bearer」→ `+automation-update --reset-token`
- 「触发器没反应 / enable 了不触发 / 为什么没执行」→ 见「未触发时的排查」

**边界**：`lark-event` 是**实时事件流消费**（agent 长连接订阅事件），不管妙搭应用触发器的**配置**。「审批通过触发」在妙搭应用语境下是本命令族的 `feishu-approval` 类型。

触发器以 **应用内唯一的 `--name`** 定位（不是 id）。所有单条命令都用 `--app-id` + `--name`；`+automation-list` 可查已有名字。

## 四类触发器 payload

`--trigger-type` 用 kebab-case（`cron` / `record-change` / `webhook` / `feishu-approval`），CLI 内部转 snake_case 下推。类型专属 flag 只在对应类型生效。

### webhook（外部回调）

- 回调 URL 分 **preview / runtime 两套**，互相独立，创建时不回显；用 `+automation-get` 查当前配置，用 `+automation-update --reset-url --app-env <preview|runtime>` 轮换。
- Bearer Token 是回调鉴权凭证，见下方「凭证脱敏与一次性回显」。

### feishu-approval（飞书审批）

- `--event-type` 必填，取 `approval_instance` 或 `approval_task`，决定状态用哪套 flag：
  - `approval_instance` → `--instance-status`（可重复）
  - `approval_task` → `--task-status`（可重复）
- 状态按 `event-type` 分桶校验，两桶枚举**不完全相同**（`PENDING`/`APPROVED`/`REJECTED`/`REVERTED`/`OVERTIME_CLOSE`/`OVERTIME_RECOVER` 两桶共享；`TRANSFERRED`/`ROLLBACK`/`DONE` 仅 task 有；`CANCELED`/`DELETED` 仅 instance 有）；传错桶的状态会被 CLI 本地拦截，错误信息会打印该桶的合法值列表。
- `--approval-code` **可选**。不传时匹配所有审批定义；限定某个审批流程需从**飞书审批管理后台**获取 code，触发器 OpenAPI 不提供审批定义查询能力。

## 凭证脱敏与一次性回显（安全关键）

- `+automation-get` / `+automation-list`：**恒不返回明文 Bearer Token**——`trigger_condition.token_value` 被抹为 `null`。
- `+automation-update --enable-token` / `--reset-token`：明文 Bearer Token **仅当次 stdout 回显一次**，同时 stderr 打印一次性告警：
  ```text
  warning: this bearer token is shown only once and is NOT stored by lark-cli — copy it now and store it in your own secret manager.
  ```
- Webhook URL 同理：`--reset-url` 后新 URL 仅当次回显一次，旧 URL 立即失效。
- CLI 不落盘任何明文 token/URL（不写 cache / config / recent / debug log / 错误信息）。
- **Token 丢失只能 reset**：唯一恢复方式是 `+automation-update --reset-token`（旧 token 同时失效）。

## 高危操作

`+automation-update` 整体是 `high-risk-write`，任何一次调用都需显式 `--yes`；缺少时退出码 10，授权按 [共享确认规则](../../lark-shared/references/lark-shared-high-risk-approval.md) 处理。Webhook 动作 flag 的后果：

- `--reset-url`（需配 `--app-env preview|runtime`）：该环境旧回调 URL 立即失效。
- `--reset-token`：旧 token 立即失效。
- `--disable-token`：关闭 token 校验，旧 token 作废；之后 `--enable-token` 会生成新 token。

四个 Webhook 动作 flag（`--reset-url` / `--enable-token` / `--disable-token` / `--reset-token`）**每次只能传一个**。

**无鉴权公网回调**：`--disable-token` **叠加** `--white-ip-list '[]'`（清空 IP 白名单）会让 Webhook 触发器**任何来源都能触发**，没有任何一道防线拦截。

## 启用状态与线上代码

- `+automation-create` 默认 disabled，不会自动触发（`--status enabled` 可创建即启用）。
- 触发器执行的是**线上已发布**的应用代码：应用未发布时 enable 也不会有实际效果；已 enabled 的 trigger 在新 release `finished` 后立即按新代码执行。
- `+release-list --status finished` 只能证明线上有已发布版本，不能证明该 trigger name 已绑定 handler。发布状态语义见 [`+release-get`](lark-apps-release-get.md)；`+list` 的 `is_published=true` 不代表本轮发布完成。

## 本地全栈 handler

- 业务 handler 的实现与接入以应用仓库 `.agents/skills/` 下的 `trigger-guide` 为准。
- 代码侧绑定名称必须与 `--name` 逐字相同，不能用 trigger ID 或方法名代替。
- 有已证实运行时代码契约的只有 cron、webhook、record-change 的 `INSERT` / `UPDATE` / `DELETE`。record-change 的 `UPSERT` 与 feishu-approval 可创建、更新、启停配置，但没有已证实的 handler 契约或实际投递验证——enable 或 API 成功不代表业务代码已执行；UPSERT 不等同于 UPDATE。

## 运行时验证的副作用

- 启用 trigger 不制造事件；验证需要真实 runtime 条件：cron 等计划时间；webhook 向已有 runtime URL 发请求；record-change 需要对目标表执行真实 DML。
- record-change 的测试写入会命中同一环境、表和操作上所有 enabled 的 record-change trigger（`+automation-list --trigger-type record-change --all` 可列出），恢复 UPDATE 或清理 INSERT 也会再次触发。
- 没有通用的 `automation-debug` 或 trigger 日志 shortcut。

## 未触发时的排查

可检查的信号：

| 信号 | 怎么看 |
|---|---|
| handler 已按名称接入 | 应用仓库代码里的绑定名与 `--name` 逐字相同，接入方式符合 `.agents/skills/` 下的 `trigger-guide` |
| 含 handler 的代码已上线 | 对应 release 的 `+release-get` 为 `finished`，其 `commit_id` 包含该 handler；`+release-list --status finished` 只说明有已发布版本 |
| trigger 已启用 | `+automation-get` 返回的状态为 enabled |
| 触发条件匹配 | `+automation-get` 的触发条件：cron 表达式与 timezone；record-change 的表、`event`、`fields`；webhook 调用的是 preview 还是 runtime URL、token 与 IP 白名单；feishu-approval 的 `event_type`、状态与 `approval_code` |
| 运行时报错 | `+log-list --keyword <关键词>` / `+log-get`（仅线上） |

飞书审批事件没有投递到应用属于服务端事件投递问题，不在应用代码侧。

## 常见错误与决策场景

| 现象 / 用户意图 | 正确处理 |
|---|---|
| 创建报名字冲突（`--name` 应用内唯一） | 换名或加后缀 |
| cron 报非法 / 间隔过小 | 须为五段式，最小间隔 30 分钟；分钟字段为 `*` 或 `*/n`(n<30) 会被拒 |
| `--reset-url` 报缺 app-env | 补 `--app-env preview` 或 `--app-env runtime` |
| 想把 cron 触发器改成 webhook（跨类型改） | update 不支持换类型，CLI 也不提供删除。旧触发器只能 `+automation-disable` 停用（保留在应用里），另建一个 webhook 触发器；彻底删除需在妙搭 web 手动操作 |
| 「token 泄露了」 | `+automation-update --reset-token --yes` 轮换（旧 token 立即失效）；`--disable-token` 会关闭校验 |
| 「回调 URL 泄露了」 | `+automation-update --reset-url --app-env <env> --yes` 轮换 |

## 不支持

审批定义查询、Webhook 消费端实现、实时触发日志 tail。
