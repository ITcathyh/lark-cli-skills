# 画板创作/编辑工作流

## 创作 Workflow

> 需要在文档中批量创建多个画板时，由 lark-doc 负责调度，见 `lark-doc` 技能的 `references/lark-doc-whiteboard.md`。

**获取 board_token**

| 用户给了什么 | 怎么获取 |
|---|---|
| 直接给了 whiteboard token（`wbcnXXX`）| 直接使用 |
| 文档 URL 或 doc_id，文档中已有画板 | `lark-cli docs +fetch --doc <URL> --as user`，从返回的 `<whiteboard token="xxx"/>` 提取 |
| 文档 URL 或 doc_id，需要新建画板 | `lark-cli docs +update --doc <doc_id> --command append --content '<whiteboard type="blank"></whiteboard>' --as user`，从响应 `data.new_blocks[0].block_token` 取得（`block_type == "whiteboard"` 的那条；参数详见 lark-doc SKILL.md）|

拿到 token 后按 [§ 渲染 & 写入画板](#渲染--写入画板) 生成并写入。

---

## 编辑 Workflow

`+export --output-type source` 能返回单一 Mermaid/PlantUML 源码，说明画板由代码绘制；返回无代码或多图时不能走源码重构。

| 路径 | 前提 | 怎么改 | 写入方式 | 对原内容 |
|---|---|---|---|---|
| ①源码重构 | `+export source` 返回单一 Mermaid/PlantUML | 在源码上改 → `+update --input_format mermaid` 或 `--input_format plantuml` | overwrite | 整板重建，非严格无损 |
| ②属性微调 | 只改已有节点的文字/颜色 | `+export --output-type raw --output <file>`（必须写入文件）→ 编辑文件中目标节点字段 → `+update --input_format raw --source @<file> --overwrite` | overwrite | 整板重建 |
| ③增量追加 | 在原图基础上新增元素，保留原内容 | `+export --output-type preview` 看原图，`+export --output-type raw` 取已有节点坐标 → 按 [§ 渲染 & 写入画板](#渲染--写入画板) 生成新内容 | append（不加 `--overwrite`） | 原节点不动 |
| ④结构重绘 | 需几何变动/增删元素/结构调整 | [`../routes/svg-edit.md`](../routes/svg-edit.md) | overwrite | 有损：画板语义丢失 |

---

## 渲染 & 写入画板

### 产物格式

| 格式 | 特性 | 路径 |
|---|---|---|
| Mermaid | whiteboard-cli 0.2.13 可转换 flowchart、sequence、pie、mindmap、timeline、gantt、class、er、stateDiagram、quadrantChart、xychart（gitGraph 报不支持）；转换后思维导图、时序图、类图成为画板原生思维导图/生命线/UML 表节点 | [`../routes/mermaid.md`](../routes/mermaid.md) |
| DSL（JSON） | 唯一支持 @用户提及和图片节点的格式；Flex / Dagre / 绝对定位布局 | [`../routes/dsl.md`](../routes/dsl.md) |
| SVG | 自由绘制；画板把可识别元素转成可编辑节点，其余降级为图片 | [`../routes/svg.md`](../routes/svg.md) |

### 写入画板

写入画板时按最终产物类型选择 `+update --input_format`：

- Mermaid / PlantUML / SVG 产物可直接写入，`--input_format` 取单值 `mermaid` / `plantuml` / `svg`，由服务端解析；Mermaid/PlantUML 以此方式写入后，`+export --output-type source` 可取回源码。
- DSL 产物，或需要本地转换后的原生节点时，先用 `npx -y @larksuite/whiteboard-cli@^0.2.13 --to openapi --format json` 转换，再用 `raw` 写入。

具体命令示例、`--overwrite`、`--idempotent-token` 和 `--as user/bot` 的使用方式，统一参考 [`whiteboard +update`](./lark-whiteboard-update.md)。
