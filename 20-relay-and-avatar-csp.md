> 🏠 [Wiki 首页](Home) / **核心板块图鉴** / `21 / 31`

# 多星归结 Relay 与友链头像 CSP 放行

> 对比 Relay js 与 html 模式、自建随机串门池、友链外链头像自动 CSP 放行原理与排障。

📂 **领域**：核心板块图鉴 &nbsp;·&nbsp; 🏷️ **标签**：`#Relay` `#友链` `#CSP` &nbsp;·&nbsp; ⏱️ **阅读**：约 5 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/20-relay-and-avatar-csp)

---

## 1. 多星归结 Relay：`js` vs `html` 模式与自建随机串门池

### 1.1 开往（Travellings）`js` 模式与 `html` 模式深度对比

| 对比维度 | `type: 'js'`（默认推荐） | `type: 'html'` |
| :--- | :--- | :--- |
| **点击 `/friends` 接力按钮去向** | 打开本站 `/relay` 路由 | 直接新标签页跳转 `relay.htmlUrl`（如 `https://www.travellings.cn/go.html`） |
| **视觉体验** | 播放 72 颗星尘向类星体奇点汇聚的 Canvas 2D 动画 + 品牌统一深浅色界面 | 离开本站，直接展示第三方中转页 |
| **调度机制** | 延迟 `850ms` 后动态创建 `<script src={jsUrl} async>` 并自动透传页面 CSP `nonce` | 浏览器直接导航 |
| **异常容错** | 若 `jsUrl` 超时、404 或被网络阻断，`tag.onerror` 自动调用 `window.location.replace(targetUrl)` 降级到 `htmlUrl`；同时提供底部手动点击链接 | 依赖目标页面本身可用性 |
| **CSP 要求** | 需确保 `jsUrl` 所在源（如 `https://www.travellings.cn`）在 CSP `script-src` 允许列表或通过 `strict-dynamic` + `nonce` 放行 | 无需放行外部脚本 |

> **关键源码细节**：在 `src/islands/friends/relay-engine.js` 第 16–20 行，Quasar 会主动读取当前页面上已注入的 `document.querySelector('script[nonce]')?.nonce`，并将其赋给动态创建的外部 `<script>` 标签。这意味着即便站点开启了最严格的 **Strict CSP（`strict-dynamic`）**，`/relay` 依然能够安全放行合法的接力脚本，而无需放宽全站 `script-src`。

### 1.2 实战 DIY：如何搭建你自己的私有「星系随机串门池」？

如果你不想依赖第三方「开往」，而是希望点击「随机串门」时，**只从你自己的友链列表（或指定圈子）中随机拜访一位好友**，只需 3 分钟就能零第三方依赖实现：

#### 方案 A：创建极简本地脚本 `public/js/my-relay.js`

在 `public/js/my-relay.js` 中写入：

```js
// public/js/my-relay.js — 私有星系随机跃迁脚本
(() => {
  const pool = [
    'https://astro.build',
    'https://github.com/SingyanLabs/Quasar-Astro-Theme',
    // 在此追加你想纳入随机池的好友站点 URL
  ];
  const pick = pool[Math.floor(Math.random() * pool.length)];
  if (pick) window.location.replace(pick);
})();
```

然后修改 `src/config.ts`：

```ts
relay: {
  text: '星际漫游 · 随机拜访一位朋友',
  type: 'js' as 'js' | 'html',
  jsUrl: '/js/my-relay.js',
  htmlUrl: '/friends',
  pageTitle: '正在锁定邻近星系坐标...',
  pageSubtitle: '从本站友链星图中随机跃迁至一位创作者的小窝',
},
```

#### 方案 B：动态读取 `src/content/friends/` 自动生成随机池端点

更优雅的做法是新建一个 Astro 端点 `src/pages/api/relay-go.js.ts`，直接从 `getCollection('friends')` 读取所有友链，无需手工维护两份名单：

```ts
// src/pages/api/relay-go.js.ts
import type { APIRoute } from 'astro';
import { getCollection } from 'astro:content';

export const prerender = false;

export const GET: APIRoute = async () => {
  const entries = await getCollection('friends');
  const urls = entries.map((e) => e.data.url).filter(Boolean);
  const target = urls.length
    ? urls[Math.floor(Math.random() * urls.length)]
    : '/friends';

  return new Response(
    `window.location.replace(${JSON.stringify(target)});`,
    {
      status: 200,
      headers: {
        'Content-Type': 'application/javascript; charset=utf-8',
        'Cache-Control': 'no-store',
      },
    }
  );
};
```

随后把 `FRIENDS_CONFIG.relay.jsUrl` 指向 `'/api/relay-go.js'`，从此每新增一个好友 `.md` 文件，私有随机串门池就会自动纳入这位新朋友！

---

## 2. 友链头像外链的 CSP 自动放行原理

在开启严格内容安全策略（Strict CSP）的博客里，友链页是最容易「全军覆没」的重灾区——20 位好友的头像可能分散在 GitHub、Gravatar、jsDelivr、Cloudflare R2、又拍云和各自独立域名下，手动逐一维护 `img-src` 白名单简直是一场噩梦。

