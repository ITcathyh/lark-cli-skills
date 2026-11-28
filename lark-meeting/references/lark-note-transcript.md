# note +transcript

用于 `note_display_type=unified` 的 Note。普通纪要逐字稿是独立 Docx 文档，用 [lark-doc](../../lark-doc/SKILL.md) 读取 `verbatim_doc_token`。

`note +transcript` 仅支持 `--as user`；来源为 bot 时按 [身份延续与切换](../SKILL.md#身份初始化与延续) 处理。

```bash
lark-cli note +transcript --note-id <note_id>
```

## 行为契约

- CLI 会先校验该 Note 是否为 `unified`；不是 unified 时不拉取 transcript。
- CLI 内部自动翻页并拼接完整内容；任一页失败时整体报错，不保存半截 transcript。
- 默认保存到 `./notes/{note_id}/unified_transcript.{md,txt}`；目标文件已存在时会失败，`--overwrite` 覆盖。

## 相关场景
- [基于 note_id 查询纪要、逐字稿、共享文档等](../scenes/query-note-and-artifacts.md)
