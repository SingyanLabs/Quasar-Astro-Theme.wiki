> 🏠 [Wiki 首页](Home) / **后台与安全内核** / `26 / 31`

# Admin 后台：六大工作台、彻底关闭与排障

> 六大在线编辑工作台功能巡礼、在纯静态模式彻底关闭后台（零暴露）及生产排障。

📂 **领域**：后台与安全内核 &nbsp;·&nbsp; 🏷️ **标签**：`#Admin` `#工作台` `#排障` &nbsp;·&nbsp; ⏱️ **阅读**：约 6 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/25-admin-workbench-and-disable)

---

## 1. 六大在线工作台模块巡礼

登录 `/admin` 后，左侧导航栏将 10 个路由清晰组织为 **6 大核心功能模块**，每个模块均有独立 URL 并支持直达与刷新保活：

### 1.1 概览与系统运维（`/admin/overview`）

对应 `OverviewIsland.astro` 与 `/api/admin/system`：
- **运行态全景卡片**：实时显示部署平台（Cloudflare Workers / Node.js）、当前运行时缓存模式（`cloudflare` / `local-heavy` / `node-memory` / `no-cache`）、KV/D1/R2 绑定名称与连通性、内容写入后端（`GitHub` 仓库名或 `Local` 本地磁盘）。
- **一键运维操作**：
  - **刷新地球遥测（`refresh-earth`）**：立即拉取 NASA EONET 自然事件数据并刷新边缘缓存。
  - **刷新相册缓存（`refresh-albums` / `refresh-albums-step`）**：支持分步拉取 Google Photos 公开相册，避免单个 Worker 请求超时。
  - **一键全量刷新（`refresh-all`）**与**清空系统缓存（`clear-cache`）**。

### 1.2 安全态势中心（`/admin/security`）

对应 `SecurityIsland.astro`：
- **全息安全反应堆与等级评估**：根据是否使用 PBKDF2 哈希、是否配置独立 `ADMIN_SESSION_SECRET`、是否启用 TOTP / Passkey / Google OAuth、近 24h/7d 异常登录次数及运行环境版本，综合呈现绿/黄/红三态防护等级。
- **双告警横幅**：
  - 红色紧急横幅：检测到当前 Node.js 存在官方高危安全公告时自动浮现，附带官方公告直达链接。
  - 黄色异常提醒：近 24 小时出现多次登录失败时提醒核查，点击「标记已读」（`ack-security-warn`）后记录确认时间戳并平滑恢复绿态。
- **全局注销所有设备**：点击右上角「注销所有设备」按钮，调用 `DELETE /api/admin/auth?all=1`，将当前时间戳写入 KV `admin:security:revoked_before`，所有已签发在其他手机或电脑上的会话会在下一次请求时立刻失效。
- **三大底部磨砂滑出抽屉**：
  1. **近期登录审计**：展示最近 60 条环形审计事件（时间戳、动作类型如 `LOGIN_PASSWORD` / `LOGIN_GOOGLE` / `PASSWORD_FAIL` / `TOTP_REPLAY` / `csp.update`、状态、客户端 IP 与详情）。
  2. **核心程序与版本**：列出 Astro、ReScript、Three.js、GSAP 等核心依赖版本清单。
  3. **CSP 策略与白名单**：可视化查看自动放行源、热增删自定义域名白名单、屏蔽误收录的自动源、切换 Strict/Relaxed 模式，并查阅 `/api/csp-report` 收集的最近 40 条浏览器违规上报。

### 1.3 五大内容集合在线编辑器（`/admin/posts` · `moments` · `notes` · `music` · `friends`）

对应 `EditorIsland.astro` + `/api/admin/content` + `/api/admin/lyrics`：
- **统一工作流**：左侧文件列表按中文拼音倒序排列（`localeCompare(..., 'zh-CN')`），支持新建 `.md`/`.mdx` 文件、搜索过滤、Markdown 源码编辑与保存提交（GitHub 模式支持自定义 Commit Message）。
- **音乐 LRC 歌词联动**：在 `/admin/music` 编辑任意曲目时，界面会自动读取 Frontmatter 中的 `lyricUrl`，调用 `/api/admin/lyrics` 加载对应 `.lrc` 文件内容；如果歌词存放在本地 `public/`、GitHub 仓库或 R2 中，可以直接在同一界面修改并保存，外链歌词则提供经过 SSRF 过滤的只读预览。

