> 🏠 [Wiki 首页](Home) / **核心板块图鉴** / `20 / 31`

# 友链与双轨出站安全门配置

> 友链卡片 Schema 与排序逻辑，以及 SITE_CONFIG.externalGuard 双轨外链跳转拦截。

📂 **领域**：核心板块图鉴 &nbsp;·&nbsp; 🏷️ **标签**：`#友链` `#外链拦截` `#安全` &nbsp;·&nbsp; ⏱️ **阅读**：约 8 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/19-friends-and-external-guard)

---

独立博客之所以在算法信息流泛滥的时代依然迷人，是因为博客之间存在着一张由真诚链接织就的「星系网络」。在 Quasar v2.0.0 中，**友链（Friends）** 并不是一张孤立的静态表格，而是由三大模块精密耦合而成的完整社交出站体验：

1. **极简友链大厅（`/friends`）**：克制留白的玻璃质感卡片、公平随机洗牌、一键复制单项或完整 JSON 的本站名片，以及专属的「温和前往提醒弹窗（`GentleModal`）」与剪贴板轻提示（`Toast`）。
2. **全站外链安全守卫（`ExternalLinkGuard`）**：潜伏在全站全局布局中，自动为站外链接补全 `rel="noopener noreferrer"`，并在点击站外链接时弹出内嵌**迷你 3D 实时地球**的跃迁确认卡与圆形 `clip-path` 主题色全屏扩散转场。
3. **多星归结中转页（`/relay`）**：专为「开往（Travellings）」等友链接力计划打造的星际中转站，使用原生 Canvas 2D 绘制 **72 颗黄金角分布星尘向中心类星体奇点螺旋归结**的动画，同时兼顾 `js` 动态调度与 `html` 兜底跳转，并自动携带 CSP `nonce` 确保严格安全策略下零拦截。

---

## 1. 整体架构与双轨出站拦截机制

在阅读源码之前，最值得先弄清的是 Quasar 独创的**「双轨出站拦截机制」**：为什么在文章页点击外部链接会弹出带迷你 3D 地球的 `ExternalLinkGuard`，而在友链页点击好友卡片却弹出更轻盈的 `GentleModal`？

答案藏在 `FriendCard.astro` 第 25 行与 `ExternalLinkGuard.astro` 第 155 行的精妙契约中：

- **全站默认轨道（`ExternalLinkGuard.astro`）**：在 `document` 的捕获阶段（`{ capture: true }`）监听所有 `<a>` 标签点击事件。只要目标链接不是 `#`、`javascript:`、`mailto:`、`tel:`，且 `targetUrl.hostname !== window.location.hostname`，就会自动拦截并唤起带 3D 迷你地球的安全守卫弹窗。
- **友链专属轨道（`GentleModal.astro` + `engine.js`）**：所有好友卡片的 `<a>` 标签都显式声明了 `data-gentle="true"`。当 `ExternalLinkGuard` 检测到 `anchor.dataset.gentle === 'true'` 时会主动放行，交由 `src/islands/friends/engine.js` 接管，展示带有目标站点名称与旋转轨道指示器的温和跳转弹窗。

| 模块域 | 技术栈 | 核心文件 | 职责说明 |
| :--- | :--- | :--- | :--- |
| **友链主路由** | Astro SSR (`prerender = false`) | `src/pages/friends.astro` | 加载 `friends` 集合、根据 `relay.type` 计算接力入口地址、拼装 5 大友链孤岛组件 |
| **多星归结路由** | Astro SSR (`prerender = false`) | `src/pages/relay.astro` | 将 `FRIENDS_CONFIG.relay` 安全挂载到 `#relay-config` 的 `data-*` 属性上，驱动 `/relay` 跃迁动画 |
| **友链交互引擎** | Island Scheduler (`strategy: 'idle'`) | `src/islands/friends/engine.js` | 客户端 Fisher-Yates 二次洗牌、`GentleModal` 弹窗与圆形扩张转场、本站信息一键复制与 `Toast` 反馈 |
| **中转调度引擎** | 原生 ESM + CSP Nonce 透传 | `src/islands/friends/relay-engine.js` | 850ms 黄金窗口后动态注入 `jsUrl`（自动继承页面 `<script nonce>`），加载失败无缝回退 `htmlUrl` |
| **全站外链守卫** | Island Scheduler + 按需 3D Earth | `src/islands/external-guard/ExternalLinkGuard.astro` | 自动注入 `noopener noreferrer`、指针悬停预热 `earth/engine.js`、拦截外链并渲染迷你 3D 地球 |
| **安全策略引擎** | Astro Middleware + 自动扫描器 | `src/lib/csp-policy.ts` | 自动提取全部友链 `avatar` 外链域名并注入全站 `img-src` 白名单，彻底告别头像裂图 |

