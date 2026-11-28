---
name: lark-wiki
version: 1.0.3
description: "飞书知识空间、成员与节点管理：浏览层级、创建、移动、复制或删除节点，维护个人文档库。Wiki 链接按操作意图分流；正文与表内数据走对应内容 skill，文件上传、搜索、评论和权限走 lark-drive。"
metadata:
  requires:
    bins: ["lark-cli"]
  cliHelp: "lark-cli wiki --help"
---

# wiki (v2)

认证、身份、全局参数与写操作确认遵循 [lark-shared](../lark-shared/SKILL.md)。

## 身份与 URL

个人知识库任务显式使用 `--as user`；应用视角使用 `--as bot`。节点解析与后续操作保持同一身份。

`/wiki/` URL 表示节点，不决定操作域：层级/空间/成员走本 skill；正文、表格或 Slides 内容走对应内容 skill；底层类型未知时按 [Wiki 路由](../lark-shared/references/lark-wiki-token-routing.md) 解析。doubao.com 同样按路径和意图处理。

## 快速决策

- 按主题 / 关键词收集资料到知识库：召回用 `drive +search`（同时覆盖 Drive 和 Wiki，`--space-ids` 可限定空间）；`wiki +node-list` 只能逐层列出已知空间的节点。移动命令按源和目标选择，见 [`wiki +move`](references/lark-wiki-move.md)。
- 整理 / 盘点知识库或个人文档库：用 `wiki +node-list` 递归盘点，`wiki +node-create` 建目录节点，`wiki +move --node-token` 移动已有节点；Drive 侧盘点与权限读取见 [`lark-drive`](../lark-drive/SKILL.md) 的「批量盘点、归档与权限审计」。
- 把已有 Wiki 节点移出知识库，放到 Drive 文件夹或“我的空间”根目录：用 `wiki +move-to-drive`，不是 `wiki +move` 或 `drive +move`。该操作改变节点归属和权限继承。
- 从知识库 URL（`.../wiki/<token>`）取空间 ID 做成员操作：`lark-cli wiki +node-get --node-token '<wiki_url>' --format json` 的 `data.space_id`。节点解析与后续成员操作用同一 `--as` 身份，user 与 bot 的可见范围不同。
- 删除知识空间：先读 [delete-space](references/lark-wiki-delete-space.md)，将名称或 URL 解析为真实 `space_id`；名称匹配需翻完可见空间，避免漏掉同名目标。删除包含空间下所有节点。
- 用户要在知识库中创建新节点，优先使用 `lark-cli wiki +node-create`。
- 用户要**原地重命名 Wiki 节点 / 修改节点标题**：使用 `lark-cli drive +update-title --url '<wiki_url>' --title '<new_title>'`。该命令保留同一个 `node_token`，并会根据 API 返回给出准确的缺失 scope 和授权提示；不要探索 raw `wiki.nodes` 的 `update_title` 端点，也不要通过复制或新建第二个节点实现改名。
- 用户要列出 Wiki 节点：`wiki +node-list --space-id <space_id>`；个人文档库传 `my_library`（仅 `--as user`），已有 wiki URL 用 `wiki +node-get` 取 `data.space_id`，其他空间用 `wiki +space-list` 查。不要把 wiki URL、node token、doc token、名称直接当 `--space-id`。钻子节点时 `--parent-node-token` 必须是 wiki node token；如果用户给的是 docx/sheet/base URL，先用 `wiki +node-get --node-token <url>` 解析出 `node_token`。
- 添加成员/管理员：按下方「成员 ID 来源」准备 `--member-id`，再用 `wiki +member-add`。
- 用户说“查看 / 列出空间成员”：用 `wiki +member-list`。
- 用户说“移除 / 删除空间成员”：用 `wiki +member-remove`，必须传齐原始授予时的 `--member-type` 和 `--member-role`（不知道就先 `wiki +member-list` 查一下）。

## Shortcuts（推荐优先使用）

获取或解析 Wiki 节点统一使用 `wiki +node-get`，包括只为获取 `space_id`、`node_token`、`obj_token` 或 `obj_type` 的中间步骤。

