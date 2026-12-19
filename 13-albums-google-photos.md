> 🏠 [Wiki 首页](Home) / **核心板块图鉴** / `14 / 31`

# 云端相册：Google Photos 接入与四层缓存

> 从零接入 Google Photos 共享相册，解析四层边缘缓存架构与视频流优雅回退方案。

📂 **领域**：核心板块图鉴 &nbsp;·&nbsp; 🏷️ **标签**：`#相册` `#Google Photos` `#缓存` &nbsp;·&nbsp; ⏱️ **阅读**：约 9 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/13-albums-google-photos)

---

摄影作品与日常实拍动辄单张 5 ~ 15 MB，视频片段更常常超过百兆。如果把这些高像素影像直接塞进博客 Git 仓库，几周内就会撑爆构建体积与 CI 带宽；而如果接入传统的 Google Photos API，又不得不面对 Google Cloud OAuth 审核、Token 7 天过期与繁琐的凭证维护。

Quasar v2.0.0 的 **云端相册（Albums）** 与 **全局零闪烁灯箱（Lightbox）** 给出了另一条优雅路径：**免 OAuth 解析 Google Photos 公开共享相册 + Cloudflare 边缘多级缓存（Edge Cache + KV 精简压缩 + SWR 后台刷新）+ 客户端渐进分批瀑布流 + 三段式离屏预解码灯箱**。你只需要在手机 Google Photos 里把新拍的照片拖进共享相册，博客便会自动同步更新，且全站访客无论访问多少张照片都能享受毫秒级响应与电影级无闪烁预览。

---

## 1. 模块能力与技术栈全景

| 层次 | 核心技术 / 组件 | 承担职责 |
| :--- | :--- | :--- |
| 页面与按需开关 | **Astro 7 SSR (`src/pages/albums.astro`) + `getQuasarFeatures()`** | `prerender = false` 服务端直出；自动注入 `<link rel="preload" as="fetch" href="/api/albums?loadedCount=0">` 与 `lh3.googleusercontent.com` 预连接；纯 SSG 模式下自动降级为引导卡片并隐藏导航入口 |
| 边缘代理与安全网关 | **Astro API Route (`src/pages/api/albums.ts`)** | 统一承担 3 项代理职责：相册 JSON 分页索引、缩略图 HTTP/2 & HTTP/3 边缘缓存代理、Google Photos 签名视频流 Range 透传；内置单 IP `1200 req / 60s` 限流与跨站防盗链 |
| 免 OAuth 解析与 KV 压缩 | **`src/lib/kv-refresh.ts` + `src/islands/albums/google-photos.ts`** | 无需 API Key 直接解析 `https://photos.app.goo.gl/{id}` 的 `AF_initDataCallback` 与 `WIZ_global_data`；通过 `CompactPhotoTuple` 精简元组将 KV 存储体积压缩 **85%+**，并支持增量合并续页 |
| 瀑布流客户端引擎 | **Vanilla JS (`src/islands/albums/engine.js`)** | 首屏 100 张 / 续载 +50 张本地缓冲池分批渲染、最短列优先（Shortest-Column-First）5/4/3 列自适应网格、`IntersectionObserver` 600px 提前预载、空闲预热灯箱脚本 |
| 全局零闪烁灯箱 | **`src/islands/lightbox/` + GSAP 3 + `exifreader`** | 站内所有板块（相册、文章、时刻）共享同一套懒加载灯箱：点击原位飞入缩略图 → 离屏 `img.decode()` 高清叠层交叉淡入 → 顶部胶囊「画圈打钩」微动效 → 前端实时解析 EXIF 机身与曝光参数 |
| 定时预热引擎 | **Cloudflare Workers Cron (`src/worker.ts`)** | 配合 `wrangler.toml` 每 15 分钟唤醒一次 `scheduled()` 触发 `refreshAlbumsKv()`，确保全球边缘节点始终命中热缓存 |

---

## 2. 源码目录与核心组件全表

### 2.1 相册页面与服务端代理

| 文件路径 | 核心职责与关键导出 |
| :--- | :--- |
| `src/pages/albums.astro` | 校验 `getQuasarFeatures().enableAlbums`；开启时在 `<head>` 预拉 `/api/albums?loadedCount=0` 并渲染 `Header` + `Masonry` + 加载 `engine.js`；关闭（如纯 SSG 模式）时优雅展示静态模式提示卡片 |
| `src/pages/api/albums.ts` | 相册核心边缘接口，提供三种查询形态：`?loadedCount=0[&cursor=...]`（相册数据分页）、`?mediaUrl=...`（缩略图边缘缓存代理）、`?videoId=...&albumId=...`（签名视频流 Range 透传与 `=dv` 兜底） |
| `src/lib/kv-refresh.ts` | 供 API 路由、Admin 手动刷新与 Workers Cron 共用的底层核心：`fetchInitialAlbumPage()`、`fetchAlbumCursorPage()`、`extractCompactPhotos()`、`hydrateCompactPhotos()`、`mergeFreshInitialAlbumPage()`、`refreshAlbumsKv()`、`refreshAlbumsIncrementalStep()` |

