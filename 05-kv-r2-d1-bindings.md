> 🏠 [Wiki 首页](Home) / **云端部署与存储** / `06 / 31`

# KV / R2 / D1 绑定与环境变量铁律

> Dashboard 存储绑定实操指南，彻底分清 Build Variables 与 Runtime Variables / Secrets。

📂 **领域**：云端部署与存储 &nbsp;·&nbsp; 🏷️ **标签**：`#KV` `#R2` `#D1` `#环境变量` &nbsp;·&nbsp; ⏱️ **阅读**：约 5 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/05-kv-r2-d1-bindings)

---

## 1. Dashboard 绑定实操指南：KV、R2 与可选 D1

> **重要提醒**：如果你通过 `wrangler.toml` 部署，一旦在 `wrangler.toml` 中声明了 `[[kv_namespaces]]` 或 `[[r2_buckets]]`，`wrangler deploy` 会以配置文件为准覆盖 Dashboard 绑定。因此建议**二选一**：要么全部在 Dashboard 绑定（保持 `wrangler.toml` 中对应块为注释），要么全部写在 `wrangler.toml` 中（注意不要将含真实 ID 的私人 `wrangler.toml` 推到公开开源仓库）。

### 1. 创建并绑定 KV 命名空间（`SESSION` · 强烈推荐）

KV 用于存储地球气候遥测缓存、云相册首屏索引、后台登录态、WebAuthn Passkey 挑战值、防爆破限流计数器以及动态 CSP 策略覆盖。

**第一步：创建 KV 命名空间**
1. Cloudflare Dashboard 左侧栏点击 **Storage & Databases → Workers KV**。
2. 点击 **Create a namespace**，名称填写 `quasar-blog-session`，点击 **Add**。
3. 记下列表中的 **ID**（32 位十六进制字符串，若需写入 `wrangler.toml` 会用到）。

**第二步：绑定至 Worker**
1. 回到你的 Worker（**Compute → Workers & Pages → `quasar-blog`**）。
2. 进入 **Settings → Bindings**，点击 **+ Add** → 选择 **KV namespace**。
3. **Variable name** 严格填写 `SESSION`（全大写），**KV namespace** 选择刚刚创建的 `quasar-blog-session`，点击 **Deploy / Save**。

> **底层容错顺序**：`src/lib/runtime/index.ts` 按 `['SESSION', 'ADMIN_KV', 'KV', 'EARTH_TELEMETRY_KV']` 顺序探测 KV。如果你复用旧命名空间，叫这 4 个名字之一均可识别，但官方标准统一为 `SESSION`。

### 2. 创建并绑定 R2 存储桶（`MEDIA_BUCKET` · 媒体库与后台上传必需）

R2 负责托管博客的 `public/images/`、`public/moments/`、`public/music/` 以及 3 张 NASA 地球贴图，且 Cloudflare R2 **不收取任何出站带宽费用**。

**第一步：创建 R2 存储桶与自定义域名**
1. Cloudflare Dashboard 左侧栏点击 **Storage & Databases → R2 Object Storage**。
2. 点击 **Create bucket**，Bucket name 填写如 `quasar-media`，Location 选 Automatic，点击 **Create bucket**。
3. 进入新建的存储桶 → 切换至 **Settings** 标签页 → 找到 **Custom Domains** 区域 → 点击 **Connect Domain**。
4. 输入你的媒体子域名（例如 `cdn.example.com`，需托管在当前 Cloudflare 账号的 DNS 下），点击 **Continue → Connect Domain**。等待 1 分钟状态变为 **Active**。
   - **强烈建议绑定自定义域名而非使用 `pub-xxx.r2.dev`**：`r2.dev` 有官方限速、不支持 Cloudflare Image Transformations，且在部分地区稳定性不如自定义域名。

**第二步：绑定至 Worker（供 `/admin` 后台在线上传/删图）**
1. 回到 Worker → **Settings → Bindings** → 点击 **+ Add** → 选择 **R2 bucket**。
2. **Variable name** 严格填写 `MEDIA_BUCKET`，**R2 bucket** 选择 `quasar-media`，保存。