Quasar v2.0.0 在 `src/lib/csp-policy.ts` 中彻底根治了这一痛点，构建了一套**全自动、双保险、且绝不放宽 `script-src` 的媒体源扫描机制**：

1. **全站 Markdown 集合扫描（`collectSiteMarkdownAutoOrigins`）**：
   - 并发读取 `friends`、`music`、`moments`、`posts`、`notes` 五大集合。
   - 遍历 `src/content/friends/` 中每一条友链记录的 `f.data.avatar`，只要是以 `https://` 开头的合法外链，就会通过 `normalizeCspOrigin()` 剥离路径与参数，提取出安全的 `https://<host>` 源并仅加入 `img` 指令集，同时自动打上可读备注（`友链头像 · <好友名称>`）。
   - 结果带有 5 分钟内存缓存（`SITE_MD_ORIGINS_TTL_MS = 5 * 60 * 1000`），且上限保护为 80 个去重源，避免响应头膨胀。
2. **解决 Astro View Transitions 软跳转 CSP 陷阱**：
   - 浏览器在 SPA 软跳转（如从 `/` 首页点击导航栏进入 `/friends`）时，**继续沿用首次加载页面（`/`）下发的 CSP 响应头**，而不是新页面的响应头。
   - 因为 `collectSiteMarkdownAutoOrigins()` 是由中间件在**所有前台路由**统一合并下发的，所以无论访客是从首页软跳进 `/friends`，还是直接刷新 `/friends`，所有好友的外链头像都会 100% 正常显示。
3. **HTML 实时兜底提取（`extractRenderedMediaOrigins`）**：
   - 对 SSR 渲染出的 HTML 再次正则扫描 `src`、`avatar` 等图片属性，做第二道防线（仅放行 `img`/`media`/`connect`，绝不触碰 `script-src`）。
4. **后台可视化管控**：
   - 你可以在 `/admin` 安全中心随时查看所有被自动放行的友链头像域名；如果某位好友的图床域名你不再信任，还可以在 `blockedAutoOrigins` 中将其一键拉黑屏蔽。

> **唯一限制**：出于安全考虑，`normalizeCspOrigin()` **只放行 `https://` 协议**（以及本地调试时的 `http://localhost` / `http://127.0.0.1`），所有明文 `http://` 外链头像都会被拒绝放行。若某位好友的头像仍是 `http://`，建议先尝试改为 `https://`，或下载压缩为 `.webp` 存放在本站 `public/images/friends/` 或 R2 图床中。

---

## 3. 常见问题与排障清单（Troubleshooting）

| 现象 | 根因排查 | 解决方案 |
| :--- | :--- | :--- |
| **某位好友的头像显示裂图，控制台报 CSP `img-src` 违规** | 1) 头像链接是明文 `http://`；2) 头像 URL 发生了 **301/302 跨域重定向**（例如 `gravatar.com` 重定向到了另一个未在 Markdown 中直接出现的 CDN 域名） | 优先将 `http://` 改为 `https://`；若存在跨域重定向，打开浏览器 DevTools Network 面板查看最终落点域名，将该最终源加入 `/admin` CSP 白名单的 `img` 指令，或直接把头像转存到本站 `public/images/friends/` |
| **点击好友卡片后，同时弹出了两个弹窗或直接跳走了** | 自行修改 `FriendCard.astro` 时误删了 `data-gentle="true"` 或 `.friend-card-link` 类名 | 保持 `FriendCard.astro` 中 `<a>` 标签同时拥有 `class="friend-card-link"` 与 `data-gentle="true"` |
| **访问 `/relay` 动画播完了但页面一直停住不动** | `FRIENDS_CONFIG.relay.jsUrl` 在当前网络环境无法访问，且浏览器挂起超时未立刻触发 `onerror` | 等待超时自动跳转，或点击页面底部的「若未自动跳转，点击此处直接前往」；若面向稳定内网/国内环境，建议采用第 4.2 节的私有随机池方案或切换为 `type: 'html'` |
| **外链守卫弹窗里的迷你 3D 地球没有显示** | 1) 站点通过特性开关禁用了 `enableDynamicEarth`；2) 浏览器禁用了 WebGL 或硬件加速；3) 弹窗在 `earth/engine.js` 加载完成前就被关闭 | 检查 `Earth.astro` 的 `enableDynamicEarth` 状态；打开控制台确认无 WebGL 上下文创建失败报错 |
| **一键复制本站信息按钮点击后没反应** | 在非 HTTPS 的局域网 IP（如 `http://192.168.1.5:4321`）下访问时，浏览器会禁用 `navigator.clipboard` 安全上下文 API | 本地调试请使用 `http://localhost:4321`，线上部署务必开启 HTTPS（Cloudflare 默认全站 HTTPS） |
| **新增友链后，全站搜索里搜不到该好友** | 这是**刻意设计**：`src/islands/navbar/search/index-builder.js` 第 31 行与第 58 行显式过滤了 `collection === 'friends'`，避免友链条目污染正文搜索结果 | 若确需让友链可被搜索，可按需修改 `index-builder.js` 的排除条件 |

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [友链与出站拦截](19-friends-and-external-guard) | [返回 Wiki 首页](Home) | [关于页与 3D 地球](21-about-and-3d-earth) |