### 2.2 相册孤岛（`src/islands/albums/`）

| 文件路径 | 定位与职责 |
| :--- | :--- |
| `Header.astro` | 读取 `ALBUMS_CONFIG.title` 与 `ALBUMS_CONFIG.subtitle`，渲染相册页顶部标题区 |
| `Masonry.astro` | 渲染 `#masonry-grid` 瀑布流容器与底部的无限滚动触发哨兵 `#scroll-sentinel`（内含 `#loading-spinner`） |
| `engine.js` | 398 行纯 Vanilla JS 渲染引擎：维护 `bufferedPhotos`、`displayPool`、`cardCache` 与 `seenIds`，驱动最短列优先瀑布流、顶栏状态胶囊 `#album-cache-status` 同步、图片淡入与切页自动 `AbortController` 回收 |
| `google-photos.ts` | 独立的纯 TypeScript 无 OAuth 共享相册全量抓取器（导出 `PhotoData` 接口与 `fetchAllPhotos()`），供脚本或构建期批量拉取场景使用，严格使用 `JSON.parse` 禁用 `eval` |
| `style.css` | 瀑布流响应式列间距、引力占位渐变背景、`.is-loaded` 淡入过渡、视频播放角标 `.video-badge` 与深浅主题适配 |

### 2.3 全局灯箱孤岛（`src/islands/lightbox/`）

| 文件路径 | 定位与职责 |
| :--- | :--- |
| `Lightbox.astro` | 挂载在 `BaseLayout` 中的全局模态框外壳（`#lightbox`）与**零成本事件委托桩**（`__quasarLightboxStubBound`）。首屏**不加载**灯箱 JS 和 CSS，直到用户首次点击图片或触发 `window.openLightbox()` / `quasar:open-lightbox` 时，才并行加载 `/styles/lightbox.css` 与 `engine.js` |
| `engine.js` | 704 行核心预览引擎：实现原位 FLIP 飞入/收回动画、双层 `<img>`（`#lb-base-img` + `#lb-temp-img`）零闪烁高清替换、`#lb-hd-status` 胶囊状态机、`injectVideo()` 视频播放、`parseAndShowExif()` 动态 EXIF 解析、键盘（`Esc` / `←` / `→`）与移动端滑动/下拉关闭手势 |
| `style.css` | 灯箱黑曜石毛玻璃背景、底栏 EXIF 信息条、`.hd-status-pill` SVG 描边动画（`.hd-ring-spin` / `.hd-ring-done` / `.hd-check`）与错误提示态样式 |

---

## 3. 从零接入 Google Photos 共享相册（保姆级步骤）

整个接入过程完全免费，不需要开通 Google Cloud 计费，也不需要申请 OAuth 客户端密钥。

### 步骤 1：在 Google Photos 创建公开共享相册

1. 打开手机端或网页版 **Google Photos（Google 相册）**，点击左侧 **相册 → 创建相册**，输入相册名称并添加你想展示的照片或短视频。
2. 进入该相册，点击右上角的 **共享（Share）** 图标，选择 **创建链接（Create link）**。
3. 系统会生成一条形如 `https://photos.app.goo.gl/AbCdEfGhIjKlMnOp8` 的公开短链接。
4. **验证可访问性**：打开浏览器的**无痕/隐私窗口**（未登录任何 Google 账号），粘贴该短链接并回车。只要能正常看到相册里的照片，说明权限设置正确。

> **隐私提示**：请仅将希望公开展示的摄影作品放入此共享相册，切勿把包含个人敏感证件或家庭隐私的照片放进公开分享相册；同时建议在 Google Photos 相册选项中关闭「允许他人添加照片」与「显示位置信息」（若不想暴露拍摄经纬度）。

### 步骤 2：提取 `googleSharedId` 并写入 `src/config.ts`

从刚才复制的短链接 `https://photos.app.goo.gl/AbCdEfGhIjKlMnOp8` 中，截取最后一段路径 `AbCdEfGhIjKlMnOp8`（不含斜杠与域名），填入 `src/config.ts` 的 `ALBUMS_CONFIG`：

```ts
// src/config.ts
export const ALBUMS_CONFIG = {
  nav: 'Albums',
  title: 'Quasar Albums',
  subtitle: '光影流转之处，留存每一个值得回望的瞬间。',
  // 填入 Google Photos 公开分享链接末尾 ID（留空则展示空状态引导）
  googleSharedId: 'AbCdEfGhIjKlMnOp8',
};
```

