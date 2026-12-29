# 01 · 整体架构

## 1. 技术栈与运行环境

| 项 | 说明 |
|---|---|
| 语言 | TypeScript 4.6（`tsconfig.json`，目标 ES2018） |
| 运行环境 | Obsidian（Electron 桌面端 / Capacitor 移动端），非 Node |
| 宿主 API | `obsidian` ^1.4.11（运行时 external，不打包进产物）；`minAppVersion: 1.11.4`（SecretStorage） |
| 打包 | esbuild（`esbuild.config.mjs`），单文件 bundle → `main.js`（CJS） |
| 加密 | 浏览器原生 `window.crypto.subtle`（无 Node crypto 依赖） |
| 本地存储 | `data.json`（设置，不含 OneDrive token）+ `localforage`/IndexedDB（同步元数据）+ Obsidian `secretStorage`（OneDrive token） |

## 2. 分层架构

```
┌─────────────────────────────────────────────────────────────┐
│ UI / 入口层    main.ts (ThirdPartySyncPlugin)                │
│               settings.ts (设置Tab+设备码授权弹窗/轮询)       │
│               syncAlgoV2Notice / syncSizesConflictNotice     │
│               wipeRemoteNotice (清空远端弹窗)                 │
│               i18n.ts + langs/ (3 语言)                      │
├─────────────────────────────────────────────────────────────┤
│ 同步业务层     sync.ts  ← V3 唯一路径（getSyncPlanV3 /        │
│               doActualSyncV3 / isPasswordOk / getRemoteStates)│
│               syncScheduler.ts (SyncAutoScheduler 统一调度)   │
├─────────────────────────────────────────────────────────────┤
│ 云存储抽象     remote.ts (RemoteClient 门面，按 serviceType  │
│               分发)                                          │
│   ├─ remoteForS3.ts       (@aws-sdk/client-s3)              │
│   ├─ remoteForWebdav.ts   (webdav 库封装)                    │
│   └─ remoteForOnedrive.ts (Graph API + delta 增量)           │
├─────────────────────────────────────────────────────────────┤
│ 数据与安全     localdb.ts (localforage/IndexedDB 7 张表)      │
│               metadataOnRemote.ts (远端元数据文件格式)         │
│               encrypt.ts (AES-256-GCM + PBKDF2)             │
│               onedriveAuth.ts (Device Code Flow RFC 8628)   │
│               tokenStorage.ts (SecretStorage + 迁移)         │
│               configPersist.ts / importExport.ts             │
├─────────────────────────────────────────────────────────────┤
│ 基础设施       misc.ts / moreOnLog.ts / baseTypes.ts         │
│               obsFolderLister.ts / presetRules.ts            │
└─────────────────────────────────────────────────────────────┘
```

要点：

- **`remote.ts` 是唯一的云存储门面**。`sync.ts` 与 `main.ts` 只面对 `RemoteClient` 的方法（upload/list/download/delete/removeFromRemoteSnapshot/checkConnectivity/getUser），不感知具体服务商；OneDrive 构造时额外注入 `TokenStorage` 与 `DeviceCodeFlowClient`。
- **V3 是唯一同步算法**（`getSyncPlanV3`/`doActualSyncV3`）：不依赖远端 metadata 文件，用本地 prevSync 基线做三方合并。上游的 V2 遗留引擎（`getSyncPlan`/`doActualSync`/`getSyncPlan2` 等）已在 v26.1.9 移除，未接入主流程的实验性 `syncer.ts`/`fs*` 抽象已在 v26.1.8 移除；`sync.ts` 中保留的 `getRemoteMetadata`/`fetchMetadataFile`/`uploadExtraMeta` 仅服务于"重置远端同步元数据"调试功能与密码校验的兼容识别。
- **OneDrive 鉴权从 PKCE 迁移到 Device Code Flow（v26.3.0）**：删除 PKCE code verifier 与 `obsidian://third-party-sync-onedrive` 协议处理器，桌面与移动端统一通过 `requestUrl()` 请求设备码并轮询 token；token 持久化走 Obsidian `SecretStorage`，`data.json` 旧字段一次性迁移并清空。

## 3. 一次同步的端到端流程（V3 主路径）

入口：`main.ts` → `syncRun(triggerSource)`（`src/main.ts:110`）：

