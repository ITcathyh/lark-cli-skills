# IconPark 图标

IconPark 图标通过 `<icon>` 写入 slides XML，`iconType` 必须是本 skill 离线索引 [iconpark-index.json](iconpark-index.json) 中存在的值（约 3.7 万行，用脚本检索）；不存在时 `xml_lint.py` 报 `iconpark_unsupported_icon_type`。

## 检索

脚本位于 lark-slides skill 目录的 `scripts/` 下：

```bash
python3 <lark-slides-skill-dir>/scripts/iconpark_tool.py search --query "增长趋势" --limit 8
python3 <lark-slides-skill-dir>/scripts/iconpark_tool.py resolve --name chart-line
python3 <lark-slides-skill-dir>/scripts/iconpark_tool.py list-categories
```

`search` 返回 JSON 数组，每项包含 `iconType`、`category`、`name`、`tags`、`score`。把选中的 `iconType` 写入 XML，颜色由 `<fill><fillColor/>` 决定：

```xml
<icon iconType="iconpark/Charts/chart-line.svg" topLeftX="80" topLeftY="120" width="32" height="32">
  <fill>
    <fillColor color="rgba(37, 99, 235, 1)"/>
  </fill>
</icon>
```

## 常用 iconType

| 语义 | iconType |
|---|---|
| 设置/配置 | `iconpark/Base/setting.svg` |
| 目标 | `iconpark/Base/aiming.svg` |
| 增长趋势 | `iconpark/Charts/positive-dynamics.svg` |
| 折线趋势 | `iconpark/Charts/chart-line.svg` |
| 占比 | `iconpark/Charts/chart-proportion.svg` |
| 数据看板 | `iconpark/Charts/data-screen.svg` |
| 成功 | `iconpark/Character/check-one.svg` |
| 失败/风险 | `iconpark/Character/close-one.svg` |
| 团队/用户 | `iconpark/Peoples/peoples.svg` |
| 安全防护 | `iconpark/Safe/protect.svg` |
| 全球/市场 | `iconpark/Travel/world.svg` |
| 邮件/联系 | `iconpark/Office/envelope-one.svg` |
