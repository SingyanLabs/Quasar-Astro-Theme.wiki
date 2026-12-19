> 🏠 [Wiki 首页](Home) / **后台与安全内核** / `24 / 31`

# Admin 后台：ReScript 安全内核与 TOTP 向导

> ReScript 11 强类型鉴权内核、7 大后台孤岛与 pnpm admin:secret 密钥二维码生成实战。

📂 **领域**：后台与安全内核 &nbsp;·&nbsp; 🏷️ **标签**：`#Admin` `#ReScript` `#TOTP` &nbsp;·&nbsp; ⏱️ **阅读**：约 11 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/23-admin-architecture-and-totp)

---

Quasar v2.0.0 内置了一套**零外部数据库、零第三方 CMS 依赖、面向边缘计算原生设计的在线管理工作台 `/admin`**。你不需要额外维护 Headless CMS、MySQL 或独立后台服务器：只要在浏览器中打开 `/admin`，就能在手机、平板或任何陌生电脑上完成 Markdown 写作、LRC 歌词校准、R2 媒体上传、在线编辑 `src/config.ts`、热更新全站 CSP 白名单以及审计登录安全态势。

更关键的是，Quasar 并没有把安全逻辑随意堆砌在松散的 JavaScript 中，而是采用了一套**分层纵深防御架构**：底层密码学、请求守卫与 GitHub Contents API 由强类型函数式语言 **ReScript 11** 编写并经 FFI 边界审计；中间层由 Astro 全局中间件与零信任路由守卫形成双重门禁；应用层提供 5 种可自由组合的现代身份认证机制；前端工作台采用扁平建筑磁贴风黑曜石群岛架构，严格运行在每请求动态 Nonce CSP 之下。

本章将逐行对照源码，带你彻底掌握 `/admin` 的底层原理、完整配置流程与生产排障技巧。

---

## 1. 架构全景：ReScript 11 安全内核、7 大孤岛与 7 个服务端 API

在动手配置环境变量之前，先建立对 `/admin` 全栈结构的清晰认知，能让你在后续排查 403、401、500 或存储同步问题时一眼定位根因。

### 1.1 为什么用 ReScript 11 编写安全核心？

在安全敏感路径（密码哈希校验、HMAC 会话签发、TOTP 动态口令、路径穿越拦截、SSRF 防护、GitHub 原子提交）中，动态语言最容易踩的坑包括：`undefined`/`null` 隐式转换导致的鉴权绕过、字符串拼接引发的 URL 截断、松散类型导致的运行时 `TypeError`，以及非恒定时间比较引入的时序侧信道。

Quasar v2.0.0 将这三大安全基石全部下沉到了 `src/rescript/` 目录，通过 ReScript 11（`rescript@^11.1.4`）在编译期完成代数数据类型（ADT）穷举检查与严格空值收敛，并输出零运行时开销的原生 ESM（`*.res.mjs`）：

