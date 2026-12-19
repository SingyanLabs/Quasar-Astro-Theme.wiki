> 🏠 [Wiki 首页](Home) / **后台与安全内核** / `25 / 31`

# Admin 后台：五种登录鉴权与云端写入

> Passkey、TOTP、OAuth 等五种登录鉴权实操，以及 GitHub Fine-grained PAT、KV 与 R2 写入绑定。

📂 **领域**：后台与安全内核 &nbsp;·&nbsp; 🏷️ **标签**：`#鉴权` `#GitHub PAT` `#Admin` &nbsp;·&nbsp; ⏱️ **阅读**：约 9 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/24-admin-auth-and-storage)

---

## 1. 五种登录鉴权方式全套实操教程

Quasar `/admin` 支持 **5 种身份认证方式**，它们既可以循序渐进叠加，也可以在生产环境按需组合。

| 编号 | 鉴权方式 | 必需环境变量 / 绑定 | 适用场景与安全等级 |
| :--- | :--- | :--- | :--- |
| **1** | **密码登录（必选基线）** | `ADMIN_PASSWORD_HASH`、`ADMIN_SESSION_SECRET` | 激活 `/admin` 的最低前提；没有密码哈希时 `/admin` 默认返回 404 |
| **2** | **TOTP 2FA 双重验证** | `ADMIN_TOTP_SECRET` | 强烈推荐的生产基线，防密码泄露与撞库 |
| **3** | **Passkey / 硬件安全密钥** | Cloudflare KV `SESSION`（本地自动回退内存/文件 KV） | 日常高频登录首选：Touch ID / Face ID / Windows Hello / YubiKey 一键免密 |
| **4** | **Google 一键免密登录** | `GOOGLE_OAUTH_CLIENT_ID`、`ADMIN_GOOGLE_EMAILS` | 跨设备/新电脑免输密码，仅放行白名单已验证邮箱 |
| **5** | **Cloudflare Access Zero Trust** | `CF_ACCESS_TEAM_DOMAIN`、`CF_ACCESS_AUD` + CF Zero Trust 策略 | 边缘零信任前置闸机，未过身份验证的流量甚至碰不到 Worker 代码 |

### 1.1 方式一：PBKDF2 密码登录（必选基线）

只要配置了 `ADMIN_PASSWORD_HASH`（且 `QUASAR_ENABLE_ADMIN` 不为 `false`），`resolveAdminRuntime` 就会将 `runtime.enabled` 置为 `true`。

登录请求发送到 `POST /api/admin/auth` 后，内部执行严格的状态机：
1. **同源防 CSRF 校验**：`verifySameOrigin(request)` 核对 `Origin` 或 `Referer` 的 Host 与当前站点完全一致。
2. **分布式防爆破限流**：通过 `cf-connecting-ip`（或 `x-forwarded-for` 首段）识别客户端 IP，查询 KV 键 `admin:rl:<ip>`。同一 IP 连续失败 **5 次**后，触发 **15 分钟（900 秒）** 强制锁定并返回 HTTP `429 Too Many Requests`，同时记录 `LOGIN_BLOCKED` 审计日志。
3. **恒定时间密码校验**：调用 `AdminCrypto.verifyPassword` 派生 PBKDF2-SHA256 哈希并以 `timingSafeEqualBytes` 逐字节异或比对。
4. **签发 7 天无状态会话**：校验通过后清空该 IP 的限流计数，调用 `createSessionToken` 签发格式为 `<base64url(payload)>.<base64url(HMAC-SHA256)>` 的令牌（载荷包含 `sub: "admin"`、`iat`、`exp = iat + 604800` 及 128-bit 随机 `jti`），通过 `Set-Cookie` 写入 `__Host-quasar_admin_session`。

### 1.2 方式二：TOTP 6 位动态码双重验证

配置 `ADMIN_TOTP_SECRET` 后，`runtime.totpRequired` 自动变为 `true`，登录界面会自动展开 6 位验证码输入框。

