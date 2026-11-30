# P3-05 独立只读审查任务书（r1：Phase 3 推流统计与开播日历 uPlot + 实时日志 + .gitignore 放行）

你是独立只读审查者（**严禁**修改任何仓库文件，**严禁**提交/推送，**严禁**安装依赖或跑重型构建；最终回复正文第一行必须是 `VERDICT: NO_BLOCK` 或 `VERDICT: BLOCK`，由编排者归档至 `docs/work/P3-05/review-r1.md`）。

## 0. 审前/审后双锚点与合规硬核验（统一用 myers 口径）
1. 进入仓库后执行 `git fetch origin task/phase3/P3-05 && git checkout --detach 5e041ccea3793ac33218d1f5292fa1db1568b459`；审前与审后各核验一次以下全部指纹，必须严格一致：
   - `HEAD == 5e041ccea3793ac33218d1f5292fa1db1568b459`
   - `HEAD^1 == 6a2953ac5e2d477f43252515e1b656236e265926`（单提交，直连已放行 P3-01 底座）
   - `git rev-parse HEAD^{tree} == 0c08c00deea24f8942c058621d26bdeab3c16340`
   - `git -c diff.algorithm=myers diff 6a2953ac5e2d477f43252515e1b656236e265926..5e041ccea3793ac33218d1f5292fa1db1568b459 | sha256sum == 000d2a053b3aaf68b09142abcf50056ff8f798341ecf3366412ef2ce5ee675e2`
   - `git status --porcelain` 空；`git diff --check 6a2953ac5e2d477f43252515e1b656236e265926..5e041ccea3793ac33218d1f5292fa1db1568b459` exit=0
2. 白名单与零越界核验：
   - `git diff --name-only 6a2953ac5e2d477f43252515e1b656236e265926..5e041ccea3793ac33218d1f5292fa1db1568b459` 仅包含 17 个文件：`.gitignore`、`app/(app)/relay/analytics/{page.tsx,useHistory.ts,Kpi.tsx,Strip.tsx,Hours.tsx,Plot.tsx,Audience.tsx,Quality.tsx,Reliability.tsx,Calendar.tsx,Nodes.tsx,Events.tsx,SessionDetail.tsx,analytics.module.scss}`、`app/(app)/relay/logs/{page.tsx,logs.module.scss}`（注：建造者报告正文笔误写了 16 条，以实际 17 文件为准）。
   - `.gitignore` **仅限**在 `!/app/(app)/runtime/logs/` 旁新增 1 行 `!/app/(app)/relay/logs/`；验证 `git check-ignore -v app/(app)/relay/logs/page.tsx` 与 `git check-ignore -v app/(app)/relay/logs/logs.module.scss` 均无输出且 exit=1。
   - 零改动 `package.json`、`package-lock.json`、`Cargo.*`、`crates/**`、`tauri-app/**`、`app/lib/relay*.ts`、`app/ui/relay/**`、`app/(app)/layout.tsx`、`next.config.*`、`tsconfig.json`、`eslint.config.*`。
