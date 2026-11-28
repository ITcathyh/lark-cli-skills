---
name: lark-doc
description: "飞书 Docx 正文与思维笔记：读取、创建、编辑，处理文内图片附件。Wiki 链接指向文档内容时适用；节点管理走 lark-wiki，独立评论、复制与文件管理走 lark-drive，原生 .md 走 lark-markdown。"
metadata:
  requires:
    bins: ["lark-cli"]
    skills: ["lark-shared"]
  cliHelp: "lark-cli docs --help;lark-cli mindnotes --help"
---

# docs

## 场景与 Shortcut 路由

**身份：文档操作推荐显式指定 `--as user`。**

**本地文件引用统一遵循文件访问权限：CWD 内优先使用 `@./相对路径`，其他目录使用 `@绝对路径`。XML 内的相对资源路径先查 CWD；仅文件不存在时再查源 XML 文件所在目录，同名文件以 CWD 为准。内联内容、stdin、在线文档没有源文件目录，不执行回退。**

URL 按资源路径与操作意图路由，不按域名；doubao.com 同样适用。`/page/` 是妙搭应用。Wiki 正文读取按 `+fetch` 参考识别底层内容；节点层级与空间成员操作走 `lark-wiki`。

### 文档内容

- **读取 / 摘要 / block 直达链接 — [`+fetch`](references/lark-doc-fetch.md)**
- **创建 — [`+create`](references/lark-doc-create.md)**：从 XML 或 Markdown 创建文档，也可只传标题建空文档。
- **编辑 — [`+update`](references/lark-doc-update.md)**：文本替换与 block 级插入、替换、删除、移动。

### 辅助能力

- **草稿初始化、解析与统计 — [`+script`](references/lark-doc-script.md)**：本地预检 XML 草稿或解析在线文档，统计字数、校验可选的数量约束并返回诊断；不支持 Markdown 输入。
- **历史版本 — [`+history-list` / `+history-revert` / `+history-revert-status`](references/lark-doc-history.md)**：查询、回滚文档历史版本或检查回滚任务状态。

### 资源、画板与思维笔记

- **插入本地素材 — [`+media-insert`](references/lark-doc-media-insert.md)**：在文末插入本地图片或文件。
- **预览素材 — [`+media-preview`](references/lark-doc-media-preview.md)**：预览文档或评论中的图片、附件或素材。
- **下载素材 — [`+media-download`](references/lark-doc-media-download.md)**：下载文档中的图片、附件、素材或画板缩略图。
- **Docx 封面 — [`+resource-download` / `+resource-update` / `+resource-delete`](references/lark-doc-resource-cover.md)**：下载、更新或删除 Docx 封面。
- **画板 — [`文档内画板`](references/lark-doc-whiteboard.md)**：在文档中新建画板用 XML `<whiteboard>`；已有画板按其 token 用 [`whiteboard +update`](../lark-whiteboard/references/lark-whiteboard-update.md) 写入，在文档里再插 `<whiteboard>` 会另建一块画板。
- **思维笔记 — `mindnotes`**：已有思维笔记走 [`思维笔记链路`](references/lark-doc-mindnote.md)；`mindnotes` 不能新建思维笔记文件：知识空间内可用 [`wiki +node-create --obj-type mindnote`](../lark-wiki/SKILL.md) 新建；文档内的思维导图用 Mermaid 画板，见 [`lark-doc-whiteboard`](references/lark-doc-whiteboard.md)。

### 认证与 Scope

首次执行 lark-cli 前读取 [lark-shared](../lark-shared/SKILL.md)，遵循其身份、输出和确认规则；认证、token 或 scope 错误按该 skill 处理。

## 不在本 Skill 范围

- **Drive 文件级操作**：找文档、导入导出、云空间文件上传 / 下载 / 权限管理 → [`lark-drive`](../lark-drive/SKILL.md)。复制文档、创建副本或另存为副本时，按其指引使用 `lark-cli drive +copy`；不要用 `docs +fetch` + `docs +create` 重建正文。
- **独立评论操作**：添加、分页查看、回复评论或增删 reaction → [`lark-drive`](../lark-drive/SKILL.md)；只需紧凑评论上下文时，直接使用默认 JSON 响应的 `docs +fetch`。
- **真实邮件收发**：查看、搜索、发送、回复或管理邮箱中的邮件 → [`lark-mail`](../lark-mail/SKILL.md)；云文档只产出可复制的邮件内容稿，不代表已发送。
