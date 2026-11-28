# okr +progress-delete

根据 ID 删除一条 OKR 进展记录。此操作为高风险操作，删除后不可恢复。

## 推荐命令

```bash
# 删除指定 ID 的进展记录
lark-cli okr +progress-delete --progress-id 1234567890123456789
```

`--progress-id` 取自 `+progress-list`；命令为 `high-risk-write`，需 `--yes`。

## 输出

返回 JSON：

```json
{
  "deleted": true,
  "progress_id": "1234567890123456789"
}
```

## 参考

- [lark-okr](../SKILL.md) -- 所有 OKR 命令(shortcut 和 API 接口)
