> 🏠 [Wiki 首页](Home) / **写作排版与定制** / `08 / 31`

# 文章系统架构与 Markdown 写作规范

> 拆解文章系统核心组件、Frontmatter 全字段规范、出版级表格与 Callout 提示框语法。

📂 **领域**：写作排版与定制 &nbsp;·&nbsp; 🏷️ **标签**：`#Markdown` `#Frontmatter` `#排版` &nbsp;·&nbsp; ⏱️ **阅读**：约 7 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/07-posts-architecture-and-markdown)

---

**文章（Posts）** 是博客的长文主阵地，而**视觉与品牌定制**决定了你的站点是「千篇一律的模板」还是「独一无二的数字星球」。

本章分为四大核心篇章：第一部分彻底拆解 `/posts` 文章系统、SolidJS 全站搜索与 RSS 订阅的底层源码；第二部分给出 Markdown 写作、Frontmatter 字段、封面规格与代码块/灯箱的工程规范；第三部分提供可直接渲染验收的 **LaTeX / KaTeX 出版级数学与物理公式实景展台**；第四部分是一份逐字段精讲的 **全站 DIY 视觉定制手册**，覆盖品牌图标、主题色透传、导航栏增删、液态毛玻璃 CSS 参数、字体替换与站长 SEO 验证文件。

---

## 1. 文章系统架构与全部核心组件拆解

Quasar 的文章系统分布在 **页面路由层**、**孤岛交互层（`src/islands/posts/`）** 与 **全站检索/订阅层** 三个平面中，既保证静态 HTML 的秒开速度，又实现了接近原生客户端的丝滑转场。

### 1. 页面路由层

- **文章列表页（`src/pages/posts.astro`）**：
  - 使用 `export const prerender = false;`（纯 SSG 模式下自动静态化），通过 `getCollection('posts')` 加载 `src/content/posts/` 下全部文档。
  - 按 `pubDate` 时间戳降序排列，提取去重后的 `categories = ['All', ...new Set(postsData.map(p => p.category))]`。
  - 计算 `SITE_CONFIG.themeColor` 的 RGB 三元组（如 `#015EFB` → `1, 94, 251`），通过内联 `style="--themeColor: ...; --themeColorRgb: ...;"` 透传给整个视口与外部 CSS 文件。
- **文章正文详情页（`src/pages/posts/[...slug].astro`）**：
  - 声明 `export const prerender = true;`，构建期预渲染每一篇 Markdown 正文，零服务端渲染开销。
  - 调用 Astro 7 的 `const { Content, headings } = await render(post);` 获取渲染正文与标题大纲，自动向 `<BaseLayout type="article">` 注入 `BlogPosting` JSON-LD 结构化数据与 Open Graph / Twitter Card 元信息。
  - 通过 `<link slot="head" ...>` 按需加载带 SRI 完整性校验的 `katex@0.16.21/dist/katex.min.css`，非文章页面完全不加载 KaTeX 样式表。

### 2. `src/islands/posts/` 全部组件与引擎解析

| 文件路径 | 技术栈 | 核心职责与实现细节 |
| :--- | :--- | :--- |
| `PostCard.astro` | Astro 静态组件 | 渲染列表页单张文章卡片，写入 `data-category`、`data-post-slug`、`data-post-tags` 三个数据属性供筛选与转场引擎读取；封面区锁定 `aspect-ratio: 16 / 9` 与 `loading="lazy"`；无封面文章自动切换紧凑顶部元信息布局。 |
| `PostsFilter.svelte` | **Svelte 5 Runes** (`client:idle`) | 使用 `$props()` 与 `$state()` 管理当前选中分类，零虚拟 DOM 开销。切换分类时若检测到 `window.gsap` 且未处于 `perf-degraded` 低性能模式，触发平滑的 `opacity` + `y: 10 → 0`（0.26s `power2.out`）显隐动画；降级模式下瞬间切换 `display`。 |
| `PostSidebar.astro` | Astro 静态组件 | 桌面端左侧吸顶状态栏（`position: sticky; top: 5.5rem`）与移动端底部悬浮目录抽屉（Drawer Modal）。包含返回链接、分类胶囊、发布日期、阅读时长、`#tags`、按 `depth` 自动缩进的动态目录（TOC）、最近 5 篇推荐文章，以及底部 **8 种内置知识共享（CC）+ 保留所有权利 + CUSTOM 版权协议卡片**（由 `SITE_CONFIG.license` 控制）。 |
| `detail-engine.js` | 原生 ES Module | 挂载于 `astro:page-load`，一次性完成 6 项阅读增强：(1) `IntersectionObserver`（`rootMargin: '-80px 0px -60% 0px'`）同步高亮桌面与移动端目录项；(2) 为 `.markdown-body img` 自动绑定 `cursor: zoom-in` 与全局 Lightbox 灯箱队列；(3) 移动端目录抽屉开关；(4) 自动为 GFM 任务复选框补齐 `aria-label` 无障碍标签；(5) 自动用 `.md-table-wrap` + `.md-table-scroll` 包裹宽表格并动态计算左右边缘渐隐提示（`can-scroll-left` / `can-scroll-right`）；(6) 自动为每个代码块注入顶栏语言标识与「复制 / 已复制」按钮。 |
| `morph-engine.js` | 原生 ES Module + Astro `navigate` | **0ms 卡片拉伸无缝展开转场引擎**。点击列表卡片瞬间（0ms），直接用卡片上的元数据合成目标尺寸容器（缓动曲线 `cubic-bezier(0.32, 0.72, 0, 1)`，展开 420ms / 返回 360ms），并绘制与正文对齐的灰线骨架屏；页面就绪后骨架柔和淡出（120ms），正文墨韵浮现。自动尊重 `perf-degraded` 与系统 `prefers-reduced-motion: reduce`。 |

