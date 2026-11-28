# Lark Sheet Formula Verify（+formula-verify）

> **本文定位**：公式写入后的错误诊断。公式书写与 Excel→飞书迁移规则见 `references/lark-sheets-formula-translation.md`，写入命令见 `references/lark-sheets-write-cells.md` / `references/lark-sheets-batch-update.md`。普通公式扫 7 类运行错误与编译失败；AI 公式（`=AI(...)`）异步计算，用 `--ai-only` 读计算状态。

## 为什么需要自检

飞书表格已经实时算好结果，但"算出来"和"算对了"是两件事。常见缺口：

- 公式编译失败 → 单元格落成文本（写入类 shortcut 返回的 `formula_errors[]` 是**编译失败**信号）。
- 公式编译成功但**运行时错误**：`#REF!` / `#DIV/0!` / `#VALUE!` / `#NAME?` / `#NULL!` / `#NUM!` / `#N/A`——这一类只看 `formula_errors[]` 看不到，必须扫单元格值。

`+formula-verify` 把两路信号合并成一份统一 JSON：一次调用聚合公式错误清单 + 编译失败清单 + 每类错误的定位与样本，调用方可据此定位修复。`--exit-on-error` 在 `status=errors_found` 时返回非 0 退出码。`status='success'` 仅表示无编译/运行时错误，不判断字段映射、阈值、单位、口径或业务结果是否正确。

## 调用契约

返回核心字段：

- `status` ∈ `success` / `errors_found` / `partial`——**唯一可机读的健康度判据**。
- `total_errors` / `total_formulas` / `scanned_cells`——本次扫描规模指标。
- `has_more`——为 true 表示扫描被内部上限截断（详见后文「截断与续读」），未覆盖完整范围。
- `error_summary[<错误类型>]`——每类错误的 `count` / `locations[]` / `samples[].{address,formula,depends_on}`。
- `compile_errors[]`——合并最近一次写入留下的编译失败清单，与运行时错误并存时同时出现。
- `warning_message`——仅在 `has_more=true` 时出现，告知调用方需要缩小 `--range` / 拆 `--sheet-id` 续读。

## 状态语义

- `status='success'` → 扫描范围内无编译 / 运行时错误。
- `status='partial'` → 扫描被内部上限截断，仅已扫描部分有结论；缩小 `--range` 或拆 `--sheet-id` 续扫。
- `status='errors_found'` → `compile_errors[].reason` 给出编译失败原因（飞书函数名 / 范围语法 / 引用样式）；运行时错误按 `error_summary` 的 `samples[].formula` + `depends_on` 定位根因格（下游格的错误常由上游传染）。
- 编译失败的单元格此刻是文本不是公式，源数据变化后也不会再计算；"编译失败但运行时无报错"不是零错误。

## 截断与续读

后端有一个内部硬上限对总扫描单元格数做截断（不暴露给调用方），超过后立即返回 `has_more=true` + `warning_message`，`error_summary` / `compile_errors` 仅覆盖已扫描部分。处理路径：

- 关键输出区优先按 `--sheet-id` / `--sheet-name` 拆成多次调用。
- 同 sheet 内按 `--range` 切片（如先 `A1:Z200` 再 `AA1:AZ200`），逐块诊断。

## AI 公式校验（`--ai-only`）

飞书表格提供一个统一的 **`AI` 公式**（`=AI(prompt, [range])`，用自然语言驱动翻译 / 分类 / 情感分析 / 信息提取 / 总结 / 润色等，写法与清单见 `references/lark-sheets-formula-translation.md`）。AI 公式的写入与普通公式一致（复用 `+cells-set` / `set_cell_range`，无需特殊接口），但**计算是异步的**：写入后要等 AI 算完才有结果。普通的 `+formula-verify` 只扫本地单元格值（7 类 Excel 错误），看不到 AI 公式的计算状态；用 `+cells-get` 轮询拿到的只是当时的中间结果。

`--ai-only` 让 `+formula-verify` 只校验 AI 公式、跳过普通公式的 Excel 错误扫描，读 AI 公式的异步计算状态。

- **`--ai-only` 返回字段**（机读判据以这些为准，均为整数）：
  - `ai_formula_total`——后端返回的 AI 公式汇总计数，**不是本次写入的单元格条数**（同一批写入的多个 AI 公式可能只计为 1），`--range` 也不收窄它——**认返回里的单元格定位，不要拿它和本次预期条数做等值比对**。
  - `ai_formula_done`——已算出结果的条数。
  - `ai_formula_pending_count`——仍在后台计算（`pending`）的条数。
  - `ai_formula_failed_count`——失败 / 不支持的条数。
- **异步**：批量写入后部分公式仍为 `pending` 属于正常现象，飞书会在后台持续计算。
- **`--exit-on-error` 兼容**：`--ai-only --exit-on-error` 时，若 `ai_formula_failed_count > 0`，返回非 0 退出码，便于脚本 / CI 收敛。
- 可与 `--sheet-id` / `--sheet-name` / `--range` 共存，范围语义见下方「`--range` 语义」。
- **普通公式不要带 `--ai-only`**：带上会跳过 7 类 Excel 错误扫描，普通公式等于没验。

**`--range` 语义**：`--ai-only` 是只读操作、成本低，`--range` 可覆盖本次写入的全部 AI 公式区间；但它只透传给后端，AI-only 汇总不保证按它收窄，失败项要按返回的单元格定位核对是否落在本次写入区间内。区间过大触发截断（`has_more=true`）时按「截断与续读」拆 `--range` / `--sheet-id`。

**写入层损坏不计入 `failed`**：公式串在 shell / CSV / JSON 引号层被破坏时，单元格里落的是残缺字面量或 `#ERROR`（残缺括号如 `E2)`、半截函数名、全角括号），根本不算 AI 公式，不会体现在 `ai_formula_failed_count` 里；`+cells-get --include formula` 读种子格能看到实际落入的文本。修复是回到 `+cells-set` 用 `\"` 转义重写（写入范例见 `references/lark-sheets-formula-translation.md` 的 AI 公式章节）。`ai_formula_failed_count == 0` 后 pending 会在后台继续算完。

典型用法：

```bash
# 写入一批 AI 公式后，对整个写入区间校验计算状态
lark-cli sheets +formula-verify --url <表URL> --sheet-name <子表名> --range <整个写入区间> --ai-only
# 看 ai_formula_failed_count；pending 会在后台继续计算
```

## 常见陷阱

| 坑 | 应对 |
|---|---|
| 错误字符串本地化 | 后端按内部 `error_kind` / `compute_status` 字段识别错误类别，不走字符串匹配；调用方拿到的 7 类英文错误代码由后端统一规范输出，与 locale 无关。 |
| `formatted_value` 可能隐藏错误 | 某些条件格式 / 自定义数字格式会把 `#DIV/0!` 显示成空白。后端直接读 cell `error_kind`，不依赖 `formatted_value`，绕开此类被遮蔽。 |
| 把 `partial` 当全量健康 | `partial` 仅表示**已扫描部分**无错误，剩余区域未知；缩小 ranges 或按 sheet 拆分续扫。 |
| 编译失败 vs 运行时错误 | 同一份报告里 `compile_errors[]` 与 `error_summary` 并存。语义层先解决 `compile_errors[]`、再做运行时自检。 |
