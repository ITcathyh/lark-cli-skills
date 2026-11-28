# 查询妙记及其产物

已有会议上下文或 `meeting_id` 时，可从会议链路（`vc +detail` / `vc +recording`）取得 `minute_token`。

## 定位妙记

- 妙记 URL 的路径最后一段是 `minute_token`；去掉 query 参数。
- 没有 token 时，用标题/关键词、所有者、参与者或时间范围执行搜索：

  ```bash
  lark-cli minutes +search --query <query> --start <start> --end <end> --as user
  ```

- `me` 只适用于用户身份；应用身份没有“当前用户”，必须传明确的 `ou_` open_id。应用身份的 token 或 scope 问题不能通过 `auth login` 修复。
- 所有者与参与者是两个独立过滤条件，“我参与的妙记”的并集语义见 [`lark-minutes-search`](../references/lark-minutes-search.md)。
- 根据 `has_more` 和 `page_token` 翻页；多页结果按 `token` 去重。

## 查询基础信息

标题、时长、封面、所有者或 URL 用基础信息命令：

```bash
lark-cli minutes minutes get --params '{"minute_token":"<minute_token>"}' --as <source_identity>
```

## 获取 AI 产物和逐字稿

使用 `minutes +detail`，按需传产物 flag：

```bash
lark-cli minutes +detail --minute-tokens <minute_token> --summary --todo --chapter --keyword --transcript --as <source_identity>
```

不传产物 flag 只返回基础信息和可能存在的顶层 `note_id`。产物 flags、返回字段和本地输出见 [`lark-minutes-detail`](../references/lark-minutes-detail.md)。

## 下载原始音视频

原始媒体文件或下载链接用 `minutes +download`，默认落到 `./minutes/<minute_token>/`。媒体类型、路径、链接有效期和权限见 [`lark-minutes-download`](../references/lark-minutes-download.md)。

## 获取关联的智能纪要

从 `minutes +detail` 顶层读取 `note_id`，直接执行 `note +detail`：

```bash
lark-cli note +detail --note-id <note_id> --as <source_identity>
```

- `minute_token` 不是 `note_id`。
- 顶层没有 `note_id` 表示该妙记没有关联 Note。
- 取得 `note_doc_token`、`verbatim_doc_token` 或 `shared_doc_tokens` 后，按 [智能纪要场景](query-note-and-artifacts.md) 继续。

## 无权限

没有查看权限时需要妙记所有者授权；`minutes +apply-permission` 会向所有者发出申请，见 [`lark-minutes-apply-permission`](../references/lark-minutes-apply-permission.md)。
