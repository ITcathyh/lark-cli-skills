---
name: lark-slides
version: 1.0.0
description: "飞书幻灯片的创建、读取、页面编辑、截图和历史回滚，含模板改写与 Wiki 中的 Slides 内容。独立画板走 lark-whiteboard，普通文件与 PPTX 导入导出走 lark-drive。"
metadata:
  requires:
    bins: ["lark-cli"]
  cliHelp: "lark-cli slides --help"
---

# slides

首次执行 lark-cli 前读取 [lark-shared](../lark-shared/SKILL.md)，遵循其身份、输出和确认规则。个人内容默认显式 `--as user`；用户要求应用身份或由 bot 持有资源时用 `--as bot`。权限失败不靠切换身份试错。

## 按任务读取

| 任务 | 命令与参考 |
|---|---|
| 新建演示文稿 | [create](references/cli/lark-slides-create.md)；一次最多 10 页，更多页先建再逐页 `+add-slide` |
| 使用模板、修改用户 PPTX | [template-editing](references/workflow/template-editing.md) |
| 读取全文或单页 | [xml-get](references/cli/lark-slides-xml-presentations-get.md)；单页用 `--slide-id` 或从 1 开始的 `--slide-number` |
| 改标题、文本、图片或局部块 | [slides-editing](references/workflow/slides-editing.md) 选块级或整页写法；块级用 [replace-slide](references/cli/lark-slides-replace-slide.md)，`slide_id` 和页序不变 |
| 重排整页、改背景或删除元素 | [update-slide](references/cli/lark-slides-update-slide.md)，每页一次，保留 `slide_id` 和页序；没写入 `--content` 的元素会被删除 |
| 整页重建多页 | `+replace-pages --pages '[{"slide_id":"…","content":"<slide…>"}]'`：逐页先在旧页前新建再删旧页，非原子，`slide_id` 与元素 id 都会变；`--validate-only` 只校验并给出计划，`--continue-on-error` 遇错继续后续页 |
| 追加或插入一页 | [add-slide](references/cli/lark-slides-add-slide.md)；`--before-slide-id` 控制位置 |
| 删除一页 | [delete-slide](references/cli/lark-slides-delete-slide.md)；原地不可撤销，只能经历史版本回滚 |
| 历史版本与回滚 | [history](references/cli/lark-slides-history.md)；回滚使用 `history_version_id`，不能传 `revision_id` |
| 页面截图 | [screenshot](references/cli/lark-slides-screenshot.md)，每次最多 10 页，`--content` 可渲染未提交的 XML；后续使用返回的实际文件路径 |
| 图片上传 | [media-upload](references/cli/lark-slides-media-upload.md)，最大 20 MB；`+create` / `+add-slide` / `+update-slide` 也支持本地 `@path` 图片占位符，`+replace-slide` 不支持 |
| 图片下载 | `+media-download --file-token <token>`；默认目录 `.lark-slides/media`，以返回 `path` 为准，直连无权限时 CLI 自动尝试源文件预览 |
| 图表 | [XML 速查](references/xml/xml-schema-quick-ref.md) 与 [chart demo](references/xml/slides_chart_demo.xml)；`<chart>` 不支持的图型（漏斗、散点等）只能用形状和连线绘制 |
| 图标 | [IconPark](references/xml/iconpark.md)；`iconType` 须存在于离线索引，用 [iconpark_tool.py](scripts/iconpark_tool.py) search/resolve 查 |
| 创建失败、空白页、3350001、布局异常 | [error-handling](references/workflow/error-handling.md)；`+create` 非原子，失败时已建页面保留 |

## XML 要点

XML 语法见 [XML 速查](references/xml/xml-schema-quick-ref.md)；完整协议以 [slides_xml_schema_definition.xml](references/xml/slides_xml_schema_definition.xml) 为准。

- `+create` 建出的画布为 `960 × 540`。
- `<slide>` 的直接子元素只有 `<style>`、`<data>`、`<note>`，文本与图形放在 `<data>`；文本使用 `<content><p>…</p></content>`。
- `<content>` 未设 `fontSize` 时按 `textType` 默认字号（`title` 54、`body` 16 等）；颜色用 `color`；行距用 `multiple:xx` / `fixed:xx`。`wrap="true" autoFit="normal-auto-fit"` 让文字在框内换行并缩排。
- 图片标签是 `<img>`；`src` 使用上传得到的 `file_token` 或创建命令支持的本地占位符，不使用 HTTP 外链。
- `<icon>` 用 `<fill><fillColor color="rgba(...)"/></fill>` 着色；缺失或透明时 xml_lint 报 error（可见性规则，非 SXSD 必填）。
- 表格和图表的结构、尺寸、图例及渐变写法见 XML 速查；不要把 shape 当容器或猜 `<shape type="table">`。
- 提交 XML 的写入命令（`+create`、`+add-slide`、`+update-slide`、`+replace-slide`）默认在请求中开启服务端 lint（`lint_xml`），不通过即拒写；`--no-lint` 关闭。本地 [xml_lint.py](scripts/xml_lint.py) 可离线检查 SXSD 合法性、越界、文本重叠和空白页，输出见 [validation-xml](references/workflow/validation-xml.md)。

## URL 与相邻能力

`--presentation` 接受裸演示文稿 ID、`/slides/` URL 或底层为 slides 的 `/wiki/` URL，CLI 会解析 Wiki 并校验类型；不把裸 Wiki node token 当演示文稿 ID。需要手动解析时用 `wiki +node-get`，与后续 Slides 操作保持相同身份。路由按路径和操作意图，doubao.com 同样适用。

- Wiki 节点层级、空间成员：`lark-wiki`。
- 普通文件上传下载、PPTX 导入导出：`lark-drive`。
- Docx 正文：`lark-doc`；文档内独立画板：`lark-whiteboard`。
