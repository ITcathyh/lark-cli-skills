# okr +progress-update

更新指定 ID 的 OKR 进展记录内容。

## 推荐命令

```bash
# 更新进展记录内容（默认 simple 风格，半纯文本格式）
lark-cli okr +progress-update \
  --progress-id 1234567890123456789 \
  --content '{"text":"更新后的进展内容","mention":["ou_123"]}'

# 更新进展记录内容并同时更新进度（richtext 风格，完整 ContentBlock 格式）
lark-cli okr +progress-update \
  --progress-id 1234567890123456789 \
  --content '{"blocks":[{"block_element_type":"paragraph","paragraph":{"elements":[{"paragraph_element_type":"textRun","text_run":{"text":"进度已更新至 90%"}}]}}]}' \
  --style richtext \
  --progress-percent 90 \
  --progress-status normal
```

`--progress-percent` 取值通常在 0-100，但允许超过此范围（-99999999999 - 99999999999），以表示超额完成或负增长等情况。挂载的目标或关键结果的量化指标不使用百分比单位时，以这个字段更新当前值。系统内最多保留两位小数。

`--progress-id` 取自 `+progress-list`，当前内容用 `+progress-get` 查看。simple 风格的 mention 统一连接在文本末尾；插入图片、飞书文档或复杂格式必须用 richtext 风格，见 [ContentBlock 格式](lark-okr-contentblock.md)。

## 输出

返回 JSON：

```json
{
  "progress": {
    "progress_id": "1234567890123456789",
    "modify_time": "2025-01-15 14:30:00",
    "content": "{...}",
    "progress_rate": {
      "percent": 90.0,
      "status": "normal"
    }
  }
}
```

其中：

- `content` 字段是 JSON 字符串，为 OKR ContentBlock
  富文本格式。请参考 [lark-okr-contentblock.md](lark-okr-contentblock.md) 了解详细信息。
- `progress_rate.status` 返回可读字符串：`normal`（正常）、`overdue`（逾期）、`done`（已完成）。

## 参考

- [lark-okr](../SKILL.md) -- 所有 OKR 命令(shortcut 和 API 接口)
- [ContentBlock 格式](lark-okr-contentblock.md) -- 进展内容使用的富文本格式