保存后重启本地开发服务器（或推送部署），访问 `/albums` 即可看到相册照片如瀑布般展开。

### 步骤 3：日常更新照片的极简工作流

配置完成后，以后想往博客相册加新照片时：
- 只需在手机 Google Photos 里把新照片勾选加入这个共享相册，**完全不用改一行代码，也不用重新构建博客**；
- 如果你迫不及待想让新照片立刻出现（不等 12 小时自动 SWR 刷新），可以直接在 `/admin` 后台点击相册缓存增量刷新按钮，秒级同步最新照片。

---

## 4. 四层加速缓存与安全限流架构深度解析

为了让数百甚至数千张照片在任何网络环境下都能秒开，同时保护你的 Cloudflare Worker 免费额度不被恶意脚本刷爆，Quasar 在边缘与客户端构建了严密的四层缓存与安全防线。

### 4.1 边缘与运行时四级缓存流转

当浏览器请求 `GET /api/albums?loadedCount=0` 时，服务端按以下优先级逐层命中：

1. **L1 · Cloudflare 单节点 Edge Cache（`caches.default`，延迟 `< 1ms`）**：
   - `getEdgeCache()` 直接检索当前边缘 PoP 节点的 `caches.default`；命中即立刻返回 JSON，零 KV 读取消耗、零上游请求。
   - 缩略图代理（`?mediaUrl=...`）同样写入 `caches.default`，并附加 `cache-control: public, max-age=31536000, s-maxage=31536000, immutable` 与 `cf: { cacheEverything: true, cacheTtl: 31536000 }`，利用 Cloudflare HTTP/2 与 HTTP/3 多路复用把缩略图永远锁定在边缘。
2. **L2 · Runtime KV 全球共享缓存（`ALBUMS_KV` → `EARTH_TELEMETRY_KV` → `SESSION` → 本地兜底）**：
   - 键名为 `albums:v1:init:${shareId}`（常量 `ALBUM_KV_PREFIX`）。
   - **精简元组压缩（`CompactPhotoTuple` v2）**：KV 里绝不直接存冗长的完整 URL JSON 对象，而是将每张照片压缩为 6 元素数组 `[id, mediaPath, width, height, takenMs, durationMs]`（去掉了重复的 `https://lh3.googleusercontent.com/` 前缀以及 10 个派生分辨率 URL），**单 Key 存储体积直降 85%+**！读取时由 `hydrateCompactPhotos()` 在 Worker 内存中瞬时还原全部 URL。
   - **12 小时 SWR 后台增量合并**：常量 `ALBUM_INIT_TTL_MS = 12 * 60 * 60 * 1000`。若缓存已超过 12 小时，接口依然**立即返回旧数据（`x-albums-cache: KV-STALE-REVALIDATING`）不阻塞访客**，同时通过 `ctx.waitUntil` 在后台调用 `fetchInitialAlbumPage()` 并执行 `mergeFreshInitialAlbumPage()`——把新照片置顶，同时完整保留历史翻页已索引的深层照片，防止后台刷新把上千张的全量索引覆盖回首页 300 张！
3. **L3 · 客户端渐进分批缓冲池与 DOM 节点复用**：
   - 即使 `/api/albums` 一次性返回了 300+ 张照片索引，`src/islands/albums/engine.js` 也不会一口气往 DOM 塞入 300 个 `<img>` 标签，而是先全部存入内存缓冲池 `bufferedPhotos`，再按 `INITIAL_BATCH = 100`（首屏）、`NEXT_BATCH = 50`（后续滚动）切分进 `displayPool`。
   - 同时配合 `cardCache` 复用已创建的卡片 DOM 节点，窗口缩放触发列数重排（5 列 `>=1024px` / 4 列 `>=640px` / 3 列 `<640px`）时无需重新创建图片元素或重新下载；底部的 `#scroll-sentinel` 由 `IntersectionObserver`（`rootMargin: '600px'`）监听，滚到距离底部还有 600px 时就提前展开下一批。
   - **首屏 LCP 极致倾斜**：只有前 6 张（移动端前 4 张，`eagerCutoff`）设置 `loading="eager"` 且前 4 张加 `fetchPriority="high"`，其余全部走 `loading="lazy"` 按需加载。
4. **L4 · 浏览器端单连接 IndexedDB 持久化设计**：
   - 在整个 Quasar 架构中，所有高频大对象客户端缓存（如音乐室 `QuasarMusicDB`、时刻 `QuasarMoments` 等）均严格采用**单连接复用模式（Singleton IDB Connection）**，避免重复 `indexedDB.open()` 造成事务阻塞；而相册缩略图在强缓存 `immutable`（1 年）与 `/api/albums?mediaUrl=` 边缘代理加持下，二次访问直接命中浏览器磁盘缓存与 HTTP Cache，无需在 IndexedDB 里重复存一份占空间的 Base64 副本。