| 核心文件 | 编译产物 | 职责与核心安全机制 |
| :--- | :--- | :--- |
| `src/rescript/AdminCrypto.res` | `AdminCrypto.res.mjs` | Web Crypto 具名绑定、恒定时间字节比较 `timingSafeEqualBytes`、PBKDF2-SHA256 派生（自动适配 Cloudflare Workers 100,000 轮上限与 Node 回退）、RFC 6238 Base32 解码与 TOTP ±1 窗口校验、HMAC-SHA256 无状态会话令牌签发/验签、128-bit CSP Nonce 生成 |
| `src/rescript/AdminGitHub.res` | `AdminGitHub.res.mjs` | 面向无磁盘边缘环境的 GitHub Contents API 客户端：不透明 `rawJson` 安全解码、按 `/` 逐段 `encodeURIComponent` 的 `encodeRepoPath`（防止文件名含 `#` 或 `?` 截断请求 URL）、UTF-8 Base64 编解码、自动探测文件 `sha` 实现原子更新与删除 |
| `src/rescript/AdminGuard.res` | `AdminGuard.res.mjs` | 穷举变体 `collection` 白名单（仅限 `posts`/`moments`/`notes`/`music`/`friends`/`config`）、`sanitizeFileName`（≤140 字符、拒绝 `..`/`/`/`\`/控制字符、强制 `.md`/`.mdx`）、`sanitizeMediaKey`（≤220 字符）、`__Host-` 前缀 Cookie 解析与构造、写操作 `verifySameOrigin`（Origin/Referer 防 CSRF）、后台专属 Strict Nonce CSP 拼装、SSRF 过滤 `isSafeExternalHttpUrl` |
| `src/rescript/rescript-modules.d.ts` | TypeScript 类型契约 | 为 TypeScript 业务层声明三个 ReScript 模块的精确函数签名 |
| `scripts/verify-rescript-ffi.mjs` | 构建期 FFI 审计脚本 | 每次 `pnpm build` / `pnpm res:build` 自动运行，阻断开放泛型逃逸并校验 `.d.ts` 与 `.res.mjs` 导出符号 1:1 一致 |

#### 深入理解三个关键底层安全细节

1. **FFI 边界审计（`scripts/verify-rescript-ffi.mjs`）**：
   很多项目在引入 ReScript 与 TypeScript 互操作时，容易在 `.res` 中写出 `'a`、`'req`、`'alg` 等开放泛型，导致类型约束在跨语言边界失效。Quasar 在 `package.json` 的 `build`、`res:build`、`build:node` 命令中强制串联了 `node scripts/verify-rescript-ffi.mjs`：
   - 第一步扫描 `src/rescript/*.res`（剔除注释后），一旦匹配到 `/'(?:a|b|req|alg|res|any)\b/g`（仅允许 `failWith` 使用底类型 `'never`），直接抛出 `[FFI Audit] 检测到开放泛型逃逸` 并中止构建。
   - 第二步解析 `rescript-modules.d.ts` 中每一个 `export function <fnName>`，核对对应 `.res.mjs` 文件的 `export { ... }` 块中是否真实导出该符号，杜绝类型声明漂移。
   - 审计通过时会输出：
     ```text
     [FFI Audit] OK — 3 个 ReScript 模块零开放泛型，XX 个跨边界导出符号 1:1 校验通过
     ```

2. **Cloudflare Workers 的 PBKDF2 100,000 轮红线**：
   Cloudflare Workers 内置的 Web Crypto API 对 `PBKDF2` 的迭代轮数设有严格上限：**100,000 轮**（超过会直接抛错）。在 `AdminCrypto.res` 的 `derivePbkdf2Sha256` 中：
   - 当 `iterations <= 100000` 时，直接调用原生 `crypto.subtle.importKey` + `deriveBits`。
   - 当 `iterations > 100000` 时（例如你从旧系统迁移了 200,000 轮的哈希），优先动态尝试 `import('node:crypto')` 的 `pbkdf2Sync` 回退；若运行在不支持该回退的边缘环境，`/api/admin/auth` 会捕获异常并明确提示你重新运行 `pnpm admin:secret` 生成 100,000 轮哈希。
   - 同时，`verifyPassword` 会将迭代次数钳位在 `[10000, 300000]` 区间，避免恶意或损坏的哈希字符串耗尽 CPU。

3. **金融级 `__Host-` Cookie 与 SSRF 拦截**：
   - 在 `AdminGuard.res` 中，`resolveSessionCookieName` 检测到请求协议为 `https:` 时，会自动将 Cookie 名称升级为 `__Host-quasar_admin_session`（同时附带 `Path=/; HttpOnly; SameSite=Strict; Secure; Max-Age=604800`）。根据浏览器安全规范，`__Host-` 前缀强制要求 Cookie 必须来自 HTTPS、不得设置 `Domain` 属性且 `Path=/`，彻底阻断子域名劫持或 Cookie 投毒攻击；而在本地 `http://localhost:4321` 开发时，自动回退为普通名称 `quasar_admin_session`，免去配置本地自签名证书的烦恼。
   - 在线歌词预览接口 `/api/admin/lyrics` 等需要代发外网请求的场景，均会先经过 `AdminGuard.isSafeExternalHttpUrl` 过滤，强制拦截 `localhost`、`*.localhost`、`*.local`、`*.internal`、`0.0.0.0`、`127.*`、`10.*`、`172.16.0.0/12`、`192.168.*`、云厂商元数据段 `169.254.*` 以及 IPv6 回环/内网地址（`[::]`、`[::1]`、`fc*`/`fd*`/`fe80*`），防止 SSRF 探测内网。

### 1.2 前端工作台群岛架构（`src/islands/admin/`）

