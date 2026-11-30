VERDICT: BLOCK

## 双锚点（审前/审后一致，myers 口径）

| 项 | 审前 | 审后 |
|---|---|---|
| HEAD | `5e041ccea3793ac33218d1f5292fa1db1568b459` | 同 |
| HEAD^1 | `6a2953ac5e2d477f43252515e1b656236e265926` | 同 |
| tree | `0c08c00deea24f8942c058621d26bdeab3c16340` | 同 |
| diff sha256 | `000d2a053b3aaf68b09142abcf50056ff8f798341ecf3366412ef2ce5ee675e2` | 同 |
| `git status --porcelain` | 空 | 空 |
| `git diff --check` | exit=0 | exit=0 |

- 单提交，17 文件；Author/Committer 均为 `111715843+yayoinoyume@users.noreply.github.com`。
- `git ls-remote` 四分支与任务书一致（master `98370ec7…`、feat/relay-integration `2a23793f…`、P3-01 `6a2953ac…`、P3-05 `5e041ccc…`）。
- `.gitignore` 仅新增 `!/app/(app)/relay/logs/`；`git check-ignore -v` 两个新文件均无输出、exit=1。
- 零改动 `package.json`/lock/`Cargo.*`/`crates/**`/`tauri-app/**`/`app/lib/relay*.ts`/`app/ui/relay/**`/layout/next/tsconfig/eslint。
- 无 drift，无需 `review_voided`。

---

## 规格轴

### P0

**P0-1 `summary.buckets[].live_secs` 实际是分平台对象，前端当数字用 → 两个核心面板永不显示数据**

因果链（全部可复现，无需运行）：

1. 后端 `crates/biliup-relay/src/history/query.rs:1482`：`pub live_secs: BTreeMap<String, i64>`。
2. `query.rs:2148`：`"live_secs": b.live_secs` 原样序列化，JSON 为 `{"YT":0,"TW":0,"NC":0}`。
3. 前端契约 `app/lib/relay.ts:897`：`live_secs: number`（错误）。
4. `app/(app)/relay/analytics/Strip.tsx:21`：`bucket.live_secs / bucketSecs` → `NaN`；`:41` 的 `ratio >= 0.95`、`ratio > 0` 全 false → **所有桶渲染成“离线”**；`:25` `sum + bucket.live_secs` 变字符串，`:53` 的 `formatDurationSec` 收到对象 → 恒 `—`。
5. `app/(app)/relay/analytics/Hours.tsx:18`：`Math.max(max, object)` → `NaN`；`:36` `peak > 0` 为 false → **所有柱高 0%**；`:19` `tallest = -1` → 峰值标签消失。

即“在线状态”“推流时长”两块核心面板在任何真实数据下都不显示。命中任务书 P0 定义“字段名与后端不匹配导致核心数据永不显示”。

最小修法：契约改为 `live_secs: Record<'YT'|'TW'|'NC', number>`；`Strip.tsx` 用三平台合计算比例/合计，`Hours.tsx` 用合计算峰值与柱高。若要平台筛选贯穿此处，需后端 `summary` 按 `q.platform` 过滤，另立任务；不要 `Number(object)` 糊弄。

### P1

**P1-1 自定义日期范围漏掉结束日整天，单日选择直接 400**

- `app/(app)/relay/analytics/page.tsx:226-229`：`to: Math.floor(end.getTime()/1000)`。Semi `dateRange` 的结束值是本地 `00:00`。
- 后端半开区间：`crates/biliup-relay/src/history/query.rs:127` 校验 `from >= to` 报 400；`SESSION_OVERLAP = "started_at<?2 AND coalesce(ended_at, ?3)>?1"`（`query.rs:31`）。
- 选 11/20–11/24 → 实际只覆盖到 11/23 24:00，漏 11/24 全天；选同一天 → `from === to` → 400。
- 最小修法：`to: Math.floor(end.getTime()/1000) + 86400`，提交前校验 `from < to`。

**P1-2 `loadMore` 无 key/seq 守卫，切换筛选后旧页污染新列表**

