> 🏠 [Wiki 首页](Home) / **云端部署与存储** / `07 / 31`

# R2 CDN 媒体同步与部署排障手册

> 深入剖析 PUBLIC_CDN_URL、R2 S3 Token 与 sync-r2.mjs 自动同步流水线，附高频报错排查。

📂 **领域**：云端部署与存储 &nbsp;·&nbsp; 🏷️ **标签**：`#R2` `#CDN` `#排障` &nbsp;·&nbsp; ⏱️ **阅读**：约 6 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/06-r2-cdn-sync-and-faq)

---

## 1. 深度剖析：`PUBLIC_CDN_URL`、R2 S3 Token 与 `scripts/sync-r2.mjs` 全流程

很多开发者好奇：为什么我只把图片放进 `public/images/`，在 Markdown 里照常写 `/images/cover.webp`，部署到 Cloudflare 后所有图片、音乐和地球贴图就神奇地走上了自己的 R2 CDN，而且完全不用改一行源码？

这一切都由零外部依赖的 `scripts/sync-r2.mjs`（纯 Node.js 手写 AWS SigV4 签名）在 `pnpm build` 末尾自动完成。

### 1. 如何创建最小权限的 R2 S3 API Token

1. 在 Cloudflare Dashboard 进入 **Storage & Databases → R2 Object Storage**。
2. 点击右侧的 **Manage R2 API Tokens**（或 **API → Manage API tokens**）。
3. 点击 **Create API token**（建议选 **Create Account API token** 以避免个人账号变动影响 CI）：
   - **Token name**：`quasar-build-sync`
   - **Permissions**：选择 **Object Read & Write**（只需读写对象，不需要 Admin 删桶权限）。
   - **Specify bucket(s)**：勾选 **Apply to specific buckets only** → 选中你的 `quasar-media` 存储桶。
   - **TTL**：按需选择 `Forever` 或定期轮换。
4. 点击 **Create API Token**，页面将**仅显示一次**以下三项信息：
   - **Access Key ID** → 填入 Build Variables 的 `R2_ACCESS_KEY_ID`（Secret）
   - **Secret Access Key** → 填入 Build Variables 的 `R2_SECRET_ACCESS_KEY`（Secret）
   - 端点 URL `https://<ACCOUNT_ID>.r2.cloudflarestorage.com` 中的 32 位前缀 → 填入 Build Variables 的 `R2_ACCOUNT_ID`（Text）

### 2. `scripts/sync-r2.mjs` 的 6 步精密流水线

每次执行 `pnpm build`（或单独运行 `pnpm sync:r2`）时，脚本按以下 6 个阶段严格执行：

#### 阶段一：统一域名解析与构建期 CSP 注入
脚本按优先级读取 `PUBLIC_CDN_URL` → `R2_PUBLIC_BASE_URL` → `wrangler.toml` 中的对应字段，自动兼容 Markdown 链接误粘贴并去除末尾斜杠。一旦检测到有效域名，立即调用 `injectBuildR2OriginIntoDist(cdnBase)` 将该 CDN 源写入构建产物中的 CSP 放行清单，保证图片与音频在 Strict CSP 下零拦截。

> 如果未配置 4 个 R2 凭证变量，脚本会打印 `[sync-r2] R2 上传凭证未配置，已跳过自动上传（本地构建不受影响）。` 并安全退出（状态码 0），绝不阻塞本地开发或纯静态构建。

#### 阶段二：6 并发 ETag 增量同步（零重复流量）
脚本扫描 `public/music/`、`public/moments/`、`public/images/` 三个目录，以 `CONCURRENCY = 6` 并发池逐个处理：
1. 计算本地文件二进制内容的 **MD5 哈希**（`localMd5`）。
2. 使用纯手写 `AWS4-HMAC-SHA256`（`region = 'auto'`, `service = 's3'`）签名，向 `https://<R2_ACCOUNT_ID>.r2.cloudflarestorage.com/<R2_BUCKET>/<key>` 发起 `HEAD` 请求。
3. 比对响应头 `etag` 与 `localMd5`：
   - **完全一致**：直接跳过上传（`skipped++`），耗时仅几十毫秒。
   - **不存在或内容已修改**：发起 `PUT` 上传，同时自动写入精准 `Content-Type` 与永久缓存头 `Cache-Control: public, max-age=31536000, immutable`。

