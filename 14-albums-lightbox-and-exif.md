> 🏠 [Wiki 首页](Home) / **核心板块图鉴** / `15 / 31`

# 云端相册：零闪烁灯箱、EXIF 与 SSG 行为

> 三段式零闪烁全局灯箱流水线、前端 EXIF 拍摄参数解析、Cron 预热与纯静态表现。

📂 **领域**：核心板块图鉴 &nbsp;·&nbsp; 🏷️ **标签**：`#灯箱` `#EXIF` `#相册` &nbsp;·&nbsp; ⏱️ **阅读**：约 6 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/14-albums-lightbox-and-exif)

---

## 1. 零闪烁全局灯箱三段式流水线（Lightbox）

全站所有图片点击（`/albums` 瀑布流、`/posts` 文章插图、`/moments` 九宫格动态）共用 `src/islands/lightbox/` 这一套零闪烁灯箱。点击图片后，它拒绝「先黑屏转圈 2 秒再突然闪出大图」的廉价体验，而是执行精密的三段式电影级加载：

### 阶段 1：原位缩略图秒开 + FLIP 几何飞入

- 早在页面空闲时，`Lightbox.astro` 的极简事件委托桩就捕获了用户点击的元素（`window.__quasarLastLbTarget`）。
- 点开瞬间，灯箱优先取用浏览器内存里**已经渲染好的当前缩略图**（`previewSrc`）赋给底层 `#lb-base-img`，跳过网络等待直接零延迟展示。
- 接着通过 `resolveOriginElement()` 与 `calculateFitDimension()` 计算出「点击卡片在屏幕上的中心坐标与高度」到「灯箱居中适配尺寸」的精确几何差值（`deltaX`、`deltaY`、`scale`），用 GSAP `power3.out`（0.38s）把图片从原位置平滑飞入屏幕正中；关闭时（`closeLightbox`）同样反向计算坐标，精准缩回原卡片位置。

### 阶段 2：离屏 `img.decode()` 预解码 + 双层零闪烁交叉淡入

当原图地址 `highResUrl` 不同于缩略图 `previewUrl` 时，引擎自动调用 `upgradeToHighResSeamless(lbBaseImg, lbTempImg, highResUrl, currentToken)`：

1. **后台离屏解码**：创建内存 `pre = new Image()` 并执行 `await pre.decode()`，等待浏览器将高清原图完整下载并解码成 GPU 纹理；期间如果正在执行飞入或左右切图动画（`isSwitching === true`），会礼貌等待动画彻底结束再替换，避免掉帧。
2. **像素级尺寸锁死**：将高清图赋给顶层 `#lb-temp-img`（`zIndex: 2`），并将其 `style.width` 与 `style.height` **严格锁定为与底图 `#lb-base-img` 完全一致的像素值**，彻底消除高清图与缩略图因四舍五入宽高比相差 1px 导致的画面跳动。
3. **顶层淡入 + 双帧静默换底**：用 GSAP 将顶层高清图在 `0.18s` 内从 `opacity: 0` 交叉淡入至 `1`；完全覆盖底图后，静默把 `#lb-base-img.src` 替换为高清 URL 并 `decode()`，再等待**连续两帧 `requestAnimationFrame`** 确认浏览器已真实合成到底层后，才撤除并清空 `#lb-temp-img`。全过程肉眼完全看不到任何黑帧、白屏或闪烁。

### 阶段 3：底栏「画圈 → 打钩」微动效胶囊（`#lb-hd-status`）

高清升级期间，灯箱右下角同步通过 `setHdStatus()` 驱动精致的 SVG 胶囊徽章：
- **加载中（`.is-loading`）**：显示旋转加载环（`.hd-ring-spin`）与文案「高清加载中」；
- **就绪瞬间（`.is-done`）**：强制触发重排（`void pill.offsetWidth`）重置 SVG 路径动画，流畅播放「闭合描边圆环（`.hd-ring-done`）→ 画出对钩（`.hd-check`）」，文案切换为「高清已就绪」。

### 便捷交互与手势支持

- **键盘导航**：`Escape` 关闭灯箱，`ArrowLeft` / `ArrowRight` 切换上一张 / 下一张（切换时同样采用双图水平滑动时间线 + `loadToken` 防竞态中断）；
- **触屏手势**：单指水平滑动超过 `40px`（且水平位移大于垂直位移 `1.4` 倍）切换上下张；单指向下拉动超过 `100px`（且垂直位移大于水平位移 `1.5` 倍）直接顺手关闭灯箱。