### 3. 可选绑定 D1 关系型数据库（`DB`）

Quasar 的常规博客阅读、KV 缓存与 GitHub 写文章均**不强制依赖 D1**。仅当你希望在纯云端持久化扩展审计日志或自定义结构化数据表时，才需要绑定 D1：

1. 左侧栏点击 **Storage & Databases → D1 SQL Database** → **Create**，名称填写 `quasar-db`。
2. 回到 Worker → **Settings → Bindings** → **+ Add** → **D1 database**。
3. **Variable name** 填写 `DB`（代码兼容顺序：`['DB', 'QUASAR_DB', 'D1']`），选择 `quasar-db` 并保存。

---

## 2. 铁律：Build Variables vs Runtime Variables / Secrets 完全对照表

Cloudflare Workers Builds 中有**两处**极其相似的环境变量配置面板，放错位置会导致「构建时拿不到 CDN 域名」或「线上 `/admin` 提示未配置密码」：

1. **构建期面板（Build Variables）**
   - **Dashboard 路径**：`Worker → Settings → Build → Variables and secrets`
   - **生效时机**：仅在 Git 触发 `pnpm build` 与 `node scripts/sync-r2.mjs` 期间注入 `process.env`，**不会**带入线上 Worker 运行时（除非脚本将其写入构建产物）。
2. **运行期面板（Runtime Variables and Secrets）**
   - **Dashboard 路径**：`Worker → Settings → Variables and Secrets`（或通过命令行 `npx wrangler secret put <KEY>`）
   - **生效时机**：在线上用户访问页面、调用 `/api/*`、或 15 分钟 Cron 触发时注入 `env` 对象。**Type 分为 `Text`（明文可见）与 `Secret`（加密不可逆读取）**。

下表汇总了 `.env.example` 与全站源码中的**全部环境变量**，请严格按列对号入座：