#### 阶段三：自动生成并上传 `BUCKET_CONFIG` 根目录落地页
如果访客直接用浏览器打开你的 R2 域名根路径 `https://cdn.example.com/`，默认会看到丑陋的 404 或 XML 报错。`sync-r2.mjs` 会自动读取 `src/config.ts` 中的 `BUCKET_CONFIG`、`SITE_CONFIG.themeColor` 与 `SITE_CONFIG.logoIconPath`，生成一份带有深空星轨 Canvas 动效、`<meta name="robots" content="noindex, nofollow" />` 防收录声明与主站跳转按钮的单文件 `index.html`，通过同样的 ETag 增量校验上传至存储桶根目录。

你可以在 `src/config.ts` 自由定制该落地页文案：

```ts
export const BUCKET_CONFIG = {
  pageTitle: 'Edge Node | Quasar Blog',
  tag: 'QUASAR · EDGE NODE',
  title: '星轨之外，静默流转',
  subtitle: '此域仅用于边缘分发，暂不提供公开浏览。',
  actionText: '前往 Quasar Blog',
  actionUrl: 'https://blog.example.com/',
};
```

#### 阶段四：3 张 NASA 地球贴图双保险镜像
首页 3D 地球依赖 3 张高分辨率 NASA 贴图（`earth-blue-marble.jpg`、`earth-night.jpg`、`earth-water.png`）。为了彻底摆脱 `unpkg.com` 在部分地区抽风的风险，脚本会在构建时：
1. 查询 `https://registry.npmjs.org/three-globe/latest` 获取最新版本号（超时则回退基准版 `2.45.7`）。
2. 比对上游贴图的 `ETag` 与 R2 中 `earth/` 对象的 `x-amz-meta-source-etag` 元数据，仅当上游更新时才拉取并同步至 R2（附带 `max-age=604800, stale-while-revalidate=86400`）。
3. 同时将这 3 张贴图写入 `dist/client/earth/` 打包进 Workers 同源静态资源，实现「Workers 同源高速优先 + R2 备用兜底」双重高可用。

#### 阶段五：静态 (`dist/client`) + SSR (`dist/server`) 双端链接重写与 `CF_IMAGE_TRANSFORM`
同步完成后，如果配置了 `PUBLIC_CDN_URL`，脚本会同时扫描 `dist/client` 与 `dist/server` 下的 `.html`、`.json`、`.xml`、`.css`、`.js`、`.mjs`、`.cjs` 文件：
- **长路径优先替换**：按路径长度降序排序，使用负向先行/后行正则避免重复拼接 `https://...` 或误伤路径中间段。
- **Cloudflare Image Transformations 智能优化**：当 `CF_IMAGE_TRANSFORM` 不为 `false` 时，静态 `.html` / `.json` 中的 `moments/` 与 `images/` 下的 `.jpg` / `.jpeg` / `.png` 图片会被自动重写为：
  ```text
  https://cdn.example.com/cdn-cgi/image/format=webp,quality=100,metadata=keep,onerror=redirect/images/photo.jpg
  ```
  而 `images/avatar.webp` 头像会采用专属轻量参数：`width=256,fit=scale-down,quality=88,format=auto,onerror=redirect`。
  SSR 服务端脚本、RSS XML 与前端 JS 则始终保持 R2 直链，确保音乐播放器与 RSS 阅读器兼容性。
- **前端 0 裂图自动兜底**：即使你忘记在 Cloudflare 开启 Image Transformations 导致 `/cdn-cgi/image/...` 返回 404/403，`src/layouts/BaseLayout.astro` 内置了全局捕获期 `error` 事件监听器，会在瞬间剥离 `/cdn-cgi/image/.../` 前缀并无缝回退到 R2 原图直链，访客无感知。

#### 阶段六：`R2_PRUNE_DIST` 静态副本瘦身
Cloudflare Workers Static Assets 对单次部署的文件总体积与文件数有一定限额。当配置了 `PUBLIC_CDN_URL` 且未显式设置 `R2_PRUNE_DIST=false` 时，脚本会自动删除 `dist/client/` 下已经成功同步到 R2 的媒体副本，大幅缩小 Worker 上传包体、加快部署速度。

---

