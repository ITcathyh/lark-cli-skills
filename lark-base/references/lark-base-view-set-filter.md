# base +view-set-filter

## 1. filter 结构

`--json` 就是一个 filter 条件对象，结构见公共协议 SSOT [lark-base-filter-condition.md](lark-base-filter-condition.md)，即 `{logic?, conditions?}`。此处 `conditions` 中的 `field` 引用**数据表字段名或字段 id**。

- 支持 `filter` 的视图类型：`grid`、`kanban`、`gallery`、`calendar`、`gantt`。

## 2. 推荐命令

```bash
lark-cli base +view-set-filter \
  --base-token <base_token> \
  --table-id <table_id> \
  --view-id <view_id> \
  --json '{"logic":"and","conditions":[["状态","intersects",["Doing"]],["负责人","intersects",[{"id":"ou_xxx"}]],["截止时间","empty"]]}'
```

## 3. 写入语义

- `--json` 提交完整 filter 对象；要保留现有条件，用 `+view-get-filter` 读取后一并提交。
- 清空全部筛选传 `{"conditions":[]}`。
- operator 列表、各字段类型的 value 写法和易错点见 [lark-base-filter-condition.md](lark-base-filter-condition.md)。
