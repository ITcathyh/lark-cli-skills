# Lark Sheet Chart

## 使用场景

读写图表对象。基础创建和常用更新优先用语义 shortcut，只在高级配置时使用原始 snapshot：

| 操作需求 | 使用工具 | 说明 |
|---------|---------|------|
| 查看已有图表 | `+chart-list` | 获取图表的类型、数据源和样式配置 |
| 按类型和范围创建基础图 | `+chart-create-basic` | 支持 column/bar/line/area/pie/scatter/combo/radar/bubble/waterfall/pareto、行/列方向与整图配色；无需构造 snapshot |
| 更新标题、轴、图例、标签、堆叠、平滑或整图配色 | `+chart-config-update` | CLI 读取当前快照并只回写配置 patch |
| 修正已有图表的数据范围或方向 | `+chart-data-update` | CLI 读取当前快照并只回写 data patch，保留其它配置 |
| 批量创建多个独立图表 | `+batch-chart-create` | 保留成功图表，并逐项返回失败原因；只重试失败项 |
| 批量更新多个独立图表 | `+batch-chart-update` | 逐图读取当前快照并生成 partial properties |
| 高级创建/更新、删除图表 | `+chart-{create\|update\|delete}` | 按系列/数据点精细设置等高级需求才使用原始 properties；更新只提交必要的局部 properties |

原始 `properties` 只用于语义 shortcut 无法表达的单系列、单数据点或高级引擎字段；数据不连续或跨子表本身不需要原始 snapshot（`--data-range` 支持逗号分隔多范围与跨子表）。

## 返回与批量语义

- `+chart-create-basic` 单独调用成功后返回完整 `snapshot`。
- `+batch-chart-create` 的每个 operation 直接填写 `+chart-create-basic` 的 flags（snake_case），CLI 内部固定按 `+chart-create-basic` 执行，不套 `shortcut` / `input`。图表之间允许部分成功：结果看 `succeeded`、`failed` 和逐项 `results[index]`，命令退出成功或顶层 `ok=true` 不代表每张图都成功；逐项结果不含完整 snapshot，需要时按 sheet 调 `+chart-list`。重发原始整批 payload 会重复创建已成功的图表，只重发失败项。
- `--dry-run` 输出中的 `tool_name` / `operation` / `basic_chart` / `properties` 是 CLI 翻译后的内部请求，只用于检查，不能复制回 operations 或当作 MCP body 提交。
- 已创建的图表改数据源 / 方向 / 系列用 `+chart-data-update`，改标题 / 轴 / 图例 / 标签 / 堆叠 / 平滑 / 配色用 `+chart-config-update`，原图的 id、落点与其它配置保留。

## 数据映射

- 每张图只支持一个类别 / X 轴维度（`dim1`），不支持多级横轴；每张图**最多 50 个数值系列**。按列组织时系列数通常是所选数值列数，按行组织时是所选数值行数。用 `--dim1-index` / `--dim2-indexes`（1-based，相对 `--data-range`）显式选择。
- `--data-range` 默认包含真实表头；表头上方的合并大标题不属于表头。数据与表头分离时，`--data-range` 只传纯数据，`--header-range` 传对应的一行（column 方向）或一列（row 方向）表头。
- **横向类别行**：日期 / 月份等类别横排在一行、数值在另一行时，把"类别行 + 数值行"一起放进 `--data-range` 并传 `--data-direction row`，例如 `--data-range "'Sheet1'!A1:M1,'Sheet1'!A3:M3" --data-direction row`。类别行属于数据映射，不要传给 `--header-range`；row 方向却传入多列表头，通常说明把类别行误当成了分离表头。
- 图表只渲染数值 / 日期型单元格；源数据是文本时该系列渲染为空。坐标轴沿用源单元格格式，日期显示成序列号、大数值显示成科学计数时改源单元格的 `cell_styles.number_format`；`axes[].label` 不接受 `format` / `number_format`。
- 饼图和排列图只允许一个数值系列，组合图至少两个；当前不支持原生簇状堆积柱形图（可把簇状维度拆到横轴类别，用堆积柱形实现类似效果）。面积图原生支持（`snapshot.plotArea.plot.type="area"`）；`column` 是纵向柱形、`bar` 是横向条形；堆积 / 百分比堆积用 `--stack normal|percent`。
- 组合图的 `--series-types` / `--series-y-axes` 与 `--dim2-indexes` 逐项对齐，数量都等于最终数值系列数。
- **pivot 产物作数据源**：透视表默认开启 `show_row_grand_total` / `show_col_grand_total`，产物末行 / 末列通常是"总计"（嵌套 pivot 中间还有小计）；数据源框进总计行时柱形图会多一根总和柱、饼图会多一个"总计"扇区。实际数据范围用 `+pivot-list` 的 `info.content_range` 或 `+csv-get` 读出。

