# `docs +script`

本地运行，不写文档。`parse` 可单独使用；`init-draft` 只是为 `parse` 预存一份决策基线的可选步骤，`docs +create` / `+update` 不依赖它。

## 脚本列表

| `--command` | 用途 |
|-|-|
| `init-draft` | 创建带 Presentation Decision 基线的独占工作区，并预留尚不存在的 XML 路径。 |
| `parse` | 解析本地或在线文档，返回画像并检查决策与资源。 |

## Presentation Decision

`--presentation-decision` 是单个 JSON 对象，`init-draft` 必填，`parse` 可选。CLI 只用它校验两类约束，其余字段只作描述：

```json
{
  "word_count": {"min": 1800, "max": 2200},
  "visual_plan": {"blocks": [{"type": "whiteboard", "min_count": 1}]}
}
```

- `audience`、`reader_task`、`genre_contract`、`adapter`、`presentation_mode`、`visual_plan.reason` 和每个 block 的 `purpose` 是可选描述信息，可省略、为空字符串或 `null`；不参与通过/失败判定。无可量化约束时传 `{}`。
- `visual_plan`、`visual_plan.blocks`、每项的 `type` 和 `min_count` 都可省略或为 `null`，表示未设置。`blocks` 写 `[]` 也表示无数量约束；条目缺少 `type` 或 `min_count` 时，不启用该条数量校验。
- 显式填写的字段仍须合法：`visual_plan` 为对象，`blocks` 为数组，`type` 为支持的块类型，`min_count` 为正整数。空字符串类型、未知块类型、零/负数或非整数数量会报错，即使另一字段缺失也一样。仅 `type` 与 `min_count` 都有效的条目参与数量检查；启用的条目不能重复声明同一类型。兼容的 `list` 约束按 `<ul>` 与 `<ol>` 的合计数量检查。
- `word_count` 填 `{min,max}`；未指定的一侧写 `null`，至少一侧为正整数，且 `min <= max`。没有字数要求时省略整个字段。

## `init-draft`

```bash
lark-cli docs +script --command init-draft --presentation-decision '<JSON>' --format json
```

- 返回 `data.cwd`（本次文件操作的绝对工作目录）、`data.workspace`（相对工作区，形如 `draft_<8位十六进制字符>_folder`）、`data.draft_path`（相对 XML 路径，已含工作区前缀）和操作提示 `data.tip`。
- 工作区及其中的 `.presentation-decision.json` 已创建，`draft_path` 指向的 XML 尚不存在，直接写入 `<cwd>/<draft_path>`。

## `parse`

```bash
lark-cli docs +script --command parse --content "@./document.xml" --format json
```

- `--content` 与 `--doc` 互斥；`--doc` 需要 `docx:document:readonly`，`--content` 不调用 OpenAPI。
- `--content "@./<init-draft 返回的 draft_path>"` 时自动加载保存的决策；显式 `--presentation-decision` 优先。加载了决策时会预检草稿中的资源（如远程图片）。
- 缺失的约束不检查，显式填写但非法的值报错，合法且完整的约束参与检查。`passed` 只表示本次启用的检查通过，不代表未声明的要求已满足。
- 返回 `data.assessment.status`、`data.profile` 和按需出现的 `data.diagnostics[]`；profile 包含 `word_count`、`char_count`、`block_count` 和 `blocks[]`。顶层 `ok` 只表示命令是否成功执行。画像、决策或资源预检未通过时，命令仍以 `ok:true` 和退出码 0 返回，但 `assessment.status` 为 `failed`；每条 diagnostic 提供 `severity`、稳定 `code`、`msg`、可选 `expected` / `actual` 和 `suggested`。同一原因失败的远程图片合并为一条 diagnostic，并在 `image_indices[]` 中列出图片序号。
- `parse` 会在内存中修复常见的 XML 格式错误，不是 XML/SDK schema validator；`passed` 且无 warning 也不保证服务端接受，以 `docs +create` / `+update` 的返回为准。