| 变量名 | 存放面板 | 类型 | 必填性 | 作用与取值示例 |
| :--- | :--- | :--- | :--- | :--- |
| `PUBLIC_CDN_URL` | **Build Variables**（推荐同时在 Runtime Text 或 `wrangler.toml [vars]` 保留一份） | Text | 启用 R2 时必填 | 统一 CDN 根域名，如 `https://cdn.example.com`（末尾不加 `/`）。构建期供 `astro.config.mjs` 注入静态常量与 `sync-r2.mjs` 重写链接、注入 CSP 源；运行期供 `middleware.ts` 动态放行 CSP。 |
| `R2_ACCOUNT_ID` | **Build Variables** | Text | 同步 R2 必填 | Cloudflare 32 位 Account ID（Dashboard 右侧栏或 URL 中可见）。 |
| `R2_BUCKET` | **Build Variables** | Text | 同步 R2 必填 | R2 存储桶名称，如 `quasar-media`。 |
| `R2_ACCESS_KEY_ID` | **Build Variables** | Secret | 同步 R2 必填 | R2 S3 API Token 的 Access Key ID。 |
| `R2_SECRET_ACCESS_KEY` | **Build Variables** | Secret | 同步 R2 必填 | R2 S3 API Token 的 Secret Access Key。 |
| `CF_IMAGE_TRANSFORM` | **Build Variables** | Text | 可选（默认 `true`） | 设为 `false` 关闭 `/cdn-cgi/image/...` 自动重写；若账号未开通 Image Transformations 建议设为 `false`（即便开启，前端也有自动回退机制）。 |
| `R2_PRUNE_DIST` | **Build Variables** | Text | 可选（默认 `true`） | 配置 `PUBLIC_CDN_URL` 后默认自动清理 `dist/client` 中已同步至 R2 的媒体副本，避免超出 Workers 静态资源体积限制；设为 `false` 则保留双份。 |
| `QUASAR_RUNTIME_MODE` | **Runtime Variables**（纯 SSG 放 Build） | Text | 可选（CF 自动为 `cloudflare`） | 显式锁定运行模式：`cloudflare` / `local-heavy` / `node-memory` / `no-cache` / `ssg`。 |
| `QUASAR_DEPLOY_TARGET` | **Build Variables** | Text | 可选（build 默认 `cloudflare`） | 指定 Astro 适配器目标：`cloudflare` / `node` / `ssg`。 |
| `QUASAR_ENABLE_DYNAMIC_EARTH` | Build + Runtime | Text | 可选（默认 `true`） | 控制 3D WebGL 地球开关。 |
| `QUASAR_ENABLE_ALBUMS` | Build + Runtime | Text | 可选（默认 `true`） | 控制 `/albums` 与 `/api/albums` 开关；关闭后导航栏与 Sitemap 自动隐藏相册。 |
| `QUASAR_ENABLE_EARTH_TELEMETRY` | Build + Runtime | Text | 可选（默认 `true`） | 控制 `/earth-telemetry.json` 气候遥测开关。 |
| `QUASAR_ENABLE_ADMIN` | Build + Runtime | Text | 可选（默认 `true`） | 控制 `/admin` 与 `/api/admin/*` 全局总开关；设为 `false` 时中间件硬返回 404。 |
| `ADMIN_PASSWORD_HASH` | **Runtime Secrets** | **Secret** | 启用 Admin 必填 | 后台管理员 PBKDF2 密码哈希（`pbkdf2:...`），通过 `pnpm admin:secret` 生成。 |
| `ADMIN_SESSION_SECRET` | **Runtime Secrets** | **Secret** | 启用 Admin 必填 | 至少 32 位随机字符，用于签发与校验管理员 Session Cookie。 |
| `ADMIN_TOTP_SECRET` | **Runtime Secrets** | **Secret** | 可选 | TOTP 2FA（如 Google Authenticator / 1Password）Base32 密钥。 |
| `GITHUB_TOKEN` | **Runtime Secrets** | **Secret** | CF 端使用 Admin 写文章必填 | GitHub Fine-grained PAT（仅授予目标仓库 `Contents: Read and write` 权限）。因为 Workers 无本地磁盘，后台发文章、改配置全靠它直写 GitHub 触发自动重建。 |
| `GITHUB_REPO` | **Runtime Variables** | Text | CF 端使用 Admin 写文章必填 | 目标仓库路径，格式 `owner/repo`（如 `YourName/my-quasar-blog`）。 |
| `GITHUB_BRANCH` | **Runtime Variables** | Text | 可选（默认 `main`） | 后台提交写入的分支名。 |
| `ADMIN_GOOGLE_EMAILS` | **Runtime Secrets** | **Secret** | 可选 | 允许通过 Google OAuth 登录后台的邮箱白名单（多个用英文逗号分隔）。 |
| `GOOGLE_OAUTH_CLIENT_ID` | **Runtime Variables** | Text | 可选 | Google Cloud Console 申请的 OAuth 2.0 Web Client ID。 |
| `CF_ACCESS_TEAM_DOMAIN` | **Runtime Variables** | Text | 可选 | Cloudflare Zero Trust 团队域名（如 `yourteam.cloudflareaccess.com`）。 |
| `CF_ACCESS_AUD` | **Runtime Variables** | Text | 可选 | Cloudflare Access Application 的 AUD 校验标签。 |

> **命令行批量写入 Runtime Secrets 技巧**：如果你已在本机安装并登录 Wrangler（`npx wrangler login`），可以直接用命令行灌入机密，避免手误复制空格：
> ```bash
> npx wrangler secret put ADMIN_PASSWORD_HASH
> npx wrangler secret put ADMIN_SESSION_SECRET
> npx wrangler secret put GITHUB_TOKEN
> ```

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [Workers 接入与源码](04-cloudflare-workers-deploy) | [返回 Wiki 首页](Home) | [R2 同步与排障](06-r2-cdn-sync-and-faq) |
