> 🏠 [Wiki 首页](Home) / **入门与环境** / `01 / 31`

# 技术栈全景与同构孤岛理念

> 理解 Quasar v2.0.0 为什么采用 Astro v7 多框架同构孤岛架构，以及各技术栈的精确分工。

📂 **领域**：入门与环境 &nbsp;·&nbsp; 🏷️ **标签**：`#架构` `#Astro` `#入门` &nbsp;·&nbsp; ⏱️ **阅读**：约 3 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/01-architecture-overview)

---

欢迎翻开 **Quasar v2.0.0** 官方文档知识库第一章。整套 Wiki 共 31 篇专题文档、涵盖六大核心领域，完整覆盖从本地初始化、Cloudflare 边缘部署、各内容板块创作，到管理后台、安全密钥与 Strict Nonce CSP 的全部工程细节。

本章聚焦最核心的起步与架构问题：**Quasar 到底由哪些技术栈拼装而成？为什么要求 Node 26？5 种运行模式在底层如何工作、各自该怎么构建与上线？以及如何用内置的 TUI / GUI 配置向导在 3 分钟内完成全站初始化。**

---

## 1. 技术栈全景拆解：为什么是「多框架同构孤岛」？

现代个人博客常见两个极端：要么退回纯静态生成器，交互呆板、缺乏动态能力；要么套上庞大的单页应用框架（SPA），首屏就要下载数百 KB 运行时，文字还没显示出来手机先发烫。

Quasar v2.0.0 采用 **Astro 7 同构孤岛架构（Co-located Islands Architecture）**，遵循「默认零客户端 JavaScript，按交互场景精准匹配最轻量引擎」的设计原则。`package.json` 与 `astro.config.mjs` 中引入的每一项依赖都有明确且不可替代的边界：

| 架构层次 | 核心技术与版本 | 典型源码位置 | 承担职责与选型理由 |
| :--- | :--- | :--- | :--- |
| **底层框架** | **Astro 7** (`astro ^7.4.14`) | `astro.config.mjs`、`src/pages/`、`src/layouts/` | 静态优先混合渲染（`output: 'static'` + 按需 SSR）、原生 View Transitions（`ClientRouter`）、Markdown 统一管线与零客户端 JS 默认直出。 |
| **分类筛选群岛** | **Svelte 5** (`svelte ^5.25.0`, `@astrojs/svelte ^7.0.5`) | `src/islands/posts/PostsFilter.svelte`、`src/islands/notes/NotesFilter.svelte` | 使用 Svelte 5 Runes（`$props()`、`$state()`）实现零虚拟 DOM 响应式状态，搭配 `client:idle` 空闲水合，编译产物体积极小。 |
| **全站实时搜索** | **SolidJS** (`solid-js ^1.9.5`, `@astrojs/solid-js ^5.1.0`) | `src/islands/navbar/search/SearchResults.solid.tsx` | 细粒度 Signal（`createSignal` / `createMemo`）实现按键级 $O(1)$ DOM 局部更新，通过 `solidJs({ include: ['**/*.solid.tsx', '**/*.solid.jsx'] })` 精准限定作用域，杜绝与 Svelte 冲突。 |
| **首页桌面小部件** | **Lit 3** (`lit ^3.2.1`) | `src/islands/widgets/QuasarQuoteElement.ts`、`QuasarWeatherClock.ts` | 基于浏览器原生 Web Components 标准封装天气时钟与每日语录挂件，跨页切换（View Transitions）时状态稳定、零框架侵入。 |
| **3D 生态地球** | **Three.js** (`three ^0.185.1`) | `src/islands/earth/` | 渲染 58,000 颗星空粒子（低性能模式自动收敛至 4,000）与可交互 3D 气候地球，经 Rollup 拆分为独立 `vendor-three` 与 `island-earth` 分包，仅首页按需加载。 |
| **电影级动效** | **GSAP 3** (`gsap ^3.15.1`) | `src/core/island-scheduler.js`、各孤岛 `engine.js` | 负责开屏字母弹跳、卡片入场、`Draggable` 灵感切片拖拽与 `ScrollTrigger` 视差；同样拆分出 `vendor-gsap`、`vendor-gsap-draggable`、`vendor-gsap-scrolltrigger` 三个按需块。 |
| **安全与鉴权内核** | **ReScript 11** (`rescript ^11.1.4`) | `src/rescript/AdminCrypto.res`、`AdminGitHub.res`、`AdminGuard.res` | 利用 ML 家族的强静态类型与模式匹配编写 PBKDF2 密码验签、HMAC 会话签发、GitHub API 提交与后台守卫逻辑，构建前由 `scripts/verify-rescript-ffi.mjs` 强制校对 FFI 完整性。 |
| **样式与排版** | **Tailwind CSS 3** (`^3.4.19`) + 原生 CSS 变量 + **KaTeX** | `src/layouts/BaseLayout.astro`、`src/islands/*/*.css` | 局部功能样式按孤岛就近隔离；Markdown 通过 `remark-math` + `rehype-katex` 在构建期完成 LaTeX 静态 HTML 编译，客户端零公式解析开销。 |

### Vite Rollup 分包策略（`astro.config.mjs`）

为了确保 Lighthouse 性能评分与长效浏览器缓存命中率，`astro.config.mjs` 的 `vite.build.rollupOptions.output.manualChunks` 对重型第三方依赖做了显式分包隔离：

```js
manualChunks(id) {
  if (id.includes('node_modules/three')) return 'vendor-three';
  if (id.includes('node_modules/gsap') && id.includes('Draggable')) return 'vendor-gsap-draggable';
  if (id.includes('node_modules/gsap') && id.includes('ScrollTrigger')) return 'vendor-gsap-scrolltrigger';
  if (id.includes('node_modules/gsap')) return 'vendor-gsap';
  if (id.includes('/src/core/island-scheduler')) return 'core-scheduler';
  if (id.includes('/src/islands/earth/engine')) return 'island-earth';
  if (id.includes('node_modules/svelte')) return 'vendor-svelte';
  if (id.includes('node_modules/solid-js')) return 'vendor-solid';
  if (id.includes('node_modules/lit') || id.includes('node_modules/@lit')) return 'vendor-lit';
}
```

这意味着：读者点开一篇纯技术文章时，浏览器**完全不会下载** `vendor-three`（Three.js）或 `vendor-gsap-draggable`；而当文章页需要分类筛选时，也只会懒加载几 KB 的 `vendor-svelte`。

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| *已是第一章* | [返回 Wiki 首页](Home) | [环境准备与 pnpm](02-environment-setup) |
