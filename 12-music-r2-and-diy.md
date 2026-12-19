> 🏠 [Wiki 首页](Home) / **核心板块图鉴** / `13 / 31`

# 音乐室：R2 音频托管、DIY 与排障

> 使用 Cloudflare R2 托管音频并自动放行 CSP，附音乐室进阶 DIY 与常见问题排查。

📂 **领域**：核心板块图鉴 &nbsp;·&nbsp; 🏷️ **标签**：`#音乐室` `#R2` `#DIY` &nbsp;·&nbsp; ⏱️ **阅读**：约 5 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/12-music-r2-and-diy)

---

## 1. Cloudflare R2 音频托管与 CSP 自动放行

单首无损 FLAC 动辄 30 ~ 60 MB，即便是 320kbps MP3 也有 8 ~ 12 MB，直接提交到 Git 仓库不仅会拖慢构建速度，还容易触发 Cloudflare Workers 静态资源体积限制。最佳实践是**全量音频托管至 Cloudflare R2**。

### 1.1 自动化同步方案（推荐）

1. 在 `.env` 与 Cloudflare 构建变量中配置 `PUBLIC_CDN_URL=https://cdn.example.com`（指向你绑定了自定义域名的 R2 存储桶，详见 **02 篇**）。
2. 把音频、歌词与封面照常放在本地 `public/music/`，Markdown 中照常写站内相对路径 `/music/xxx.mp3`。
3. 部署前运行 R2 同步脚本（`scripts/sync-r2.mjs`），脚本会自动将 `public/music/` 增量上传到 R2，并在构建阶段把资源路径无缝指向你的 R2 CDN 域名。
4. 如果你使用 **Admin 后台媒体库** 直接上传音频到 R2，复制返回的 `https://cdn.example.com/music/...` 填入 `audioUrl` 即可。

### 1.2 CORS 跨域配置（启用 Web Audio 鼓点脉动与 Canvas 取色的前提）

由于音乐室为 `<audio>` 和封面 `new Image()` 开启了 `crossOrigin = 'anonymous'`，请务必在 Cloudflare R2 存储桶的 **Settings → CORS Policy** 中添加以下规则，否则 Web Audio 频谱分析会被浏览器的同源策略静音或报错：

```json
[
  {
    "AllowedOrigins": [
      "https://example.com",
      "http://localhost:4321"
    ],
    "AllowedMethods": ["GET", "HEAD"],
    "AllowedHeaders": ["Range", "Origin", "Accept"],
    "ExposeHeaders": ["Content-Length", "Content-Range", "Accept-Ranges"],
    "MaxAgeSeconds": 86400
  }
]
```

> **为什么必须暴露 `Content-Length`？** 音乐室的 `detectRealAudioSpecs()` 依靠 `HEAD` 响应里的 `Content-Length` 计算真实码率（kbps）；如果不配置 `ExposeHeaders`，跨域请求下前端将读不到文件大小，只能回退显示「高清 / 无损」而无法展示精确码率。

### 1.3 Strict Nonce CSP 自动放行原理

你**无需**为了外链音频或封面手动去改写 CSP 响应头。`src/lib/csp-policy.ts` 内置了双层自动放行机制：

1. **R2 源自动全链路放行**：`extractSafeR2Origin()` 读取 `PUBLIC_CDN_URL` / `R2_PUBLIC_BASE_URL` 后，自动将该域名加入 `img-src`、`media-src`、`connect-src`；
2. **全站 Markdown 自动扫描（`collectSiteMarkdownAutoOrigins`）**：服务端中间件会扫描 `src/content/music/*.md`（带 5 分钟内存缓存），自动将每首歌的：
   - `coverUrl` 域名加入 `img-src`；
   - `audioUrl` 域名加入 `media-src`；
   - `lyricUrl` 域名加入 `connect-src`（供 `fetch(url)` 拉取 `.lrc`）；
   - 同时内置放行 `https://cdnjs.cloudflare.com`（用于按需加载 `jsmediatags`）。

因此即使访客先打开首页 `/` 再通过 View Transitions 软跳转到 `/music`，首屏下发的严格 CSP 策略也已经提前放行了所有音乐外链源，绝不会出现资源被拦截的尴尬。

---

## 2. 进阶 DIY 定制指南

### 2.1 隐藏音乐室频道

如果你的博客不需要音乐板块，打开 `src/config.ts`，从 `NAVBAR_CONFIG.navItems` 中删除音乐条目即可：

```ts
export const NAVBAR_CONFIG = {
  navItems: [
    { label: '文章', url: '/posts' },
    // { label: '音乐', url: '/music' }, // 注释或删除此行即可在顶栏隐藏
    { label: '相册', url: '/albums' },
    // ...
  ],
};
```

### 2.2 定制默认黑胶 SVG 与个性化封面

