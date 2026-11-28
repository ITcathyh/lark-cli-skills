# Dashboard（仪表盘/数据看板）模块指引

Dashboard 是 Base 中的数据可视化看板，可以把表格数据变成**组件**（图表、指标卡等）进行展示。

## 核心概念

- **Dashboard（仪表盘）**：容器，包含多个组件
- **Block（组件）**：仪表盘中的单个可视化元素（柱状图、折线图、饼图、指标卡、文本等）
- **data_config**：组件的数据源配置（表名、字段、分组等），结构见 [Dashboard Block 配置](lark-base-dashboard-block-config.md)

## 能力速览

| 目标 | 命令 | 说明 |
|------|-----------|---------|
| 创建/删除仪表盘、改名称或主题 | `+dashboard-create/delete/update` | `--theme-style` 设置主题 |
| 添加组件 | `+dashboard-block-create` | `data_config` 使用表名和字段名，不是 `table_id` / `field_id` |
| 修改组件 | `+dashboard-block-update` | `data_config` 按顶层 key 合并，每个提供的 key 整体替换（`number_format` 子字段由服务端合并）；组件 `type` 不可修改，换类型需删除重建 |
| 指定组件精确位置大小 | `+dashboard-block-create/update --position` | 见下方「精确布局」 |
| 查看仪表盘结构 | `+dashboard-get` 或 `+dashboard-block-list` | `+dashboard-get` 含主题和组件列表 |
| 读取组件配置 | `+dashboard-block-get` | 返回名称、类型、布局和 `data_config` |
| 读取图表计算结果 | `+dashboard-block-get-data` | 返回图表数据协议，见 [get-data](lark-base-dashboard-block-get-data.md) |
| 智能重排组件布局 | `+dashboard-arrange` | 服务端整盘重排，结果不确定，无法指定 `x/y/w/h` |

## 精确布局 --position vs +dashboard-arrange

create/update 可选 `--position`，用 12 列栅格坐标精确指定单个组件的落点与大小：`{"x","y","w","h"}`，`x`/`y` 为左上角坐标（>=0），`w` 为宽度（1..12，且 `x+w<=12`），`h` 为高度（>=1）。它与 `name`/`type`/`data_config` 平级挂在请求体顶层。

- **四个 key 必须齐全且都是数字**：`position` 按整体提交、不做逐字段合并，所以只传 `{"x":6}` 表达的不是"只挪位置不改大小"，而是一个缺了三项的位置。本地会拒绝残缺对象（含显式 `null`）。
- 坐标值不做本地校验；越界或重叠的位置由服务端自动重排，落点可能偏离传入值。
- create 省略 `--position` 时由服务端自动布局；update 省略时保持当前布局。
- `+dashboard-arrange` 重排整盘组件，会覆盖此前用 `--position` 设定的位置。
- 成功响应表示写入成功，但不代表最终渲染位置已经过读回验证。

## statistics 指标卡数值格式

`statistics` 组件可在 create/update 的 `data_config.number_format` 中设置 `formatName` 和 `precision`。create 会校验组件类型和子字段；update 不接收 `--type`，只校验 `number_format` 子字段，再由服务端结合现有 block 类型裁决。枚举、精度范围、更新语义和可复制模板见 [Dashboard Block 配置](lark-base-dashboard-block-config.md)。

## 创建组件

```bash
lark-cli base +dashboard-create --base-token xxx --name "销售数据分析"
# 返回 dashboard_id

lark-cli base +dashboard-block-create \
  --base-token xxx \
  --dashboard-id blk_xxx \
  --name "总销售额" \
  --type statistics \
  --data-config '{"table_name":"订单表","series":[{"field_name":"金额","rollup":"SUM"}]}'

lark-cli base +dashboard-block-create \
  --base-token xxx \
  --dashboard-id blk_xxx \
  --name "月度趋势" \
  --type line \
  --data-config '{"table_name":"订单表","series":[{"field_name":"金额","rollup":"SUM"}],"group_by":[{"field_name":"月份","mode":"integrated"}]}'

# 排行榜：省略 limit_size 和 sort 时分别默认 10、value desc
lark-cli base +dashboard-block-create \
  --base-token xxx \
  --dashboard-id blk_xxx \
  --name "负责人销售额 Top 10" \
  --type ranking \
  --data-config '{"table_name":"订单表","series":[{"field_name":"金额","rollup":"SUM"}],"group_by":[{"field_name":"负责人"}]}'
```

- 同一仪表盘的组件创建必须串行，并发创建会失败。
- 创建接口成功返回即表示写入成功，返回的 `block_id` 用于 get/update/delete/get-data。

## 读取仪表盘

```bash
# 仪表盘整体结构（主题、组件名称和类型）
lark-cli base +dashboard-get --base-token xxx --dashboard-id blk_xxx

# 列出组件：--page-size 范围 1-100；has_more=true 时把返回的 page_token 传给 --page-token
lark-cli base +dashboard-block-list --base-token xxx --dashboard-id blk_xxx --page-size 100

# 单个组件的配置
lark-cli base +dashboard-block-get --base-token xxx --dashboard-id blk_xxx --block-id chtxxxxxxxx

# 单个组件的计算结果（不需要 --dashboard-id）
lark-cli base +dashboard-block-get-data --base-token xxx --block-id chtxxxxxxxx
```

完整读取仪表盘时各类组件的内容来源：

1. 图表或指标卡：`+dashboard-block-get-data` 返回计算结果。
2. `text`：没有计算结果，正文在 `+dashboard-block-get` 返回的 `data_config.text`。
3. get-data 不支持的图表类型：用 `+dashboard-block-get` 读取 `data_config` 中的 `table_name`、维度、指标、聚合与筛选，再用 [`+data-query`](lark-base-data-query.md) 按同口径计算。

## 常见创建失败原因

- `table_name` 用了 table_id 而不是表名称
- `series` 和 `count_all` 同时存在（二者互斥）
- 字段名与 `+field-list` 返回的真实字段名不一致
- 同一仪表盘的组件并发创建