## 2. Cloudflare 部署高频报错与排障手册

| 报错现象 / 日志特征 | 根本原因 | 解决方案 |
| :--- | :--- | :--- |
| `Error: Worker name in wrangler.toml does not match...` | Cloudflare Dashboard 创建的 Worker 名称与 `wrangler.toml` 第 1 行 `name` 不一致。 | 统一两者名称（建议都改为你的项目名），推送后重新触发构建。 |
| `上传失败 images/xxx.webp: HTTP 403 AccessDenied` | R2 S3 API Token 权限不足，或 Token 绑定的 Bucket 名称与 `R2_BUCKET` 不一致，或 `R2_ACCOUNT_ID` 填错。 | 在 R2 API Tokens 重新核对权限为 **Object Read & Write**、所选桶名与 `R2_BUCKET` 逐字一致，并确认 Build Variables 中无首尾空格。 |
| `sync-r2` 提示 `R2 上传凭证未配置，已跳过自动上传` | 把 `R2_ACCOUNT_ID` / `R2_ACCESS_KEY_ID` 等填到了 **Runtime Variables** 而非 **Build Variables**。 | 将 4 个 R2 同步凭证与 `PUBLIC_CDN_URL` 移至 **Settings → Build → Variables and secrets**，然后点击 **Retry build**。 |
| 线上打开图片显示正常，但浏览器控制台报错 `Refused to load image ... violates Content-Security-Policy` | `PUBLIC_CDN_URL` 只配在 Build 变量而未同步至 Runtime，或更改了 R2 域名但未重新构建。 | 确保 `PUBLIC_CDN_URL` 同时配置在 Build Variables（供静态页）与 Runtime Text（供 SSR 页 `middleware.ts` 放行），或进入 `/admin` 的 CSP 面板刷新策略。 |
| 访问 `/admin` 提示未配置管理员密钥或登录失败 | `ADMIN_PASSWORD_HASH` / `ADMIN_SESSION_SECRET` 错放在了 Build Variables，或忘记点 Deploy 生效。 | 在 **Settings → Variables and Secrets** 以 **Type: Secret** 添加上述两项，点击 **Save and deploy**。 |
| 在 `/admin` 点击发布文章报错 `GitHub 403 Resource not accessible by personal access token` | `GITHUB_TOKEN` 权限不足，或未选择对应的 `GITHUB_REPO` 仓库。 | 重新生成 GitHub Fine-grained PAT：Repository access 选中你的博客仓库，Repository permissions 中将 **Contents** 设为 **Read and write**，更新 Runtime Secret。 |
| 日志显示 `kvBinding: CF_EPHEMERAL_LRU`，重启后相册/遥测缓存丢失 | 未绑定 KV 命名空间，或变量名拼写错误（例如写成了小写 `session`）。 | 进入 **Settings → Bindings** 添加 KV 绑定，Variable name 严格大写 `SESSION`（或取消 `wrangler.toml` 中 `[[kv_namespaces]]` 注释并填入真实 ID）。 |
| Cloudflare Logs 中看不到 `[cron-warm]` 执行记录 | 未触发 Cron，或 `wrangler.toml` 中 `[triggers]` 被删改。 | 进入 Worker → **Settings → Trigger Events → Cron Triggers** 确认 `*/15 * * * *` 已生效；也可在该页面点击 **Test** 手动触发一次并观察实时日志。 |
| 页面图片出现 `/cdn-cgi/image/` 403 请求（虽然页面自动回退显示了） | 当前域名未在 Cloudflare 开启 **Speed → Optimization → Image Transformations**，但 `CF_IMAGE_TRANSFORM` 默认为 `true`。 | 如不需要在线裁剪转码，在 Build Variables 中添加 `CF_IMAGE_TRANSFORM=false`，即可彻底消除无谓的回退请求。 |

至此，你的 Quasar 站点已经具备了企业级的边缘部署、定时预热与零流量费 R2 CDN 架构。下一章我们将进入核心内容创作与视觉定制：**《03 · 文章系统、全站 DIY 视觉定制与 LaTeX 数学排版全书》**。

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [KV/R2/D1 与环境变量](05-kv-r2-d1-bindings) | [返回 Wiki 首页](Home) | [文章架构与写作规范](07-posts-architecture-and-markdown) |