```
(1) 起步        创建 .trash（如启用回收站同步）、互斥检查（syncStatus !== "idle" 则拒绝）
(2) 准备        new RemoteClient(...)，按 serviceType 初始化对应客户端
(3) 列远端      client.listFromRemote() → RemoteItem[]（key/lastModified/size/etag）
(4) 校验密码    isPasswordOk()：有密码时用候选密码解密首个远端 key 试错
(5) 还原远端态   getRemoteStates()：解密文件名 + 反查本地映射表 → FileOrFolderMixedState[]
(6) 收集本地     vault.getAllLoadedFiles() + listFilesInObsFolder()（配置目录/.trash）
(7) 读基线      loadPrevSyncRecordsByVault() ← IndexedDB prevsyncrecords 表
(8) 生成计划     getSyncPlanV3()：合并三方状态 → 每个文件/文件夹做出 decision
(9) 执行计划     doActualSyncV3()：拆三步(建目录/删除/上传下载) → PQueue 并发执行，
                 每完成 20 项增量写入 prevSync 检查点
(10) 收尾       全量对账并保存 prevSync 记录、更新 lastSynced、恢复图标
```

步骤 (1)-(10) 位于 `src/main.ts:110-409`；执行封装在私有方法 `doActualSyncV3`（`src/main.ts:430`，移动端 / WebDAV 强制并发 1 后转发给 `sync.ts` 的同名导出函数）。

### 通知与状态栏策略（v26.3.0）

- **通知**：自动触发全程静默；手动触发不再弹"正在交换数据"开始通知，仅保留完成结果通知（失败/冲突通知不受影响）；dry 模式保留开始与完成提示。
- **调试模式**（`debugEnabled`，设置页名为「开启重置」）：恢复 8 步详细通知（`syncrun_step0`–`syncrun_step8`，如「1/8 OneDrive 正在准备」）。
- **状态栏实时进度**：`stepMsg`/`statusBarStepFunc` 在每个步骤点把文案镜像到状态栏（非调试格式如「1/2 OneDrive 正在交换数据」，调试模式序号为 7/8）；数据交换阶段经 `callbackSyncProcess` 回调逐项刷新为「1/2 OneDrive 正在交换数据 45/120 · 37%」（中点分隔，每完成一个上传/下载更新一次，删除与建文件夹不计数），同步结束自动恢复"上次同步时间"显示。`onload` 时若状态栏 DOM 尚未就绪，`updateStatusBar` 有兜底补建逻辑（`src/main.ts:637`）。
- **服务名显示**：内部标识符经 `SERVICE_DISPLAY_NAMES`（`src/main.ts:82`）统一显示为 S3 / OneDrive / WebDAV。

### 三方合并模型

V3 的核心思想：**不依赖远端 metadata 文件，而用本地 IndexedDB 中的 `prevSync` 记录作为上一次同步的"基线"**，对每个 key 比较三方状态：

```
本地现在 (existLocal/mtimeLocal)  +  远端现在 (existRemote/mtimeRemote)
                        +  基线 (prevSync: 上次同步时的 mtime/size)
                        → 决策 (DecisionType)
```

决策树实现在 `assignOperationToFileInplaceV3`（内部为 `assignOperationToFileInplaceV3Inner`，`src/sync.ts:730`）与 `assignOperationToFolderInplaceV3`（`src/sync.ts:1015`），全部决策出口使用**自解释的 `decision` 动作名**（v26.1.6 起移除了旧版 branch 编号体系），约 40 个决策出口。典型分支：

| 本地 | 远端 | 基线 | 双向模式结果 |
|---|---|---|---|
| ✓ | ✓ | — | mtime 相等且大小相等 → `skipUploading`；不等则较新的一方覆盖 |
| ✓ | ✓ | 双方均晚于基线 | 真冲突：`keep_larger` 让较大者胜出，`keep_newer`（默认）走 mtime 流程 |
| ✓ | ✓ | 无基线且一方为空文件 | 空文件保护：空的一方让位于非空一方（26.2.8 起所有双向同步 + 冲突策略非 disabled 的双方存在场景均保护） |
| ✓ | ✗ | ✓ | 远端已删除 → 连带删除本地（`keepRemoteDelHist`）；推送模式改为重新上传 |
| ✓ | ✗ | ✗ | 新本地文件 → `uploadLocalToRemote` |
| ✗ | ✓ | ✓ | 本地已删除 → 删除远端（`uploadLocalDelHistToRemote`）；拉取模式改为重新下载 |
| ✗ | ✓ | ✗ | 新远端文件 → `downloadRemoteToLocal` |
| ✗ | ✗ | ✓ | 双方都删除 → 跳过 |

