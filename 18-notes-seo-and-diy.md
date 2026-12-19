> 🏠 [Wiki 首页](Home) / **核心板块图鉴** / `19 / 31`

# 星空语阁：独立 SEO 路由与深度 DIY

> /notes/[slug] 独立路由与全站搜索打通、NOTES_CONFIG 自定义选项及排障清单。

📂 **领域**：核心板块图鉴 &nbsp;·&nbsp; 🏷️ **标签**：`#语阁` `#DIY` `#SEO` &nbsp;·&nbsp; ⏱️ **阅读**：约 4 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/18-notes-seo-and-diy)

---

## 1. `/notes/[slug]` SEO 独立路由与全站搜索打通

许多单页弹窗式语录页最大的痛点是「无法直接分享某一条句子」且「搜索引擎抓不到正文」。Quasar 通过**双路由同构渲染**完美化解了这个矛盾：

### 1.1 静态预渲染与结构化数据（`src/pages/notes/[slug].astro`）

- 在 `astro build` 构建期，`getStaticPaths()` 会遍历 `src/content/notes/` 下的全部文件，为每一条语录生成独立的静态 HTML（`export const prerender = true`）。
- 页面自动清洗 Markdown 源码（`extractCleanText` 剥离代码块、HTML 标签、图片与链接语法），按以下优先级拼接 160 字符以内的 SEO 描述：
  - 若填写了 `quote`：`“${quote}” —— ${author}。${cleanBody}`
  - 否则按 `description` → `subtitle` → `cleanBody` → `NOTES_CONFIG.subtitle` 依次兜底。
- 自动向 `<BaseLayout type="article">` 注入标准 Schema.org `Article` JSON-LD，包含 `headline`、`description`、`url`、`inLanguage: 'zh-CN'`、`articleSection`（对应 `category`）、`author` 与 `publisher`。
- `<notes-widget>` 携带 `data-active-slug={slug}`。访客通过外部链接直接打开 `/notes/01-simplicity` 时，`checkJumpTarget()` 会识别 `datasetSlug`，以 `immediate = true` 无闪烁直接展开该条语录的专注卷页；关闭后平滑退回完整的语阁目录。

### 1.2 与全站搜索（`/search-index.json`）的联动链路

打开 `src/islands/navbar/search/index-builder.js` 可以看到，构建期索引生成器会自动扫描 `/src/content/**/*.{md,mdx}`：

1. 将 `src/content/notes/*.md` 自动归类为 `type: "语阁"`。
2. 生成标准跳转链接 `url: "/notes/<cleanSlug>"` 与 `rawId`。
3. 索引 `title`、`content`（清洗后的正文 + `subtitle` / `description`）与 `tags`。
4. 当访客在顶栏搜索框命中某条语录时：
   - 若当前已在 `/notes` 页面，搜索组件可直接派发 `quasar:moment-jump` 事件（`detail: { key }`），`<notes-widget>` 监听到后立即调用 `handleJump(key, false)` 丝滑展开对应卷页；
   - 若从其他页面跳转而来，则通过 `sessionStorage.setItem('quasar_jump_key', ...)` 或直达 `/notes/[slug]` 触发 `checkJumpTarget()` 自动定位展开。

---

## 2. `NOTES_CONFIG` 配置与深度 DIY 指南

### 2.1 修改语阁卷首文案（`src/config.ts`）

打开 `src/config.ts`，找到 `NOTES_CONFIG`：

```ts
// 语阁（Notes）页头部文案
export const NOTES_CONFIG = {
  title: 'Quasar Notes',
  subtitle: '在星海般散落的句读之间，安放每一次灵光与共鸣。',
};
```

你可以直接替换为自己的中文书房名号，例如：

```ts
export const NOTES_CONFIG = {
  title: '星海语阁',
  subtitle: '收藏那些在深夜亮起微光的诗句、对白、歌词与只言片语。',
};
```

### 2.2 DIY 1：自定义分类顺序或固定展示顺序（关闭随机洗牌）

- **想关闭每次进页的随机洗牌，改为严格按文件名排序？**
  打开 `src/islands/notes/widget.js`，注释掉第 192–194 行的洗牌调用即可：

```js
// const activeSlug = this.getAttribute('data-active-slug');
// if (!activeSlug && this.items.length > 1) {
//   this.shuffleListItems();
// }
```

- **想自定义顶部分类标签的固定排列顺序？**
  默认情况下，`src/pages/notes.astro` 通过 `Set` 按文件读取顺序收集 `categories`。你可以将其改为自定义优先排序：

