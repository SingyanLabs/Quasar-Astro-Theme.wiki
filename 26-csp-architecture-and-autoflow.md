> 🏠 [Wiki 首页](Home) / **后台与安全内核** / `27 / 31`

# Strict Nonce CSP 架构与三层自动放行

> 每请求 128-bit Nonce CSP 引擎的六大核心文件职责与三层零配置自动放行机制。

📂 **领域**：后台与安全内核 &nbsp;·&nbsp; 🏷️ **标签**：`#CSP` `#安全` `#Nonce` &nbsp;·&nbsp; ⏱️ **阅读**：约 7 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/26-csp-architecture-and-autoflow)

---

在现代 Web 安全体系中，**Content-Security-Policy（内容安全策略，简称 CSP）** 是抵御跨站脚本攻击（XSS）、恶意第三方脚本注入与数据外泄的最后一道、也是最硬核的浏览器级防线。然而绝大多数个人博客在配置 CSP 时往往陷入两个极端：要么彻底放弃不配，要么为了图省事在 `script-src` 中塞入 `'unsafe-inline'` 与 `'unsafe-eval'`——而一旦开启 `'unsafe-inline'`，CSP 防御 XSS 的核心价值几乎归零。

Quasar v2.0.0 在 `src/middleware.ts` 与 `src/lib/csp-policy.ts` 中构建了一套**面向现代 Astro 孤岛与 ViewTransitions 架构深度定制的 Strict Nonce CSP 引擎**。它默认彻底移除 `script-src` 中的 `'unsafe-inline'`（满足 Mozilla Observatory A+ 评分标准），同时通过**三层自动放行机制**，让你日常写 Markdown 插图、挂 R2 音频、加友链头像时几乎感受不到 CSP 的存在；只有接入第三方评论、统计脚本或嵌入式视频时，才需要用一条命令或在后台点几下完成精准放行。

---

## 1. 整体架构与六大核心文件职责

在修改任何规则之前，先理清 Quasar CSP 引擎在「请求处理 → 策略合成 → 静态兜底 → 违规回传 → 运维工具」五个环节的完整数据流：

| 核心文件路径 | 角色定位 | 关键源码机制 |
| :--- | :--- | :--- |
| `src/middleware.ts` | 动态响应头与 Nonce 注入网关 | 为每一次前台 HTML 请求实时生成 128-bit 随机 `nonce`，重写页面内联 `<script>` 标签并下发 `Content-Security-Policy`、`Reporting-Endpoints`、`Report-To` 及全套安全响应头 |
| `src/lib/csp-policy.ts` | 策略引擎与三层白名单合成器 | 负责域名安全归一化（`normalizeCspOrigin`）、内置与 `PUBLIC_CDN_URL` 放行、全站 Markdown 媒体扫描（`collectSiteMarkdownAutoOrigins`）、单页 HTML 扫描（`extractRenderedMediaOrigins`）及 KV 15 秒内存缓存 |
| `src/lib/csp-defaults.json` | Git 持久化的默认策略基线 | 仓库内置的静态默认配置（默认 `{"mode":"strict","whitelist":[]}`），在未绑定 KV 或 KV 为空时作为基线生效 |
| `public/_headers` | Cloudflare 静态资源与特殊路由兜底 | 为纯静态资源（`/_astro/*`、`/images/*`）、保留老旧事件处理器的 `/classic*` 提供精准匹配的静态安全响应头 |
| `src/pages/api/csp-report.ts` | 浏览器 CSP 违规上报接收端点 | 兼容现代 Reporting API v1 与传统 `csp-report` 格式，内置每 IP 限流（20 次/分钟）、8KB 体积限制、URI 脱敏与 40 条 KV 环形日志 |
| `scripts/csp-policy.mjs` | 本地 CLI 与交互式管理向导（`pnpm csp`） | 零外部依赖脚本，支持命令行增删改查或交互菜单操作，自动双向同步写入 `src/lib/csp-defaults.json` 与 `public/_headers` |

### 1.1 请求生命周期拆解：`src/middleware.ts` 如何注入每请求加密 Nonce

当访客请求博客任意前台页面（例如 `/posts/hello-world`）时，`src/middleware.ts` 按以下精确顺序执行：

1. **特殊路径豁免判定**：
   - `/admin`、`/admin/*` 由 `admin-boot.ts` + `AdminGuard.res` 注入更严苛的后台专属 CSP（`frame-ancestors 'none'`，按需放行 Google OAuth），中间件不重复覆盖。
   - `/classic*`（IE/老旧浏览器兼容页）明确跳过中间件严格 Nonce 注入，交由 `public/_headers` 的专属规则兜底。
   - 若上游响应已经自带 `content-security-policy` 响应头，中间件也会尊重既有策略不覆盖。
