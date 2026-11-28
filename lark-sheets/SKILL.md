---
name: lark-sheets
version: 3.5.2
description: "飞书电子表格的创建、读写、公式计算、样式、图表、透视与筛选，支持 Excel/CSV 导入导出和历史回滚。适用于表内分析、财务建模与公式迁移；多维表格走 lark-base，按名称搜索文件走 lark-drive。"
metadata:
  requires:
    bins: ["lark-cli"]
    siblings: ["lark-shared"]
  cliHelp: "lark-cli sheets --help"
---

# sheets

认证、身份、全局参数与写操作确认遵循 [lark-shared](../lark-shared/SKILL.md)。

## 场景 → 命令速查

| 你要做的事 | 命令 | Reference |
| --- | --- | --- |
| 读数据 | `+csv-get`（纯值/CSV）、`+cells-get`（公式/样式/批注） | 读 `references/lark-sheets-read-data.md` |
| 写入数据 | `+csv-put`（纯文本；会把 `001` / `12.10` 这类数字样文本数值化）、`+table-put`（typed：`dtypes` 决定数字 / 真日期 / 文本，标签 / 编号 / 前导零用 `object`）、`+cells-set`（公式/富写入）、`+cells-set-style`（样式）、`+cells-set-image`（单元格图片） | 读 `references/lark-sheets-write-cells.md` |
| 格式继承（新列/新行） | `+dim-insert --inherit-style before\|after`、`+range-copy --paste-type formats`（见平台行为「样式继承」） | 读 `references/lark-sheets-range-operations.md`；插行插列再读 `references/lark-sheets-sheet-structure.md` |
| 工作簿操作 | `+workbook-create`、`+workbook-info`、`+workbook-import`、`+sheet-copy`、`+revision-get`、`+workbook-export` | 读 `references/lark-sheets-workbook.md` |
| 行列操作 | 排序 `+range-sort`；合并 / 取消合并 `+cells-merge` / `+cells-unmerge`；清空内容 `+cells-clear`；尺寸 `+cols-resize` / `+rows-resize` | 读 `references/lark-sheets-range-operations.md`；涉结构布局再读 `references/lark-sheets-sheet-structure.md` |
| 多区域样式 / 合并 / 行高列宽 / 冻结一次提交 | `+styles-put` | 读 `references/lark-sheets-styles-put.md` |
| 子表结构 | `+sheet-info`、`+dim-insert`、`+dim-delete` | 读 `references/lark-sheets-sheet-structure.md` |
| 画图表 / 可视化 / 柱状图 / 折线图 / 饼图 / 趋势 / 占比 | 单图用 `+chart-create-basic`，多图用扁平输入的 `+batch-chart-create`；改已有图的数据源用 `+chart-data-update`、配置用 `+chart-config-update`；只有语义 shortcut 表达不了的单系列 / 单数据点 / 高级字段才用 `+chart-create` / `+chart-update`，且只提交必要的局部 properties | 读 `references/lark-sheets-chart.md`；含透视 / 分组汇总再读 `references/lark-sheets-pivot-table.md` |
| 分组汇总 / 透视 | `+pivot-create` | 读 `references/lark-sheets-pivot-table.md` |
| 筛选 / 只看符合条件的行 | `+filter-create` | 读 `references/lark-sheets-filter.md` |
| 查找 / 替换文本 | `+cells-search`、`+cells-replace` | 读 `references/lark-sheets-search-replace.md` |
| 条件格式 / 条件高亮 / 数据条 / 色阶 | `+cond-format-create`（规则随数据重算）；静态着色用样式命令 | 读 `references/lark-sheets-conditional-format.md` |
| 插图：自由摆放的装饰 | `+float-image-create` | 读 `references/lark-sheets-float-image.md` |
| 迷你图 / 单元格内趋势线 | `+sparkline-create` | 读 `references/lark-sheets-sparkline.md` |
| 批量清除多区域 | `+cells-batch-clear` | 读 `references/lark-sheets-batch-update.md`（high-risk） |
| 复核编辑变更 / 取版本间差异 | `+changeset-get` | 读 `references/lark-sheets-changeset.md` |
| 保存多份筛选状态 / 命名筛选视图 | `+filter-view-create`；视图与 `+filter-create` 相互独立、可在同一子表共存 | 读 `references/lark-sheets-filter-view.md` |
| 生成公式 / Excel 公式迁移（ARRAYFORMULA、数组语义、LAMBDA 系、日期差） | 按飞书规则重写后用 `+cells-set` 写入 | 读 `references/lark-sheets-formula-translation.md` |
| 查编辑历史 / 回滚到历史版本 | `+history-list` 取版本，`+history-revert`（high-risk，异步）回滚后用 `+history-revert-status` 轮询 | 读 `references/lark-sheets-history.md` |

