# Lark Sheet Search & Replace

## 平台行为

- `+cells-replace` 不可逆（可用 `+history-revert` 回滚整表版本）；`+cells-search` 用同一范围、关键词和匹配选项可先得到命中数。
- 新值包含旧值时（如 `v1`→`v1.1`），替换后子串搜索仍会命中旧关键词，重复执行会得到 `v1.1.1`；核对用整格精确匹配或回读单元格。

## 使用场景

`--regex` 模式下 `--replacement` 可用 `$1`、`$2` 引用 `--find` 的捕获组。`+cells-search` 的 `--max-matches`：防爆，默认 5000（隐藏 flag：不在 `--help` 列出，但可正常传入）。

## Examples

### `+cells-search`

```bash
# 普通查找
lark-cli sheets +cells-search --url "https://example.feishu.cn/sheets/shtXXX" \
  --sheet-name "Sheet1" --find "张三"
```

输出契约（envelope.data）：

- `matches` — 命中 cell 列表，每条含 `address`（A1）+ `value` + `sheet_id`
- `total_matches` — 匹配总数
- `has_more` / `next_offset` — 分页游标（命中数超过单页上限时用于继续读取）

### `+cells-replace`

```bash
# 正则捕获组：把 "2026-03" 重排成 "03/2026"（$1/$2 引用 --find 的捕获组）
lark-cli sheets +cells-replace --url "https://example.feishu.cn/sheets/shtXXX" \
  --sheet-name "Sheet1" --regex --find "(\\d{4})-(\\d{2})" --replacement "$2/$1" --dry-run
```
