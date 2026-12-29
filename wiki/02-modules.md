# 02 · 主要模块职责

`src/` 共 26 个 TS 文件（含 `langs/index.ts` 与 `types/pako.d.ts`；v26.1.8/26.1.9 已移除实验性 syncer/fs* 死代码与 V2 遗留同步引擎，v26.3.0 新增 `onedriveAuth.ts` / `tokenStorage.ts` / `syncScheduler.ts`），合计 ~11,218 行 TS。按功能分组说明。每节给出：职责 / 关键导出 / 上下游关系。

## A. 入口与 UI 层

### `main.ts`（1,394 行）— 插件入口
- 默认导出 **`ThirdPartySyncPlugin extends Plugin`**（L90），是全插件的生命周期与状态中枢。
- 职责：加载/保存设置、初始化 i18n 与 IndexedDB、初始化 `TokenStorage` 并迁移旧 token、注册 ribbon 图标与 2 个命令（`start-sync`、`start-sync-dry-run`）、注册 2 个 `obsidian://` 协议处理器（设置导入 `third-party-sync`、通用回调占位 `third-party-sync-cb`）、统一自动同步调度器 `SyncAutoScheduler`、状态栏实时进度与同步互斥。
- 默认设置对象 `DEFAULT_SETTINGS`（L50-79）：`serviceType: "s3"`、`concurrency: 5`、`syncDirection: "bidirectional"`、`conflictAction: "keep_newer"`、`protectModifyPercentage: 50`、`deleteToWhere: "system_trash"`、`syncBookmarks: true`、`skipSizeLargerThan: -1`、三个自动同步延迟均 `-1`（关闭）、`lastSynced: -1` 等。
- 服务名显示映射 `SERVICE_DISPLAY_NAMES`（L82）：内部标识 `s3/onedrive/webdav` 统一显示为 S3 / OneDrive / WebDAV。
- 上游：几乎依赖所有模块；核心协作对象为 `sync.ts` 的导出函数、`RemoteClient`、`SyncAutoScheduler` 与 `TokenStorage`。

### `settings.ts`（1,996 行）— 设置页
- **`ThirdPartySyncSettingTab extends PluginSettingTab`**（L494）：基于 Obsidian `SettingGroup` 分组渲染，层级为**选择服务**（含"当前状态"摘要卡）→ **服务详情**（统一分组，S3/WebDAV/OneDrive 配置项按 serviceType 切换显隐，含 OneDrive 设备码授权/撤销入口）→ **通用**（加密密码、同步方向、自动同步档位、保存后/远端变更后延迟）→ **同步**（同步 _ 文件或文件夹、同步 .trash、同步书签、同步配置文件夹、跳过大文件、本地绕过 CORS 等）→ **高级**（并发、删除去向、冲突处理、修改保护比例、导出/导入、检查可否连接）→ **重置**（调试开关常显；开启后显示各项重置与修复操作，8 步详细进度）。
- 调试区按钮按破坏性从轻到重排序：删除同步映射记录 → 重置远端同步元数据（删远端 metadata + 重新上传空 metadata，复用 `sync.ts` 的 `getRemoteMetadata`/`uploadExtraMeta`）→ 重设本地缓存和数据库（`destroyDBs`，同时重置 `lastSynced`）→ 清空远端并重新推送（`openWipeCloudModal`，按钮带 `mod-warning` 警示色）。
- 弹窗类：**`OnedriveAuthModal`**（L232，纯展示设备码 `user_code` / `verification_uri` + 等待/成功/失败状态与重试按钮，桌面端自动唤起浏览器；轮询逻辑在 `pollLoop` L1936）、**`OnedriveRevokeAuthModal`**（L349，撤回鉴权时清 SecretStorage token + `deltaLink` + 远端快照并追加 `lastSynced = -1`）；`PasswordModal`（L59）、`ChangeRemoteBaseDirModal`（L132）、`SyncConfigDirModal`（L421，修复了 toggle 重入覆盖问题）为模块内私有类。
- 上游：`main.ts` 实例化；内部使用 `remoteForS3`/`remoteForOnedrive`/`remoteForWebdav` 的默认配置与连通性检查、`presetRules` 的 WebDAV 预设、`DeviceCodeFlowClient` 与 `TokenStorage`。

