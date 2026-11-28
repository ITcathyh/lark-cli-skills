# apps +access-scope-set

设置妙搭应用运行时可见范围。运行时命令事实以 `lark-cli apps +access-scope-set --help` 为准。

## 何时用

用于修改应用运行时可见范围。不要把它当作开发协作者管理；用户说“谁可以访问/打开/使用应用”才走这里。

## 命令骨架

- `specific` 必填 `--targets`，JSON 数组元素形如 `{"type":"user|department|chat","id":"..."}`。
- `public` 必须显式传 `--require-login=true|false`。
- `tenant` 不允许额外 target/apply/login flag。

## 输出契约

- 成功时 `data` 可能为空。
- 互斥参数错误会在本地 validation 阶段失败，不会发请求。

## 注意

- 服务端可能返回"应用未发布/需先发布才能设置可见范围"：需先完成一次发布（`+release-create`），该 hint 不是自动发布的指令。
- `--targets` 的 ID：用户 `ou_` 用 `lark-cli contact +search-user --query <名字>` 解析，群 `oc_` 用 `lark-cli im +chat-search --query <群名>`，部门 `od-` 走 contact/通讯录。
