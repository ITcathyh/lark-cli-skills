---
name: lark-shared
version: 1.1.0
description: "lark-cli 配置、登录/退出、user 与 bot 身份、scope 授权与撤销、权限错误和 _notice 处理；也提供所有 lark-* skill 的公共执行规则。"
metadata:
  requires:
    bins: ["lark-cli"]
---

# lark-cli 共享规则

- 命令和参数从业务 skill 的 reference、当前 `--help` 或 `schema` 获取；文档与运行结果冲突时以当前 CLI 为准。
- `--help` 中 Related skills 提示的 `lark-cli skills read <path>` 读的是编进 CLI 的上游副本；本地已安装同名 skill 时读本地文件，两者说法冲突以本地为准。
- `--as user` 代表登录用户，`--as bot` 代表应用。资源可见性还取决于接口支持、scope 和资源权限；身份选择与认证见下表。
- 业务命令的默认 JSON 信封用 `ok` 判断成功，不使用顶层 `code == 0`；`auth status --json`、`schema` 等专用输出按自身结构解析。
- 文件输入/输出优先使用 cwd 内的相对路径，避免 `unsafe file path`；具体允许的根目录以命令 help 为准（如 `auth qrcode` 还允许 `/tmp`、`~/files`）。支持 stdin 的输入可用 `-`。
- 不输出 appSecret、accessToken 等密钥。

## 按任务读取

| 场景 | Reference |
|---|---|
| 选择/延续身份、查看登录态、登录/退出、缺少 scope、撤销授权 | [身份与权限](references/lark-shared-identity-and-permissions.md) |
| 写操作的授权范围、`high-risk-write`、exit 10 或 `confirmation_required` | [写操作授权与 CLI 确认门禁](references/lark-shared-high-risk-approval.md) |
| 解析 stdout/stderr、编写命令封装、判断 JSON 成败 | [JSON 输出契约](references/lark-shared-output-contract.md) |
| 首次应用配置或 CLI 提示 `config init --new` | [首次配置](references/lark-shared-config-init.md) |
| 输出授权/配置链接（`verification_url`、`verification_uri_complete`、`console_url`） | [授权链接展示](references/lark-shared-identity-and-permissions.md#授权链接展示) |
| 更新 CLI、处理 `_notice` | [更新与 notice](references/lark-shared-update-notice.md) |
| Wiki URL 需要解包到底层对象 | [Wiki token 路由](references/lark-wiki-token-routing.md) |
