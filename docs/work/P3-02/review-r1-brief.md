# P3-02 独立只读审查任务书（r1：Phase 3 转播总览 + 人脸认证 + 首次配置向导）

你是独立只读审查者（**严禁**修改任何仓库文件，**严禁**提交/推送，**严禁**安装依赖或跑重型构建；最终回复正文第一行必须是 `VERDICT: NO_BLOCK` 或 `VERDICT: BLOCK`，由编排者归档至 `docs/work/P3-02/review-r1.md`）。

## 0. 审前/审后双锚点与合规硬核验（统一用 myers 口径）
1. 进入仓库后执行 `git fetch origin task/phase3/P3-02 && git checkout --detach 0667984f9d6469da4799feb9c85581f95ba6b2aa`；审前与审后各核验一次以下全部指纹，必须严格一致：
   - `HEAD == 0667984f9d6469da4799feb9c85581f95ba6b2aa`
   - `HEAD^1 == 6a2953ac5e2d477f43252515e1b656236e265926`（单提交，直连已放行 P3-01 底座）
   - `git rev-parse HEAD^{tree} == ca9b510dfe8f11ed53737c2a246401aa3aff528b`
   - `git -c diff.algorithm=myers diff 6a2953ac5e2d477f43252515e1b656236e265926..0667984f9d6469da4799feb9c85581f95ba6b2aa | sha256sum == 8a2000a36031d3f18ff315afbbc3f0e8782229eafc2861a93e65386ee186bbed`
   - `git status --porcelain` 空；`git diff --check 6a2953ac5e2d477f43252515e1b656236e265926..0667984f9d6469da4799feb9c85581f95ba6b2aa` exit=0
2. 白名单与零越界核验：
   - `git diff --name-only 6a2953ac5e2d477f43252515e1b656236e265926..0667984f9d6469da4799feb9c85581f95ba6b2aa` 仅包含 12 个文件：`app/(app)/relay/page.tsx`、`app/(app)/relay/setup/{page.tsx,Wizard.tsx}`、`app/(app)/relay/components/{FaceAuthModal.tsx,HolodexLoginModal.tsx,NetworkPanel.tsx,PriorityCard.tsx,StatusCards.tsx,StreamList.tsx,keys.ts,relay-overview.module.scss,ui.tsx}`。
   - 零改动 `package.json`、`package-lock.json`、`Cargo.*`、`crates/**`、`tauri-app/**`、`app/lib/relay*.ts`、`app/ui/relay/**`、`app/(app)/layout.tsx`、`next.config.*`、`tsconfig.json`、`eslint.config.*`。