- `app/(app)/relay/analytics/useHistory.ts:220-242`：`loadMore` 只在发起时检查 `store.key === key`；返回后 `:230-236` 无条件 `items: [...prev.items, ...result.data.items]`、`cursor: result.data.next_cursor`；失败分支 `:239` 同样不校验。
- 触发：点“加载更多”后 1–2 秒内切换平台/日期/刷新 → 旧查询第二页追加进新查询第一页，cursor 变成旧查询的下一段，后续翻页继续拉错数据。
- 最小修法：`loadMore` 也维护 `seqRef`（或捕获 `key`），在 then/catch 里 `if (seq !== seqRef.current) return`；更稳的是同时检查 `prev.key === key`。

**P1-3 自定义范围下“刷新”与“清理后刷新”不发任何请求**

- `page.tsx:142-151`：`reloadAll` 只做两件事——同秒 `reloadHistory/Sessions/Events`，否则 `setAnchor(now)`。
- `page.tsx:98-109`：`range === 'custom' && custom` 时 `from/to` 取 `custom`，不依赖 `anchor`。
- 于是 custom 模式下 `anchor` 变了但查询 key（`relayHistoryQueryString`，`useHistory.ts:293`）不变 → `useConditional`/`usePagedHistory` 的 `reload` 不触发 → 0 请求。
- `page.tsx:176`：清理成功后调用 `reloadAll`，custom 模式下页面继续显示已被清空的数据。
- 最小修法：`reloadAll` 无条件调用三个 `reload`（304 会保留数据，不会重复拉全量）；或引入 `refreshToken` 参与 query key，custom 模式也递增。

### 规格轴结论
目标（两页接通 5 个历史端点、日历、实时日志）基本落地，但 P0-1 让“在线状态/推流时长”名存实亡；P1-1 让自定义范围少一天；P1-3 让自定义范围刷新空转。判定 **BLOCK**。

---

## 标准轴

### 已核实通过

- 查询参数与后端 `parse`（`query.rs:124-207`）逐项对齐：`from/to` Unix 秒、`bucket` ∈ hour/6h/day、`tz_offset_min`、`platform` YT/TW/NC、`kind`/`severity` 单数键、`metrics` 逗号列表、`session`、`max_points` 2..400、`cursor` `at~eid`、`calendar=1`。
- ETag/304：后端 tag 含 `name + 排序后全部参数 + 响应字节`（`history.rs:83-96`），前端旧 ETag 跨查询只会换一次 200，不会误 304；304 分支保留旧数据、清 error、结束 loading（`useHistory.ts:98-105`）。
- 并发闸：`historySlot` 的 `finally` 递减 + `parked.shift()`（`useHistory.ts:47-57`），异常/413/429/304 均释放，无死锁路径。
- 413 降级：`maxPoints` 变化进入 stats key（`useHistory.ts:300`），确实发新请求，不被 ETag 吞。
- uPlot 生命周期：建图/销毁、`ResizeObserver`、`MutationObserver` 均在 cleanup 断开（`Plot.tsx:117-131`）；宽度 0 用 `Math.max(1,…)`；全 null/空序列提前返回；列长度由后端 `stats_matches_query` 保证。
- `SessionDetail`：`key={session.id}` 重挂载 + `cancelled` 守卫（`SessionDetail.tsx:43-65`），旧场次不会覆盖新场次；走 `@/app/ui/shell` 的 `FormDialog`。
- 权限：`PermissionGate perm="relay.view"` 包整页内容；清理卡片与弹窗由 `can('relay.control')` 二次判定（`page.tsx:185/321/339`）。
- 决策 1：`history.rs:663-676` 的 `clean()` 确实不接收保留天数；弹窗文案与后端一致。
- 决策 2：`calendar[].day` 实际是 Unix 秒整数（`query.rs:2157`），`Calendar.tsx:39-47` 对 number/string 兼容；点击日→`from=day, to=day+DAY`，与后端本地日界线（`align(now, DAY, off)`）一致，中国时区下不差天。
- 红线：13 个 TSX 首行 `'use client'`；无 `Modal`/`SideSheet` 直接 import；无裸 `fetch`/`any`/`@ts-ignore`/`eslint-disable`；无动态路由目录；SCSS 全走 `--semi-color-*`；无 `console.log`/`TODO`/`dangerouslySetInnerHTML`/`localStorage`。

### P1

同规格轴 **P1-2**（分页竞态）与 **P1-3**（刷新空转）。

### P2（不阻塞）