管理后台采用**按需 SSR + 单外壳多群岛路由**架构，入口文件为 `src/pages/admin/index.astro`（默认渲染 `overview`）与 `src/pages/admin/[module].astro`（独立 URL 模块路由，内置零信任双重验签：中间件 `src/middleware.ts` 与路由内部均调用 `requireAdminSession`，未登录访问任何 `/admin/*` 子路径一律硬返回 HTTP `403 Forbidden`，防止攻击者枚举模块路径）。

核心骨架由 3 个装配模块与 **7 大独立功能孤岛**组成：

- **引导与外壳层**：
  - `src/islands/admin/admin-boot.ts`：负责后台 SSR 鉴权状态探测、生成每请求 128-bit `cspNonce`、注入 `X-Frame-Options: DENY` / `Referrer-Policy: no-referrer` / `Cache-Control: private, no-store` / 后台专属 Strict Nonce CSP，并装配传递给前端的 `bootState`。
  - `src/islands/admin/modules.ts`：注册 10 个独立 URL 路由（`/admin/overview`、`/admin/security`、`/admin/posts`、`/admin/moments`、`/admin/notes`、`/admin/music`、`/admin/friends`、`/admin/config`、`/admin/media`、`/admin/settings`），映射到 5 类工作区孤岛。
  - `src/islands/admin/AdminWorkspaceShell.astro` & `admin.css`：扁平建筑磁贴风黑曜石工作台外壳与统一客户端状态机。
- **7 大 Admin 孤岛组件**：
  1. `AdminLoginIsland.astro`：统一登录门户，支持密码 + TOTP 表单、Passkey / 硬件安全密钥一键免密登录按钮，以及按需加载的 Google Identity Services 登录按钮。
  2. `AdminSidebarIsland.astro`：左侧导航轨，提供 10 个子路由直达、当前存储模式（`GitHub` / `Local`）与 KV/R2 绑定状态徽章，以及安全退出入口。
  3. `OverviewIsland.astro`：系统概览仪表盘，聚合运行时模式、缓存/KV/D1/R2 健康度、一键刷新地球遥测与相册缓存、清空边缘缓存等运维操作。
  4. `SecurityIsland.astro`：全息安全态势中心，内置安全等级评估、Node.js 漏洞紧急告警横幅、异常登录告警标记已读、全局注销所有设备按钮，以及三大底部磨砂滑出抽屉（近期登录审计、核心程序与版本、CSP 策略与白名单管理）。
  5. `EditorIsland.astro`：多集合内容工作台，复用同一套高性能编辑器支持 `posts`、`moments`、`notes`、`music`、`friends` 与 `config`（`src/config.ts`），并在音乐模式下联动 LRC 歌词预览与在线编辑。
  6. `MediaIsland.astro`：双模媒体库面板（Cloudflare R2 优先，本地 Node 自动切换至 `public/images/uploads`），支持拖拽上传、分页浏览、预览、复制直链与删除。
  7. `SettingsIsland.astro`：后台偏好与鉴权配置面板，支持注册/管理 Passkey 与硬件安全密钥、配置本地 Google OAuth 环境变量及查看当前运行时参数。

### 1.3 服务端 7 大 API 端点全景（`src/pages/api/admin/`）

所有 `/api/admin/*` 接口均设置 `export const prerender = false`（强制动态 SSR），且全部返回 `Cache-Control: no-store`、`X-Robots-Tag: noindex, nofollow`、`X-Frame-Options: DENY` 与 `Content-Security-Policy: default-src 'none'; frame-ancestors 'none'`。在进入业务逻辑前，全局中间件 `src/middleware.ts` 会对除登录入口以外的全部接口强制执行 **Session 验签 + 非 GET/HEAD 请求同源校验（`verifySameOrigin`）**。

