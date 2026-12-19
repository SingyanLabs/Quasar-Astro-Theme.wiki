> 🏠 [Wiki 首页](Home) / **底层架构与生态** / `30 / 31`

# 液态右键菜单、零依赖 PWA 与离线拾星

> 全局液态毛玻璃右键菜单 DIY 扩展、manifest + sw.js 零依赖 PWA 与 /offline 引力拾星游戏。

📂 **领域**：底层架构与生态 &nbsp;·&nbsp; 🏷️ **标签**：`#右键菜单` `#PWA` `#离线游戏` &nbsp;·&nbsp; ⏱️ **阅读**：约 5 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/29-context-menu-and-pwa)

---

## 1. 全局液态毛玻璃右键菜单（`src/islands/context-menu/`）与 DIY 扩展

在桌面端任意页面空白处、文字、链接或图片上点击鼠标右键，Quasar 会弹出与黑曜石主题浑然一体的**液态毛玻璃上下文菜单**。

### 1.1 架构巧思与交互特性

- **首次右键零负担按需加载（`ContextMenu.astro`）**：首屏不加载菜单 JS 与样式！只有当用户第一次触发 `contextmenu` 事件时，才并行注入 `/styles/context-menu.css` 并动态 `import('./engine.js')`。
- **捕获阶段监听 + 原生菜单随时逃生**：
  - 监听绑定在 `window` 的 **`{ capture: true }` 捕获阶段**，确保即使在 3D 地球（Three.js `OrbitControls`）或可拖拽卡片（GSAP `Draggable`）上方右键也不会被吞噬。
  - **按住 `Shift + 右键`** 直接放行并呼出浏览器原生菜单（开发者调试「检查元素」必备快捷键）。
  - 光标位于 `input`、`textarea`、`[contenteditable="true"]` 或 `select` 输入框内时自动跳过，绝不干扰正常打字复制粘贴。
- **上下文感知功能矩阵（`engine.js`）**：
  1. **顶部四格快捷导航**：返回上一页、前进下一页、刷新页面、平滑回到顶部。
  2. **跨页迷你音乐控制条**：自动探测全局音频实例 `window.__QUASAR_AUDIO_PLAYER__`，有曲目加载时自动浮现播放/暂停/切歌控件。
  3. **动态上下文区**：
     - 选中文字时：复制选中文字（`⌘C`）、站内搜索该词（自动唤起全局搜索框并回填）、用 Google 搜索；
     - 右键链接时：新标签页打开、复制链接地址；
     - 右键图片时：派发 `quasar:open-lightbox` 事件用站内灯箱查看大图、复制图片直链。
  4. **探索与系统区**：全局搜索（`⌘K`）、**随机漫游本站**（读取 `/search-index.json` 随机抽取非当前页并由 Astro `navigate()` 软跳转）、切换深浅色模式、切换效能降级模式、全屏沉浸浏览。
  5. **快捷直达与分享区**：6 大频道胶囊（首页/文章/语阁/时刻/音乐/相册）、复制当前页链接、**复制 Markdown 引用**（`[标题](URL)`）、打印/导出 PDF、订阅 RSS 源。

### 1.2 DIY 实战：给右键菜单添加自定义菜单项

打开 `src/islands/context-menu/engine.js`，只需两步即可加入你自己的高频动作（例如「一键前往 LABs 灵感工坊」或「复制纯文本标题」）：

1. 在文件顶部的 `ICONS` 对象中新增一个 `viewBox="0 0 24 24"` 的轻量 SVG 字符串：
   ```js
   // src/islands/context-menu/engine.js
   const ICONS = {
     // ... 保留原有图标
     flask: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"><path d="M9 3h6M10 3v6.5L4.5 19a2 2 0 0 0 1.7 3h11.6a2 2 0 0 0 1.7-3L14 9.5V3"/></svg>',
   };
   ```
2. 在 `exploreActions` 或 `shareActions` 数组中追加一项（内置 `showToast()`、`copyText()` 与 `navigate()` 工具可直接复用）：
   ```js
   exploreActions.push({
     icon: ICONS.flask,
     label: '进入 LABs 灵感工坊',
     run: () => {
       showToast('正在跃迁至 3D LABs...');
       navigate('/LABs');
     },
   });
   ```

如果想把新频道加入底部的快捷胶囊栏，直接修改 `QUICK_ROUTES` 数组即可。

---

## 2. 零依赖 PWA（`manifest.json` + `sw.js`）与 `/offline` 引力拾星小游戏

Quasar 没有引入庞大且容易与 Astro ViewTransitions 冲突的 Workbox / 第三方 PWA 插件，而是手写了一套不足 260 行、逻辑极其透明的原生 PWA 体系。

### 2.1 应用清单（`public/manifest.json`）

