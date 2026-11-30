# P3-03 建造者任务书（Phase 3 频道与分区管理 + 画面裁剪/HLS 时移缓存弹窗）

## 0. 起点、分支与并行零冲突硬约束
1. **分支准备**：进入仓库后先确认起点严格等于 `6a2953ac5e2d477f43252515e1b656236e265926`（已放行的 `P3-01` 前端底座），并将当前会话分支改名/切换到 `task/phase3/P3-03`。
2. **只推自己分支**：全部提交建立在 `6a2953ac5e2d477f43252515e1b656236e265926` 之上，推送至 `origin/task/phase3/P3-03`；**严禁**碰 `master`（`98370ec7cdfbc12003f945f3d529b3e173b1f9e2`）、`feat/relay-integration`、`task/phase3/P3-00`、`task/phase3/P3-01` 或其他并行任务分支；严禁 `--force`。
3. **Git 署名规范**：Author 与 Committer 邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`（提交前显式设环境变量，提交后 `git log -1 --format=fuller` 核验）。
4. **零新增依赖 & 禁碰共享底座**：本轮为 4 路并行开发，**严禁**修改 `package.json`、`package-lock.json`、`Cargo.*`、`crates/**`、`tauri-app/**`、`app/lib/relay*.ts`、`app/ui/relay/**`、`app/(app)/layout.tsx`、`next.config.*`、`tsconfig.json`、`eslint.config.*`！必须直接复用 `P3-01` 已交付的 `@/app/lib/relay`、`@/app/lib/relay-events`、`@/app/lib/relay-format`、`@/app/ui/relay/{PermissionGate,RelayError,MaskedSecretInput,AreaCatalogPicker,relay.module.scss}` 与 `@/app/ui/shell`（`FormDialog`、`FormSheet`、`SheetFooterBar`）。
5. **硬编码规范**：
   - ESLint 禁令（`eslint.config.mjs`）：**严禁**直接从 `@douyinfe/semi-ui` import `Modal` 或 `SideSheet`，全部弹窗/抽屉一律从 `@/app/ui/shell` 导入 `FormDialog` / `FormSheet`；
   - 静态导出（`output: "export"`）：**严禁**任何 `[id]` 动态路由目录，参数一律走查询串；
   - 零 `any`、零 `@ts-ignore`、零裸 `fetch`（全部请求走 `@/app/lib/relay`），所有文件以 `'use client'` 开头，颜色走 `--semi-color-*` 变量兼容浅色/深色主题；
   - 严禁编造字段名：编写任何字段前请直接查阅本仓库 `app/lib/relay.ts` 精确 TS 类型定义（必要时交叉对照 `crates/biliup-relay/src/webui/api/*.rs` 原文）。

## 1. 改动文件白名单（越界即判违规）
仅允许修改/新建以下路径：
1. `app/(app)/relay/manage/page.tsx`
2. `app/(app)/relay/manage/**`（如 `AreasPanel.tsx`, `ChannelsPanel.tsx`, `CropModal.tsx`, `HlsCacheEditor.tsx`, `YoutubeResolver.tsx`）

## 2. 功能与交互验收要求
1. **频道与分区管理主页（`/relay/manage`，`PermissionGate perm="relay.view"`）**：
   - 采用清晰 Tabs 组织「频道管理」「分区管理」「画面裁剪与时移缓存」三大工作区，并支持 URL 查询串（如 `?tab=crop&platform=youtube`）直达（严禁动态路由目录！）。
2. **分区管理（`AreasPanel.tsx`）**：
   - 消费 `relayManageAreas` 展示全部自定义分区（ID、名称、标题关键词、别名），支持搜索过滤；
   - 具备 `relay.config` 时提供新增（`relayAddArea`）、编辑（`relayUpdateAreaManage`）、删除（`relayDeleteArea`，带二次确认 `FormDialog`）以及「从官方分区目录快速导入」（复用 `@/app/ui/relay/AreaCatalogPicker` 回填官方分区 ID/名称）。
3. **频道管理（`ChannelsPanel.tsx` + `YoutubeResolver.tsx`）**：
   - 消费 `relayManageChannels` 展示全部频道（名称、YouTube/Twitch/Niconico 频道 ID、`niconico_name`、别名、Riot PUUID 等）；
   - 具备 `relay.config` 时提供新增（`relayAddChannel`）、编辑（`relayUpdateChannelManage`）、删除（`relayDeleteChannel`，带确认弹窗）；
   - 内嵌 `YoutubeResolver`：输入 YouTube Handle / 频道链接 / `@handle`，调用 `relayResolveYoutubeChannel` 自动解析填充 `channel_id` 与频道名。
4. **画面裁剪配置（`CropModal.tsx`）**：
   - 支持按平台（`youtube` / `twitch` / `niconico`）读取当前裁剪配置（`relayGetCrop`）；
   - YouTube / Twitch 支持调用 `relayCaptureCropFrame` 实时抓帧（直接复用 `relay.ts` 解包后的 `data:image` URL，需要 `relay.control` 权限），Niconico 无后端抓帧则提供本地静帧图片选择预览；
   - 在预览图上支持可视化框选或精确输入**抓帧原始像素坐标**（`x`/`y`/`width`/`height` 与源尺寸换算精确、边界钳制合法），支持开关启用裁剪、调用 `relayUpdateCrop`（需 `relay.config`）保存，保存后可选一键调用 `relayRestartStream`（需 `relay.control`）立即生效；弹窗一律使用 `@/app/ui/shell` 的 `FormDialog`。
5. **HLS 时移缓存配置（`HlsCacheEditor.tsx`）**：
   - 按平台读取 `relayGetFfmpegCache` 展示启用状态与延迟秒数；
   - 具备 `relay.config` 时支持编辑开关与延迟（严格校验整数 `1..=60` 秒），调用 `relayUpdateFfmpegCache` 保存并给清晰成功/错误反馈。
6. **三级权限对齐**：Viewer 只读查看；Operator 可触发抓帧/重启预览；Admin（`relay.config`）可执行所有增删改写。

## 3. 冻结验收命令与自测要求
- 若缺少 `node_modules`，先运行 `timeout 300 npm ci`（严禁改 `package-lock.json`）。
- **冻结验收命令（310 字节，SHA256 `78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d`）**：
```bash
npm run build && npx tsc --noEmit && npx eslint --max-warnings=0 "app/lib/relay*.ts" "app/ui/relay" "app/(app)/relay" && test -f out/relay.html && test -f out/relay/setup.html && test -f out/relay/manage.html && test -f out/relay/settings.html && test -f out/relay/analytics.html && test -f out/relay/logs.html
```
- 必跑自测：
  1. 校验命令长度 310 字节与 SHA256 `78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d`，外层 `timeout 300` 完整跑通（**exit=0**，确保全部 relay 文件 0 error / 0 warning、`tsc --noEmit` 0 error、`npm run build` 导出 6 个非空 HTML）；
  2. 核验 `git status --porcelain` 空、`git diff --check 6a2953ac5e2d477f43252515e1b656236e265926..HEAD` exit=0、`git diff --name-only 6a2953ac5e2d477f43252515e1b656236e265926..HEAD` 全部落入白名单、`git log -1 --format=fuller` noreply 署名合规；
  3. 推送 `timeout 90 git push origin HEAD:refs/heads/task/phase3/P3-03`，并用 `git ls-remote --heads origin master feat/relay-integration task/phase3/P3-01 task/phase3/P3-03` 核对。

## 4. 汇报要求
最终回复直接输出完整施工报告（由编排者归档至 `docs/work/P3-03/report.md`），必含：`HEAD`、`HEAD^1`（须为 `6a2953ac5e2d477f43252515e1b656236e265926`）、`HEAD^{tree}`、`git -c diff.algorithm=myers diff 6a2953ac5e2d477f43252515e1b656236e265926..HEAD | sha256sum`、文件清单与白名单核对、noreply 署名核对、`ls-remote` 核对、功能与权限分级对照清单、冻结验收命令实测输出与耗时、未覆盖边界。
