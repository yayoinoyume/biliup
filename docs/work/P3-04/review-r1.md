VERDICT: BLOCK

## 0. 锚点、白名单、署名（审前=审后）

- `HEAD=7d8841b9cbbc5723dcd7710d5abe91ff7d503891`
- `HEAD^1=6a2953ac5e2d477f43252515e1b656236e265926`
- `HEAD^{tree}=3510da86d48e906ef44991e785e03a5e3508f6ff`
- myers diff sha256=`24d39adfb00e21e43555649b7ec3244a8a180d74b28af5bc27bb18b07eb3d313`
- 审前、审后两次核验完全一致；`git status --porcelain` 空；`git diff --check` exit=0。
- 改动 18 个文件，18/18 位于 `app/(app)/relay/settings/**`，越界 0；未改 `package.json`、`Cargo.*`、`crates/**`、`tauri-app/**` 等。
- Author/Committer 均为 `111715843+yayoinoyume@users.noreply.github.com`。
- `ls-remote`：`master=98370ec7...`、`feat/relay-integration=2a23793f...`、`P3-01=6a2953ac...`、`P3-04=7d8841b9...`，与任务书一致。
- 无 drift；本轮审查有效。未写仓库文件，报告在此。

## 1. 规格轴

### 1.1 配置读写、38 键、`expected`、代理掩码

- `config-expected.ts` 的 38 个写键与后端 `config_form_values` 逐项比对：前端 38 键全部存在于后端，非法键 0；后端多出的 `cluster`、`history` 未由设置页提交，符合范围。
- 关键格式对齐：
  - `lol_monitor_interval`：前端 `?? 1`，后端 `unwrap_or(1)`，一致。
  - `youtube_websub_callback_url`、`youtube_cookies_from_browser`、`youtube_deno_path`：两边都 trim。
  - `twitch_proxy_region`、`anti_collision_list`、`warning_hold_exempt`：原始值/对象比较，一致。
  - `youtube_proxy`/`twitch_proxy`/`niconico_proxy` 的 `expected` 为 `''`，后端 `config_form_values` 也为 `''`；保存时被 `resolve_proxy_input` 填回完整 URL 后，`validate_edit_preconditions` 只比 `expected` 与当前值，不比 patch 值，因此不误报 409。此链路成立。
- 代理掩码：`proxyPasswordSpan` 与后端 `proxy_passphrase_range` 的 `://`、`@`、`:` 取法一致；`buildProxyPatch` 对“保留旧密码”“清除代理”“新密码”“掩码未清空”四类分支与后端 `resolve_proxy_input` 的 400/保留语义一致。含特殊字符/百分号编码/IPv6 仅做了代码级比对，未实测。
- `ProviderCredentials` 的 Holodex JWT 单独提交不带 `expected`，符合决定 #2；`youtube.quality`、`youtube_cookies_file`、`holodex_skip_jwt_verify` 未被提交，符合决定 #3。
- `expected_secret_revision`：Proxy、ApiKeys、Niconico、Credentials 均携带；Base/AntiCollision/WarningExempt 不涉及密钥，不必携带。保存成功后 `onSaved` 重新拉取配置，页面以 `data.secret_revision` 为 key 重挂载，下一次保存使用新 revision，未发现连续保存误报 409。
- `BaseSettings`/`ProxySettings`/`ProviderCredentials` 均只提交实际改动的键；`changed` 与 patch 同步。

### 1.2 串行保存队列、409 与重新加载

- `save-queue.ts` 用模块级 `tail.then(task, task)`，并将 `tail` 的 rejection 吞掉；单个请求 reject 后后续任务继续，不会永久卡死。无请求超时/abort，长挂起会阻塞后续保存，记 P2。
- 409 识别：`SaveErrorBanner` + `isConflictError` 稳定识别 HTTP 409，展示中文冲突提示与「重新加载配置」。
- “仅非密钥字段冲突时重新加载能否重置”：能。`page.tsx:64-118` 以 `data.secret_revision` 作为子面板 key；`config.rs:1105-1110` 的 `config_data_revision` 取 `config.json` 文档 revision，任何配置写入都会变；非密钥冲突重载后 key 变化，子面板重挂载并丢弃草稿。此条不构成 P1。
- 但一次保存会重挂载所有以 revision 为 key 的面板，其他 Tab 的未保存草稿会被静默丢弃，记 P2。

