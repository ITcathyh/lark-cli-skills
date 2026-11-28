---
name: lark-whiteboard
version: 1.0.0
description: "飞书云文档内画板的读取、图片/SVG/源码导出与内容编辑。在文档中新建画板走 lark-doc；Docx 正文、电子表格和 Base 数据分别走对应内容 skill。"
metadata:
  requires:
    bins: ["lark-cli"]
  cliHelp: "lark-cli whiteboard --help"
---

认证、身份、全局参数与写操作确认遵循 [lark-shared](../lark-shared/SKILL.md)。

---

## 快速决策

**身份**：画板操作默认使用 `--as user`。仅当需要以应用身份上传时使用 `--as bot`。

只读导出直接使用 lark-cli；需要本地渲染或格式转换时再按对应 workflow 使用 whiteboard-cli。

### A. 只读 · 查看 / 导出（不改画板）

| 用户需求 | 行动 |
|---|---|
| 查看画板内容 / 导出图片 | [`+export --output-type preview`](references/lark-whiteboard-export.md)                       |
| 导出 SVG 矢量图 | [`+export --output-type svg`](references/lark-whiteboard-export.md)                       |
| 提取画板的 Mermaid/PlantUML 源码 | [`+export --output-type source`](references/lark-whiteboard-export.md) |

### B. 写入 · 创作 / 编辑

| 场景 | 行动 |
|---|---|
| 已有 Mermaid/PlantUML/SVG 代码 | [`+update`](references/lark-whiteboard-update.md)，`--input_format` 取单值 `mermaid` / `plantuml` / `svg` |
| 生成新图表 | **[§ 创作 Workflow](references/lark-whiteboard-workflow.md#创作-workflow)** |
| 修改 / 增补已有画板 | **[§ 编辑 Workflow](references/lark-whiteboard-workflow.md#编辑-workflow)** |

`+update` 不加 `--overwrite` 时追加到画板；加 `--overwrite` 会先清空画板全部已有内容再写入。

## 不在本 skill 范围
- 文档内容编辑 → lark-doc [lark-doc](../lark-doc/SKILL.md)
- 在文档中创建画板 → [lark-doc-whiteboard.md](../lark-doc/references/lark-doc-whiteboard.md)
- 表格 / Base 操作 → [lark-sheets](../lark-sheets/SKILL.md) / [lark-base](../lark-base/SKILL.md)