3. Git 署名与远端分支核验：
   - Author 与 Committer 邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`；
   - `git ls-remote --heads origin master feat/relay-integration task/phase3/P3-01 task/phase3/P3-02` 确认 `master=98370ec7cdfbc12003f945f3d529b3e173b1f9e2`、`feat/relay-integration=2a23793f3ea6d7121e8c6f007addc471f810fa3f`、`task/phase3/P3-01=6a2953ac5e2d477f43252515e1b656236e265926`、`task/phase3/P3-02=0667984f9d6469da4799feb9c85581f95ba6b2aa`。

## 1. 五大专项精审清单（必对照仓库内 Rust 后端与 `app/lib/relay.ts` 源码给出文件:行号实证）

### 专项 1：总览页 SSE 事件流、SWR 键映射与响应信封处理（`page.tsx` / `keys.ts` / `NetworkPanel.tsx`）
对照 `app/lib/relay-events.ts`、`app/lib/relay.ts`、`crates/biliup-relay/src/events.rs` 与 `crates/biliup-relay/src/webui/api/*.rs`：
1. SSE 事件名到 SWR key 的映射（`keys.ts`）是否完整准确？`useRelayEvents` 是否只在具备 `relay.view` 权限时启用？连接状态徽章 4 态（connecting/open/reconnecting/offline）是否正确？
2. 首次初始化检测（`relaySetupStatus`）：`needs_setup=true` 时，有 `relay.config` 展示跳 `/relay/setup` 横幅，无 `relay.config` 仅提示联系管理员；
3. HTTP 200 + `success: false` 的端点（`/status`、`/holodex/streams` 等）以及 `/network-status`、`/deps/status` 的字段路径、空值与错误态展示是否严密准确？

### 专项 2：控制操作、行内编辑、优先频道乐观锁与切台（`StatusCards.tsx` / `PriorityCard.tsx` / `StreamList.tsx`，最高优先级）
1. **B 站卡片**：开播（含 `requires_face_auth` 分支）、停播、重启、标题行内编辑、分区行内选择（复用 `AreaCatalogPicker`）、封禁倒计时（**必查** `lock_till` 是 Unix 秒还是毫秒、定时器卸载清理与归零收敛）；
2. **三平台卡片**：监控开关（`relayToggle*Monitor`）、手动刷新（`relayRefresh*`）、跳 `/relay/manage`、告警临时跳过解除（`relayReleasePriorityWarning`）参数是否逐字对齐后端；
3. **优先频道 `PriorityCard.tsx`（极高危点）**：调用 `relayUpdatePriorityChannel` 时构造的 `expected` 基线与提交字段，**必须逐行对照** `crates/biliup-relay/src/webui/api/config.rs`（`update_priority_channel` / `validate_edit_preconditions`）核验键名、类型、409 冲突处理，绝不能必然触发 400 `EDIT_INVALID` 或误报 409！
4. **直播与预告 `StreamList.tsx`**：来源筛选、刷新、收藏状态；有 `suggested_area_id` 直切 vs 无建议弹 `FormDialog` + `AreaCatalogPicker` 选定后切台；`relaySwitchStream` 传参（含 Twitch/Niconico 识别与 `external_link`）逐行对照后端 `switch_stream` 核验。

### 专项 3：人脸认证弹窗与 Holodex 弹窗（`FaceAuthModal.tsx` / `HolodexLoginModal.tsx`）
1. `relayStartStream` 返回 `requires_face_auth` 时弹出 `FormDialog`，用 `qrcode.react`（`QRCodeSVG`）渲染 `qr_url`（核查 `qr_url` 为空或非法时的保护、链接复制 `clipboard` 兜底、点击「重新检查」重调开播是否闭环无状态残留）；
2. `HolodexLoginModal.tsx` 状态展示与跳 `/relay/settings` 入口是否清晰无误。

### 专项 4：首次配置向导 `/relay/setup`（`setup/page.tsx` / `setup/Wizard.tsx`，最高优先级）
逐行对照 `crates/biliup-relay/src/webui/api/setup.rs`（`SetupConfigRequest` 全部字段与校验规则）及 `app/lib/relay.ts`：
1. **防 422 必查**：`relaySaveSetupConfig` 提交的请求体是否包含后端所需的全部必填字段、类型/空串/可选值处理是否 100% 对齐，绝不触发 422 或 400？
2. **第 1 步扫码轮询**：`relaySetupQrCode` + 2 秒轮询 `relaySetupPollLogin` + `relaySetupBiliRoom` 预填房间号；严查轮询定时器在登录成功、过期失败、切步、组件卸载时是否 100% 清理、是否存在旧轮询竞态？是否提供「从加密备份恢复」跳 `/relay/settings` 入口？
3. **第 2 步基础参数与安全替换**：确认上游面板密码块已彻底删除并替换为“宿主账号统一管理”提示；密钥/代理输入是否复用 `MaskedSecretInput`？是否处理好敏感输入不泄露进日志/URL？
4. **第 3 步初始频道/分区/收藏预览**：`relayAreaCatalog`、`relayResolveYoutubeChannel`、`relayPreviewSetupFavorites` 的字段读取、空态与错误处理；`needs_setup=false` 重跑时的警告提示是否清晰安全。

### 专项 5：三级权限严格核验与红线全局扫描（全部 12 文件）
1. **三级权限逐点核验**：
   - Viewer（仅 `relay.view`）：所有卡片与列表只读，绝不渲染开停播/重启/标题分区编辑/监控开关/平台刷新/切台/告警解除/优先频道写与刷新/向导入口；访问 `/relay/setup` 命中 `PermissionGate perm="relay.config"`；
   - Operator（`relay.view` + `relay.control`）：可执行控制类操作，绝不渲染优先频道配置写入口与首次向导入口；
   - Admin（`+ relay.config`）：全功能可用。
2. **架构与安全红线**：
   - 全部 TSX 首行 `'use client'`；
   - **零**直接从 `@douyinfe/semi-ui` import `Modal` 或 `SideSheet`；
   - **零**裸 `fetch`、**零** `any`、**零** `@ts-ignore` / `@ts-expect-error` / `eslint-disable` 绕过；
   - **零**动态路由目录；颜色变量走 `--semi-color-*`；
   - 严格**未包含**多节点集群卡片（Phase 5）、QQ 通知（Phase 4）、自动更新（废弃）。

## 2. 严重度分级与输出格式
- **P0（必须 BLOCK）**：会导致请求必然 400/404/409/422/500、核心交互（开停播/人脸认证/切台/优先频道保存/向导保存）不可用、权限漏锁越权、白名单/禁令违规；
- **P1（必须 BLOCK）**：明显逻辑缺陷（如扫码轮询泄漏/竞态、封禁倒计时单位错误、错误响应吞掉、关键边界崩坏）；
- **P2（不阻塞，记录供后续打磨）**：轻量 UX/样式/文案/代码组织优化建议。
- 仅当 `P0 == 0 && P1 == 0` 且全部双锚点/白名单/禁令核验通过时，输出 `VERDICT: NO_BLOCK`；否则输出 `VERDICT: BLOCK` 并给出精确 `文件:行号`、复现推理与最小修复方案。
- 输出末尾列出“未核边界”。
