# 03 · 关键类与函数说明

> 行号对应 v26.3.1 源码。签名从简，重点在语义。

## 1. `ThirdPartySyncPlugin`（src/main.ts:90）

插件主类，字段即运行时状态：

| 字段 | 说明 |
|---|---|
| `settings` / `db` / `i18n` / `vaultRandomID` | 设置、IndexedDB 句柄、翻译器、vault 唯一标识 |
| `syncStatus: SyncStatusType` | 同步状态机（idle/preparing/.../finish），兼任同步互斥锁 |
| `currentTriggerSource` / `isManual` / `isAlreadyRunning` | 本次同步的触发来源与重入标记 |
| `syncRibbon` / `statusBarElement` / `currSyncMsg` / `statusBarIntervalID` | UI 元素、当前进度文案缓存与状态栏 30 秒刷新句柄 |
| `tokenStorage: TokenStorage` | OneDrive token 管理器（SecretStorage；v26.3.0 取代原 PKCE `oauth2Info`） |
| `autoScheduler: SyncAutoScheduler` | 统一自动同步调度器（v26.2.7 起取代多个独立定时器） |
| `vaultEventRefs` / `remoteCheckIntervalID` / `vaultScannerIntervalId` | vault 事件引用与远端变化检测/配置目录扫描句柄 |

### 核心方法

| 方法 | 位置 | 说明 |
|---|---|---|
| `syncRun(triggerSource)` | L110 | **同步总入口**。互斥检查 → 建 RemoteClient → listFromRemote → isPasswordOk → getRemoteStates → 收集本地 → 读 prevSync → getSyncPlanV3 → doActualSyncV3 → 保存 lastSynced。`stepMsg`/`statusBarStepFunc` 把步骤文案镜像到状态栏，`notifyFunc` 按触发来源决定通知（自动静默、手动仅完成通知、dry 提示、调试模式 8 步通知），错误经 `extractRemoteErrorDetails`/`humanizeApiError` 聚合展示 |
| `doActualSyncV3(...)` | L430 | 执行封装（私有）：WebDAV 与移动端并发降为 1；注入 `trash()` 删除回调、SizesConflictModal 回调、`callbackSyncProcess` 状态栏进度回调（「1/2 OneDrive 正在交换数据 45/120 · 37%」，调试模式序号 7/8）、修改比例保护回调 |
| `onload()` | L657 | 生命周期：loadSettings → presetRules → I18n → `tokenStorage.initialize()`（SecretStorage 加载/旧 token 迁移）→ `checkIfOauthExpires()`（遗留凭据检查）→ 读旧 vault ID 与 `.gitignore` → 迁移/初始化 DB → 注册 2 个协议处理器 → ribbon/命令/设置页 → SyncAlgoV2Modal 同意门 |
| `enableFeaturesAfterAgreement()` | L835 | 用户同意算法后才启用：创建/配置 `autoScheduler`、注册 vault 事件、启动远端变化检测、状态栏 |
| `applyAutoSchedulerSetup()` | L1168 | 按 `autoRunEveryMilliseconds` 配置调度器；周期关闭 → 全停（启动首次也不跑）；周期开启 → 固定 5s 启动首次 + 周期运行 |
| `registerVaultEvents()` / `unregisterVaultEvents()` | L1183 / L1263 | 注册 delete/rename 历史记录、modify 保存后防抖同步（排除插件自身 `data.json` 避免反馈环）与每 30s 配置目录扫描 |
| `setupRemoteChangeCheck()` / `teardownRemoteChangeCheck()` | L1274 / L1347 | 定时拉远端并与 prevSync 基线比对，有新增/丢失才向调度器提交 `remoteChange` 请求；移动端启动时检测一次 |
| `loadSettings()` / `saveSettings()` | L872 / L1012 | 读 `data.json` 经 `messyConfigToNormal` 合并默认值（含自动同步档位归一化与旧字段幂等迁移）；写出经 `normalConfigToMessy` |
| `checkIfPresetRulesFollowed()` | L1005 | onload 时静默应用 `presetRules` |
| `checkIfOauthExpires()` | L1016 | 遗留检查：针对 `data.json` 中残留的 `onedrive.refreshToken` 做 80 天强制过期清理；迁移后 token 已不在 data.json，刷新改由 `MyAuthProvider` 负责 |
| `prepareDBAndVaultRandomID()` | L1091 | 调 `prepareDBs`，vault ID 优先从旧 data.json 迁移 |
| `trash(x)` | L1070 | 按 `deleteToWhere` 删除到系统回收站（失败降级 `.trash`）或 Obsidian `.trash` |
| `getRemoteClient(self)` | L524 | `new RemoteClient(serviceType, s3, webdav, onedrive, vaultName, saveSettings, tokenStorage, flowClient)` |
| `toggleStatusBar` / `toggleStatusText` / `updateStatusBar` | L1123 / L1104 / L636 | 状态栏元素创建（DOM 未就绪时 `updateStatusBar` 兜底补建）与 30 秒空闲刷新 |
| `tryToAddIgnoreFile()` | L1366 | 首次加载在插件配置目录写 `.gitignore`（内容 `data.json`） |

