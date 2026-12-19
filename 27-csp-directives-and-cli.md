> 🏠 [Wiki 首页](Home) / **后台与安全内核** / `28 / 31`

# CSP 指令速查、CLI 工具与违规排障

> 七大 CSP 指令与主流第三方插件放行配方、pnpm csp 命令行管理与 DevTools 排障实战。

📂 **领域**：后台与安全内核 &nbsp;·&nbsp; 🏷️ **标签**：`#CSP` `#CLI` `#排障` &nbsp;·&nbsp; ⏱️ **阅读**：约 8 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/27-csp-directives-and-cli)

---

## 1. 七大 CSP 指令速查与主流第三方插件放行配方

### 1.1 7 大可配置指令详解

`ALL_CSP_DIRECTIVES` 定义了全部 7 个面向用户开放的细粒度指令简写（除此之外，`object-src 'none'`、`base-uri 'self'`、`form-action 'self'`、`frame-ancestors 'self'`、`worker-src 'self' blob:`、`manifest-src 'self'` 由引擎硬编码锁死以保证安全底线）：

| 指令简写 | 标准 CSP 指令 | 默认基础值（Strict 模式） | 典型触发与放行场景 |
| :--- | :--- | :--- | :--- |
| `script` | `script-src` | `'self' 'nonce-<随机值>'` | 第三方统计 JS（Umami、Plausible、Cloudflare Web Analytics）、评论组件脚本（Twikoo、Waline）、外部 CDN JS |
| `style` | `style-src` | `'self' 'unsafe-inline'` | 第三方评论样式表、外链 CSS 框架、自定义外部字体样式表 |
| `img` | `img-src` | `'self' data: blob:` | 未经 Markdown 正文直接引用的外链图片（如 JS 动态插入的头像、统计像素点、GitHub Shields 徽章） |
| `media` | `media-src` | `'self' blob:` | 通过 JS 动态加载的外部音频/视频流、HLS `.m3u8` 分片源 |
| `connect` | `connect-src` | `'self'` | `fetch()` / `XMLHttpRequest` / `WebSocket` / `sendBeacon` 目标接口（评论后端 API、统计上报端点、实时数据接口） |
| `font` | `font-src` | `'self' data:` | 第三方 CDN 托管的 `.woff2` / `.ttf` 字体文件（如自建字体 CDN、阿里/霞鹜文楷外部 CDN） |
| `frame` | `frame-src` | `'self'` | 页面内嵌的 `<iframe>`（Giscus 评论框、Bilibili / YouTube 视频播放器、CodePen / Figma 嵌入卡片） |

### 1.2 主流第三方服务一键复制放行配方表

以下是博客最常集成的第三方服务最小权限放行配方（遵循**最小权限原则**，绝不给只需要 `img` 的域名开放 `script`），可直接复制命令在终端运行：

| 第三方服务 | 所需放行域名与精确指令 | 一键 `pnpm csp` 复制命令 |
| :--- | :--- | :--- |
| **Giscus 评论** | `https://giscus.app` (`script,style,frame,connect`) | `pnpm csp -- --add=https://giscus.app --scope=script,style,frame,connect --note="Giscus 评论"` |
| **Twikoo 评论** | 前端 CDN `https://cdn.staticfile.net` (`script,style`) + 自建后端 `https://twikoo.example.com` (`connect,img`) | `pnpm csp -- --add=https://cdn.staticfile.net --scope=script,style --note="Twikoo 前端"`<br>`pnpm csp -- --add=https://twikoo.example.com --scope=connect,img --note="Twikoo 后端"` |
| **Umami 自建统计** | `https://umami.example.com` (`script,connect`) | `pnpm csp -- --add=https://umami.example.com --scope=script,connect --note="Umami 统计"` |
| **Plausible 统计** | `https://plausible.io` (`script,connect`) | `pnpm csp -- --add=https://plausible.io --scope=script,connect --note="Plausible 统计"` |
| **Cloudflare Web Analytics** | `https://static.cloudflareinsights.com` (`script`) + `https://cloudflareinsights.com` (`connect`) | `pnpm csp -- --add=https://static.cloudflareinsights.com --scope=script --note="CF Analytics JS"`<br>`pnpm csp -- --add=https://cloudflareinsights.com --scope=connect --note="CF Analytics 上报"` |
| **Bilibili 嵌入式播放器** | `https://player.bilibili.com` (`frame`) + `https://*.hdslb.com` (`img`) | `pnpm csp -- --add=https://player.bilibili.com --scope=frame --note="B站播放器"`<br>`pnpm csp -- --add=https://*.hdslb.com --scope=img --note="B站封面图"` |
| **YouTube 嵌入式播放器** | `https://www.youtube.com` / `https://www.youtube-nocookie.com` (`frame`) + `https://i.ytimg.com` (`img`) | `pnpm csp -- --add=https://www.youtube-nocookie.com --scope=frame --note="YouTube 隐私嵌入"`<br>`pnpm csp -- --add=https://i.ytimg.com --scope=img --note="YouTube 缩略图"` |
| **外部图床 / 动态徽章** | 如 `https://img.shields.io`、`https://images.unsplash.com`、`https://s2.loli.net` (`img`) | `pnpm csp -- --add=https://img.shields.io --scope=img --note="Shields 徽章"` |

