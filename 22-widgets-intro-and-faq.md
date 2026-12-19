> 🏠 [Wiki 首页](Home) / **核心板块图鉴** / `23 / 31`

# Lit 3 磁吸挂件、抛物线开屏与排障

> Lit 3 原生 Web Components 首页毛玻璃磁吸挂件、抛物线蓝点开屏幕布与综合排障。

📂 **领域**：核心板块图鉴 &nbsp;·&nbsp; 🏷️ **标签**：`#Lit` `#挂件` `#开屏动效` &nbsp;·&nbsp; ⏱️ **阅读**：约 6 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/22-widgets-intro-and-faq)

---

## 1. Lit 3 原生 Web Components 首页挂件与磁吸拖拽

首页右侧悬浮的玻璃小组件与左下角简介区全部位于 `src/islands/widgets/`。Quasar 选用极轻量的 **Lit 3** 编写标准 Web Components，并巧妙采用 **Light DOM 模式**（重写 `createRenderRoot() { this.innerHTML = ''; return this; }`），从而 100% 复用全局毛玻璃 `.glass-widget`、深浅色切换 `html.light-mode` 与降级样式，无需在 Shadow DOM 里重复打包 CSS。

### 1.1 `src/islands/widgets/` 全组件速查表

| 文件路径 | 自定义标签 / 组件 | 职责与核心特性 |
| :--- | :--- | :--- |
| `QuasarWeatherClock.ts` | `<quasar-weather-clock>` | Lit 3 实时 12 小时制时钟（`HH:MM:SS AM/PM`）与 4 时段动态问候语，组件卸载时在 `disconnectedCallback()` 自动清理 `setInterval`，零内存泄漏 |
| `WeatherWidget.astro` | `WeatherWidget` | 外层天气卡片（`#weather-widget-island`）。通过浏览器定位或回退定位调用 **BigDataCloud** 反向地理编码获取中文城市名，并调用 **Open-Meteo** 免费 API 拉取实时气温与未来 3 小时逐时预报（支持点击 `#relocate-btn` 重新定位） |
| `QuasarQuoteElement.ts` | `<quasar-quote-card>` | Lit 3 每日语录挂件（`#quote-widget-island`）。右上角带主题色呼吸球按钮（`#refresh-quote-btn`）：支持手动点击切换，同时监听呼吸球 CSS `@animationiteration`，**每呼吸 5 个周期（约 12 秒）自动轮播下一句** |
| `QuoteWidget.astro` | `QuoteWidget` | 服务端首屏预渲染第 1 条语录防白屏，再把 `SITE_CONFIG.quotes` 序列化写入 `data-quotes` 交由 Lit 接管 |
| `StudioWidget.astro` | `StudioWidget` | 右侧下方版权与特性徽标卡片，自动取当年年份，展示 `SITE_CONFIG.copyRight` 与 `redStar1` / `redStar2` / `redStar3` |
| `BioFooter.astro` | `BioFooter` | 首页左下角固定简介区，读取 `bioHeader`、`bioTitle`、`bioDesc` 并内嵌 `/privacy` 隐私政策入口 |
| `magnetic-drag.js` | `attachMagneticDrag()` | 基于按需加载的 GSAP `Draggable` + 离屏 Canvas 2D 实现的**磁吸拖拽粒子引擎** |

### 1.2 `magnetic-drag.js` 磁吸粒子力学与 `SITE_CONFIG` 定制

当你拖动首页的天气或语录玻璃卡片时：

- **磁吸回弹半径**：`SNAP_THRESHOLD = 220`（像素）。松手时若卡片中心距离原位 `< 220px`，自动以 `ease: 'back.out(1.2)'` 弹性吸回原位；拖出 `220px` 外则可自由停留在桌面任意角落。
- **圆角矩形边缘粒子流**：`getRoundedRectPoint()` 精确沿卡片的圆角周长采样，在回弹阈值内持续发射 `6 ~ 48` 颗主题色微光粒子（55% 贴边闪烁、45% 沿正弦曲线飞向原位归巢）；低性能模式下自动隐藏 Canvas 并将宽高清零。

在 `src/config.ts` 中即可一站式定制所有挂件文案：

```ts
export const SITE_CONFIG = {
  // 首页左下角个人简介
  bioHeader: 'Hello, Welcome to Quasar',
  bioTitle: '在星辰与代码之间，记录思考与生活',
  bioDesc: '基于 Astro v7 孤岛架构，融合 3D 生态地球、液态毛玻璃与原生 LaTeX 公式。',

  // 首页每日语录（支持 "句子——作者"、"句子|作者" 或纯句子三种格式）
  quotes: [
    '穿越逆境，直抵繁星。——Quasar',
    '保持热爱，奔赴山海。| 独立博客志',
    'Simplicity is the ultimate sophistication.——Leonardo da Vinci',
  ],

  // 按本地小时数自动切换：[5,12) morning、[12,18) afternoon、[18,23) evening、其余 night
  greetings: {
    morning: '早安，愿今天思路清澈 ☀️',
    afternoon: '午后好，来杯咖啡歇一歇 🌤️',
    evening: '晚上好，欢迎回到星空书房 🌙',
    night: '夜深了，早点休息 🌌',
  },

  // 右下角 StudioWidget 版权与三枚红星标签
  copyRight: 'Quasar Theme',
  redStar1: 'Islands Architecture',
  redStar2: '3D WebGL Earth',
  redStar3: 'Zero-Dependency PWA',
};
```

