# P3-04 独立只读审查任务书（r1：Phase 3 转播设置 + 加密备份恢复 + 账号与风控运维）

你是独立只读审查者（**严禁**修改任何仓库文件，**严禁**提交/推送，**严禁**安装依赖或跑重型构建；最终回复正文第一行必须是 `VERDICT: NO_BLOCK` 或 `VERDICT: BLOCK`，由编排者归档至 `docs/work/P3-04/review-r1.md`）。

## 0. 审前/审后双锚点与合规硬核验（统一用 myers 口径）
1. 进入仓库后执行 `git fetch origin task/phase3/P3-04 && git checkout --detach 7d8841b9cbbc5723dcd7710d5abe91ff7d503891`；审前与审后各核验一次以下全部指纹，必须严格一致：
   - `HEAD == 7d8841b9cbbc5723dcd7710d5abe91ff7d503891`
   - `HEAD^1 == 6a2953ac5e2d477f43252515e1b656236e265926`（单提交，直连已放行 P3-01 底座）
   - `git rev-parse HEAD^{tree} == 3510da86d48e906ef44991e785e03a5e3508f6ff`
   - `git -c diff.algorithm=myers diff 6a2953ac5e2d477f43252515e1b656236e265926..7d8841b9cbbc5723dcd7710d5abe91ff7d503891 | sha256sum == 24d39adfb00e21e43555649b7ec3244a8a180d74b28af5bc27bb18b07eb3d313`
   - `git status --porcelain` 空；`git diff --check 6a2953ac5e2d477f43252515e1b656236e265926..7d8841b9cbbc5723dcd7710d5abe91ff7d503891` exit=0
2. 白名单与零越界核验：
   - `git diff --name-only 6a2953ac5e2d477f43252515e1b656236e265926..7d8841b9cbbc5723dcd7710d5abe91ff7d503891` 仅包含 18 个文件，且**100%**位于 `app/(app)/relay/settings/**`：
     `AntiCollision.tsx`, `ApiKeysPanel.tsx`, `BannedKeywords.tsx`, `BaseSettings.tsx`, `BiliAccountPanel.tsx`, `NiconicoSession.tsx`, `PlatformSettings.tsx`, `PlayerFilter.tsx`, `ProviderCredentials.tsx`, `ProxySettings.tsx`, `StoragePanel.tsx`, `WarningExempt.tsx`, `YoutubeCookies.tsx`, `config-expected.ts`, `page.tsx`, `save-queue.ts`, `settings.module.scss`, `shared.tsx`。
   - 零改动 `package.json`、`package-lock.json`、`Cargo.*`、`crates/**`、`tauri-app/**`、`app/lib/relay*.ts`、`app/ui/relay/**`、`app/(app)/layout.tsx`、`next.config.*`、`tsconfig.json`、`eslint.config.*`。
