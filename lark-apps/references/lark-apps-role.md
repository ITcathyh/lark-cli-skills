# apps role 域命令（应用角色）

管理妙搭应用内的平台角色、角色成员，以及查询某个用户命中的角色。运行时命令事实以 `lark-cli apps +<cmd> --help` 为准；身份、授权和高风险确认遵循本域 [`SKILL.md`](../SKILL.md)。

## 何时用

列出、查看、创建、更新或删除某个妙搭应用内的平台角色，管理角色的用户、部门或群成员，或查询某个用户在应用中命中的角色。多维表格 / Base 的角色与权限走 `lark-base`；设置谁能访问应用走 `+access-scope-*`。

## 约定

- `app_...` 标识的是妙搭应用，其角色和成员只使用 `apps +role-*` / `apps +role-member-*`，不是 Base 角色命令或 bitable API。
- 角色名称不是 `role_id`。`+role-list --name` 按精确名称过滤；可能 0 条或多条。
- `+role-list` 返回 `has_more=true` 时，用本页 `page_token` 继续查询，直到 `has_more=false`；`total` 不能代替未取回的条目。
- `+role-list`、`+role-get`、`+role-match-list` 的角色数据分别位于 `data.items`、`data.role`、`data.roles`。

## 各命令

### 查询角色

```bash
lark-cli apps +role-list --app-id <app_id> --name '<exact_name>'
lark-cli apps +role-get --app-id <app_id> --role-id <role_id>
lark-cli apps +role-match-list --app-id <app_id> --user-id <ou_x>
```

`+role-match-list --user-id` 只接受 `ou_...`；姓名、邮箱或手机号需先解析为 open ID。

### 创建与更新

```bash
lark-cli apps +role-create --app-id <app_id> --name '<name>' \
  --description '<description>'

lark-cli apps +role-update --app-id <app_id> --role-id <role_id> \
  --name '<new_name>'
```

- `--role-id` 在创建时可选传入（稳定 ID），创建后不能修改。
- 成功响应中的角色位于 `data.role`。

### 删除角色

删除授权按[共享确认规则](../../lark-shared/references/lark-shared-high-risk-approval.md)核对，范围包括 app、role 及其成员（`users` / `departments` / `chats`）的访问影响。

```bash
lark-cli apps +role-get --app-id <app_id> --role-id <role_id>
lark-cli apps +role-member-list --app-id <app_id> --role-id <role_id>
lark-cli apps +role-delete --app-id <app_id> --role-id <role_id> --yes
```

成功响应包含匹配的 `data.role_id` 和 `data.deleted=true`。目标写前已不存在时，删除没有发生。

### 成员 ID 解析

成员 flags 只接受 open ID：用户 `ou_...`、部门 `od-...`、群 `oc_...`。名称或邮箱的解析方式按对象类型区分：

```bash
# 用户：每个姓名或邮箱单独查询。
lark-cli contact +search-user --query '<姓名或邮箱>' \
  --exclude-external-users --page-size 30

# 部门：需拉完分页，取 open_department_id。
lark-cli api POST /open-apis/contact/v3/departments/search \
  --params '{"user_id_type":"open_id","department_id_type":"open_department_id","page_size":50}' \
  --data '{"query":"<部门名称>"}'

# 群：需拉完分页，取名称精确匹配的 chat_id。
lark-cli im +chat-search --query '<群名称>' --page-size 50
```

单次成员写入总数不超过 100。

### 成员操作

```bash
lark-cli apps +role-member-list --app-id <app_id> --role-id <role_id>

lark-cli apps +role-member-add --app-id <app_id> --role-id <role_id> \
  --users ou_x,ou_y --departments od-x --chats oc_x

lark-cli apps +role-member-remove --app-id <app_id> --role-id <role_id> \
  --users ou_x --yes
```

- `+role-member-list` 不分页；`--member-type` 只返回选中类型的字段，未返回的成员字段表示“未查询”而不是空，不能据此断言角色没有其它类型成员。
- `+role-member-list --format table` 是 CLI 原生表格输出。
- 写入完整返回成功之前发起的回读，不能作为写入结果的证据。
- `+role-member-remove --all` 清空角色全部成员；无过滤 `+role-member-list` 三个成员数组均为空即已清空。

## 权限

| 操作 | 所需 scope |
|---|---|
| list / get / member-list / match-list | `spark:app:read` |
| create / update / delete / member-add / member-remove | `spark:app:write` |