### 1.1 `src/islands/friends/` 与 `external-guard/` 全组件对照表

| 文件路径 | 组件/引擎 | 关键 DOM / Props | 细节特性 |
| :--- | :--- | :--- | :--- |
| `src/islands/friends/FriendCard.astro` | `FriendCard` | `name`, `url`, `avatar`, `description` | 自动解析 `url` 提取干净主域（去除 `www.`）；头像强制 `loading="lazy" decoding="async"`；描述超两行自动 `-webkit-line-clamp: 2` 省略；自带 `data-gentle="true"` 豁免全局守卫 |
| `src/islands/friends/ExchangeCard.astro` | `ExchangeCard` | `tag`, `title`, `description`, `buttonText`, `link` | 友链申请引导横幅。若 `link` 以 `http` 开头自动设 `target="_blank"`，否则 `_self`（支持 `mailto:` 或页内锚点 `#site-info-panel`） |
| `src/islands/friends/SiteInfoPanel.astro` | `SiteInfoPanel` | `tag`, `url`, `avatar` | 2×2 等宽网格展示 `NAME`、`URL`、`DESCRIPTION`、`AVATAR` 四项本站名片（`NAME` 与 `DESCRIPTION` 自动复用 `SITE_CONFIG.title` 与 `SITE_CONFIG.subtitle`），右上角提供一键复制完整格式化 JSON 按钮 |
| `src/islands/friends/GentleModal.astro` | `GentleModal` | `#gentle-nav-modal`, `#gentle-transition-overlay` | 旋转轨道微加载器 + 目标站点名高亮 + 圆形 `clip-path` 全屏主题色扩散转场（正常 `820ms` / 降级 `320ms`） |
| `src/islands/friends/Toast.astro` | `Toast` | `#copy-toast` | 底部悬浮毛玻璃胶囊提示，复制单个字段或 JSON 后自动展示 `2000ms` 淡出 |
| `src/islands/friends/RelayCard.astro` | `RelayCard` | `pageTitle`, `pageSubtitle`, `targetUrl` | 内置 Canvas 2D 多星归结引擎（72 颗黄金角 `2.399963 rad` 星尘 + 8 帧光丝尾迹 + 中心高斯光学奇点 + 扩散光波）、0.8s 进度条与手动兜底链接 |
| `src/islands/friends/engine.js` | `initFriendsPage` | `registerIsland('friends-page')` | `idleTimeout: 500` 空闲水合，所有事件监听器统一绑定 `{ signal }`，View Transitions 切页自动零泄漏回收 |
| `src/islands/friends/relay-engine.js` | `initFastRelay` | `initFastRelay()` | 绑定 `astro:page-load`，监听 `astro:before-preparation` 及时取消定时器，防止中途返回时误触发跳转 |
| `src/islands/external-guard/ExternalLinkGuard.astro` | `ExternalLinkGuard` | `#quasar-external-guard`, `#guard-earth-container` | 悬浮外链即通过 `pointerover` 预加载 `earth/engine.js`；弹窗关闭或切页立刻调用 `destroyGuardEarth()` 释放 WebGL 上下文 |

---

## 2. 友链内容写法：`src/content/friends/*.md` Schema 与排序逻辑

每位好友站点对应 `src/content/friends/` 目录下的一个独立 Markdown 文件（无需正文，仅保留 YAML Frontmatter 即可）。

### 2.1 字段完整 Schema

```yaml
---
name: "Astro"
url: "https://astro.build"
avatar: "/pwa-192.png"
description: "The web framework for content-driven websites."
order: 1
---
```

