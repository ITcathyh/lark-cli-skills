# drive +permission-get-setting（查询权限设置）

## 命令

```bash
# 通过 URL 自动推断 type
lark-cli drive +permission-get-setting \
  --token 'https://example.feishu.cn/drive/folder/<folder_token>' \
  --as user --format json
```

## 输出

JSON 输出中的 `data.permission_public` 是目标当前的权限设置；服务端未返回该字段时，命令会报响应结构错误，而不会把其他字段伪装成权限设置。

```json
{
  "ok": true,
  "identity": "user",
  "data": {
    "permission_public": {}
  }
}
```

`--format pretty` 会展示完整的 `permission_public` 对象，包括服务端将来新增的字段。

### `permission_public` 字段含义

只按实际返回的字段判断；未返回的字段表示无法判断，不等于关闭。

| 字段 | 取值含义 |
|------|----------|
| `link_share_entity` | `tenant_readable` / `tenant_editable`：组织内获得链接者可读 / 可编辑；`partner_tenant_readable` / `partner_tenant_editable`：关联组织内获得链接者可读 / 可编辑；`anyone_readable` / `anyone_editable`：互联网上获得链接者可读 / 可编辑；`closed` 或空：未开启链接分享 |
| `external_access_entity`（缺失时看布尔 `external_access`） | `open` / `true`：允许分享到组织外；`allow_share_partner_tenant`：仅允许分享到关联组织；`closed` / `false`：不允许。允许对外分享不代表已存在外部协作者 |
| `invite_external` | 无管理权限的协作者能否分享到组织外 |
| `share_entity` | 谁能查看、添加、移除协作者：`anyone` 所有可阅读或可编辑者；`same_tenant` 组织内可阅读或可编辑者；`only_full_access` 仅可管理者 |
| `manage_collaborator_entity` | 同上，按协作者权限划分：`collaborator_can_view` / `collaborator_can_edit` / `collaborator_full_access` |
| `copy_entity` | 谁能复制内容：`anyone_can_view` / `anyone_can_edit` / `only_full_access` |
| `security_entity` | 谁能创建副本、打印、下载：`anyone_can_view` / `anyone_can_edit` / `only_full_access` |
| `comment_entity` | 谁能评论：`anyone_can_view` / `anyone_can_edit` |
| `lock_switch` | `true`：已限制权限，不再继承父级页面权限；`false`：可能继承父级权限 |

本命令只读目标自身设置，不递归读取文件夹子文档，也没有批量接口；多个目标需逐个调用。写入用 `drive permission.public patch`，其 `type` 不含 `folder` / `apps`，见 [permission-guide](lark-drive-permission-guide.md)。

## 行为说明

- **所需 scope**：`docs:permission.setting:read`。
