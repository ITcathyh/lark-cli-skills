---
name: make-a-deck
metadata:
  display-names:
    zh-CN: 幻灯片制作
    en-US: Slide Deck
description: 当用户要求制作演示文稿 / PPT / PPTX / pitch deck / slides / keynote / 路演材料时使用——即供演讲者现场演示、固定画幅 16:9 的自包含 HTML deck。
---

# Make a deck

演示 deck 是一个自包含的 HTML 单页，基于 `starter-components/deck-stage.js`。

## deck-stage 组件

把 `deck-stage.js` 拷进仓库，用 `<script src="deck-stage.js"></script>` 加载（vanilla JS，不是 JSX）。deck 写成 `<deck-stage width="1920" height="1080">`，每张幻灯片是一个直接子元素 `<section data-label="…">`。组件负责 letterbox 缩放、键盘 + 触控翻页、缩略图栏、移动端浏览、print-to-PDF（每页一张），并自动给每页打 `data-screen-label`（1 起始）与 `data-miaoda-validate` 标记。完整行为与事件（`slidechange`、`deckchange`）见其文件头部。

- deck-stage 会对每个 slotted 子元素做绝对定位——不要在幻灯片 `<section>` 上自行设置 position/inset/width/height。
- 当前页位置由宿主保存在自己的 URL 里，deck 本身不做持久化。
- 校验：`data-miaoda-validate="no_overflowing_text,no_overlapping_text,slide_sized_text"` 会检查文字溢出、重叠和字号；1920×1080 下小于 24px 的字号会被校验器报错。

## 静态 HTML 才能被直接编辑

幻灯片正文是 `<deck-stage>` 内的纯标记时，用户可以在编辑模式下直接点击标题或段落修改，编辑器会把改动 splice 回源文件；通过 `<script type="text/babel">`、React 组件或遍历 JS 数组渲染的内容走不了这条直编路径，每次修改都要绕回对话。因此：

- 文本、布局、背景、图片、图表（静态 SVG 或纯 CSS，如柱高用 `height`、折线 / 扇形用内联 `<svg>`）写成字面元素；只有静态标记表达不了的行为（交互式图表、实时 demo、真实状态管理）才用 babel/React 或额外 `<script>`。
- `tweaks-panel.jsx` 是幻灯片旁边的控制面板而非幻灯片内容，它的 `<script type="text/babel">` 不影响静态幻灯片的直编。
- 每段文字放在自己的叶子元素中（把 "Revenue" 放在 `<h2>` 内单独的 `<span>` 里，而不是 `<h2>Revenue <span class="sub">2025</span></h2>` 这样文本与子元素混在同一父节点）。
- 重复结构逐一写出而非从数组生成（三条 `<li>` 直接写在标记里），这样改第二条不影响第一条。
- 字号、间距用 `<style>` 中的 CSS custom properties 定义（而非 JS 常量），标记仍是静态 HTML，Tweaks 滑块也可绑定同一变量。

## 入场动画契约

- 动画门控在 `[data-deck-active]` 与 `prefers-reduced-motion: no-preference` 上：组件只在当前激活页的 `<section>` 元素本身上维护 `data-deck-active`，翻页即触发；需要 JS 编排时监听 `slidechange` 事件。
- 后代形式 `[data-deck-active] .fade-up` 天然只命中当前页。确需按页限定时，属性和页类在同一个元素上，必须连写：`section.s1[data-deck-active] h1` 有效；`[data-deck-active] .s1 h1` 永远匹配不到，该页动画全部失效。
- 基础样式写**可见的最终态**，隐藏态只放在 `@keyframes` 的 `from`：缩略图栏、打印和 reduced-motion 只渲染静态基础态、不播动画，基础规则上的 `opacity: 0` 会让这些场景显示空白。
- 分步揭示：delay 作为内联变量放在元素上、规则里统一引用——`<div class="card-in" style="--d:.15s">` + `animation: fadeUp .5s both; animation-delay: var(--d, 0s)`。`both` 不可省：省掉时带 delay 的元素会先以终态闪现、再跳回隐藏重播。
