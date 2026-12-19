> 🏠 [Wiki 首页](Home) / **底层架构与生态** / `29 / 31`

# 同构孤岛调度器与 AI 原生 MCP / WebMCP

> 详解 src/core/island-scheduler.js 生命周期调度，以及服务端 MCP 与客户端 WebMCP 协议。

📂 **领域**：底层架构与生态 &nbsp;·&nbsp; 🏷️ **标签**：`#孤岛调度` `#MCP` `#WebMCP` &nbsp;·&nbsp; ⏱️ **阅读**：约 5 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/28-island-scheduler-and-mcp)

---

在导航栏看得见的文章、语阁、时刻、音乐、相册、友链与 `/admin` 后台之外，Quasar v2.0.0 的代码库底层还埋藏着一整套面向前端极客、AI Agent 生态与极端网络环境的工程巧思。

这一章将带你掀开引擎盖，逐一拆解这些「看不见却决定全站质感」的核心基础设施，并提供可直接复制运行的 DIY 扩展模板——让你不仅会用 Quasar，还能顺手把它改造成完全属于自己的数字实验室。

---

## 1. 同构孤岛调度器（`src/core/island-scheduler.js`）与自定义孤岛开发

许多基于 Astro ViewTransitions（`ClientRouter`）的博客在接入 3D 地球、粒子背景、音频播放器和 GSAP 动效后，很快就会遭遇三大顽疾：**切页后事件监听重复绑定、GPU/Canvas 内存泄漏、以及路由切换瞬间样式闪烁（FOUC）**。

Quasar 通过全局单例调度器 `src/core/island-scheduler.js`（挂载于 `window.__QUASAR_ISLAND_SCHEDULER__`）将全站所有交互孤岛纳入统一生命周期治理。

### 1.1 五大底层核心机制

1. **路由切页 CSS 预加载（彻底消除 FOUC）**：
   调度器拦截 `astro:before-preparation` 事件并包装 `ev.loader`。在目标页 DOM 替换之前，提前扫描 `ev.newDocument` 中的 `<style>` 与 `<link rel="stylesheet">`，通过 `<link rel="preload" as="style">` 并行拉取新样式表并强制触发一次 `getComputedStyle`，确保新页面入场第一帧即拥有完整样式。
2. **统一挂载与自动副作用回收（`astro:page-load` / `astro:before-swap`）**：
   - 每次进入页面触发 `astro:page-load` 时，调度器遍历注册表，按孤岛配置的策略执行 `mount()`，同时为每个孤岛分配独立的 `AbortController` 信号（`signal`）。
   - 离开页面触发 `astro:before-swap` 时，对所有未声明 `persist: true` 的孤岛自动调用 `controller.abort()`、倒序执行 `mount()` 返回的所有清理函数（含异步 `Promise` 返回的清理函数），以及 `config.unmount()`，彻底杜绝僵尸定时器与重复绑定。
3. **五种精细水合策略（`strategy`）**：
   | 策略名 | 触发时机 | 典型适用场景 |
   | :--- | :--- | :--- |
   | `immediate`（默认） | `astro:page-load` 立即挂载 | 首屏核心导航、主题切换 |
   | `idle` | 通过 `requestIdleCallback`（兼容回退 `setTimeout`）在主线程空闲帧挂载 | 非关键装饰、统计、后台预热 |
   | `visible` | 通过 `IntersectionObserver`（默认 `rootMargin: '200px 0px'`）进入视口附近再挂载 | 页底评论区、长页下方的重型图表或 Canvas |
   | `media` | 匹配指定 `mediaQuery`（如 `'(min-width: 1024px)'`）时挂载 | 仅桌面端启用的重型交互 |
   | `interaction` | 首次触发指定事件（默认 `['pointerdown', 'keydown', 'focusin']`）时再加载 | 弹窗搜索框、折叠面板 |
4. **离屏动画自动暂停（`offscreenObserver`）**：
   调度器借助 `IntersectionObserver`（`rootMargin: '180px 0px'`）与 `MutationObserver`，自动监测页面中所有 `canvas`、`video`、`.animate-entrance` 以及带 `data-pause-offscreen` 属性的元素：
   - 滚出视口时自动添加 `.is-offscreen` 类（注入 `animation-play-state: paused !important`）并派发冒泡事件 `quasar:pause`；
   - 滚回视口时移除该类并派发 `quasar:resume`，让自定义 WebGL / Canvas 孤岛零成本实现离屏休眠省电。
