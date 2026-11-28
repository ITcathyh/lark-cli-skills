# drive files list（原生 API：读取 Drive 文件夹清单）

`drive files list` 是原生 API 命令，不是 shortcut。它只返回 Drive 根目录或某个 Drive 文件夹的直接子项；递归盘点需对返回的每个子文件夹 token 再调用本命令。

## 什么时候使用

| 场景 | 是否使用 | 说明 |
|------|----------|------|
| 盘点一个已确认的 Drive 文件夹树 | 使用 | 从目标 `folder_token` 开始递归列取 |
| 盘点用户明确确认的 Drive 根目录 | 使用 | 第一层用空 `folder_token`，子文件夹继续按普通文件夹递归 |
| 验证移动 / 创建后的实际位置 | 使用 | 读取目标目录直接子项，再按需递归验证 |
| 根据关键词、标题、时间、owner 找资源 | 不使用 | 优先用 `drive +search` |
| 读取 Docx 正文内容 | 不使用 | 用 `docs +fetch` |
| 读取 Sheet / Base 内部数据 | 不使用 | 切到 `lark-sheets` / `lark-base` |

## 标准命令模板

读取普通文件夹：

```bash
lark-cli drive files list \
  --params '{"folder_token":"<folder_token>","page_size":200}' \
  --format json
```

读取当前用户 Drive 根目录的直接子项：

```bash
lark-cli drive files list \
  --params '{"folder_token":"","page_size":200}' \
  --format json
```

也可以省略 `folder_token` 字段来请求根目录。

## 按时间排序

按创建时间升序列出当前文件夹直接子项：

```bash
lark-cli drive files list \
  --params '{"folder_token":"<folder_token>","order_by":"CreatedTime","direction":"ASC","page_size":200}' \
  --format json
```

以上示例返回排序后的当前页；如果返回 `has_more=true`，保持相同 `folder_token` / `order_by` / `direction` / `page_size`，把 `next_page_token` 放入 `page_token` 继续翻页。

## 参数规则

1. 排序参数映射：创建时间 -> `order_by:"CreatedTime"`；编辑时间 / 修改时间 -> `order_by:"EditedTime"`；升序 -> `direction:"ASC"`；降序 -> `direction:"DESC"`。服务端排序跨页有效，客户端只拿到当前页无法替代。
2. `page_size` 默认 100；分页时保持 `folder_token` / `order_by` / `direction` / `page_size` 不变，只换 `page_token`。

## 根目录语义

1. `folder_token` 为空字符串或省略时，请求的是当前调用用户的 Drive 根目录直接子项。
2. 根目录清单一次返回全部直接子项，不支持分页，且不返回快捷方式；子文件夹内的清单正常分页，可能返回 `type=shortcut` 条目，这些条目不一定带 `shortcut_info`。
3. 根目录返回值不是递归结果，不能当作整个云空间的资源总量。

## 分页

1. 每个目录独立分页：`has_more=true` 时把 `data.next_page_token` 放入该目录请求的 `page_token`，直到 `has_more=false`；一个目录的 `page_token` 不能用于其他目录。
2. 不要使用 `--page-all` 作为脚本 JSON 解析输入；自动翻页输出不是单个 JSON 对象。
3. `has_more=true` 但没有 `next_page_token` 时，该目录无法继续翻页，结果不完整。
4. URL、owner、创建时间和更新时间优先使用 `files.list` 返回字段；缺失时用 `drive metas batch_query` 批量补齐。

## JSON 解析规则

1. stdout 是数据通道。脚本解析 JSON 时只读取 stdout。
2. stderr 可能包含刷新 token、进度、warning 或其他提示；不要把 stderr 合并进 JSON 输入，例如不要用 `2>&1` 后再 `json.loads`。
3. 使用 `--format json` 保持 stdout 为结构化 JSON；解析 Drive 文件清单时只读取 `data.files` / `data.has_more` / `data.next_page_token` 等 schema 字段。

## 常见错误

| 错误用法 | 问题 | 正确做法 |
|----------|------|----------|
| 根目录返回 N 项就认为云空间只有 N 项 | 根目录只返回直接子项，不是递归结果 | 对返回的子文件夹继续递归 |
| `--page-all \| python json.loads(...)` | 自动翻页输出不适合作为单个 JSON 对象解析 | 手动使用 `page_token` 翻页并逐页解析 |
| `cmd 2>&1` 后解析 JSON | stderr 提示污染 JSON 输入 | 只解析 stdout，stderr 作为日志处理 |
