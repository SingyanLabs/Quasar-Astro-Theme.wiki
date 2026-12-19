> 🏠 [Wiki 首页](Home) / **云端部署与存储** / `05 / 31`

# Cloudflare Workers Git 接入与源码解剖

> 零门槛接入 Cloudflare Workers Builds，逐行解析 wrangler.toml 与 src/worker.ts。

📂 **领域**：云端部署与存储 &nbsp;·&nbsp; 🏷️ **标签**：`#Cloudflare` `#Workers` `#部署` &nbsp;·&nbsp; ⏱️ **阅读**：约 5 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/04-cloudflare-workers-deploy)

---

**Cloudflare Workers** 是 Quasar v2.0.0 的原生一等公民部署平台。借助 Workers Static Assets（静态资源零冷启动边缘分发）与按需 SSR（服务端动态路由）、KV 边缘键值缓存、R2 零出站费对象存储以及 Cron Trigger 定时预热，你可以在免费额度内跑起一座兼具 3D 生态地球、云相册、全站 Strict Nonce CSP 与在线管理后台的现代化独立站点。

但 Cloudflare Workers Builds 有两处新手极易踩坑的机制：一是 **Build Variables（构建期变量）与 Runtime Variables/Secrets（运行期变量）完全隔离**；二是 **R2 在构建期通过 S3 API 同步媒体，在运行期通过 Binding 供 `/admin` 后台读写**。本章把每一行配置、每一个 Dashboard 点击路径和每一条报错根因一次讲透。

---

## 1. Cloudflare Workers Builds 零门槛 Git 接入全流程

推荐使用 Cloudflare 官方的 **Workers Builds**（直接关联 GitHub / GitLab 仓库，每次 `git push` 自动构建并原子切换线上版本），无需在本地维护复杂的 CI 脚本。

### Step 1：创建 Worker 并关联代码仓库

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)，在左侧菜单点击 **Compute (Workers) → Workers & Pages**。
2. 点击右上角 **Create** → 选择 **Workers** 选项卡 → 点击 **Continue with Git**（或 **Connect to Git**）。
3. 授权你的 GitHub 账号，在仓库列表中选中你 Fork 或推送的 Quasar 仓库（建议设为私有仓库以便安全管理草稿与配置，但不影响公开部署）。

### Step 2：填写构建与部署参数

在 **Set up your application** 配置界面，按以下精确值填写：

| 配置项 | 推荐填写值 | 工程说明 |
| :--- | :--- | :--- |
| **Project name** | `quasar-blog`（需与 `wrangler.toml` 的 `name` 一致） | 若修改了项目名，务必同步修改根目录 `wrangler.toml` 第 1 行 `name = '...'`，否则部署时会报 Worker 名称不匹配。 |
| **Production branch** | `main` | 推送到此分支自动触发生产环境发布；其他分支自动生成预览 URL。 |
| **Build command** | `pnpm build` | 依次执行 ReScript 编译 → FFI 校验 → `astro build` → Sitemap 归位 → `scripts/sync-r2.mjs` 媒体同步。 |
| **Deploy command** | `npx wrangler deploy` | 读取根目录 `wrangler.toml`，将 `dist/client` 静态资源与 `src/worker.ts` 边缘函数一并推送至 Workers。 |
| **Root directory** | 留空（`/`） | 除非你的 Quasar 放在 Monorepo 子目录。 |

### Step 3：Node 26 自动探测机制

Cloudflare Workers Builds 构建容器会自动读取仓库根目录的 `.node-version` 文件：

```text
26
```

因此在绝大多数情况下，构建日志开头会自动出现 `Detected .node-version: 26` 并切换至 Node 26 与匹配的 pnpm 版本。如果你在日志中发现容器回落到了旧版 Node（如 Node 20/22），请在 **Settings → Build → Variables and secrets** 中额外添加一条 Build 变量：`NODE_VERSION = 26`。

### Step 4：绑定自定义域名（Custom Domains）

首次部署成功后，Worker 会获得一个 `*.workers.dev` 子域名。强烈建议立即绑定自己的独立域名（国内与海外访问稳定性远高于 `workers.dev`）：

1. 进入当前 Worker → **Settings → Domains & Routes**。
2. 点击 **+ Add** → 选择 **Custom domain**。
3. 输入你的主域名（例如 `blog.example.com` 或根域名 `example.com`），点击 **Add domain**。Cloudflare 会自动签发免费 TLS 证书并写入 DNS 解析记录。
4. 同步更新项目中的 `astro.config.mjs`（`site: 'https://blog.example.com'`）与 `src/config.ts` 中 `BUCKET_CONFIG.actionUrl`、`FRIENDS_CONFIG.siteInfo.url`，确保 Canonical URL、RSS、Sitemap 与 Open Graph 链接全部指向正式域名。

---

## 2. `wrangler.toml` 与 `src/worker.ts` 逐行源码解剖

### 1. `wrangler.toml` 完整配置与逐行解析

根目录下的 `wrangler.toml` 是 Cloudflare Workers 的核心清单文件，源码如下：

```toml
name = 'quasar-blog'
main = "src/worker.ts"
compatibility_flags = ["nodejs_compat"]
compatibility_date = "2026-12-01"

[triggers]
crons = ["*/15 * * * *"]

[observability.logs]
enabled = true
head_sampling_rate = 1
invocation_logs = true
persist = true

[observability.traces]
enabled = true
head_sampling_rate = 0.2
persist = true

# 如部署平台未自动继承 Dashboard 上的 KV 绑定，取消下方注释并填入 quasar-blog-session 的 Namespace ID
# [[kv_namespaces]]
# binding = "SESSION"
# id = "YOUR_KV_NAMESPACE_ID"

# 如需在 /admin 后台直接上传/管理 R2 媒体，取消下方注释并填入你的 R2 存储桶名（或在 Dashboard 绑定）
# [[r2_buckets]]
# binding = "MEDIA_BUCKET"
# bucket_name = "YOUR_R2_BUCKET_NAME"
```

