# BaseApp（应用模式）操作指引

> 接口和组件字段以 CLI 当前版本的 API 元数据、[组件配置 reference](lark-base-app-block-data-config.md) 和服务端校验结果为准；组件名称不隐含额外约束。

## 能力边界

当前 CLI 不支持以下操作，也没有可组合出同等效果的命令：

- **复制 BaseApp：** 没有 BaseApp 复制命令。`+base-copy` 只支持 Base，不接受 `app_token`；`+app-create` 只创建全新空 BaseApp，不复制页面和组件；Drive copy 也不产生 BaseApp 副本。
- **PageGroup：** 页面层级只支持顶级 Page；PageGroup 的创建、归属设置，以及把现有 Page 移入页面组均不支持。
- **从 Workspace 移出或移除资源：** 只有 `+workspace-move-in`，没有 `workspace move-out` / `workspace remove`。`lark-cli drive +move` 只改变 Base 或 BaseApp 在云盘中的目录位置，不改变其 Workspace 归属。
- **Page 复制和页面图标：** 不支持；`+app-page-create` 只新建空 Page，不含原 Page 的内容、组件或图标。
- **Page / Block 的其他限制：**

| 操作 | 状态 |
|---|---|
| 自动排版 / 重新布局页面组件 | 没有 App page arrange；`+dashboard-arrange` 只作用于 Base 仪表盘 |
| 删除页面组件 | 没有 App block delete，只能在 UI 处理；`+dashboard-block-delete` 只作用于 Base 仪表盘 |
| 修改组件位置 / 大小 / 置顶 | 布局、位置、尺寸不属于公开 Create/Update 协议 |
| 修改已有组件的 `type/sub_type` | 创建后不可修改，`+app-block-update` 只接受 `name` 和 `data_config`；只能在 UI 处理 |
| 修改已存在 App 的主题 | `--theme-style` 只在 `+app-create` 时生效 |
| 读取或修改 `type=unsupported` 的组件 | 列表只用于识别该组件存在；`+app-block-get`、`+app-block-get-data`、`+app-block-update` 会报错 |

`+dashboard-*` 命令只作用于 Base 内的仪表盘，`dashboard_id` 是 `blk` 开头、组件 ID 是 `cht` 开头；AppMode 的 `pge` 页面和 `wgt` 组件不属于它们的作用域。

## Token 与命令

| 对象 | 标识 | 命令 |
|---|---|---|
| Workspace | `workspace_token` | `+workspace-create` / `+workspace-entity-list` / `+workspace-move-in` |
| BaseApp | `app_token` | `+app-create/get`；重命名和删除见下方 |
| Base | `base_token` | `+base-create` 返回；表、字段、记录命令使用它 |
| Page | `page_id` | `+app-page-list/get/create/update/delete` |
| Block | `block_id` | `+app-block-list/get/create/update` |

页面和组件命令使用 `app_token`；Base 数据命令使用 `base_token`。`+app-block-get-data` 使用 `app_token + base_token + chart_token`：CLI 参数名仍为 `--block-id`，但必须传组件返回的 `chart_token`，不能传普通 `block_id`；`--base-token` 取该图表 `data_config.base_token`。请求路径与仪表盘图表数据接口相同，`page_id` 不参与请求。

BaseApp / AppMode 是 Base 域能力，但不能只凭 `/app/` 路径判断平台。妙搭 `/app/app_...` 与 `/page/<meta_token>` 转 `lark-apps`；其余 Base/BaseApp 链接用 `+url-resolve`，实体类型以解析结果为准。Workspace URL 形如 `/base/workspace/<workspace_token>`，命令参数传其中的 `workspace_token`。

## 查询应用

- 没有 `lark-cli base +app-list`。列出某个 Workspace 内的 BaseApp 用：

  ```bash
  lark-cli base +workspace-entity-list \
    --workspace-token <workspace_token> \
    --type baseapp \
    --page-size 30
  ```

  `--page-size` 最大 30；`has_more=true` 时用返回的 `page_token` 继续。返回 `entities[].name`、`entity_type`、`token` 和 `url`。

- `+app-get` 返回页面摘要；`ref` 只描述当前组件已经引用的数据源，没有被组件引用的 Base 不会出现在其中。

## 创建应用

- `--workspace-token` 必填；`+app-create` 只调用 App 创建接口，不创建 Workspace、Base，也不移动资源，也不接收 `base_token`。组件通过 `data_config.base_token` 引用 Base。
- 列表组件只能引用一个 Base，且该 Base 必须与 App 在同一 Workspace；Base 不在该 Workspace 时用 `+workspace-move-in` 移入。
- `+app-create` 会同时生成一个系统默认 Page，但创建响应不返回它的 `page_id`；用 `+app-get` 或 `+app-page-list` 读取，可用 `+app-page-update` 重命名：

```bash
lark-cli base +app-get --app-token <app_token> --as user
lark-cli base +app-page-update \
  --app-token <app_token> \
  --page-id <default_page_id> \
  --name "<page_name>" \
  --as user
```

- 同一 Page 的多个组件必须串行创建；并发创建会返回布局重叠错误。Page 名在 App 内唯一，组件名在 Page 内唯一。
- 多步编排中，每个成功的 shortcut 都会立即产生资源且不自动回滚；输出 `status=partial` 时含已完成/失败步骤和可执行的 `retry.command`。

## 重命名应用

```bash
lark-cli drive files patch \
  --file-token <app_token> \
  --type bitable \
  --data '{"new_title":"新名称"}'
```

BaseApp 与 Base 在 Drive 文件接口中都使用 `type=bitable`。`new_title` 只更新应用标题，不会重命名它引用的 Base，也不会修改 Page 或 Block。

## 删除应用

```bash
lark-cli drive +delete --file-token <app_token> --type bitable --yes
```

- 删除 BaseApp 应用本体走 `lark-drive`；`--type bitable`，`--file-token` 传 `app_token`。

## 组件配置

列表、图表和富文本组件的 `data_config` 协议与更新语义见 [lark-base-app-block-data-config.md](lark-base-app-block-data-config.md)。