### `syncAlgoV2Notice.ts`（68 行）— 算法确认弹窗
- `SyncAlgoV2Modal`：首次启用时展示同步算法说明，用户同意才启用全部同步功能，不同意则 `plugin.unload()`。

### `syncSizesConflictNotice.ts`（94 行）— 大小冲突弹窗
- `SizesConflictModal`：`doActualSyncV3` 检测到超阈值文件（`sizesGoWrong` 非空）时展示冲突文件列表（加密名、本地/远端字节数）并提供复制详情按钮；同步因此中止。

### `wipeRemoteNotice.ts`（209 行）— 清空远端弹窗（v26.2.2 新增）
- **`WipeCloudModal`**（L12）+ `openWipeCloudModal`：两阶段加载弹窗——点击按钮立即弹出并显示统计进度提示，后台 `listFromRemote()` 统计远端文件完成后才启用确认按钮（大 vault 不再长时间无反馈）；增量拉取方向下确认按钮禁用并显示警告。
- 确认后 `wipeAndResync()`：先删文件、再按层级从深到浅删文件夹（否则 OneDrive/WebDAV 残留空文件夹树会被双向同步拉回本地）；以空密码按远端真实 key 逐个删除（旧密码加密的遗留文件同样可清除），每删 20 项刷新进度 Notice；删除失败不阻断仅计数。随后 `clearAllPrevSyncRecordsByVault` + `clearAllSyncMetaMapping` 清空本地基线与映射，同时清空 OneDrive `deltaLink`/快照，最后自动 `plugin.syncRun("manual")` 全量重推。

### `i18n.ts`（47 行）+ `langs/index.ts`（9 行）— 国际化
- `I18n` 类（L12）：`t(key, vars)` 取词，`auto` 模式经 `moment.locale()` 跟随 Obsidian 语言（语言包不含该 locale 时回退英文）；缺键回退英文；变量用 **Mustache** 渲染。
- `langs/index.ts` 聚合 `LANGS`：**3 种语言**（en / zh_cn / zh_tw；v26.2.6 由 14 种精简而来）。`TransItemType = string`，键缺失不会破坏构建。

## B. 同步业务层

### `sync.ts`（1,682 行）— 同步算法核心（最重要模块）
- 导出：`SyncStatusType`（L56）、`SyncPlanType`（L68）、`PasswordCheckType`（L76）、`isPasswordOk`（L88）、`getRemoteMetadata`（L159，供设置页"重置远端同步元数据"定位远端 metadata 文件）、`getRemoteStates`（L215）、`fetchMetadataFile`（L285，遗留保留，当前无调用点）、**`getSyncPlanV3`**（L603）、**`doActualSyncV3`**（L1156）、`uploadExtraMeta`（L1333，供"重置远端同步元数据"重传空 metadata）。
- 内部关键函数：`extractRemoteErrorDetails`（L316，从 AWS SDK UnknownError 中提取 http 状态码 / S3 code / content-type / requestId）、`isSkipItem`（L344，过滤配置目录/.trash/隐藏文件/插件自身 data.json/metadata 文件）、`ensembleMixedStates`（L387-590，合并远端态/本地文件/配置目录项；V3 不再消费删除历史，传入空数组）、`assignOperationToFileInplaceV3Inner`（L730，文件三方合并决策主体）、`assignOperationToFileInplaceV3`（L946，外层包装：尺寸阈值后处理 + OneDrive 空文件改写）、`assignOperationToFolderInplaceV3`（L1015，文件夹决策）、`buildPrevSyncRecordFromPlan`（L1108，prevSync 记录构造与单向跳过过滤，供增量检查点与最终全量对账复用）、`dispatchOperationToActual`（L1404，按 decision 执行单项，含移动端 20 MB 单文件守卫 `assertMobileTransferSizeSafe` L1386）、`splitThreeSteps`（L1565，拆分建目录/删除/上传下载三步并统计修改比例）、`syncIndividualItem`（L1664，单项执行入口）。

### `syncScheduler.ts`（335 行）— 统一自动同步调度器（v26.2.7 新增）
- `SyncAutoScheduler`（L83）：集中管理定时周期、启动首次、保存后、远端变更四个来源，按 `AUTO_MIN_INTERVAL_MS = 30_000`（L22）做跨来源抢占仲裁，同来源 trailing debounce 不受限；同步执行中挂起请求，结束后重算。
- `computeScheduledRunTime`（L56）计算下一次自动同步时间；对外 API：`apply`（L130）/ `stop`（L150）/ `onSaveModified`（L168）/ `markRunStarted`（L175）/ `markRunFinished`（L182）/ `getMsUntilNextAuto`（L190）。

