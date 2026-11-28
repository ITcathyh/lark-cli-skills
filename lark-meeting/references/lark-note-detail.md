# note +detail

通过 `note_id` 查询会议纪要详情，获取下挂文档 Token（AI 智能纪要、逐字稿、会中共享文档）。

## 命令

```bash
lark-cli note +detail --note-id <note_id>
```

应用身份能否读到数据取决于应用对纪要主文档的查看权限。`--as bot` 返回 `note_display_type=unified` 时，逐字稿只能用仅支持用户身份的 `note +transcript` 读取，切换身份见 [身份延续与切换](../SKILL.md#身份初始化与延续)。

## 相关场景
- [基于 note_id 查询纪要、逐字稿、共享文档等](../scenes/query-note-and-artifacts.md)