5. **GSAP 单例按需加载（`loadGsap(withDraggable)`）**：
   避免在多个孤岛中重复打包或竞态初始化 GSAP，首次调用时动态 `import('gsap')`（并配置 `force3D: 'auto'` 与 `lagSmoothing(1000, 16)`），需要拖拽时再动态加载 `gsap/Draggable`。

### 1.2 DIY 实战：编写一个标准的 Quasar 自定义孤岛

将下面的完整模板保存为 `src/islands/reading-pulse/ReadingPulse.astro`，在任意页面引入即可自动融入 Quasar 的调度体系，零内存泄漏且完全兼容 Strict Nonce CSP：

```astro
---
// src/islands/reading-pulse/ReadingPulse.astro
interface Props {
  label?: string;
}
const { label = '实时阅读脉搏' } = Astro.props;
---

<div class="quasar-pulse-widget" data-pulse-root data-pause-offscreen>
  <span class="pulse-dot" aria-hidden="true"></span>
  <span class="pulse-label">{label}</span>
  <strong class="pulse-value" data-pulse-percent>0%</strong>
</div>

<script>
  import { registerIsland } from '../../core/island-scheduler.js';

  registerIsland('reading-pulse', {
    selector: '[data-pulse-root]',
    strategy: 'visible',      // 进入视口附近才水合，不抢占首屏主线程
    idleTimeout: 1000,
    persist: false,           // 切页时自动卸载回收
    async mount({ root, signal, loadGsap }) {
      const percentEl = root.querySelector('[data-pulse-percent]');
      if (!percentEl) return;

      let paused = false;
      const updateProgress = () => {
        if (paused) return;
        const maxScroll = Math.max(1, document.documentElement.scrollHeight - window.innerHeight);
        const pct = Math.min(100, Math.max(0, Math.round((window.scrollY / maxScroll) * 100)));
        percentEl.textContent = `${pct}%`;
      };

      // 1. 所有事件监听均绑定 { signal }，切页时由调度器自动解绑
      window.addEventListener('scroll', updateProgress, { passive: true, signal });
      root.addEventListener('quasar:pause', () => { paused = true; }, { signal });
      root.addEventListener('quasar:resume', () => { paused = false; updateProgress(); }, { signal });

      updateProgress();

      // 2. 按需单例加载 GSAP 执行入场动效
      const { gsap } = await loadGsap(false);
      let tween = null;
      if (gsap && !signal.aborted) {
        tween = gsap.fromTo(root, { opacity: 0, y: 12 }, { opacity: 1, y: 0, duration: 0.45 });
      }

      // 3. 返回清理函数，astro:before-swap 时自动触发
      return () => {
        if (tween) tween.kill();
      };
    },
  });
</script>
```

---

## 2. AI 原生协议：MCP Server（`POST /mcp`）与客户端 WebMCP 实战

Quasar v2.0.0 不仅面向人类读者，还原生实现了 Anthropic / 开源社区推动的 **Model Context Protocol（MCP）**，让 Claude Desktop、Cursor、Cherry Studio 以及新一代支持 `navigator.modelContext` 的 AI 浏览器能够用标准结构化协议直接检索和阅读你的博客。

### 2.1 服务端架构与自动发现机制

- **服务端点**：`src/pages/mcp.ts`（`export const prerender = false`），严格遵循 **Streamable HTTP · JSON-RPC 2.0** 协议（`protocolVersion: "2025-06-18"`）。
- **安全与护栏**：
  - **严格只读且自动过滤草稿**：所有文章检索强制 `.filter((p) => !p.data.draft)`，绝不泄露未发布草稿或后台数据；`get_post` 正文截断上限 24,000 字符防止上下文溢出。
  - **免鉴权跨源开放**：返回 `Access-Control-Allow-Origin: *` 与 `Cross-Origin-Resource-Policy: cross-origin`，方便任何外部 AI 客户端直连。
  - **内置防刷限流与包体限制**：单 IP 每分钟上限 **60 次请求**（超限返回 HTTP `429` + JSON-RPC 错误码 `-32000`），请求体上限 **16 KB**（超限返回 `413`）。
