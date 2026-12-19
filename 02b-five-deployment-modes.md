> 🏠 [Wiki 首页](Home) / **入门与环境** / `03 / 31`

# 5 种运行与部署模式全解

> 从纯静态 SSG 到 Cloudflare Workers 全栈、Node SSR 的 5 种运行与部署模式实战对照。

📂 **领域**：入门与环境 &nbsp;·&nbsp; 🏷️ **标签**：`#SSG` `#SSR` `#部署模式` &nbsp;·&nbsp; ⏱️ **阅读**：约 7 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/02b-five-deployment-modes)

---

## 1. 5 种运行与部署模式全解与生产实战

Quasar v2.0.0 最大的架构突破之一，是通过 `src/lib/runtime/` 统一抽象了云端与本地的 KV、D1 与特性开关，让同一份代码无缝适配 **5 种运行与部署模式**。

### 运行时解析核心机制

在深入每种模式前，先看懂 `src/lib/runtime/` 目录下的 7 个文件如何协作：

- `src/lib/runtime/modes.ts`：定义 5 种合法模式枚举 `QuasarRuntimeMode`（`'cloudflare' | 'local-heavy' | 'node-memory' | 'no-cache' | 'ssg'`）、别名归一化（`normalizeRuntimeMode`）与自动探测（`detectRuntimeMode`）。读取优先级为：`Cloudflare env` > `process.env` > `import.meta.env`；未显式设置 `QUASAR_RUNTIME_MODE`（或旧别名 `QUASAR_CACHE_MODE`）时，检测到 Cloudflare Workers 环境自动启用 `cloudflare`，否则默认 `node-memory`。
- `src/lib/runtime/features.ts`：解析 4 个动态部件开关（`QUASAR_ENABLE_DYNAMIC_EARTH`、`QUASAR_ENABLE_ALBUMS`、`QUASAR_ENABLE_EARTH_TELEMETRY`、`QUASAR_ENABLE_ADMIN`），并输出 `filterNavItems()` 在关闭相册时自动隐藏导航栏中的 `/albums`。
- `src/lib/runtime/index.ts`：统一入口 `resolveQuasarRuntime()`。在 Cloudflare Workers 上按 `['SESSION', 'ADMIN_KV', 'KV', 'EARTH_TELEMETRY_KV']` 顺序探测 KV 绑定、按 `['DB', 'QUASAR_DB', 'D1']` 探测 D1 绑定；若 Workers 尚未绑定 KV，自动退回到 `CF_EPHEMERAL_LRU`（禁用磁盘写入，防止触发 `node:fs` 异常）。
- `src/lib/runtime/lmdb-kv.ts`：对标 Cloudflare KV 的本地 LMDB 内存映射引擎。
- `src/lib/runtime/sqlite-d1.ts`：对标 Cloudflare D1 的本地 SQLite WAL 引擎。
- `src/lib/runtime/memory-kv.ts`：零原生依赖的进程内 `Map` LRU + TTL 缓存与 180ms 防抖落盘引擎。
- `src/lib/runtime/nocache-kv.ts`：跳过内容与遥测缓存、仅保留安全鉴权状态的直读适配器。

### 5 种模式总览与特性支持矩阵

