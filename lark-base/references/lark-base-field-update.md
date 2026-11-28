# base +field-update

更新一个已有字段。`--json` 是完整字段定义（PUT 语义），未提交的属性会被重置；只改名或改部分配置时，先 `+field-get` 读回完整定义，修改后整体提交。

## 推荐命令

```bash
lark-cli base +field-update \
  --base-token <base_token> \
  --table-id <table_id> \
  --field-id <field_id> \
  --json '{"name":"状态","type":"select","multiple":false,"default_value":["Doing"],"options":[{"name":"Todo","hue":"Blue","lightness":"Lighter"},{"name":"Doing","hue":"Orange","lightness":"Light"},{"name":"Done","hue":"Green","lightness":"Light"}]}' \
  --yes
```

> 改变字段类型或关键配置可能影响整列已有数据的解释、展示或可用性。

`type` 为 `formula` / `lookup` 时 CLI 要求带 `--i-have-read-guide`，表达式与结构见 [Formula Field](lark-base-field-formula.md) / [Lookup Field](lark-base-field-lookup.md)。

## API 入参详情

**HTTP 方法和路径：**

```
PUT /open-apis/base/v3/bases/:base_token/tables/:table_id/fields/:field_id
```

## JSON 值规范

- 所有字段类型都支持可选 `description`；支持纯文本，也支持 Markdown 链接。
- 需要字段默认值时传 `default_value`，直接使用字段对应 CellValue；传 `null` 清空。完整规则见 [Field Schema](lark-base-field-schema.md)。
- `select` 更新时：`options` 仍按对象数组传，避免混入无效字段。
- `link` 更新限制：
  - 不能把非 `link` 字段改成 `link`，也不能把 `link` 改成非 `link`。
  - 现有 `link` 字段的 `bidirectional` 不能改。
- 更新 `auto_number.style.rules` 会按新规则更新已有记录的编号；规则结构见 [Field Schema](lark-base-field-schema.md)。

## 返回重点

- 返回 `field` 和 `updated: true`。
- 返回中的 `next_step` 和 `verification_hint` 给出后续动作提示。

## 字段类型变更的数据影响

改类型可能影响视图、筛选、排序、公式、lookup 和写入引用。

### 保留数据的转换

| 目标类型 | 允许的源类型 | 说明 |
|------|------|------|
| `text` | `number`、`select`、`datetime`、`created_at`、`updated_at`、`location`（只保留 `full_address`）、`auto_number`、`checkbox` | 保留字符串表示；丢失原类型语义和结构化能力 |
| `number` | `text`、`number`、`datetime`、`created_at`、`updated_at`、`checkbox` | 保留可解析的数字值；无法解析的值会变空，原文本格式会丢失 |
| `datetime` | `text`、`number`、`datetime`、`created_at`、`updated_at` | 保留可解析的时间字符串和时间戳；无法解析的值会变空，原文本格式会丢失 |
| `select` | `text -> select`、`number -> select`、`single select -> multi select` | 只有完全匹配目标选项名的值会转成对应选项；没匹配上的值会被丢弃 |

### 截断

- `select(multi) -> select(single)`: 只保留第一个值，其余值会被丢弃。
- `user(multi) -> user(single)`: 只保留第一个人员，其余值会被丢弃。
- `group_chat(multi) -> group_chat(single)`: 只保留第一个群，其余值会被丢弃。

### 无存储数据的字段

`created_at`、`created_by`、`updated_at`、`updated_by`、`formula`、`lookup` 的值由系统或计算逻辑生成，不承载独立存储数据，转换类型不破坏原始记录值。

### 整列数据丢失

以下转换通过 CLI 执行可能使整列变空；保留数据需在 Web 页面手动转换，或新建字段后迁移数据：

- `any -> checkbox`
- `any -> user`
- `any -> group_chat`
- `any -> attachment`
- `any -> location`
- 任意涉及动态 / 静态选项来源切换的 `select` 类型变更

空列、新建空表初始化不受影响。主字段不能删除，只能通过更新改类型。

## 参考

- [Field Schema](lark-base-field-schema.md) — 字段 JSON 规范（推荐）
- [Formula Field](lark-base-field-formula.md) — 公式语法
- [Lookup Field](lark-base-field-lookup.md) — 查找引用结构
