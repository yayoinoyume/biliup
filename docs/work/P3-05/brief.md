# P3-05 建造者任务书（Phase 3 推流统计与开播日历（uPlot）+ 实时日志 + `.gitignore` 放行）

## 0. 起点、分支与并行零冲突硬约束
1. **分支准备**：进入仓库后先确认起点严格等于 `6a2953ac5e2d477f43252515e1b656236e265926`（已放行的 `P3-01` 前端底座），并将当前会话分支改名/切换到 `task/phase3/P3-05`。
2. **只推自己分支**：全部提交建立在 `6a2953ac5e2d477f43252515e1b656236e265926` 之上，推送至 `origin/task/phase3/P3-05`；**严禁**碰 `master`（`98370ec7cdfbc12003f945f3d529b3e173b1f9e2`）、`feat/relay-integration`、`task/phase3/P3-00`、`task/phase3/P3-01` 或其他并行任务分支；严禁 `--force`。
3. **Git 署名规范**：Author 与 Committer 邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`（提交前显式设环境变量，提交后 `git log -1 --format=fuller` 核验）。
4. **零新增依赖 & 禁碰共享底座**：本轮为 4 路并行开发，**严禁**修改 `package.json`、`package-lock.json`、`Cargo.*`、`crates/**`、`tauri-app/**`、`app/lib/relay*.ts`、`app/ui/relay/**`、`app/(app)/layout.tsx`、`next.config.*`、`tsconfig.json`、`eslint.config.*`！必须直接复用 `P3-01` 已交付的 `@/app/lib/relay`、`@/app/lib/relay-events`、`@/app/lib/relay-format`、`@/app/ui/relay/{PermissionGate,RelayError,MaskedSecretInput,AreaCatalogPicker,relay.module.scss}` 与 `@/app/ui/shell`（`FormDialog`、`FormSheet`、`SheetFooterBar`）。
5. **硬编码规范**：
   - ESLint 禁令（`eslint.config.mjs`）：**严禁**直接从 `@douyinfe/semi-ui` import `Modal` 或 `SideSheet`，全部弹窗/抽屉一律从 `@/app/ui/shell` 导入 `FormDialog` / `FormSheet`；
   - 静态导出（`output: "export"`）：**严禁**任何 `[id]` 动态路由目录，参数一律走查询串；
   - 零 `any`、零 `@ts-ignore`、零裸 `fetch`（全部请求走 `@/app/lib/relay`），所有文件以 `'use client'` 开头，颜色走 `--semi-color-*` 变量兼容浅色/深色主题；
   - 严禁编造字段名：编写任何字段前请直接查阅本仓库 `app/lib/relay.ts` 精确 TS 类型定义（必要时交叉对照 `crates/biliup-relay/src/webui/api/*.rs` 原文）。

## 1. 改动文件白名单（越界即判违规）
仅允许修改/新建以下路径：
1. `app/(app)/relay/analytics/page.tsx`
2. `app/(app)/relay/analytics/**`（如 `useHistory.ts`, `Kpi.tsx`, `Strip.tsx`, `Hours.tsx`, `Audience.tsx`, `Quality.tsx`, `Reliability.tsx`, `Calendar.tsx`, `Nodes.tsx`, `Events.tsx`, `SessionDetail.tsx`）
3. `app/(app)/relay/logs/page.tsx`
4. `app/(app)/relay/logs/**`（如需拆分子组件）
5. `.gitignore`（**仅限**在 `!/app/(app)/runtime/logs/` 旁新增 1 行 `!/app/(app)/relay/logs/`，确保 `app/(app)/relay/logs/**` 不再被 `logs/` 规则忽略）

## 2. 功能与交互验收要求
1. **`.gitignore` 放行修复**：
   - 检查 `.gitignore:57-59`，在 `!/app/(app)/runtime/logs/` 旁补 1 行 `!/app/(app)/relay/logs/`，并验证 `git check-ignore app/(app)/relay/logs/page.tsx` 无输出（不再需要 `git add -f`）。
2. **推流统计与开播日历页（`/relay/analytics`，`PermissionGate perm="relay.view"`）**：
   - `useHistory.ts`：接通 `relayHistoryStatus`、`relayHistorySummary`、`relayHistoryStats`、`relayHistorySessions`、`relayHistoryEvents`；实现时间范围筛选（如 7d/30d/90d/自定义）、平台/频道筛选、ETag + `If-None-Match` 304 复用旧数据不重解析、请求节流（避免同时并发超过 2 个重型统计请求触发后端槽位限制）、413 统计结果过大友好降级提示、自动刷新开关；
   - 全部可视化与面板模块：
     - `Kpi.tsx`：汇总指标与环比 `prev_kpis` 涨跌展示；
     - `Strip.tsx` & `Hours.tsx`：在线状态分布条与每日/每小时推流时长；
     - `Audience.tsx` & `Quality.tsx`：使用已有依赖 `uplot` 绘制观众数与码率/帧率质量趋势图（对齐 `/history/stats` 的 `ts` 与 `series.{mean,min,max}` 列布局，监听容器尺寸变化 `ResizeObserver` 并在 unmount 时彻底 `destroy()` 防泄漏，同时兼容浅色/深色主题配色）；
     - `Reliability.tsx`：断流/可靠性统计与原因分类；
     - `Calendar.tsx`：自绘开播日历视图（基于 `summary.calendar`，点击日期联动查看当日场次）；
     - `Nodes.tsx`：展示 `per_node` / `coverage` / `partial_nodes` 统计覆盖信息；
     - `Events.tsx` & `SessionDetail.tsx`：场次与事件列表（严格支持 `next_cursor` 游标翻页加载更多），点击场次弹出 `FormDialog` 展示完整详情与该场次 `stats` 曲线；
   - **历史清理（`relayHistoryClean`）**：仅当 `can("relay.control")` 时显示「清理历史统计」按钮，带二次确认 `FormDialog`（支持按保留天数清理）。
3. **实时日志页（`/relay/logs`，`PermissionGate perm="relay.view"`）**：
   - 严格按后端契约：`setInterval` 每 5 秒轮询 `relayLogs()` 整份快照（组件卸载清除定时器，支持手动立即刷新与「暂停轮询」开关）；
   - 客户端按行解析日志级别（`ERROR` / `WARN` / `INFO` / `DEBUG`），提供多选级别过滤、关键词搜索、按级别语义着色、前端「清屏」（记录当前清屏截断点仅隐藏历史行，提供恢复全部按钮）、一键复制可见日志、自动滚动到底部开关与总行数/筛选行数计数。

## 3. 冻结验收命令与自测要求
- 若缺少 `node_modules`，先运行 `timeout 300 npm ci`（严禁改 `package-lock.json`）。
- **冻结验收命令（310 字节，SHA256 `78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d`）**：
```bash
npm run build && npx tsc --noEmit && npx eslint --max-warnings=0 "app/lib/relay*.ts" "app/ui/relay" "app/(app)/relay" && test -f out/relay.html && test -f out/relay/setup.html && test -f out/relay/manage.html && test -f out/relay/settings.html && test -f out/relay/analytics.html && test -f out/relay/logs.html
```
- 必跑自测：
  1. 校验命令长度 310 字节与 SHA256 `78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d`，外层 `timeout 300` 完整跑通（**exit=0**，确保全部 relay 文件 0 error / 0 warning、`tsc --noEmit` 0 error、`npm run build` 导出 6 个非空 HTML）；
  2. 核验 `git status --porcelain` 空、`git diff --check 6a2953ac5e2d477f43252515e1b656236e265926..HEAD` exit=0、`git diff --name-only 6a2953ac5e2d477f43252515e1b656236e265926..HEAD` 全部落入白名单、`git log -1 --format=fuller` noreply 署名合规；
  3. 推送 `timeout 90 git push origin HEAD:refs/heads/task/phase3/P3-05`，并用 `git ls-remote --heads origin master feat/relay-integration task/phase3/P3-01 task/phase3/P3-05` 核对。

## 4. 汇报要求
最终回复直接输出完整施工报告（由编排者归档至 `docs/work/P3-05/report.md`），必含：`HEAD`、`HEAD^1`（须为 `6a2953ac5e2d477f43252515e1b656236e265926`）、`HEAD^{tree}`、`git -c diff.algorithm=myers diff 6a2953ac5e2d477f43252515e1b656236e265926..HEAD | sha256sum`、文件清单与白名单核对、noreply 署名核对、`ls-remote` 核对、功能与权限分级对照清单、冻结验收命令实测输出与耗时、未覆盖边界。