### 1.4 站点配置在线热编辑（`/admin/config`）

复用了 `EditorIsland.astro`，定向锁定仓库核心配置文件 `src/config.ts`：
- 在线修改站点标题、导航栏、友链配置、相册地址、地球参数或 SEO 验证文件列表。
- 为防止误操作导致全站崩溃，`admin-storage.ts` 在服务端硬编码禁止对 `config` 集合执行 `DELETE` 操作（调用删除会直接返回错误「不允许删除站点配置文件」）。

### 1.5 双模媒体库（`/admin/media`）

对应 `MediaIsland.astro` + `/api/admin/media`：
- **严格上传安检**：服务端不信任浏览器提交的 `file.type`，而是先校验扩展名黑名单（严禁 `svg`/`svgz`/`html`/`htm`/`xhtml`/`xml`/`js`/`mjs`/`cjs`/`php`/`sh`），再对照 `ALLOWED_UPLOAD_MIME_BY_EXT` 白名单（支持 `jpg`/`jpeg`/`png`/`webp`/`gif`/`avif`、音频 `mp3`/`m4a`/`wav`/`flac`/`ogg`、视频 `mp4`/`webm`、歌词 `lrc`/`txt` 与 `pdf`），最后对图片执行 **Magic Bytes 文件头二进制验真**（例如 PNG 必须以 `89 50 4E 47` 开头，WebP 必须匹配 `RIFF....WEBP`），彻底杜绝伪造后缀的 XSS 载荷上传。
- **高效管理**：支持前缀筛选、分页游标加载、缩略图预览、一键复制 Markdown 图片语法或直链 URL，以及安全删除。

### 1.6 后台设置与免密凭据管理（`/admin/settings`）

对应 `SettingsIsland.astro`：
- 集中管理已绑定的 Passkey 通行密钥与硬件安全密钥（查看算法、绑定时间、新增与吊销，强制 10 分钟 Step-Up 会话新鲜度）。
- 管理 Google 一键免密登录配置（本地 Node 模式下支持表单直写 `.env` 并热生效；Cloudflare 模式下清晰展示当前配置状态与 Dashboard 配置指引）。

---

## 2. 彻底关闭管理后台（零暴露与纯静态模式）

如果你习惯纯本地 Git 写作、完全不需要在线 `/admin` 后台，或者打算部署为纯静态站点（GitHub Pages / Cloudflare Pages 纯静态 / Vercel Static），Quasar 提供了**一键硬关闭机制**，确保 `/admin` 及其所有 API 对外彻底隐身。

### 2.1 使用内置 CLI 一键开关

```bash
# 彻底关闭管理后台（自动将 QUASAR_ENABLE_ADMIN=false 写入配置）
pnpm admin:off

# 需要时重新开启
pnpm admin:on

# 查看当前全站功能开关与运行时状态
pnpm status
```

### 2.2 通过环境变量关闭（Cloudflare Workers / CI 推荐）

在 Cloudflare Workers 的 **Variables and Secrets**（或本地 `.env`）中设置：

```env
QUASAR_ENABLE_ADMIN=false
```

`src/lib/runtime/features.ts` 中的 `parseBoolEnv` 支持 `0` / `false` / `off` / `no` / `disable` / `disabled` 任意假值。关闭后，全局中间件 `src/middleware.ts` 会在请求生命周期最前端直接拦截所有 `/admin`、`/admin/*` 与 `/api/admin/*`（包含密码登录、Google OAuth 与 WebAuthn 接口），统一返回带 `Cache-Control: private, no-store` 与 `X-Robots-Tag: noindex, nofollow` 的 **HTTP 404 Not Found**，不泄露任何后台存在痕迹。

### 2.3 纯 SSG 静态站构建

当你执行 `pnpm build:ssg`（或设置 `QUASAR_RUNTIME_MODE=ssg` / `QUASAR_DEPLOY_TARGET=ssg`）时，`getQuasarFeatures()` 会自动将 `enableAdmin`、`enableAlbums` 与 `enableEarthTelemetry` 全部默认关闭，零服务端适配器导出纯静态产物。

---

## 3. 生产环境高频故障排障手册