## C. 云存储后端层

### `remote.ts`（276 行）— 统一门面
- **`RemoteClient`**（L13）：构造时按 `serviceType` 保存对应配置并创建内部客户端；WebDAV/OneDrive 需要传入 `vaultName` 与 `saveUpdatedConfigFunc`（远端基目录默认取 vault 名、可被 `remoteBaseDir` 覆盖；客户端会**原地修改配置**并需要回写，如 WebDAV depth 探测结果、OneDrive `deltaLink`/快照）；OneDrive 还需要 `tokenStorage` 与 `DeviceCodeFlowClient`（L28-29，缺失时直接抛错）。
- 方法：`uploadToRemote`（L75）/ `listFromRemote`（L125）/ `downloadFromRemote`（L141）/ `deleteFromRemote`（L185）/ `removeFromRemoteSnapshot`（L222，OneDrive 404/410 自愈用）/ `checkConnectivity`（L229）/ `getUser`（L248，仅 OneDrive）/ `revokeAuth`（L256，空实现），内部按类型转发到三个实现模块。

### `remoteForS3.ts`（647 行）
- `DEFAULT_S3_CONFIG`（L178，`bypassCorsLocally: true`、`partsConcurrency: 20`、`forcePathStyle: false`）、`getS3Client`（L227）：创建 S3Client 时配置 **`requestChecksumCalculation: "WHEN_REQUIRED"`**（仅当服务显式要求才附带请求校验和，兼容天翼云等不实现 crc32 校验的 S3 兼容商，见 CHANGELOG 26.1.3）与 **`retryMode: "adaptive"` + `maxAttempts: 10`**（遇 HTTP 429 限流时按自适应重试策略退避，最多 10 次尝试）。`bypassCorsLocally` 开启时 HTTP 层替换为 Obsidian `requestUrl`。
- **`ObsHttpHandler extends FetchHttpHandler`**（L66）：把 AWS SDK 的 HTTP 层替换为 Obsidian `requestUrl`，绕过浏览器 CORS 限制。
- 上传支持 5MB 分片（`@aws-sdk/lib-storage` multipart，`partsConcurrency` 并发）；列出用分页 `ListObjectsV2`；上传/下载/删除均支持密码加密与 metadata 同步（可用 `disableS3MetadataSync` 关闭）。

### `remoteForWebdav.ts`（588 行）
- `DEFAULT_WEBDAV_CONFIG`（L114）、**`WrappedWebdavClient`**（L174）、`getWebdavClient`（L284）。
- **Depth 自适应**：`auto_unknown` 初始，尝试 `PROPFIND Depth: infinity`，失败自动降级 `auto_1` 并写回配置（配合 `presetRules.ts` 对已知服务的预设）。
- 认证支持 digest/basic；目录树用 BFS 遍历；WebDAV 同步全程并发 1（`main.ts:434`）。

### `remoteForOnedrive.ts`（1,261 行）— 最复杂后端
- **Device Code Flow / API 基础设施**：`DEFAULT_ONEDRIVE_CONFIG`（L27，clientID/authority 由 esbuild `define` 注入）、`buildOAuthEndpoints`（L43）、`buildDeviceCodeFlowClient`（L52）、`SCOPES = ["User.Read", "Files.ReadWrite.AppFolder", "offline_access"]`（L25）；`isTransientHttpStatus`（L68）、`humanizeApiError`（L80，401/429/502/503/504/itemNotFound 等中文友好文案）、`buildRemoteApiError`（L333，RAW BODY 存 `err.cause.rawBody` 不拼进 message）、`oneDriveApiRequest`（L463，429/502/503/504 指数退避重试 3 次：1s → 2s → 4s；401/403/404/410 立即抛出）。
- **`MyAuthProvider`**（L512）：实现 Graph `AuthenticationProvider`，token 读写全部委托 `TokenStorage`；access token 过期前 120s 自动 refresh，并发 refresh 用单飞锁 `refreshPromise` 串行化，避免互相 invalidate `refresh_token`；refresh 统一走 `DeviceCodeFlowClient.refreshToken()`。
- **`WrappedOnedriveClient`**（L561）+ `getOnedriveClient`（L758）：封装 `@microsoft/microsoft-graph-client`；`init()` 检查 token 存在并确保 `approot` 下 `/Apps/third-party-sync/Obsidian Vault` 文件夹存在（PATCH + `conflictBehavior: "replace"`）。
- **delta 增量列表**：`listFromRemote`（L825）使用 `$top=200` 分页拉取 delta，首次保存完整 `remoteSnapshot`（key → RemoteItem）+ `@odata.deltaLink`，后续只拉增量合并；deltaLink 过期（410 Gone）或异常时清空续传状态回退全量枚举；`removeDeletedEntryFromSnapshot`（L780）与 `removeFromRemoteSnapshot`（L1213）处理幽灵条目；404/410 在元数据、下载与删除路径统一视为"远端已不存在"。
- 用户与撤回：`getUserDisplayName`（L1241）、`getRevokeAddr`（L1259，指向 `account.live.com/consent/manage`）。

