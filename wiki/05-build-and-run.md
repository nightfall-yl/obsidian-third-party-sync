# 05 · 构建与运行

## 1. 命令速查

| 命令 | 作用 |
|---|---|
| `npm install` | 安装依赖（会应用 package.json `overrides` 的安全版本覆盖） |
| `npm run dev` | 开发构建：esbuild watch 模式，输出到根目录 `main.js`，**inline sourcemap** 便于断点调试（不自动复制到 `dist/`） |
| `npm run build` | 生产构建：esbuild 压缩 → 根目录 `main.js`，并复制 `main.js` / `manifest.json` / `styles.css` 到 `dist/` |
| `npm run lint` | ESLint 检查 `src/`（**0 errors / 0 warnings**） |
| `npm run format` | Prettier 格式化整个仓库 |
| `bash scripts/version.sh <版本号>` | **升级版本**（见第 5 节） |

> ⚠️ `npm run version` 无效——package.json 里的 `"version"` 是静态字段而非 script。升级版本请使用 `scripts/version.sh`。

## 2. esbuild 配置详解（esbuild.config.mjs）

```js
const prod = process.argv.includes("production");

const buildOptions = {
  entryPoints: ["src/main.ts"],
  bundle: true,
  outfile: "main.js",
  format: "cjs",
  platform: "browser",
  target: "es2018",
  sourcemap: prod ? false : "inline",
  minify: prod,
  treeShaking: true,
  external: ["obsidian", "electron", "@codemirror/...", "@lezer/..."],
  inject: ["./esbuild.buffer-shim.js"],
  define: {
    "process.env.DEFAULT_ONEDRIVE_CLIENT_ID": JSON.stringify(...),
    "process.env.DEFAULT_ONEDRIVE_AUTHORITY": JSON.stringify(...),
    "process.env.NODE_ENV": JSON.stringify(prod ? "production" : "development"),
    global: "globalThis",
  },
  plugins: [nodeCoreFallbackPlugin, immediateSafePlugin],
};

if (prod) {
  await esbuild.build(buildOptions);
  copyDistFiles();
} else {
  const context = await esbuild.context(buildOptions);
  await context.watch();
}
```

### 自定义插件

| 插件 | 位置 | 作用 |
|---|---|---|
| `nodeCoreFallbackPlugin` | L41-67 | Node 内建模块映射：`buffer`/`assert`/`url`/`util`/`process` → 对应 browserify 包（实际通过 `nodeCoreAliases` + `empty-module` 命名空间）；`fs`/`http`/`https`/`os`/`url`/`vm` → **空模块**（`empty-module`），因为插件在 Obsidian 浏览器环境运行；支持 `node:` 前缀 |
| `immediateSafePlugin` | L73-95 | 改写 `localforage` 内嵌的 `immediate` 模块，强制走 `setTimeout` 路径，避免动态创建 `<script>` 违反 Obsidian CSP |
| `copyDistFiles` | L97-109 | 生产构建结束把 `main.js` / `manifest.json` / `styles.css` 复制到 `dist/` |

### 关键注入（`define` / `inject`）

| 注入 | 作用 |
|---|---|
| `global: "globalThis"` | 补 `global` 引用 |
| `"process.env.NODE_ENV"` | 环境常量（`production` / `development`） |
| `"process.env.DEFAULT_ONEDRIVE_CLIENT_ID"` / `"process.env.DEFAULT_ONEDRIVE_AUTHORITY"` | OneDrive 应用凭据（构建期写死，源码中不含） |
| inject `esbuild.buffer-shim.js` | 全局 `Buffer` 垫片（配合 `buffer` polyfill） |

## 3. 安装与调试

1. `npm run dev`（或 `npm run build`）产出 `main.js`（生产构建同时产出 `dist/`：`main.js` + `manifest.json` + `styles.css`）。
2. 复制三个文件到 `<Vault>/.obsidian/plugins/third-party-sync/`（或建符号链接指向 `dist/`，改代码后无需重复复制）。
3. 重启 Obsidian → 设置 → 第三方插件 → 启用 **Third-party Sync**。
4. 首次启用会弹**同步算法知情同意**弹窗（`SyncAlgoV2Modal`），同意后才启用全部同步功能；不同意则插件自动卸载。
5. OneDrive 用户：在设置页点击「授权 OneDrive」，按弹窗显示的 `user_code` 打开 `verification_uri` 完成授权（桌面端自动唤起浏览器；移动端可复制链接/代码）；token 存入 Obsidian SecretStorage，不再写入 `data.json`。

### 调试手段