`DecisionType`（`src/baseTypes.ts:158`）共 16 个变体：5 个文件基础动作（`skipUploading`/`uploadLocalToRemote`/`downloadRemoteToLocal`/`uploadLocalDelHistToRemote`/`keepRemoteDelHist`）+ 4 个文件夹动作（`createFolder`/`skipFolder`/`uploadLocalDelHistToRemoteFolder`/`keepRemoteDelHistFolder`）+ 6 个尺寸阈值动作 + 1 个 OneDrive 空文件动作（`skipUploadingOneDriveEmpty`）；V3 决策树实际产出其中 14 种。

方向特化：五种同步方向（双向 / 增量推送 / 推送带删除 / 增量拉取 / 拉取带删除）在决策树内通过 `isPullOnlyMode`/`isPushOnlyMode`/`isPullDeleteMode`/`isPushDeleteMode` 分流——推送模式"本地为主、远端为镜像"（远端独有内容不拉回、远端丢失重新推送），拉取模式"本地只增不减"（远端删除不删本地、本地新建不上传），带删除变体让删除按方向传播。`skipSizeLargerThan` 在决策后处理中生效（超限不上传/下载，单侧超限转 `error*TooLargeConflict*` 弹窗裁决）；OneDrive 明文 0 字节文件在规划层转为 `skipUploadingOneDriveEmpty`（不写 prevSync，避免下次同步误判为远端删除）。

## 4. 并发与原子性模型

- **PQueue 任务队列**（`p-queue`）：`doActualSyncV3` 将操作按"建目录 → 删除 → 上传/下载"三步分层（`splitThreeSteps`，删除层再按深度从深到浅），同一层内以 `settings.concurrency`（默认 5）并发执行；**WebDAV 与移动端（Android/iOS）强制并发 1**（`src/main.ts:434-439`）。移动端限制源于 Obsidian `requestUrl` 通过原生层 base64 桥接二进制body，多文件并发会耗尽约 256 MB 原生堆，触发无法被 JS 捕获的 `OutOfMemoryError` 强制退出（Issue #8）。
- **移动端单文件安全上限**：`assertMobileTransferSizeSafe`（`src/sync.ts:1386`）在发起上传/下载前检查实际传输字节数（有密码取加密尺寸），超过 20 MB 即抛明确错误并提示调低「跳过大文件」或排除该文件，避免原生层 OOM。
- **失败熔断**：累计 3 个文件失败后 `queue.pause()` + `queue.clear()` 暂停剩余队列，最后以 `AggregateError` 抛出全部错误（`src/sync.ts:1288-1306`）；错误信息经 `extractRemoteErrorDetails`（`src/sync.ts:316`）提取 HTTP 状态码、S3 错误码、响应类型与 requestId，OneDrive 错误再经 `humanizeApiError` 转为友好文案。
- **修改比例保护**：执行前统计 `realModifyDeleteCount / allFilesCount`，达到 `protectModifyPercentage`（默认 50%；设 100 且全量修改时放行）直接中止并弹 Notice（`src/sync.ts:1186-1200`），防止误删/错误方向的全量覆盖。
- **同步互斥**：插件实例持有 `syncStatus`（`SyncStatusType`：idle/preparing/.../finish），非 idle 时拒绝再次进入；自动请求由 `SyncAutoScheduler` 统一挂起与重排。
- **首同步特殊处理**：`lastSynced == -1` 时强制将远端 6 个全局配置文件（`app.json`、`appearance.json`、`core-plugins-migration.json`、`core-plugins.json`、`graph.json`、`workspace.json`）改为下载方向（`src/sync.ts:1252-1258`）。
- **prevSync 写回规则**：执行过程中每完成 20 项增量调用 `upsertPrevSyncRecordsByVault` 写入检查点，使移动端中途闪退后重试能跳过已完成文件；同步完成后再按完整规则重写 `prevsyncrecords` 做全量对账（`src/sync.ts:1100-1154`、`:1312-1329`）。仅记录同步后仍存在的一侧/两侧项；单向跳过项（推送模式的远端独有项、拉取模式的本地独有项）不写入，避免下次同步被幻判为"对侧已删除"；下载项的 mtime 记录远端 mtime，避免误判真冲突。

## 5. 持久化布局

