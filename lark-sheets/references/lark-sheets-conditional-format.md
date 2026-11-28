# Lark Sheet Conditional Format

## 使用场景

读写条件格式对象，并读取条件格式**计算后的单元格样式结果**。条件格式规则随源数据变化重新计算；`+cells-set` / `+cells-set-style` 写的静态颜色不会跟着变。本 reference 覆盖这些 shortcut：

| 操作需求 | 使用工具 | 说明 |
|---------|---------|------|
| 查看已有条件格式规则 | `+cond-format-list` | 获取规则类型、范围和样式配置；用于确认规则对象已存在 |
| 创建/更新/删除条件格式规则 | `+cond-format-create` / `+cond-format-update` / `+cond-format-delete` | 对条件格式规则执行写入操作 |
| 验证条件格式计算结果 | `+cond-format-result-get` | 读取命中后的 `cell_styles`，确认条件格式是否真的作用到哨兵单元格 |
| 常规读数时临时带上条件格式 | `+cells-get --include conditional_format` | 与 `+cond-format-result-get` 等价地合并条件格式样式，但仍归属普通单元格读取入口 |

**平台行为**：
- **`style.back_color` / `style.fore_color`**：`back_color` 是单元格背景色，`fore_color` 是字体色。
- **日期 / 空值比较**：空单元格在比较中按 0 处理，`=E1<=TODAY()` 会让空白格也命中；排除空值写 `=AND(E1<>"", E1<=TODAY())`。
- **公式条件的引用方式**：自定义公式按应用范围左上角的相对位置逐格平移，`=E1<=TODAY()` 逐格比较，`=$E$1<=TODAY()` 只比较一个格。
- **`duplicateValues` 只按单列判重**：多字段组合判重要先建辅助键列（把参与判重的列拼成一个键），再用引用该键列的 `expression`（如 `COUNTIF` 键列 >1）把规则应用到数据区整行。

## Examples

### `+cond-format-create`

```bash
# 重复值高亮
lark-cli sheets +cond-format-create --url "..." --sheet-id "$SID" \
  --rule-type duplicateValues --ranges '["A1:A100"]' \
  --properties '{"style":{"back_color":"#FFD7D7"}}'
```

### `+cond-format-list` / `+cond-format-result-get` / `+cond-format-delete`

```bash
lark-cli sheets +cond-format-list --url "..." --sheet-id "$SID"
lark-cli sheets +cond-format-result-get --url "..." --sheet-id "$SID" --range "B2:B10"
lark-cli sheets +cond-format-delete --url "..." --sheet-id "$SID" --rule-id "$RULE_ID" --yes
```

### `+cond-format-result-get`

用于读取条件格式**计算后的样式结果**，不是读取规则对象。

CLI 会对白名单字段做输出裁剪：顶层只保留警告、分页和返回单元格计数；每个 range 只保留请求/实际范围、真实行列坐标、截断标记和二维 `cells`；每个 cell 只保留 `cell_styles`，不返回 `value` / `formula` / `note` / `data_validation` / `border_styles` 等其它单元格数据。`cell_styles` 是底层开启条件格式计算后得到的最终合并样式，不包含 `rule_id` 或独立的命中标记。

### `+cond-format-update`

整组覆盖式：先 `+cond-format-list --rule-id <id>` 拿当前完整配置，改后整组传回。

### `+cond-format-delete`

> 一次只删一个 `--rule-id`。要删**多个**条件格式时，先 `+cond-format-list` 拿到各 `rule-id`，再逐条调用。