2. **基础安全头补全（`ensureHeader`）**：
   因为 Cloudflare Edge Cache（`caches.default.match`）返回的 `Response.headers` 是只读不可变的，中间件会先 `new Headers(response.headers)` 复制一份可变头部，并补齐：
   - `X-Content-Type-Options: nosniff`
   - `Referrer-Policy: strict-origin-when-cross-origin`
   - `X-Frame-Options: SAMEORIGIN`
   - `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()`
   - HTTPS 环境下自动追加 `Strict-Transport-Security: max-age=31536000; includeSubDomains`
   - 首页 `/` 自动注入 `Link: </.well-known/mcp/server-card.json>; rel="describedby"; type="application/json"`（RFC 8615 / MCP 发现头）。
3. **加载生效 CSP 策略与 `PUBLIC_CDN_URL`**：
   调用 `loadActiveCspPolicy(kv)`（15 秒轻量进程内缓存，KV 优先、缺失回退 `csp-defaults.json`），并通过 `extractSafeR2Origin(cfEnv)` 读取你的 R2/CDN 域名。
4. **Strict 模式 Nonce 生成与 HTML 重写**：
   当 `activeCsp.mode === 'strict'` 且响应类型为 `text/html` 时：
   - 调用 ReScript 核心 `AdminCrypto.generateCspNonce()`，用 `crypto.getRandomValues(new Uint8Array(16))` 生成每次请求绝对唯一的 **128-bit Base64URL 随机 Nonce**。
   - 对非 `HEAD` 请求读取完整 HTML 文本，先执行 `extractRenderedMediaOrigins(rawHtml)` 提取当前页额外渲染出的 HTTPS 媒体域，再执行 `injectNonceIntoHtml(rawHtml, nonce)`。
   - `injectNonceIntoHtml` 使用正则 `/<script\b([^>]*)>/gi` 精准扫描所有 `<script>` 开标签，**自动跳过已有 `nonce=` 属性的标签，以及 `type="application/ld+json"` / `type="application/json"` 等结构化数据块**，其余全部注入 `nonce="<随机值>"`，并删除旧的 `content-length` 头以防字节长度失配。
5. **拼装下发最终 CSP 与上报头**：
   - 若当前路径为友链接力页 `/relay`，自动传入 `allowAnyHttpsConnect: true` 允许客户端探测友链连通性。
   - 调用 `buildPublicCspHeader(...)` 生成最终策略字符串，同时附加 `Reporting-Endpoints: csp-endpoint="https://你的域名/api/csp-report"` 与兼容旧版浏览器的 `Report-To` 响应头。

> **安全收益**：在 Strict 模式下，即使攻击者通过某种方式在页面 HTML 中注入了 `<script>alert(1)</script>` 或 `<img src=x onerror=alert(1)>`，因为攻击者永远无法猜中当前请求动态生成的 128-bit 随机 Nonce，浏览器会直接拒绝执行恶意脚本并立刻向 `/api/csp-report` 发送告警。

---

## 2. 深度拆解：三层自动放行机制（为什么几乎不用手动配？）

很多开发者对 Strict CSP 望而却步，是因为担心「每写一篇文章贴张外链图，或者加个新友链头像，就要改一次 CSP 白名单」。Quasar 设计了**三层递进式自动放行引擎**，彻底消除了日常写作的运维摩擦。

### 第一层：内置核心基线 + `PUBLIC_CDN_URL` 置顶放行

在 `src/lib/csp-policy.ts` 的 `listBuiltinAutoAllowedOrigins(r2Origin)` 中，系统首先装载两类可信源：

1. **你的 R2 / 自定义 CDN 域名置顶放行**：
   `extractSafeR2Origin(cfEnv)` 会按优先级依次检查 `cfEnv.PUBLIC_CDN_URL`、`cfEnv.R2_PUBLIC_BASE_URL`、`process.env.PUBLIC_CDN_URL`、`import.meta.env.PUBLIC_CDN_URL` 与构建期常量 `__QUASAR_BUILD_PUBLIC_CDN_URL__`。
   - 贴心容错：内置 `unwrapCdnUrl()` 函数，即使你在后台环境变量里不小心多粘贴了首尾双引号、单引号、反引号，甚至是 Markdown 链接格式 `[cdn](https://cdn.example.com)`，引擎都会自动剥离解包并提取纯净 Origin。
   - 识别成功后，使用 `entries.unshift(...)` 将其**置顶**到自动放行列表首位，赋予 `['img', 'media', 'connect']` 三项权限，在 `/admin/security` 面板中清晰标注为 **`媒体存储 · PUBLIC_CDN_URL（R2 / 自定义 CDN）`**。
