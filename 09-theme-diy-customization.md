> 🏠 [Wiki 首页](Home) / **写作排版与定制** / `10 / 31`

# 全站 DIY 视觉定制与主题色配置

> 自定义主题色、字体、双境深浅样式、导航栏与布局细节的完整 DIY 手册。

📂 **领域**：写作排版与定制 &nbsp;·&nbsp; 🏷️ **标签**：`#DIY` `#主题色` `#样式` &nbsp;·&nbsp; ⏱️ **阅读**：约 5 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/09-theme-diy-customization)

---

## 1. 全站 DIY 视觉定制手册

Quasar 将 80% 以上的品牌、色彩、导航与 SEO 配置集中在 `src/config.ts`，同时将液态毛玻璃与字体系统清晰解耦在 `src/layouts/BaseLayout.astro` 与 `src/islands/navbar/Navbar.astro`。无需重写复杂组件，按以下配方即可把站点改造成完全属于你的视觉风格。

### 1. `SITE_CONFIG` 逐字段全量参考（`src/config.ts`）

| 字段路径 | 类型 | 生效范围与定制说明 |
| :--- | :--- | :--- |
| `title` | `string` | 浏览器标题栏后缀、导航栏左侧品牌名、RSS `<title>`、Open Graph `og:site_name` 与 PWA 应用名。 |
| `logo` | `string` | 简短品牌标识与 JSON-LD 默认作者名。 |
| `subtitle` | `string` | 站点副标题，用于 RSS 频道描述与默认摘要拼接。 |
| `logoIconPath` | `string` (内联 SVG) | 顶栏左侧 22×22 品牌图标（零额外网络请求），同时被 `scripts/sync-r2.mjs` 复用作 R2 落地页 Favicon。 |
| `avatar.src` / `avatar.alt` | `string` | 站点头像与默认 Open Graph 分享图（替换为你自己的 `public/images/avatar.webp`）。 |
| `themeColor` | `string` (`#RRGGBB`) | **全站核心强调色**（默认 `#015EFB`）。自动透传至 `Navbar` 进度条、`Posts` 标题悬停色、`PostSidebar` 蓝点与当前目录高亮、`INTRO_CONFIG` 动画、以及 R2 落地页极光光晕。 |
| `notFoundMessage` / `forbiddenMessage` | `string` | `/404` 与 `/403` 异常页自定义提示文案。 |
| `externalGuard.*` | `object` | 外链安全守卫弹窗的 `subtitle`、`titlePrefix`、`description`、`cancelText`、`continueText`。 |
| `bioHeader` / `bioTitle` / `bioDesc` | `string` | 首页左下角个人简介区三段式文案，并自动拼接为首页默认 SEO `description`。 |
| `quotes` | `string[]` | 首页每日语录挂件轮播池，支持 `"句子——作者"` 或 `"句子|作者"` 两种分隔语法。 |
| `greetings.{morning,afternoon,evening,night}` | `object` | 首页天气时钟挂件按本地小时段切换的问候语。 |
| `copyRight` | `string` | 页脚版权声明归属名。 |
| `redStar1` / `redStar2` / `redStar3` | `string` | 首页底部三枚技术/个人特色徽章标签。 |
| `license`（扩展可选） | `object` | 控制 `PostSidebar.astro` 底部的文章版权协议卡片（详见下方配方）。 |

#### DIY 配方 A：替换自定义内联 SVG 品牌图标

`src/islands/navbar/Logo.astro` 通过 `<Fragment set:html={SITE_CONFIG.logoIconPath} />` 直接渲染内联 SVG，容器尺寸固定为 `22px × 22px`。替换时只需确保 `<svg>` 包含 `viewBox` 且 `width="100%" height="100%"`：

```ts
// src/config.ts -> SITE_CONFIG
logoIconPath: `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32" width="100%" height="100%">
  <defs>
    <linearGradient id="myBrandGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#34D399" />
      <stop offset="100%" stop-color="#059669" />
    </linearGradient>
  </defs>
  <rect x="3" y="3" width="26" height="26" rx="8" fill="url(#myBrandGrad)" />
  <circle cx="16" cy="16" r="5" fill="#FFFFFF" />
</svg>`,
```

#### DIY 配方 B：一键切换全局主题强调色（`themeColor` 透传链路）

修改 `SITE_CONFIG.themeColor`（例如改为翡翠绿 `#10B981`、琥珀金 `#F59E0B` 或星云紫 `#8B5CF6`）后，色彩会沿着两条链路自动生效：
1. **组件动态注入**：`Navbar.astro` 通过 `define:vars={{ themeColor: SITE_CONFIG.themeColor }}`、`posts.astro` 与 `[...slug].astro` 通过内联 `style="--themeColor: ...; --themeColorRgb: ...;"` 自动更新。
2. **全局根变量同步**：为确保全局跳转按钮 `.skip-to-content` 等未单独注入变量的区域也完全统一，建议同步修改 `src/layouts/BaseLayout.astro` 第 289 行的 `:root { --themeColor: #10B981; }`。

