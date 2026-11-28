---
name: lark-skill-maker
version: 1.0.0
description: "将飞书/Lark API 操作封装为可复用的 lark-cli skill，包括单步命令和多步编排。仅执行已有业务操作时用对应 lark-* skill；发现未封装 API 用 lark-openapi-explorer。"
metadata:
  requires:
    bins: ["lark-cli"]
---

# Skill Maker

产物是教 agent 使用现有 CLI 的 `SKILL.md`，不注册新的 CLI 业务域或认证配置。

## 确定命令合同

1. 用 `lark-cli <domain> --help` 及资源级 help 定位命令，优先使用匹配任务的 shortcut，其次已注册 API。
2. shortcut 参数看自身 `--help`；已注册 API 用 `lark-cli schema <domain>.<resource>.<method>`。当前 schema 的 `inputSchema.properties.params` / `data` 对应 `--params` / `--data`，`_meta` 包含 scopes、access_tokens 与 risk。
3. 两者均未覆盖时，读 [`lark-openapi-explorer`](../lark-openapi-explorer/SKILL.md) 获取官方规范，再使用 `lark-cli api`。

## 写入位置与内容

写入当前目标 skill 仓库的 `lark-<name>/SKILL.md`，遵循该仓库现有目录结构。description 写能力、不同触发分支及必要反例；正文写已核实的命令、平台特有参数、响应路径、多步间哪个输出字段进入下一步、所需 scope、user/bot 支持及平台限制。

```markdown
---
name: lark-<name>
version: 1.0.0
description: "<能力与触发边界>"
metadata:
  requires:
    bins: ["lark-cli"]
---

# <标题>

认证、身份、授权与输出契约先读 [lark-shared](../lark-shared/SKILL.md)。
```

授权恢复引用 `lark-shared`；自定义 skill 名不意味着存在同名 `auth login --domain`。所需 scope 从实际命令 schema 或官方文档取得，不新建 scope 映射或登录配置层。发布前核对文中命令与已安装 CLI；多步写操作不假设事务或自动回滚能力。