---

## 2. 抛物线蓝点开屏幕布（`src/islands/intro/` + `INTRO_CONFIG`）

首次进入站点时，黑色极简幕布上会出现你的品牌词，一颗主题色圆角方块从天而降，在三个字母之间完成优雅的**两段抛物线弹跳 + 字母弹性压缩回弹**，最终稳稳落定并放大 `450` 倍化作圆形幕布揭开首页 3D 地球。

### 2.1 架构与安全熔断机制

- **`Intro.astro`**：根据 `INTRO_CONFIG.enabled` 决定是否渲染 `#intro-container`；若当前会话已播放过（`window._introHasPlayed`）或处于降级模式（`perf-degraded`），内联脚本在首帧渲染前就立即 `display: none` 隐藏幕布。此外内置 **6000ms 安全兜底定时器**，万一外部网络导致动画脚本异常未启动，6 秒后自动撤幕并派发 `intro-reveal` 与 `intro-complete`，绝不黑屏卡死。
- **`IntroWord.astro`**：负责按字符拆解 `word`、计算三个落点索引、为命中 `stemIndex` 的小写 `'i'` **自动替换为无点土耳其字母 `'ı'`**（让蓝点完美化身字母 `i` 上方的那一点！）。
- **`engine.js`**：
  1. 蓝点从 `y: -400` 自由落体砸向 `bounce1Index`（`#letter-n1`），字母 `scaleY: 0.55, scaleX: 1.2` 受压并弹性复原；
  2. 沿 `0.9s` 抛物线跃向 `bounce2Index`（`#letter-n2`）并旋转 `180°`；
  3. 沿 `0.8s` 抛物线跃向最终停泊位 `stemIndex`（`#i-stem`）并再旋转 `180°`；
  4. 若页面尚未加载完毕，蓝点会在 `stemIndex` 上方以 `0.45s` 节拍轻盈原地小跳等待（最长 `1200ms` 强制放行）；
  5. 触发 `triggerExpand()`：蓝点放大 `scale: 450`、`borderRadius: '50%'`，在第 `1.05s` 派发 `intro-reveal` 唤醒首页 3D 地球同步播放入场推进动画，随后淡出幕布。

### 2.2 `INTRO_CONFIG` 全字段精讲与防撞算法

```ts
export const INTRO_CONFIG = {
  enabled: true,      // 设为 false 彻底关闭开屏动画
  word: 'Quasar',     // 开屏展示词（建议 3 ~ 10 个字符）
  dotColor: '',       // 弹跳方块颜色；留空自动继承 SITE_CONFIG.themeColor (#015EFB)
  bgColor: '#030303', // 开屏幕布背景色（深浅模式均保持一致）
  bounce1Index: 2,    // 第 1 落点字符下标（从 0 开始）
  bounce2Index: 5,    // 第 2 落点字符下标（从 0 开始）
  stemIndex: 1,       // 第 3 落点 / 最终落定字符下标（从 0 开始）
};
```

> **防越界与防重复保护**：`IntroWord.astro` 内置了 `clampIdx()` 与 `pickDistinct()`。如果你不小心把某个索引填超了单词长度，或把两个索引填成了同一个数字，组件会自动回退并挑选尚未占用的字符下标，保证动画绝不崩溃。不过为了抛物线轨迹**先向右跃、再向左折返**（或错落有致）的最佳视觉节奏，强烈建议手动按字符下标精准规划！

### 2.3 不同字长品牌词的实战配置对照表

记住黄金口诀：**下标从 `0` 开始数，优先让 `stemIndex` 落在小写字母 `i` 上（自动变无点 `ı`），并让 `bounce1 → bounce2 → stem` 形成跨度舒展的折返轨迹**。

#### 示例 1：3 字符短词（如 `Ray`：`0:R, 1:a, 2:y`）

```ts
export const INTRO_CONFIG = {
  enabled: true,
  word: 'Ray',
  dotColor: '',
  bgColor: '#030303',
  bounce1Index: 0, // R（左起落）
  bounce2Index: 2, // y（向右大跨步）
  stemIndex: 1,    // a（回落正中收尾）
};
```

#### 示例 2：5 字符含 `i` 品牌词（如 `Pixel`：`0:P, 1:i, 2:x, 3:e, 4:l`）

```ts
export const INTRO_CONFIG = {
  enabled: true,
  word: 'Pixel',
  dotColor: '#015EFB',
  bgColor: '#030303',
  bounce1Index: 2, // x（中段起跳）
  bounce2Index: 4, // l（跃至末尾）
  stemIndex: 1,    // i → 自动渲染为无点 'ı'，蓝点最终化身 i 的点！
};
```