| 字段名 | 类型 | 必填 | 默认值 | 说明与注意事项 |
| :--- | :--- | :---: | :--- | :--- |
| `name` | `string` | 是 | 无 | 好友站点名称，同时用于 `FriendCard` 标题、`GentleModal` 提示语以及 CSP 自动白名单备注 |
| `url` | `string` | 是 | 无 | 好友站点完整链接，必须包含 `https://` 或 `http://` 协议头，以便 `new URL(url)` 正确解析域名 |
| `avatar` | `string` | 是 | 无 | 站点头像地址。支持站内相对路径（如 `/images/friends/alice.webp`）或外部 HTTPS 链接（如 `https://cdn.example.org/avatar.png`）；外部 HTTPS 源会被 CSP 自动扫描放行 |
| `description` | `string` | 是 | 无 | 一句话站点简介，卡片最多展示 2 行（超出自动截断省略），建议控制在 15–42 个汉字以内 |
| `order` | `number` | 否 | `99` | 逻辑权重字段（数值越小越靠前）。注意默认渲染启用了**公平随机洗牌**，如需严格按 `order` 排序请参考下文 DIY 章节 |

### 2.2 关于「排序」与「双层公平随机洗牌」的真相

阅读源码后你会发现一个非常有意思的设计细节：虽然 `src/content/friends/*.md` 支持填写 `order` 字段，但 Quasar 默认把友链展示设计为**「绝对公平随机排序」**：

1. **服务端初洗（`src/pages/friends.astro` 第 20–22 行）**：SSR 渲染时执行 `.sort(() => Math.random() - 0.5)`。
2. **客户端精洗（`src/islands/friends/engine.js` 第 9–17 行）**：页面水合后在 `.friends-grid` 上再次执行标准 **Fisher-Yates 原地洗牌**，确保即便 CDN 缓存了 HTML 或通过 View Transitions 复用页面，每次来访的排列次序都真正随机，不让后加入的朋友永远沉在页底。

**如果你希望改为「严格按 `order` 字段固定排序」**：

第一步，修改 `src/pages/friends.astro` 第 20–22 行：

```ts
friendsList = friendsEntries
  .map((entry) => entry.data)
  .sort((a, b) => (a.order ?? 99) - (b.order ?? 99));
```

第二步，注释掉 `src/islands/friends/engine.js` 第 9–17 行的客户端随机重排代码块即可：

```js
// 如需按 order 固定排序，注释下方随机打乱逻辑
// const grid = viewport.querySelector('.friends-grid');
// if (grid) { ... }
```

---

## 3. `FRIENDS_CONFIG` 与 `SITE_CONFIG.externalGuard` 全字段 DIY 手册

友链、中转页与全站外链守卫的所有文案和行为开关都集中在 `src/config.ts`，无需修改组件模板。

### 3.1 `FRIENDS_CONFIG` 完整字段参考

```ts
export const FRIENDS_CONFIG = {
  title: 'Quasar Friends',
  subtitle: '穿过代码与网络的荒野，记录那些保有温度、真实与独立思考的个人站点。',
  relay: {
    text: '开往 · 友链接力计划',
    type: 'js' as 'js' | 'html',
    jsUrl: 'https://www.travellings.cn/assets/js/go.js',
    htmlUrl: 'https://www.travellings.cn/go.html',
    pageTitle: '正在接收下一个星系信号...',
    pageSubtitle: '随机拜访一位闪烁着思想温度的数字邻居',
  },
  exchange: {
    tag: '// EXCHANGE',
    title: '交换星系坐标？',
    description: '如果你也在数字荒野中营建着属于自己的独立星球，欢迎随时发送信号建立连接。',
    buttonText: '发送信号',
    link: 'mailto:hello@example.com',
  },
  siteInfoTag: '// 本站信息',
  siteInfo: {
    url: 'example.com',
    avatar: '/pwa-192.png',
  },
};
```