- **三重自动发现入口**：
  1. `GET /mcp`：动态根据 `SITE_CONFIG` 生成实时 MCP Server Card JSON。
  2. `GET /.well-known/mcp.json`（位于 `public/.well-known/mcp.json`）与 `/.well-known/mcp/server-card.json`：静态 RFC 8615 发现元数据。
  3. 首页 `/` 的 HTTP 响应头自动注入 `Link: </.well-known/mcp/server-card.json>; rel="describedby"; type="application/json"`。

### 2.2 暴露的 4 个标准工具与 1 个只读资源

| 工具 / 资源名 | 参数签名 | 返回内容说明 |
| :--- | :--- | :--- |
| `list_posts` | `{ limit?: 1..50 (默认 15), tag?: string }` | 按发布日期倒序返回已发布文章的 `slug`、`title`、`subtitle`、`description`、`pubDate`、`category`、`tags`、`url` |
| `get_post` | `{ slug: string }`（必填） | 按 `slug` 返回单篇文章完整元数据及 Markdown 正文（最多 24,000 字符） |
| `search_blog` | `{ query: string, limit?: 1..30 (默认 10) }` | 跨 `posts`（文章）、`notes`（语阁）、`moments`（时刻）三大集合进行不区分大小写的关键词全文检索 |
| `get_site_info` | `{}` | 返回站点标题、简介及 `/posts`、`/notes`、`/moments`、`/about`、`/privacy`、`/rss.xml`、`/mcp` 全部公开路由 |
| `mcp://server-card.json` | 通过 `resources/list` 与 `resources/read` 访问 | 返回当前站点的标准 MCP Server Card 元数据 |

### 2.3 真实 `curl` 联调测试命令

启动本地开发服务器（`pnpm dev`）或针对已上线域名，直接运行以下 3 条 `curl` 命令即可完成全协议握手与工具验证：

```bash
# 1. JSON-RPC 2.0 协议握手（initialize）
curl -s -X POST https://blog.example.com/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-06-18",
      "capabilities": {},
      "clientInfo": { "name": "curl-test", "version": "1.0.0" }
    }
  }' | jq .

# 2. 拉取全部可用工具列表（tools/list）
curl -s -X POST https://blog.example.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' | jq .

# 3. 调用 search_blog 工具跨集合检索关键词（tools/call）
curl -s -X POST https://blog.example.com/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "search_blog",
      "arguments": { "query": "CSP", "limit": 5 }
    }
  }' | jq .
```

### 2.4 接入 AI 客户端（Cursor / Claude / MCP Inspector）

任何支持 **Streamable HTTP** 的 MCP 客户端只需填入你的博客端点 URL 即可零认证直连。以 Cursor（`.cursor/mcp.json`）或同类客户端配置为例：

```json
{
  "mcpServers": {
    "my-quasar-blog": {
      "type": "streamable-http",
      "url": "https://blog.example.com/mcp"
    }
  }
}
```

配置完成后，直接在对话中问 AI：「请用 `my-quasar-blog` 查一下我博客里关于 Strict Nonce CSP 的文章并总结三层放行机制」，AI 就会自动依次调用 `search_blog` → `get_post` 精准作答。

### 2.5 客户端 WebMCP 桥接（`src/islands/webmcp/WebMcpBridge.astro`）

除了面向外部客户端的服务端 `/mcp`，Quasar 还在页面前端内置了渐进增强型的 **WebMCP 桥接脚本**：
- 启动时检测 `navigator.modelContext`（或 `document.modelContext`）是否存在 `registerTool` 方法；**普通浏览器检测不存在直接 `return`，零内存与 CPU 开销**。
- 当访客使用支持 WebMCP 标准的 AI 浏览器访问你的博客时，自动注册两个浏览器内工具：
  1. `search_blog`：直接代理请求同源 `POST /mcp`，让浏览器侧边栏 AI 随时跨页检索全站内容。
  2. `get_page_context`：读取当前页面的 `document.title`、`window.location.href` 以及 `#main-content` 的前 1,200 字符纯文本摘要，让 AI 瞬间理解读者正在浏览的段落。

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [CSP 速查与排障](27-csp-directives-and-cli) | [返回 Wiki 首页](Home) | [右键菜单与 PWA](29-context-menu-and-pwa) |
