> 🏠 [Wiki 首页](Home) / **底层架构与生态** / `31 / 31`

# 抗压异常页、经典兼容页与隐私合规

> 抗压单文件 /403 与极简 /404 页面、/classic 与 /ie 老旧浏览器兼容及 security.txt 规范。

📂 **领域**：底层架构与生态 &nbsp;·&nbsp; 🏷️ **标签**：`#404` `#兼容性` `#隐私合规` &nbsp;·&nbsp; ⏱️ **阅读**：约 3 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/30-error-pages-and-compat)

---

## 1. 抗压单文件 `/403` 与极简 `/404` 异常页

### 1.1 零外部子请求的抗 DDoS `/403` 屏蔽页（`src/pages/403.astro`）

当网站遭遇 CC / DDoS 攻击、被 Cloudflare WAF 触发拦截时，普通框架的 403 页面往往会带出一连串 CSS、JS、字体和图标请求，反而把攻击流量放大 5~10 倍！

`src/pages/403.astro` 是专为高并发抗压设计的**极致加固单文件静态页**：
- 显式声明 `export const prerender = true`，构建时固化为纯静态 HTML，不消耗 Worker 动态算力。
- **100% 零外部子请求**：所有 CSS 动画、深浅色 `localStorage` 探测脚本与 SVG 全部 `is:inline` 内联在单一 HTML 文档中，不加载 `BaseLayout`、不加载字体、不加载任何图片或 JS 包。
- **可一键接入 Cloudflare WAF Custom Error Response**：部署后直接打开 `https://blog.example.com/403`，右键查看源代码并复制整个精简 HTML，粘贴到 Cloudflare Dashboard → **Rules → Custom Errors（或 Custom Responses）**，即可让 WAF 拦截页与你的博客黑曜石美学保持 100% 视觉统一。
- 提示语可在 `src/config.ts` 中通过 `SITE_CONFIG.forbiddenMessage` 自定义。

### 1.2 `/404` 轨道迷失页（`src/pages/404.astro`）

- 将迷你版 3D 地球孤岛 `<Earth id="earth-404" mini={true} />` 直接嵌入巨型数字 `4` 与 `4` 中间，构成「4-地球-4」的星际迷航视觉隐喻。
- 点击「返回主页」按钮时，脚本精确读取按钮的屏幕坐标 `(r.left + r.width / 2, r.top + r.height / 2)` 注入 CSS 变量 `--x` / `--y`，触发 `clip-path: circle(150vmax at var(--x) var(--y))` 原点全屏黑幕扩散转场后平滑回到首页。提示文案通过 `SITE_CONFIG.notFoundMessage` 自定义。

---

## 2. 老旧浏览器兼容页（`/classic` & `/ie`）、隐私合规与 `security.txt`

### 2.1 零现代 JS 依赖的经典兼容页（`/classic` 与 `/ie`）

如果你希望二十年前的 Windows XP + IE、电纸书 Kindle 浏览器、极老旧手机或纯文本低配终端依然能体面地阅读你的博客内容，Quasar 专门保留了 `src/pages/classic.astro`（并在 `astro.config.mjs` 中配置了 `'/ie': '/classic'` 短链重定向，且两者均自动排除在 `sitemap.xml` 之外避免分散 SEO 权重）：

- **构建期全量静态直出**：在服务端将全部已发布文章、语阁（前 24 条）、时刻、音乐清单与友链一次性渲染为经典语义化 HTML，不依赖现代 ES Module、WebGL 或 CSS Grid。
- **WebP 头像自动转 JPEG 兼容**：针对不支持 `.webp` 的老旧浏览器，源码自动将 `.webp` 头像地址改写为 Cloudflare Image Resizing 兼容路径 `/cdn-cgi/image/width=160,fit=scale-down,quality=90,format=jpeg,onerror=redirect/...`，老设备也能正常显示清晰头像。

### 2.2 隐私政策页（`/privacy`）与轻量 GDPR Cookie 声明条

- **`src/pages/privacy.astro`**：自动读取 `SITE_CONFIG.title` 与 `SITE_CONFIG.logo`，以清晰透明的四段式结构向访客公开数据边界：
  - 声明全站零广告追踪、不出售访客数据；
  - 逐一列出站点仅使用的三类严格必要存储：Cloudflare 边缘防机器人 Cookie `__cf_bm`、本地偏好 `localStorage`（`theme` 与 `quasar_cookie_notice_ack`）、以及仅站长登录后台时生效的隔离 Cookie `__Host-quasar_admin_session`；
  - 透明列出前端按需请求的外部接口（Google Fonts、带 SRI 的 jsDelivr KaTeX、首页天气挂件的 Open-Meteo / BigDataCloud / ipwho.is）。
- **`src/islands/cookie-notice/CookieNotice.astro`**：
  - 位于页面右下角的轻量非侵入式悬浮条，兼容 Strict Nonce CSP 与深浅色模式切换，监听 `astro:page-load` 在跨页时保持状态同步。
  - 点击「知道了」后仅在浏览器本地写入 `localStorage.setItem('quasar_cookie_notice_ack', '1')`，此后不再打扰，零服务端请求。

### 2.3 RFC 9116 安全漏洞披露文件（`public/.well-known/security.txt`）

安全研究人员在发现站点潜在漏洞时，会优先检查 `/.well-known/security.txt`。Quasar 已在 `public/.well-known/security.txt` 预置了符合 **RFC 9116** 标准的模板：

```text
Contact: https://example.com/about
Expires: 2027-12-31T23:59:59.000Z
Preferred-Languages: zh-CN, en
Canonical: https://example.com/.well-known/security.txt
Policy: https://example.com/about
```

**上线前必做微调**：将上面的 `example.com` 替换为你自己的真实域名（`Contact` 也可写成 `mailto:security@example.com`），并确保 `Expires` 始终处于未来 1~2 年内的有效 ISO 8601 UTC 时间。同时 `public/_headers` 已为 `/.well-known/*` 自动开启 `Access-Control-Allow-Origin: *` 与 1 小时边缘缓存，方便自动化安全扫描器与 AI Agent 随时读取。

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [右键菜单与 PWA](29-context-menu-and-pwa) | [返回 Wiki 首页](Home) | *已是最终章* |
