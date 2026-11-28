# View：类型选择与生命周期

View 是同一 Table 的展示与组织方式，共享底层记录；创建视图不会复制记录。

## 视图类型

| 类型 | 展示方式 | 可配置项 |
|---|---|---|
| `grid` 表格 | 每行一条记录、每列一个字段。 | 可见字段及顺序、筛选、分组、排序。 |
| `kanban` 看板 | 按分组字段横向排列列，每列展示该组的记录卡片；排序控制组内记录顺序。 | 分组字段、卡片可见字段、组内排序、附件封面。多选字段分组不是互斥分区。 |
| `gantt` 甘特图 | 左侧为表格明细，右侧为同一批记录的时间条。 | `timebar`（开始、结束、标题字段）、可见字段、筛选、分组、排序。 |
| `calendar` 日历 | 将记录按时间字段定位到日历日期格。 | `timebar`（开始、结束、标题字段）、可见字段、筛选；不支持通用分组、排序。 |
| `gallery` 画册 | 记录以卡片排列，不分栏。 | 卡片可见字段、附件封面、筛选、排序。 |

## Few-shot：按目的创建与配置

以下示例相互独立。字段名示例假定目标表已有相应字段。`--view-id` 接受真实 ID 或名称；示例使用新建视图的唯一名称，名称不唯一时使用实际返回 ID。

### 表格查看与维护：grid

需求：“按项目分组查看任务，优先显示最早截止的任务。”

```bash
# 默认视图；支持筛选、字段显隐、分组、排序；不支持时间条和卡片封面。
# 不要塞入 group_by/property。
lark-cli base +view-create --base-token "$BASE_TOKEN" --table-id "$TABLE_ID" --json '{"name":"任务明细","type":"grid"}' --as user
# 遗漏即隐藏，不删除数据。
lark-cli base +view-set-visible-fields --base-token "$BASE_TOKEN" --table-id "$TABLE_ID" --view-id "任务明细" --json '{"visible_fields":["任务名称","项目","状态","截止时间"]}' --as user
lark-cli base +view-set-group --base-token "$BASE_TOKEN" --table-id "$TABLE_ID" --view-id "任务明细" --json '{"group_config":[{"field":"项目","desc":false}]}' --as user
lark-cli base +view-set-sort --base-token "$BASE_TOKEN" --table-id "$TABLE_ID" --view-id "任务明细" --json '{"sort_config":[{"field":"截止时间","desc":false}]}' --as user
```

### 按状态处理任务：kanban

需求：“待办、进行中、已完成各一列，每列按截止时间排列。”前置：状态字段是包含相应选项的单选字段。

```bash
# 支持筛选、字段显隐、分组、排序、卡片封面；不支持时间条。
# 优先按一个单选/多选字段分栏；group 的 desc 排列分组，sort 排列组内记录。
lark-cli base +view-create --base-token "$BASE_TOKEN" --table-id "$TABLE_ID" --json '{"name":"任务看板","type":"kanban"}' --as user
lark-cli base +view-set-group --base-token "$BASE_TOKEN" --table-id "$TABLE_ID" --view-id "任务看板" --json '{"group_config":[{"field":"状态","desc":false}]}' --as user
lark-cli base +view-set-visible-fields --base-token "$BASE_TOKEN" --table-id "$TABLE_ID" --view-id "任务看板" --json '{"visible_fields":["任务名称","负责人","截止时间"]}' --as user
lark-cli base +view-set-sort --base-token "$BASE_TOKEN" --table-id "$TABLE_ID" --view-id "任务看板" --json '{"sort_config":[{"field":"截止时间","desc":false}]}' --as user
```

### 比较任务排期：gantt

需求：“查看任务开始到结束的排期，左侧只保留任务和负责人。”

```bash
# 支持筛选、字段显隐、分组、排序、时间条；不支持卡片封面。
# timebar 必填开始、结束、标题；起止字段须为日期/时间且记录有值，按业务排期选择。
lark-cli base +view-create --base-token "$BASE_TOKEN" --table-id "$TABLE_ID" --json '{"name":"任务排期","type":"gantt"}' --as user
lark-cli base +view-set-timebar --base-token "$BASE_TOKEN" --table-id "$TABLE_ID" --view-id "任务排期" --json '{"start_time":"开始时间","end_time":"结束时间","title":"任务名称"}' --as user
lark-cli base +view-set-visible-fields --base-token "$BASE_TOKEN" --table-id "$TABLE_ID" --view-id "任务排期" --json '{"visible_fields":["任务名称","负责人"]}' --as user
```

### 按日期浏览活动：calendar

需求：“在日历上查看每项活动的安排。”

```bash
# 支持筛选、字段显隐、时间条；不支持通用分组、排序和卡片封面。
# timebar 必填开始、结束、标题；起止字段须为日期/时间且记录有值。
lark-cli base +view-create --base-token "$BASE_TOKEN" --table-id "$TABLE_ID" --json '{"name":"活动日历","type":"calendar"}' --as user
lark-cli base +view-set-timebar --base-token "$BASE_TOKEN" --table-id "$TABLE_ID" --view-id "活动日历" --json '{"start_time":"活动开始","end_time":"活动结束","title":"活动名称"}' --as user
```

### 浏览产品卡片：gallery

需求：“以图片卡片浏览产品，展示名称、分类和价格。”前置：产品图片是附件字段。

```bash
# 支持筛选、字段显隐、排序、卡片封面；不支持分组和时间条。
lark-cli base +view-create --base-token "$BASE_TOKEN" --table-id "$TABLE_ID" --json '{"name":"产品画册","type":"gallery"}' --as user
lark-cli base +view-set-card --base-token "$BASE_TOKEN" --table-id "$TABLE_ID" --view-id "产品画册" --json '{"cover_field":"产品图片"}' --as user
lark-cli base +view-set-visible-fields --base-token "$BASE_TOKEN" --table-id "$TABLE_ID" --view-id "产品画册" --json '{"visible_fields":["产品名称","分类","价格"]}' --as user
```

### 通用生命周期：发现、筛选、改名、清理

```bash
# 五种视图均支持查询、改名、删除；读取已有配置用对应 get（如 +view-get-group）。
# 批量创建逐项执行，可能部分成功；同名冲突会失败。
lark-cli base +view-list --base-token "$BASE_TOKEN" --table-id "$TABLE_ID" --as user
lark-cli base +view-get --base-token "$BASE_TOKEN" --table-id "$TABLE_ID" --view-id "$VIEW_ID" --as user
lark-cli base +view-rename --base-token "$BASE_TOKEN" --table-id "$TABLE_ID" --view-id "$VIEW_ID" --name "进行中任务" --as user
# 删除视图不删除底层记录。
lark-cli base +view-delete --base-token "$BASE_TOKEN" --table-id "$TABLE_ID" --view-id "$VIEW_ID" --as user --yes
```

筛选详细写法见 [View filter](lark-base-view-set-filter.md)；该文档继续路由公共条件协议。
