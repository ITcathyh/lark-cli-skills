# SVG 路径

写入后画板的 svg-parser 把 SVG 解析成画板节点。文字用 `<text>`（不是 `<path>`），容器宽度留够——画板按 CJK ≈ 1em / Latin ≈ 0.6em 重排。

## 渲染审查

```
渲染     npx -y @larksuite/whiteboard-cli@^0.2.13 -i <dir>/diagram.svg -o <dir>/diagram.png -f svg
检查     npx -y @larksuite/whiteboard-cli@^0.2.13 -i <dir>/diagram.svg -f svg --check
导出     npx -y @larksuite/whiteboard-cli@^0.2.13 -i <dir>/diagram.svg -f svg --to openapi --format json > <dir>/diagram.json
```

`--check` 检测 `text-overflow` 和 `node-overlap`，不渲染。

## 画板怎么处理 SVG

画板的 svg-parser 把可识别元素转成可编辑节点，其余降级为内嵌图片（能正常显示，但不可编辑）。

以下为 whiteboard-cli 0.2.13 `-f svg --to openapi` 本地转换的实测结果；`+update --input_format svg` 由服务端解析，结果可能不同（未本地验证）。

| SVG 写法 | 转换结果 |
|---|---|
| `<rect>` / `<circle>` / `<ellipse>`、`<use>` 引用 `<symbol>`、只含直线段的闭合矩形 `<path>` | 可编辑形状 |
| `<polygon>`、闭合三角形 / 曲线 `<path>` | 内嵌 svg 图片，不可编辑 |
| `<line>` / `<polyline>` / 不闭合的 `<path>` | 原生连线：直线 / 直角折线 / 曲线；带 `marker-end="url(#id)"`（`<defs><marker>`）时终点有箭头，不带则无箭头 |
| `<text>` / `<tspan>` | 文本节点，画板硬编码 Noto Sans SC；**文字必须用 `<text>`** |
| `<g>` / `<a>` | 分组（子元素挂到 group 下） |
| `translate` / `rotate` / `scale`，以及只含平移、缩放、旋转的 `matrix(...)` | 可编辑形状，旋转写入节点 `angle`；`skewX` / `skewY` 和含剪切的 `matrix(...)` 降级为图片 |
| `<linearGradient>` / `<radialGradient>`（`fill="url(#id)"`，载体为可编辑形状） | 形状上的渐变填充；载体是 `<polygon>` 时整体仍是图片。需要至少 2 个 `<stop>`，`gradientUnits` 只支持默认的 `objectBoundingBox` |
| `<feDropShadow>` 阴影 | 形状保留，阴影丢失 |
| `<feGaussianBlur in="SourceAlpha">` + `<feOffset>` + `<feFlood>` + `<feComposite>` + `<feMerge>` 阴影链 | 整个元素降级为图片 |

> [!IMPORTANT]
> ⚠️ **不支持的装饰特性**

- `<pattern>` / `<clipPath>` / `<mask>` / 非阴影用途的 `<filter>` (blur / hue-rotate / 复合合成 / `flood-color=url(...)` / 多个 `<feDropShadow>` 等) → 画板不支持，会导致画板渲染问题
- 渐变边界：`gradientUnits="userSpaceOnUse"` / `spreadMethod="reflect|repeat"` / stops 少于 2 个 / 复杂 `gradientTransform` 会变成不可编辑图片, 视觉正确但失去可编辑性