| Shortcut | 说明 |
|----------|------|
| [`+move`](references/lark-wiki-move.md) | Move a wiki node, or move a Drive document into Wiki |
| [`+move-to-drive`](references/lark-wiki-move-to-drive.md) | Move a wiki node to a Drive folder and poll the async task |
| [`+node-create`](references/lark-wiki-node-create.md) | Create a wiki node with automatic space resolution |
| [`+delete-space`](references/lark-wiki-delete-space.md) | Delete a wiki space, polling the async delete task when needed |
| [`+space-list`](references/lark-wiki-space-list.md) | List all wiki spaces accessible to the caller |
| [`+space-create`](references/lark-wiki-space-create.md) | Create a wiki space (user identity only) |
| [`+node-list`](references/lark-wiki-node-list.md) | List wiki nodes in a space or under a parent node (supports pagination) |
| [`+node-copy`](references/lark-wiki-node-copy.md) | Copy a wiki node to a target space or parent node |
| [`+node-get`](references/lark-wiki-node-get.md) | Get a wiki node's details by node_token / obj_token / Lark URL |
| [`+node-delete`](references/lark-wiki-node-delete.md) | Delete a wiki node, polling the async delete task when needed |
| [`+member-add`](references/lark-wiki-member-add.md) | Add a member to a wiki space |
| [`+member-remove`](references/lark-wiki-member-remove.md) | Remove a member from a wiki space |
| [`+member-list`](references/lark-wiki-member-list.md) | List members of a wiki space (supports pagination) |

## 成员 ID 来源

| `--member-type` | `--member-id` 来源 |
|---|---|
| `openid` | `lark-cli contact +search-user --query "<姓名/邮箱/手机号>" --format json` 的 `open_id` |
| `openchat` | `lark-cli im +chat-search --query "<群名关键词>" --format json` 的 `chat_id` |
| `appid` | 应用 ID，通常为 `cli_xxx` |
| `userid` / `unionid` | 先拿 `open_id`，再 `lark-cli api GET /open-apis/contact/v3/users/<open_id> --params '{"user_id_type":"open_id"}' --format json` 读 `user_id` / `union_id` |
| `opendepartmentid` | 无 shortcut：`lark-cli api POST /open-apis/contact/v3/departments/search --as user --params '{"department_id_type":"open_department_id"}' --data '{"query":"<部门名>"}'`。部门成员只支持 `--as user`，bot 调用会在后端失败 |

## 目标语义

- `我的文档库` / `My Document Library` / `我的知识库` / `个人知识库` / `my_library` 是 **Wiki 个人知识库**，不是 Drive 根目录。写入前用 `lark-cli wiki spaces get --params '{"space_id":"my_library"}'`（仅 user 身份）取真实 `space_id`，再用于 `wiki +move` 等命令；user 身份下 `wiki +node-create` 既不传 `--space-id` 也不传 `--parent-node-token` 时会自动解析到个人知识库。
- Drive 文件夹、云空间（云盘/云存储）根目录、`我的空间` 是 Drive 目标：源对象是 Wiki 节点用 `wiki +move-to-drive`，源对象已在 Drive 用 `drive +move`。

## 不在本 skill 范围

- 上传文件到知识库节点下 → [`lark-drive`](../lark-drive/SKILL.md)（`drive +upload --wiki-token`）
- 下载 Wiki 节点对应的文件（底层 `obj_type` 为 `file`）→ [`lark-drive`](../lark-drive/SKILL.md)：`drive +download --wiki-token <node_token>` 或 `drive +download --url <wiki_url>`（CLI 会先把 Wiki 节点解析到底层文件再下载）；底层是 `docx`/`sheet`/`bitable`/`slides` 等在线文档时改用 `drive +export`
- 编辑文档正文内容 → [`lark-doc`](../lark-doc/SKILL.md)
- 表格 / 多维表格数据操作 → [`lark-sheets`](../lark-sheets/SKILL.md) / [`lark-base`](../lark-base/SKILL.md)
- 按名称搜索文档 / Wiki / 表格文件、评论与权限管理 → [`lark-drive`](../lark-drive/SKILL.md)
