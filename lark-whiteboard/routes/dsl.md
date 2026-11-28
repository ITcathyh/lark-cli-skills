# DSL 路径

DSL 是 whiteboard-cli 的 JSON 输入格式（`WBDocument`），画板是无限画布，节点可自由定位，flex 布局是可选增强。

## whiteboard-cli 命令

```bash
W="npx -y @larksuite/whiteboard-cli@^0.2.13"
$W -i diagram.json -o diagram.png        # 本地渲染 PNG 预览（PNG 不是写入画板的产物）
$W -i diagram.json --check               # 几何检查：text-overflow / node-overlap，不渲染
$W -i diagram.json -o diagram.png -l coords.json   # 额外输出每个带 id 节点的 absX/absY/width/height
$W --icons                               # 列出内置图标名，供 icon 节点使用

# 转换为 OpenAPI 格式并写入画板
$W -i diagram.json --to openapi --format json \
  | lark-cli whiteboard +update --whiteboard-token <board_token> \
      --source - --input_format raw --idempotent-token <时间戳+标识> --as user
```

需要几何计算（极坐标、按数值比例换算坐标等）时，可用脚本生成 diagram.json 再交给上面的命令。

## 模块索引

| 模块     | 文件                         | 说明                            |
| -------- |----------------------------| ------------------------------- |
| DSL 语法 | `elements/schema.md`       | 节点类型、属性、尺寸值          |
| 布局系统 | `elements/layout.md`     | Flex / Dagre / 绝对定位的引擎行为 |
| 连线系统 | `elements/connectors.md` | connector 写法、自动绕线、锚点  |
| 图片     | `elements/image.md`      | 图片上传与 media token          |
| @用户提及 | `scenes/mention.md`     | mentionUserId 写法与版本要求    |

## 关键约束速查

1. **含文字节点写固定 `height` 时，节点高度不随文字扩张** — 本地渲染中超出的文字溢出节点边界、压到相邻节点（画板端是否截断未验证）；`--check` 对 shape 报 `text-overflow`，对纯 text 节点不报。`'fit-content'` 会按文字撑开
2. **`fill-container` 仅在 flex 父容器中生效** — `layout: 'none'` 下退化为按内容宽度（无内容为 0）
3. **`layout: 'none'` 的容器必须有固定宽高** — 不要写成 `fit-content`
4. **connector 必须放在顶层 nodes 数组** — 不能嵌套在 frame children 里
5. **flex 容器内的 x/y 会被完全忽略** — 需要自由定位时用 `layout: 'none'`
6. **Dagre 子容器默认为不透明节点** — 需穿透时声明 `layout: "dagre"` + `layoutOptions: { isCluster: true }`
