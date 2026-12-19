> 🏠 [Wiki 首页](Home) / **入门与环境** / `02 / 31`

# 环境准备：Node.js 与 pnpm 工作区

> 配置 Node.js 版本约束、.node-version 与 pnpm-workspace.yaml 的快速准备指南。

📂 **领域**：入门与环境 &nbsp;·&nbsp; 🏷️ **标签**：`#Node` `#pnpm` `#环境准备` &nbsp;·&nbsp; ⏱️ **阅读**：约 3 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/02-environment-setup)

---

## 1. 环境准备：Node 26、`.node-version` 与 `pnpm-workspace.yaml`

在执行任何安装命令之前，请先确认你的本地与 CI 运行时满足以下硬性要求。

### 1. 为什么锁定 Node 26？

查看项目根目录的 `.node-version` 与 `package.json`：

```text
# .node-version
26
```

```json
// package.json
"engines": {
  "node": ">=26"
}
```

锁定 Node 26 并非盲目追新，而是出于三个直接的工程收益：

1. **内置 `node:sqlite` 零编译运行**：在 `local-heavy` 本地重量级模式下，`src/lib/runtime/sqlite-d1.ts` 会优先调用 Node.js 原生内置的 `node:sqlite`（`DatabaseSync`）开启 WAL 模式，完全不需要在 VPS 上安装 `python3`、`make`、`g++` 去现场编译 `better-sqlite3` 的 C++ 插件。
2. **Cloudflare Workers Builds 自动对齐**：Cloudflare 构建容器会自动识别根目录的 `.node-version` 文件并切换到 Node 26，无需你在后台反复手动维护 `NODE_VERSION` 环境变量。
3. **Astro 7 与 ESM 原生性能**：Astro 7.4+ 与 Vite 底层在 Node 26 上具备更快的模块解析与内置 `fetch` / Web Crypto 兼容度，确保 `scripts/sync-r2.mjs` 与 `scripts/setup.mjs` 能够以零外部依赖运行。

#### 本地切换 Node 26 的推荐命令

```bash
# 方式 A：使用 fnm（推荐，自动读取 .node-version）
fnm install 26
fnm use 26

# 方式 B：使用 nvm
nvm install 26
nvm use 26

# 方式 C：通过 Corepack 激活 pnpm
corepack enable
corepack prepare pnpm@latest --activate

# 验证版本
node -v   # 应输出 v26.x.x
pnpm -v   # 应输出 10.x.x 或 9.x.x
```

### 2. 解密 `pnpm-workspace.yaml` 的 `onlyBuiltDependencies`

pnpm v10 出于供应链安全考虑，默认阻止依赖包的 `postinstall` 原生构建脚本。如果缺少白名单，`rescript` 编译器二进制、`esbuild`、`lmdb` 或 `workerd` 将无法完成初始化，导致 `rescript build` 或 `wrangler` 直接报错。

Quasar 已在根目录内置 `pnpm-workspace.yaml` 精准放行了 7 个必需的构建型依赖：

```yaml
onlyBuiltDependencies:
  - esbuild
  - exifreader
  - lmdb
  - msgpackr-extract
  - rescript
  - sharp
  - workerd
```

- `esbuild` / `workerd`：Vite 打包器与 Cloudflare Workers 本地运行时。
- `rescript`：编译 `src/rescript/*.res` 的 OCaml/ReScript 编译器二进制。
- `lmdb` / `msgpackr-extract`：`local-heavy` 本地重量级模式的可选高速 KV 存储引擎。
- `sharp` / `exifreader`：图片处理与相册 EXIF 元数据解析。

> **注意**：在 `package.json` 中，`lmdb` 被声明在 `optionalDependencies` 而非 `dependencies`。这样即使在不支持原生 C++ 编译的受限环境（如某些轻量容器或 ARM 边缘节点）执行 `pnpm install`，安装也不会中断，`local-heavy` 也会在运行时自动降级到 JSON 落盘缓存。

### 3. 克隆仓库并完成首次安装

```bash
git clone https://github.com/SingyanLabs/Quasar-Astro-Theme.git my-blog
cd my-blog
pnpm install
```

### 3. 如果遇到 `ERR_PNPM_IGNORED_BUILDS`：手动执行 `pnpm approve-builds`

在 **pnpm v10 / v11** 中，如果本地缺失 `pnpm-workspace.yaml`、升级了依赖版本或覆盖合并代码后遇到 `Error: ERR_PNPM_IGNORED_BUILDS`（提示 `Ignored build scripts: lmdb, msgpackr-extract, rescript` 等），直接运行以下命令交互放行即可：

```bash
pnpm approve-builds
```

终端会出现多选列表，操作步骤如下：

1. 使用方向键移动，按 **`Space`（空格）** 勾选以下 6 个核心原生/编译型依赖（也可以按 `a` 全选）：
   - `esbuild`（Astro / Vite 编译打包）
   - `exifreader`（相册与灯箱 EXIF 解析）
   - `lmdb`（`local-heavy` 本地持久化 KV 引擎）
   - `msgpackr-extract`（`lmdb` 二进制序列化加速模块）
   - `rescript`（`/admin` 强类型安全核心编译器）
   - `workerd`（Cloudflare Workers 本地调试运行时）
2. 按 **`Enter`（回车）** 确认选项。
3. 当提示 `Do you approve?` 时输入 **`yes`** 并回车。

pnpm 会自动补跑这 6 个包的 `install / postinstall` 脚本，并将白名单写回 `pnpm-workspace.yaml`（`onlyBuiltDependencies`），后续执行 `pnpm dev` / `pnpm build` 即可畅通无阻。

`pnpm install` 结束后会自动触发 `postinstall` 钩子（`node scripts/setup.mjs --postinstall-hint`）。该钩子具备 **CI 安全检测**——在非交互式终端或 CI 环境中不会阻塞构建；在本地终端中则会打印简洁的向导入口提示。

如果急着先看页面效果，直接运行：

```bash
pnpm dev
```

脚本会先执行 `rescript build` 编译安全内核，随后启动 `astro dev`（默认监听 `http://localhost:4321`）。在开发模式下，`astro.config.mjs` 会自动启用 `@astrojs/node` 适配器，运行时默认回落至 `node-memory`（零依赖内存加速型），无需任何 Cloudflare 账号或数据库即可体验全站 100% 功能。

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [技术栈与孤岛架构](01-architecture-overview) | [返回 Wiki 首页](Home) | [5 种运行部署模式](02b-five-deployment-modes) |
