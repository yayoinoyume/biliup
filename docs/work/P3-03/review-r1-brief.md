# P3-03 独立只读审查任务书（r1：Phase 3 频道与分区管理 + 画面裁剪 + HLS 时移缓存）

你是独立只读审查者（**严禁**修改任何仓库文件，**严禁**提交/推送，**严禁**安装依赖或跑重型构建；最终回复正文第一行必须是 `VERDICT: NO_BLOCK` 或 `VERDICT: BLOCK`，由编排者归档至 `docs/work/P3-03/review-r1.md`）。

## 0. 审前/审后双锚点与合规硬核验（统一用 myers 口径）
1. 进入仓库后执行 `git fetch origin task/phase3/P3-03 && git checkout --detach 588a752c66c36026225e6c7204d8c8f98a5172db`；审前与审后各核验一次以下全部指纹，必须严格一致：
   - `HEAD == 588a752c66c36026225e6c7204d8c8f98a5172db`
   - `HEAD^1 == 6a2953ac5e2d477f43252515e1b656236e265926`（单提交，直连已放行 P3-01 底座）
   - `git rev-parse HEAD^{tree} == f7b076358cb0f4624460c9032a23ab8e552b83d6`
   - `git -c diff.algorithm=myers diff 6a2953ac5e2d477f43252515e1b656236e265926..588a752c66c36026225e6c7204d8c8f98a5172db | sha256sum == b4983546e65d35cddfad55f4e9963454bb9c6ea43591de281d5a3030da0d1578`
   - `git status --porcelain` 空；`git diff --check 6a2953ac5e2d477f43252515e1b656236e265926..588a752c66c36026225e6c7204d8c8f98a5172db` exit=0
2. 白名单与零越界核验：
   - `git diff --name-only 6a2953ac5e2d477f43252515e1b656236e265926..588a752c66c36026225e6c7204d8c8f98a5172db` 仅包含 10 个文件，100% 位于 `app/(app)/relay/manage/**`：
     `page.tsx`, `ChannelsPanel.tsx`, `AreasPanel.tsx`, `CropPanel.tsx`, `CropModal.tsx`, `HlsCacheEditor.tsx`, `YoutubeResolver.tsx`, `ConfirmDialog.tsx`, `form-values.ts`, `manage.module.scss`。
   - 零改动 `package.json`、`package-lock.json`、`Cargo.*`、`crates/**`、`tauri-app/**`、`app/lib/relay*.ts`、`app/ui/relay/**`、`app/(app)/layout.tsx`、`next.config.*`、`tsconfig.json`、`eslint.config.*`。