| API 路由 | 支持方法 | 核心职责与安全护栏 |
| :--- | :--- | :--- |
| `/api/admin/auth` | `GET` / `POST` / `DELETE` | `GET` 探测登录态与后端能力；`POST` 执行 PBKDF2 密码 + TOTP 校验（含每 IP 5 次失败锁 15 分钟分布式限流、TOTP 120 秒防重放）；`DELETE` 登出并吊销当前 `jti`，带 `?all=1` 时写入 `admin:security:revoked_before` 全局吊销所有设备会话 |
| `/api/admin/webauthn` | `GET` / `POST` / `DELETE` | 纯 Web Crypto 实现的 FIDO2/WebAuthn 服务端，支持 ES256 (`-7`) 与 RS256 (`-257`) 算法、ASN.1 DER 转 IEEE P1363 验签、5 分钟 HMAC 签名 Challenge + 防重放；新增或删除密钥强制校验 **10 分钟 Step-Up 会话新鲜度** |
| `/api/admin/google-auth` | `GET` / `POST` / `PUT` | `POST` 拉取 Google 官方 JWKS（`https://www.googleapis.com/oauth2/v3/certs`，缓存 1 小时）先验 RS256 签名再核验 `iss`/`aud`/`exp`/`nbf`/`iat`/`email_verified` 与白名单邮箱；`GET`/`PUT` 供已登录管理员查看或在本地 Node 模式热写 `.env`（需 Step-Up 新鲜会话） |
| `/api/admin/content` | `GET` / `PUT` / `DELETE` | 全站 6 大集合（`posts`/`moments`/`notes`/`music`/`friends`/`config`）列表、读取、保存与删除；自动路由至本地磁盘或 `AdminGitHub` 原子提交；严禁删除 `config` |
| `/api/admin/media` | `GET` / `POST` / `DELETE` | R2 与本地 `public/images/uploads` 双模媒体管理；内置扩展名白名单与**文件头魔数校验**（`verifyImageMagicBytes` 检查 JPEG/PNG/GIF/WebP/AVIF 字节签名），严拒 `svg`/`html`/`xml`/`js`/`php`/`sh` 等可执行脚本伪装上传 |
| `/api/admin/lyrics` | `GET` / `PUT` | 音乐 LRC/TXT 歌词在线预览与保存，兼容本地 `public/`、GitHub 仓库、Cloudflare R2 及经过 SSRF 校验的外链只读预览 |
| `/api/admin/system` | `GET` / `POST` | 系统与安全态势总控：`GET` 汇总运行时、依赖版本、登录审计、CSP 违规日志与当前策略；`POST` 支持 `ack-security-warn`、`update-csp`、`refresh-earth`、`refresh-albums`、`refresh-albums-step`、`refresh-all`、`clear-csp-reports`、`clear-cache` |

---

## 2. `pnpm admin:secret` 密钥与 TOTP 二维码向导全流程实战

千万不要手动把明文密码塞进 `ADMIN_PASSWORD`，也不要自己随便编造短字符串当作 `ADMIN_SESSION_SECRET`。Quasar 提供了一个零外部依赖、支持真彩 ANSI 渲染与原生 ISO/IEC 18004 二维码编码的交互式终端向导：**`scripts/gen-admin-secret.mjs`**。

### 2.1 启动向导

在项目根目录执行：

```bash
pnpm admin:secret
# 等价于：node scripts/gen-admin-secret.mjs
```

### 2.2 四步交互流程详解

#### Step 1/4：设置后台管理密码

- 向导会以 `•` 星号实时遮罩你的输入，并在右侧动态显示 4 格密码强度指示条（综合评估长度 ≥ 8、长度 ≥ 12、大小写混合、数字、特殊符号 5 项维度，给出「弱 / 一般 / 强 / 极强」评级）。
- 密码长度**强制至少 8 位**，随后需要二次输入确认一致。建议直接生成 16 位以上的随机强密码并存入 1Password / Bitwarden。

#### Step 2/4：选择登录安全级别

使用键盘上下方向键（或 `j`/`k`）选择并按 `Enter` 确认：

- **选项 1（强烈推荐）**：`密码 + TOTP 6 位动态码（双因素认证）` — 兼容 Google Authenticator、1Password、Bitwarden、Apple 密码、Authy 等所有 RFC 6238 验证器。
- **选项 2**：`仅管理密码 + 无状态签名 Cookie` — 仅生成密码哈希与会话密钥，不启用 TOTP（后续仍可在后台绑定 Passkey 或 Google 登录）。

#### Step 3/4：本地加密派生与二维码编译

所有密钥运算均在你的本地机器离线完成，绝不上传任何第三方服务器：

1. **生成 `ADMIN_PASSWORD_HASH`**：
   调用 Node `crypto.randomBytes(16)` 生成 128-bit 随机盐值，使用 `crypto.pbkdf2Sync(password, salt, 100000, 32, 'sha256')` 进行 **100,000 轮 PBKDF2-SHA256** 密钥派生，输出标准四段式格式：
   ```text
   pbkdf2:100000:<32位hex盐值>:<64位hex派生哈希>
   ```
   100,000 轮恰好精准命中 Cloudflare Workers Web Crypto 的最大允许轮数，既最大化离线暴力破解成本，又保证边缘节点零报错。