> 另有遗留私有方法 `shouldSyncBasedOnSyncPlan`（L419）、`getLocalHistory`（L498）、`fetchMetadataFromRemote`（L505）、`getMetadataMtime`（L1354）保留但当前无调用点。

## 2. `RemoteClient`（src/remote.ts:13）

云存储统一门面。构造时仅初始化所选服务的客户端：

```ts
new RemoteClient(
  serviceType,
  s3Config?, webdavConfig?, onedriveConfig?,
  vaultName?, saveUpdatedConfigFunc?,
  tokenStorage?, flowClient?   // OneDrive 必需
)
```

- WebDAV/OneDrive 必须传 `vaultName` + `saveUpdatedConfigFunc`：远端根目录默认取 vault 名（可被 `remoteBaseDir` 覆盖，26.3.0 起 OneDrive/WebDAV 声明路径文案固定为 `/Apps/third-party-sync/Obsidian Vault` 与 `/Obsidian Vault`），且客户端可能原地改配置（depth 探测、`deltaLink`/快照）需要回写；OneDrive 还必须传 `TokenStorage` 与 `DeviceCodeFlowClient`，否则构造抛错。
- 方法均为"按 serviceType 三路转发"：`uploadToRemote`（L75，支持递归、密码、`remoteEncryptedKey`）、`listFromRemote`（L125）、`downloadFromRemote`（L141，支持 `skipSaving` 只取内容不落盘）、`deleteFromRemote`（L185）、`removeFromRemoteSnapshot`（L222，仅 OneDrive，404/410 自愈用）、`checkConnectivity`（L229）、`getUser`（L248，仅 OneDrive）、`revokeAuth`（L256，空实现）。

## 3. 三个后端实现的关键内部结构

| 类/函数 | 位置 | 说明 |
|---|---|---|
| `ObsHttpHandler extends FetchHttpHandler` | remoteForS3.ts:66 | AWS SDK HTTP 层替换为 Obsidian `requestUrl`，解决浏览器环境 CORS 与 Node API 缺失 |
| `getS3Client(s3Config)` | remoteForS3.ts:227 | 创建 S3Client；`forcePathStyle`、`requestChecksumCalculation: "WHEN_REQUIRED"`（兼容不实现 crc32 校验的 S3 兼容商）、`retryMode: "adaptive"` + `maxAttempts: 10`（429 限流退避）；`bypassCorsLocally` 时挂 `ObsHttpHandler` |
| `WrappedWebdavClient` | remoteForWebdav.ts:174 | 封装 `webdav` 库 client + 探测到的 `depth` 状态 + 认证类型 |
| `getWebdavClient(config, remoteBaseDir, saveUpdatedConfigFunc)` | remoteForWebdav.ts:284 | 建客户端；depth 为 `auto_unknown` 时先探测再回写配置 |
| `WrappedOnedriveClient` / `getOnedriveClient` | remoteForOnedrive.ts:561 / 758 | 封装 Graph client；`init()` 检查 token 并确保 `approot` 下同步文件夹存在；token 全部经 `MyAuthProvider` 取用 |
| `MyAuthProvider` | remoteForOnedrive.ts:512 | 实现 Graph `AuthenticationProvider`；过期前 120s 自动 refresh，单飞锁 `refreshPromise` 串行化并发刷新，统一走 `DeviceCodeFlowClient.refreshToken()` |
| `buildDeviceCodeFlowClient` / `buildOAuthEndpoints` | remoteForOnedrive.ts:52 / 43 | 构建 RFC 8628 设备码流程客户端（clientID/authority 构建期注入） |
| `oneDriveApiRequest` / `humanizeApiError` / `buildRemoteApiError` | remoteForOnedrive.ts:463 / 80 / 333 | 统一 Graph 请求：429/502/503/504 指数退避重试 3 次（1s→2s→4s）；401/403/404/410 立即抛出；RAW BODY 存 `err.cause.rawBody`，Notice 按 status/code 显示中文友好文案 |
| `listFromRemote` / `removeDeletedEntryFromSnapshot` | remoteForOnedrive.ts:825 / 780 | `$top=200` delta 分页：首次全量枚举建 `remoteSnapshot` + `deltaLink`，后续只拉增量；410 过期回退全量；delta 删除项反查 key 摘除快照，无法解析则清空续传状态重建基线 |
| `getUserDisplayName` / `getRevokeAddr` | remoteForOnedrive.ts:1241 / 1259 | 取账户名 / 注销地址（`account.live.com/consent/manage`） |

