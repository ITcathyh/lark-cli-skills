# XML 版式 lint（xml_lint.py）

`scripts/xml_lint.py` 离线检查 slide / presentation XML，不调用接口。脚本位于当前已加载 `lark-slides/SKILL.md` 的同级 `scripts/` 目录：

```bash
python3 "<lark-slides-skill-dir>/scripts/xml_lint.py" --input <presentation.xml>
```

它一次检查 XML/SXSD 合法性、元素越界、文本重叠、空白页、文本高度风险、整页内容稀疏和大卡片内容覆盖率。大卡片自身 `<content>` 的估算文本面积与卡片内平级元素一起参与覆盖率并集计算。所有坐标与文本面积都是静态估算，不等同于服务端渲染结果。

## 输出

- `summary.error_count` / `summary.warning_count`：error 与 warning 条数。
- `summary.release_ready`：无 error 时为 `true`。
- `summary.screenshot_review_required`：存在 warning 时为 `true`。
- `slides[].status`：逐页结果，取值 `blocked`（有 error）、`needs_screenshot_review`（仅 warning）、`passed`。
- 退出码：存在 `error` 时为 1；只有 `warning` 时仍输出 JSON 并退出 0。

每条 `error` / `warning` 都包含：

- `element_ids`：相关 XML 元素 ID；
- `rule`：规则 ID、名称、阈值和比较关系；
- `measurement`：越界量、交叠面积、覆盖率等实测值；
- `related_objects`：相关对象的类型、坐标框，以及指向当前输入 XML 节点的 XPath-like `xml_path`；
- `target`、`message`、`hint`：页码、语义说明和处理建议。

## 常见 code

| code | 含义 | 处理方式 |
|------|------|----------|
| `xml_not_well_formed` | XML 语法错误或文本未转义 | 修复标签闭合、属性引号、`&` / `<` / `>` 转义 |
| `sml_prefixed_tag` | SML 元素使用了命名空间前缀，如 `<ns0:slide>` 或 `<sml:shape>` | 使用 `<slide xmlns="https://www.larkoffice.com/sml/2.0">` 的默认命名空间，或使用无前缀标签 |
| `sxsd_unsupported_tag` | 使用了 SXSD 不支持的标签 | 按 lint `hint` 替换为受支持标签；常见如 `textbox -> <shape type="text">`、`image -> <img>` |
| `sxsd_unsupported_attr` | 支持的标签上使用了不支持的属性 | 按 lint `hint` 改为支持的属性；常见如 `x -> topLeftX`、`fontColor -> color` |
| `iconpark_unsupported_icon_type` | `<icon>` 使用了 `iconpark-index.json` 中不存在的 `iconType` | 按 lint `hint` 改为名单内的 `iconType`，或先用 `scripts/iconpark_tool.py` 搜索 |
| `icon_missing_fill_color` | `<icon>` 未设置 `<fill><fillColor color="..."/></fill>`（可见性规则，非 SXSD 必填） | 给 `<icon>` 添加显式非透明填充色，例如 `rgba(37, 99, 235, 1)` |
| `icon_transparent_fill_color` | `<icon>` 的 `fillColor` 是透明色 | 改成非透明颜色 |
| `bbox_overlap` | 文本元素的估算绘制区域明显重叠 | 拉开文本坐标、缩小文本框/字号，或改成明确的分栏/分组结构 |
| `*_out_of_canvas` | 元素边界超出页面画布 | 根据 `measurement.overflow` 移回画布或缩小尺寸 |
| `blank_slide` | 页面没有画布内可见内容 | 仅有空背景或空形状也算空白页 |
| `sparse_container_content` | 大卡片内容覆盖率低于阈值 | 按 `related_objects[].xml_path` 定位卡片；`element_id` 存在且唯一时也可按 ID 定位 |
| `sparse_slide_content` | 全页有效内容覆盖率偏低 | 可能是有意留白，可结合截图判断 |
