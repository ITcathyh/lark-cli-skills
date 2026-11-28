# 发送 Interactive 卡片

卡片 JSON 写法：根结构、`config` 与组件索引见 [`card-2.0-schema.md`](card-2.0-schema.md)，组件字段见 `components/<tag>.md`，颜色 / 图标枚举见 `resource/colors.md` / `resource/icons.md`。这些文档只覆盖 Card 2.0；1.0 结构没有本地文档。

## 结构硬约束

- Card 2.0 必须显式 `"schema": "2.0"`，否则按 1.0 解析。
- `form` 容器内按钮用 `form_action_type: "submit"`，不写 `behaviors`。
- `column_set` 的子节点只能是 `column`，不能直接放其他组件。
- `table` **只能放 body 根节点**，不能嵌套进 `column_set` / `interactive_container` 等容器。
- `collapsible_panel` 内**不能包含 `form`**；`interactive_container` 内**不能包含 `form`/`table`**。

## 发送与更新

```bash
# 发送到群聊
lark-cli im +messages-send --chat-id oc_xxx --msg-type interactive --content '<card_json>'

# 发送给指定用户（私聊）
lark-cli im +messages-send --user-id ou_xxx --msg-type interactive --content '<card_json>'

# 回复
lark-cli im +messages-reply --message-id om_xxx --msg-type interactive --content '<card_json>'

# 更新已发送的卡片：content 是卡片 JSON 序列化后的字符串
lark-cli im messages patch --message-id om_xxx --data '{"content":"<escaped_card_json>"}'
```

`messages patch` 只能更新 14 天内发送的 `interactive` 消息，`content` ≤ 30 KB（样式标签多时实际消息体比请求体大）。

**常见失败**

| 错误信息 | 原因与处理 |
|---|---|
| `there is an invalid user resource (at/person) in your card` | 卡片中 at/person 组件使用了无效的用户 ID；换成有效的 open_id / user_id 后重发 |

## 交互回调

**需显式配置 `behaviors: [{type:"callback"}]` 才会回调：**
- `button`（带 callback behavior）
- `checker` —— 未配置 behaviors 时仅本地勾选生效，不触发服务端回调
- `interactive_container` —— behaviors 为必填，支持 callback / open_url

**选中 / 输入即默认回调，无需显式 `behaviors`：**
- `select_static` / `multi_select_static` / `select_person` / `multi_select_person`
- `overflow` / `input` / `date_picker` / `picker_time` / `picker_datetime`

**form 提交统一回调（按钮用 `form_action_type: "submit"`，无需 behaviors）：**
- form 内所有表单组件的值通过 `form_value` 一次性回传

纯 `open_url` 跳转按钮在客户端本地跳转，不回调服务端。

监听回调、读取字段、更新卡片见 [`../lark-im-card-action-reply.md`](../lark-im-card-action-reply.md)。