| 配置路径 | 类型 | 作用与 DIY 建议 |
| :--- | :--- | :--- |
| `title` / `subtitle` | `string` | `/friends` 页面顶部大标题与副标题 |
| `relay.text` | `string` | 副标题右侧脉冲绿/蓝点接力按钮文字（`#relay-btn`） |
| `relay.type` | `'js' \| 'html'` | **核心路由开关**：设为 `'js'` 时按钮跳往站内 `/relay` 播放多星归结动画再调度；设为 `'html'` 时按钮直接在新标签页打开 `relay.htmlUrl` |
| `relay.jsUrl` | `string` | `type: 'js'` 模式下延迟 `850ms` 动态注入的跳转脚本地址 |
| `relay.htmlUrl` | `string` | `type: 'html'` 模式的直连地址，同时也是 `jsUrl` 加载失败时的自动兜底地址与页面底部手动链接 |
| `relay.pageTitle` / `pageSubtitle` | `string` | `/relay` 中转页中央显示的主副文案 |
| `exchange.tag` / `title` / `description` / `buttonText` | `string` | 底部「交换友链」引导卡片的角标、标题、说明与按钮文案 |
| `exchange.link` | `string` | 点击申请按钮的跳转地址。可填 `mailto:you@yourdomain.com`、GitHub Issues 申请页（`https://github.com/yourname/yourrepo/issues/new`），或留空/填 `#site-info-panel` 引导向下滚动 |
| `siteInfoTag` | `string` | 本站名片面板左上角等宽标签（默认 `// 本站信息`） |
| `siteInfo.url` | `string` | 本站对外展示的域名或完整 URL（建议写带协议的完整地址如 `https://yourdomain.com`，方便博友一键复制 JSON 后直接填入） |
| `siteInfo.avatar` | `string` | 本站对外提供的头像地址（建议填绝对 URL 如 `https://yourdomain.com/images/avatar.webp`，便于其他博客直接引用） |

### 3.2 `SITE_CONFIG.externalGuard` 全字段参考与工作细节

```ts
export const SITE_CONFIG = {
  // ...
  externalGuard: {
    subtitle: 'OUTGOING REDIRECT',
    titlePrefix: '即将离开',
    description: '您点击的链接指向站外第三方页面，请注意账号与信息安全。',
    cancelText: '返回安全区',
    continueText: '继续访问',
  },
};
```

| 字段名 | 默认值 | 渲染位置与交互说明 |
| :--- | :--- | :--- |
| `subtitle` | `'OUTGOING REDIRECT'` | 弹窗顶部全大写等宽副标 |
| `titlePrefix` | `'即将离开'` | 与 `SITE_CONFIG.title` 自动拼接为 `<h2>{titlePrefix} {SITE_CONFIG.title}</h2>` |
| `description` | `'您点击的链接指向站外第三方页面...'` | 提示正文，位于呼吸脉冲蓝光分割线（`.divider-bar`）上方 |
| `cancelText` | `'返回安全区'` | 左侧胶囊取消按钮文案；弹窗打开时自动聚焦此按钮，且支持按 `Escape` 键或点击遮罩关闭 |
| `continueText` | `'继续访问'` | 右侧圆形主题色悬浮按钮（`#quasar-continue-btn`）的 `title` 与 `aria-label`（视觉上为极简向右箭头图标） |

**`ExternalLinkGuard` 的三大隐藏工程优化**：

1. **悬停零延迟预热**：监听 `document.addEventListener('pointerover', ...)`，只要用户鼠标刚滑过任意站外链接（尚未点击），后台就会提前异步 `import('../earth/engine.js')`，等用户真正点击时迷你 3D 地球几乎瞬间成型。
2. **用完即焚防 WebGL 泄漏**：迷你地球仅渲染 `starRatio={0.08}` 且 `mini={true}`（锁定 80 颗星点、跳过云层/洋流/星云/月球重型着色器）；弹窗一旦关闭或路由切换，立即执行 `destroyGuardEarth()` 彻底销毁 WebGLRenderer 与几何体缓冲。
3. **点击点圆形扩散转场**：点击继续访问后，计算按钮中心屏幕坐标写入 CSS 变量 `--x`、`--y`，驱动 `#guard-transition-overlay` 从 `clip-path: circle(0px at var(--x) var(--y))` 平滑扩张至 `150vmax`，随后在 `950ms`（降级模式 `350ms`）后调用 `window.open(target, '_blank', 'noopener,noreferrer')` 并复位弹窗。

> **免拦截白名单技巧**：如果你在某个自定义组件中希望某个外部链接跳过 `ExternalLinkGuard` 直接跳转，只需给该 `<a>` 标签加上 `data-gentle="true"` 属性（且不加 `.friend-card-link` 类），即可干净放行。

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [语阁：SEO 与定制](18-notes-seo-and-diy) | [返回 Wiki 首页](Home) | [Relay 与头像 CSP](20-relay-and-avatar-csp) |
