---
name: lark-openapi-explorer
version: 1.0.0
description: "查找并调用飞书/Lark 原生 OpenAPI；用于现有 lark-* skill、shortcut 和已注册 API 均未覆盖的能力。已有业务命令直接交回对应 skill；将流程封装为 skill 用 lark-skill-maker。"
metadata:
  requires:
    bins: ["lark-cli"]
---

# OpenAPI Explorer

认证、身份、授权与输出契约先读 [`lark-shared`](../lark-shared/SKILL.md)。

## 先确认命令覆盖

用 `lark-cli <domain> --help` 查看 shortcut 和资源；再用 `lark-cli <domain> <resource> --help` 查看 method。已有命令时回到对应业务 skill，并用 `lark-cli schema <domain>.<resource>.<method>` 查参数。

例如拉人进群已有 `im chat.members create`，不能因入口没有同名 shortcut 就转裸 HTTP。

## 查官方规范

按当前 CLI 配置的品牌（`lark-cli config show` 的 `brand`）选择入口。

| 品牌 | 顶层索引 |
|---|---|
| 飞书 | `https://open.feishu.cn/llms.txt` |
| Lark | `https://open.larksuite.com/llms.txt` |

用当前可用的网页读取工具或 HTTP 客户端获取索引，沿索引中的实际链接读取模块文档和目标 API 全文。模块通常为 `llms-<module>.txt`，具体 API 为 Markdown；不按命名猜路径。

记录方法、路径、必填参数、请求体、响应、所需 scope、支持的 user/bot 身份及限制。

## 调用未封装 API

以 `lark-cli api --help` 为当前参数来源。裸调用的路径参数直接填入 path，`--params` 仅承载查询参数；这与已注册命令把路径参数放入 `--params` 的用法不同。

```bash
lark-cli api <METHOD> /open-apis/<已核实路径> \
  --params '<查询参数 JSON>' --data @body.json --as <user|bot> --dry-run
```

无请求体或查询参数时省略对应 flag。`api` 没有 `--yes` 确认门禁，写操作授权按 [共享确认规则](../lark-shared/references/lark-shared-high-risk-approval.md) 核对。

用户要求复用时转 [`lark-skill-maker`](../lark-skill-maker/SKILL.md)。