#### DIY 配方 C：定制文章侧边栏版权协议（`SITE_CONFIG.license`）

`src/islands/posts/PostSidebar.astro` 内置了 8 套现成协议预设（`'CC BY-NC-SA 4.0'`、`'CC BY 4.0'`、`'CC BY-SA 4.0'`、`'CC BY-NC 4.0'`、`'CC BY-ND 4.0'`、`'CC BY-NC-ND 4.0'`、`'CC0 1.0'`、`'ALL_RIGHTS_RESERVED'`），以及 `'CUSTOM'` 自定义模式与 `'OFF'` 关闭开关。在 `SITE_CONFIG` 中新增如下对象即可切换：

```ts
// src/config.ts -> SITE_CONFIG
license: {
  enabled: true,
  type: 'CC BY 4.0', // 或 'ALL_RIGHTS_RESERVED' / 'CUSTOM' / 'OFF'
  customText: '',    // 可选：覆写默认说明文案
  customUrl: '',     // 可选：覆写跳转协议链接
},
```

### 2. `NAVBAR_CONFIG` 逐字段参考与导航栏裁剪配方

```ts
export const NAVBAR_CONFIG = {
  searchBox: '🔍 搜索文章、语阁、时刻与友链...',
  navItems: [
    { label: '文章', url: '/posts' },
    { label: '音乐', url: '/music' },
    { label: '相册', url: '/albums' },
    { label: '时刻', url: '/moments' },
    { label: '语阁', url: '/notes' },
    { label: '友链', url: '/friends' },
    { label: '关于', url: '/about' },
  ],
  perfWarning: '❗ 运转偶现波澜，已将动效轻轻收束',
  perfRestored: '✨ 微澜平息，完整动效将重新舒展',
  perfManualDegraded: '🎐 随心而静，已将动效轻轻收束',
  themeLight: '☀️ 日光漫入，明亮场景已就绪',
  themeDark: '🌑 夜幕低垂，暗黑场景已就绪',
  mobileMenuTitle: 'Quasar Menu',
  mobileLyricTitle: 'Lyric Card',
};
```

- **增删或重排导航项**：直接编辑 `navItems` 数组顺序即可，桌面端 `Center.astro` 与移动端抽屉 `MobileDrawer.astro` 会同步生效。甚至可以直接加入站外链接（如 `{ label: 'GitHub', url: 'https://github.com/yourname' }`），会自动受到外链安全守卫弹窗保护。
- **动态隐藏相册**：当环境变量 `QUASAR_ENABLE_ALBUMS=false`（或纯 SSG 模式）时，`Center.astro` 调用 `filterNavItems(NAVBAR_CONFIG.navItems)` 会自动过滤掉 `url === '/albums'` 的入口，无需你手动注释代码。
- **性能与主题 Toast 文案**：`perfWarning`（FPS 低于阈值自动降级提示）、`perfRestored`、`perfManualDegraded`、`themeLight`、`themeDark` 均可改成符合你个人风格的语气。

### 3. 液态毛玻璃（Liquid Glass）视觉参数微调

Quasar 的招牌黑曜石/白玉液态毛玻璃样式统一定义在两处：
- **顶栏背景**：`src/islands/navbar/Navbar.astro` 中的 `.liquid-glass-bg`
- **首页小工具与全局卡片**：`src/layouts/BaseLayout.astro` 中的 `.glass-widget` 与 `.unified-glass-card`

核心默认值如下（暗黑模式 / 明亮模式 / 性能降级模式三态联动）：

```css
/* 暗黑模式液态毛玻璃（顶栏与首页挂件同源参数） */
.liquid-glass-bg,
.glass-widget {
  background: rgba(5, 5, 7, 0.64);
  -webkit-backdrop-filter: blur(28px) saturate(210%);
  backdrop-filter: blur(28px) saturate(210%);
  border: 1px solid rgba(255, 255, 255, 0.07);
}

/* 明亮模式（html.light-mode） */
html.light-mode .glass-widget {
  background: rgba(255, 255, 255, 0.78) !important;
  -webkit-backdrop-filter: blur(24px) saturate(190%) !important;
  backdrop-filter: blur(24px) saturate(190%) !important;
  border-color: rgba(0, 0, 0, 0.08) !important;
}

/* 低性能降级模式（html.perf-degraded）：拉高不透明度减少合成开销 */
html.perf-degraded .glass-widget {
  background: rgba(5, 5, 7, 0.92) !important;
}
```

