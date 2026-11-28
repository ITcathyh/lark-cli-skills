# OKR 对齐关系管理

管理 OKR 目标之间的对齐关系，包括查询、创建和删除对齐。

## 对齐关系说明

OKR 对齐关系表示两个目标之间的关联：
- **对齐（aligning）**：目标 A 对齐到目标 B，表示 A 的完成有助于 B 的完成
- **被对齐（aligned）**：目标 B 被目标 A 对齐

每个对齐关系有唯一的 `alignment_id`，用于删除操作。

---

## 一、查询对齐关系

### 命令

```bash
lark-cli okr objective.alignments list --objective-id "<目标ID>" [flags]
```

### 常用示例

```bash
# 获取目标的所有对齐关系（同时包含对齐和被对齐）
lark-cli okr objective.alignments list \
  --objective-id "7652569715131075772"
```

`--align-type`：`aligning`（该目标对齐他人）\| `aligned`（他人对齐该目标）；留空返回全部。

### 返回字段说明

- `items[].id`：对齐关系 ID（删除时需要）
- `items[].from_entity_id`：发起对齐的目标 ID
- `items[].to_entity_id`：被对齐的目标 ID

---

## 二、创建对齐关系

### 命令

```bash
lark-cli okr objective.alignments create --objective-id "<发起对齐的目标ID>" --data '<JSON>'
```

### 常用示例

```bash
# 创建对齐关系：目标 7652569715131075772 对齐到目标 7652569715131075773
lark-cli okr objective.alignments create \
  --objective-id "7652569715131075772" \
  --data '{"to_entity_id":"7652569715131075773","to_entity_type":2}'
```

### 对齐规则

- **禁止自对齐**：不能自己对齐自己
- **周期时间重叠**：两个目标所在周期的时间范围必须有重叠
- **权限要求**：需要对发起对齐的目标有编辑权限

### 返回

成功后返回 `alignment_id`。

---

## 三、删除对齐关系

### 命令

```bash
lark-cli okr alignments delete --alignment-id "<对齐关系ID>"
```

### 常用示例

```bash
# 删除指定的对齐关系
lark-cli okr alignments delete \
  --alignment-id "7652569715131075780"
```

### 注意事项

- 删除不可逆
- 需要对关联的目标有编辑权限

---

## 参考

- [lark-okr](../SKILL.md) -- 所有 OKR 命令
