# Mermaid 路径

支持的图表类型见 [§ 渲染 & 写入画板](../references/lark-whiteboard-workflow.md#产物格式)。Mermaid 文件扩展名用 `.mmd` 或 `.md`，whiteboard-cli 据此识别输入类型（或用 `-f mermaid` 强制）。

```bash
# 本地渲染 PNG 预览（PNG 不是写入画板的产物）
npx -y @larksuite/whiteboard-cli@^0.2.13 -i diagram.mmd -o diagram.png

# 转换为 OpenAPI 格式并写入画板
npx -y @larksuite/whiteboard-cli@^0.2.13 -i diagram.mmd --to openapi --format json \
  | lark-cli whiteboard +update --whiteboard-token <board_token> \
      --source - --input_format raw --idempotent-token <时间戳+标识> --as user
```

也可以不经 whiteboard-cli，直接 `+update --input_format mermaid --source @diagram.mmd` 写入，区别见 [§ 写入画板](../references/lark-whiteboard-workflow.md#写入画板)。