2. **10 个主题原生依赖域名 + 动态友链接力域**：
   | 分类 | 自动放行域名 | 放行指令 | 用途说明 |
   | :--- | :--- | :--- | :--- |
   | 基础字体 | `https://fonts.googleapis.com` | `style` | Google Fonts 样式表 |
   | 基础字体 | `https://fonts.gstatic.com` | `font` | Google Fonts 字体文件 |
   | 文章公式 | `https://cdn.jsdelivr.net` | `style`, `font` | KaTeX 数学公式样式与字体（带 SRI 校验） |
   | 音乐引擎 | `https://cdnjs.cloudflare.com` | `script` | `jsmediatags` 音频元信息解析库 |
   | 相册图床 | `https://lh3.googleusercontent.com` | `img`, `media` | Google Photos 公开相册图片与视频 |
   | 3D 地球 | `https://unpkg.com` | `img`, `connect` | 地球贴图与静态纹理 |
   | 3D 地球 | `https://eonet.gsfc.nasa.gov` | `connect` | NASA 自然事件遥测 API |
   | 天气挂件 | `https://api.bigdatacloud.net` | `connect` | 逆地理城市定位接口 |
   | 天气挂件 | `https://api.open-meteo.com` | `connect` | Open-Meteo 实时气象预报 |
   | 天气挂件 | `https://ipwho.is` | `connect` | IP 兜底定位服务 |
   | 友链接力 | 自动读取 `FRIENDS_CONFIG.relay.jsUrl` | `script`, `connect` | 自动解析 Relay 脚本域及其主域/泛子域 |

### 第二层：全站 Markdown 自动扫描（破解 Astro ViewTransitions SPA CSP 锁死难题）

这是一个极其隐蔽却致命的浏览器机制坑点，值得每个 Astro 开发者彻底理解：

> **为什么「只扫描当前页 HTML」在 Astro ViewTransitions 下会失效？**
> 当访客首次打开博客首页 `/` 时，浏览器会记录首页 HTTP 响应头中的 `Content-Security-Policy` 并将其**永久锁定在当前 Document 上下文**。接下来访客点击文章链接时，Astro `ClientRouter`（ViewTransitions）执行的是 **SPA 软切换**——它通过 `fetch()` 拉取目标页 HTML 并替换 `<body>`，**浏览器不会用新页面的 `Content-Security-Policy` 响应头去替换已经锁定的旧策略**！
> 因此，如果首页的 CSP 头里不包含文章页里外链图床的域名，从首页点进文章时图片就会被浏览器拦截，刷新（F5 硬加载）后又诡异地恢复正常！

Quasar 用 `collectSiteMarkdownAutoOrigins()` 从根源上终结了这一顽疾：
- 每次处理 HTML 请求（包括首页 `/`）时，并行扫描全部 5 个 Content Collections（`friends`、`music`、`moments`、`posts`、`notes`），结果在内存中缓存 **5 分钟（`SITE_MD_ORIGINS_TTL_MS = 300_000`）**，上限 80 个域名，几乎零 CPU 开销：
  - `friends`：提取 `data.avatar` → `img`
  - `music`：提取 `data.coverUrl` → `img`、`data.audioUrl` → `media`、`data.lyricUrl` → `connect`
  - `moments`：提取 `data.thumbnail`、`data.images[]` 及正文中的 Markdown/HTML 图片音视频 → `img` / `media`
  - `posts` / `notes`：提取 `data.cover` / `data.image` 及正文 `![...](https://...)` / `<img|video|audio|source src="...">` → `img` / `media`
- 同时叠加 `extractRenderedMediaOrigins(rawHtml)` 扫描当前页渲染出的 `src`、`data-src`、`data-cover`、`data-audio`、`data-lyric`、`poster`、`url(...)` 等属性（上限 48 个域名）。
- **核心安全红线**：第二层自动扫描**永远只放行 `img`、`media`、`connect` 三类非执行资源，绝不自动放宽 `script-src` 或 `frame-src`**！即使某篇文章误引了不受信任的外链图床，也绝不可能演变为脚本执行漏洞。

### 第三层：持久化自定义白名单与自动源黑名单

当你需要接入外部 JS（评论系统、网站统计）或外部 `iframe`（B站、YouTube 视频）时，进入第三层自定义配置：
- **自定义白名单（`whitelist`）**：最多支持 40 条规则，每条包含 `origin`（归一化为 `https://host` 或 `https://*.domain`）、`directives`（7 大指令任意组合）与可选 `note` 备注（≤60 字符）。
- **自动源屏蔽黑名单（`blockedAutoOrigins`）**：最多支持 80 条。如果第一层或第二层自动收录了某个你不想放行的域名（例如你禁用了天气挂件，想彻底封死 `https://ipwho.is`），可在 `/admin/security` 的 CSP 抽屉中一键将其加入屏蔽列表，引擎在 `allowAuto()` 阶段会直接跳过该域名。
- **双模切换（`strict` vs `relaxed`）**：
  - `strict`（默认强烈推荐）：`default-src 'self'`，配合每请求 Nonce 彻底禁用 `script-src 'unsafe-inline'`，严格按三层白名单放行。
  - `relaxed`（兼容调试模式）：为 7 大指令追加 `https:` 通配协议放行，适合你在调试复杂第三方插件时临时定位问题（排障完成后务必切回 `strict` 并改为精准白名单）。

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [工作台与零暴露关闭](25-admin-workbench-and-disable) | [返回 Wiki 首页](Home) | [CSP 速查与排障](27-csp-directives-and-cli) |