3. Git 署名与远端分支核验：
   - Author 与 Committer 邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`；
   - `git ls-remote --heads origin master feat/relay-integration task/phase3/P3-01 task/phase3/P3-03` 确认 `master=98370ec7cdfbc12003f945f3d529b3e173b1f9e2`、`feat/relay-integration=2a23793f3ea6d7121e8c6f007addc471f810fa3f`、`task/phase3/P3-01=6a2953ac5e2d477f43252515e1b656236e265926`、`task/phase3/P3-03=588a752c66c36026225e6c7204d8c8f98a5172db`。

## 1. 五大专项精审清单（必对照仓库内 Rust 后端与 `app/lib/relay.ts` 源码给出文件:行号实证）

### 专项 1：频道管理、分区管理与 YouTube 解析契约对齐（最高优先级）
对照 `crates/biliup-relay/src/webui/api/*.rs`、`crates/biliup-cli/src/server/api/relay.rs` 及 `app/lib/relay.ts` 逐项核验：
1. **分区管理（`AreasPanel.tsx`）**：`relayManageAreas` / `relayAddArea` / `relayUpdateAreaManage` / `relayDeleteArea` 的请求体字段、必填校验（ID/名称/关键词/别名分割与空值处理）、编辑与删除逻辑是否 100% 匹配后端？「从官方分区目录导入」（复用 `AreaCatalogPicker`）是否正确回填 ID/名称且不覆盖已有有效字段或导致状态错乱？
2. **频道管理（`ChannelsPanel.tsx`）**：`relayManageChannels` / `relayAddChannel` / `relayUpdateChannelManage` / `relayDeleteChannel` 全部 8 个字段（名称、YouTube/Twitch/Niconico ID、`niconico_name`、别名、Riot PUUID 等）序列化、空字符串 vs undefined、编辑态禁止改名语义是否严格匹配后端？
3. **YouTube 解析（`YoutubeResolver.tsx`）**：调用 `relayResolveYoutubeChannel` 的入参与返回解包、名称推断逻辑、异常输入/请求失败时的错误处理与防重复触发。

### 专项 2：画面裁剪配置与坐标换算精度（`CropPanel.tsx` / `CropModal.tsx`，最高优先级）
对照后端 crop API 与 `app/lib/relay.ts`：
1. **数据流与抓帧**：按平台（`youtube` / `twitch` / `niconico`）读取 `relayGetCrop`；快速切换平台时是否有竞态保护避免旧平台数据覆盖新平台？YouTube/Twitch 调用 `relayCaptureCropFrame` 消费解包后的 `data:image` URL；Niconico 本地静帧（`FileReader`）是否有文件类型/大小/错误兜底保护？
2. **坐标换算与边界钳制**：可视化框选（`PointerEvent`）与源图原始像素（`naturalWidth`/`naturalHeight` vs 渲染盒宽高）换算公式、`rectBetween`/`clampRect` 是否严密精确？
   - 检查：渲染宽/高为 0 时是否会除零产生 `NaN`？
   - 检查：手动修改 `x/y/width/height` 输入框与框选联动是否一致、会否越出源图边界？
   - 检查：关闭裁剪（`enabled: false`）与开启裁剪（`enabled: true`）传给 `relayUpdateCrop` 的 payload 是否严格满足后端校验（比如开启时宽高必须 > 0、坐标合法）？
3. **保存后重启**：保存成功后的「重启转播立即生效」（`relayRestartStream`）是否仅对具备 `relay.control` 权限的用户展示？

### 专项 3：HLS 时移缓存配置（`HlsCacheEditor.tsx`）
对照后端 ffmpeg-cache API 与 `app/lib/relay.ts`：
1. 按平台读取 `relayGetFfmpegCache`，切换平台时表单状态是否同步重置且无跨平台竞态；
2. 延迟秒数是否严格校验为整数 `1..=60`（拦截小数、0、负数、>60、非数字/空值）再调用 `relayUpdateFfmpegCache`？保存成功与失败反馈是否清晰？

### 专项 4：Tab 查询串路由、确认弹窗与三级权限严格核验
1. **查询串直达（`page.tsx`）**：`?tab=channels|areas|crop&platform=youtube|twitch|niconico` 在 Next.js 静态导出（`output: "export"`）下的读取、`Suspense` 边界、非法/缺失参数回退以及切换 Tab/平台更新 URL 时是否无死循环或状态失步；
2. **二次确认（`ConfirmDialog.tsx`）**：是否基于 `@/app/ui/shell` 的 `FormDialog`、提交中禁用确认按钮防双击重发；
3. **三级权限逐按钮核验**（对照 `crates/biliup-cli/src/server/infrastructure/permissions.rs`）：
   - Viewer（仅 `relay.view`）：可浏览列表、裁剪配置与缓存延迟，**绝不渲染**增删改/导入/解析/抓帧/保存/重启任何写或控制按钮；
   - Operator（`relay.view` + `relay.control`）：仅额外可执行「抓取当前画面」「重启转播」，**绝不渲染**增删改/导入/解析/保存裁剪/保存缓存按钮；
   - Admin（`+ relay.config`）：可执行全部增删改与配置保存（其中抓帧与重启仍需 `relay.control`，核对 `Admin` 是否含 `relay.control` 或代码是否单独判 `can('relay.control')`）。

### 专项 5：架构与安全红线全局扫描（全部 10 文件）
- 全部 TSX 首行 `'use client'`；
- **零**直接从 `@douyinfe/semi-ui` import `Modal` 或 `SideSheet`；
- **零**裸 `fetch`、**零** `any`、**零** `@ts-ignore` / `@ts-expect-error` / `eslint-disable` 绕过；
- **零**动态路由目录；颜色变量全走 `--semi-color-*`。

## 2. 严重度分级与输出格式
- **P0（必须 BLOCK）**：必然触发请求 400/404/422/500、坐标换算产出 NaN/越界导致裁剪不可用或后端拒收、权限漏锁越权、白名单/禁令违规；
- **P1（必须 BLOCK）**：明显逻辑缺陷（如切换平台竞态覆盖、HLS 非法延迟放行、删除/保存状态不同步、URL 查询串交互损坏）；
- **P2（不阻塞，记录供后续打磨）**：轻量 UX/样式/文案/代码组织优化建议。
- 仅当 `P0 == 0 && P1 == 0` 且全部双锚点/白名单/禁令核验通过时，输出 `VERDICT: NO_BLOCK`；否则输出 `VERDICT: BLOCK` 并给出精确 `文件:行号`、复现推理与最小修复方案。
- 输出末尾列出“未核边界”。