逐段拆解其设计意图：

- **`name = 'quasar-blog'`**：Worker 的全局唯一服务名，必须与 Cloudflare Dashboard 中创建的 Worker 名称一致。
- **`main = "src/worker.ts"`**：指向 Quasar 自定义的 Worker 入口，而非 `@astrojs/cloudflare` 默认的纯 HTTP 入口。这样既能拦截 Astro SSR 请求，又能挂载 `scheduled()` 定时触发器。
- **`compatibility_flags = ["nodejs_compat"]`** 与 **`compatibility_date = "2026-12-01"`**：开启 Workers 运行时的 Node.js 兼容层（支持 `node:crypto`、`node:buffer` 等模块），供 PBKDF2 加密、HTML/Markdown 解析与 Astro 7 服务端渲染安全调用。
- **`[triggers]` → `crons = ["*/15 * * * *"]`**：每 15 分钟在边缘后台自动唤醒一次 `scheduled()` 函数，主动拉取最新 NASA EONET 地球气候事件并按需刷新相册首屏缓存，彻底消除用户首访时的冷等待。
- **`[observability.logs]`**：开启全量（`head_sampling_rate = 1`）实时调用日志与持久化（`persist = true`），便于在 Cloudflare Dashboard **Observability → Logs** 中直接查看 `[cron-warm]` 预热结果、CSP 拦截告警与 API 异常堆栈。
- **`[observability.traces]`**：以 20% 采样率（`head_sampling_rate = 0.2`）记录分布式链路追踪，定位慢查询或上游 API 超时，同时避免消耗过多追踪额度。
- **KV / R2 绑定注释块**：如果你习惯用 GitOps（一切声明在代码中），取消注释并填入真实 ID/桶名；如果你习惯在 Cloudflare Dashboard 图形化管理，则保持注释状态即可（**切记不要在 `wrangler.toml` 中保留占位符 `YOUR_KV_NAMESPACE_ID` 同时取消注释，否则部署会直接失败**）。

### 2. `src/worker.ts` 与 `src/lib/kv-refresh.ts` 协作机制

查看 `src/worker.ts` 完整源码：

```ts
import { handle } from '@astrojs/cloudflare/handler';
import { refreshEarthTelemetryKv, refreshAlbumsKv } from './lib/kv-refresh';

function bindActiveCloudflareContext(env: Record<string, any>, ctx: any) {
  const g = globalThis as any;
  if (env && typeof env === 'object') {
    g.__quasarCfEnv = env;
  }
  if (ctx && typeof ctx === 'object') {
    g.__quasarCfCtx = ctx;
  }
}

export default {
  async fetch(request: Request, env: Record<string, any>, ctx: any) {
    bindActiveCloudflareContext(env, ctx);
    return handle(request, env, ctx);
  },

  async scheduled(_controller: any, env: Record<string, any>, ctx: any) {
    bindActiveCloudflareContext(env, ctx);
    const task = Promise.allSettled([
      refreshEarthTelemetryKv(env),
      refreshAlbumsKv(env),
    ]).then(([earth, albums]) => {
      console.log(
        `[cron-warm] earth=${earth.status === 'fulfilled' ? earth.value : 'err'} albums=${albums.status === 'fulfilled' ? albums.value : 'err'}`
      );
    });

    if (ctx && typeof ctx.waitUntil === 'function') {
      ctx.waitUntil(task);
    } else {
      await task;
    }
  },
};
```

这里暗藏了三层架构巧思：

1. **三层兜底的 `env` 注入**：`src/lib/runtime/index.ts` 的 `resolveCfEnv()` 会依次尝试 (1) Astro 7 / `@astrojs/cloudflare` v14 标准的 `import('cloudflare:workers')`、(2) 旧版 `locals.runtime.env`、(3) `src/worker.ts` 挂载的 `globalThis.__quasarCfEnv`。无论 Astro 或适配器小版本如何迭代，KV/R2/D1 绑定与机密变量永远不会丢失。
2. **`Promise.allSettled` 故障隔离**：每 15 分钟 Cron 触发时，`refreshEarthTelemetryKv(env)` 与 `refreshAlbumsKv(env)` 并行执行且互不牵连——即使 Google Photos 偶尔超时，NASA 气候遥测依然正常写入 KV，并在日志中输出清晰的状态摘要（如 `[cron-warm] earth=updated albums=fresh`）。
3. **精打细算的 KV 写入配额（`src/lib/kv-refresh.ts`）**：
   - 地球气候遥测键名为 `eonet:v3:latest`，TTL 为 **15 分钟**（`EARTH_REFRESH_TTL_MS = 15 * 60 * 1000`），与 Cron 周期严丝合缝；若 NASA 上游超时，自动回落至 5 个活跃火山/气旋基准兜底点位。
   - 云相册键名前缀为 `albums:v1:init:`，自动增量刷新间隔设为 **12 小时**（`ALBUM_INIT_TTL_MS = 12 * 60 * 60 * 1000`），避免每 15 分钟无意义消耗 Cloudflare 免费版每天 1,000 次 KV 写入额度；同时将每张照片压缩为 6 元素精简元组 `CompactPhotoTuple = [id, mediaPath, width, height, takenMs, durationMs]`，剥离重复的 `https://lh3.googleusercontent.com/` 前缀，单 Key 体积直降 **85% 以上**。

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [Setup 向导与排障](03-setup-wizard-and-faq) | [返回 Wiki 首页](Home) | [KV/R2/D1 与环境变量](05-kv-r2-d1-bindings) |