```ts
const preferredOrder = ['书摘', '诗句', '歌词', '电影', '设计', '工程', '随笔'];
const sortedCats = Array.from(catSet).sort((a, b) => {
  const ia = preferredOrder.indexOf(a);
  const ib = preferredOrder.indexOf(b);
  if (ia === -1 && ib === -1) return a.localeCompare(b, 'zh-CN');
  if (ia === -1) return 1;
  if (ib === -1) return -1;
  return ia - ib;
});
categories = ['全部', ...sortedCats];
```

### 2.3 DIY 2：定制星空幕布色温与书房阅读宽度

在 `src/islands/notes/style.css` 中，你可以轻松调整视觉氛围：

1. **调整书房阅读宽度**：修改 `.notes-container` 的 `max-width`（默认 `820px`）。偏爱更紧凑的古典纸书单栏感可设为 `720px`；内容较长可放宽至 `900px`。
2. **调整星空光晕色温**：修改 `.notes-starry-backdrop` 的顶部径向渐变色（默认采用 Quasar 皇家蓝 `rgba(1, 94, 251, 0.16)`）：

```css
/* 替换为暖金琥珀星云氛围 */
.notes-starry-backdrop {
  background:
    radial-gradient(ellipse 85% 50% at 50% -5%, rgba(217, 155, 67, 0.14) 0%, rgba(28, 20, 12, 0.12) 45%, transparent 78%),
    radial-gradient(ellipse 55% 38% at 85% 18%, rgba(245, 198, 120, 0.08) 0%, transparent 70%);
}
```

3. **替换自托管宋体字体**：若面向国内网络环境希望免去 Google Fonts 请求，可将 `src/pages/notes.astro` 与 `src/pages/notes/[slug].astro` 中的 `serifFontHref` 替换为国内镜像或自己托管在 R2 上的分片字体 CSS 地址（记得在 `/admin` CSP 白名单中放行对应字体源，或直接使用同源 `/fonts/...`）。

### 2.4 DIY 3：在 Svelte 分类栏中显示每个分类的条目数量

如果你希望分类按钮显示成 `全部 (12)`、`书摘 (5)`，只需在 `src/pages/notes.astro` 统计各分类计数并传入 `CategoryFilter`，再微调 `src/islands/notes/NotesFilter.svelte` 的按钮模板即可。因为 `widget.js` 筛选时依赖的是 `btn.dataset.filter` 而非按钮文本，所以加上数量角标后完全不破坏现有筛选逻辑。

---

## 3. 常见问题与排障清单（Troubleshooting）

| 现象 | 根因排查 | 解决方案 |
| :--- | :--- | :--- |
| **新增的 `.md` 文件在 `/notes` 没显示** | 文件未放在 `src/content/notes/` 下，或 Frontmatter YAML 语法报错（如中文冒号、未转义的双引号） | 运行 `npm run dev` 查看终端 `[Notes DEV] 文件 ... 解析异常` 日志；若金句内包含双引号 `"`，外层改用单引号 `'` 或用 `\"` 转义 |
| **卡片上出现了奇怪的 `《N/A》` 或重复标题** | 填写了 `title: "暂无"` 等自定义占位词，而组件仅对空字符串和 `"N/A"` 隐藏书名号 | 无出处作品时请直接省略 `title` 字段，或严格写作 `title: "N/A"` |
| **点击卡片直接整页刷新跳转，没有播放卷页动画** | 按住了 `Ctrl`/`Cmd`/`Shift` 点击（组件刻意保留了新标签页打开的原生快捷键行为），或 `<script src="../islands/notes/widget.js">` 未加载成功 | 确认是普通左键单击；打开浏览器控制台检查是否有 CSP 拦截或脚本报错 |
| **卷页展开没有 3D 神奇效果，而是瞬间弹出** | 当前触发了性能降级模式（`html.perf-degraded`）或操作系统开启了「减弱动态效果（`prefers-reduced-motion: reduce`）」 | 检查顶栏性能模式开关是否被设为静默/低动效模式，或检查系统辅助功能设置 |
| **字体一直是黑体，没有变成宋体** | 网络无法直连 `fonts.googleapis.com`，8 秒超时熔断后回退到了系统字体栈 | 将 `serifFontHref` 更换为国内可访问的字体 CDN，或把精简子集后的 `.woff2` 放入 `public/fonts/` 同源加载 |
| **直接访问 `/notes/中文文件名` 偶尔 404** | 不同托管平台对 URL 编码后的非 ASCII 静态文件路径处理不一致 | 统一使用纯英文小写与短横线命名 `src/content/notes/` 下的文件（如 `04-zen-design.md`） |

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [语阁：架构与算法](17-notes-salon-and-schema) | [返回 Wiki 首页](Home) | [友链与出站拦截](19-friends-and-external-guard) |
