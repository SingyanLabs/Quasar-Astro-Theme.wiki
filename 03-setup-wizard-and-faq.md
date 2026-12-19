> 🏠 [Wiki 首页](Home) / **入门与环境** / `04 / 31`

# Setup 交互配置向导与常见排障

> 使用 TUI / GUI 双引擎配置向导快速初始化站点，附常见安装与启动故障排查表。

📂 **领域**：入门与环境 &nbsp;·&nbsp; 🏷️ **标签**：`#Setup` `#向导` `#排障` &nbsp;·&nbsp; ⏱️ **阅读**：约 6 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/03-setup-wizard-and-faq)

---

## 1. Setup 交互式配置向导全解（TUI 与 GUI 双引擎）

手写 `.env`、`wrangler.toml` 和 `src/config.ts` 既枯燥又容易写错变量名。Quasar v2.0.0 内置了两套零外部依赖的官方配置向导：**终端真彩 TUI（`scripts/setup.mjs`）** 与 **本地暗色网页工作室 GUI（`scripts/setup-gui.mjs`）**。

### 1. 全部命令与 CLI 参数速查表

| 命令 / 参数 | 底层执行 | 核心作用 |
| :--- | :--- | :--- |
| `pnpm setup` | `node scripts/setup.mjs` | 启动交互式向导（在交互终端中会询问使用网页 GUI 还是终端 TUI；按 5 步完成全量配置）。 |
| `pnpm setup:gui` | `node scripts/setup-gui.mjs` | 直接启动本地电影级暗色网页工作室（仅监听 `127.0.0.1:4329`，自动打开浏览器）。 |
| `node scripts/setup.mjs --gui` | `scripts/setup.mjs` 转发至 `setup-gui.mjs` | 与 `pnpm setup:gui` 等效。 |
| `node scripts/setup.mjs --tui-only` | `scripts/setup.mjs` | 强制停留在终端真彩 TUI，不弹出网页 GUI 提示（适合 SSH 远程服务器）。 |
| `pnpm status` | `node scripts/setup.mjs --status` | 查看当前 `.env` 生效配置、运行模式、部件开关状态、自动脱敏后的密钥摘要与推荐执行命令。 |
| `pnpm admin:on` | `node scripts/setup.mjs --admin=on` | 一键开启 `/admin` 管理后台（保留原有密码哈希与会话密钥，CF 模式下自动同步 `wrangler.toml`）。 |
| `pnpm admin:off` | `node scripts/setup.mjs --admin=off` | 一键关闭 `/admin` 与 `/api/admin/*`（中间件硬拦截返回 404，保留原密钥方便日后随时重开）。 |
| `node scripts/setup.mjs --preset=cf` | `scripts/setup.mjs` | 快速写入 Cloudflare 纯云模式预设。 |
| `node scripts/setup.mjs --preset=heavy` | `scripts/setup.mjs` | 快速写入 `local-heavy`（LMDB + SQLite）预设。 |
| `node scripts/setup.mjs --preset=memory` | `scripts/setup.mjs` | 快速写入 `node-memory`（纯内存加速）预设。 |
| `node scripts/setup.mjs --preset=nocache` | `scripts/setup.mjs` | 快速写入 `no-cache`（无缓存直读）预设。 |
| `node scripts/setup.mjs --preset=ssg` | `scripts/setup.mjs` | 快速写入 `ssg`（纯静态站）预设。 |
| `pnpm admin:secret` | `node scripts/gen-admin-secret.mjs` | 独立生成 PBKDF2 密码哈希、32+ 位会话密钥与可选 TOTP 2FA Base32 密钥。 |
| `pnpm csp` | `node scripts/csp-policy.mjs` | 管理并同步全站 Strict Nonce CSP 策略与 `_headers` 文件。 |

### 2. `pnpm setup`（终端 TUI）5 步工作流详解

在 SSH 或本地终端运行 `node scripts/setup.mjs --tui-only`，向导会带你走完以下 5 个连贯步骤：