#### 示例 3：6 字符默认词（如 `Quasar`：`0:Q, 1:u, 2:a, 3:s, 4:a, 5:r`）

```ts
export const INTRO_CONFIG = {
  enabled: true,
  word: 'Quasar',
  dotColor: '',
  bgColor: '#030303',
  bounce1Index: 2, // 第一个 a
  bounce2Index: 5, // 末尾 r
  stemIndex: 1,    // 落定在 u 上方
};
```

#### 示例 4：8 字符长词含 `i`（如 `Stardust` 或 `Luminous`：`0:L, 1:u, 2:m, 3:i, 4:n, 5:o, 6:u, 7:s`）

```ts
export const INTRO_CONFIG = {
  enabled: true,
  word: 'Luminous',
  dotColor: '#38BDF8',
  bgColor: '#05070D',
  bounce1Index: 1, // u（左侧偏前）
  bounce2Index: 6, // u（大跨度跃至右侧）
  stemIndex: 3,    // i → 自动变 'ı'，蓝点完美折返落定词中！
};
```

#### 示例 5：4 字中文站点名（如 `星尘手记`：`0:星, 1:尘, 2:手, 3:记`）

```ts
export const INTRO_CONFIG = {
  enabled: true,
  word: '星尘手记',
  dotColor: '#F59E0B',
  bgColor: '#09090B',
  bounce1Index: 1, // 尘
  bounce2Index: 3, // 记
  stemIndex: 0,    // 星（最终停在「星」字上方展开）
};
```

> **重要提醒**：`word` 至少需要 **3 个字符**才能让三个落点（`bounce1Index`、`bounce2Index`、`stemIndex`）各司其职；若品牌名只有 1~2 个字，建议加上空格或后缀（如 `AI Lab`、`云 栖`），或者将 `INTRO_CONFIG.enabled` 设为 `false` 直接跳过开屏。

---

## 3. 综合排障清单（Troubleshooting）

| 现象 | 根因排查 | 解决方案 |
| :--- | :--- | :--- |
| **关于页第 4 幕时间沙盒显示 `00` 不动** | `ABOUT_CONFIG.retirement.targetDate` 晚于或等于当前时间（`diffTime <= 0` 直接 return），或日期格式无法被 `new Date()` 解析 | 确保 `targetDate` 晚于当前时间且使用标准 ISO 格式（如 `'2035-01-01T00:00:00'`），且 `startDate < targetDate` |
| **关于页第 6 幕社交图标没有颜色或看不见** | 自定义 `iconSvg` 写死了黑色 `stroke="#000"`，或缺少 `viewBox="0 0 24 24"` | 统一改为 `stroke="currentColor"`（或 `fill="currentColor"`）并保留 `viewBox="0 0 24 24"`，自动随深浅色切换 |
| **3D 地球没有台风/火山热斑** | 1) `enableEarthTelemetry` 特性开关未开启；2) 浏览器离线或 NASA EONET 接口暂时不可达且 KV 尚未热身 | 访问 `/earth-telemetry.json` 检查返回 JSON 里的 `events` 数组与 `X-Earth-Telemetry-Cache` 响应头，确认网络与 KV 绑定正常 |
| **首页刚打开时 3D 地球突然变朴素（无云层/无星座）** | `PerformanceGuard` 检测到连续 3 秒 `fps < 42`，已自动进入 `perf-degraded` 降级保护 | 点击顶栏性能切换图标手动恢复满血模式，或在控制台执行 `localStorage.removeItem('quasar-perf')` 后刷新重测 |
| **首页天气挂件一直显示「未知位置 / 无法获取天气」** | 用户拒绝了浏览器定位权限，或网络拦截了 `api.open-meteo.com` / `api.bigdatacloud.net` | 确认浏览器未阻止定位与上述两个域名；若站点开启了 Strict CSP，确认这两个源已在 `connect-src` 白名单内 |
| **修改了 `INTRO_CONFIG.word` 后开屏黑屏或直接跳过** | `word` 少于 3 个字符导致找不到 `#letter-n1`/`#letter-n2`/`#i-stem` 三个独立元素，触发了 `engine.js` 第 43 行的安全跳过逻辑 | 将 `word` 保持在 3 个字符以上，并确保 `bounce1Index`、`bounce2Index`、`stemIndex` 在 `[0, word.length - 1]` 范围内 |
| **本地调试改了 `INTRO_CONFIG`，刷新后为什么不播开屏？** | `window._introHasPlayed` 仅在单页 View Transitions 软跳转时持久化；如果硬刷新仍不播，通常是因为曾触发过 `perf-degraded` | 在浏览器 DevTools 执行 `localStorage.removeItem('quasar-perf'); sessionStorage.removeItem('quasar-perf');` 后硬刷新即可重新观赏开屏 |

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [关于页与 3D 地球](21-about-and-3d-earth) | [返回 Wiki 首页](Home) | [Admin 架构与 TOTP](23-admin-architecture-and-totp) |