## 4. Device Code Flow 与 Token 持久化（v26.3.0 新增）

### `DeviceCodeFlowClient`（src/onedriveAuth.ts:68）

| 方法 | 位置 | 说明 |
|---|---|---|
| `requestDeviceCode()` | L79 | `POST /oauth2/v2.0/devicecode`，返回 `device_code` / `user_code` / `verification_uri` / `expires_in` / `interval`；`throw: false` 读取 body 以分类 Entra AADSTS 错误码 |
| `pollForToken(deviceCode, interval, expiresIn, onPending?)` | L120 | `POST /oauth2/v2.0/token`（`grant_type=device_code`）轮询至成功/过期/不可恢复错误；处理 `authorization_pending`、`slow_down`（interval + 5s）、`authorization_declined`/`access_denied`、`expired_token`；连续 5 次纯网络错误放弃；支持 `cancelPolling()` |
| `refreshToken(refreshToken)` | L214 | `grant_type=refresh_token` 换新 access_token/refresh_token，scope/endpoint/clientId 从实例 options 取 |
| `classifyError` / `safeParseBody` | L251 / L283 | AADSTS 错误码 → `personal_only` / `code_expired` / `declined` / `network` / `other`；手动解析 text 避免 `resp.json` 惰性 getter 抛错 |

### `TokenStorage`（src/tokenStorage.ts:36）

| 方法 | 位置 | 说明 |
|---|---|---|
| `initialize(app, legacyCfg, onMigrate?)` | L48 | 优先读 SecretStorage；为空则从 `data.json` 的 `onedriveConfig` 迁移旧 token 并调用 `onMigrate` 清空旧字段 |
| `setTokens(accessToken, refreshToken, expiresIn)` | L86 | 写入内存与 SecretStorage（4 个 `third-party-sync-onedrive-*` key） |
| `getAccessToken` / `getRefreshToken` / `getExpiresAt` / `hasTokens` | L102-117 | 内存读取 |
| `isAccessTokenExpired(bufferMs = 120_000)` | L123 | 默认提前 120s 判过期 |
| `clearTokens()` | L129 | 撤回鉴权时同时清内存与 SecretStorage |

## 5. 同步算法关键函数（src/sync.ts）