1. **Step 1 · 站点品牌与基础信息**：直接读取并回写 `src/config.ts`（`SITE_CONFIG`、`ABOUT_CONFIG`、`EARTH_CONFIG`、`ALBUMS_CONFIG`、`INTRO_CONFIG`、`FRIENDS_CONFIG`、`BUCKET_CONFIG`）与 `astro.config.mjs` 的 `site` 字段，包括站点标题、副标题、主题色 `#015EFB`、作者名、3D 地球默认聚焦经纬度与开屏动画词。
2. **Step 2 · 运行模式与部署目标**：在 `cloudflare` / `local-heavy` / `node-memory` / `no-cache` / `ssg` 五种模式中单选，自动写入 `QUASAR_RUNTIME_MODE` 与 `QUASAR_DEPLOY_TARGET`。
3. **Step 3 · 动态部件开关**：交互式配置 4 个 `QUASAR_ENABLE_*` 开关，实时提示纯 SSG 自动触发条件。
4. **Step 4 · R2 媒体库与 CDN 配置**：配置 `PUBLIC_CDN_URL`、R2 账号/存储桶/API 凭证以及 `CF_IMAGE_TRANSFORM` / `R2_PRUNE_DIST`；若填入自定义 CDN 域名，自动联动放行 CSP 策略。
5. **Step 5 · Admin 安全与落点清单**：自动调用 `scripts/gen-admin-secret.mjs` 生成高强度 `ADMIN_PASSWORD_HASH` 与 `ADMIN_SESSION_SECRET`，配置可选 GitHub PAT、Google OAuth、Cloudflare Zero Trust。完成后**仅一次性明文展示**需要填入 Cloudflare Dashboard 的机密清单（后续执行 `pnpm status` 将全部脱敏隐藏）。

### 3. `pnpm setup:gui`（本地网页工作室）安全架构

运行 `pnpm setup:gui` 后，Node.js 会启动一个零依赖本地 HTTP 服务：

- **严格本机回环绑定**：仅监听 `127.0.0.1`（默认端口 `4329`，可通过环境变量 `QUASAR_SETUP_PORT=5000 pnpm setup:gui` 自定义），局域网与公网均无法访问。
- **一次性会话令牌保护**：每次启动随机生成内存级 Session Token，所有保存接口校验令牌与同源头，防止跨站请求伪造。
- **可视化联动编辑**：支持实时预览主题色、地图经纬度选点、一键生成 Admin 密钥、导出 Cloudflare Build/Runtime 分层变量清单，点击保存即原子写入 `.env`、`wrangler.toml`、`src/config.ts` 与 `astro.config.mjs`。
- **安全退出**：配置完成后按 `Ctrl+C` 或点击网页左下角关闭按钮即可销毁服务。

### 4. `QUASAR_ENABLE_*` 特性开关完整参考

这 4 个环境变量支持 `1/0`、`true/false`、`on/off`、`yes/no`、`enable/disable` 等布尔写法，同时在构建期（`astro.config.mjs`）与运行期（`src/lib/runtime/features.ts`、`src/middleware.ts`）生效：

| 环境变量 | 默认值（常规 / SSG） | 关闭后的实际效果 |
| :--- | :--- | :--- |
| `QUASAR_ENABLE_DYNAMIC_EARTH` | `true` / `true` | 关闭首页 3D WebGL 地球渲染；同时会强制联动关闭 `enableEarthTelemetry`。 |
| `QUASAR_ENABLE_ALBUMS` | `true` / `false` | 导航栏自动隐藏「相册」入口（`filterNavItems()`），SSG 模式下构建期隔离 `src/pages/albums.astro`。 |
| `QUASAR_ENABLE_EARTH_TELEMETRY` | `true` / `false` | 停止向 `/earth-telemetry.json` 拉取 NASA EONET 实时气候灾难点位，3D 地球保持纯净静态自转。 |
| `QUASAR_ENABLE_ADMIN` | `true` / `false` | `src/middleware.ts` 对 `/admin`、`/admin/*`、`/api/admin/*` 直接返回 `404 Not Found`（带 `private, no-store` 与 `noindex, nofollow`），彻底隐藏后台入口。 |

