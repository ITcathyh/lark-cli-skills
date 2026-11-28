# lark-doc 画板处理指南

## 两个 Skill 的职责边界

- `lark-doc`：在 `docs +create` / `docs +update` 的 XML 中用 `<whiteboard>` 新建画板（可直接带 Mermaid / PlantUML / SVG 内容）。
- [`lark-whiteboard`](../../lark-whiteboard/SKILL.md)：查询、导出已有画板，以及按 token 写入已有或空白画板（`whiteboard +update`）。

## 在文档中插入画板

同一篇文档可以有多个画板，每个 `<whiteboard>` 是一块独立画板。思维导图、时序图、类图、饼图、甘特图可用 Mermaid；其他图表用 SVG。

```xml
<whiteboard type="mermaid">
    mermaid 代码...
</whiteboard>

<whiteboard type="svg">
    <svg viewBox="...">...</svg>
</whiteboard>
```

内容已在本地文件中时写成 `<whiteboard type="mermaid" path="@./diagram.mmd"></whiteboard>`、`<whiteboard type="svg" path="@./diagram.svg"></whiteboard>` 或 `<whiteboard type="plantuml" path="@./sequence.puml"></whiteboard>`；CLI 会在写入前读取文件并展开为内联内容。`<whiteboard type="blank">` 只建空白画板。

SVG 须完整自包含：包含 `<svg>` 根节点和 `viewBox`，不引用外部图片、脚本、远程资源。画板会把 SVG 解析成节点，可识别元素、文字重排、阴影 / 渐变支持范围和不支持的特性见 [`lark-whiteboard` SVG 规则](../../lark-whiteboard/routes/svg.md)。

## 写入后

`docs +create` / `docs +update` 返回的 `document.new_blocks[].block_token` 是新画板的 token。可导出预览图检查渲染：

```bash
lark-cli whiteboard +export \
  --whiteboard-token "wbcnxxxxxxxx" \
  --output-type preview \
  --output ./preview.png
```

## 更新已有画板

先用 `docs +fetch` 从 `<whiteboard token="...">` 取得画板 token，再按 [`lark-whiteboard`](../../lark-whiteboard/SKILL.md) 用 `whiteboard +update` 写入该 token；在文档中再插 `<whiteboard>` 会另建一块画板。