## D. 数据与安全层

### `localdb.ts`（573 行）— 本地 IndexedDB
- 基于 localforage，库名 `remotelysavedb`，当前 schema 版本 `20250430`。
- 7 张表（L13-19）：`schemaversion`、`filefolderoperationhistory`（文件删除/重命名历史，由 vault `delete`/`rename` 事件实时写入，`main.ts:1183`；V3 决策不再消费，供审计与单项完成后清理）、`syncmetadatahistory`（本地⇄远端 key 映射，`SyncMetaMappingRecord`）、`syncplanshistory`、`vaultrandomidmapping`、`loggeroutput`、`prevsyncrecords`（V3 三方合并的基线，`PrevSyncRecord`）。后两者保留仅兼容旧库 schema，已无读写 API。
- 关键 API：`prepareDBs(vaultBasePath, oldID) → {db, vaultRandomID}`（含迁移链 20211114→20220108→20220326→20250430）、`loadPrevSyncRecordsByVault` / `savePrevSyncRecordsByVault`（先清后写全量对账）/ **`upsertPrevSyncRecordsByVault`**（L321，增量写入已完成项，不清空既有记录，供移动端检查点）/ `clearAllPrevSyncRecordsByVault`、`upsertSyncMetaMappingDataByVault` / `getSyncMetaMappingByRemoteKeyAndVault` / `clearAllSyncMetaMapping`、`insertDeleteRecordByVault` / `insertRenameRecordByVault` / `clearDeleteRenameHistoryOfKeyAndVault`、`loadFileHistoryTableByVault`、`destroyDBs`（删除整个 IndexedDB 库，"重设本地缓存和数据库"按钮用）。
- 所有记录 key 均以 `vaultRandomID` 前缀隔离多 vault 数据。

### `metadataOnRemote.ts`（127 行）— 远端元数据格式
- metadata 文件名：`.third-party-sync-metadata-on-remote.json` / `.bin`（另有 `...2` 变体）；兼容读取上游 `_remotely-save-metadata-on-remote.*` 遗留名。
- 格式：`{ readme, d }`，`d = reverse(base64url(JSON))`——轻度混淆防止用户手改；内容为 `{ version, generatedWhen, deletions: DeletionOnRemote[] }`（远端删除历史，旧版算法用；V3 主路径不再上传，仅被 `isPasswordOk` 用于识别"远端未加密"与设置页"重置远端同步元数据"）。
- `serializeMetadataOnRemote` / `deserializeMetadataOnRemote` / `isEqualMetadataOnRemote`（仅比较 deletions）。

### `encrypt.ts`（147 行）— 加密实现（fork 核心改进）
- `encryptArrayBuffer`：随机 16B salt + PBKDF2(SHA-256, 20,000 轮) 派生 256bit key → AES-GCM（随机 12B IV）→ 输出 `[salt(16) | iv(12) | ciphertext]`；预分配 `Uint8Array` 拼接，避免展开数组带来的移动端内存峰值。
- `decryptArrayBuffer`、`encryptStringToBase64url` / `decryptBase64urlToString`（**文件名加密**：AES-GCM 后 base64url 无填充编码，与 RClone Crypt 的文件名编码格式兼容；解密密文使用零拷贝视图）、`getSizeFromOrigToEnc`（encSize = origSize + 16 + 16 + 12）。
- 全部走 `window.crypto.subtle`，无 Node polyfill 依赖。