| 函数 | 位置 | 语义 |
|---|---|---|
| `isPasswordOk(remote, password)` | L88 | 密码校验：远端为空 → `empty_remote`；无密码 → 依据远端是否存在明文 metadata 文件等启发式返回 `no_password_both_sides`；有密码 → 用候选密码 `decryptBase64urlToString` 解密首个远端 key，成功 `password_matched`，失败 `password_not_matched` |
| `getRemoteStates(remote, db, vaultRandomID, remoteType, password)` | L215 | 遍历远端列表：有密码先解密 key；再查 `syncmetadatahistory` 反向映射补回真实 localKey/localMtime/localSize（加密名每次不同，必须靠映射表）；产出 `FileOrFolderMixedState[]` |
| `getSyncPlanV3(...)` | L603 | V3 计划生成：`ensembleMixedStates` 合并三方（V3 不再消费删除历史）→ 补 prevSync 基线 → 按路径长度降序排序（保证先处理深层路径）→ 逐项 `assignOperationTo*InplaceV3`（文件夹版为 async）→ 汇总 `sizesGoWrong` 与 `deletions` → 返回 `{plan, sortedKeys, deletions, sizesGoWrong}`；参数含 `syncDirection` 与 `conflictAction` |
| `assignOperationToFileInplaceV3(record, keptFolder, skipSizeLargerThan, password, syncDirection, conflictAction, remoteType)` | L946 | **文件级决策**（内部主体为 `assignOperationToFileInplaceV3Inner` L730，见下表），再经尺寸阈值后处理与 OneDrive 空文件改写 |
| `assignOperationToFolderInplaceV3(record, keptFolder, vault, ...)` | L1015 | 文件夹级：createFolder / skipFolder / 删除传播；`keptFolder` 保证有存活文件的父目录链不被删 |
| `buildPrevSyncRecordFromPlan(key, state, vaultRandomID, syncDirection)` | L1108 | 按决策构造 `PrevSyncRecord` 并过滤单向跳过项；增量检查点与末尾全量对账共用，保证规则一致 |
| `doActualSyncV3(client, db, vaultRandomID, vault, plan, sortedKeys, sizesGoWrong, localDeleteFunc, password, lastSynced, concurrency, callbackSizesGoWrong, callbackSyncProcess, protectModifyPercentage, callbackProtectModifyPercentage, configDir, syncDirection)` | L1156 | 执行：sizesGoWrong 非空 → 回调弹窗中止；修改比例保护检查；`splitThreeSteps` 三步分层 → PQueue 并发 → 每项 `syncIndividualItem`；每完成 20 项调用 `upsertPrevSyncRecordsByVault` 写检查点（移动端闪退后重试可续传），结束后再全量重写 `prevsyncrecords`；错误累计 3 个熔断暂停队列并以 `AggregateError` 抛出 |
| `extractRemoteErrorDetails(error)` | L316 | 从 AWS SDK `UnknownError` 的 `$metadata`/`$response` 提取 `http=`状态码、`code=`S3 错误码、`ctype=`响应类型、`reqid=`requestId |
| `ensembleMixedStates(...)` | L387 | 内部：合并远端态、本地 vault 文件、配置目录项为 mixedStates（V3 传入空删除历史） |
| `assertMobileTransferSizeSafe(size, key)` | L1386 | 内部：移动端单文件传输 >20 MB 时提前抛错（提示调低「跳过大文件」或排除文件），避免 Obsidian `requestUrl` 原生 base64 桥接触发 OOM 闪退（Issue #8） |
| `dispatchOperationToActual(...)` | L1404 | 内部：按 `decision` 执行上传/下载/删除/建目录；下载 404/410 时自愈清理 OneDrive 快照并跳过；上传后 `upsertSyncMetaMappingDataByVault` 写映射；各动作完成后清理对应 key 的删除/重命名历史 |
| `splitThreeSteps(plan, sortedKeys)` | L1565 | 内部：按依赖顺序拆为 folderCreationOps（按层级）→ deletionOps（按层级且倒序执行）→ uploadDownloads（单层）；同时统计 `allFilesCount`/`realModifyDeleteCount`（修改比例保护）与 `realTotalCount`（进度回调分母，仅上传/下载计数） |
| `syncIndividualItem(key, deletionOp, val, ...)` | L1664 | 内部：单项执行入口，转发 `dispatchOperationToActual` |
| `getRemoteMetadata` / `fetchMetadataFile` / `uploadExtraMeta` | L159 / L285 / L1333 | 远端 metadata 定位/下载/上传。`getRemoteMetadata` 与 `uploadExtraMeta` 供设置页"重置远端同步元数据"使用；`fetchMetadataFile` 遗留保留、当前无调用点 |

### 文件级决策树要点（V3 三方合并，`decision` 动作名，无分支编号）

前置：`isPullOnlyMode` / `isPushOnlyMode` / `isPullDeleteMode` / `isPushDeleteMode` 由 `syncDirection` 推导；比较大小时**有密码用加密尺寸，无密码用明文尺寸**（`sizeLocalComp`/`sizeRemoteComp`，L752-753）。