- **标准兼容**：严格遵循 RFC 6238（HMAC-SHA1、6 位数字、30 秒步长），容忍 `[-1, 0, +1]` 共 3 个时间窗口（±30 秒时钟偏差）。
- **防重放保护（`consumeTotpCode`）**：这是普通博客常忽略的高级防护——即使攻击者窃听了你刚刚提交的 6 位动态码，在同一个 30 秒周期内也无法二次复用。服务端会将 `SHA-256("<stepBucket>:<code>")` 写入 KV 键 `admin:security:totp_used:<hash>`（TTL 120 秒），重复提交会直接返回 `401` 并记录 `TOTP_REPLAY` 阻断事件。

### 1.3 方式三：Passkey 通行密钥与硬件安全密钥（WebAuthn）

Quasar 的 `/api/admin/webauthn` 端点**完全基于原生 Web Crypto API 手写实现**，不依赖任何沉重的第三方 FIDO2 库，完美运行在 Cloudflare Workers 边缘节点。

#### 前置条件
1. 线上环境必须使用 **HTTPS 域名**（WebAuthn 规范硬性要求；本地开发允许 `http://localhost:4321`，但不能用局域网 IP 如 `http://192.168.1.x`）。
2. 线上环境必须在 `wrangler.toml` 或 Cloudflare Dashboard 中绑定 KV 命名空间 **`SESSION`**（用于持久化存储公钥列表 `admin:webauthn:credentials:v1` 与已消费的 Challenge 防重放记录 `admin:webauthn:used_chal:*`）。本地 Node 模式会自动使用本地回退 KV。

#### 分步绑定指南
1. 先使用「密码 + TOTP」登录 `/admin`。
   > **注意 Step-Up 新鲜度要求**：出于账号安全，新增或删除 WebAuthn 密钥属于高危提权操作，服务端会调用 `requireFreshSession(session, 600)` 检查当前会话是否在 **最近 10 分钟内签发**。如果你的登录会话已经超过 10 分钟，系统会返回 `code: "STEP_UP_REQUIRED"`，此时只需退出并重新登录一次即可。
2. 在左侧导航栏点击 **后台设置（`/admin/settings`）**，找到 **Passkey / 硬件安全密钥** 卡片。
3. 选择密钥类型：
   - **Passkey 通行密钥**（`kind: 'passkey'`）：调用设备内置生物识别（macOS Touch ID、iPhone Face ID、Windows Hello、Android 指纹或 1Password/iCloud 钥匙串同步通行密钥）。
   - **硬件安全密钥**（`kind: 'security-key'`）：调用外置 USB / NFC FIDO2 密钥（如 YubiKey 5、Google Titan 等）。
4. 输入设备备注名（例如 `MacBook Pro Touch ID` 或 `YubiKey 5C NFC`），点击注册并按浏览器弹窗完成生物验证或轻触安全密钥。
5. 服务端会验证 5 分钟有效期的 HMAC-SHA256 签名 Challenge 令牌、提取 SPKI DER 格式公钥（支持 **ES256 `-7`** 椭圆曲线 P-256 与 **RS256 `-257`** RSA 算法），并将元数据存入 KV。
6. **后续免密登录**：下次访问 `/admin` 时，登录页会自动检测到已绑定的 Passkey / 安全密钥并展示免密登录按钮。点击后完成一次指纹/面容验证，后端自动执行 ASN.1 DER 到 IEEE P1363 签名格式转换与 `crypto.subtle.verify` 验签，通过后直接签发 7 天管理员会话（绕过手动输入密码与 TOTP）。

### 1.4 方式四：Google OAuth 一键免密登录

接入 Google Identity Services（GIS）后，你在已登录 Chrome 谷歌账号的设备上访问 `/admin`，即可直接点击「使用 Google 账号登录」。服务端 `/api/admin/google-auth` **绝不轻信前端传来的邮箱字段**，而是严格遵循「先拉取 Google 官方 JWKS 验签 RS256，再校验 `iss` / `aud` / `exp` / `nbf` / `iat` / `email_verified`，最后比对白名单邮箱」的零信任流程。

