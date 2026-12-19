<div align="center">

# 🌌 Quasar v2.0.0 官方文档知识库

**面向 Astro v7 多框架同构孤岛架构的新一代个人博客主题完整工程手册**

[![Online Wiki](https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E6%96%87%E6%A1%A3%E7%AB%99-wiki.singyan.top-015EFB?style=flat-square)](https://wiki.singyan.top) [![Version](https://img.shields.io/badge/Quasar-v2.0.0-2563EB?style=flat-square)](https://github.com/SingyanLabs/Quasar-Astro-Theme) [![Astro](https://img.shields.io/badge/Astro-v7-BC52EE?style=flat-square)](https://astro.build) [![Node](https://img.shields.io/badge/Node.js-26%2B-339933?style=flat-square)](https://nodejs.org) [![Docs](https://img.shields.io/badge/Wiki-31_%E7%AF%87%E5%85%A8%E9%87%8F%E6%96%87%E6%A1%A3-0F172A?style=flat-square)](#%E5%85%A8%E9%87%8F%E6%96%87%E6%A1%A3%E7%9B%AE%E5%BD%95)

[🌐 在线文档站](https://wiki.singyan.top) &nbsp;·&nbsp; [⚡ 快速开始](02-environment-setup) &nbsp;·&nbsp; [🏗️ 架构全景](01-architecture-overview) &nbsp;·&nbsp; [☁️ Cloudflare 部署](04-cloudflare-workers-deploy) &nbsp;·&nbsp; [🛡️ Admin 与安全内核](23-admin-architecture-and-totp) &nbsp;·&nbsp; [✨ 在线演示](https://demo.singyan.top/) &nbsp;·&nbsp; [📦 GitHub 仓库](https://github.com/SingyanLabs/Quasar-Astro-Theme)

</div>

> [!NOTE]
> 如需体验全文检索（`⌘K`）、交互式 5 模式快速入门、目录大纲跟随与深浅色沉浸排版，欢迎直接访问官方在线文档站：**[wiki.singyan.top](https://wiki.singyan.top)**（[交互式快速入门](https://wiki.singyan.top/quick-start) · [文档知识库](https://wiki.singyan.top/wiki)）。

---

## ✨ 四大核心维度

| 核心维度 | 工程实现与能力亮点 | 深入阅读 |
| :--- | :--- | :--- |
| **📖 出版级阅读体验** | 精调中文与代码排版、内置 KaTeX 数学公式引擎、无闪烁 Lightbox 灯箱与深浅主题无缝切换。 | [文章系统与排版](07-posts-architecture-and-markdown) · [KaTeX 演示](08-latex-katex-showcase) |
| **🌀 零等待物理动效** | View Transitions 原生路由过渡、卡片到正文的物理形变转场与 3D 生态地球交互。 | [视觉 DIY 手册](09-theme-diy-customization) · [3D 生态地球](21-about-and-3d-earth) |
| **⚡ 零冗余孤岛性能** | Astro 7 + Svelte 5 + SolidJS + Lit 3 按需水合，默认零客户端 JS，支持纯静态 SSG 与边缘 SSR。 | [同构孤岛理念](01-architecture-overview) · [5 种部署模式](02b-five-deployment-modes) |
| **🛡️ 强类型安全防线** | ReScript 11 编写 Admin 安全内核、5 种登录鉴权与每请求动态 Strict Nonce CSP 自动放行。 | [ReScript 后台内核](23-admin-architecture-and-totp) · [Strict Nonce CSP](26-csp-architecture-and-autoflow) |

---

## ⚡ 3 分钟本地启动

```bash
# 1. 克隆 Quasar 主题仓库
git clone https://github.com/SingyanLabs/Quasar-Astro-Theme.git
cd Quasar-Astro-Theme

# 2. 安装依赖（需 Node.js 26+ 与 pnpm）
pnpm install

# 3. 运行交互式配置向导（支持 TUI / GUI 双模式）
pnpm run setup

# 4. 启动本地开发服务器
pnpm run dev
```

> [!TIP]
> 首次使用建议先依次阅读 [环境准备](02-environment-setup) → [5 种运行与部署模式](02b-five-deployment-modes) → [Setup 交互配置向导](03-setup-wizard-and-faq)，再根据你的托管平台选择纯静态或 Cloudflare Workers 边缘部署。

---

## 🧭 推荐阅读路径

- **🚀 新手建站上线**：[技术栈全景](01-architecture-overview) → [环境准备](02-environment-setup) → [5 种部署模式](02b-five-deployment-modes) → [Cloudflare Workers 部署](04-cloudflare-workers-deploy) → [KV / R2 / D1 绑定](05-kv-r2-d1-bindings)
- **✍️ 内容创作与个性化**：[文章与 Markdown 规范](07-posts-architecture-and-markdown) → [主题视觉 DIY](09-theme-diy-customization) → [音乐室](10-music-room-architecture) · [云端相册](13-albums-google-photos) · [时刻时间线](15-moments-timeline-and-schema) · [星空语阁](17-notes-salon-and-schema)
- **🔐 后台运维与安全进阶**：[Admin 安全内核与 TOTP](23-admin-architecture-and-totp) → [五种登录鉴权](24-admin-auth-and-storage) → [Strict Nonce CSP](26-csp-architecture-and-autoflow) → [孤岛调度器与 MCP](28-island-scheduler-and-mcp)

---

## 📚 全量文档目录

### 🚀 一、入门与环境（4 篇）

> 从技术栈全景、Node 26 环境搭建、5 种部署模式到交互式配置向导，3 分钟完成建站起步。

| 序号 | 文档标题 | 内容导览 |
| :---: | :--- | :--- |
| `01` | **[技术栈全景与同构孤岛理念](01-architecture-overview)** | 理解 Quasar v2.0.0 为什么采用 Astro v7 多框架同构孤岛架构，以及各技术栈的精确分工。 |
| `02` | **[环境准备：Node.js 与 pnpm 工作区](02-environment-setup)** | 配置 Node.js 版本约束、.node-version 与 pnpm-workspace.yaml 的快速准备指南。 |
| `03` | **[5 种运行与部署模式全解](02b-five-deployment-modes)** | 从纯静态 SSG 到 Cloudflare Workers 全栈、Node SSR 的 5 种运行与部署模式实战对照。 |
| `04` | **[Setup 交互配置向导与常见排障](03-setup-wizard-and-faq)** | 使用 TUI / GUI 双引擎配置向导快速初始化站点，附常见安装与启动故障排查表。 |

### ☁️ 二、云端部署与存储（3 篇）

> Cloudflare Workers Git 一键接入、KV / R2 / D1 绑定铁律与 R2 CDN 媒体同步排障。

| 序号 | 文档标题 | 内容导览 |
| :---: | :--- | :--- |
| `05` | **[Cloudflare Workers Git 接入与源码解剖](04-cloudflare-workers-deploy)** | 零门槛接入 Cloudflare Workers Builds，逐行解析 wrangler.toml 与 src/worker.ts。 |
| `06` | **[KV / R2 / D1 绑定与环境变量铁律](05-kv-r2-d1-bindings)** | Dashboard 存储绑定实操指南，彻底分清 Build Variables 与 Runtime Variables / Secrets。 |
| `07` | **[R2 CDN 媒体同步与部署排障手册](06-r2-cdn-sync-and-faq)** | 深入剖析 PUBLIC_CDN_URL、R2 S3 Token 与 sync-r2.mjs 自动同步流水线，附高频报错排查。 |

### ✍️ 三、写作排版与定制（3 篇）

> 文章系统架构、Markdown 与 KaTeX 数学公式排版规范，以及全站视觉主题 DIY 手册。

| 序号 | 文档标题 | 内容导览 |
| :---: | :--- | :--- |
| `08` | **[文章系统架构与 Markdown 写作规范](07-posts-architecture-and-markdown)** | 拆解文章系统核心组件、Frontmatter 全字段规范、出版级表格与 Callout 提示框语法。 |
| `09` | **[LaTeX / KaTeX 数学公式排版实景演示](08-latex-katex-showcase)** | 零客户端运行时开销的服务端 KaTeX 数学公式渲染效果，涵盖行内公式、矩阵与物理方程。 |
| `10` | **[全站 DIY 视觉定制与主题色配置](09-theme-diy-customization)** | 自定义主题色、字体、双境深浅样式、导航栏与布局细节的完整 DIY 手册。 |

### 🧩 四、核心板块图鉴（13 篇）

> 覆盖音乐室、Google Photos 云端相册、时刻时间线、星空语阁、友链、3D 地球与 Lit 挂件。

| 序号 | 文档标题 | 内容导览 |
| :---: | :--- | :--- |
| `11` | **[音乐室：跨页不断音引擎与全站联动](10-music-room-architecture)** | 揭秘跨页持久化音频实例、波形动效以及与顶栏、搜索框、右键菜单的实时联动机制。 |
| `12` | **[音乐室：曲库写法、LRC 歌词与示范曲](11-music-content-and-lyrics)** | src/content/music/*.md 实战模板、同步 LRC 歌词格式规范、内置 CC0 示范曲与在线歌词编辑。 |
| `13` | **[音乐室：R2 音频托管、DIY 与排障](12-music-r2-and-diy)** | 使用 Cloudflare R2 托管音频并自动放行 CSP，附音乐室进阶 DIY 与常见问题排查。 |
| `14` | **[云端相册：Google Photos 接入与四层缓存](13-albums-google-photos)** | 从零接入 Google Photos 共享相册，解析四层边缘缓存架构与视频流优雅回退方案。 |
| `15` | **[云端相册：零闪烁灯箱、EXIF 与 SSG 行为](14-albums-lightbox-and-exif)** | 三段式零闪烁全局灯箱流水线、前端 EXIF 拍摄参数解析、Cron 预热与纯静态表现。 |
| `16` | **[时刻时间线：板块架构与交互引擎](15-moments-timeline-and-schema)** | 朋友圈式轻量动态流技术栈、src/content/moments/*.md 规范与前端交互引擎解密。 |
| `17` | **[时刻时间线：单页 SEO、R2 图床与后台发布](16-moments-seo-r2-and-diy)** | 独立单页 SEO 与 JSON-LD 结构化数据、零双重请求图床优化及后台随时发布指南。 |
| `18` | **[星空语阁：文学沙龙架构与卷页算法](17-notes-salon-and-schema)** | 摘录与短句沙龙的整体架构、src/content/notes/*.md 字段规范与 FLIP 卷页交互机制。 |
| `19` | **[星空语阁：独立 SEO 路由与深度 DIY](18-notes-seo-and-diy)** | /notes/[slug] 独立路由与全站搜索打通、NOTES_CONFIG 自定义选项及排障清单。 |
| `20` | **[友链与双轨出站安全门配置](19-friends-and-external-guard)** | 友链卡片 Schema 与排序逻辑，以及 SITE_CONFIG.externalGuard 双轨外链跳转拦截。 |
| `21` | **[多星归结 Relay 与友链头像 CSP 放行](20-relay-and-avatar-csp)** | 对比 Relay js 与 html 模式、自建随机串门池、友链外链头像自动 CSP 放行原理与排障。 |
| `22` | **[关于页六大叙事与 3D 生态地球剖析](21-about-and-3d-earth)** | 定制 /about 叙事章节，深入解析 Three.js 实时晨昏线地球与 NASA EONET 遥测数据。 |
| `23` | **[Lit 3 磁吸挂件、抛物线开屏与排障](22-widgets-intro-and-faq)** | Lit 3 原生 Web Components 首页毛玻璃磁吸挂件、抛物线蓝点开屏幕布与综合排障。 |

### 🛡️ 五、后台与安全内核（5 篇）

> ReScript 11 安全内核、TOTP 密钥向导、五种鉴权方式、六大工作台与 Strict Nonce CSP。

| 序号 | 文档标题 | 内容导览 |
| :---: | :--- | :--- |
| `24` | **[Admin 后台：ReScript 安全内核与 TOTP 向导](23-admin-architecture-and-totp)** | ReScript 11 强类型鉴权内核、7 大后台孤岛与 pnpm admin:secret 密钥二维码生成实战。 |
| `25` | **[Admin 后台：五种登录鉴权与云端写入](24-admin-auth-and-storage)** | Passkey、TOTP、OAuth 等五种登录鉴权实操，以及 GitHub Fine-grained PAT、KV 与 R2 写入绑定。 |
| `26` | **[Admin 后台：六大工作台、彻底关闭与排障](25-admin-workbench-and-disable)** | 六大在线编辑工作台功能巡礼、在纯静态模式彻底关闭后台（零暴露）及生产排障。 |
| `27` | **[Strict Nonce CSP 架构与三层自动放行](26-csp-architecture-and-autoflow)** | 每请求 128-bit Nonce CSP 引擎的六大核心文件职责与三层零配置自动放行机制。 |
| `28` | **[CSP 指令速查、CLI 工具与违规排障](27-csp-directives-and-cli)** | 七大 CSP 指令与主流第三方插件放行配方、pnpm csp 命令行管理与 DevTools 排障实战。 |

### ⚙️ 六、底层架构与生态（3 篇）

> 同构孤岛调度器、AI 原生 MCP / WebMCP 协议、液态右键菜单、PWA 与抗压异常页。

| 序号 | 文档标题 | 内容导览 |
| :---: | :--- | :--- |
| `29` | **[同构孤岛调度器与 AI 原生 MCP / WebMCP](28-island-scheduler-and-mcp)** | 详解 src/core/island-scheduler.js 生命周期调度，以及服务端 MCP 与客户端 WebMCP 协议。 |
| `30` | **[液态右键菜单、零依赖 PWA 与离线拾星](29-context-menu-and-pwa)** | 全局液态毛玻璃右键菜单 DIY 扩展、manifest + sw.js 零依赖 PWA 与 /offline 引力拾星游戏。 |
| `31` | **[抗压异常页、经典兼容页与隐私合规](30-error-pages-and-compat)** | 抗压单文件 /403 与极简 /404 页面、/classic 与 /ie 老旧浏览器兼容及 security.txt 规范。 |
