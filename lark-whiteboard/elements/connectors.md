# 连线系统

## connector 必须放根 nodes 数组

```typescript
// 错误：connector 放在 frame children 里
{ type: 'frame', children: [
  { type: 'connector', ... }  // 会导致 Schema 报错或无法连线！
]}

// 正确：connector 放在根 nodes 数组
const doc: WBDocument = {
  version: 2,
  nodes: [
    { type: 'frame', id: 'box', ... },
    { type: 'connector', ... },  // 必须和顶层 frame 平级
  ],
};
```

---

## 默认值

- `lineShape` 省略时为 `'rightAngle'`（直角折线）。
- `lineColor` 省略时为 `#BBBFC4`。
- `endArrow` 省略时默认为 `'arrow'`（即连线末端默认带箭头）。
- `startArrow` 省略时默认为 `'none'`（即连线起始端默认无箭头）。

---

## lineShape 与自动绕线

- **`'polyline'`（圆角折线）/ `'rightAngle'`（直角折线）**：只指定 `from` 和 `to` 时，引擎自动规划路径并尝试避开障碍物；`fromAnchor` / `toAnchor` 也可省略，由引擎推断出线方向。
- **`'straight'`（直线）**：不受自动避障影响，线条保持笔直。画坐标轴、数轴等不允许弯曲的线时用它，否则附近的刻度文字会触发避障导致线条弯曲。
- **`'curve'`（曲线）**。
- **`waypoints`**：一旦提供，引擎严格按这些点走线，不再自动避障。
- **`label`**：连线中间的文字说明，位置由 `labelPosition`（0-1，默认 0.5）控制。

```typescript
// 自动绕线：仅指定节点 id
{ type: 'connector', connector: {
  from: 'a', to: 'b',
  lineShape: 'polyline', lineColor: '#000000', lineWidth: 2, endArrow: 'arrow' }}

// 精确坐标（做注解箭头）
{ type: 'connector', connector: {
  from: { x: 150, y: 200 }, to: 'b', toAnchor: 'left',
  lineShape: 'curve', lineColor: '#BBBFC4', lineWidth: 2,
  lineStyle: 'dashed', endArrow: 'triangle' }}

// 手动控制路径点 waypoints
{ type: 'connector', connector: {
  from: { x: 300, y: 140 }, to: { x: 300, y: 340 },
  waypoints: [{ x: 350, y: 140 }, { x: 350, y: 340 }],
  lineShape: 'polyline', lineColor: '#000000', lineWidth: 2, endArrow: 'arrow' }}

// 坐标轴/数轴
{ type: 'connector', connector: {
  from: { x: 100, y: 400 }, to: { x: 600, y: 400 },
  lineShape: 'straight', lineColor: '#000000', lineWidth: 2, endArrow: 'arrow' }}
```

---

## 锚点

锚点（top/right/bottom/left）表示连线从节点的哪个边出发，方向含义与 CSS border 四边相同。手动指定锚点时，必须与两个节点的实际相对位置匹配（目标在下方用 `fromAnchor: 'bottom'` + `toAnchor: 'top'`，目标在右侧用 `fromAnchor: 'right'` + `toAnchor: 'left'`），否则可能导致连线反向绕行。