### 1.3 密钥池、YouTube Cookie、Niconico、B 站账号

- `ApiKeysPanel`：`remaining_fraction` 先 clamp 再取整，无除零/NaN/负值；`budget_per_key` 可选；`resets_at` 用 `formatIsoDateTime`；key 指纹、`used`、`state` 三态映射与后端 `KeyUse` 一致；新增/更新/清除均带 `expected` 与 `expected_secret_revision`。
- `YoutubeCookies`：状态、Netscape 导入、清除均携带 `expected_revision`；409 有 banner 与重载；清除有 `FormDialog` 二次确认。
- `NiconicoSession`：`unconfigured/unchecked/valid/invalid/unavailable` 五态齐全；一键校验调用 `relayCheckNiconicoSession`；会话值/清除走共享密文输入与 `relaySecretPatch`。后端校验是 `POST /niconico-session/check`（RelayControl），页面闸是 RelayConfig；当前三角色下只有 Admin 能进页面且拥有 RelayControl，无越权；若未来出现 config-only 角色，按钮会 403，记 P2。
- `BiliAccountPanel`：`relaySetupStatus`/`relaySetupLoginStatus`/`relaySetupBiliRoom` 展示齐全；扫码用 `relaySetupQrCode`，2 秒轮询 `relaySetupPollLogin`；`useEffect` 在 `qr` 变化/卸载时 `cancelled=true` 并 `clearInterval`，成功/过期/错误都会清 QR 并刷新状态；重复生成二维码会被效应清理，未发现 timer 泄漏。轮询用 `setInterval(async)`，请求超过 2 秒会并发，记 P2。
- 与宿主 biliup 账号的区别在文案中明确说明。

### 1.4 风控与过滤规则

- `BannedKeywords`：读取/保存映射 `danmaku_banned_keywords`/`streaming_banned_keywords` 正确；`expected` 只带改动键；换行、trim、空行已处理；**没有去重**，记 P2。
- `PlayerFilter`：保存带 `expected_revision`，409 有 banner 与重载；`compare_exchange` 保证修订号不符必 409，不会盲目覆盖。**GET 失败被一律当作“文档不存在”**：后端缺文档返回 500（`storage.rs:105-115`），前端仍渲染可编辑表单并以 `revision:0` 保存；CAS 使真实已存在文档不会被覆盖，但权限/网络错误也被误判为“可新建”，记 P2。
- `AntiCollision`：增删名单、`expected` 只带改动键、空名单、排序比较均正确；频道名/分区映射与后端一致。
- `WarningExempt`：5 个内建原因 id 与后端 `ReasonId` 完全一致；低风险开关依赖 `idle_recording`；频道身份用 `platform:channel_id`，与后端目录/校验一致；增删、缺失身份剔除逻辑符合设计。`exempt_channel_catalog` 在 `load_channels()` 失败时返回空数组（`config.rs:94-97`），前端会把所有已选身份显示为“已不在名单”，此时若用户确认保存，会以空目录重建并丢掉全部豁免；记 P2。

### 1.5 加密存储、备份恢复

- 导出：口令至少 12 位（前后端一致）；下载后释放 ObjectURL；成功清空口令。
- 恢复：文件 ≤32MiB、`fileToBase64`、`FormDialog` 二次确认、口令非空且 ≥12、成功后刷新 storage/config 并清空口令与文件；这些都做了。
- **但恢复请求在已配置实例必然 409，恢复功能不可用**，见 P0-1。

## 2. 标准轴

- 18 个 TS/TSX 首行均为 `'use client'`（scss 除外，合理）。
- 零直接 `Modal`/`SideSheet` import；弹窗统一走 `@/app/ui/shell` 的 `FormDialog`。
- 零裸 `fetch`、零 `any`、零 `@ts-ignore`/`@ts-expect-error`/`eslint-disable`、零 `console.*`、零 `localStorage/sessionStorage`、零动态路由。
- 页面顶层有 `PermissionGate perm="relay.config"`；密钥只在掩码/输入框中出现，未写入 URL/日志/本地存储。
- 样式基本走 `--semi-color-*`；`settings.module.scss:110` 的 `background: #fff` 是唯一硬编码颜色（二维码白底），记 P2。
- 未包含集群节点、公开状态页、QQ 通知、面板密码、自动更新。
- “打假 3 问”：
  1. 没有用样例数据顶替真实读模型；`REASON_OPTIONS` 是对后端 5 个内建 id 的静态镜像，不是伪造数据；`EMPTY_FILTER` 仅在 GET 失败时作为新建默认值，且错误仍展示。
  2. 所有保存/校验/扫码/备份/恢复按钮都真实调用 `app/lib/relay.ts`，没有只在内存改假状态。
  3. “已实现”的 `path:line` 基本都在核心路径上；例外是恢复链路（P0-1）和 Holodex JWT 清除（文案声称有按钮，实际没有，P2）。

