## 施工报告 P3-05

**状态：已完成并推送。** 冻结验收命令 exit=0（9 秒），工作树干净，16 个文件全在白名单内。

---

### 1. 提交与引用

| 项 | 值 |
|---|---|
| 分支 | `task/phase3/P3-05`（原会话分支 `session/f7a916a5` 改名） |
| HEAD | `5e041ccea3793ac33218d1f5292fa1db1568b459` |
| HEAD^1 | `6a2953ac5e2d477f43252515e1b656236e265926` ✅ 等于放行底座 |
| HEAD^{tree} | `0c08c00deea24f8942c058621d26bdeab3c16340` |
| `git -c diff.algorithm=myers diff 6a2953a..HEAD \| sha256sum` | `000d2a053b3aaf68b09142abcf50056ff8f798341ecf3366412ef2ce5ee675e2` |
| 变更规模 | 17 files changed, 2534 insertions(+), 83 deletions(-) |

### 2. 文件清单与白名单核对

`git diff --name-only 6a2953a..HEAD`（16 条，逐条落在白名单）：

```
.gitignore                                   ← 白名单 3
app/(app)/relay/analytics/page.tsx           ← 白名单 1（改写）
app/(app)/relay/analytics/useHistory.ts      ← 白名单 2
app/(app)/relay/analytics/Kpi.tsx            ← 白名单 2
app/(app)/relay/analytics/Strip.tsx          ← 白名单 2
app/(app)/relay/analytics/Hours.tsx          ← 白名单 2
app/(app)/relay/analytics/Plot.tsx           ← 白名单 2（uPlot 封装）
app/(app)/relay/analytics/Audience.tsx       ← 白名单 2
app/(app)/relay/analytics/Quality.tsx        ← 白名单 2
app/(app)/relay/analytics/Reliability.tsx    ← 白名单 2
app/(app)/relay/analytics/Calendar.tsx       ← 白名单 2
app/(app)/relay/analytics/Nodes.tsx          ← 白名单 2
app/(app)/relay/analytics/Events.tsx         ← 白名单 2
app/(app)/relay/analytics/SessionDetail.tsx  ← 白名单 2
app/(app)/relay/analytics/analytics.module.scss ← 白名单 2
app/(app)/relay/logs/page.tsx                ← 白名单 3（改写）
app/(app)/relay/logs/logs.module.scss        ← 白名单 4
```

- `git status --porcelain` → 0 行
- `git diff --check 6a2953a..HEAD` → exit=0
- 未改 `package.json`/`package-lock.json`/`Cargo.*`/`crates/**`/`tauri-app/**`/`app/lib/relay*.ts`/`app/ui/relay/**`/`layout.tsx`/`next.config.*`/`tsconfig.json`/`eslint.config.*`

### 3. `.gitignore` 放行

```
57: logs/
58: !/app/(app)/runtime/logs/
59: !/app/(app)/relay/logs/      ← 新增 1 行
```

验证：新建 `app/(app)/relay/logs/_probe.tsx` 后 `git check-ignore -v …` **无输出、exit=1**（未被忽略）；提交后对 `app/(app)/relay/logs/logs.module.scss` 再测仍 exit=1 → 不再需要 `git add -f`。

### 4. 署名核对

```
Author:     yayoinoyume <111715843+yayoinoyume@users.noreply.github.com>
Committer:  yayoinoyume <111715843+yayoinoyume@users.noreply.github.com>
```