3. Git 署名与远端分支核验：
   - Author 与 Committer 邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`；
   - `git ls-remote --heads origin master feat/relay-integration task/phase3/P3-01 task/phase3/P3-04` 确认 `master=98370ec7cdfbc12003f945f3d529b3e173b1f9e2`、`feat/relay-integration=2a23793f3ea6d7121e8c6f007addc471f810fa3f`、`task/phase3/P3-01=6a2953ac5e2d477f43252515e1b656236e265926`、`task/phase3/P3-04=7d8841b9cbbc5723dcd7710d5abe91ff7d503891`。

## 1. 五大专项精审清单（必对照仓库内 Rust 后端与 `app/lib/relay.ts` 源码给出文件:行号实证）

### 专项 1：配置读写、`config-expected.ts`、乐观锁与代理掩码（最高优先级）
对照 `crates/biliup-relay/src/webui/api/config.rs`（`config_form_values`、`resolve_proxy_input`、写键清单）、`crates/biliup-relay/src/webui/api/mod.rs`（`validate_edit_preconditions`）及 `app/lib/relay.ts` 逐项核验：
1. `config-expected.ts` 的全部 38 个写键、`expectedConfigValues` 构造逻辑，是否**100%**与后端 `config_form_values` 对齐？是否存在任何非法键（如 `youtube_enable_monitor` / `enable_twitch_monitor` / `holodex_jwt` / 未知字段）进入 `expected` 导致 400 `EDIT_INVALID`？
2. 各类字段的类型、空值、默认值、数组/布尔/数字序列化（特别是 `expected` 中的旧值字符串或原始值格式）是否与后端 `validate_edit_preconditions` 的严格比对逻辑完全一致？（重点排查数字/布尔/空串/数组格式化差异导致必然 409 或 400！）
3. `ProxySettings.tsx` 的 `proxyPasswordSpan` / `buildProxyPatch` 与后端 `resolve_proxy_input` 是否精确匹配？（保留旧密码、修改密码、清空代理、修改主机/端口但保留旧密码、含特殊字符 URL、IPv6/无密码 URL 等边界情形。）
4. `BaseSettings.tsx`、`PlatformSettings.tsx`、`ProviderCredentials.tsx` 的保存逻辑：是否只提交修改过的字段？`expected_secret_revision` 在保存后是否正确刷新，且连续两次保存不会因旧 `secret_revision` 误报 409？
5. 核验建造者实现决定 #1（代理用可见掩码输入 + `buildProxyPatch`）、#2（`holodex_jwt` 单独提交不带 `expected`）、#3（未提交 `youtube.quality` / `youtube_cookies_file` / `holodex_skip_jwt_verify`）是否准确无副作用。

### 专项 2：串行保存队列、并发 409 冲突与状态一致性
审查 `save-queue.ts`、`shared.tsx`、`page.tsx`：
1. `save-queue.ts` 模块级串行队列在某个请求失败/reject 时，后续队列能否正常继续执行而不会永久卡死？组件卸载/Tab 切换时是否存在竞态覆盖或过期闭包？
2. 遇到 HTTP 409 `RelayApiError` 时，是否能稳定识别并展示清晰中文冲突提示 + 「重新加载配置」按钮？点击重新加载后，各子面板（通过 `secret_revision` 或其他 key/effect）能否真正丢弃脏草稿并重置为服务端最新配置？（注意：若别人改了非密钥字段，`secret_revision` **不会**变化！重点排查“仅非密钥字段冲突时点击重新加载能否重置表单状态”！）

### 专项 3：密钥池、YouTube 凭据、Niconico 会话、B 站账号面板
对照后端 `crates/biliup-relay/src/webui/api/` 对应路由源码与 `app/lib/relay.ts` 逐项核验：
1. `ApiKeysPanel.tsx`：`relayYoutubeKeys` 字段映射、配额进度条（防除零/NaN/负值）、`resets_at` 用 `formatIsoDateTime`、YouTube API Key 新增/更新/清除逻辑与后端键名及格式一致。
2. `YoutubeCookies.tsx`：状态展示、Netscape 文本导入与清除均严格携带 `expected_revision`；409 冲突提示与重载；清除有 `FormDialog` 二次确认。
3. `NiconicoSession.tsx`：状态展示（含 unavailable 等全部枚举）、一键强制校验（`relayCheckNiconicoSession`）、会话值更新与清除使用共享密文输入组件及 `relaySecretPatch`；核查后端权限要求（`control` vs `config`）下无越权/误报。
4. `BiliAccountPanel.tsx`：`relaySetupStatus` / `relaySetupLoginStatus` / `relaySetupBiliRoom` 展示，扫码登录（`relaySetupQrCode` + 2s 轮询 `relaySetupPollLogin`）是否有完善的 timer/abort 清理（切换 Tab、关闭弹窗、卸载组件、重复点生成二维码不泄漏并行轮询）、过期/取消/成功终态处理，以及与宿主 `biliup` 账号区别的清晰说明。

### 专项 4：风控与过滤规则（`BannedKeywords` / `PlayerFilter` / `AntiCollision` / `WarningExempt`）
对照后端 `crates/biliup-relay/src/webui/api/` 对应处理器核验：
1. `BannedKeywords.tsx`：读取与保存格式（换行/去重/空行）、`expected` 只带改动键且与后端完全一致。
2. `PlayerFilter.tsx`：重点核验建造者实现决定 #5——当 `invalid_words.txt` 不存在时后端 GET 实际返回什么状态码/错误体？前端“GET 失败即允许以 `expected_revision: 0` 创建”是否会把真实网络错误/权限错误误判为“文档不存在”从而导致误覆盖风险？保存时 `expected_revision` 与 409 处理是否严密？
3. `AntiCollision.tsx` 与 `WarningExempt.tsx`：对照后端读取与校验逻辑，核验增删名单、5 个内建违规原因标识、低风险开关依赖、频道身份标识符格式、写回配置键名与序列化格式是否与后端 100% 一致。

### 专项 5：加密存储、备份恢复与架构/安全红线
对照 `crates/biliup-relay/src/webui/api/storage.rs` 与任务书红线逐项核验：
1. `StoragePanel.tsx`：核验实现决定 #4（`relayStorageStatus` 实有字段）；导出加密备份严格校验口令长度 ≥ 12 位，下载后正确释放 ObjectURL；恢复备份严格校验文件大小 ≤ 32MiB（`RELAY_MAX_RESTORE_BYTES`）、使用 `fileToBase64`、经 `FormDialog` 二次确认、校验恢复口令非空、恢复成功后妥善刷新页面状态且不残留敏感口令在内存/表单。
2. 架构与安全红线全局扫描（全部 18 个文件）：
   - 全部组件首行 `'use client'`；
   - **零**直接从 `@douyinfe/semi-ui` import `Modal` 或 `SideSheet`（弹窗/抽屉一律从 `@/app/ui/shell` 导入）；
   - **零**裸 `fetch`、**零** `any`、**零** `@ts-ignore` / `@ts-expect-error` / `eslint-disable` 绕过；
   - **零**动态路由目录；**零**敏感凭据写进 `console.log` / `localStorage` / URL 查询串；
   - 页面顶层有 `PermissionGate perm="relay.config"`；样式颜色走 `--semi-color-*` 变量；
   - 严格**未包含**集群节点（Phase 5）、公开状态页（Phase 4）、QQ 通知（Phase 4）、面板密码与自动更新（废弃）。

## 2. 严重度分级与输出格式
- **P0（必须 BLOCK）**：会导致请求必然 400/404/409/500、数据损坏/误覆盖、密钥/备份安全漏洞、白名单/禁令违规、或核心设置功能根本不可用的缺陷；
- **P1（必须 BLOCK）**：明显逻辑缺陷（如重新加载不重置非密钥表单、轮询泄漏、缺失关键交互保护/错误吞掉）；
- **P2（不阻塞，记录供后续打磨）**：轻量 UX/样式/文案/代码组织优化建议。
- 仅当 `P0 == 0 && P1 == 0` 且全部双锚点/白名单/禁令核验通过时，输出 `VERDICT: NO_BLOCK`；否则输出 `VERDICT: BLOCK` 并给出精确 `文件:行号`、复现推理与最小修复方案。
- 输出末尾列出“未核边界”（例如未连真实后端与浏览器实测）。