> **通配子域名语法说明**：`normalizeCspOrigin` 明确支持安全的 HTTPS 泛子域语法 `https://*.example.com`（仅限 `https://`，拒绝 `http://*.example.com` 或 `*` 全局通配符），非常适合拥有 `s1`/`s2`/`i0`/`i1` 多节点子域名的图床和视频 CDN。

---

## 2. `pnpm csp` 命令行工具与 `/admin/security` 实时管理实战

Quasar 为不同使用习惯的站长提供了**本地 CLI + 线上可视化后台**两套完全互通的白名单管理方式。

### 2.1 本地命令行与交互式向导（`scripts/csp-policy.mjs`）

`pnpm csp` 不仅会修改 `src/lib/csp-defaults.json`，还会自动调用 `writeCspPolicyAndHeaders()` 同步更新 `public/_headers` 中 `/*` 段落的静态兜底 `Content-Security-Policy` 响应头，并自动读取 `.env` 中的 `PUBLIC_CDN_URL` / `R2_PUBLIC_BASE_URL` 合并展示。

#### 交互式向导模式

直接运行不带参数的命令，进入菜单向导：

```bash
pnpm csp
# 等价于：node scripts/csp-policy.mjs
```

菜单提供 6 项操作：
- `[1]` 切换为严格策略 (`strict` · 默认推荐)
- `[2]` 切换为宽松策略 (`relaxed` · 放行全部 `https:`)
- `[3]` 添加 / 更新白名单域名（支持直接粘贴完整资源 URL，自动截取纯净 `https://host`）
- `[4]` 删除白名单域名
- `[5]` 清空白名单
- `[0]` 退出

#### 非交互式 CLI 参数速查（适合脚本自动化与快速操作）

> **注意**：使用 `pnpm` 或 `npm` 传递 `--` 后的参数时，建议始终保留双横线 `--`。

```bash
# 1. 查看当前 CSP 模式、.env 识别到的 CDN、白名单列表及完整生成的响应头
pnpm csp -- --status

# 2. 添加白名单（--scope 省略时默认放行全部 7 个指令；强烈建议显式收敛范围）
pnpm csp -- --add=https://umami.example.com --scope=script,connect --note="Umami 统计"

# 3. 支持直接传入完整资源链接，脚本会自动校验安全性并提取规范 Origin
pnpm csp -- --add=https://cdn.example.com/assets/logo.webp --scope=img --note="外部图床"

# 4. 移除指定白名单域名
pnpm csp -- --remove=https://umami.example.com

# 5. 切换严格 / 宽松模式并同步 public/_headers
pnpm csp -- --mode=relaxed
pnpm csp -- --mode=strict

# 6. 清空全部自定义白名单
pnpm csp -- --clear

# 7. 手动修改 csp-defaults.json 后，一键重新同步生成 public/_headers
pnpm csp -- --sync
```

提交 `src/lib/csp-defaults.json` 与 `public/_headers` 到 Git 仓库并重新部署后，这套默认基线就会随代码版本永久生效。

### 2.2 线上热更新：`/admin/security` 实时白名单管理

如果博客已经部署在 Cloudflare Workers 上，突然发现某个新加的外链组件被拦截，**不需要改代码、不需要重新构建部署**，直接在线热修复：

