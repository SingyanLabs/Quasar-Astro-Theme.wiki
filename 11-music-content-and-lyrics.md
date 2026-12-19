> 🏠 [Wiki 首页](Home) / **核心板块图鉴** / `12 / 31`

# 音乐室：曲库写法、LRC 歌词与示范曲

> src/content/music/*.md 实战模板、同步 LRC 歌词格式规范、内置 CC0 示范曲与在线歌词编辑。

📂 **领域**：核心板块图鉴 &nbsp;·&nbsp; 🏷️ **标签**：`#音乐室` `#LRC` `#歌词` &nbsp;·&nbsp; ⏱️ **阅读**：约 4 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/11-music-content-and-lyrics)

---

## 1. `src/content/music/*.md` 完整写法与实战模板

每一首曲目都是 `src/content/music/` 目录下的一个独立 Markdown 文件（无需正文内容，全靠 Frontmatter 描述）。默认歌单顺序由文件名按字典序决定，强烈建议使用 `01-`、`02-`、`03-` 两位数前缀。

### 1.1 Frontmatter 字段规范表

| 字段名 | 类型 | 是否必填 | 作用与回退行为 |
| :--- | :--- | :---: | :--- |
| `title` | `string` | 推荐必填 | 曲目名称。留空时引擎会先尝试按音频文件名 `歌名-歌手.mp3` 拆分，再回退调用 `jsmediatags` 读取内嵌 ID3 标题 |
| `artist` | `string` | 推荐必填 | 歌手 / 创作者名称。留空时同上自动回退解析，最终兜底 `'未知歌手'` |
| `album` | `string` | 可选 | 所属专辑名称。留空时兜底 `'未知專輯'` |
| `audioUrl` | `string` | **必填** | 音频文件地址。支持站内相对路径（`/music/xxx.mp3`）或任意 HTTPS / R2 外链，支持浏览器原生可解码的 MP3、M4A、OGG、FLAC、WAV |
| `lyricUrl` | `string` | 可选 | 同步歌词 `.lrc` 文件路径或 HTTPS 链接。留空则歌词面板居中展示「純音樂」 |
| `coverUrl` | `string` | 可选 | 正方形专辑封面路径或外链（支持 WebP / JPG / PNG / SVG）。留空时尝试读取音频内嵌 ID3 封面，若仍无则自动展示内置红心黑胶 SVG（`DEFAULT_VINYL_COVER`） |

### 1.2 四种常见场景的复制即用模板

#### 模板 A：站内静态音频 + 同步歌词 + 矢量封面（标准写法）

创建 `src/content/music/04-midnight-rain.md`：

```yaml
---
title: "Midnight Rain"
artist: "Quasar Acoustic"
album: "Late Night Coding"
audioUrl: "/music/midnight-rain.mp3"
lyricUrl: "/music/midnight-rain.lrc"
coverUrl: "/music/midnight-rain.webp"
---
```

#### 模板 B：Cloudflare R2 托管无损 FLAC 音轨（触发金色 Hi-Res 徽章）

创建 `src/content/music/05-aurora-lossless.md`：

```yaml
---
title: "Aurora Borealis (24-bit Master)"
artist: "Nordic Synth Lab"
album: "Polaris Sessions"
audioUrl: "https://cdn.example.com/music/aurora-borealis.flac"
lyricUrl: "https://cdn.example.com/music/aurora-borealis.lrc"
coverUrl: "https://cdn.example.com/music/aurora-borealis.webp"
---
```

#### 模板 C：纯音乐 / 白噪音（无歌词模式）

创建 `src/content/music/06-deep-focus-rain.md`：

```yaml
---
title: "雨夜书房 · 专注白噪音"
artist: "Ambient Field"
album: "Focus Loops"
audioUrl: "https://cdn.example.com/music/deep-focus-rain.mp3"
lyricUrl: ""
coverUrl: "/music/event-horizon.svg"
---
```

#### 模板 D：极简全自动模式（仅填音频外链，交由 `jsmediatags` 自动提取 ID3 与内嵌封面）

```yaml
---
title: ""
artist: ""
album: ""
audioUrl: "https://cdn.example.com/music/Starlight-Voyager.mp3"
lyricUrl: ""
coverUrl: ""
---
```

> **提示**：如果你依赖 `jsmediatags` 自动读取外链 MP3 的 ID3 封面，目标音频服务器必须返回正确的 CORS 响应头（`Access-Control-Allow-Origin: *`），否则浏览器会拦截跨域二进制读取。推荐显式填写 `title`、`artist`、`coverUrl`，可省去一次额外 CDN 脚本加载与跨域头部探测。

---

## 2. `.lrc` 同步歌词格式规范与制作技巧

Quasar 的歌词解析器（`parseLrc`）采用标准正则 `/\[(\d{2}):(\d{2})\.(\d{2,3})\]/`，兼容 2 位百分秒（`.xx`）和 3 位毫秒（`.xxx`）两种时间精度，并会自动按时间升序排列。

### 2.1 标准 `.lrc` 文件示范

将文件保存为 **UTF-8（无 BOM）** 编码，例如 `public/music/event-horizon.lrc`：

```text
[ti:Event Horizon]
[ar:Quasar Soundscapes (CC0)]
[al:Orbital Drift]
[00:00.00]Event Horizon — Quasar Soundscapes (CC0 Public Domain)
[00:04.00]Beyond the quiet rim of night, starlight begins to bend
[00:10.00]A cobalt pulse across the void where time and distance blend
[00:16.50]Drifting through the silent arc, unhurried, weightless, clear
[00:23.00]Every distant constellation feels softly, gently near
[00:29.50]Event Horizon · Royalty-Free CC0 Demo Track for Quasar 2.0 RC
```

### 2.2 编写与排错要点

1. **避免同一行写多个时间戳**：当前解析器每行使用 `timeReg.exec(line)` 提取首个时间戳（如 `[00:12.40]`）。如果从网上下载的压缩版 LRC 出现 `[00:12.40][01:28.10]副歌歌词`，请先将其拆成两行独立时间戳，否则第二遍副歌时不会高亮。
2. **元数据标签自动忽略**：`[ti:...]`、`[ar:...]`、`[al:...]`、`[by:...]` 等元信息行不匹配数字时间戳，会被解析器安全跳过，不会误渲染到歌词流中。
3. **空行过滤**：只有时间戳没有文字的空行（如 `[00:45.00]`）会被 `if (text)` 过滤掉；如果你希望在间奏处留白停顿，可以放一个全角或音乐符号（如 `[00:45.00] ♪`）。
4. **善用前奏倒计时**：只要第一句歌词的时间戳大于 `00:05.00`（例如 `[00:14.20]`），引擎就会在前奏最后 5 秒自动触发 `#lyrics-countdown` 的五点渐亮倒计时动画。

---

## 3. 开箱即用的 3 首 CC0 内置示范曲库

克隆 Quasar 仓库后，你无需寻找任何素材即可直接体验完整的音乐室功能。仓库在 `src/content/music/` 与 `public/music/` 下内置了 3 首 **CC0（无版权公有领域）** 宇宙氛围原创音轨，配套极简矢量 SVG 封面与同步歌词：

| 歌单文件 | 曲名 | 音频文件（`public/music/`） | 歌词与封面 |
| :--- | :--- | :--- | :--- |
| `01-event-horizon.md` | Event Horizon | `event-horizon.mp3`（~564 KB） | `event-horizon.lrc` / `event-horizon.svg` |
| `02-blue-marble-echoes.md` | Blue Marble Echoes | `blue-marble-echoes.mp3`（~564 KB） | `blue-marble-echoes.lrc` / `blue-marble-echoes.svg` |
| `03-starlight-nocturne.md` | Starlight Nocturne | `starlight-nocturne.mp3`（~564 KB） | `starlight-nocturne.lrc` / `starlight-nocturne.svg` |

当你准备上线个人歌单时，直接删除上述 3 组文件并放入自己的曲目即可。

---

## 4. `/api/admin/lyrics` 后台歌词在线编辑助手

在浏览器登录 `/admin/content` 编辑 `music` 集合条目时，无需切回本地编辑器修改 `.lrc` 文件——后台内置的歌词编辑器直接对接 `src/pages/api/admin/lyrics.ts`（需通过 `requireAdminSession` 管理员鉴权）。

### 4.1 四种后端存储的自动路由机制

| `lyricUrl` 形态 | `GET /api/admin/lyrics?url=...` | `PUT /api/admin/lyrics` | 写入权限与细节 |
| :--- | :--- | :--- | :--- |
| 站内路径（`/music/*.lrc`）+ 本地模式 | 读取本地 `public/<rel>` | 自动创建父目录并 UTF-8 写入 `public/<rel>` | 可读写；路径经 `sanitizeRelativeLyricPath` 校验，仅放行 `.lrc` / `.txt` 并防 `..` 目录穿越 |
| 站内路径（`/music/*.lrc`）+ GitHub 模式 | 调用 GitHub Contents API 读取 `public/<rel>` 并返回 `sha` | Base64 编码后提交 Commit `chore(music): update lyrics <rel>` | 可读写；自动处理新建或带 `sha` 覆盖更新 |
| 已绑定 Cloudflare R2 域名路径 | 匹配 `r2PublicBase` 前缀后直接 `r2.get(key)` | 直接 `r2.put(key, content)`，附带 `text/plain; charset=utf-8` 与 `max-age=300` | 可读写；秒级生效，无需触发重新构建 |
| 其他第三方 `http(s)://` 外链 | 经 `isSafeExternalHttpUrl`（防 SSRF 内网探测）校验后代理拉取 | 返回 `400` 提示只读 | 仅支持在线预览，如需编辑请迁移至 `/music/*.lrc` 或自有 R2 |

> **安全提醒**：`lyrics.ts` 严格限制了文件扩展名（仅允许 `.lrc` 与 `.txt`）并锁定 `public/` 根目录边界；所有外部链接拉取前都会经过 `isSafeExternalHttpUrl` 拦截私有网段与回环地址。

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [音乐室：架构与联动](10-music-room-architecture) | [返回 Wiki 首页](Home) | [音乐室：R2 与排障](12-music-r2-and-diy) |