> ⚠️ 金额 / 百分比 / 比率 / 计数及参与运算的真日期写数字（百分比传 `0.4` + `number_format`）；日期标签、编号、前导零、身份证 / 单据号写文本。`--range` 只写 `A1:B2`，子表另传 `--sheet-id` / `--sheet-name`。

## 平台行为

- **回读**：写命令返回 `ok` 只表示请求成功。`+csv-get` 返回计算值，公式文本要用 `+cells-get --include formula` 读 `formula`；`annotated_csv` 每行带 `[row=N] ` 前缀（N 为真实行号），作纯 CSV 回写前要去掉。
- **批量写失败**：`+styles-put` / `+cells-set --writes` / `+batch-update` 等批量提交 fail-fast、不保证整体回滚，失败后先回读确认实际状态再补发。样式、行高列宽、冻结重发无副作用，已生效的 `cell_merges` 重发会因重叠被拒。
- **目标子表**：`+workbook-info` 的 `sheets[]` 带 `resource_type` 与 `is_hidden`；网格类命令只适用 `resource_type=sheet`。
- **样式继承**：新单元格默认对齐常为 `H:right, V:bottom`，只写值不会继承相邻样式。物理插行 / 列用 `+dim-insert --inherit-style before|after`；往已有空白区扩写用 `+range-copy --paste-type formats` 先铺格式再写值；行高不随样式继承，合并区不随插入扩展。详见 `references/lark-sheets-write-cells.md`。
- **排序与删除**：`+range-sort` 在 `--range` 内整行原子移动，`--range` 要覆盖完整记录宽度，排序列只写进 `--sort-keys`。删整行 / 列用 `+dim-delete`；`+cells-clear` 只清内容 / 格式、不删行列。用 `+csv-put` 覆盖回写来模拟排序 / 删除会丢公式、样式与对象引用。跨类型且有顺序依赖的操作链才用 high-risk `+batch-update`。
- **标色**：条件格式（`+cond-format-create`）随数据重算，`+cond-format-result-get` 读命中后的样式；静态样式不随数据变化。
- **公式校验**：写入命令对公式语法 / 运行错误可能仍返回成功，错误静默落成 `#VALUE!` / `#NAME?` 等；`+formula-verify` 汇总编译失败与 7 类运行错误，见 `references/lark-sheets-formula-verify.md`。
- **AI 公式**：原生 `=AI(prompt, range)` 可对逐行文本做翻译 / 分类 / 提取 / 总结等，写法与普通公式一致（见 `references/lark-sheets-formula-translation.md`），计算异步。状态用 `+formula-verify --ai-only --range <写入区间>` 读：`ai_formula_failed_count == 0` 时剩余 pending 会在后台继续算完；`--range` 只透传给后端、不保证收窄汇总口径，按返回的单元格定位核对本次区间。

## 公共 flag 速查

- `--url` 解析 `/sheets/`、`/spreadsheets/`、`/wiki/` 三种链接；wiki 链接自动定位背后的电子表格。
- `--print-schema --flag-name` **支持点分路径切片**：`--flag-name properties.snapshot.plotArea.axes` 只打印该子树，大 schema（chart 的 properties 约 1700 行）按需取，别整篇翻页。
- bool flag 语法：开启可用裸 `--flag`；显式值只用 `--flag=true` 或 `--flag=false`，不得用空格分隔。
- 确认和 exit 10 处理见 [共享确认规则](../lark-shared/references/lark-shared-high-risk-approval.md)。

**Schema 的边界**：`--print-schema` 打印的是 flag 值的内部结构，flag 描述要求外层信封时（如 `--sheets` 的 `{"sheets":[…]}`）schema 里看不到那层，按描述补上。图表直接 `+chart-create --print-example <type>` 拿最小可用模板改参。

### flag 内容类型与输出约定（术语速记）

- **envelope**：所有 shortcut 返回统一外层 `{ok, identity, data, ...}`；写操作不会自动回读，校验自行调用 `+*-list` / `+*-get` / `+cells-get`。
- **大 payload 走文件 / stdin，不在命令行内联**：help 标 `supports @file` 的 flag 支持 `--flag "@./x.json"` 与 `--flag -`（stdin）。**stdin 每次调用只能给一个 flag**——`+table-put` 的 `--sheets` 与 `--styles` 都是大 JSON 时，一个走 `-`、另一个走 `@./x.json`。