- 采用 `"display": "standalone"` 独立窗口模式，桌面端 Chrome/Edge 与手机端 Safari/Android 均可一键「添加到主屏幕」获得类原生 App 体验。
- 预置 4 个图标规格（`pwa-192.png` 与 `pwa-512.png`，均同时声明 `any` 与 `maskable` 适配 Android 自适应圆角图标）以及 4 个长按图标快捷方式（`shortcuts`：文章 `/posts`、语阁 `/notes`、时刻 `/moments`、友链 `/friends`）。
- 建议建站时将 `name`、`short_name`、`description`、`theme_color` 修改为与你 `src/config.ts` 一致的站点品牌信息。

### 2.2 Service Worker 缓存策略全解（`public/sw.js`）

`public/sw.js` 在 `public/_headers` 中被强制配置为 `Cache-Control: public, max-age=0, must-revalidate`，确保浏览器每次访问都能第一时间探测到新版 SW。

#### 三大缓存桶与四级路由策略

- **缓存版本常量**：`const CACHE_VERSION = 'quasar-pwa-v5';`（派生出 `quasar-pwa-v5-static`、`quasar-pwa-v5-pages`、`quasar-pwa-v5-runtime` 三个缓存桶；`activate` 阶段自动清理所有不以当前 `CACHE_VERSION` 开头的旧桶）。
- **安装期预缓存（`PRECACHE_URLS`）**：自动预热首页、`/offline`、全部核心栏目页、`/search-index.json`、`/earth-telemetry.json` 及站点图标。
- **严格排除敏感路径（`isBypassedPath`）**：对 `/admin`、`/admin/*`、`/api/admin/*`、`/api/csp-report`、`/mcp`、`/classic*`、`/.well-known/*` 一律直接 `return` 放行，**绝不拦截、绝不缓存任何后台与鉴权数据**。
- **四级精准匹配规则**：
  1. **HTML 页面与 Astro ViewTransitions 拉取（`networkFirstPage`）**：
     - 特别兼容 Astro `ClientRouter` 软切页发出的非 `navigate` 模式 `fetch()`，并对路径末尾斜杠做 `normalizePageUrl` 归一化，查找缓存时开启 `{ ignoreVary: true }` 避免边缘节点 `Vary` 响应头差异导致缓存击穿。
     - **4.5 秒弱网防假死**：当本地已有该页缓存时，网络请求若超过 `4500ms` 自动 `AbortController` 超时并立刻秒开缓存；断网且命中未缓存页面时，自动回退展示 `/offline` 离线页。
  2. **公开动态 API（`/api/*`）**：网络优先 + 离线回退缓存（无缓存返回 `503 {"offline":true}`）。
  3. **Astro 哈希构建包（`/_astro/*`）与本地静态资源**：缓存优先（`cacheFirst`），实现毫秒级二次加载。
  4. **可缓存外链（Google Fonts、jsDelivr KaTeX、unpkg `three-globe` 纹理）**：`staleWhileRevalidate`（先返回缓存、后台静默更新），保证离线时数学公式和 3D 地球依然完整渲染。

#### 发版后如何正确升级缓存版本？

当你大规模修改了站点布局样式、图标或预缓存列表后，只需修改 `public/sw.js` 第 2 行递增版本号：

```js
// public/sw.js
const CACHE_VERSION = 'quasar-pwa-v6'; // 原为 quasar-pwa-v5
```

部署上线后，新访客与回访用户的浏览器会在后台下载新版 `sw.js`，通过 `self.skipWaiting()` + `self.clients.claim()` 立即激活，并在 `activate` 钩子中自动清空 `v5` 旧缓存桶。

### 2.3 断网彩蛋：`/offline` 引力拾星（Orbital Drift）与 36 扇区 AI 领航

即使你现在网络畅通，也可以直接在浏览器地址栏访问 `/offline` 试玩这颗内置彩蛋（源码位于 `src/pages/offline.astro`）：

- **60fps 全屏 Canvas 引力游戏**：玩家操控环绕中心引力核旋转的弧形护盾，接住飞向轨道的星光粒子得分，同时躲避赤红陨尘；每次拾星通过原生 **Web Audio API** 实时合成五声音阶正弦波音效（`pentatonic = [523.25, 587.33, 659.25, 783.99, 880.0, 1046.5]`，零外部音频文件依赖）。
- **36 扇区零碰撞自动领航 AI（`computeAutoPilotAngle`）**：
  - 点击界面上的「自动拾星」开关即可交由内置 AI 托管。
  - 算法将 360° 环形轨道等分为 **`SECTORS = 36`** 个离散扇区（每扇区 10°），在每一帧实时预测所有即将过轨的赤红陨尘（`hazards`）与星光（`stars`）的到达时间（`eta`）与落点角度（`predAngle`），按安全裕度 `SAFE_MARGIN = ARC_HALF + 0.34` 强力排斥所有危险扇区，在绝对安全的扇区中寻找引力收益最高的最优角度平滑巡航。

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [孤岛调度与 MCP](28-island-scheduler-and-mcp) | [返回 Wiki 首页](Home) | [异常页与兼容合规](30-error-pages-and-compat) |
