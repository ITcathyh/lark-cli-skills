---
name: creative-design
description: 妙搭创意模式 HTML 产物：设计稿、原型、线框图、HTML deck、动画与可视化报告。仅在已选择妙搭平台的创意设计分支使用；不路由普通开发或通用 PPT/HTML 制作。
---

本文件是 `lark-apps` 的创意设计分支。应用定位与类型选择见 [`lark-apps`](../SKILL.md)；已有应用直接在对应仓库迭代，不因新一轮设计另建应用。

## 目录结构

路径均相对于本文件所在目录：

- `references/<name>.md` — 媒介专属参考（见文末「媒介参考」）。
- `references/aily.md` — 在 Aily 中运行时的工具差异。
- `starter-components/` — 现成的 HTML/JS/JSX 脚手架，见下文「Starter Components」。
- `assets/index.html` — React + Babel 的 HTML 起步模板（锁定版本 script 标签 + `#root` 挂载点）。

## 仓库与发布

- 一个创意模式应用 = 一个 Git 仓库：新应用 `+create --app-type html` → `+init --dir <任务目录>`（`+init` 会 clone 远端并 checkout `sprint/default`，无需 `git init`）；已有应用在其仓库（含 `.spark/meta.json`）内迭代。
- buildless，源码即产物；HTML 入口为仓库根目录的 `index.html`，模板无 `src/` 目录。
- 发布：git commit → `git push origin sprint/default` → `+release-create`（不传 `--apply-reason`）→ `+release-get` 到 `finished` 取 `online_url`，见 [`本地开发：改完代码后部署上线`](../references/lark-apps-local-dev.md#改完代码后部署上线)。
- 图片、字体、音视频等资源先 `+file-upload` 再引用其返回地址（见 [`lark-apps`](../SKILL.md)「平台资源与应用源码边界」）。

## 呈现外壳

- `starter-components/design-canvas.jsx` 把多个静态方案铺在可平移 / 缩放的画布上；artboard 是静态设计帧（画布接管拖拽重排、平移缩放），不适合承载可交互原型。
- 可交互原型直接作为应用界面运行，变体用页内开关、路由、Tabs 或 Tweaks 承载。

## 编辑器与宿主约束

- **可直接编辑的 HTML**：显式闭合每个非空（non-void）元素（写 `<p>…</p>`，不依赖隐式闭合），每个属性值都用双引号，不自闭合非空元素（写 `<div></div>`，而非 `<div/>`）；否则编辑器的直接编辑会出错。
- **flex/grid + `gap` 排布兄弟元素**：编辑器的拖拽重排、删除、复制作用在元素上；靠源码空白或逐元素 margin 分隔的 inline/inline-block 兄弟元素依赖空白文本节点，在这类编辑下会错位。句子内夹带的 `<a>`/`<strong>`/`<em>` 不受影响。
- **不用 `scrollIntoView`**：它可能搞乱宿主中的应用，改用其他 DOM 滚动方法。
- **字体**：Google Fonts / web 字体从自托管镜像 `https://miaoda.feishu.cn/fonts/css2` 加载（`fonts.googleapis.com` / `fonts.gstatic.com` 在部分地区慢或连不上）。镜像是 Google Fonts `css2` 端点的直接替代，查询语法一致（`?family=Inter:wght@400;600&display=swap`，多字族重复 `family=`），返回的 `@font-face` 也指向自托管 CDN：`<link rel="stylesheet" href="https://miaoda.feishu.cn/fonts/css2?family=…&display=swap">`。

### 评论锚点

某些源元素带有 `data-comment-anchor="…"` 属性，它把用户的评审评论钉在该元素上。编辑时把该属性保留在语义等价的元素上——重构结构时随元素移动，文本／样式编辑中保留，仅在彻底删除该元素时丢弃。不发明新值，也不复制到其他元素。

### 屏幕标签

代表幻灯片和高层级屏幕的元素上的 `[data-screen-label]` 属性用于定位用户评论针对的是哪一页 / 哪一屏。标签 1 起始：用户说"slide 5"指标签"05"的那一页，即数组下标 `[4]`。

## React + Babel（浏览器内 JSX）

浏览器内 JSX（无构建步骤，Babel 运行时转译）必须使用下面锁定版本的确切 script 标签，不能用未锁定版本（例如 react@18）。`assets/index.html` 已带好这三个标签和 `#root` 挂载点，可直接拷贝起步。

```html
<script src="https://sf3-scmcdn-cn.feishucdn.com/obj/feishu-static/miaoda/coding-unpkg-sdk/react@18.3.1/umd/react.development.js" crossorigin="anonymous"></script>
<script src="https://sf3-scmcdn-cn.feishucdn.com/obj/feishu-static/miaoda/coding-unpkg-sdk/react-dom@18.3.1/umd/react-dom.development.js" crossorigin="anonymous"></script>
<script src="https://sf3-scmcdn-cn.feishucdn.com/obj/feishu-static/miaoda/coding-unpkg-sdk/@babel/standalone@7.29.0/babel.min.js" crossorigin="anonymous"></script>
```

### 脚本导入
`.jsx` 文件必须用 `<script type="text/babel" src="xxx.jsx"></script>`——省略 type 属性会让浏览器把 JSX 当作纯 JS 解析而抛语法错误。纯 `.js` 文件用普通 `<script src="xxx.js"></script>`。`type="module"` 的脚本导入可能出问题。

**加载顺序**：`@babel/standalone` 用异步 XHR 拉取外部 `<script type="text/babel" src="...">` 文件，但保证按 DOM 顺序执行。内联脚本（无 `src`）会立即就绪，排在前面时其副作用（例如 React 的 `useEffect`）可能在后面的外部脚本加载之前就触发；外部脚本需放在依赖它们的内联脚本之前。

### 跨文件作用域
每个 `<script type="text/babel">` 在转译后都有自己独立的作用域。要在文件间共享组件，在组件文件末尾把它们导出到 `window`：

```js
// 在 components.jsx 末尾：
Object.assign(window, {
  Terminal, Line, Spacer,
  // ... 所有需要共享的组件
});
```

### 样式对象命名
多个组件文件都在全局作用域定义 `const styles = { ... }` 会冲突；按组件名取唯一的名字（如 `const terminalStyles = { ... }`）或用内联样式。

## Starter Components（起始组件）
`starter-components/` 下的脚手架，每个文件顶部都带有自己的用法说明（`BEGIN USAGE` 段）。使用方式：拷进任务目录（`cp <本 skill 所在目录>/starter-components/<file> .`——cwd 不是 skill 目录，要用 skill 目录的实际路径）。

- `design-canvas.jsx` — 可平移／缩放的画布，artboard 可重排、可全屏聚焦。
- `deck-stage.js` — 幻灯片 deck 外壳（见 [Make a deck](references/make-a-deck.md)）。
- `ios-frame.jsx` / `android-frame.jsx` — 带状态栏和键盘的设备边框。
- `tweaks-panel.jsx` — 浮动的 Tweaks 面板＋表单控件（`useTweaks`、滑块、开关、单选、颜色 chips 等）。
- `macos-window.jsx` / `browser-window.jsx` — 桌面窗口外壳（chrome）。
- `animations.jsx` — 基于时间轴的动画引擎（Stage + Sprite + scrubber + Easing），见 [Animated video](references/animated-video.md)。

## Tweaks
宿主工具栏可开关 **Tweaks**——原型内部的页内控件面板。`tweaks-panel.jsx` 实现了宿主协议（`miaoda:tweaks:*` 消息）并提供 `useTweaks()` 与现成控件；`TWEAK_DEFAULTS` 的写法约束（内联在 HTML、`/*EDITMODE-BEGIN*/ … /*EDITMODE-END*/` 包裹的合法 JSON）见该文件头部，违反时用户调整的值不会持久化。

## 媒介参考
用户需求与下列媒介匹配时读取对应文件：

- **[Animated video](references/animated-video.md)** — 基于时间轴播放的动画视频、动效、产品演示动画。触发词：animation, video, motion, 动画, 视频, 动效, 产品演示, 演示动画, walkthrough
- **[Charts](references/charts.md)** — 基于 ECharts 的浏览器直出图表。触发词：chart, ECharts, 图表, 可视化, visualization, 饼图, 柱状图, 折线图, 数据图表, 甘特图, 热力图, 数据展示, dashboard, 仪表盘, 数据看板
- **[Interactive prototype](references/interactive-prototype.md)** — 像真实应用一样直接运行的交互 demo / 多页面原型。触发词：可交互原型, 交互原型, 点击原型, interactive prototype, working app, 产品 demo, 工单系统, 管理后台, 看板工具, 多页面应用
- **[Make a deck](references/make-a-deck.md)** — 幻灯片 deck / 演示文稿 / pitch deck / slides：供演讲者演示的自包含 HTML 单页（1920×1080，16:9），基于 `deck-stage.js`。
