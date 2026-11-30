VERDICT: NO_BLOCK

# P3-05 独立只读复审（r2）

## 0. 双锚点与合规核验（审前与审后各跑一次，两次值完全一致）

| 项 | 审前 | 审后 | 结果 |
|---|---|---|---|
| `HEAD` | `261b359c2aae2aec8852b135d6396238b6d1689f` | 同 | ✅ |
| `HEAD^1` | `5e041ccea3793ac33218d1f5292fa1db1568b459` | 同 | ✅ |
| `HEAD~2` | `6a2953ac5e2d477f43252515e1b656236e265926` | 同 | ✅ |
| `HEAD^{tree}` | `e2d0788505b0510907b2cd70fc225984d5c99fe9` | 同 | ✅ |
| 总 diff sha256 | `a4455be0…71b2f309` | 同 | ✅ |
| r2 增量 sha256 | `23013863665f…b3f1ee2189` | 同 | ✅ |
| `git status --porcelain` | 空 | 空 | ✅ |
| `git diff --check` | exit=0 | exit=0 | ✅ |

- 白名单：总 17 文件（`.gitignore` + 14 个 `analytics/*` + 2 个 `logs/*`）；r2 增量**恰好** 6 文件，与任务书列出的 6 个逐一对应；`app/lib/relay.ts` 零改动（任务书明确允许）。`.gitignore` 只新增 `!/app/(app)/relay/logs/`，为让被 `logs/` 规则忽略的新目录可入库，必要且最小。
- 署名：两个提交的 Author 与 Committer 均为 `111715843+yayoinoyume@users.noreply.github.com`。
- 远端：`master=98370ec7…`、`feat/relay-integration=2a23793f…`、`P3-01=6a2953ac…`、`P3-05=261b359c…` 全部与任务书一致；无 rebase/force 痕迹（2 提交直连底座）。
- 未跑 lint/typecheck/build/浏览器手测：工作区无 `node_modules`，任务禁止安装依赖与重型构建；本轮为静态审查（见「未核项」）。

## 1. 规格轴（逐条实证）

### P0-1 清零 ✅
- 后端实证：`crates/biliup-relay/src/history/query.rs:1482` `pub live_secs: BTreeMap<String, i64>`，`:2148` 原样序列化 → 运行时是对象 `{"YT":120,"TW":60,"NC":0}`。
- 前端 `useHistory.ts:73-81` 三支处理：数字且有限→原值；`null`/非对象→0；对象→只累加有限数字。
- 全仓调用点排查（`rg live_secs`）：`summary.buckets[].live_secs` 只在 `Hours.tsx:19`、`Strip.tsx:22,26,54` 出现，**全部**经过 `bucketLiveSecs`。其余 `page.tsx:351`（kpis）、`Nodes.tsx:43`（per_node）、`Kpi.tsx:28`、`Calendar.tsx:54`（calendar）在后端均为 `i64`（`query.rs:1457,2121,2157,2162`），不需要转换。
- 形状推演：`{"YT":120,"TW":60,"NC":0}`→180；`{}`→0；字段为 `null`/字符串→跳过；纯数字→原值或 0。无字符串拼接、无抛错、无 `NaN`。零 `any`、零 `@ts-ignore`。
- 口径佐证：桶按 `s.platform` 累加（`query.rs:1788`），一个 session 只有单一 platform，与 `kpis.live_secs` 逐 session 累加（`query.rs:1691`）同口径，**不是双重计数**，所以「求和」正确。

### P1-1 清零 ✅
- `page.tsx:226-231`：`start`→本地 `00:00`，`end`→**次日**本地 `00:00`；单日 `from < to`；多日包含结束日全天；`Date(y,m,d+1)` 自动处理跨月/跨年。
- 结束日选「今天」时 `to` 在未来，后端 `query.rs:130` `min(now + 60)` 收敛，不会 400。
- 清空/非数组/非 Date：`:222-224` 直接 return，不发请求、不崩。非法 Date 的 NaN 缺口见 P2-3（Semi 正常交互不可达）。

### P1-2 清零 ✅（重点回归推演）
- 成功路径：`:243` 校 `seq`，`:245/:249` 校 `prev.key === key`；失败路径：`:261` 校 `seq`，`:262` 校 `prev.key === key`。✅
- **loading 会不会永久卡 true → 不会。** 因果链：`store.loading` 只在初始态为 `true`（`:184-190` 附近），reload 成功 `:218`、失败 `:228-229` 都置 `false`，此后**没有任何**置 `true` 的路径；而 `loadMore` 的前置条件是 `store.cursor` 非空（`:236`），cursor 只能由一次成功写入（reload `:217` / loadMore `:253`）。因此「loadMore 自增 seq 顶掉在飞 reload」发生时，`store.loading` 必已是 `false` → `loading` 不会卡死。这不是 P1。
- **但 r2 引入一个轻量状态回归（P2，见 P2-2）**：`reload` 失败分支 `:228` 未复位 `loadingMore`。若 loadMore 在飞（`:238` 自增 seq）→ reload 失败 → loadMore 结果被 `:243/:261` 丢弃且不回写 → `loadingMore` 停留 `true` → `Events.tsx:106/177` 按钮一直转圈且不可点，直到下一次 reload 成功（错误横幅的「重试」或顶部刷新）。
- 另一后果：同秒刷新 / custom 刷新与 loadMore 并发时，reload 结果会在 `:205` 被静默丢弃（数据没刷新），但无状态卡死。同属 P2-2 根因。