## 标签、辅助线与配色

- 高级配置中 `plotArea.plot.labels` 对象的存在性即开关：创建时关闭标签应省略该字段，更新时删除已有全局标签传 `labels: null`，全部字段置 `false` 不等于关闭。`--data-labels` 是全局参数；多个系列需要不同标签时，读取完整 `plotArea.plot.series`，只给需要的系列设置 `labels`，再用 `+chart-update --properties` 整段回写该数组。
- `--data-label-position` 只调整已有标签的位置，不会单独开启标签。
- **辅助线只显示一个标签**：辅助值列（重复目标值）用 `line`，另加一列稀疏标点（只在目标行写值、其余单元格真正留空）用 `scatter`，并传 `--aggregate-categories=false`。开着"汇总相同类别"或用 0 代替空白时，空标点会被物化为每个类别的数据点，标签重复出现。
- `--colors` 会循环复用，逐系列配色时颜色数要与系列数一致；`--colors` 与 `--color-palette` 互斥。
- 固定 Y 轴范围时 `--y-axis-min` / `--y-axis-max` 同时传；堆积图的峰值来自同一类别内系列累加，瀑布图的范围取决于逐项累计的中间值、小计和总计。

## 图表位置

`+chart-create-basic` 用 `--anchor-cell`，省略时默认放在数据范围右侧。原始 `position` 越出子表网格会被拒（`position is out of sheet range`）：

1. 子表行列总数取 `+workbook-info` 的 `row_count` / `column_count`（`+sheet-info` 不含行列总数）。
2. 默认单元格约 **105 px 宽 × 27 px 高**，`needCols = ceil(width/105)`，`needRows = ceil(height/27)`。
3. 需满足 `position.row + needRows ≤ rowCount` 且 `col_idx + needCols ≤ columnCount`；`position.row` 为 **0-based**（首行 = `row:0`，与 A1 区间 / `+dim-insert --position` 的 1-based 行号不同），col 按 A=0、B=1、…、AA=26 换算。
4. 空间不够时放到数据下方空区，或先 `+dim-insert`（`references/lark-sheets-sheet-structure.md`）扩行 / 列。

图表浮在单元格之上，落在数据矩形内会遮挡数据。

**示例**：21 列 sheet 放 600×400 图 → `needCols=6, needRows=15`
- ❌ `{row: 0, col: "W"}` — col=22 越界
- ✅ `{row: 42, col: "A"}` — 放数据下方
- ✅ 先 `+dim-insert --position V --count 6`（在 V 列前插 6 列，即 U 列之后），再放图到 `{row: 0, col: "V"}`

## 辅助脚本（仓库版 skill 的 `scripts/`）

- `scripts/lark_chart_size_advisor.py <表格 URL 或 token> --worksheet-id <id> --chart-type ... --data-range ...`：按图表类型、数据量、标签与图例估算尺寸，返回 `data.create_flags.width` / `height`（可原样传给创建命令）、`data.minimum_size`，以及 `data.size_alone_is_insufficient` / `data.layout_advice`（仅放大解决不了时的结构建议）。参数（`--aggregate-categories`、`--series-types`、`--data-labels` 等）与创建命令一致时估算才对应；不传 `--data-labels` 按 `none` 估算。

```bash
python3 scripts/lark_chart_size_advisor.py "<表格 URL 或 spreadsheet token>" \
  --worksheet-id "<reference_id>" \
  --chart-type column --data-range "'Sheet1'!A1:C10" \
  --dim1-index 1 --dim2-indexes 2,3 \
  --data-labels value --legend-position bottom --title "销售额对比"
```

- `scripts/lark_chart_quality_check.py <表格 URL 或 token> --worksheet-id <id>`：检查子表内图表的几何重叠、遮挡单元格内容、越界、最小尺寸、过宽、数值源格式、全零 / 空系列、常量系列重复标签和未绑定的组合图副轴。动态数值源只采样每系列前 50 点、每张图最多读取 2000 个源单元格，`numeric_source_samples` 给出实际采样范围；`data.passed=true` 只覆盖已采样部分。退出码 `0` 无问题、`2` 发现问题（附修复建议）、`1` 检查本身失败。

## Examples

### `+chart-create-basic`