3. Git 署名与远端分支核验：
   - Author 与 Committer 邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`；
   - `git ls-remote --heads origin master feat/relay-integration task/phase3/P3-01 task/phase3/P3-05` 确认 `master=98370ec7cdfbc12003f945f3d529b3e173b1f9e2`、`feat/relay-integration=2a23793f3ea6d7121e8c6f007addc471f810fa3f`、`task/phase3/P3-01=6a2953ac5e2d477f43252515e1b656236e265926`、`task/phase3/P3-05=5e041ccea3793ac33218d1f5292fa1db1568b459`。

## 1. 五大专项精审清单（必对照仓库内 Rust 后端与 `app/lib/relay.ts` 源码给出文件:行号实证）

### 专项 1：5 个 history 端点契约、ETag/304、并发闸与 413 降级（最高优先级）
对照 `crates/biliup-relay/src/webui/api/history.rs`、`crates/biliup-relay/src/history/query.rs` 及 `app/lib/relay.ts` 逐项核验：
1. **查询参数与时间单位**：`from`/`to`/`bucket`/`max_points`/`platform`/`channel`/`cursor`/`limit` 的键名与单位（Unix 秒 vs 毫秒、DatePicker 边界、7d/30d/90d 分桶映射）是否 100% 匹配后端反序列化结构体？
2. **ETag + 304 复用**：`useHistory.ts` 中 `If-None-Match` 是否严格绑定查询条件？切换时间范围/平台/频道/选中日期时，是否存在误用旧查询 ETag 或旧数据的 bug？收到 304 时是否真不清空旧数据且正确结束 loading/清除过期 error？
3. **2 槽位并发闸 `historySlot()`**：请求抛出异常、取消或 304/413/429 时，是否 100% 在 `finally` 释放槽位，绝无永久死锁或槽位泄漏？
4. **413 过大降级 & 429 限流**：`statsError.status === 413` 点击「采样点减半重试」是否确实触发新请求（不被 ETag/缓存吞掉）、下限保护是否合理；429 或其它网络错误是否有清晰错误呈现？
5. **重点核查建造者两项决策**：
   - 决策 1：核实 `crates/biliup-relay/src/webui/api/history.rs` 的 `clean` 接口是否确实不接收保留天数参数；核实清理弹窗（展示当前保留天数并说明需在设置页调整）是否安全清晰且无误导；
   - 决策 2：核实 `crates/biliup-relay/src/history/query.rs` 的 `calendar[].day` 实际序列化类型（Unix 秒整数 vs 字符串），以及 `Calendar.tsx` 对 number/string 的兼容解析与点击某日收窄场次/事件查询时的时区/日界线计算是否正确（严防本地时区与 UTC 偏移导致差 1 天或漏掉当天场次！）。

### 专项 2：uPlot 图表生命周期、空数据健壮性与弹窗竞态（`Plot.tsx` / `Audience.tsx` / `Quality.tsx` / `SessionDetail.tsx`）
1. 对照后端 `/history/stats` 返回的 `ts` 与 `series.{mean,min,max}` 结构：检查列长度对齐、空数组、全 null、单点、容器宽度为 0 时是否会让 uPlot 抛异常或白屏；
2. `ResizeObserver`、`MutationObserver`（监听 `theme-mode` 重绘深浅色）及 `uPlot.destroy()` 在依赖变更与组件卸载时是否 100% 释放，绝无实例叠加或监听器泄漏；
3. `SessionDetail.tsx`：切换不同场次或快速关闭弹窗时，是否有请求序号/abort 守卫防止旧场次 `stats` 覆盖新场次？弹窗是否走 `@/app/ui/shell` 的 `FormDialog`？

### 专项 3：其余统计面板、游标翻页与权限分级（`Kpi` / `Strip` / `Hours` / `Reliability` / `Nodes` / `Events` / `page.tsx`）
1. `Kpi.tsx` 环比 `prev_kpis`：是否存在除以 0、`NaN`、`Infinity` 或 null/undefined 展示异常？
2. `Strip.tsx` / `Hours.tsx` / `Reliability.tsx` / `Nodes.tsx`：字段名是否与后端真实返回逐一对齐（含 `per_node`、`coverage`、`partial_nodes`、`missing_nodes`、`clamped_to_days`）？
3. `Events.tsx` 与场次列表的 `next_cursor` 游标翻页：切换筛选条件/点击日历日期/点击刷新时，是否正确重置旧分页与 cursor？连续点击「加载更多」是否防并发重复追加？
4. 权限分级：`PermissionGate perm="relay.view"` 包住整页；「清理历史统计」卡片与二次确认弹窗严格仅在 `can("relay.control")` 时渲染。

### 专项 4：实时日志页（`app/(app)/relay/logs/page.tsx`）
1. 5 秒轮询（含 `queueMicrotask` 首拉）、暂停/恢复开关、手动刷新、卸载 cleanup 是否严密无定时器泄漏或并发竞态（旧响应覆盖新响应）；
2. 级别解析正则与多选过滤、关键词搜索、语义着色；
3. 清屏锚点 + 「恢复全部」逻辑、复制可见（`navigator.clipboard.writeText` 失败兜底 + 2s 状态复位 timer 卸载清理）、自动滚底开关与 2000 行渲染上限提示。

### 专项 5：架构、样式与红线全局扫描（全部 17 文件）
- 全部 TSX 组件首行 `'use client'`；
- **零**直接从 `@douyinfe/semi-ui` import `Modal` 或 `SideSheet`；
- **零**裸 `fetch`、**零** `any`、**零** `@ts-ignore` / `@ts-expect-error` / `eslint-disable` 绕过；
- **零**动态路由目录；颜色变量走 `--semi-color-*`；无敏感凭据写进日志/存储。

## 2. 严重度分级与输出格式
- **P0（必须 BLOCK）**：必然触发请求 400/422/500、并发闸永久死锁、uPlot/页面崩溃、字段名与后端不匹配导致核心数据永不显示、权限漏锁、白名单/禁令违规；
- **P1（必须 BLOCK）**：明显逻辑缺陷（如 ETag/304 串查询、日历时区差 1 天、弹窗/分页竞态、定时器/Observer 泄漏、清屏/复制明显故障）；
- **P2（不阻塞，记录供后续打磨）**：轻量 UX/样式/文案/代码组织优化建议。
- 仅当 `P0 == 0 && P1 == 0` 且全部双锚点/白名单/禁令核验通过时，输出 `VERDICT: NO_BLOCK`；否则输出 `VERDICT: BLOCK` 并给出精确 `文件:行号`、复现推理与最小修复方案。
- 输出末尾列出“未核边界”。