> **Firefox Gecko 专属优化提示**：`BaseLayout.astro` 内置了 `@supports (-moz-appearance: none)` 规则块，在 Firefox 上自动将模糊半径柔和收敛至 `blur(12px) saturate(145%)` 并开启 `contain: layout style`，在完整保留毛玻璃质感的前提下显著降低 Gecko 引擎的 GPU 合成开销。若自定义高模糊度（如 `blur(40px)`），请务必同步测试暗黑、明亮与低性能三种状态。

### 4. 中英文字体分离加载与自定义字体替换

为了避免庞大的中文字体文件阻塞首屏绘制，`src/layouts/BaseLayout.astro` 采用了**拉丁字体同步加载 + 中文字体 `requestIdleCallback` 空闲异步加载**的双轨策略：

```ts
// src/layouts/BaseLayout.astro（第 89-92 行）
const latinFontsHref =
  'https://fonts.googleapis.com/css2?family=Google+Sans+Flex:opsz,wght@6..144,400..900&family=Plus+Jakarta+Sans:wght@300;700;900&display=swap';
const cjkFontsHref =
  'https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@400;700;900&display=swap';
```

如果你想更换为「霞鹜文楷（LXGW WenKai）」或「思源宋体（Noto Serif SC）」等文艺/出版风格字体：
1. 将 `cjkFontsHref` 替换为目标字体 CSS 链接（例如国内加速镜像或自托管到 R2 的 `@font-face` 样式表）。
2. 修改 `BaseLayout.astro` 第 295 行的全局 `font-family` 栈：
   ```css
   html, body {
     font-family: 'Noto Serif SC', 'Noto Sans SC', -apple-system, BlinkMacSystemFont, 'PingFang SC', serif;
   }
   ```
3. **别忘了同步 CSP**：如果引入了新的第三方字体域名（非 `fonts.googleapis.com` / `fonts.gstatic.com`），请通过 `pnpm csp` 或 `/admin` 的 CSP 面板将该域名加入 `style-src` 与 `font-src` 放行清单。

### 5. `SEO_CONFIG`：搜索引擎验证 Meta 与根目录验证文件

接入 Google Search Console、Bing Webmaster Tools、百度搜索资源平台或 IndexNow 时，通常需要「添加 `<meta>` 验证标签」或「在网站根目录放置 `xxx.txt` / `xxx.html` 验证文件」。Quasar 在 `src/config.ts` 中提供了开箱即用的 `SEO_CONFIG`：

```ts
// src/config.ts
export const SEO_CONFIG = {
  // 1. 自动注入到全站 <head> 中（由 src/layouts/BaseLayout.astro 渲染）
  metaTags: [
    { name: 'google-site-verification', content: 'your-google-verification-token' },
    { name: 'msvalidate.01', content: 'your-bing-verification-token' },
    { name: 'baidu-site-verification', content: 'your-baidu-verification-token' },
  ],

  // 2. 自动发布至站点根目录 /<filename>（仅允许 .txt / .html / .xml）
  verifyFiles: [
    { filename: 'baidu_verify_codeva-xxxxx.html', content: 'codeva-xxxxx' },
    { filename: '8a7b6c5d4e3f2a1b.txt', content: '8a7b6c5d4e3f2a1b' },
  ],
};
```

#### 双重保险路由机制（静态预渲染 + 运行时中间件）

为什么推荐把验证文件写在 `SEO_CONFIG.verifyFiles` 而不是直接扔进 `public/`？因为你可以直接在 `/admin` 后台的 SEO 面板中在线增删验证文件，无需本地翻找目录。其底层由两套代码共同护航：

1. **构建期静态输出（`src/pages/[verifyFile].ts`）**：声明 `export const prerender = true;`，严格校验文件名正则 `/^[A-Za-z0-9._-]{1,128}\.(txt|html|xml)$/i`，在 `astro build` 时直接生成 `dist/client/<filename>`，自动匹配 `text/plain`、`text/html` 或 `application/xml` 的 `Content-Type`，确保纯 SSG 与 Cloudflare Workers Static Assets 直接返回 `200 OK`。
2. **运行时中间件直出（`src/middleware.ts`）**：对根目录 `.txt` / `.html` / `.xml` 的 `GET` / `HEAD` 请求进行前置拦截匹配，确保在动态 SSR 环境下同样稳定返回 `200 OK` 与 `X-Content-Type-Options: nosniff`。

至此，你已经全面掌握了 Quasar v2.0.0 的起步部署、Cloudflare 边缘架构、文章创作与全站视觉 DIY。接下来可以根据兴趣按需探索 **音乐室（04）**、**云相册与灯箱（05）**、**时刻时间轴（06）** 与 **管理后台及安全体系（10–11）**。

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [LaTeX / KaTeX 公式](08-latex-katex-showcase) | [返回 Wiki 首页](Home) | [音乐室：架构与联动](10-music-room-architecture) |
