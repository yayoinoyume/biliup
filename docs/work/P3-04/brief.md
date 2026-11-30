# P3-04 建造者任务书（Phase 3 转播设置 + 加密备份恢复 + 账号与风控运维）

## 0. 起点、分支与并行零冲突硬约束
1. **分支准备**：进入仓库后先确认起点严格等于 `6a2953ac5e2d477f43252515e1b656236e265926`（已放行的 `P3-01` 前端底座），并将当前会话分支改名/切换到 `task/phase3/P3-04`。
2. **只推自己分支**：全部提交建立在 `6a2953ac5e2d477f43252515e1b656236e265926` 之上，推送至 `origin/task/phase3/P3-04`；**严禁**碰 `master`（`98370ec7cdfbc12003f945f3d529b3e173b1f9e2`）、`feat/relay-integration`、`task/phase3/P3-00`、`task/phase3/P3-01` 或其他并行任务分支；严禁 `--force`。
3. **Git 署名规范**：Author 与 Committer 邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`（提交前显式设环境变量，提交后 `git log -1 --format=fuller` 核验）。
4. **零新增依赖 & 禁碰共享底座**：本轮为 4 路并行开发，**严禁**修改 `package.json`、`package-lock.json`、`Cargo.*`、`crates/**`、`tauri-app/**`、`app/lib/relay*.ts`、`app/ui/relay/**`、`app/(app)/layout.tsx`、`next.config.*`、`tsconfig.json`、`eslint.config.*`！必须直接复用 `P3-01` 已交付的 `@/app/lib/relay`、`@/app/lib/relay-events`、`@/app/lib/relay-format`、`@/app/ui/relay/{PermissionGate,RelayError,MaskedSecretInput,AreaCatalogPicker,relay.module.scss}` 与 `@/app/ui/shell`（`FormDialog`、`FormSheet`、`SheetFooterBar`）。
5. **硬编码规范**：
   - ESLint 禁令（`eslint.config.mjs`）：**严禁**直接从 `@douyinfe/semi-ui` import `Modal` 或 `SideSheet`，全部弹窗/抽屉一律从 `@/app/ui/shell` 导入 `FormDialog` / `FormSheet`；
   - 静态导出（`output: "export"`）：**严禁**任何 `[id]` 动态路由目录，参数一律走查询串；
   - 零 `any`、零 `@ts-ignore`、零裸 `fetch`（全部请求走 `@/app/lib/relay`），所有文件以 `'use client'` 开头，颜色走 `--semi-color-*` 变量兼容浅色/深色主题；
   - 严禁编造字段名：编写任何字段前请直接查阅本仓库 `app/lib/relay.ts` 精确 TS 类型定义（必要时交叉对照 `crates/biliup-relay/src/webui/api/*.rs` 原文）。

## 1. 改动文件白名单（越界即判违规）
仅允许修改/新建以下路径：
1. `app/(app)/relay/settings/page.tsx`
2. `app/(app)/relay/settings/**`（如 `BaseSettings.tsx`, `PlatformSettings.tsx`, `ApiKeysPanel.tsx`, `StoragePanel.tsx`, `YoutubeCookies.tsx`, `NiconicoSession.tsx`, `BannedKeywords.tsx`, `WarningExempt.tsx`, `AntiCollision.tsx`, `PlayerFilter.tsx`, `BiliAccountPanel.tsx`）

## 2. 功能与交互验收要求
1. **页面总览与权限（`/relay/settings`，`PermissionGate perm="relay.config"`）**：
   - 使用清晰的分栏 Tabs 或分组卡片组织：基础设置、平台与代理、YouTube 密钥池与 Cookie、Niconico 会话与 B 站账号、风控与过滤规则、加密存储与备份恢复；
   - **严格不做**：集群节点配置（Phase 5）、公开状态页配置（Phase 4）、QQ 通知（Phase 4）、面板密码与自动更新（废弃）。
2. **配置读写与乐观锁防冲突（`BaseSettings` / `PlatformSettings` / `AntiCollision` / `WarningExempt`）**：
   - 读取 `relayGetConfig`（裸对象）初始化表单，记录 `secret_revision`；
   - **极其关键（防 400 `EDIT_INVALID`）**：调用 `relayUpdateConfig` 保存时，严格对照 `crates/biliup-relay/src/webui/api/config.rs` 的 `config_form_values` 支持键清单，**只提交修改过的字段** + 对应合法旧值进 `expected` + `expected_secret_revision`（严禁把 `youtube_enable_monitor`/`enable_twitch_monitor` 等不在 `config_form_values` 的写键放进 `expected`！）；
   - 敏感密钥与代理（API Keys、Holodex JWT、代理含密码等）一律复用 `MaskedSecretInput` + `relaySecretPatch`（留空保留原值、勾选清除走 `clear_*`、掩码代理用 `keep_*`）；
   - 串行化保存队列防并发 409，遇到 409 `RelayApiError` 时给出明确中文冲突提示与「重新加载配置」按钮。
3. **加密存储与备份恢复（`StoragePanel.tsx`）**：
   - 展示 `relayStorageStatus`（加密状态、文档清单、修订信息）；
   - 导出加密备份：口令输入强校验长度 ≥ 12 位，调用 `relayStorageBackup` 拿到 `Blob` 后触发浏览器文件下载（自动释放 ObjectURL）；
   - 恢复加密备份：本地文件选择强校验 ≤ 32MiB（使用 `RELAY_MAX_RESTORE_BYTES` 与 `fileToBase64`），二次确认弹窗（`FormDialog`）后调用 `relayStorageRestore`（JSON+base64），恢复成功后提示并刷新配置状态。
4. **账号与密钥池运维**：
   - `ApiKeysPanel.tsx`：消费 `relayYoutubeKeys` 展示多 Key 池配额仪表、剩余额度、状态与重置时间（准确用 `formatIsoDateTime`）；
   - `YoutubeCookies.tsx`：消费 `relayYoutubeCookieStatus` / `relayImportYoutubeCookies` / `relayClearYoutubeCookies`，严格携带 `expected_revision` 并处理 409 冲突；
   - `NiconicoSession.tsx`：消费 `relayNiconicoSessionStatus` 展示会话三态，提供一键强制校验（`relayCheckNiconicoSession`）；
   - `BiliAccountPanel.tsx`：展示 B 站转播账号登录态（`relaySetupBiliRoom` / `relaySetupStatus`），支持在设置页直接扫码重新登录更新加密 B 站凭据（`relaySetupQrCode` + `relaySetupPollLogin`），并清晰说明与 `biliup` 宿主账号的区别。
5. **风控与内容过滤**：
   - `BannedKeywords.tsx`：读写 `relayBannedKeywords` / `relayUpdateBannedKeywords`；
   - `WarningExempt.tsx` & `AntiCollision.tsx`：基于 `relayManageChannels` 可搜索选择/增删防撞车名单与违规可续播豁免频道并写回 `/config`；
   - `PlayerFilter.tsx`：读写 `relayGetPlayerFilter` / `relaySavePlayerFilter`，严格带 `expected_revision` 与 409 提示。

## 3. 冻结验收命令与自测要求
- 若缺少 `node_modules`，先运行 `timeout 300 npm ci`（严禁改 `package-lock.json`）。
- **冻结验收命令（310 字节，SHA256 `78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d`）**：
```bash
npm run build && npx tsc --noEmit && npx eslint --max-warnings=0 "app/lib/relay*.ts" "app/ui/relay" "app/(app)/relay" && test -f out/relay.html && test -f out/relay/setup.html && test -f out/relay/manage.html && test -f out/relay/settings.html && test -f out/relay/analytics.html && test -f out/relay/logs.html
```
- 必跑自测：
  1. 校验命令长度 310 字节与 SHA256 `78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d`，外层 `timeout 300` 完整跑通（**exit=0**，确保全部 relay 文件 0 error / 0 warning、`tsc --noEmit` 0 error、`npm run build` 导出 6 个非空 HTML）；
  2. 核验 `git status --porcelain` 空、`git diff --check 6a2953ac5e2d477f43252515e1b656236e265926..HEAD` exit=0、`git diff --name-only 6a2953ac5e2d477f43252515e1b656236e265926..HEAD` 全部落入白名单、`git log -1 --format=fuller` noreply 署名合规；
  3. 推送 `timeout 90 git push origin HEAD:refs/heads/task/phase3/P3-04`，并用 `git ls-remote --heads origin master feat/relay-integration task/phase3/P3-01 task/phase3/P3-04` 核对。

## 4. 汇报要求
最终回复直接输出完整施工报告（由编排者归档至 `docs/work/P3-04/report.md`），必含：`HEAD`、`HEAD^1`（须为 `6a2953ac5e2d477f43252515e1b656236e265926`）、`HEAD^{tree}`、`git -c diff.algorithm=myers diff 6a2953ac5e2d477f43252515e1b656236e265926..HEAD | sha256sum`、文件清单与白名单核对、noreply 署名核对、`ls-remote` 核对、功能与权限分级对照清单、冻结验收命令实测输出与耗时、未覆盖边界。