### P1-3 清零 ✅
- `page.tsx:142-151`：custom 模式直接 `reloadHistory/reloadSessions/reloadEvents`（真请求）；非 custom 模式只推进 `anchor`，靠 key 变化重发，不双发；同秒（key 不变）才手动重发。
- `:153-157` `setInterval(refresh, 60000)` 依赖数组含 `refresh`；`refresh` deps `[range, anchor, reloadHistory, reloadSessions, reloadEvents]`，三个 reload 又是各自 key 的 `useCallback` → **无 stale closure**。anchor 变化会让 interval 重建（先 clear 再 set），无双定时器。
- 清理成功 `:175` 走同一条 `refresh`。✅

### P2 五项 ✅（1 处文案不符 → P2-1）
频道 placeholder「频道 ID」`:255` ✅；切换筛选重置 `dayFilter`（`:163/:235/:245/:253`）✅；413 在 `maxPoints <= 60` 禁用且换文案（`:308-311`）✅；`Hours` 峰值为 0 不渲染峰值标签（`:45`）✅；logs ANSI 剥离 `:36-38`、非空锚点 `:146-156`、空日志禁用复制 `:224`、复制失败 Toast `:163` ✅。

## 2. 标准轴

**红线**：r2 六个文件零 `any`、零 `@ts-ignore/@ts-expect-error`、零 `eslint-disable`、零 Semi `Modal/SideSheet` 直引、零裸 `fetch`；无新增依赖。

**打假 3 问**：
1. 真实数据：无写死常量/样例数据；`bucketLiveSecs` 作用于真实 `summary.buckets`。
2. 按钮是否真发请求/落盘：刷新→三条 reload 真请求；日期区间→改 query key；复制→clipboard；清屏是纯前端过滤（设计如此，后端日志接口无清屏能力）。
3. 声称项是否在核心路径：`query.rs:1482` 引用属实；413 禁用、ANSI 剥离、非空锚点均在真实渲染/事件路径上。

**条件模式**：
- **决策一致性（触发）**：未偏离——`relay.ts` 按任务书刻意不动；桶秒数取「求和」与后端 kpis 口径一致；零共享底座/依赖改动。
- **证据真实性（触发）**：已核对后端原始行 `query.rs:1482/2148/1788/130`，建造者引用属实，未发现拿引用当证据。

## 3. P2（不阻塞）

1. **`page.tsx:281` 文案与实现不符**：写了「平台与频道筛选作用于下方场次**与事件**列表」，但 `events()` 只认 `subject`（`query.rs:981,1021`），`platform/channel` 只进 `sessions` 的 SQL（`query.rs:830-831,840-841`）。
   修法：改成「平台与频道筛选只作用于下方场次列表。」
2. **`useHistory.ts:228-229` reload 失败分支未复位 `loadingMore`**：叠加 `:238` 共享 seq，在飞 loadMore 被丢弃后按钮停在 loading（`Events.tsx:106/177`）；同时 `:205` 会让同秒/custom 刷新的 reload 被翻页顶掉、静默不刷新。
   最小修法：失败分支补 `loadingMore: false`；并把 loadMore 改成只读 `const seq = seqRef.current`（不递增，reload 独占自增），让刷新永远不被翻页顶掉。
3. **`page.tsx:224/233` 缺 Invalid Date 拦截**：`from/to` 会变 `NaN`，`NaN >= to` 为 false 放行 → 查询串带 `NaN` → 后端 `int()` 解析失败 400。Semi 正常交互不可达，属防御缺口。另外 `:232` 注释「单日 from 会等于 to」与实现（已推到次日）不符。
   修法：`if (!Number.isFinite(from) || !Number.isFinite(to) || from >= to) return`，并删/改该注释。
4. **`logs/page.tsx:162-164` catch 丢了 `setCopied(false)`**：上一次成功后的 2 秒内复制失败，按钮仍显示「已复制」。
   修法：catch 里补 `setCopied(false)`。

## 4. 未核项（不影响本轮结论）
- 未跑 `tsc`/eslint/构建/浏览器手测（无依赖，任务禁止安装与重型构建）。
- `app/lib/relay.ts:878` 的 `live_secs: number` 仍与后端 map 形状不符——任务书明确允许留到合流统一修，**合流时必须修**，否则类型继续误导后续新增调用点。

## 5. 结论
**NO_BLOCK**：r1 的 1 P0 + 3 P1 已彻底清零；r2 增量未引入新的 P0/P1（并发推演证明 `loading` 不会卡死，只留下可恢复的 `loadingMore` 残留 → P2）。双锚点、白名单、署名、远端分支、红线、`diff --check` 全部通过。

需要编排者决定的事：
1. 这 4 条 P2 是否要建造者再补一版（都可一两行改完），还是直接进入合流。
2. 合流收尾时务必统一修 `relay.ts` 的 `live_secs` 类型（本轮不计问题，但不得遗忘）。
3. 本轮报告未写盘（只读纪律，worktree 内零产物）；请由你归档到 `docs/work/P3-05/review-r2.md`。

工作区状态：detached `261b359`，`git status` 干净，未改任何文件、未提交/推送、未装依赖。
