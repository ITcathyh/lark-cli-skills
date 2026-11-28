# Lark Sheet Range Operations

## 使用场景

注意：

- **`--range` 两种语法别混**：`+cells-clear` / `+cells-{merge|unmerge}` / `+range-*` 用单元格 A1 矩形（如 `A2:A10`）；`+rows-resize` / `+cols-resize` 用纯行 / 列区间（行 `2:10`、列 `A:C`），不要给 resize 传 `A2:A10`
- `--copy-to-range`（`+cells-set` 的参数）复制的是值/公式/样式，不含行高列宽。需要统一尺寸时另行调用 `+rows-resize / +cols-resize`

**排序必须覆盖完整记录宽度**：`+range-sort --range` 是整行记录原子移动的边界，必须从记录第一列覆盖到最后一列；“按 B 列排序”只表示 `--sort-keys` 选 B，不是把 range 写成 `B:B`。范围含表头时加 `--has-header`。

**合并单元格**（`+cells-{merge|unmerge}`）：

- 合并时只保留左上角单元格的内容，其余单元格的数据被清除；已有合并区用 `+sheet-info --include merges` 读。
- 对已合并区域重复 merge 会报错或产生不可预期结果；改合并范围要先 `unmerge` 再 `merge`。
- 合并区域的样式写在左上角单元格，其余位置在 `cells` 里用 `{}` 占位。
- `+cells-unmerge` 传一个大范围（整列 `A:A`、整行 `3:3`、矩形 `A1:D100`）会一次取消其中所有合并区域。
- `+range-copy` / `+range-fill` 不复制合并状态。

**多区域合并**：对**多个**不同区域执行 `+cells-merge` 时，可写成一份 `+styles-put --styles` 的 `cell_merges` 一次提交（合并与样式 / 行高列宽 / 冻结同属一份声明式规格，见 `references/lark-sheets-styles-put.md`）；只有当合并夹在**跨类型、有顺序依赖**的操作链里（如插列 → 合并 → 写表头）才用 `+batch-update`（fail-fast，失败处置与入参格式见 `references/lark-sheets-batch-update.md`）。行高列宽同理**不需要** `+batch-update`：多行 / 多列不同尺寸直接用 `+rows-resize --heights` / `+cols-resize --widths` 的 map 形态，一次调用完成。

**⚠️ sort 按存储类型比较**

排序按单元格的**存储类型**比较：纯数字按数值排序；文本字符串按**字典序**（`"1000"` 排在 `"999"` 之前，与数值相反）；日期按时间戳排序。

以下形态**看起来像数字但实际是字符串**，直接 sort 会得到错误结果：

| 示例 | 说明 |
|------|------|
| `843688.69+20042.35=863731.04` | 表达式文本（无前导 `=` 不是公式，整串按字典序比较） |
| `¥1,234.56` / `$1,234` | 带货币符号 |
| `1.2万` / `3.5亿` / `100kg` | 带中文 / 英文单位 |
| 前后含空格或不可见字符的数字串 | 被当文本 |
| 同列混文本和数字 | 排序后分块 |

这类列要先新增辅助列用公式提取数值（如 `=VALUE(SUBSTITUTE(SUBSTITUTE(A2,"¥",""),",",""))`），再用 `+range-sort` 按辅助列排序。

## Examples

### `+cells-clear`

> ⚠️ **`--scope all` 清整表是不可逆的大范围破坏**：会一并抹掉该区域的合并单元格、原公式，以及图表 / 透视表引用的数据源列（这类列常在主数据区右侧，视觉上"看着没用"却被图例 / 系列引用）。只改样式时用样式命令原地覆盖，不需要清空重写。

> **删不掉嵌入对象**：`+cells-clear`（任何 `--scope`，含 `all`）只清单元格的值 / 格式，**删不掉**压在范围内的透视表 / 图表等嵌入对象——后端会报 `can not find embedded block`。删透视表用 `+pivot-delete`、删图表用 `+chart-delete`（先用 `+pivot-list` / `+chart-list` 拿对象 id）。

> 需要一次清除**多个不连续 range**（如把内容搬走后批量去掉散落各处的边框/底色）时，改用 `references/lark-sheets-batch-update.md` 的 `+cells-batch-clear`，避免对 `+cells-clear` 逐个 range 调用。

```bash
lark-cli sheets +cells-clear --url "..." --sheet-id "$SID" --range "A2:Z1000" --scope all --yes
```

### `+cells-merge` / `+cells-unmerge`

```bash
lark-cli sheets +cells-merge   --url "..." --sheet-id "$SID" --range "A1:C1"
# 取消合并：传大 range 一次性取消其中所有合并区域
lark-cli sheets +cells-unmerge --url "..." --sheet-id "$SID" --range "A1:C100"
```

### `+range-move` / `+range-copy`

> `+range-move` 会**清空源区域**（move = copy + clear_source）；`+range-copy` 不动源。

```bash
lark-cli sheets +range-move --url "..." --sheet-id "$SID" --source-range "A1:C10" --target-range "E1"
lark-cli sheets +range-copy --url "..." --sheet-id "$SID" --source-range "A1:C10" --target-range "E1" --paste-type formats
```

### `+rows-resize` / `+cols-resize`

```bash
lark-cli sheets +rows-resize --url "..." --sheet-id "$SID" --range "2:10" --height 30
# 差异化尺寸：多列不同宽，一次调用（值可混用 "standard" 重置某列）
lark-cli sheets +cols-resize --url "..." --sheet-id "$SID" \
  --widths '{"A": 100, "B": 358, "C:E": 120, "G": "standard"}'
```

**⚠️ 单位是像素，不是 Excel 字符单位 / 磅**：列宽常见 60~400px；如果你按 Excel 字符单位（openpyxl / xlsxwriter 的 `width`）心算，先换算 `px ≈ 字符数 × 8 + 16`——写 `{"A": 10}` 得到的是 10px 的不可用窄列（CLI 会拒绝 < 20px 的列宽并提示换算）。行高是像素不是磅（points），默认行高约 24px。

**列宽没有 auto-fit**（行高有 `auto`）：列宽要估算像素后用 `--width` / `--widths` 显式设置。单元格是否被行高列宽截断可用 `+cells-get --include truncation` 估算；长文本可设 `cell_styles.word_wrap`（`overflow` / `auto-wrap` / `word-clip`）。

> 同时出现在 `references/lark-sheets-sheet-structure.md` —— 行高 / 列宽调整也算行列结构层动作。

### `+range-fill`

```bash
# 用 A1:A2 的序列规律向下填充到 A3:A100（target 区域不能与 source 重叠，否则后端报 source overlaps destination）
lark-cli sheets +range-fill --url "..." --sheet-id "$SID" --source-range "A1:A2" --target-range "A3:A100" --series-type auto
```

### `+range-sort`

```bash
# 按 C 列降序排 A1:E100（首行为表头不参与）
lark-cli sheets +range-sort --url "..." --sheet-id "$SID" --range "A1:E100" --has-header --sort-keys '[{"column":"C","ascending":false}]'
```
