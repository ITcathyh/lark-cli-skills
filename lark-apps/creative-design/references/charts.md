---
name: charts
metadata:
  display-names:
    zh-CN: 图表
    en-US: Charts
description: "基于 ECharts 的数据可视化，用于浏览器直出 HTML。当需要创建图表、仪表盘或数据可视化时使用。触发词：chart, ECharts, 图表, 可视化, visualization, 饼图, 柱状图, 折线图, 数据图表, 甘特图, 热力图, 数据展示, dashboard, 仪表盘, 数据看板"
available-agents:
  - CreativeDesign
---

# 图表

## 加载 ECharts

```html
<script src="https://sf3-scmcdn-cn.feishucdn.com/obj/feishu-static/miaoda/coding-unpkg-sdk/echarts@5.6.0/dist/echarts.min.js" crossorigin="anonymous"></script>
```

`echarts` 通过 `window.echarts` 全局可用，无需 import。渐变：`new echarts.graphic.LinearGradient(0, 0, 0, 1, [...colorStops])`。锁定版本的 CDN 清单里没有 echarts-for-react。

## 挂载——纯 HTML

```html
<div id="chart" style="width:100%;min-height:300px"></div>
<script>
  const chart = echarts.init(document.getElementById('chart'));
  chart.setOption({ /* ... */ });
  window.addEventListener('resize', () => chart.resize());
</script>
```

## 挂载——React 封装

```jsx
function EChart({ option, style }) {
  const ref = React.useRef(null);
  React.useEffect(() => {
    const chart = echarts.init(ref.current);
    chart.setOption(option);
    const onResize = () => chart.resize();
    window.addEventListener('resize', onResize);
    return () => { chart.dispose(); window.removeEventListener('resize', onResize); };
  }, [option]);
  return <div ref={ref} style={{ width: '100%', minHeight: 300, ...style }} />;
}
Object.assign(window, { EChart });
```

用法：`<EChart option={option} style={{ height: 400 }} />`

## 已知渲染问题

以下来自实际出现过的 ECharts 渲染问题。

| 问题 | 处理 |
|---|---|
| hsl / hsla / rgb / rgba 颜色下 hover 透明度出错 | 只用 Hex（`#1890ff`） |
| 容器无高度时图表不渲染 | 容器给明确高度或 `min-height` |
| `label.formatter` 用字符串模板 | 改用回调：`formatter: (params) => ...` |
| legend / visualMap 与图表重叠 | legend: `{ type: 'scroll', bottom: 0 }`；`grid.bottom ≥ '20%'` |
| Heatmap 无 `visualMap` 不着色 | 必须添加；与 x 轴标签并存时 `grid.bottom ≥ '25%'` |
| Sankey 存在环形链接会报错 | 链接必须构成 DAG |
| Funnel label 被隐藏或位置不在内部 | `label: { show: true, position: 'inside' }` |
| Pie 外部引导线标签（`position: 'outside'`）易重叠 / 裁切 | 用 inside 标签、图例或环形图中心标注 |
