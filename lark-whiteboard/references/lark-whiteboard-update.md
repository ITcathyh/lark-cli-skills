# whiteboard +update（更新画板）

> **前置条件：** 先阅读 [`../../lark-shared/SKILL.md`](../../lark-shared/SKILL.md) 了解认证、全局参数和安全规则。

`raw` 格式是飞书 OpenAPI 原生画板节点 JSON，由 whiteboard-cli `--to openapi` 或 `+export --output-type raw --output <file>` 产出，不手写。各格式的选择见 [§ 渲染 & 写入画板](lark-whiteboard-workflow.md#渲染--写入画板)。

`--idempotent-token`：至少 10 个字符。同一次逻辑更新只生成一次，重试时须原样复用，切勿每次重试重新生成，否则会重复写入。

## 示例

### 使用 Mermaid 代码更新画板（从文件读取）

```bash
# 编写 Mermaid 代码
cat > diagram.mmd << 'EOF'
graph TD
    A[开始] --> B{判断}
    B -->|是| C[处理]
    B -->|否| D[结束]
    C --> D
EOF

# 从文件读取并更新
lark-cli whiteboard +update \
  --whiteboard-token <画板Token> \
  --input_format mermaid \
  --source @./diagram.mmd \
  --overwrite --as user
```

### 使用 whiteboard-cli 生成 OpenAPI 格式并写入画板

```bash
# 使用 whiteboard-cli 生成 OpenAPI 格式并通过管道传递
npx -y @larksuite/whiteboard-cli@^0.2.13 -i <产物文件> --to openapi --format json \
  | lark-cli whiteboard +update \
    --whiteboard-token <画板Token> \
    --source - --input_format raw \
    --idempotent-token <10+字符唯一串> \
    --as user
```
