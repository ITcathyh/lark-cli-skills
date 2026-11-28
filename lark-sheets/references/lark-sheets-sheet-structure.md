# Lark Sheet Sheet Structure

## 使用场景

注意：

- 合并区域的内容只存在左上角单元格，其余单元格读出为空（`+sheet-info` 的 `merged_cells` 给出合并范围）
- 例如"在第 20 行后新增 116 行"：`--position 21 --count 116`（"第 20 行后"即 1-based 行号 21）

**平台行为**：
- **插入后引用偏移**：插入行/列后，原有数据的行号 / 列字母随之偏移；`+dim-delete` 不可逆
- **"在 D 列左侧新增一列"的正确写法**：`--position D --count 1`（新列插在 D 列之前）；要继承左侧列样式加 `--inherit-style before`。不要把 `--inherit-style after` 当成“插到 D 列右侧”，它不是插入方向参数。
- **插入列不扩展合并区域**：原有合并区域（如多行合并表头）不会自动扩展到新插入的列，需用 `+cells-merge` 重新设置

## Examples

### `+dim-insert`

```bash
# 在第 10 行前插 3 行，继承上方样式
lark-cli sheets +dim-insert --url "https://example.feishu.cn/sheets/shtXXX" \
  --sheet-id "$SID" --position 10 --count 3 --inherit-style before
```

### `+dim-delete` / `+dim-hide` / `+dim-unhide` / `+dim-move` / `+dim-freeze`

```bash
lark-cli sheets +dim-delete --url "..." --sheet-id "$SID" --range "5:7" --yes
lark-cli sheets +dim-hide --url "..." --sheet-id "$SID" --range "5:7"
lark-cli sheets +dim-unhide --url "..." --sheet-id "$SID" --range "5:7"
lark-cli sheets +dim-move --url "..." --sheet-id "$SID" --source-range "3:7" --target 12
lark-cli sheets +dim-freeze --url "..." --sheet-id "$SID" --rows 1 --cols 2
```

### `+rows-resize` / `+cols-resize`

> ⚠️ 这两条 shortcut 来自 `references/lark-sheets-range-operations.md` 的 `+rows-resize / +cols-resize` tool（分组在"工作表"是为了发现性）。详细参数和示例在 `references/lark-sheets-range-operations.md`。

### `+dim-group` / `+dim-ungroup`（大纲）

> 仅当用户明确说"行分组 / 列分组 / 大纲 / outline"时触发；按字段做数据分组用 `+pivot-create`。