| 手段 | 说明 |
|---|---|
| 源码映射 | `npm run dev` 产物内联 sourcemap，可在 DevTools 直接定位 `src/*.ts` |
| 干跑 | 命令 **Third-party Sync: Run sync (dry-run)**：完整走一遍"列远端 → 校验密码 → 生成计划"，**不执行任何上传/下载/删除**，适合改动后验证决策结果 |
| 开启重置 | 设置 → 重置 → 开启「开启重置」（原"调试模式"）：恢复 8 步详细通知（「1/8 OneDrive 正在准备」…），控制台出现 `debug` 级日志（经 loglevel），并显示 8 步详细同步进度 |
| 状态栏实时进度 | 同步期间状态栏显示当前步骤与「正在交换数据 45/120 · 37%」，结束后显示"上次同步于 …" |
| 重置类按钮 | 设置 → 重置（按破坏性从轻到重）：删除同步映射记录 → 重置远端同步元数据 → 重设本地缓存和数据库（含 `lastSynced` 归零）→ 清空远端并重新推送（两阶段弹窗确认） |

插件首次加载时会自动在自身配置目录（`.obsidian/plugins/third-party-sync/`）写入 `.gitignore`（内容为 `data.json`），避免把用户凭据提交进 vault 的 git 仓库（`main.ts:1366`）。

## 4. 目录速览

```
.
├── esbuild.config.mjs        # esbuild 打包配置（见上）
├── manifest.json              # Obsidian 插件清单（id: third-party-sync，minAppVersion 1.11.4）
├── versions.json              # 插件版本 ↔ minAppVersion 映射
├── package.json               # 依赖与 scripts（overrides 见 04）
├── scripts/
│   └── version.sh             # 版本升级脚本（同步 3 个 JSON + 3 份 README 徽章）
├── dist/                      # 构建产物（.gitignore）
├── docs/                      # 用户向设计文档（同步算法/加密/CORS/浏览器环境等）
├── wiki/                      # 本 Code Wiki
└── src/                       # TypeScript 源码（26 个文件，~11,218 行）
    ├── main.ts                # 插件入口 ThirdPartySyncPlugin
    ├── settings.ts            # 设置页（1,996 行，含设备码授权弹窗与轮询）
    ├── sync.ts                # V3 同步算法（1,682 行）
    ├── syncScheduler.ts       # 统一自动同步调度器（335 行）
    ├── baseTypes.ts           # 核心类型 + DecisionType/SyncDirectionType
    ├── wipeRemoteNotice.ts    # 「清空远端并重新推送」两阶段弹窗
    ├── syncAlgoV2Notice.ts    # 算法知情同意弹窗
    ├── syncSizesConflictNotice.ts # 大小冲突弹窗
    ├── remote.ts              # 云存储统一门面 RemoteClient
    ├── remoteForS3.ts         # S3 后端（含 ObsHttpHandler/分片/限流重试）
    ├── remoteForWebdav.ts     # WebDAV 后端（depth 自适应）
    ├── remoteForOnedrive.ts   # OneDrive 后端（Graph API + delta 增量）
    ├── onedriveAuth.ts        # Device Code Flow 客户端（RFC 8628）
    ├── tokenStorage.ts        # SecretStorage token 持久化与迁移
    ├── localdb.ts             # localforage/IndexedDB（7 张表，含 prevSync 基线）
    ├── metadataOnRemote.ts    # 远端 metadata 文件格式
    ├── encrypt.ts             # AES-256-GCM 加密（fork 核心）
    ├── configPersist.ts       # data.json 包装格式互转
    ├── importExport.ts        # 设置 URI 导入导出
    ├── i18n.ts + langs/       # 国际化（3 个语言包：en / zh_cn / zh_tw）
    ├── misc.ts / moreOnLog.ts / obsFolderLister.ts / presetRules.ts
    ├── stubs/empty.js         # 空模块占位
    └── types/pako.d.ts        # 类型声明
```

## 5. 版本升级与发布流程

1. **升级版本**：`bash scripts/version.sh 26.3.1`（示例）——脚本会同步修改 `manifest.json`、`package.json`、`package-lock.json` 的版本号，并从 `manifest.json` 读取 `minAppVersion` 同步 `README.md` / `README_zh-CN.md` / `README_zh-TW.md` 中的 Obsidian 徽章；**`versions.json` 与 `CHANGELOG.md` 需手动维护**。
2. **本地验证**：`npm run lint` && `npm run build` 通过，确认 `main.js` 与 `dist/main.js` 一致。
3. **提交**：commit 后推送到 `main`。
4. **打 tag 触发 Release**：`git tag 26.3.1 && git push origin 26.3.1`。
5. GitHub Actions（`.github/workflows/release.yml`）自动创建 Release：以仓库当前文件（`main.js`、`manifest.json`、`styles.css`）作为附件上传，并执行 `attest-build-provenance` 生成构建来源证明（工作流本身不执行构建）。
6. **Obsidian 社区插件上架**：release 中的 `manifest.json` / `main.js` / `versions.json` 文件 URL 即为上架所需素材。

> 注意：wiki 与 `docs/` 均为静态文档，不参与自动构建/发布；版本升级后需手动同步更新（本 wiki 对应 `26.3.1`）。