2. **生成 `ADMIN_SESSION_SECRET`**：
   调用 `crypto.randomBytes(32).toString('hex')` 生成 256-bit（64 位十六进制字符）高熵密钥，专门用于签发与验证无状态 HMAC-SHA256 会话令牌。
   > **安全提醒**：`admin-auth.ts` 要求独立的 `ADMIN_SESSION_SECRET` 长度不少于 24 字符（`hasDedicatedSessionSecret`）；若缺失虽然会临时回退为基于密码哈希的派生密钥，但在安全态势面板会扣分告警，强烈建议始终配置独立密钥。
3. **生成 `ADMIN_TOTP_SECRET` 与终端 ASCII 二维码**（若开启 TOTP）：
   - 随机生成 20 字节（160-bit）熵并编码为 32 位标准 Base32 字符串（字母表 `A-Z2-7`）。
   - 拼装标准 URI：
     ```text
     otpauth://totp/QuasarBlog:Admin?secret=<BASE32_SECRET>&issuer=QuasarBlog&algorithm=SHA1&digits=6&period=30
     ```
   - 脚本内置了完整的 **ISO/IEC 18004 QR Code 编码器**（支持 Version 1–10、EC Level M 纠错、GF(256) Reed-Solomon 纠错多项式与 Mask 0 掩码），并以高对比度白底黑块 Unicode 半块字符（`█`、`▀`、`▄`）直接绘制在终端里。

#### Step 4/4：手机扫码绑定、实时核验与写入配置

1. 打开手机上的验证器 App，扫描终端打印的高对比度二维码（若终端字体不支持块状字符，也可直接手动输入下方每 4 位分组的 `手动密钥 (Base32)`）。
2. **即时时钟与算法核验**：扫码后，向导会提示：
   ```text
   › 扫码后可输入手机显示的 6 位验证码核验（回车跳过）:
   ```
   输入手机上当前显示的 6 位数字。脚本会在 `[-1, 0, 1]` 三个 30 秒时间窗口内进行本地 HMAC-SHA1 比对，通过即显示 `✔ 绑定核验通过！手机验证器与服务端算法/时钟完全一致。`；如果提示不通过，请先检查手机与电脑的系统时间是否已开启自动网络校准。
3. **写入 `.env` 或导出至 Cloudflare Secrets**：
   最后一步让你选择：
   - **一键写入本地 `.env` 文件**：安全 upsert 更新项目根目录 `.env`（`.gitignore` 默认忽略 `.env`，绝不会误提交至 Git），本地立即执行 `pnpm dev` 即可访问 `http://localhost:4321/admin` 体验。
   - **仅在终端查看**：直接复制终端输出的 `Cloudflare Worker Secrets / .env 配置清单`，手动录入线上环境。

### 2.3 将密钥同步到 Cloudflare Workers Secrets（生产必做）

本地 `.env` **不会**自动同步到 Cloudflare 线上环境！生产部署时，你可以通过 **Wrangler CLI** 或 **Cloudflare Dashboard** 两种方式写入加密 Secret：

#### 方式 A：使用 Wrangler CLI 批量写入（推荐，最快最稳）

```bash
# 依次执行，按提示粘贴对应值（输入时不可见，粘贴后直接回车）
pnpm wrangler secret put ADMIN_PASSWORD_HASH
pnpm wrangler secret put ADMIN_SESSION_SECRET
pnpm wrangler secret put ADMIN_TOTP_SECRET
```

> 如果你的 `wrangler.toml` 配置了多个环境（如 `--env production`），记得在命令后追加对应环境参数。

#### 方式 B：在 Cloudflare Dashboard 网页端配置

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)，进入 **Workers & Pages** → 点击你的博客 Worker 项目。
2. 切换到 **Settings（设置）** → **Variables and Secrets（变量和机密）**。
3. 点击 **Add（添加）**，将以下三项的 Type 全部选择为 **`Secret`（加密机密）**（切勿选 Plaintext）：
   - `ADMIN_PASSWORD_HASH`
   - `ADMIN_SESSION_SECRET`
   - `ADMIN_TOTP_SECRET`（如启用 2FA）
4. 点击 **Deploy / Save** 生效。保存后 Secret 值将永久不可明文回看，只能覆盖更新。

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [挂件与开屏动效](22-widgets-intro-and-faq) | [返回 Wiki 首页](Home) | [五种鉴权与存储写入](24-admin-auth-and-storage) |
