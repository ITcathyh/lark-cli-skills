# apps +access-scope-get

查看妙搭应用运行时可见范围。运行时命令事实以 `lark-cli apps +access-scope-get --help` 为准。

## 何时用

用于确认应用运行时对谁可见。它不表示谁能开发或管理应用；协作者、仓库权限不从这里判断。

## 命令骨架

- 服务端返回枚举是 `All` / `Tenant` / `Range`。
- `Range` 下用户、部门、群分别在 `users` / `departments` / `chats` 数组中；CLI 不合并回 `targets`。

## 输出契约

- 成功读取 `data.scope`：`All`、`Tenant`、`Range`。
- `scope=All` 时关注 `data.require_login`；`scope=Range` 时读取 `users` / `departments` / `chats` / `apply_config`（`apply_config.approvers` 仅含一个 user open_id）。

## 与 set 的对应

`All` = `--scope public`，`Tenant` = `tenant`，`Range` = `specific`；修改见 [`+access-scope-set`](lark-apps-access-scope-set.md)。
