---
name: lark-workflow-meeting-summary
version: 1.0.0
description: "汇总一段时间内的飞书会议纪要，生成会议周报或内容回顾。单场会议/妙记查询走 lark-meeting；只查日程走 lark-calendar。"
metadata:
  requires:
    bins: ["lark-cli"]
    skills: ["lark-meeting"]
---

# 会议纪要汇总

先读 [lark-shared](../lark-shared/SKILL.md) 与 [lark-meeting](../lark-meeting/SKILL.md)。沿用 `--as user`；按实际命令补 `vc`、`docs`、`drive`、`minutes` 的 scope。

```bash
# 1. 时间范围内已结束的会议；结果的 id 即 meeting_id
lark-cli vc +search --as user --start "<YYYY-MM-DD>" --end "<YYYY-MM-DD>" --page-size 30
# 2. 批量取 note_id 与 minute_token
lark-cli vc +detail --as user --meeting-ids "id1,id2,...,idN"
# 3. 每个 note_id 取 note_doc_token（纪要）与 verbatim_doc_token（逐字稿）
lark-cli note +detail --as user --note-id "<note_id>"
# 4. 需要文档链接时批量取元数据（单次最多 200 个 token）
lark-cli drive metas batch_query --as user --data '{"request_docs": [{"doc_type": "docx", "doc_token": "<doc_token>"}], "with_url": true}'
```

- `vc +search` 单次时间范围最长 1 个月，日期型 `--end` 包含当天，翻页与其他限制见 [`lark-vc-search`](../lark-meeting/references/lark-vc-search.md)；`vc +detail` 单次最多 50 个 meeting_id。
- 没有 `note_id` 或报 `no notes available` 只说明没有智能纪要；`vc +detail` 返回 `minute_token` 时内容在妙记里，按 [妙记场景](../lark-meeting/scenes/query-minutes-and-artifacts.md) 读取。`minutes +detail --transcript` 把逐字稿落盘，`--output-dir` 只接受相对路径；报 `No read permission`（`2091005`）是对这条妙记无读权限。逐字稿入口按 `note_display_type` 查 [智能纪要场景](../lark-meeting/scenes/query-note-and-artifacts.md)。
- 纪要正文用 [lark-doc](../lark-doc/SKILL.md) 读 `note_doc_token`；要把汇总写成飞书文档时也用 lark-doc 的 `+create` / `+update`。