默认使用第 1 个维度作为类别/X 轴，其余维度作为数值系列；普通图表可用 1-based 的 `--dim1-index` 和逗号分隔的 `--dim2-indexes` 精确选择。组合图默认首个数值系列为左轴柱、其余为右轴折线；需要其它组合时，用 `--series-types` 和 `--series-y-axes` 按 `--dim2-indexes` 的顺序逐项指定系列类型与左右轴；系列类型可选 `column`、`line`、`area`、`scatter`，两组参数的数量都必须与最终数值系列数一致。横轴数字默认按等间距文本类别处理；只有数字之间的真实间距需要影响图形位置时，才传 `--x-axis-numbers-as values` 使用连续数轴。气泡图改用 `--key-index`、`--x-index`、`--y-index` 和可选的 `--group-index` / `--size-index`，其中 x/y 必须同时提供，key 默认 1；角色索引不能与 dim1/dim2 索引混用。旧气泡图的 dim1/dim2 位置调用仍兼容。类别维度与数值维度不连续时，范围参数可传逗号分隔的多范围，也支持来自多个子表；沿数据点轴对齐的跨子表范围会保留独立引用，同一子表内错行、错列或重叠时合并为最小包围矩形，跨子表范围无法对齐时会报错。参数名使用 `--anchor-cell` 和 `--data-labels`。兼容调用中，`--type` / `--range` 会分别按 `--chart-type` / `--data-range` 处理，`--x-axis` / `--y-axis` 会按轴标题处理；新调用仍优先使用规范参数名。

**连续数值 X 轴的可读性**：`--x-axis-numbers-as values` 会保留数字的真实间距，但未指定范围时可能自动包含 0。如果数据集中在远离 0 的窄区间，数据点会挤在图表一侧；此时应保留 `values`，创建时用 `--x-axis-min` / `--x-axis-max` 收紧范围，已有图表用 `+chart-config-update` 修正，不要改成 `text` 掩盖问题。两个边界可单独设置；同时设置时 min 必须小于 max。

```bash
# 柱形图：默认放在数据范围右侧
lark-cli sheets +chart-create-basic --url "..." --sheet-name "Sheet1" \
  --chart-type column --data-range "'Sheet1'!A1:C10" \
  --title "销售额对比" --x-axis-title "品类" --y-axis-title "销售额" \
  --legend-position bottom --data-labels value

# 双轴组合图：月度目标、实际完成为左轴柱，完成率为右轴折线
lark-cli sheets +chart-create-basic --url "..." --sheet-name "Sheet1" \
  --chart-type combo --data-range "'Sheet1'!A1:D13" \
  --dim1-index 1 --dim2-indexes 2,3,4 \
  --series-types column,column,line --series-y-axes left,left,right \
  --title "价格与效率" --y-axis-title "价格" --secondary-y-axis-title "效率" \
  --anchor-cell F2 --width 720 --height 420

# 辅助线只显示一个标签：C 列为重复目标值，D 列仅目标位置有值、其余单元格为空
lark-cli sheets +chart-create-basic --url "..." --sheet-name "Sheet1" \
  --chart-type combo --data-range "'Sheet1'!A1:D7" \
  --dim1-index 1 --dim2-indexes 2,3,4 \
  --series-types line,line,scatter --series-y-axes left,left,left \
  --aggregate-categories=false \
  --title "趋势与目标线" --anchor-cell F2 --width 720 --height 420

# 先从创建结果或 +chart-list 取得完整 series 数组，再整段回写；辅助线系列不设置 labels
lark-cli sheets +chart-update --url "..." --sheet-id "$SID" --chart-id "chrXXX" \
  --properties '{"snapshot":{"plotArea":{"plot":{"series":[{"index":2,"comboType":"line","labels":{"value":true}},{"index":3,"comboType":"line"},{"index":4,"comboType":"scatter","labels":{"value":true}}]}}}}'

# 表头与数据分离：data-range 只传纯数据，header-range 按相同维度顺序传表头
lark-cli sheets +chart-create-basic --url "..." --sheet-name "Sheet1" \
  --chart-type line \
  --data-range "'Sheet1'!A2:A10,'Sheet1'!K2:L10" \
  --header-range "'Sheet1'!A1,'Sheet1'!K1:L1"

# 横向类别行 + 一行数值：类别行也属于 data-range，不要放进 header-range
lark-cli sheets +chart-create-basic --url "..." --sheet-name "Sheet1" \
  --chart-type line \
  --data-range "'Sheet1'!A1:M1,'Sheet1'!A3:M3" \
  --data-direction row --dim1-index 1 --dim2-indexes 2
```