| 报错现象 / HTTP 状态码 | 根因定位 | 精确解决步骤 |
| :--- | :--- | :--- |
| **访问 `/admin` 返回 `404 Not Found`** | 1. 未配置 `ADMIN_PASSWORD_HASH`（或 `ADMIN_PASSWORD`）<br>2. 设置了 `QUASAR_ENABLE_ADMIN=false` 或处于 `ssg` 模式 | 运行 `pnpm admin:secret` 生成哈希并写入 `.env` 或 Cloudflare Worker Secrets；检查 `QUASAR_ENABLE_ADMIN` 未设为 `false` 后重新部署。 |
| **登录报 `500`：「迭代轮数超过 Cloudflare Workers 100,000 轮限制」** | `ADMIN_PASSWORD_HASH` 第二段轮数 > `100000`（如旧版 200,000 轮），触发了 CF Web Crypto 硬限制 | 重新运行 `pnpm admin:secret` 生成标准 `pbkdf2:100000:...` 哈希，执行 `pnpm wrangler secret put ADMIN_PASSWORD_HASH` 覆盖旧值。 |
| **TOTP 验证码总是提示错误或「已被使用」** | 1. 手机/电脑系统时间偏差超过 ±30 秒<br>2. 同一 30 秒周期内重复提交了刚用过的 6 位码（触发 `consumeTotpCode` 防重放） | 开启设备「自动设置日期与时间」；若刚提交过该验证码，等待下一周期（最多 30 秒）生成新 6 位码后再提交。 |
| **登录或保存内容返回 `403 非法跨站请求来源`** | `AdminGuard.verifySameOrigin` 校验到 `Origin`/`Referer` 的 Host 与 `request.url` 的 Host 不一致（常见于反向代理未透传 `Host` 或混用 `www` 与根域名） | 确认访问域名与反代配置一致；若前置了 Nginx/Caddy，确保正确透传 `Host` 与 `X-Forwarded-Proto` 请求头。 |
| **绑定/删除 Passkey 或修改 Google 配置报 `403` (`STEP_UP_REQUIRED`)** | 触发 10 分钟提权新鲜度保护（`requireFreshSession`），当前会话签发时间已超过 600 秒 | 点击右上角退出登录，重新登录后在 10 分钟内完成密钥绑定或配置修改。 |
| **Passkey 注册失败或登录页不显示 Passkey 按钮** | 1. 使用了非 `localhost` 的 HTTP 地址（如局域网 IP）<br>2. 线上未绑定 KV `SESSION`，重启后公钥丢失 | 线上必须通过 HTTPS 访问，本地开发必须使用 `http://localhost:4321`；在 Cloudflare Worker 中正确绑定 KV `SESSION`。 |
| **Google 登录弹窗报 `Error 400: origin_mismatch` 或 `403 不在管理员白名单内`** | 1. Google Cloud Console 的「已获授权的 JavaScript 来源」未包含当前精确协议+域名<br>2. 当前谷歌账号邮箱未写入 `ADMIN_GOOGLE_EMAILS` | 核对 Cloud Console 中的 Origin（不含末尾 `/`），等待 5 分钟配置生效；检查 `ADMIN_GOOGLE_EMAILS` 拼写并用英文逗号分隔多个邮箱。 |
| **GitHub 模式保存文章报 `403` / `404` / `409`** | `403`：PAT 缺少 `Contents: Read and write` 权限或未勾选该仓库<br>`404`：`GITHUB_REPO` 格式错误或 `GITHUB_BRANCH` 不存在<br>`409`：文件在外部被修改导致 `sha` 冲突 | 检查 `GITHUB_REPO` 是否严格为 `owner/repo`；核对 Fine-grained PAT 权限与有效期；遇到 `409` 刷新编辑器重新拉取最新 `sha` 后再保存。 |
| **连续输错密码被锁 `429 Too Many Requests`** | 触发每 IP 5 次失败锁定 15 分钟的分布式限流 | 等待 15 分钟自动解封；若急需立刻解封，可在 Cloudflare Dashboard → KV → `SESSION` 命名空间中手动删除键 `admin:rl:<你的IP>`。 |

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [五种鉴权与存储写入](24-admin-auth-and-storage) | [返回 Wiki 首页](Home) | [CSP 架构与自动放行](26-csp-architecture-and-autoflow) |
