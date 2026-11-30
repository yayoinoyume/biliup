# P3-02 建造者任务书（Phase 3 转播总览 + 首次向导 + 人脸认证/分区/Holodex 弹窗）

## 0. 起点、分支与并行零冲突硬约束
1. **分支准备**：进入仓库后先确认起点严格等于 `6a2953ac5e2d477f43252515e1b656236e265926`（已放行的 `P3-01` 前端底座），并将当前会话分支改名/切换到 `task/phase3/P3-02`。
2. **只推自己分支**：全部提交建立在 `6a2953ac5e2d477f43252515e1b656236e265926` 之上，推送至 `origin/task/phase3/P3-02`；**严禁**碰 `master`（`98370ec7cdfbc12003f945f3d529b3e173b1f9e2`）、`feat/relay-integration`、`task/phase3/P3-00`、`task/phase3/P3-01` 或其他并行任务分支；严禁 `--force`。
3. **Git 署名规范**：Author 与 Committer 邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`（提交前显式设环境变量，提交后 `git log -1 --format=fuller` 核验）。
4. **零新增依赖 & 禁碰共享底座**：本轮为 4 路并行开发，**严禁**修改 `package.json`、`package-lock.json`、`Cargo.*`、`crates/**`、`tauri-app/**`、`app/lib/relay*.ts`、`app/ui/relay/**`、`app/(app)/layout.tsx`、`next.config.*`、`tsconfig.json`、`eslint.config.*`！必须直接复用 `P3-01` 已交付的 `@/app/lib/relay`、`@/app/lib/relay-events`、`@/app/lib/relay-format`、`@/app/ui/relay/{PermissionGate,RelayError,MaskedSecretInput,AreaCatalogPicker,relay.module.scss}` 与 `@/app/ui/shell`（`FormDialog`、`FormSheet`、`SheetFooterBar`）。
5. **硬编码规范**：
   - ESLint 禁令（`eslint.config.mjs`）：**严禁**直接从 `@douyinfe/semi-ui` import `Modal` 或 `SideSheet`，全部弹窗/抽屉一律从 `@/app/ui/shell` 导入 `FormDialog` / `FormSheet`；
   - 静态导出（`output: "export"`）：**严禁**任何 `[id]` 动态路由目录，参数一律走查询串；
   - 零 `any`、零 `@ts-ignore`、零裸 `fetch`（全部请求走 `@/app/lib/relay`），所有文件以 `'use client'` 开头，颜色走 `--semi-color-*` 变量兼容浅色/深色主题；
   - 严禁编造字段名：编写任何字段前请直接查阅本仓库 `app/lib/relay.ts` 精确 TS 类型定义（必要时交叉对照 `crates/biliup-relay/src/webui/api/*.rs` 原文）。

## 1. 改动文件白名单（越界即判违规）
仅允许修改/新建以下路径：
1. `app/(app)/relay/page.tsx`
2. `app/(app)/relay/components/**`（如 `StatusCards.tsx`, `NetworkPanel.tsx`, `StreamList.tsx`, `PriorityCard.tsx`, `PlatformLinks.tsx`, `FaceAuthModal.tsx`, `HolodexLoginModal.tsx`）
3. `app/(app)/relay/setup/page.tsx`
4. `app/(app)/relay/setup/**`（如 `Wizard.tsx`）

## 2. 功能与交互验收要求
1. **转播总览页（`/relay`，`PermissionGate perm="relay.view"`）**：
   - 接入 `useRelayEvents({ enabled: can("relay.view") })` 监听 SSE 实时事件（状态/配置/Holodex 等变化自动触发对应 SWR `mutate`，并在页头展示连接状态徽章）；
   - 首次检测 `/v1/relay/setup-status`：若未初始化配置且用户有 `relay.config` 权限，展示醒目引导横幅跳转 `/relay/setup`；若无 `relay.config` 权限，提示联系管理员初始化；
   - **状态卡片区（`StatusCards`）**：完整呈现 B 站直播间卡片（开播状态/房间号/分区/标题行内编辑/分区行内选择/弹幕指令状态、封禁倒计时与原因、开播 `relayStartStream`/停播 `relayStopStream`/重启 `relayRestartStream`/手动刷新按钮）、YouTube / Twitch / Niconico 三平台监控卡片（开播状态/当前频道/监控开关 `relayToggle*Monitor`/手动刷新 `relayRefresh*`/快捷跳转到 `/relay/manage` 配置裁剪与 HLS 时移/告警临时跳过解除 `relayReleasePriorityWarning`）；
   - **优先频道卡片（`PriorityCard`）**：展示优先频道状态、开关/频道/分区/自动重启配置（仅 `relay.config` 可写，只读对 `relay.view` 可见）与手动刷新（`relayRefreshPriorityChannel`）；
   - **网络速率与推流状态面板（`NetworkPanel`）**：展示 `/v1/relay/network-status` 实时上行码率/帧率/推流状态/缓存进度与 `/v1/relay/deps/status`（ffmpeg/yt-dlp/streamlink 就绪状态）；
   - **直播与预告列表（`StreamList`）**：消费 `relayHolodexStreams`（支持来源筛选/刷新/收藏状态 `relayHolodexAuthStatus`），点击切台时若存在 `suggested_area_id` 直接 `relaySwitchStream`，否则弹出分区选择弹窗（`FormDialog` + 复用 `@/app/ui/relay/AreaCatalogPicker`）选定后再切台；
   - **人脸认证弹窗（`FaceAuthModal`）**：调用 `relayStartStream` 遇到 `requires_face_auth` 时弹出 `FormDialog`，**使用已有依赖 `qrcode.react`（`QRCodeSVG`）根据 `qr_url` 本地渲染二维码**（若未来响应携带 `qr_image` 则优先展示，兼顾兜底链接复制与重新检查按钮）；
   - **Holodex 登录/状态说明弹窗（`HolodexLoginModal`）**：展示 `/v1/relay/holodex/auth/status` 与快速跳转 `/relay/settings` 配置 JWT/API Key；
   - **严格不做**：多节点集群卡片（Phase 5 留白）、QQ 通知（Phase 4 留白）、自动更新（废弃）。
2. **首次配置向导页（`/relay/setup`，`PermissionGate perm="relay.config"`）**：
   - 3 步流畅向导（`Wizard.tsx`）：① B 站账号扫码登录（`relaySetupQrCode` + 2s 轮询 `relaySetupPollLogin` + 房间号核验 `relaySetupBiliRoom`，同时提供「从加密备份恢复」跳转 `/relay/settings` 快捷入口）；② 基础参数（检测间隔、自动封面、YouTube/Holodex API Key、代理等）+ **删除上游面板密码块**，改为清晰提示“后台登录与权限统一由 biliup 宿主账号管理”；③ 频道/分区初始配置（`relayAreaCatalog`、`relayResolveYoutubeChannel`、`relayPreviewSetupFavorites` 预览 Holodex 收藏）并全字段提交 `relaySaveSetupConfig`（避免少传 6 个必填字段触发 422！）。
3. **三级权限严格对齐**：Viewer（仅 `relay.view`）全部只读、不渲染控制/配置写按钮；Operator（`relay.view` + `relay.control`）可开停播/重启/切换/刷新，不渲染配置写与向导入口；Admin（含 `relay.config`）全功能可用。

## 3. 冻结验收命令与自测要求
- 若缺少 `node_modules`，先运行 `timeout 300 npm ci`（严禁改 `package-lock.json`）。
- **冻结验收命令（310 字节，SHA256 `78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d`）**：
```bash
npm run build && npx tsc --noEmit && npx eslint --max-warnings=0 "app/lib/relay*.ts" "app/ui/relay" "app/(app)/relay" && test -f out/relay.html && test -f out/relay/setup.html && test -f out/relay/manage.html && test -f out/relay/settings.html && test -f out/relay/analytics.html && test -f out/relay/logs.html
```
- 必跑自测：
  1. 校验命令长度 310 字节与 SHA256 `78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d`，外层 `timeout 300` 完整跑通（**exit=0**，确保全部 relay 文件 0 error / 0 warning、`tsc --noEmit` 0 error、`npm run build` 导出 6 个非空 HTML）；
  2. 核验 `git status --porcelain` 空、`git diff --check 6a2953ac5e2d477f43252515e1b656236e265926..HEAD` exit=0、`git diff --name-only 6a2953ac5e2d477f43252515e1b656236e265926..HEAD` 全部落入白名单、`git log -1 --format=fuller` noreply 署名合规；
  3. 推送 `timeout 90 git push origin HEAD:refs/heads/task/phase3/P3-02`，并用 `git ls-remote --heads origin master feat/relay-integration task/phase3/P3-01 task/phase3/P3-02` 核对。

## 4. 汇报要求
最终回复直接输出完整施工报告（由编排者归档至 `docs/work/P3-02/report.md`），必含：`HEAD`、`HEAD^1`（须为 `6a2953ac5e2d477f43252515e1b656236e265926`）、`HEAD^{tree}`、`git -c diff.algorithm=myers diff 6a2953ac5e2d477f43252515e1b656236e265926..HEAD | sha256sum`、文件清单与白名单核对、noreply 署名核对、`ls-remote` 核对、功能与权限分级对照清单、冻结验收命令实测输出与耗时、未覆盖边界。