1. **平台/频道筛选只作用于列表**：后端 `summary` 走 `load_sessions(conn, from, to, now)`（`query.rs:1579-1590`），stats SQL 无 platform/channel（`query.rs:1332`），但 `page.tsx:106-107` 把两者传给 summary/stats。改平台后 KPI/曲线/日历不变。修法：工具栏注明“平台/频道仅筛选下方列表”，或另立后端任务。
2. **频道输入框文案误导**：`page.tsx:245` 写“频道名或 id”，后端只 `channel_id=?5`（`query.rs:830`）。输入名字永远 0 行。修法：改文案为“频道 id”。
3. **413 重试在 60 点成死键**：`page.tsx:297` `Math.max(60, floor(v/2))`，v=60 时 state 不变 → 不触发 reload，Banner 不退。修法：≤60 时禁用并提示缩小时间范围。
4. **契约 `calendar[].day` 类型错**：`relay.ts:909` 写 `string`，实际 `number`。修法：改 `number`；现有 string 分支按 UTC 解析，真遇到 `YYYY-MM-DD` 会错位 8 小时。
5. **边缘桶被误判缺口**：`Strip.tsx:21` 用完整 `bucketSecs` 除首尾桶，首尾桶被裁剪后 ratio 偏低。修法：传实际桶跨度或在后端给出每桶覆盖秒数。
6. **全 0 时仍显示峰值标签**：`Hours.tsx:19` `findIndex` 返回 0，`:42-45` 显示“峰值 0:00 @ 首桶”。修法：`peak > 0` 才渲染。
7. **切换范围/平台不重置 `dayFilter`**：`page.tsx:161-165`、`:236-239`。标签可见可关闭，但列表与时间范围矛盾。修法：条件变化时 `setDayFilter(null)`。
8. **日志清屏/复制边界**：`logs/page.tsx:213` 用最后一行原文作锚点，若该行为空串则清屏后永久空白；`:187-193` 复制失败静默，空内容复制仍显示“已复制”。修法：锚点带行号/非空判断；失败 Toast；空内容禁用按钮。
9. **304 与跨 key ETag**：`useHistory.ts:98-104` 在非同 key 的 304 上把 loading 置 false 且 data null（极窄竞态空态）；`:84` `etagRef` 不随 key 清空，只会多一次 200。均为打磨项。
10. **custom 范围下自动刷新无效**：`page.tsx:153-159` 只改 `anchor`，与 P1-3 同源。
11. **日志级别正则不剥 ANSI**：`logs/page.tsx:35` 的 `(^|\s)(…)\b` 若生产缓冲的行被 `\x1b[32m` 包裹则不匹配，WARN/ERROR 会归 INFO。修法：先剥 ANSI。**未核**生产缓冲是否含 ANSI。

### 打假 3 问

1. **假数据**：无。KPI/曲线/日历/列表/日志全部来自真实端点，无样例数据顶替。
2. **按钮是否真发请求**：刷新（非 custom）、加载更多、清理、日历点选、413 重试（>60）均发真实请求；custom 下刷新不发（P1-3 已记）。
3. **声称已实现是否在核心路径**：5 个端点均真实接线；但“在线状态/推流时长”因 P0-1 不在可用路径上。

### 条件模式

- **决策一致性**：触发检查，未发现偏离。clean 无参数 `history.rs:663-676`；calendar day 整数 `query.rs:2157`，前端兼容。
- **证据真实性**：未触发（本次结论不依赖外部来源或用户数字）。

---

## 结论

**BLOCK**：P0=1（buckets.live_secs 类型错配，两个核心面板不可用），P1=3（自定义日期漏最后一天、分页跨查询污染、custom 刷新空转）。P0 全部清除、P1 全部修复后可再提审。

## 未核边界

- 未运行 `npm`/`cargo`/类型检查/单测/应用；本报告全部为源码因果链。
- Semi `dateRange` 结束值“本地 00:00”未在本机用运行时验证（依据 Semi 公开语义）；若实际为 23:59:59，则只漏 1 秒，`floor` 仍不包含结束日。
- 生产 `/v1/relay/logs` 缓冲是否含 ANSI 未核。
- 平台/频道是否应贯穿 summary/stats 属产品口径，任务书只要求参数与字段对齐，故记 P2。
- DST 时区（项目中文/UTC+8 无 DST）未验证。
- 后端 `buckets_truncated` 未进 summary 响应、前端也未用；不影响本页。
- 清理接口的后端权限二次校验未逐行核对（前端仅藏按钮）。
- 未核远端 CI/其他分支状态。