| 条件（摘要） | decision |
|---|---|
| 双侧存在，mtime 相等且大小相等 | `skipUploading` |
| 双侧存在，mtime 相等但大小不同 | 拉取模式 → `downloadRemoteToLocal`（不写远端）；其余 → `uploadLocalToRemote` |
| 双侧存在，本地较新 | 拉取模式 → `skipUploading`；其余 → `uploadLocalToRemote` |
| 双侧存在，远端较新 | 推送模式 → `skipUploading`；其余 → `downloadRemoteToLocal` |
| 双方自基线后均被修改（真冲突，仅双向） | `keep_larger`：较大一方胜出（`uploadLocalToRemote`/`downloadRemoteToLocal`）；`keep_newer`（默认）：走上述 mtime 流程 |
| 双侧存在、无基线、一方为空文件（保护分支：双向且冲突解决非"禁用"） | 本地空 → `downloadRemoteToLocal`；远端空（明文同步）→ `uploadLocalToRemote` |
| 本地有、远端无、有基线（远端已删） | 双向/拉取带删除 → `keepRemoteDelHist`；推送 → `uploadLocalToRemote`（重推镜像）；拉取 → `skipUploading` |
| 本地有、远端无、无基线（新本地文件） | 拉取 → `skipUploading`；其余 → `uploadLocalToRemote` |
| 本地无、远端有、有基线（本地已删） | 推送带删除/双向 → `uploadLocalDelHistToRemote`；拉取带删除/推送 → `skipUploading`；拉取 → `downloadRemoteToLocal` |
| 本地无、远端有、无基线（新远端文件） | 推送 → `skipUploading`；其余 → `downloadRemoteToLocal` |
| 双方均无 + 有基线 | `skipUploading`（双删清理） |

文件夹级（`assignOperationToFolderInplaceV3`）：无存活子项时按方向决定 `createFolder`/`skipFolder`/`keepRemoteDelHistFolder`/`uploadLocalDelHistToRemoteFolder`；有存活子项（`keptFolder`）时保证父目录链被创建，并把"需保留"标记向上传播。

决策后处理（`assignOperationToFileInplaceV3` 外层）：

- **尺寸阈值**（`skipSizeLargerThan > 0`，L968-993）：上传/下载方向上超限 → `skipUploadingTooLarge` / `skipDownloadingTooLarge`；恰好单侧超限而另一侧正常 → `errorLocalTooLargeConflictRemote` / `errorRemoteTooLargeConflictLocal`（进 `sizesGoWrong`，弹 SizesConflictModal 中止同步）。
- **OneDrive 空文件**（L1002-1007）：明文同步下 OneDrive 无法存储 0 字节文件，`uploadLocalToRemote` 改写为 `skipUploadingOneDriveEmpty`；该决策**不写入 prevSync**，下次同步仍视为"本地独有、从未同步"，避免误判"远端已删除"而移入回收站。

## 6. 自动同步调度器（src/syncScheduler.ts）

| 成员 | 位置 | 说明 |
|---|---|---|
| `AUTO_MIN_INTERVAL_MS` | L22 | 30s，仅用于跨来源抢占仲裁 |
| `AutoSyncSource` | L32 | `periodic` / `autoOnceInit` / `onSave` / `remoteChange` |
| `computeScheduledRunTime` | L56 | 给定 pending 与上次自动同步时间，计算下一次可执行时间 |
| `SyncAutoScheduler` | L83 | `apply(initDelayMs, periodMs)` / `stop()` / `onSaveModified(debounceMs)` / `markRunStarted()` / `markRunFinished()` / `getMsUntilNextAuto()`；内部 `pending`（按 source 去重）+ `pendingTimer` + `periodTimer`，`reschedule()` 与 `executeOne()` 做仲裁与执行 |

## 7. 加密函数（src/encrypt.ts）

| 函数 | 位置 | 说明 |
|---|---|---|
| `getKeyFromPassword(salt, password, rounds)` | L6（内部） | PBKDF2-SHA256，默认 20,000 轮，派生 256bit |
| `encryptArrayBuffer` / `decryptArrayBuffer` | L38 / L78 | 内容加密主函数；格式 `[salt16 \| iv12 \| GCM 密文]`，GCM 自带 AuthTag 完整性校验；加密预分配 Uint8Array 拼接（避免展开数组内存炸弹），解密用零拷贝视图读取密文 |
| `encryptStringToBase64url` / `decryptBase64urlToString` | L112 / L125 | 文件名加密（base64url 无填充编码，V3 主用；isPasswordOk 也用它做校验） |
| `getSizeFromOrigToEnc(x)` | L139 | encSize = x + 16(salt) + 16(tag) + 12(iv)，供决策树在加密模式下比较大小 |

## 8. 本地数据库 API（src/localdb.ts）