### 3. SolidJS 全站实时搜索与 `/search-index.json`

导航栏右上角与快捷键唤起的搜索弹窗并非粗糙的 `innerHTML` 拼接，而是由构建期索引与 **SolidJS 细粒度响应式群岛**共同驱动：

1. **构建期索引生成（`src/pages/search-index.json.ts` + `src/islands/navbar/search/index-builder.js`）**：
   - `prerender = true`，构建期通过 Vite `import.meta.glob` 扫描 `/src/content/**/*.{md,mdx}` 与 `/src/pages/**/*.{md,mdx}`，自动排除友链与相册，剥离 Frontmatter、HTML 标签、代码块与 Markdown 符号，输出包含 `title`、`url`、`type`（文章 / 音乐 / 时刻 / 语阁）、`tags`、`content`、`description` 的纯 JSON 索引（`Cache-Control: public, max-age=3600, stale-while-revalidate=86400`）。
2. **SolidJS 零 VDOM 渲染与相关性打分（`src/islands/navbar/search/SearchResults.solid.tsx`）**：
   - 使用 `createSignal` 管理 `query`、`items`、`selectedIndex`，通过 `createMemo` 实时计算得分并取 Top 12：
     - 标题完全匹配：`+120` 分
     - 标题前缀匹配：`+90` 分
     - 标题包含关键词：`+60` 分
     - 分类/板块名匹配：`+25` 分
     - 正文内容匹配：`+20` 分
   - 自动截取关键词前后文片段（前 24 字符 + 后 48 字符），通过自定义事件 `quasar:solid-search-query`、`quasar:solid-search-nav` 与 `quasar:search-select` 与键盘上下箭头、回车跳转无缝联动，彻底杜绝 XSS 注入风险。

### 4. 全站聚合 RSS 订阅源（`src/pages/rss.xml.ts`）

访问 `/rss.xml` 会返回符合 RSS 2.0 与 Atom `rel="self"` 规范的静态 XML 文件（`prerender = true`）。与普通博客仅输出文章不同，Quasar 的 RSS 引擎会并行抓取并按时间倒序聚合三大内容集合：
- **文章（`posts`）** → `/posts/<slug>`
- **语阁（`notes`）** → `/notes/<slug>`（标题自动追加 `· 语阁`）
- **时刻（`moments`）** → `/moments/<slug>`（标题自动追加 `· 时刻`，摘要截取前 240 字符）

同时 `BaseLayout.astro` 已在 `<head>` 注入 `<link rel="alternate" type="application/rss+xml" title={SITE_CONFIG.title} href="/rss.xml" />`，主流 RSS 阅读器（Follow、Reeder、Inoreader、NetNewsWire）输入你的主域名即可自动发现订阅源。

---

## 2. Markdown 写作规范、Frontmatter 字段与排版能力

### 1. 文件命名与 Content Collections

所有长文均存放在 `src/content/posts/` 目录下，支持 `.md`（推荐使用小写英文短横线命名，如 `2026-astro-islands-guide.md`，文件名将直接作为 URL 的 `<slug>`，即 `/posts/2026-astro-islands-guide`）。

Astro 7 开箱即自动发现 `src/content/posts/` 集合；如果你希望在团队协作或大规模写作时启用**构建期严格 Zod 强类型校验**（缺必填字段直接报错），可在项目 `src/content.config.ts` 中添加以下可选 Schema 定义：