Author 与 Committer 邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`（提交前置环境变量，未依赖全局配置）。

### 5. 远端核对

```
2a23793f3ea6d7121e8c6f007addc471f810fa3f  refs/heads/feat/relay-integration   （未动）
98370ec7cdfbc12003f945f3d529b3e173b1f9e2  refs/heads/master                   （未动）
6a2953ac5e2d477f43252515e1b656236e265926  refs/heads/task/phase3/P3-01        （未动）
5e041ccea3793ac33218d1f5292fa1db1568b459  refs/heads/task/phase3/P3-05        （本次）
```

推送命令：`timeout 90 git push origin HEAD:refs/heads/task/phase3/P3-05` → `* [new branch]`，无 force。只推了自己的分支。

### 6. 功能与权限分级对照

**权限分级**

| 权限点 | 范围 |
|---|---|
| `relay.view` | 整页内容（`PermissionGate perm="relay.view"` 包住 analytics 全部数据区与 logs 视图） |
| `relay.control` | 仅「清理历史统计」入口 + 清理弹窗（`useMe().can('relay.control')` 判定，无权限时该卡完全不渲染） |
| `relay.config` | 未使用 |

**推流统计页 `/relay/analytics`**

| 要求 | 落实位置 |
|---|---|
| 接通 5 个 history 端点 | `useHistory.ts`：status/summary/stats 走 `useConditional`；sessions/events 走 `usePagedHistory` |
| 7d/30d/90d/自定义 | `page.tsx` 的 `Select` + `DatePicker type="dateRange"`；分桶 7d→hour、30d→6h、90d→day |
| 平台/频道筛选 | `platform`/`channel` 进查询串 |
| ETag + If-None-Match、304 保留旧数据 | `useConditional` 的 `notModified` 分支不清空 `data`；ETag 与端点绑定、跨查询复用由服务端 hash 判定 |
| 请求节流 ≤2 | `historySlot()` 模块级闸，与后端 `QUERIES = Semaphore::new(2)` 对齐 |
| 413 降级 | `statsError.status === 413` → Banner + 「采样点减半重试」（下限 60） |
| 自动刷新开关 | 60 秒推进 `to`；`reloadAll` 避免同一次点击打两轮请求 |
| Kpi + prev_kpis 环比 | `Kpi.tsx`：10 项，涨跌方向按指标好坏染色 |
| Strip / Hours | `Strip.tsx`（每桶状态色 + 图例）、`Hours.tsx`（CSS 柱 + 峰值标注） |
| Audience / Quality（uPlot） | `Plot.tsx` + `Audience.tsx` + `Quality.tsx`；读 `series.{mean,min,max}`，`ResizeObserver` 随宽、卸载 `destroy()+disconnect()`，颜色现读 `--semi-*`，`theme-mode` MutationObserver 触发重绘 |
| Reliability | `Reliability.tsx`：clean/planned/counted_failures + `reasons` 分类 |
| Calendar 联动 | `Calendar.tsx`：91 天自绘网格，点击把场次/事件查询收窄到当天，Tag 可清 |
| Nodes | `Nodes.tsx`：per_node 表 + coverage.from / per_node / partial_before + partial_nodes + missing_nodes + clamped_to_days |
| Events 游标翻页 | `Events.tsx`：`next_cursor` 驱动「加载更多」，无 cursor 显示「已经到底了」 |
| 场次详情 | `SessionDetail.tsx`：`FormDialog`（footer=null），拉该场 `stats` 画观众与质量曲线 |
| 清理历史 | 二次确认 `FormDialog` + `Toast` 结果；见下方 decisions |

**实时日志页 `/relay/logs`**

| 要求 | 落实位置 |
|---|---|
| 5 秒轮询整份快照 | `setInterval(tick, 5000)`，首次拉取放微任务；`paused` 时清定时器 |
| 卸载清除 | effect cleanup `closed = true; clearInterval` |
| 手动刷新 / 暂停开关 | 页头「立即刷新」、`Switch`（checked = !paused） |
| 按行解析级别 | `LEVEL_PATTERN = /(^|\s)(TRACE\|DEBUG\|INFO\|WARN\|ERROR)\b/`，认不出按 INFO |
| 多选级别过滤 / 关键词 | `Checkbox` × 4 + `Input` 搜索 |
| 语义着色 | ERROR 危险色、WARN 警告色、INFO 正文色、DEBUG 次要色 |
| 清屏 + 恢复全部 | 记录截断点「最后一行原文」，下次快照 `lastIndexOf` 重定位；「恢复全部」清空锚点 |
| 复制可见 | `navigator.clipboard.writeText`，按钮 2 秒显示「已复制」 |
| 自动滚底开关 / 行数计数 | `Switch` + 总行数 / 筛选行数 / 渲染上限提示 |

### 7. 冻结验收（实测）

命令长度 **310 字节**，SHA256 **`78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d`**（与任务书一致，逐字节比对通过）。

最近一次完整执行：

```
exit=0 seconds=9
（日志尾部）
npm notice run 'tsc' --noEmit
npm notice run my-app@0.1.0 npx
npm notice run 'eslint' --max-warnings=0 app/lib/relay*.ts app/ui/relay app/(app)/relay
```

- `npm run build`：成功，`/relay` 六页全部 `○ (Static)`
- `npx tsc --noEmit`：0 error
- `npx eslint --max-warnings=0 "app/lib/relay*.ts" "app/ui/relay" "app/(app)/relay"`：0 error / 0 warning
- 6 个 HTML 非空：`relay.html 36671`、`setup 37176`、`manage 37223`、`settings 37227`、`analytics 38017`、`logs 37536` 字节

前置：`node_modules` 缺失，已跑 `timeout 300 npm ci`（exit=0；4 个 postinstall 被 npm 的 allowScripts 拦截，与历史记录一致，未改 lock）。

### 8. decisions（需编排者裁决）

1. **「按保留天数清理」与后端契约冲突。** `POST /v1/relay/history/clean` 在 `crates/biliup-relay/src/webui/api/history.rs:663` 是 `pub async fn clean() -> Response`——**无请求体、无保留天数参数**；路由在 `crates/biliup-cli/src/server/api/relay.rs:155`；前端 `relayHistoryClean()` 也固定发 `{}` 且在白名单外不可改。我的实现：二次确认弹窗展示 `status.retention.{raw_days,rollup_days,event_days}`，明确写「清理接口不接受保留天数参数，如需只保留最近 N 天请到设置页调低保留天数」。若验收必须出现输入框，需要后端先支持参数，属扩范围，未做。
2. **`relay.ts` 契约类型 bug。** `RelayHistorySummary.calendar[].day` 声明为 `string`，后端实际发 Unix 秒整数（`crates/biliup-relay/src/history/query.rs:2157` 的 `{"day": day}`，`day` 来自 `Vec<(i64,i64,i64)>`）。`app/lib/relay.ts` 不在我的白名单，我按运行时实际类型做了兼容读取（number 与 `YYYY-MM-DD` 都认）；建议后续单开任务修契约类型。
3. **日志首拉放 `queueMicrotask`**：React 19 的 `react-hooks/set-state-in-effect`（eslint-config-next 16 已启用，`--max-warnings=0`）禁止 effect 体内同步触发 setState。轮询本体仍是 `setInterval`，仅首次拉取延后一个微任务。

### 9. 未覆盖边界（未验证，不要当已验证）

- **没有运行中的后端**：304/413/429 三个分支、`calendar` 实际字段类型、单个场次 stats 的实际返回，都只有静态代码正确性，没有真实网络证据。
- **uPlot 深色主题重绘**：只在代码路径上接了 `theme-mode` 观察者，没在真浏览器里切主题看效果。
- **自动刷新会重置列表**：60 秒推进 `to` 会让 sessions/events 的 key 变化，已加载的分页被清掉；未做「只刷新汇总保留列表」的拆分。
- **清屏锚点在重复行下有歧义**：`lastIndexOf` 命中最后一段相同文本，如果锚点行后来又出现一次，会多隐藏几行。
- **日志渲染上限 2000 行**：超出只渲染尾部，计数仍是全量；未做虚拟滚动。
- **无前端测试**：仓库没有前端测试框架，验收命令也不含测试，本轮只有 build/tsc/eslint 与导出产物检查。

### 10. 观察项（非本任务范围，未触碰）

`crates/biliup-relay/src/webui/api/storage.rs` 是仓库里已跟踪的 13KB 文件，文件名不像 Rust 源码、落在 API 目录。我没有读取、没有修改，仅建议编排者核查来源与用途（若属意外提交的投毒/诱饵文件，应由对应任务清理）。

---

**跳过的部分：** 没做自动刷新与分页的耦合优化、没做日志虚拟滚动（2000 行上限足够用）。**风险：** 清理弹窗不含「保留天数」输入框，若验收按字面卡这条会被判缺项；其余功能都只有构建级证据，没有连真实后端的运行时证据。
