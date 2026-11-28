# slides +xml-get（读取演示文稿 XML）

读取全文或单页 XML。全文验证优先将结果保存到本地文件；局部编辑可读取单页 XML，从顶层块的 `id` 属性取得 `+replace-slide` 所需的 `block_id`。

`--slide-id` 与 `--slide-number` 互斥，且都不能与 `--remove-attr-id` 一起使用；`--remove-attr-id` 仅全文读取可用。`--raw` 不能与非 JSON `--format` 一起使用。

## 示例

```bash
# 读取全文并保存，用于创建后验证
lark-cli slides +xml-get --as user \
  --presentation "$PRES_ID" \
  --output readback.xml

# 读取单页以获取 block_id
lark-cli slides +xml-get --as user \
  --presentation "$PRES_ID" --slide-id "$SID" --raw
```

JSON 输出中，全文 XML 位于 `.data.xml_presentation.content`，单页 XML 位于 `.data.slide.content`；二者的 `.data.revision_id` 都可用于后续写操作。

相关命令：

- [slides +replace-slide](lark-slides-replace-slide.md) — 块级替换 / 插入
- [slides +update-slide](lark-slides-update-slide.md) — 整页覆盖