```ts
// src/content.config.ts（可选：启用构建期 Zod 强类型校验）
import { defineCollection, z } from 'astro:content';
import { glob } from 'astro/loaders';

const posts = defineCollection({
  loader: glob({ pattern: '**/*.md', base: './src/content/posts' }),
  schema: z.object({
    title: z.string(),
    subtitle: z.string().optional(),
    description: z.string().optional(),
    pubDate: z.coerce.date(),
    category: z.string().default('Uncategorized'),
    tags: z.array(z.string()).default([]),
    cover: z.string().optional(),
    readTime: z.string().default('5 min read'),
    draft: z.boolean().default(false),
  }),
});

export const collections = { posts };
```

### 2. 文章 Frontmatter 完整字段参考

```yaml
---
title: "用 Astro 7 与 Cloudflare Workers 打造毫秒级独立博客"
subtitle: "从孤岛架构拆解到 R2 边缘缓存实战"
description: "摘要文案，将同时用于文章列表卡片预览、SEO Meta Description、Open Graph 分享卡片与 RSS 摘要。"
pubDate: 2026-12-17
category: "工程架构"
tags: ["Astro", "Cloudflare", "WebPerf"]
cover: "/images/posts/astro-workers-cover.webp"
readTime: "12 min read"
draft: false
---
```

| 字段名 | 类型 | 是否推荐 | 作用与回退逻辑 |
| :--- | :--- | :--- | :--- |
| `title` | `string` | **必填** | 文章主标题，同时用于 `<title>`、`<h1>`、JSON-LD `headline` 与搜索权重最高字段。 |
| `pubDate` | `YYYY-MM-DD` | **必填** | 发布日期，决定列表页与 RSS 的倒序排列；缺失时默认取当前日期（详情页回退 `2026-01-01`）。 |
| `category` | `string` | 推荐 | 归属分类，直接生成列表页顶部的 Svelte 5 筛选胶囊；留空则取 `tags[0]`，再无则显示 `Uncategorized`。 |
| `subtitle` | `string` | 推荐 | 副标题，显示在正文大标题下方，也会作为 `description` 缺失时的回退摘要。 |
| `description` | `string` | 推荐 | 精炼摘要（建议 60–140 字），`BaseLayout.astro` 会自动清洗 HTML 并截断至 160 字符以符合 SEO 规范。 |
| `tags` | `string[]` | 推荐 | 渲染在详情页左侧栏元信息卡片底部（`#Tag`），同时写入搜索索引。 |
| `cover` | `string` | 推荐 | 封面图路径（推荐放 `public/images/...`，写 `/images/...` 以便 R2 自动同步重写）。 |
| `readTime` | `string` | 可选 | 阅读预计耗时，如 `"10 min read"` 或 `"约 8 分钟"`，默认 `"5 min read"`。 |
| `draft` | `boolean` | 可选 | 标记草稿状态。 |

### 3. 封面图规格、Shiki 代码块与 Lightbox 灯箱集成

- **封面图最佳规格**：卡片封面容器锁定 `aspect-ratio: 16 / 9`（`object-fit: cover`）。推荐使用 **1600×900 或 1280×720 的 WebP 格式**，单张体积控制在 80–200 KB；无封面文章完全合法，卡片会自动隐藏封面框并呈现优雅的纯文字排版。
- **Shiki 代码块**：Astro 7 内置 Shiki 语法高亮，在构建期生成零客户端 JS 的精准着色代码；`detail-engine.js` 会在页面加载时自动为每个 `<pre>` 包裹 `.md-code-block` 顶栏，展示语言标签并提供一键复制。
  > **写法提醒**：不要使用未注册的生僻语言标识（例如歌词文本请统一使用 `text` 而非 `lrc`），以免触发 Shiki 警告。
- **正文插图与全局 Lightbox 灯箱**：在 Markdown 中直接写标准图片语法 `![图片说明文字](/images/posts/demo.webp)` 即可。`detail-engine.js` 会自动收集正文内所有 `.markdown-body img` 组成幻灯片画廊，自动补充 `loading="lazy"` 与放大镜光标，点击任意插图直接弹出全屏高帧率灯箱，支持缩放、键盘左右切换与 `alt` 标题展示。
- **宽表格自适应**：标准 GFM 表格无需手写外层 `<div>`，`detail-engine.js` 会自动包裹滚动容器并在移动端/窄屏下于左右边缘渲染渐隐提示阴影。

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [R2 同步与排障](06-r2-cdn-sync-and-faq) | [返回 Wiki 首页](Home) | [LaTeX / KaTeX 公式](08-latex-katex-showcase) |