多张基础图一次创建（`ops.json`）：

```json
[
  {
    "sheet_name": "Sheet1",
    "chart_type": "column",
    "data_range": "'Sheet1'!A1:C10",
    "title": "分类对比",
    "anchor_cell": "F2"
  },
  {
    "sheet_name": "Sheet1",
    "chart_type": "line",
    "data_range": "'Sheet1'!E1:G10",
    "title": "趋势变化",
    "anchor_cell": "F18"
  }
]
```

```bash
lark-cli sheets +batch-chart-create --url "..." --operations @ops.json
lark-cli sheets +chart-list --url "..." --sheet-name "Sheet1"
```

批量修正已有图表时，operations 只放配置或数据更新；CLI 会先读取每张目标图的当前快照，再把对应 partial properties 合并进一次 `batch_update`：

```json
[
  {"shortcut":"+chart-config-update","input":{"sheet_name":"Sheet1","chart_id":"chrA","title":"新标题"}},
  {"shortcut":"+chart-data-update","input":{"sheet_name":"Sheet1","chart_id":"chrB","data_range":"'Sheet1'!A1:D10"}}
]
```

```bash
lark-cli sheets +batch-chart-update --url "..." --operations @updates.json
```

### `+chart-data-update`

只更新数据源，保留标题、配色、图例和落点。更新必须指定 `--chart-id`；范围、方向、普通 dim1/dim2 索引及气泡图角色索引的语义与 `+chart-create-basic` 相同。`--data-direction` 省略时沿用现有图表方向。默认让新范围包含表头；原图已经使用 detached 表头且表头不变时可省略 `--header-range`，工具会保留现有映射。工具返回更新后的 `data` 和实际采用的 `normalized_data_ranges`。

```bash
# 把遗漏的最后一列纳入原折线图，保留标题、配色、图例和落点
lark-cli sheets +chart-data-update --url "..." --sheet-id "$SID" --chart-id "chrXXX" \
  --data-range "'Sheet1'!A1:M6"
```

### `+chart-config-update`

只传需要改的字段，成功后返回更新后的 `viewModel`。`--data-labels` 支持 `value`、`category`、`percentage` 的任意非空组合，组合值按 `value_category_percentage` 顺序拼接；另可用 `series` 显示系列名称、用 `none` 删除数据标签。`--legend-position hidden` 隐藏图例；显式关闭平滑曲线时使用 `--smooth=false`。为减少参数重试，`--stacked` 自动按 `--stack normal` 处理，`percentage,value` 或 `value,percentage` 自动按 `value_percentage` 处理，`--x-axis` / `--y-axis` 自动按 `--x-axis-title` / `--y-axis-title` 处理；新调用仍优先使用规范参数。

```bash
lark-cli sheets +chart-config-update --url "..." --sheet-id "$SID" --chart-id "chrXXX" \
  --title "新标题" --x-axis-label-angle -45 --legend-position right
```

### `+chart-create`

高级创建需要结构完整的 snapshot；`+chart-create --print-example <type>` 给出对应图表类型的最小结构。

### `+chart-update`

`+chart-update` 支持真正的局部更新：只传实际变化的字段，未传字段保持不变，不要复制并回写完整 snapshot。

- `snapshot` 内普通对象递归合并；
- `refs` / `axes` / `series` 等数组整体替换。只改数组中的一项时，先从 `+chart-list` 读取当前完整数组，修改后只回写该数组；
- `snapshot.data.isStaticData` 不能通过 update 改变；需要切换静态 / 非静态数据时删除后重建；
- 只调整尺寸时直接传 `size`，不需要传 `snapshot`。

```bash
# 只调整尺寸；无需携带 snapshot
lark-cli sheets +chart-update --url "..." --sheet-id "$SID" --chart-id "chrXXX" \
  --properties '{"size":{"width":640,"height":400}}'
```

#### 高级 `properties` 边界

- raw data 使用 inline 表头时，`refs` 包含真正表头且不写 `nameRef`；只有 `refs` 只覆盖纯数据、真正表头位于范围外时才用 detached：显式设置 `headerMode='detached'`，并让 `dim1.serie.nameRef` 与每个 `dim2.series[].nameRef` 指向对应表头单元格。
- raw 堆叠字段位于 `snapshot.plotArea.plot.extra.stack`。

### `+chart-delete`

```bash
lark-cli sheets +chart-delete --url "https://example.feishu.cn/sheets/shtXXX" --sheet-id "$SID" \
  --chart-id "chrXXX" --yes
```