- 当某首歌没有设置 `coverUrl` 且音频内无 ID3 封面时，引擎会使用 `src/islands/music/engine.js` 第 21 行的常量 `DEFAULT_VINYL_COVER`（一枚内置的暗黑红心黑胶 SVG）。你可以直接替换为自己的品牌色 SVG Data URI。
- 推荐为每首歌准备 `600×600` 至 `1000×1000` 的正方形 WebP 或极简 SVG 封面（可参考 `public/music/event-horizon.svg` 的径向渐变几何风格，单文件仅 1.5 KB，秒开且在 12×12 Canvas 取色时能产出极具层次感的流体渐变）。

### 2.3 调整歌词提前量与弹簧手感

如果你觉得蓝牙耳机延迟偏大，或更喜欢干脆利落的滚动手感，可以直接在 `src/islands/music/engine.js` 中微调两个位置：
- **第 22 行**：`const LYRIC_OFFSET = 0.18;` —— 增大数值（如 `0.30`）会让歌词更早跳行，设为 `0` 则严格按时间戳触发。
- **第 1138 ~ 1141 行**：调节 `staggerDelay`（默认 `0.044` 秒/行）和弹簧刚度 `stiffness`（默认 `190`）与阻尼 `damping`（默认 `25.0`），数值越大回弹越克制。

### 2.4 低性能降级模式（`PerformanceGuard`）表现

当全站帧率守护检测到设备掉帧，或用户在顶栏手动点击性能图标切入静默模式（`html.perf-degraded` / `sessionStorage['quasar-perf'] = 'degraded'`）时，音乐室会监听 `quasar-perf-status` 事件并自动执行 4 项优雅降级：
1. 暂停 4 个流体光斑的 GSAP 漂移补间（`pauseFluidAnimation()`），改用静态主色 `--degraded-dominant` 兜底；
2. 跳过 Web Audio `AnalyserNode` 频谱分析与每帧 `scale3d` 缩放；
3. 歌词滚动关闭逐行弹簧与高斯模糊，切回轻量整块 `power3.out` 平移；
4. 移动端切换歌词/列表跳过物理 `clipPath` 吞吐动画，直接瞬切面板。

---

## 3. 常见问题排查（Troubleshooting）

| 现象 | 常见原因 | 排查与解决步骤 |
| :--- | :--- | :--- |
| 点击播放按钮有进度条在走，但完全没有声音 | R2 或第三方音频外链未配置 CORS，导致 `audio.crossOrigin = 'anonymous'` 配合 `createMediaElementSource()` 触发浏览器的跨域静音保护 | 检查浏览器 DevTools Console 是否有 `MediaElementAudioSource outputs zeroes due to CORS access restrictions`。按 **第 9.2 节** 为 R2 存储桶补齐 CORS 策略即可立即恢复 |
| 切歌后背景颜色一直是纯黑，没有提取封面色彩 | 外链封面图缺少 `Access-Control-Allow-Origin` 头，导致 12×12 Canvas 读取 `getImageData()` 时抛出 Tainted Canvas 异常 | 将封面图放到站内 `public/music/` 或配置了 CORS 的 R2 存储桶 |
| 修改了 `.lrc` 文件内容或更新了曲目标题，但浏览器里显示的还是旧版 | `QuasarMusicDB` IndexedDB 按 `audioUrl` / `lyricUrl` 持久化缓存了旧数据 | 打开浏览器 DevTools → **Application → IndexedDB → QuasarMusicDB**，删除对应 store 记录或清空整库后刷新；生产环境更新文件建议更改文件名或加版本号查询串（如 `?v=2`） |
| 音频可以播放，但音质徽章只显示 `FLAC • 无损`，没有显示具体 `kbps` | 目标音频服务器未在 CORS `ExposeHeaders` 中暴露 `Content-Length`，或禁用了 `HEAD` 方法 | 在 R2 CORS 策略中添加 `"AllowedMethods": ["GET", "HEAD"]` 与 `"ExposeHeaders": ["Content-Length"]`，并清空 `QuasarMusicDB` 中的 `specStore` 后重新播放 |
| 在 `/admin` 中编辑歌词提示「外部域名歌词仅支持预览」 | `lyricUrl` 填写的是第三方站外链接，既不是 `/music/...` 相对路径，也不是当前绑定的 R2 公网域名 | 将 `.lrc` 文件迁入 `public/music/` 或上传到绑定的 R2 存储桶，刷新后即可解锁在线保存 |
| 首次打开 `/music` 页面不会自动播放音乐 | 现代浏览器（Chrome / Safari / Firefox）严格执行 Autoplay Policy，禁止在无用户手势前自动发声 | 属于浏览器安全规范的预期行为。引擎中 `safePlayAudio()` 已捕获拒绝异常并回落为播放图标状态，用户点击任意播放键或从站内搜索点击切歌（具备用户手势上下文）即可正常发声 |

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [音乐室：曲库与歌词](11-music-content-and-lyrics) | [返回 Wiki 首页](Home) | [云端相册：接入与缓存](13-albums-google-photos) |
