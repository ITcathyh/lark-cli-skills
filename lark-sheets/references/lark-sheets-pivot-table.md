# Lark Sheet Pivot Table

## 字段

- **rows（行字段）** = 分组维度
- **values（值字段）** = 聚合指标，聚合方式写在 `summarize_by`
- **columns（列字段）** = 交叉维度（可选）

**平台行为**：
- **值字段类型与聚合器匹配**：`sum/average/median/product/stdDev/stdDevp/var/varp` 只用于数值列；数字个数用 `countNums`，非空记录数用 `count`。
- **`--properties` 还原生支持**：计算字段 `calculated_fields[].summarize_by ∈ {sum, custom}`、重复行标签 `repeat_row_labels: true`——别因速查表没列就判"不支持"绕路
- **落点不能覆盖任何已有数据（不只是 `--source` 范围）**：透视表创建后会向右下**展开**，展开区域哪怕只盖到一个已有单元格（即便已避开源数据），也会报「目标位置不能与数据源重叠」并产生 `#REF!`。创建前无法精确预知展开尺寸；不传 `--target-sheet-id/-name` 与 `--target-position`/`--range` 时后端自动新建空白子表承载
- **创建后状态**：`+pivot-list --sheet-id/--sheet-name <落点表> --pivot-table-id <id>` 的 `info.error_state` 为 `Loading` / `ServiceCalcLoading` 是瞬态，计算完成为 `info.loaded=true` 且 `error_state=None`；`Cover` / `Shrink` 等是终态错误。

## Examples

### `+pivot-list` / `+pivot-delete`

```bash
lark-cli sheets +pivot-list --url "..." --sheet-id "$SID"
lark-cli sheets +pivot-delete --url "..." --sheet-id "$SID" --pivot-table-id "$PIVOT_TABLE_ID" --yes
```

> **返回值含 `info`（展开后的占用区域与状态）**：每个透视表对象除 `position` / `snapshot` 外，还返回 `info`，标明它在 sheet 上的平铺区域与状态——`info.page_range`（筛选/分页区 A1）、`info.content_range`（主体数据区 A1）、`info.span_range`（空表合并区 A1）、`info.error_state`（错误状态，如 `None`/`Cover`/`Shrink`/`Loading`）、`info.is_empty` / `info.is_hidden`、`info.row`/`info.col`（锚点）等。
> **判断改值还是改配置**：当用户描述某个单元格要改动时，先 `+pivot-list` 拿到 `info`，判断该单元格是否落在 `page_range` / `content_range` 内——**落在区域内 = 属于透视表，应走 `+pivot-update` 改配置**（透视表单元格不能直接 `+cells-set` 改值）；**落在区域外 = 普通单元格，正常 `+cells-set` 改值**。

### `+pivot-create`

> 数据源 `--source` 必须从表头行开始；范围内的空行 / 汇总行会被当作数据参与聚合。

```bash
# 不传任何落点 flag → 后端自动新建子表，零覆盖风险
lark-cli sheets +pivot-create --url "..." \
  --source "'Sheet1'!A1:D100" --properties @pivot.json
```

### `+pivot-update`

> 不允许改落点 range；更新配置前先 `+pivot-list --sheet-id/--sheet-name <落点表> --pivot-table-id <id>` 回读完整 snapshot，再 patch rows / columns / values / filters。需要切换数据源时，可在 `--properties` 中提供新的 `source`。

> ⚠️ pivot 输出包含总计 / 小计行；chart 以 pivot 产物作数据源时见 `references/lark-sheets-chart.md` 的「数据映射」。