| 函数 | 说明 |
|---|---|
| `prepareDBs(vaultBasePath, vaultRandomIDFromOldConfigFile)` | 打开/迁移 7 张表，返回 `{db, vaultRandomID}`；vault ID 缺失时用 nanoid 生成并登记到映射表 |
| `loadPrevSyncRecordsByVault(db, vaultRandomID)` | 读 V3 基线记录（`PrevSyncRecord[]`） |
| `savePrevSyncRecordsByVault(db, vaultRandomID, records)` | 同步完成后先清后写基线（全量对账，doActualSyncV3 末尾调用） |
| `upsertPrevSyncRecordsByVault(db, vaultRandomID, records)` | 增量写入已完成项、不清空既有记录（doActualSyncV3 每 20 项调用一次） |
| `clearAllPrevSyncRecordsByVault(db, vaultRandomID)` | 清空该 vault 全部基线（「清空远端并重新推送」用） |
| `upsertSyncMetaMappingDataByVault(...)` | 每次上传/建目录后写入 localKey⇄remoteKey 映射 |
| `getSyncMetaMappingByRemoteKeyAndVault(...)` | 反向映射：远端加密 key → 本地 key/mtime/size（getRemoteStates 依赖；remoteMtime/etag/serviceType 均需匹配） |
| `clearAllSyncMetaMapping(db)` | 清空全部映射（「删除同步映射记录」调试按钮与 wipe 用） |
| `insertDeleteRecordByVault` / `insertRenameRecordByVault` | 监听 vault 事件实时记录文件操作历史（审计用；单项同步完成后经 `clearDeleteRenameHistoryOfKeyAndVault` 清理） |
| `loadFileHistoryTableByVault` | 读取文件操作历史（按 actionWhen 升序） |
| `destroyDBs()` | 删除整个 `remotelysavedb` IndexedDB 库（「重设本地缓存和数据库」按钮用） |
| `migrateDBs*` 系列 | schema 迁移链 20211114 → 20220108（补 vaultRandomID 前缀）→ 20220326 → 20250430（新增 prevsyncrecords） |

> v26.2.2 移除日志/同步计划入库后，`insertLoggerOutputByVault`、`clearExpired*` 等 API 已删除；`syncplanshistory`/`loggeroutput` 两表保留仅兼容旧库 schema。

## 9. 其他关键类

| 类 | 位置 | 说明 |
|---|---|---|
| `ThirdPartySyncSettingTab` | settings.ts:494 | 设置页主类；基于 `SettingGroup` 分组：选择服务 → 服务详情（按服务显隐）→ 通用 → 同步 → 高级 → 重置 |
| `OnedriveAuthModal` | settings.ts:232 | Device Code Flow 展示弹窗（`user_code` / `verification_uri` 复制、桌面自动唤起浏览器、`markSuccess`/`markFailed`/重试）；轮询逻辑在 `pollLoop` |
| `OnedriveRevokeAuthModal` | settings.ts:349 | 撤销 OneDrive 鉴权确认弹窗（清 token + `deltaLink` + 远端快照 + `lastSynced = -1`） |
| `PasswordModal` / `ChangeRemoteBaseDirModal` / `SyncConfigDirModal` | settings.ts:59 / 132 / 421 | 私有弹窗：密码二次确认 / 远端基文件夹修改 / 同步配置目录确认 |
| `WipeCloudModal` / `openWipeCloudModal` | wipeRemoteNotice.ts:12 / — | 「清空远端并重新推送」两阶段弹窗 + 入口函数 |
| `SyncAlgoV2Modal` | syncAlgoV2Notice.ts:4 | 算法知情同意弹窗（回调 result: boolean） |
| `SizesConflictModal` | syncSizesConflictNotice.ts:6 | 超限文件冲突列表弹窗 |
| `I18n` | i18n.ts:12 | `t(key, vars?)`：auto 语言检测 → 词表查询 → en 回退 → Mustache 渲染 |

## 10. 工具函数精选（src/misc.ts）

- 路径：`dirname` / `getFolderLevels` / `getPathFolder` / `getParentFolder` / `mkdirpInVault` / `atWhichLevel`（splitThreeSteps 分层用）
- 编码：`encodeBase64` / `decodeBase64` / `arrayBufferToBase64` / `base64ToBase32` / `base64ToBase64url` / `hexStringToTypedArray`
- 分片：`getSplitRanges(bytesTotal, bytesEachPart)`（S3 multipart 用）
- 杂项：`isHiddenPath`（隐藏文件判定）、`statFix`（统一 stat 返回，localdb 重命名记录使用）、`unixTimeToStr`、`getLastSynced(i18n, lastSyncedMillis)`（返回 `{lastSyncMsg, lastSyncLabelMsg}` 的"刚刚/N 分钟前…"状态栏文案）、`roughSizeOfObject`、`reverseString`（metadata 混淆）