---

## 2. 前端 EXIF 元数据解析（`exifreader`）

高清图就绪后，灯箱会自动调用 `parseAndShowExif(highResUrl, item, lbBaseImg, currentToken)`，按需动态 `import('exifreader')`（首屏零体积负担）直接解析图片二进制头部：

1. **提取字段**：
   - 机身与厂商：`Make` + `Model`（自动去重，如 `Model` 已含 `Make` 则不重复拼接），渲染到 `#exif-camera`（`📷 ...`）；
   - 拍摄参数：`FocalLength`（焦距 `mm`）、`FNumber`（光圈 `f/...`）、`ExposureTime`（快门 `...s`）、`ISOSpeedRatings` / `ISO`（感光度），拼装后渲染到 `#exif-param`（`⚙️ ...`）；
   - 相册页底栏专属格式化（`formatAlbumFooterTitle`）：在 `/albums` 页面自动将底栏标题富化为 `宽 4032 px × 高 3024 px  ·  Software/厂商`（优先读取 Google Photos 元数据里的原始宽高，缺失时回退至 EXIF `PixelXDimension` / `PixelYDimension` 或 `naturalWidth`）。
2. **`/cdn-cgi/image/` 与缓存回退机制**：如果某张图片经过了 Cloudflare Image Resizing（`/cdn-cgi/image/...`）被剥离了 EXIF，解析器检测到 `hasUsefulExif(tags)` 为假时，会自动剥离 `/cdn-cgi/image/.../` 前缀或使用 `item.exifSrc` 回退读取 R2 原图中的 EXIF 信息。

---

## 3. Cron 定时预热与全量增量索引

配合 Cloudflare Workers 的 Cron Triggers，你的相册和 3D 地球遥测数据可以实现「零冷启动」。

### 3.1 开启 15 分钟定时预热

在 `wrangler.toml` 中保留（或添加）定时触发器：

```toml
[triggers]
crons = ["*/15 * * * *"]
```

每 15 分钟，Cloudflare 会自动调用 `src/worker.ts` 导出的 `scheduled()` 处理器：

```ts
// src/worker.ts 核心逻辑摘要
async scheduled(_controller: any, env: Record<string, any>, ctx: any) {
  bindActiveCloudflareContext(env, ctx);
  const task = Promise.allSettled([
    refreshEarthTelemetryKv(env),
    refreshAlbumsKv(env),
  ]);
  ctx.waitUntil(task);
}
```

`refreshAlbumsKv()` 会静默拉取 Google Photos 共享相册最新首页，并与 KV 中已有的全相册索引执行 `mergeFreshInitialAlbumPage()` 无损合并，既保证新照片自动上线，又绝不丢失之前翻页积累的老照片。

### 3.2 千张级大相册的全量增量同步（`refreshAlbumsIncrementalStep`）

Google Photos 共享页首屏单次约返回 200 ~ 300 张照片。如果你的相册有上千张作品，后台系统接口支持调用 `refreshAlbumsIncrementalStep()`，利用 `batchexecute`（RPC ID `snAcKc`）按 Base64Url 编码的游标逐页拉取并按 ID 去重追加进同一个 `CompactAlbumKvPayload`（单次安全上限 30 页），把整本千张相册一次性冷沉淀进 Cloudflare KV。

---

## 4. 纯静态 SSG 模式行为与部署矩阵

Quasar 支持 5 种运行模式，相册模块由 `src/lib/runtime/features.ts` 统一判定是否启用：

| 运行模式（`QUASAR_RUNTIME_MODE`） | `enableAlbums` 默认值 | `/albums` 页面表现 |
| :--- | :---: | :--- |
| `cloudflare`（默认生产模式） | `true` | 完整启用：Edge Cache + Cloudflare KV + Cron 定时预热 |
| `local-heavy`（自托管 VPS） | `true` | 完整启用：本地 LMDB/SQLite 持久化缓存替代 KV |
| `node-memory`（Node.js 服务器） | `true` | 完整启用：进程内内存 KV 兜底 + 磁盘 `.quasar-cache/kv-store.json` |
| `no-cache`（无状态直连） | `true` | 启用，每次请求直接抓取 Google Photos 上游，不写缓存 |
| `ssg` / `static`（纯静态托管） | **`false`** | 自动关闭 `/api/albums` 依赖：`filterNavItems()` 会自动从顶栏隐藏「相册」入口；即使手动输入 `/albums` 也会展示友好的 SSG 模式提示卡片，绝不报错 500 |

