# 提及用户 (@用户 / mentionUser)

适用于：文本节点内需要 @ 某个飞书用户（如"负责人：@张三"、"@李四 请跟进"）。mention 不是独立节点，而是文本节点富文本中的一段 run，可与普通文字混排。

**版本要求**：`mentionUserId` 需要 whiteboard-cli 0.2.14-alpha.1 及以上（`npx -y @larksuite/whiteboard-cli@0.2.14-alpha.1`）。`@^0.2.13` 解析到的 0.2.13 不识别该字段，会静默忽略，画板上只剩 `content` 里的 `"*"`。

## 取值来源

- 本页只讲 @用户（mentionUser）。@文档（mentionDoc）暂不支持。
- `mentionUserId` 必须是**真实的飞书用户 open_id**（形如 `ou_xxxxxxxx`），假 id 会写入失败或 @ 到错误的人。用户只给出姓名时，用 `lark-contact` skill 解析成 open_id。

## Content 约束（关键）

- 带 `mentionUserId` 的 run，其 `content` **必须非空**，约定填 `"*"`（单字符占位）。
  - 原因：转换按字符占位来引用样式；`content` 为空串时 0.2.14-alpha.1 校验报错，不产出 @用户元素。
- `content` 的字面内容**不会显示**：画板上显示的是按 open_id 反查到的用户名，不是 `content` 的文字。因此不要把用户名写进 `content`，填单个 `"*"` 即可。
- 一个 run 只能是一种类型：`mentionUserId` 与 `hyperlink` **互斥**，不能同时出现在同一个 run（校验会报错）。需要"链接 + @用户"时拆成两个 run。

## 骨架示例

`text` 用 `WBTextRun[]`，把 @用户 拆成独立 run（`content: "*"` + `mentionUserId`），前后再接普通文字 run：

```json
{
  "type": "text",
  "width": "fit-content",
  "height": "fit-content",
  "text": [
    { "content": "负责人：", "fontSize": 14 },
    { "content": "*", "mentionUserId": "ou_xxxxxxxxxxxxxxxx", "fontSize": 14 },
    { "content": " 请本周内跟进", "fontSize": 14 }
  ]
}
```

写入画板走标准 DSL 路径（`npx -y @larksuite/whiteboard-cli@0.2.14-alpha.1 -i diagram.json --to openapi --format json | lark-cli whiteboard +update ... --input_format raw`），无需手写 raw JSON。
