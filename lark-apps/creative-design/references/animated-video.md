---
name: animated-video
metadata:
  display-names:
    zh-CN: 动画视频
    en-US: Animated Video
description: Use when creating animated videos, motion graphics, product walkthroughs, or visual storytelling with timeline-based playback. 触发词：animation, video, motion, 动画, 视频, 动效, 产品演示, 演示动画, walkthrough
available-agents:
  - CreativeDesign
---

# Animated video

以 HTML 页面呈现的时间轴动画。

`starter-components/animations.jsx` 提供现成的时间轴引擎：`<Stage width height duration>`（自适应视口，带 scrubber、play/pause、←/→ seek、空格、0 复位，持久化播放位置；`poster` 指定缩略图冻结帧）、`<Sprite start end>` 按时间窗渲染子元素、`useTime()` / `useSprite()` hooks、`Easing` 库、`interpolate()` / `animate()` 补间，以及自带入场/出场的 `TextSprite` / `ImageSprite` / `RectSprite`。用法见其文件头部。它不够用时的锁定版本备选是 Popmotion：`https://sf3-scmcdn-cn.feishucdn.com/obj/feishu-static/miaoda/coding-unpkg-sdk/popmotion@11.0.5/dist/popmotion.min.js`。

- 需要元素在屏幕上的位置（如光标在元素间移动）时用 HTML refs 取位置。
- 设备 / 窗口外壳可复用 `starter-components/` 的 `ios-frame.jsx`、`android-frame.jsx`、`macos-window.jsx`、`browser-window.jsx`。
- 数据动画：计数器用 `animate()` / `interpolate()` 补间数值；图表变形可每帧插值数据数组重绘 SVG，或由 `useTime()` 驱动 ECharts `setOption`。

**评论时间戳**：`<Stage>` 不会自动更新 `data-screen-label`。要让用户评论带上时间点，需在 Stage 内组件里按秒写入视频根元素：`const t = useTime(); const sec = Math.floor(t); useEffect(() => { document.querySelector('.video-root')?.setAttribute('data-screen-label', sec + 's'); }, [sec]);`