## 3. 问题清单

### P0（必须 BLOCK）

**P0-1 恢复备份在已配置实例必然 409，恢复功能不可用**

因果链：
1. 设置页只有拿到 `relayGetConfig()` 的 `data` 才渲染 Tabs（`app/(app)/relay/settings/page.tsx:29,63`）。
2. 后端 `get_config` 走 `load_config`；没有 `config.json` 时 `read_config` 直接报错（`crates/biliup-relay/src/webui/api/config.rs:20-24,1001-1008`）。因此能看到「存储与备份」Tab 的实例，必然已有 `config.json`。
3. `StoragePanel` 的恢复按钮只按 `ready/file/口令/忙` 禁用，没有按 `status.configured` 禁用（`StoragePanel.tsx:202-209`），点击后经 `relayStorageRestore` 发 `POST /v1/relay/storage/restore`（`app/lib/relay.ts:1598`；路由 `crates/biliup-relay/src/webui/api/storage.rs:176`）。
4. `storage::restore_backup` 明确拒绝已有 `config.json` 或 `cookies.json` 的实例（`crates/biliup-relay/src/storage/mod.rs:533-540`）；`storage_response` 把 `AlreadyExists` 映射成 409（`storage.rs:34-35`）。
5. 结论：在设置页可用的任何真实实例上，恢复请求 100% 409，页面「整库覆盖」「恢复成功后自动刷新」不可达。

最小修法（需编排者裁决，因 18 文件白名单内无法真正实现热恢复）：
- 方案 A（在白名单内，先让行为诚实）：`StoragePanel` 在 `status.configured === true` 时禁用恢复并改文案为“仅支持空数据目录/新安装恢复”；但这只是止损，不满足“恢复”目标。
- 方案 B（推荐，超出白名单）：后端提供安全的在线恢复（独占 store 写锁、暂存库、停服/重启），或在 setup 流程中提供“空目录恢复”。
- 方案 C：从设置页移除恢复卡片，明确转到新安装流程，避免必然 409 的死操作。

### P1（必须 BLOCK）

未发现满足 P1 定义、且能给出独立必然因果链的问题；本轮唯一阻塞项按 P0 计。

### P2（不阻塞，供打磨）