如果你想在 Cloudflare/Node.js 模式下主动关闭相册板块，只需设置环境变量 `QUASAR_ENABLE_ALBUMS=false` 即可；反之若要在其他环境下显式开启，则设置 `QUASAR_ENABLE_ALBUMS=true`。

---

## 5. 进阶 DIY 与常见问题排查（Troubleshooting）

### 5.1 常用 DIY 定制项

- **调整桌面/平板/手机瀑布流列数**：修改 `src/islands/albums/engine.js` 的 `getColumnCount()`（默认 `>=1024px` 5 列、`>=640px` 4 列、`<640px` 3 列）。
- **调整分批展开数量**：修改 `src/islands/albums/engine.js` 顶部的 `INITIAL_BATCH = 100` 与 `NEXT_BATCH = 50`（如果相册多为竖构图高清图，可调低至 `60` / `30` 进一步压缩首屏流量）。
- **自定义灯箱调用**：你在自定义页面或独立组件中，随时可以手动唤起全局灯箱：

```js
window.openLightbox(
  [
    {
      previewSrc: '/images/thumb.webp',
      src: '/images/full.webp',
      title: '星轨延时摄影',
      date: '2026-12-15',
      location: 'Hong Kong',
    },
  ],
  0
);
```

### 5.2 故障排查清单

| 现象 | 常见原因 | 解决方案 |
| :--- | :--- | :--- |
| 打开 `/albums` 顶栏提示「尚未配置相册 ID」 | `src/config.ts` 中 `ALBUMS_CONFIG.googleSharedId` 仍为空字符串 `''` | 按 **第 3 节** 填入 Google Photos 公开短链末尾的 ID 并重启/重新部署 |
| 填入 ID 后一直提示「画廊同步暂缓！」或 `/api/albums` 返回 500 | 1. 填入了完整 URL 而非末尾短 ID；2. 该相册未开启「通过链接共享」；3. 本地开发网络无法直连 `photos.app.goo.gl` | 检查 `googleSharedId` 是否只保留了短链末尾字符（无 `https://`）；用无痕浏览器确认短链可公开访问；本地开发需确保 Node.js 进程可访问 Google 服务 |
| 手机刚往 Google Photos 传了新照片，但博客相册没立刻显示 | Cloudflare Edge Cache（300s）与 KV 缓存（`ALBUM_INIT_TTL_MS = 12h`）尚在有效期内 | 前往 `/admin` 后台触发一次相册 KV 刷新，或等待 SWR 窗口过期后自动增量更新 |
| 缩略图能显示，但点开灯箱后 EXIF 参数条不显示 | Google Photos 在压缩缩略图与部分 `=w1600-no` 图时会剥离相机 EXIF 标签（Google 平台侧隐私策略）；或者该照片本身不含 EXIF | 相册页底栏依然会稳定展示原始像素宽高（`宽 W px × 高 H px`）；若希望 100% 展示完整光圈/快门/ISO，建议将精选摄影作品托管到 R2 并通过「时刻（Moments）」或文章发布，灯箱会直接读取 R2 原图完整 EXIF |
| 访问 `/albums` 返回 `429 Too Many Requests` | 触发了单 IP 每分钟 1200 次的滑动窗口保护（如被自动化脚本或压测工具高频请求） | 等待响应头 `Retry-After` 指定的秒数后自动恢复；如有超大并发内网共享出口 IP 场景，可在 `src/pages/api/albums.ts` 调高 `ALBUMS_RL_MAX_REQUESTS` |
| 部署到 GitHub Pages / 纯静态托管后导航栏找不到「相册」 | 纯静态模式（`QUASAR_RUNTIME_MODE=ssg`）下 `filterNavItems()` 自动隐藏了依赖 SSR 的相册入口 | 云端相册依赖服务端代理 `/api/albums`，请改用 Cloudflare Workers（免费额度即可完美运行）或 Node.js 部署 |

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [云端相册：接入与缓存](13-albums-google-photos) | [返回 Wiki 首页](Home) | [时刻：架构与交互](15-moments-timeline-and-schema) |