| 维度 / 能力 | 1. `cloudflare` | 2. `local-heavy` | 3. `node-memory` | 4. `no-cache` | 5. `ssg` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CLI 别名 / Preset** | `cf` / `cloud` | `heavy` / `lmdb` / `lmdb-sqlite` | `memory` / `mem` / `node-mem` | `nocache` / `none` / `direct` | `static` / `pure-ssg` |
| **Astro 适配器** | `@astrojs/cloudflare` | `@astrojs/node` (standalone) | `@astrojs/node` (standalone) | `@astrojs/node` (standalone) | **无适配器（零服务端）** |
| **KV 缓存引擎** | Cloudflare KV (`SESSION`) | 原生 LMDB（异常自动降级 JSON） | 进程内 LRU + TTL + JSON 落盘 | 旁路直读（仅留 256 条鉴权状态） | 无（纯静态） |
| **关系型数据库 (D1)** | Cloudflare D1（可选） | `node:sqlite` WAL / `better-sqlite3` | 内存表存储 | 禁用 | 无（纯静态） |
| **文章 / 语阁 / 时刻 / 音乐 / 友链 / 关于** | 完整支持 | 完整支持 | 完整支持 | 完整支持 | 完整支持 |
| **3D 生态地球（WebGL）** | 完整支持 + 实时气候遥测 | 完整支持 + 实时气候遥测 | 完整支持 + 实时气候遥测 | 完整支持（直读上游遥测） | **保留离线 3D 地球**（关闭服务端遥测） |
| **云相册（`/albums` + `/api/albums`）** | 完整支持 + Cron 预热 | 完整支持 + LMDB 缓存 | 完整支持 + 内存缓存 | 完整支持（每次直读上游） | 默认关闭（可按需覆写） |
| **Admin 后台（`/admin`）** | 完整支持（GitHub API 读写） | 完整支持（本地磁盘直写） | 完整支持（本地磁盘直写） | 完整支持（保留鉴权与限流） | **关闭**（构建期隔离路由） |
| **内存占用参考** | 无服务器按需分配 | 中高（mmap 映射加速） | 低~中（可控 `MAX_ITEMS`） | **极低**（适合 256MB~512MB 容器） | **零服务端内存** |
| **典型托管平台** | Cloudflare Workers | 自建 VPS / 独服 / NAS | VPS / Docker / Railway / Fly.io | 极低配小鸡 / Serverless 容器 | GitHub Pages / CF Pages / Netlify / Nginx |

下面按顺序给出 **5 种模式的逐项生产实战手册**。

---

### 模式 1：`cloudflare`（Cloudflare 纯云边缘模式 · 官方首选）

#### 适用场景
希望零运维、全球边缘 300+ 节点低延迟分发、免费额度充裕（Workers 每日 10 万次免费请求 + R2 10GB 免费存储且零出站流量费 + KV 边缘缓存），并需要定时 Cron 预热地球气候数据与 Google Photos 相册的正式个人博客。

#### 底层实现文件
- 入口文件：`src/worker.ts`（代理 `@astrojs/cloudflare/handler` 并响应 `scheduled` Cron 任务）
- 适配配置：`astro.config.mjs`（启用 `cloudflare({ imageService: 'passthrough', session: false })`）
- 运行时解析：`src/lib/runtime/index.ts`（自动探测 `cloudflare:workers` 的 `env` 与 `waitUntil`）
- 缓存刷新：`src/lib/kv-refresh.ts` + `src/lib/http-cache.ts`

#### 完整 `.env` 示例（本地调试 / 对齐参考）

```bash
QUASAR_RUNTIME_MODE=cloudflare
QUASAR_DEPLOY_TARGET=cloudflare

QUASAR_ENABLE_DYNAMIC_EARTH=true
QUASAR_ENABLE_ALBUMS=true
QUASAR_ENABLE_EARTH_TELEMETRY=true
QUASAR_ENABLE_ADMIN=true

# 统一 CDN 域名（同步媒体与自动放行 CSP）
PUBLIC_CDN_URL=https://cdn.example.com

# R2 S3 API 构建期同步凭证（本地执行 pnpm sync:r2 时读取；云端放 Build Variables）
R2_ACCOUNT_ID=your_32_char_cloudflare_account_id
R2_BUCKET=quasar-media
R2_ACCESS_KEY_ID=your_r2_access_key_id
R2_SECRET_ACCESS_KEY=your_r2_secret_access_key
CF_IMAGE_TRANSFORM=true
R2_PRUNE_DIST=true
```

#### 构建与部署命令

```bash
# 方式 A：使用内置命令构建（含 ReScript 编译、FFI 校验、Astro 构建、Sitemap 归位、R2 增量同步）
pnpm build:cf

# 方式 B：通过 Wrangler 手动发布至 Cloudflare Workers
npx wrangler deploy

# 方式 C：本地模拟 Workers 环境预览
pnpm preview
```

#### 生产托管配方（Cloudflare Workers Builds Git 自动部署）
1. 将代码推送至 GitHub 私有或公开仓库。
2. 在 Cloudflare Dashboard 进入 **Workers & Pages → Create → Continue with Git**，关联仓库。
3. 构建命令填写 `pnpm build`（根目录 `.node-version` 会自动启用 Node 26），部署命令填写 `npx wrangler deploy`。
4. 在 **Settings → Bindings** 绑定 KV（变量名 `SESSION`）与 R2（变量名 `MEDIA_BUCKET`），在 **Build Variables** 与 **Runtime Secrets** 分层填入变量（详见本 Wiki 第二章）。

