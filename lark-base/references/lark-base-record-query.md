# Base Record 查询：范围、分页与 NDJSON 结构

本文覆盖大表完整读取、`has_more=true`、View 范围读取、多表 JOIN、多值字段和时间周期对齐时 Base 特有的查询范围、NDJSON 结构和字段语义。普通读取见主 skill 的 [Record 核心路径](../SKILL.md#record)。

## 1. 数据路径

| 任务条件 | 路径 | 完整性 |
| --- | --- | --- |
| 当前查询最多 2000 行且 `has_more=false` | NDJSON 本地处理 | artifact 即完整结果 |
| 用户指定 View | 记录命令加 `--view-id` | 结果只代表该 View 的范围 |
| 超过 2000 行且需要逐条原始记录 | 按 `next_offset` 继续查询 | 读到 `has_more=false` 才完整 |
| 超过 2000 行，只需单表基础统计、分组或 Top-K | `+data-query` | Base 云端在完整单表范围计算 |
| 多表 JOIN、窗口、递归、严格漏斗、语义分析等需要逐条明细的计算 | 每张参与表都完整导出 NDJSON 后本地计算 | `data-query` 不返回原始明细，不能替代 |

局部预览、固定前 N 条或 `has_more=true` 的 artifact 只覆盖部分记录。

## 2. 范围、View、选择与投影

- **整表范围：** 省略 `--view-id`；`query_context.record_scope` 为 `all_records` 或 `filtered_records`。
- **View 范围：** 传真实 `--view-id`。View 的 filter 决定记录范围，sort 决定顺序，`query_context.record_scope` 为 `view_filtered_records`。
- **临时条件：** `--filter-json` 覆盖 View filter，`--sort-json` 覆盖 View sort，两者只覆盖对应部分；覆盖后的范围不再等于该 View。tuple 条件协议见 [Filter 条件结构](lark-base-filter-condition.md)。
- **关键词与结构化条件：** 展示文本关键词用 `+record-search`；数值、日期、选项、人员、群组、Link、空值等用 `--filter-json`。两者可以叠加。
- **字段投影：** 重复 `--field-id`。系统 `record_id` 自动保留；跨表连接需要投影 Link 字段或业务 key。

manifest 的 `query_context` 记录本次 artifact 的范围。复用旧 artifact 时，`base_token`、`table_id`、View / filter / sort、投影字段和 `rev` 都一致才是同一份数据。

## 3. 大表完整读取

NDJSON 单次最多返回 2000 条。分块读取时：

1. 每块固定 `base_token`、`table_id`、`--view-id`、filter、sort 和字段投影；首块 `offset=0`，每块输出到不同 artifact。
2. 每块 manifest 含 `records_count`、`has_more`、`next_offset`、`rev` 和 `query_context`；`has_more=true` 时用返回的 `next_offset` 继续。
3. 各块 `rev` 不一致表示读取期间数据已变化，可能产生遗漏或重复；严格完整需从头重读。
4. 最后一块 `has_more=false` 即读完。

## 4. `data-query`：大规模单表统计

`+data-query` 的 datasource 是单个 Base Table，在云端完成：

- `filters`：聚合前筛选（WHERE）；使用 LiteQuery DSL，不是 Record/View 的 tuple filter。
- `dimensions`：分组字段。
- `measures`：`sum`、`avg`、`min`、`max`、`count`、`count_all`、`distinct_count`。
- `sort`：排序字段。

DSL 见 [data-query DSL](lark-base-data-query.md)。能力边界：

- 只传 dimensions 时返回去重后的维度组合，不返回 `record_id`，不是逐条记录。
- 不支持多表 JOIN、窗口函数、递归、原始明细导出或语义分析。
- 没有 HAVING；聚合结果上的条件过滤在本地做。
- `filters` 对所有 measures 生效；不同 measures 需要不同条件时拆成多次查询或在明细上计算。
- 聚合后要展示原始记录，用返回的业务 key / 维度值通过 `+record-list --filter-json` 或 `+record-get` 回查；聚合行没有 `record_id`。

## 5. Manifest 与 NDJSON 结构

`--output ./records.ndjson` 生成记录文件和同名 `.manifest.json`。高频 manifest 字段：

| 字段 | 用途 |
| --- | --- |
| `records_count` / `has_more` / `next_offset` | 当前块大小、是否完整以及下一块起点 |
| `base_token` / `table_id` / `query_context` | 来源表和读取范围 |
| `rev` | 多块或复用 artifact 时的数据版本 |
| `timezone` | Base 本地日历边界 |
| `columns.*.field_id/field_type/physical_type` | NDJSON 实际列类型与稳定字段标识 |
| `columns.*.stats/example/hint` | 空值、数组展开规模和文本体量；只描述本次导出 |
| `record_file_size_bytes` | 记录文件大小 |

NDJSON 每行是一条 Record，以字段 `name` 为 key，并额外包含系统 `record_id`；`field_id` 位于 manifest。字段改名会改变 NDJSON key，`field_id → name` 以 manifest 为准。

| `field_type` | NDJSON 结构 | Base 特有语义 |
| --- | --- | --- |
| `record_id` | `string` | 表内唯一主键 |
| `text`、`formula`、`lookup`、`auto_number`、`not_support` | `string|null` | Formula / Lookup 不保留原始计算类型，数值运算需自行转换 |
| `datetime`、`created_at`、`updated_at` | RFC3339 `string|null` | 带 offset |
| `number` | `number|null` | 空值是 `null`，不是零 |
| `checkbox` | `boolean` | 上游空值规范化为 `false` |
| `select` | `array<string>` | 单选、多选都读取为选项名称数组；空值为 `[]` |
| `location` | `{lng,lat,full_address}|null` | |
| `user`、`group_chat`、`created_by`、`updated_by` | `array<{id,name}>` | `id` 稳定，`name` 是展示名 |
| `link` | `array<{id}>` | `id` 是 Field schema 指定目标表中的 `record_id` |
| `attachment` | `array<{file_token,size,name}>` | |

除 `record_id` 外，任何列都可能为空或重复。标量空值通常是 `null`，多值列空值是 `[]`；未显式排序时行顺序不固定。

## 6. Base 结构映射

| 场景 | Base 特有结构 |
| --- | --- |
| 多表 JOIN | Link 展开为 `(source_record_id, target_record_id)` 边，再按目标表 `record_id` 连接；目标 `table_id` 来自 Field schema。 |
| 集合运算 | Select 是名称数组，人员/群组按 `id`，Link 按目标 `record_id`。 |
| 多值展开 | Select、人员、群组、Link、附件都是数组；展开后粒度从 record 变为 record-element。 |
| 时间周期对齐 | 值带来源 Base 的时区 offset；按 Base 本地日/周/月分组时用值中的本地日期和 manifest `timezone`，先转 UTC 会让日历边界偏移。 |