1. 登录 `/admin`，进入左侧 **安全态势 Security（`/admin/security`）**。
2. 点击底部抽屉触发按钮 **「CSP 策略与白名单」**，滑出宽幅磨砂配置面板。
3. 面板清晰分为三大区块：
   - **策略模式与实时响应头预览**：一键切换 `Strict` / `Relaxed`，下方实时预览合成后的完整 `Content-Security-Policy` 头（在预览中动态 Nonce 会占位显示为 `'nonce-DYNAMIC_PER_REQUEST'`）。
   - **自动放行源清单**：列出第一层（`PUBLIC_CDN_URL` 置顶 + 10 个内置域 + Relay）与第二层（全站 Markdown 扫描出的外链域），支持一键将不需要的自动源加入屏蔽黑名单（`blockedAutoOrigins`）。
   - **自定义白名单与违规上报日志**：表单新增/勾选 7 大指令/删除白名单，并可直接查看 `/api/csp-report` 最近捕获的最多 40 条浏览器拦截记录（包含触发页面、被拦截指令、被拦截 URI 与源码行号），点击一键清空日志（`clear-csp-reports`）。
4. 点击保存后，前端向 `POST /api/admin/system` 发送 `action: "update-csp"`：
   - **Cloudflare Workers 环境**：写入 KV 键 `admin:security:csp:v1`，并立刻刷新当前 Worker 实例的内存缓存 `cachedPolicy`。
   - **本地 Node 环境**：除了写入本地 KV，服务端还会自动同步落盘更新 `src/lib/csp-defaults.json` 与 `public/_headers`（返回 `syncedFiles: true`），并记录一条 `csp.update` 审计事件。

### 2.3 深度解析：Cloudflare KV 最终一致性保护机制

熟悉 Cloudflare KV 的开发者都知道，KV 是全球分布式**最终一致性（Eventual Consistency）**存储：当你在 `/admin/security` 保存新白名单写入 KV 后，虽然当前处理请求的边缘节点立刻更新了内存缓存，但如果你紧接着在 1~60 秒内立刻刷新后台页面，请求被路由到邻近的另一个边缘 POP 节点时，可能还会读到旧的 KV 缓存副本。

Quasar 在前后端协同做了三层一致性保护：
1. **单实例立即写穿缓存**：`saveActiveCspPolicy()` 在 `kv.put` 完成后，立刻用刚规范化的 `normalized` 对象原地覆盖当前实例的 `cachedPolicy`（TTL 15 秒），保证当前节点零延迟生效。
2. **后台写后直读响应状态**：`POST /api/admin/system` (`action: 'update-csp'`) 会把完整的最新策略对象（含 `updatedAt` 时间戳、最新 `header`、`whitelist`、`blockedAutoOrigins`）直接随 HTTP 200 返回，前端直接使用响应载荷刷新视图，不依赖紧随其后的二次 `GET` 回读。
3. **15 秒轻量缓存窗口**：`loadActiveCspPolicy` 对前台流量采用 15 秒内存缓存（`cachedPolicy`），既避免了高并发 PV 下每次请求都打穿 KV 读配额，又确保线上的白名单热更新在全局各边缘节点最晚 15~60 秒内全部同步生效。

---

## 3. Chrome DevTools CSP 违规排障实战手册

当你发现某个外链图片裂图、评论框一片空白、或者第三方统计没有数据时，不要盲目切到 `relaxed` 模式！按下面 5 步标准排障流程，通常 2 分钟就能精准定位并最小权限修复。

### 第 1 步：打开 DevTools Console 抓取红色拦截原话

在 Chrome / Edge 中按 `F12`（macOS 为 `Cmd + Option + I`）切换到 **Console（控制台）**，筛选 `Errors`，寻找以 `Refused to ... because it violates the following Content Security Policy directive:` 开头的报错。

重点提取报错中的**两个黄金字段**：

```text
Refused to load the script 'https://umami.example.com/script.js'
because it violates the following Content Security Policy directive:
"script-src 'self' 'nonce-AbCdEf123456...' https://cdnjs.cloudflare.com".
```

- **被拦截的目标源**：`https://umami.example.com`
- **触发拦截的指令**：`script-src`（对应 Quasar 简写 `script`）

### 第 2 步：核对 Network 面板的 `blocked:csp` 与真实响应头