| 介质 | 内容 | 写入方 |
|---|---|---|
| `data.json`（插件目录） | 用户设置、OneDrive 非敏感字段（`username`/`deltaLink`/`remoteSnapshot` 等），**不再含 token** | `saveSettings()` |
| Obsidian `secretStorage` | OneDrive `accessToken` / `refreshToken` / `expiresAt` / `expiresIn`（桌面进系统钥匙串，移动端进平台安全存储） | `tokenStorage.ts` |
| IndexedDB（`remotelysavedb`） | 7 张表：版本号、文件操作历史、本地⇄远端 key 映射、同步计划历史（保留不再写）、vault ID 映射、日志（保留不再写）、**prevSync 基线** | `localdb.ts` API |
| 远端对象存储 | 用户的笔记（加密或明文） | 各 `remoteFor*.ts` |
| 远端 metadata 文件 | `.third-party-sync-metadata-on-remote.json`（readme + 反转 base64url 的 JSON，轻度混淆） | 仅"重置远端同步元数据"调试功能写入；V3 主路径不再上传，仅兼容读取 |

关于**加密文件名的映射**：由于每文件随机 salt，同一明文文件名每次加密结果都不同，插件在每次上传时用 `upsertSyncMetaMappingDataByVault` 维护 `syncmetadatahistory` 表中的 `localKey ⇄ remoteKey` 映射；`getRemoteStates` 通过 `getSyncMetaMappingByRemoteKeyAndVault`（`src/sync.ts:237`）把远端加密 key 还原成本地路径与真实 mtime/size。

关于 **OneDrive token 迁移**：`TokenStorage.initialize`（`src/main.ts:678` 调用）优先读 `secretStorage`；为空时从 `data.json` 的 `onedriveConfig` 一次性迁入并清空旧 token 字段。刷新由 `MyAuthProvider` 单飞锁串行化（避免并发 refresh 互相 invalidate `refresh_token`），撤回授权时同时清理 token、`deltaLink`、远端快照并重置 `lastSynced = -1`。

V3 重构后**同步计划不再写入数据库**：`syncplanshistory` / `loggeroutput` 两个 store 保留以兼容旧库 schema，历史数据留存但不再读写，"导出同步计划/导出日志历史"功能已随 v26.2.2 移除。

## 6. 触发来源与状态机

- **触发来源** `SyncTriggerSourceType`（`src/baseTypes.ts:203`）：`manual`（点 ribbon/命令）、`auto`（调度器触发）、`dry`（干跑：只生成计划不执行）、`autoOnceInit`（启动后首同步）。通知策略见上文第 3 节。
- **同步状态** `SyncStatusType`（`src/sync.ts:56`）：`idle → preparing → getting_remote_files_list → ... → syncing → finish → idle`，驱动状态栏与 ribbon 图标。
- **统一自动同步调度器** `SyncAutoScheduler`（`src/syncScheduler.ts:83`）：v26.2.7 起合并多个独立定时器，管理 4 个来源（定时周期 / 启动首次 / 保存后 / 远端变更）。
  - 自动同步周期仅 4 档：`-1`（关）/ 5min / 10min / 30min；保存后与远端变更延迟仅 4 档：`-1`（关）/ 5s / 10s / 30s；启动后首同步不再单独可配，周期开启时固定延迟 5 秒触发一次。
  - `AUTO_MIN_INTERVAL_MS = 30s` **仅用于跨来源抢占仲裁**（pending 中 ≥ 2 个不同来源时，后到的推至前次自动同步后 30 秒）；同一来源连续触发的 trailing debounce 不受约束，手动同步完全不受限。
  - 同步执行中自动挂起请求，结束后重算；`syncRun` 通过 `markRunStarted()`/`markRunFinished()` 通知调度器。
- **保存触发**（`registerVaultEvents`，`src/main.ts:1183`）：监听 vault `modify` 事件防抖延迟同步，主动排除插件自身 `data.json` 以避免 `syncRun → saveSettings → modify` 反馈环；另有每 30 秒的配置目录扫描。
- **远端变化检测**（`setupRemoteChangeCheck`，`src/main.ts:1274`）：定时拉远端列表并与 prevSync 基线比对有无新增/丢失，发现变化才向调度器提交 `remoteChange` 请求；移动端启动时额外检测一次。
- **协议处理器**：仅保留 2 个——`third-party-sync`（设置 URI 导入，`main.ts:737`）与 `third-party-sync-cb`（提示不再支持回调，`main.ts:769`）；Device Code Flow 不需要 `obsidian://` 回调。