### `onedriveAuth.ts`（296 行）— Device Code Flow 客户端（v26.3.0 新增）
- `DeviceCodeFlowClient`（L68）：`requestDeviceCode()`（L79，POST `/oauth2/v2.0/devicecode`）、`pollForToken()`（L120，POST `/oauth2/v2.0/token`，处理 `authorization_pending` / `slow_down` / `authorization_declined` / `expired_token`、连续 5 次网络错误放弃、`cancelPolling()` 取消）、`refreshToken()`（L214，refresh_token grant）。
- `AuthenticationError` / `AuthErrorCode`（L39-55）与 `classifyError`（L251）：把 Entra AADSTS 错误码映射为 6 档语义化错误（`personal_only` / `code_expired` / `declined` / `cancelled` / `network` / `other`），UI 按 i18n 渲染。`safeParseBody`（L283）手动解析响应体，避免 Obsidian `resp.json` 惰性 getter 抛错。

### `tokenStorage.ts`（194 行）— OneDrive Token 持久化（v26.3.0 新增）
- `TokenStorage`（L36）：`initialize(app, legacyCfg, onMigrate)`（L48，优先读 SecretStorage，为空则从 `data.json` 一次性迁入并清空旧字段）、`setTokens` / `getAccessToken` / `getRefreshToken` / `getExpiresAt` / `hasTokens` / `isAccessTokenExpired(bufferMs = 120_000)` / `clearTokens`。
- 4 个 SecretStorage key：`third-party-sync-onedrive-{access-token,refresh-token,expires-at,expires-in}`；桌面端走 macOS Keychain / Windows Credential Manager，移动端走平台安全存储。

### `configPersist.ts`（59 行）
- `messyConfigToNormal` / `normalConfigToMessy`：`data.json` 中历史遗留的 `{readme, d}` 混淆包装格式与正常设置的互转；`loadSettings` 读入时转正常，`saveSettings` 写出时转回。

### `importExport.ts`（154 行）
- `exportSettingsUri`（L15）：克隆设置 → 剔除 OneDrive 凭据与废弃 vault ID → pako deflate → base64 → 生成 `obsidian://third-party-sync?func=settings&vault=...&data=...` URI。
- `importQrCodeUri`（L41）：校验 func/vault/版本，解压解码并补齐默认值，返回可合并的设置。

## E. 基础设施

| 文件 | 职责 |
|---|---|
| `baseTypes.ts`（221 行） | 全部核心类型：三服务 Config 接口（含 `OnedriveConfig.deltaLink` / `remoteSnapshot`）、`ThirdPartySyncPluginSettings`、`RemoteItem`、`FileOrFolderMixedState`（含 `prevSync` 基线字段）、`DecisionType`（16 个变体）、`SyncDirectionType`（5 种方向）、`ConflictActionType`（keep_newer/keep_larger）、`DeleteToWhereType`、`SyncTriggerSourceType`、URI 常量、`VALID_REQURL` API 版本门槛、OAuth2 80 天过期常量（遗留检查用）。文件头注明"只有类型，避免循环依赖" |
| `misc.ts`（626 行） | 工具集：路径处理（`dirname`/`getParentFolder`/`getFolderLevels`/`mkdirpInVault`/`atWhichLevel`）、编码转换（base64/hex/base32/base64url）、`getSplitRanges`（分片计算）、`unixTimeToStr`、`statFix`（统一 stat 返回，供 localdb 重命名记录使用）、`getLastSynced`（状态栏"上次同步"文案，返回 `{lastSyncMsg, lastSyncLabelMsg}`）、`isHiddenPath`、`reverseString`（metadata 混淆）、`roughSizeOfObject` 等 |
| `moreOnLog.ts`（6 行） | 仅导出 loglevel 全局实例 `log`（v26.2.2 移除日志入库后不再有其他逻辑） |
| `obsFolderLister.ts`（137 行） | `listFilesInObsFolder`：列出 `.obsidian` 配置目录与 `.trash` 内容（`ObsConfigDirFileType`），供同步配置目录与保存时扫描；`isInsideObsFolder`/`isInsideTrashFolder` 判定 |
| `presetRules.ts`（69 行） | `applyWebdavPresetRulesInplace` / `applyPresetRulesInplace`：按已知服务 URL 自动修正设置（如特定 WebDAV 服务的 depth 预设），onload 时静默应用 |
| `stubs/empty.js`、`types/pako.d.ts` | 构建辅助：空模块占位、pako 类型声明 |