1. **Holodex JWT 无法清除**：`ProviderCredentials.tsx:134` 文案说有“清除按钮”，但 JWT 的 `SecretInput`（141-150 行）没有 `clearRequested`/`onClearChange`，`jwtDirty` 又要求非空（55 行），空值无法保存。修法：给 JWT 加清除勾选并提交 `holodex_jwt: ''`，或删掉该句文案。
2. **禁用关键词不去重**：`BannedKeywords.tsx:20-23` 只 trim/filter，重复行会原样保存。修法：`[...new Set(parseKeywords(text))]`，并在文案说明会去重。
3. **PlayerFilter 把任何 GET 错误当成“文档不存在”**：`PlayerFilter.tsx:87-105` + `storage.rs:105-115`（缺文档返回 500）。CAS 能防覆盖，但权限/网络错误也会显示“可新建”。修法：仅在用户显式点“新建（修订号 0）”时显示创建表单，或让后端返回可区分的 404；至少不要把 500 文案当成“尚不存在”。
4. **WarningExempt 目录加载失败会静默清空豁免**：`config.rs:94-97` 失败返回 `[]`；`WarningExempt.tsx:62-90` 会把所有已选项视为缺失，保存时 `entries` 被过滤为空。修法：目录为空且已选非空时禁止保存并提示重载；或后端把目录读取失败作为错误返回。
5. **一个面板保存会丢弃其他 Tab 未保存草稿**：`page.tsx:64-118` 以 `data.secret_revision` 为所有面板 key；任一配置保存后 revision 变化，全部重挂载。修法：全局 dirty 注册 + 保存前确认，或把草稿提升到页面层。
6. **保存成功但刷新失败会被报成“保存失败”**：`shared.tsx:127-145` 把 `await onSaved()` 放在保存 try 内；`config.mutate()` 重验证失败会 reject。修法：把“写入成功”和“刷新失败”分开提示，刷新失败只给 warning。
7. **PlayerFilter 初次加载会抹掉刚输入的内容**：`PlayerFilter.tsx:33-36` 在 `loaded !== data` 时重置 `content`；GET 慢时用户已输入会被清空。修法：加载完成前禁用输入，或用户已输入时不自动重置。
8. **B 站扫码轮询可能并发**：`BiliAccountPanel.tsx:51-80` 用 `setInterval(async)`，单次请求超过 2 秒会叠加。修法：改为递归 `setTimeout`（本次 settle 后再排下一次）或加 in-flight 守卫。
9. **恢复成功后文件 input 值未重置**：`StoragePanel.tsx:191` 只 `setFile(null)`，DOM input 仍保留文件名，重复选择同一文件可能不触发 change。修法：成功后清空 input 的 value/ref。
10. **二维码白底硬编码颜色**：`settings.module.scss:110` `background: #fff`。若白底是扫码必需，建议注释说明为例外；否则改 `var(--semi-color-bg-0)`。
11. **B 站面板文案暴露内部字段名**：`BiliAccountPanel.tsx:157` 直接写 `relaySetupStatus`、`config.json`、`cookies.json`，对最终用户不友好。修法：改为“首次配置与登录凭据”等用户语言。
12. **YouTube Cookie 清除冲突提示被弹窗挡住**：`YoutubeCookies.tsx:120-140` 的 409 错误在 `FormDialog` 打开时显示在页面 banner，用户看不到。修法：把错误放进弹窗内容，或冲突时自动关闭弹窗。
13. **保存队列无超时**：`save-queue.ts:5-14` + `relay.ts:87-109` 的 `apiFetch` 无 AbortController；一个永久挂起的请求会阻塞后续所有保存。修法：给 `relayRequest` 加超时/abort。
14. **config SWR 在 PermissionGate 之外**：`page.tsx:29` 的 `useSWR` 在闸门外，Viewer 虽看不到内容仍会请求 `/config`（RelayView 允许，只返回掩码/标志）。修法：把读取放进受闸门的子组件；或确认这是有意的。
15. **历史未知违规原因会被静默丢弃**：`WarningExempt.tsx:74-79` 只保留 5 个内建 id，若服务端有旧的自定义 id，会显示 dirty 并在保存时删掉。修法：保留未知 id 原样回传，或明确提示不支持。

## 4. 条件模式

- **决策一致性**：已触发。决定 #1（代理可见掩码 + `buildProxyPatch`）成立；#2（JWT 单独提交不带 `expected`）成立；#3（不提交 quality/cookies_file/skip_jwt）成立；#4（storage 字段）成立；#5（invalid_words 缺失以 revision 0 创建）已实现，但存在上述“GET 错误一律当缺失”的 P2。未发现偏离已定决策的 P0/P1。
- **证据真实性**：已触发。关键结论均对照仓库内 Rust 源码（`config.rs`、`mod.rs`、`storage.rs`、`permissions.rs`、`youtube_cookies.rs`、`youtube_data.rs`、`warning_exempt.rs`）核对；未引用外部网站或用户提供的数字。恢复 409 的结论是代码链推导，未启动真实服务复现。

## 5. 未核边界

- 未收到建造者的原始 verify 日志；本轮未跑 `npm`/`cargo`/浏览器/真实后端，未做编译、ESLint、`cargo fmt`、`cargo check`。
- 未连真实 SQLite，未实际执行导出/恢复；P0-1 为源码级因果链，不是运行输出。
- 未实测 `next/image` 对 `data:image/svg+xml;base64` 二维码的渲染（Next 16）。
- 未实测代理 URL 的 IPv6、百分号编码、SOCKS、特殊字符边界。
- 未实测 B 站真实扫码、Niconico 真实校验、YouTube/Cookie 真实网络。
- 未测大文件导出/恢复、浏览器下载与 base64 内存峰值。
- 未测集群/对等节点同步（本次改动未涉及）。
- 未测多标签页同时编辑时的真实竞态，仅按 revision/重挂载链路推导。
