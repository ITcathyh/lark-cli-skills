# 飞书思维笔记（Mindnote）

思维笔记的入口属于 `lark-doc`，但命令是 `lark-cli mindnotes nodes list/create`，不是 `docs +...`。这组命令只能读取已有思维笔记的节点、在其中新增或更新节点；`mindnotes nodes create` 不会新建思维笔记文件。新建方式见 [`lark-doc`](../SKILL.md) 的思维笔记路由。

## 获取 `mindnote_id`

`--mindnote-id` 传 **Mindnote 文档 token**，不是节点 ID。

```bash
# 用户给了 Mindnote URL，或给了可能包着 Mindnote 的 Wiki URL
lark-cli drive +inspect --url "<mindnote_or_wiki_url>"
```

- 普通 Mindnote URL：`drive +inspect` 返回的 Mindnote token 可作为 `--mindnote-id`。
- Wiki URL：`/wiki/` 路径里的 wiki token 不是 Mindnote token，直接传给 `mindnotes nodes list` 通常返回 `3410003 resource not found`；`drive +inspect` 会解包，确认底层类型是 `mindnote` 后用返回的真实 token。

## 命令

```bash
# 读取节点列表
lark-cli mindnotes nodes list --mindnote-id "<mindnote_token>"

# 创建子节点
lark-cli mindnotes nodes create \
  --mindnote-id "<mindnote_token>" \
  --data '{"client_token":"<client_token>","nodes":[{"parent_id":"node_parent123","texts":[{"element_type":"text","text":{"content":"子节点内容"}}],"highlight":"yellow","finish":false}]}'

# 更新已有节点
lark-cli mindnotes nodes create \
  --mindnote-id "<mindnote_token>" \
  --data '{"client_token":"<client_token>","nodes":[{"node_id":"node_existing123","texts":[{"element_type":"text","text":{"content":"更新后的节点内容"}}],"highlight":"blue","finish":true}]}'
```

- `nodes[]` 带 `parent_id` 表示新增子节点（`parent_id` 来自 `nodes list`），带已有 `node_id` 表示更新该节点。
- `client_token` 是幂等标识，重试时复用同一个值可避免重复创建或重复更新。

## 请求体

富文本字段 `texts` / `notes` 是元素数组。最常见的是：

```json
[{"element_type":"text","text":{"content":"节点内容"}}]
```

### 节点图片（`nodes[].images`）

`nodes[].images` 接收的是**图片 token**，不是本地文件路径，也不是 URL。

```bash
# 先上传图片，拿到 token
lark-cli docs +media-upload --file ./image.png --parent-type mindnote_image --parent-node <mindnote_token>

# 再把 token 写进节点
lark-cli mindnotes nodes create \
  --mindnote-id "<mindnote_token>" \
  --data '{"client_token":"<client_token>","nodes":[{"node_id":"node_existing123","images":[{"token":"canonical_token"}]}]}'
```

## 参考

- [lark-drive](../../lark-drive/SKILL.md) — 解析 Mindnote / Wiki 等云空间资源