#### 第一步：在 Google Cloud Console 创建 OAuth 2.0 客户端 ID

1. 访问 [Google Cloud Console](https://console.cloud.google.com/)，创建一个新项目（如 `Quasar Blog Admin`）或选中已有项目。
2. 在左侧菜单进入 **APIs & Services（API 和服务）** → **OAuth consent screen（OAuth 同意屏幕）**（新版控制台路径为 **Google Auth Platform → Branding / Audience**）：
   - User Type 选择 **External（外部）**。
   - 填写应用名称（如 `Quasar Admin`）、用户支持邮箱和开发者联系邮箱，保存即可（个人博客只需保持 Testing 或发布为 Production，因为只请求基础 OpenID 邮箱信息，无需提交 Google 敏感权限审核）。
3. 进入 **Credentials（凭据）**（或 **Google Auth Platform → Clients**）→ 点击 **Create Credentials（创建凭据）** → 选择 **OAuth client ID（OAuth 客户端 ID）**。
4. Application type 选择 **Web application（Web 应用）**，名称填写 `Quasar Admin Web`。
5. **最关键一步：填写 Authorized JavaScript origins（已获授权的 JavaScript 来源）**：
   - 添加你的生产博客域名（不含末尾斜杠）：
     ```text
     https://blog.example.com
     ```
   - 如需在本地测试，同时添加：
     ```text
     http://localhost:4321
     http://localhost
     ```
   > **提示**：GIS 前端弹窗模式使用的是 ID Token 回调，**不需要**填写 Authorized redirect URIs，只需确保 **Authorized JavaScript origins** 与浏览器地址栏的 `origin` 逐字一致即可。
6. 点击 **Create（创建）**，复制生成的 **Client ID**（格式必定以 `.apps.googleusercontent.com` 结尾）。

#### 第二步：配置环境变量

- **生产环境（Cloudflare Workers Dashboard → Settings → Variables and Secrets）**：
  - 添加 Text 变量：`GOOGLE_OAUTH_CLIENT_ID` = `1234567890-xxxxxxxx.apps.googleusercontent.com`
  - 添加 **Secret** 机密：`ADMIN_GOOGLE_EMAILS` = `you@gmail.com`（支持多个管理员邮箱，用英文逗号分隔，如 `alice@gmail.com,bob@example.com`，后端会自动转小写去空格）
- **本地 Node 环境**：
  - 可直接写入项目根目录 `.env`；
  - 更方便的是，在本地登录 `/admin/settings` 后，直接在「Google 一键登录」卡片中填入 Client ID 和邮箱并点击保存——`/api/admin/google-auth` 的 `PUT` 接口（需 10 分钟内新鲜会话）会自动调用 `upsertEnvContent` 写入 `.env` 并同步更新当前 Node 进程的 `process.env`，**无需重启开发服务器即可立即生效**！

> **关于后台 CSP 自动放行**：你完全不用手动为 Google 登录改 CSP！在 `AdminGuard.res` 的 `buildAdminCspHeader` 中，一旦检测到 `googleAuthEnabled === true`，会自动向 `/admin` 的 CSP 精准注入 `https://accounts.google.com/gsi/client`（script）、`https://accounts.google.com/gsi/style`（style）与 `https://accounts.google.com/gsi/`（connect / frame）；未开启时则完全不放行，保持最小攻击面。

### 1.5 方式五：Cloudflare Access Zero Trust 边缘前置零信任

如果你希望给 `/admin` 加上一道「企业级外层护城河」——让未授权访问者连登录表单和 Worker 代码都完全碰不到，可以在 Cloudflare 边缘层部署 **Cloudflare Access（Zero Trust）**。

#### 第一步：在 Cloudflare Zero Trust 创建 Self-hosted Application

1. 登录 [Cloudflare Zero Trust Dashboard](https://one.dash.cloudflare.com/)。
2. 在左侧导航进入 **Access** → **Applications** → 点击 **Add an application** → 选择 **Self-hosted**。
3. 填写应用基础信息：
   - **Application name**：`Quasar Blog Admin`
   - **Session Duration**：建议 `24 hours` 或 `7 days`
   - **Application domain**：
     - Subdomain & Domain 选择你的博客域名（如 `blog.example.com`）
     - **Path** 填写 `admin`（匹配 `/admin` 及 `/admin/*`）；再点击 **Add domain** 增加一条同域名 Path 为 `api/admin` 的规则，确保 API 路径同步受护。
4. 点击 **Next** 配置访问策略（Policy）：
   - **Policy name**：`Allow Owner Only`
   - **Action**：`Allow`
   - **Configure rules → Include**：选择 `Emails`，填入你自己的邮箱（推荐配合 Cloudflare One-Time PIN 邮件一次性验证码、GitHub 或 Google IdP 登录）。
5. 保存应用后，在应用详情页的 **Overview** 中复制 **Application Audience (AUD) Tag**（一长串 64 位十六进制哈希）。
6. 在左侧 **Settings → Custom Pages** 或 **Authentication** 页面顶部查看你的 **Team Domain**（格式为 `your-team-name.cloudflareaccess.com`）。

#### 第二步：在 Worker 中配置环境变量

在 Cloudflare Workers 的 **Variables and Secrets** 中添加两个 Text 变量（`src/lib/admin-auth.ts` 的 `resolveAdminRuntime` 会自动读取它们）：

- `CF_ACCESS_TEAM_DOMAIN` = `your-team-name.cloudflareaccess.com`
- `CF_ACCESS_AUD` = `<你的 64 位 AUD Tag>`

配置完成后，任何访客请求 `https://blog.example.com/admin` 时，Cloudflare 全球边缘节点会先将其拦截到 Zero Trust 身份验证页；只有通过你的 Access 策略（例如验证邮箱 OTP 或企业 IdP）后，边缘节点才会放行请求并附带签名 JWT 头部 `Cf-Access-Jwt-Assertion` 转发至 Worker，与 Quasar 内部的 `__Host-quasar_admin_session` 形成**边缘 + 应用双层零信任纵深防御**。

---

## 2. 在线写入与存储绑定：GitHub Fine-grained PAT、KV 与 R2

`/admin` 的内容和媒体读写采用**双模自适应架构**，在本地开发和云端无服务器环境中无缝切换。

### 2.1 双模内容存储判定逻辑（`src/lib/admin-storage.ts`）

`resolveAdminRuntime` 的判定规则非常直白：

```ts
const storageMode: 'github' | 'local' = githubToken && githubRepo ? 'github' : 'local';
```

- **Local 本地磁盘模式**：未配置 `GITHUB_TOKEN` / `GITHUB_REPO` 时，直接通过 `node:fs/promises` 读写项目根目录下的 `src/content/<collection>/*.md` 与 `src/config.ts`（并做 `full.startsWith(root)` 路径逃逸防线校验）。适合本地 `pnpm dev` 或 VPS Node 自托管部署。
- **GitHub 原子提交模式**（Cloudflare Workers 线上必选）：由于 Cloudflare Workers 没有可写本地文件系统，配置 `GITHUB_TOKEN` + `GITHUB_REPO` + `GITHUB_BRANCH` 后，每次在 `/admin` 点击保存或删除，都会通过 `AdminGitHub.res` 调用 GitHub Contents API 自动完成 Base64 编码与 Git Commit；提交推送到仓库后，Cloudflare Workers Builds / Git 集成即可自动触发增量构建上线。

### 2.2 创建最小权限 GitHub Fine-grained Personal Access Token

**强烈建议**使用 GitHub 新一代 **Fine-grained PAT**，绝不要使用拥有全账号所有仓库读写权限的 Classic Token！按以下步骤精确授权：

1. 登录 GitHub，点击右上角头像 → **Settings** → 左侧最底部 **Developer settings** → **Personal access tokens** → **Fine-grained tokens**。
2. 点击 **Generate new token**：
   - **Token name**：`quasar-blog-admin-prod`
   - **Expiration**：按安全习惯选择 90 天或 1 年（到期前记得轮换）
   - **Repository access**：务必勾选 **Only select repositories**，在下拉框中**仅选择你的博客源码仓库**。
3. 展开 **Permissions → Repository permissions**：
   - 找到 **Contents**，将权限从 `No access` 改为 **`Read and write`**（GitHub 会自动附带只读的 `Metadata: Read-only`）。
   - 其余所有权限（Actions、Issues、Pull requests、Secrets、Workflows 等）全部保持 `No access`！
4. 点击页面底部 **Generate token**，立即复制以 `github_pat_` 开头的密钥。

#### 写入环境变量清单

| 变量名 | 类型 | 示例值 | 说明 |
| :--- | :--- | :--- | :--- |
| `GITHUB_TOKEN` | **Secret** | `github_pat_11ABC...` | 上一步生成的 Fine-grained PAT |
| `GITHUB_REPO` | Text | `your-username/your-blog-repo` | `owner/repo` 格式，不含 `https://github.com/` |
| `GITHUB_BRANCH` | Text | `main` | 可选，默认为 `main` |

### 2.3 KV `SESSION` 命名空间绑定

Cloudflare KV 是 `/admin` 开启高级安全与运维能力的底座，以下功能均依赖 KV：
- 分布式防爆破登录限流（`admin:rl:<ip>`）
- 单会话精确吊销黑名单（`admin:security:jti_revoked:<jti>`）与全设备一键注销时间戳（`admin:security:revoked_before`）
- TOTP 动态码防重放记录（`admin:security:totp_used:*`）
- Passkey / 硬件安全密钥公钥持久化（`admin:webauthn:credentials:v1`）
- 60 条环形安全审计日志（`admin:security:audit:v1`）
- 动态 CSP 白名单（`admin:security:csp:v1`）与违规上报记录（`admin:security:csp_reports:v1`）

`resolveAdminRuntime` 会按优先级自动查找名为 **`SESSION`**、**`ADMIN_KV`** 或 **`KV`** 的绑定。在 `wrangler.toml` 中推荐标准写法：

```toml
[[kv_namespaces]]
binding = "SESSION"
id = "<你的_KV_Namespace_ID>"
```

也可以直接在 Cloudflare Dashboard → Worker → **Settings → Bindings → Add → KV namespace** 中将变量名设为 `SESSION` 并指向你的命名空间。

### 2.4 R2 `MEDIA_BUCKET` 对象存储绑定与 `PUBLIC_CDN_URL`

媒体库（`/api/admin/media`）同样支持双模：
- 在 Cloudflare Workers 上，检测到 R2 绑定后自动切换为 `mediaBackend = 'r2'`。`resolveR2FromEnv` 会按顺序自动识别名为 `MEDIA_BUCKET`、`R2`、`BUCKET`、`R2_BUCKET`、`ASSETS_BUCKET`、`MEDIA` 的绑定（推荐标准命名 **`MEDIA_BUCKET`**）。
- 在本地 Node 模式下若未绑定 R2，自动降级为 `mediaBackend = 'local'`，文件保存在 `public/images/uploads/`，通过 `/images/uploads/...` 访问。

在 `wrangler.toml` 中绑定 R2 并配置公网访问域名：

```toml
[[r2_buckets]]
binding = "MEDIA_BUCKET"
bucket_name = "quasar-blog-media"

[vars]
PUBLIC_CDN_URL = "https://cdn.example.com"
```

> 配置 `PUBLIC_CDN_URL` 后，不仅媒体库上传成功后会自动返回 `https://cdn.example.com/<key>` 直链，全站 CSP 引擎还会自动将该域名置顶放行至 `img-src`、`media-src`、`connect-src`（详见第 11 章）。

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [Admin 架构与 TOTP](23-admin-architecture-and-totp) | [返回 Wiki 首页](Home) | [工作台与零暴露关闭](25-admin-workbench-and-disable) |
