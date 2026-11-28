# Drive 权限与授权指南

> 前置条件：通用认证、scope 与 `--as` 规则见 [`../../lark-shared/SKILL.md`](../../lark-shared/SKILL.md)。

## 何时读取

- 用户要修改文档公开权限，尤其是 `drive permission.public patch` 返回 `91009` / `91010` / `91011` / `91012`。
- 用户要给文档、文件、文件夹、Wiki 或 slides 增加协作者权限，或把访问权限授予当前应用（bot）自身。
- 用户要转移 owner，或对一批文档 / 一个文件夹 / 一个知识空间做权限审计。
- 用户遇到 `permission denied`，但错误表现更像租户对外分享、安全策略或密级拦截，而不是普通 scope 缺失。

如果用户只是想向文档 owner 申请访问权限，优先使用 [`lark-drive-apply-permission.md`](lark-drive-apply-permission.md)。

## 修改公开权限

```bash
lark-cli drive permission.public patch \
  --params '{"token":"<token>","type":"<type>"}' \
  --data '{"link_share_entity":"closed","external_access":false}' \
  --as user --yes --format json
```

- `type` 只支持 `doc`、`sheet`、`file`、`wiki`、`bitable`、`docx`、`mindnote`、`minutes`、`slides`；`folder` / `apps` 可用 `+permission-get-setting` 读取，但不能用本命令写入。
- `type=wiki` 不支持 `external_access`、`invite_external`、`share_entity`。
- `link_share_entity` 可写值：`tenant_readable`、`tenant_editable`、`anyone_readable`、`anyone_editable`、`closed`；各字段含义见 [permission-get-setting](lark-drive-permission-get-setting.md)。
- 当前身份是否有权修改，可先用 `drive permission.members auth --params '{"token":"<token>","type":"<type>","action":"manage_public"}'` 检查；`auth_result=false` 时 patch 会失败，需要有管理权限的用户或 owner 操作。
- 该接口没有回滚；要恢复，需在修改前用 `+permission-get-setting` 记下原值，再 patch 回去。

## 公开权限错误码

调用 `lark-cli drive permission.public patch` 失败时，以下错误码通常表示租户、对外分享或文档密级策略拦截，不是缺少 scope：

| 错误码 | 含义 | 恢复方式 |
|--------|------|----------|
| `91009` | 对外分享被租户安全策略管控，当前用户无法开启 | 无法通过 API 或当前用户开启；需租户管理员调整组织级对外分享策略 |
| `91010` | 文档对外分享未打开 | 先在文档权限设置中打开对外分享，再重试 |
| `91011` | 对外分享被文档密级管控 | 用户需在目标文档内发起密级豁免或降级后重试；操作入口是该文档 URL |
| `91012` | 权限设置被文档密级管控 | 同 `91011` |

## 授权当前应用访问文档

需要将文档权限授予当前应用（bot）自身时：

1. 先执行 `lark-cli api GET /open-apis/bot/v3/info --as bot --jq '.data.open_id'`，直接取得当前应用的 `open_id`。
2. 再调用 `lark-cli drive permission.members create`，用 `member_type=openid`、`member_id=<bot_open_id>` 授权。

```bash
lark-cli drive permission.members create \
  --params '{"token":"<doc_token>","type":"<resource_type>"}' \
  --data '{"member_type":"openid","member_id":"<bot_open_id>","perm":"view","type":"user"}'
```

此方式仅适用于授权给当前应用。授权给其他用户时，直接使用对方的 open_id，无需调用 bot info 接口。

`<resource_type>` 可选值：`doc`、`docx`、`sheet`、`bitable`、`file`、`folder`、`wiki`、`slides`。

## 转移 owner

```bash
lark-cli drive permission.members transfer_owner \
  --params '{"token":"<token>","type":"<type>","need_notification":true,"remove_old_owner":false,"old_owner_perm":"full_access","stay_put":true}' \
  --data '{"member_id":"<new_owner_open_id>","member_type":"openid"}' \
  --as user --yes --format json
```

- `member_type` 只支持 `email`、`openid`、`userid`、`appid`。
- `need_notification` 默认 `true`（通知新 owner，仅 user 身份生效）；`remove_old_owner` 默认 `false`，为 `true` 时原 owner 失去全部权限；`old_owner_perm` 仅在 `remove_old_owner=false` 时生效，默认 `full_access`。
- `stay_put` 默认 `false`：文件位于个人文件夹时会被移到新 owner 的空间；要留在原位需显式传 `true`。
- 没有 `permission.members auth` 那样的写前检查；转移后用 `drive metas batch_query` 读 `owner_id` 验证。没有回滚接口，恢复需反向再转移一次。

## 批量权限审计用到的读取 API

| 需要的事实 | 命令 | 限制 |
|------------|------|------|
| 标题、URL、owner、密级、修改时间 | `drive metas batch_query --data '{"request_docs":[{"doc_token":"<token>","doc_type":"<type>"}],"with_url":true}'` | 单次最多 200 个 `request_docs`；`doc_type` 不支持 `minutes` / `apps`；读不到的项进 `failed_list`（`970002` 类型不支持、`970003` 无权限、`970005` 不存在或已删除） |
| 目标自身公开 / 分享设置 | `drive +permission-get-setting` | 无批量接口，逐个调用；不递归 |
| 直接协作者 / 授权成员 | `drive +member-list` | 只含直接授权，不含继承链 |
| 当前身份能否做某动作 | `drive permission.members auth` | `action` 只有 `view`、`edit`、`share`、`comment`、`export`、`copy`、`print`、`manage_public`；没有 move / full_access，不能据此判断可移动或可管理 |
| 访问统计 / 最近访问记录 | `drive file.statistics get` / `drive file.view_records list` | 只支持 `doc`、`docx`、`sheet`、`bitable`、`mindnote`、`wiki`、`file`；访问记录不是权限列表，无记录不代表无人有权限 |

- Wiki 节点的权限用 `type=wiki` + `node_token` 读取；底层对象的 metadata 用 `obj_type` + `obj_token`。
- `/wiki/space/<space_id>` 是空间 URL；`drive +inspect` 会把路径里的 `space` 当节点 token 查询而失败，应直接取 `space_id` 用 `wiki +node-list` 枚举。
- CLI 没有读取权限继承链、权限变更历史、审计日志或 AI 索引状态的接口。
