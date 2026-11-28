# 身份与权限

## 身份选择

| 身份 | 凭证与作用 |
|---|---|
| `--as user` | 用户登录凭证，代表登录用户；常用于本人的日历、云空间、邮箱等个人资源 |
| `--as bot` | 应用凭证，代表应用；可访问该接口允许且已向应用授权的资源，不限于应用自己创建的资源 |

显式 `--as` 优先；省略时 CLI 按配置和可用凭证选择，`lark-cli whoami` 可查看实际身份。跨命令流程显式延续来源身份，避免结果来自另一主体；需要切换时核对会话授权，不为消除错误自行改换主体。

接口是否支持身份、应用 scope、用户 OAuth scope、资源共享权限/数据范围是不同条件。Bot 无法代表用户发消息；空结果也不能直接证明用户没有资源。以命令 help/schema 与错误为准。

## 认证任务速查

| 用户意图 | 命令 / 处理 |
|---|---|
| 当前有效身份 | `lark-cli whoami` |
| 登录态及 token 验证 | `lark-cli auth status --json --verify`；查看 `identity`、`verified`、`identities.user.status`、`userName`、`openId`、`tokenStatus`、`scope` |
| 全部业务域授权 | `lark-cli auth login --domain all --no-wait --json` |
| 指定业务域 | `lark-cli auth login --domain docs --domain drive --no-wait --json` |
| 指定 scope | `lark-cli auth login --scope "<scope>" --no-wait --json` |
| 退出本机用户登录 | `lark-cli auth logout --json`；`loggedOut:true` 表示成功，不撤销服务端授权 |
| 撤销全部服务端授权 | 由用户在飞书授权管理页取消 |
| 撤销单个已授予 scope | CLI 不支持；到授权管理页处理。重新 login 请求更小 scope 或 `--exclude` 不等于撤销既有授权 |

发起登录时显式选择所需范围；多次登录属于增量授权。

## 权限不足

- **Bot 缺 scope**：使用错误中的 `console_url` 引导开通应用权限，并检查应用发布/安装与数据范围；`auth login` 授予的是 user 权限，不能修复 bot 权限。
- **User 缺 scope**：应用后台开通权限与用户 OAuth 授权都要满足。按 `missing_scopes` 和 `hint` 补本次所需权限；候选 scope 不等于全部必需，按错误的组合语义选择。
- **资源无访问权**：补 OAuth scope 不等于获得该资源权限；转到业务 skill 的共享/申请权限流程。

## 授权链接展示

输出 `verification_url`、`verification_uri_complete` 或 `console_url` 时原样提供链接，不要编码/解码或重拼 query。需要二维码时可用 `lark-cli auth qrcode <url>` 生成：`--output <路径.png>` 输出 PNG（路径限 cwd、`/tmp`、`~/files`），`--ascii` 输出到 stdout。

## Agent 登录 split-flow

不带 `--no-wait` 的 `auth login` 会阻塞轮询直到用户在浏览器完成授权。harness 能把中间输出实时透传给用户时，可直接运行并展示其中的授权链接；harness 只投递最终轮消息时，阻塞会让授权链接卡在轮询之后，改用分轮流程：

1. 用所需 `--scope` / `--domain` / `--recommend` 及必要的 `--exclude`，附加 `--no-wait --json` 发起登录，保存本次返回的 `device_code`。
2. 按上节提供授权链接（或二维码）后结束本轮。
3. 用户确认完成后，由 agent 执行 `lark-cli auth login --device-code <device_code>` 完成登录。
4. 链接或 code 过期时，用原请求的范围和排除项重新发起；不跨认证流程复用旧 code。