### 4.2 边缘安全与速率限制机制（`src/pages/api/albums.ts`）

因为 `/api/albums` 是面向公网的代理接口，源码内置了 6 道严格的安全护栏：

| 防护项 | 具体参数与实现 | 防御目标 |
| :--- | :--- | :--- |
| **滑动窗口 IP 限流** | `ALBUMS_RL_WINDOW_MS = 60_000`，`ALBUMS_RL_MAX_REQUESTS = 1200`（按 `cf-connecting-ip` 或 `x-forwarded-for` 统计，超限返回 `429` + `Retry-After`） | 既充分满足千张级瀑布流连续浏览，又阻断自动化爬虫高频刷爆 Worker 配额 |
| **跨站防盗链拦截** | 校验请求头 `sec-fetch-site === 'cross-site'` 直接返回 `403` | 禁止第三方网站把你的 `/api/albums` 当免费图床代理使用 |
| **锁定站点 `shareId`** | 严格比对 URL 参数 `shareId` 与 `ALBUMS_CONFIG.googleSharedId`，不一致返回 `403` | 防止攻击者传入任意外部相册 ID 引发代理滥用与 KV 写放大攻击 |
| **上游主机与 MIME 白名单** | `mediaUrl` 仅允许 `https://lh3.googleusercontent.com`；响应头仅放行 `image/jpeg|png|webp|avif|gif` 与 `video/mp4|webm`，并附加 `Content-Security-Policy: default-src 'none'; sandbox` 与 `X-Content-Type-Options: nosniff` | 彻底杜绝 SSRF 探测与伪装 HTML/SVG 的 XSS 攻击 |
| **单图 15 MB 内存上限** | `MAX_MEDIA_BUFFER_BYTES = 15 * 1024 * 1024`，超限返回 `413` | 防止恶意超大响应体触发 Cloudflare Worker 内存 OOM |
| **参数长度与正则校验** | `SAFE_ID_RE = /^[A-Za-z0-9_-]{6,180}$/`，`MAX_CURSOR_LEN = 4096`，`loadedCount` 钳制在 `0 ~ 5000` | 防止超长游标或畸形参数注入 |

---

## 5. Google Photos 视频流解析与 `=dv` 优雅回退

如果你的共享相册里既拍了照片又拍了 Live Photo / 实况短视频，Quasar 会自动识别 `videoMetadata`（`item[9]['76647426']` 中的时长 `durationMs`），并在瀑布流卡片右上角渲染一枚播放角标 `.video-badge`。

点击视频卡片后，播放链路如下：

1. **按需解析签名流媒体地址（`resolveSignedVideoUrl`）**：
   - `/api/albums?videoId={id}&albumId={albumId}&key={shareKey}&fallback={dvFallback}` 会请求单条视频的分享页 HTML，调用 `extractSignedVideoStreamUrl()` 正则提取 `googlevideo.com` / `googleusercontent.com` 的 `/videoplayback?...` 签名流地址。
   - **画质与起播速度智能打分**：
     - `itag=22`（720p Fast-Start H.264 MP4）得分 **100**（起播最快、拖动最稳，默认首选）；
     - `itag=37`（1080p H.264 MP4）得分 **90**；
     - `itag=18`（360p Fast-Start H.264 MP4）得分 **80**；
     - 其他 `video/mp4` 得分 **60**。
   - 提取结果会在 `caches.default` 中缓存 **1200 秒（20 分钟）**，避免重复抓取上游页面。
2. **Range 分段流式透传（解决 IP 绑定与快进卡顿）**：
   - 因为 Google 的 `videoplayback` 签名链接往往绑定解析时的出口 IP，直接把链接重定向给访客浏览器可能会返回 403。因此 `/api/albums` 由 Worker 代理转发客户端的 `Range` 请求头，直接将上游 `206 Partial Content` 视频流与 `content-range` / `accept-ranges` 透传给 `<video>` 标签，支持任意进度条秒拖。
3. **双层 `=dv` 兜底机制**：
   - 如果服务端未能提取到签名流（或上游超时），接口会立刻返回 `302` 重定向至 `safeFallback`（即 `https://lh3.googleusercontent.com/...=dv` 原生下载视频流）；
   - 同时前端灯箱的 `injectVideo()` 也绑定了 `video.onerror` 监听：一旦主视频流播放报错，自动切换为 `item.fallbackVideoSrc`（`=dv`）并重新 `load()` + `play()`，最大程度保证视频可播。

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [音乐室：R2 与排障](12-music-r2-and-diy) | [返回 Wiki 首页](Home) | [云端相册：灯箱与 EXIF](14-albums-lightbox-and-exif) |
