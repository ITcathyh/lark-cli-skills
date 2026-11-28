---
name: interactive-prototype
metadata:
  display-names:
    zh-CN: 交互原型
    en-US: Interactive Prototype
description: 可交互原型：像真实应用一样直接运行的高保真交互 demo（working app with real interactions）。触发词：可交互原型, 交互原型, 点击原型, interactive prototype, working app, 产品 demo, 工单系统, 管理后台, 看板工具, 多页面应用
available-agents:
  - CreativeDesign
---

# 交互原型

可交互原型直接作为应用界面运行，不包在 `design-canvas.jsx`、`<DCArtboard>` 或任何平移/缩放画布外壳里；多个变体用页内导航、Tabs、路由、开关或 Tweaks 承载。

## 多页面与路由

多页面原型按普通 MPA 做：一个页面一个 HTML 文件，入口固定为项目根目录的 `index.html`，页面间用相对路径的普通链接跳转（`<a href="detail.html">`）。锁定版本的 CDN 清单里没有 router 库，也不用 `type="module"` 模拟 SPA 路由。共享组件和样式拆成独立的 `.jsx` / `.css` 文件由各页面分别引入；跨页面状态可放 localStorage，页面间传参用 URL query。
