# Lark Sheet Filter

## 使用场景

筛选器只隐藏不符合条件的行，不删除数据。

**平台行为**：
- **已存在筛选器时 create 会报错或覆盖原有配置**：`+filter-list` 可查是否已有，已有时用 update
- **筛选不支持正则表达式**：飞书表格筛选器不支持正则表达式，传入正则会当成普通文本处理。

## Examples

`filter_id` 等同于 `sheet_id`（每个工作表至多一个筛选器）。

### `+filter-create`

```bash
lark-cli sheets +filter-create --url "..." --sheet-id "$SID" \
  --range "A1:F1000" \
  --properties '{"rules":[{"column_index":"B","conditions":[{"type":"multiValue","compare_type":"equal","values":["北京","上海"]}]}]}'
```

`conditions[].type` 取 `text` / `number` / `multiValue` / `color`，`type` 决定可用的 `compare_type`；`color` 类型不传 `values`（按单元格颜色筛选）。

> ⚠️ `text` 用 `equals` / `notEquals`（**带 s**），`number` / `multiValue` 用 `equal` / `notEqual`（**不带 s**）——别混。完整 schema 跑 `+filter-create --print-schema --flag-name properties`。

### `+filter-list` / `+filter-delete`

```bash
lark-cli sheets +filter-list --url "..." --sheet-id "$SID"
lark-cli sheets +filter-delete --url "..." --sheet-id "$SID" --yes
```

### `+filter-update`

> ⚠️ update 是覆盖式：`--properties` 中传新 `rules` 会替换旧组。如只想加一条，要带上已有的全部条件再追加。必填 `--range`。
