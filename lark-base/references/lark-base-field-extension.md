# base field-extension

字段插件用于扩展基础字段能力，当同行其他单元格更新时，触发 LLM 推理生成新单元格。当前公开支持的插件 ID 只有 `builtin_llm_completion`，已确认可用于文本、单选、数字字段，让目标字段基于 prompt 和字段引用生成内容，并可手动触发该字段的单元格异步更新任务。

## 适用范围

字段插件只能建立在已有字段上，不能创建列 schema。新建字段仍使用 `+field-create`；修改字段类型、选项、名称等 schema 属性仍使用 `+field-update`。目标 Field 是承载插件输出的字段，不是 prompt 中被引用的输入字段。

## 命令

- `+field-extension-get` 读取当前配置；`current_extension=null` 表示未配置、无法识别或存量配置无法转换。
- `+field-extension-update --json` 安装、更新或清空配置：安装或更新时传 `extension_id=builtin_llm_completion` 和 `inputs.prompt`；清空时传 `{}`。
- `+field-extension-update-cells` 发起异步生成任务，只返回任务 ID，不直接返回生成结果；结果需稍后用记录读取命令查看目标字段。

## JSON 结构

### 通用结构

`+field-extension-update --json` 的顶层结构是字段插件配置 envelope。不同 `extension_id` 对应不同的 `inputs` 结构；不要把某个插件的 `inputs` 当成所有字段插件的固定结构。

| 字段 | 类型 | 说明 |
|---|---|---|
| `extension_id` | string | 插件 ID。当前公开只支持 `builtin_llm_completion` |
| `inputs` | object | 插件配置对象，结构由 `extension_id` 决定 |

### `builtin_llm_completion`

当前 `builtin_llm_completion` 用于让已有字段根据 prompt 生成内容。它的 `inputs` 结构如下：

| 字段 | 类型 | 说明 |
|---|---|---|
| `inputs.prompt` | PromptSegment[] | 有序 prompt 片段数组 |
| `prompt[].type` | string | `text` 或 `field_ref` |
| `prompt[].text` | string | `type=text` 时必填 |
| `prompt[].field` | string | `type=field_ref` 时必填，可传当前表的字段 ID 或字段名 |

`field_ref` 只能引用当前表中的其他字段，不能引用目标字段自身；附件字段和其他不支持字段不要作为引用字段。

## 更新单元格

这是异步生成任务，响应只表示任务已创建。

`--type column` 不传 `--view-id` 时后端使用目标表首视图。

`--type row` 不要传 `--view-id`；`--type column` 不要传 `--record-id`。

响应只返回：

```json
{
  "task_id": "<task_id>"
}
```

## 返回重点

读取和写配置都返回 `current_extension`：

- 已配置并可识别时，`current_extension.extension_id` 表示插件 ID，`current_extension.inputs` 是该插件对应的配置对象。
- 未配置或当前无法识别时，`current_extension` 为 `null`。

## 权限和风险

- `+field-extension-get`：权限 `base:field:read`。
- `+field-extension-update`：权限 `base:field:update`，会改变目标字段的自动生成配置。
- `+field-extension-update-cells`：权限 `base:record:update`，会触发目标字段单元格异步写回。
- 用户需要具备管理目标表或目标字段插件的权限才能触发更新任务。

## 注意事项

- 目标字段类型当前已确认支持文本、单选、数字。
- 写入插件配置后，自动更新会强制开启；当前不提供关闭自动更新的参数。
- 读取接口中的 `field_ref.field` 通常返回字段名称；字段名称不可用时可能返回字段 ID。
- `+field-extension-update` 不返回 `input_schemas`。
- `+field-extension-update-cells --type column` 会对所选视图中所有可见记录触发 AI 生成任务，单元格越多耗时越久；`--type row` 只处理显式传入的 `--record-id`。