> **自动纯 SSG 触发规则**：在 `astro.config.mjs` 中，只要非 dev 环境下满足 `(!enableAlbums && !enableEarthTelemetry && !enableAdmin)`，即使未显式指定 `QUASAR_RUNTIME_MODE=ssg`，构建系统也会自动判定 `isPureSsg = true` 并移除服务端适配器。

---

## 2. 常见安装与启动故障排查表

| 报错现象 / 症状 | 根本原因 | 精准解决方案 |
| :--- | :--- | :--- |
| `Unsupported engine: wanted {"node":">=26"}` 或 `ERR_UNKNOWN_BUILTIN_MODULE: node:sqlite` | 本地 Node 版本低于 26（例如停留在 Node 18/20）。 | 执行 `fnm install 26 && fnm use 26` 或 `nvm install 26 && nvm use 26`，然后重新 `pnpm install`。 |
| `rescript: command not found` 或 `Ignored build scripts: rescript, esbuild` | pnpm v10 拦截了依赖构建脚本，或使用了旧版未同步 `pnpm-workspace.yaml` 的 lockfile。 | 确认根目录存在 `pnpm-workspace.yaml`，执行 `pnpm approve-builds` 或删除 `node_modules` 后重新 `pnpm install`。 |
| `verify-rescript-ffi.mjs` 构建期报错失败 | 修改了 `src/rescript/*.res` 但未重新编译生成 `.res.mjs`，导致 FFI 导出不匹配。 | 手动执行 `pnpm res:clean && pnpm res:build`，确认零报错后再运行 `pnpm build`。 |
| `pnpm dev` / `pnpm build` 卡在网络请求或报错 `ECONNREFUSED 127.0.0.1:7890` | 终端残留了失效的代理环境变量（`http_proxy` / `https_proxy`）。 | `pnpm build` 已内置 `env -u http_proxy ...` 自动剥离代理；若 `pnpm dev` 受影响，先执行 `unset http_proxy https_proxy all_proxy HTTP_PROXY HTTPS_PROXY ALL_PROXY`。 |
| `local-heavy` 模式下日志显示 `lmdb (disk-fallback)` | 当前系统架构或容器缺少原生编译工具，`optionalDependencies` 中的 `lmdb` 未安装成功。 | 不影响业务运行（已自动降级为 4000 条 JSON 持久化存储）。若需原生 LMDB 性能，在 Debian/Ubuntu 安装 `build-essential` 后执行 `pnpm rebuild lmdb`。 |
| 访问 `/admin` 返回 `404 Not Found` | `.env` 或 Cloudflare Runtime Variables 中 `QUASAR_ENABLE_ADMIN=false`，或处于 `ssg` 模式。 | 执行 `pnpm admin:on`（或在 Cloudflare Dashboard 将 `QUASAR_ENABLE_ADMIN` 设为 `true`）后重启/重新部署。 |
| `pnpm setup:gui` 提示端口 4329 被占用 | 本机已有另一个 Setup GUI 进程或其它服务占用 4329 端口。 | 指定临时端口启动：`QUASAR_SETUP_PORT=4339 pnpm setup:gui`。 |
| `pnpm build:ssg` 中途被强杀，发现 `src/pages/api` 不见了 | 进程收到无法捕获的 `SIGKILL` (`kill -9`)，未能执行 `finally` 还原钩子。 | 检查根目录是否存在 `.quasar-ssg-stash/`，将其中的 `src/pages/...` 移回对应路径，或直接执行 `git checkout -- src/pages/` 瞬间还原。 |

完成本地初始化与运行模式选型后，请继续阅读 **《02 · Cloudflare Workers、KV/D1/R2 绑定与统一 CDN 部署全书》**，把你的 Quasar 站点正式推上全球边缘网络。

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [5 种运行部署模式](02b-five-deployment-modes) | [返回 Wiki 首页](Home) | [Workers 接入与源码](04-cloudflare-workers-deploy) |