1. 切换到 **Network（网络）** 面板，勾选 **Disable cache** 后刷新页面。
2. 找到状态列显示 **`(blocked:csp)`** 的红色请求，记录所有被拦截的请求域名（有时一个插件会同时请求 JS 和 API，分别触发 `script-src` 与 `connect-src`）。
3. 点击第一条 HTML 文档请求（Type 为 `document`），在右侧 **Headers → Response Headers** 中查看实际生效的 `content-security-policy`：
   - 确认 `script-src` 中包含 `'nonce-...'` 且不含 `'unsafe-inline'`（证明 Strict 模式正常接管）。
   - 如果是通过 ViewTransitions 从首页点进来的，请直接查看**首次落地页**的响应头。

### 第 3 步：区分「外部域名被拦」还是「内联脚本/事件处理器被拦」

这是排障中最关键的分水岭：

- **情况 A：外部域名被拦**（报错中出现具体 `https://...` 域名）
  - **解法**：直接按第 3.2 节，使用 `pnpm csp -- --add=<域名> --scope=<对应指令>` 或在 `/admin/security` CSP 抽屉中添加该域名与指令，切勿放开整站 `https:`。
- **情况 B：内联脚本或内联事件处理器被拦**（报错包含 `Refused to execute inline script` 或 `Refused to execute inline event handler`）
  - **常见原因 1**：你在自定义组件或 Markdown HTML 中写了 `<button onclick="doSomething()">` 或 `href="javascript:..."`。Strict Nonce CSP **永远禁止**内联事件属性（Nonce 只能加在 `<script>` 标签上，无法加在 `onclick` 上）。
    - **解法**：改用 `<script>` 块配合 `document.getElementById(...).addEventListener('click', ...)`，中间件会自动为该 `<script>` 注入合法 `nonce`。
  - **常见原因 2**：你在 `BaseLayout` 或页面里通过 `document.createElement('script')` 动态拼接了一段纯内联文本脚本，且没有给它传 `nonce`。
    - **解法**：改为通过静态 `<script>` 模块导入，或尽量避免运行时 `eval` / `new Function` / 拼接内联脚本。
  - **常见原因 3**：纯静态预渲染页绕过了动态中间件，命中的是 `public/_headers` 的兜底策略。
    - **解法**：运行 `pnpm csp -- --sync` 确保 `public/_headers` 已同步最新白名单并重新部署。

### 第 4 步：借助 `/api/csp-report` 捕获访客端隐性拦截

有些拦截只发生在特定浏览器、特定页面或特定访客网络环境中。Quasar 已经全站默认开启了 `Reporting-Endpoints: csp-endpoint="/api/csp-report"` 与 `report-to csp-endpoint`：
- 访客浏览器一旦触发任何 CSP 拦截，会在后台静默发送一条脱敏 JSON 报告到 `POST /api/csp-report`（查询参数与 `#hash` 会被 `sanitizeUri` 自动剥离，不泄露隐私）。
- 你只需定期打开 `/admin/security` → **CSP 策略与白名单** 抽屉，查看 **违规上报日志** 即可掌握全站真实拦截情况。
- 注意：访客本地安装的浏览器插件（如广告拦截器、翻译插件、暗黑模式扩展）有时也会向页面注入未经授权的脚本并产生噪音上报（`sourceFile` 通常以 `chrome-extension://` 或 `moz-extension://` 开头），这类上报属于正常安全拦截，无需将其加入白名单。

### 第 5 步：验证修复结果（含第三方安全评分自检）

白名单生效后，刷新页面确认 Console 零 CSP 报错、Network 零 `(blocked:csp)`，并且可以顺手在以下工具验证你的站点安全基线：
- 在终端用 `curl -sI https://blog.example.com/ | grep -iE 'content-security-policy|strict-transport|x-frame|permissions'` 检查响应头是否完整、且连续两次请求返回的 `'nonce-...'` 值**完全不同**（证明每请求加密随机 Nonce 正常生效）。
- 在 Mozilla HTTP Observatory 或 SecurityHeaders.com 扫描站点，验证默认 Strict Nonce CSP 下的高分安全评级。

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [CSP 架构与自动放行](26-csp-architecture-and-autoflow) | [返回 Wiki 首页](Home) | [孤岛调度与 MCP](28-island-scheduler-and-mcp) |