---

### 模式 2：`local-heavy`（本地重量级 · Node.js + LMDB + SQLite WAL）

#### 适用场景
拥有独立 VPS、物理服务器或家庭 NAS（建议内存 ≥ 1GB），追求媲美云端 KV/D1 的持久化吞吐与毫秒级冷重启恢复能力，且希望在 `/admin` 后台直接读写本地 Markdown 文件而无需经过 GitHub API。

#### 底层实现文件
- KV 引擎：`src/lib/runtime/lmdb-kv.ts`（调用 `lmdb` 的 `open({ path, compression: true, maxDbs: 8 })`，支持 TTL、Metadata 与前缀范围遍历 `getRange`；若原生 `lmdb` 未编译成功，自动降级为 `lmdb-disk-fallback` 4000 条持久化存储）
- D1 引擎：`src/lib/runtime/sqlite-d1.ts`（优先调用 Node 26 内置 `node:sqlite`，其次 `better-sqlite3`，自动开启 `PRAGMA journal_mode = WAL; PRAGMA synchronous = NORMAL; PRAGMA temp_store = MEMORY;`，自动建表 `quasar_audit_logs` 与 `quasar_cache_meta`）
- 适配器：`@astrojs/node`（`mode: 'standalone'`，产物入口 `./dist/server/entry.mjs`）

#### 完整 `.env` 示例

```bash
QUASAR_RUNTIME_MODE=local-heavy
QUASAR_DEPLOY_TARGET=node

# 服务监听地址与端口（@astrojs/node standalone 标准变量）
HOST=127.0.0.1
PORT=4321

# 本地引擎存储路径（可指向持久化挂载卷）
QUASAR_LMDB_PATH=/var/lib/quasar/lmdb
QUASAR_SQLITE_PATH=/var/lib/quasar/quasar.sqlite

# 动态部件开关
QUASAR_ENABLE_DYNAMIC_EARTH=true
QUASAR_ENABLE_ALBUMS=true
QUASAR_ENABLE_EARTH_TELEMETRY=true
QUASAR_ENABLE_ADMIN=true

# Admin 管理后台安全密钥（通过 pnpm admin:secret 生成）
ADMIN_PASSWORD_HASH=pbkdf2:sha256:600000:...
ADMIN_SESSION_SECRET=replace_with_at_least_32_random_characters_here
```

#### 构建与启动命令

```bash
# 1. 构建 Node standalone 产物
pnpm build:node

# 2. 启动本地重量级服务（自动注入 QUASAR_RUNTIME_MODE=local-heavy）
pnpm start:heavy
```

#### 生产托管配方（Linux `systemd` + `Nginx` 反向代理）

先创建数据目录并赋权：

```bash
sudo mkdir -p /var/lib/quasar
sudo chown -R www-data:www-data /var/lib/quasar
```

编写 `/etc/systemd/system/quasar-blog.service`：

```ini
[Unit]
Description=Quasar v2.0.0 Blog (local-heavy LMDB+SQLite)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=www-data
WorkingDirectory=/opt/quasar-blog
EnvironmentFile=/opt/quasar-blog/.env
Environment=NODE_ENV=production
Environment=QUASAR_RUNTIME_MODE=local-heavy
ExecStart=/usr/local/bin/node /opt/quasar-blog/dist/server/entry.mjs
Restart=always
RestartSec=3
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
```

启用并启动服务：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now quasar-blog
sudo systemctl status quasar-blog
```

配套 Nginx 反向代理配置（`/etc/nginx/sites-available/quasar.conf`）：

```nginx
server {
    listen 80;
    server_name blog.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name blog.example.com;

    ssl_certificate     /etc/letsencrypt/live/blog.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/blog.example.com/privkey.pem;

    # 静态指纹资源直接长效缓存
    location /_astro/ {
        proxy_pass http://127.0.0.1:4321;
        add_header Cache-Control "public, max-age=31536000, immutable";
    }

    location / {
        proxy_pass http://127.0.0.1:4321;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

---

### 模式 3：`node-memory`（纯 Node.js 内存加速型 · 本地默认推荐）

#### 适用场景
Docker 容器部署、Railway / Render / Fly.io 等 PaaS 平台，或是不想折腾任何原生二进制编译的中小规模自托管博客。零原生 C++ 依赖、启动速度极快，且重启前通过异步 JSON 落盘保留核心缓存与登录状态。

#### 底层实现文件
- KV 引擎：`src/lib/runtime/memory-kv.ts`（基于 ES `Map` 插入顺序实现 $O(1)$ LRU 淘汰 + TTL 过期清理；默认容量上限 `QUASAR_MEM_CACHE_MAX_ITEMS=1500`；写操作触发 180ms 防抖异步落盘至 `.quasar-cache/kv-memory.json`，在只读容器文件系统中静默退回纯内存而不报错）
- 适配器：`@astrojs/node`（`mode: 'standalone'`）

#### 完整 `.env` 示例

```bash
QUASAR_RUNTIME_MODE=node-memory
QUASAR_DEPLOY_TARGET=node

HOST=0.0.0.0
PORT=4321

# 内存 LRU 最大条目数（必须 > 50，默认 1500）
QUASAR_MEM_CACHE_MAX_ITEMS=1500

QUASAR_ENABLE_DYNAMIC_EARTH=true
QUASAR_ENABLE_ALBUMS=true
QUASAR_ENABLE_EARTH_TELEMETRY=true
QUASAR_ENABLE_ADMIN=true

ADMIN_PASSWORD_HASH=pbkdf2:sha256:600000:...
ADMIN_SESSION_SECRET=replace_with_at_least_32_random_characters_here
```

#### 构建与启动命令

```bash
pnpm build:node
pnpm start:memory
```

#### 生产托管配方（多阶段 `Dockerfile` + `docker-compose.yml`）

在项目根目录创建 `Dockerfile`：

```dockerfile
FROM node:26-slim AS builder
WORKDIR /app
RUN corepack enable && corepack prepare pnpm@latest --activate
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml rescript.json ./
RUN pnpm install --frozen-lockfile
COPY . .
RUN pnpm build:node

FROM node:26-slim AS runner
WORKDIR /app
ENV NODE_ENV=production \
    HOST=0.0.0.0 \
    PORT=4321 \
    QUASAR_RUNTIME_MODE=node-memory
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./package.json
RUN mkdir -p /app/.quasar-cache && chown -R node:node /app
USER node
EXPOSE 4321
CMD ["node", "./dist/server/entry.mjs"]
```

配套 `docker-compose.yml`：

```yaml
services:
  quasar:
    build: .
    container_name: quasar-blog
    restart: unless-stopped
    ports:
      - "127.0.0.1:4321:4321"
    env_file:
      - .env
    environment:
      - QUASAR_RUNTIME_MODE=node-memory
      - QUASAR_MEM_CACHE_MAX_ITEMS=2000
    volumes:
      - quasar_cache:/app/.quasar-cache
      - ./src/content:/app/src/content

volumes:
  quasar_cache:
```

一键启动：`docker compose up -d --build`。

---

### 模式 4：`no-cache`（无缓存直读型 · 极致低内存）

#### 适用场景
运行在 256MB～512MB 极低配内存容器、低频访问的个人展示站，或者前方已有独立 Varnish / Cloudflare CDN 全站缓存层、希望服务端完全不占内存做二次缓存的场景。

#### 底层实现文件
- KV 引擎：`src/lib/runtime/nocache-kv.ts`
- **关键安全设计**：`no-cache` 并非把 KV 置为 `null` 导致后台崩溃，而是精准拦截——所有内容缓存、地球气候遥测与相册缓存均直接旁路（`get()` 返回 `null`，`put()` 空操作），但以下 3 个安全鉴权前缀会被路由至最多 256 条的微缩存储（`.quasar-cache/kv-auth-only.json`）：
  - `admin:security:`（后台登录锁与安全状态）
  - `admin:webauthn:`（Passkey / WebAuthn 挑战值）
  - `admin:rl:`（防爆破限流计数器）

#### 完整 `.env` 示例

```bash
QUASAR_RUNTIME_MODE=no-cache
QUASAR_DEPLOY_TARGET=node

HOST=0.0.0.0
PORT=4321

QUASAR_ENABLE_DYNAMIC_EARTH=true
QUASAR_ENABLE_ALBUMS=true
QUASAR_ENABLE_EARTH_TELEMETRY=true
QUASAR_ENABLE_ADMIN=true

ADMIN_PASSWORD_HASH=pbkdf2:sha256:600000:...
ADMIN_SESSION_SECRET=replace_with_at_least_32_random_characters_here
```

#### 构建与启动命令

```bash
pnpm build:node
pnpm start:nocache
```

在容器环境中可叠加 `--max-old-space-size=192` 严格限制 V8 堆内存：

```bash
QUASAR_RUNTIME_MODE=no-cache node --max-old-space-size=192 ./dist/server/entry.mjs
```

---

### 模式 5：`ssg`（纯 SSG 静态站模式 · 零服务端适配器）

#### 适用场景
希望部署到 **GitHub Pages、Cloudflare Pages（纯静态）、Netlify、Vercel Static、对象存储静态网站（OSS/COS/S3）或纯 Nginx 静态目录**，完全不需要服务端进程，也不需要维护任何密钥。

#### 底层实现机制（`scripts/build-ssg.mjs` + `astro.config.mjs`）
在混合渲染框架中，如果页面目录里还留着 `export const prerender = false` 的 API 路由，直接移除适配器会导致 Astro 构建报错。Quasar 的 `scripts/build-ssg.mjs` 巧妙解决了这一痛点：

1. **构建前安全暂存**：自动将 SSR 专属路由临时移入 `.quasar-ssg-stash/`：
   - `src/pages/api`
   - `src/pages/earth-telemetry.json.ts`
   - `src/pages/admin/index.astro` 与 `src/pages/admin/[module].astro`
   - 若 `QUASAR_ENABLE_ALBUMS=false`（默认），同时暂存 `src/pages/albums.astro`
2. **零适配器静态构建**：注入 `QUASAR_RUNTIME_MODE=ssg`、`QUASAR_DEPLOY_TARGET=ssg`、`QUASAR_ENABLE_DYNAMIC_EARTH=true`、`QUASAR_ENABLE_EARTH_TELEMETRY=false`、`QUASAR_ENABLE_ADMIN=false`，使 `astro.config.mjs` 中的 `isPureSsg` 为 `true`，彻底移除服务端适配器。
3. **产物整理与 100% 自动还原**：将 `dist/sitemap-index.xml` 归位为 `dist/sitemap.xml`；并在 `finally` 块及 `SIGINT` / `SIGTERM` 信号处理器中无条件将暂存文件 100% 还原，绝不污染你的 Git 工作区。
4. **保留离线 3D 地球**：即使在纯 SSG 下，首页的 Three.js 3D 地球依然完整运行，只是跳过 `/earth-telemetry.json` 动态气候叠加层。

#### 完整 `.env` 示例

```bash
QUASAR_RUNTIME_MODE=ssg
QUASAR_DEPLOY_TARGET=ssg

QUASAR_ENABLE_DYNAMIC_EARTH=true
QUASAR_ENABLE_ALBUMS=false
QUASAR_ENABLE_EARTH_TELEMETRY=false
QUASAR_ENABLE_ADMIN=false
```

#### 构建与本地验证命令

```bash
# 1. 构建纯静态站点至 dist/
pnpm build:ssg

# 2. 用任意静态服务器预览 dist/
npx serve dist -l 4321
```

#### 生产托管配方（GitHub Actions 自动部署至 GitHub Pages）

在 `.github/workflows/deploy-pages.yml` 中写入以下工作流：

```yaml
name: Deploy Quasar SSG to GitHub Pages

on:
  push:
    branches: ["main"]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version-file: ".node-version"
          cache: "pnpm"
      - run: pnpm install --frozen-lockfile
      - run: pnpm res:build
      - run: pnpm build:ssg
      - uses: actions/upload-pages-artifact@v3
        with:
          path: ./dist

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
```

> **提示**：如部署到自定义域名，请在 `public/CNAME` 写入你的域名，并同步修改 `astro.config.mjs` 的 `site: 'https://your-domain.com'`。

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [环境准备与 pnpm](02-environment-setup) | [返回 Wiki 首页](Home) | [Setup 向导与排障](03-setup-wizard-and-faq) |
