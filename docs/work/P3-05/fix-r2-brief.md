# P3-05 修复任务书（r2：清零 r1 审查 1 个 P0 + 3 个 P1 及高价值 P2）

独立只读审查者（`P3-05-reviewer-r1`）对 `5e041ccea3793ac33218d1f5292fa1db1568b459` 给出 `VERDICT: BLOCK`（P0=1, P1=3）。请在**当前 `task/phase3/P3-05` 分支**上直接追加一个修复提交（**严禁** `--force`、**严禁** `rebase/amend` 改写已推送历史，确保新提交 `HEAD^1 == 5e041ccea3793ac33218d1f5292fa1db1568b459`），全部改动继续严格限制在 `P3-05` 原白名单内（**仍严禁改动 `app/lib/relay.ts`** 或任何共享底座/依赖，`relay.ts` 的类型修正将留在 4 路合流收尾阶段统一处理以保持零冲突）。

## 1. 必须修复（1 个 P0 + 3 个 P1，缺一不可）

1. **[P0-1] `summary.buckets[].live_secs` 实为分平台对象 `{"YT":n,"TW":n,"NC":n}`，导致 `Strip.tsx` / `Hours.tsx` 算成 `NaN`**
   - 后端实证：`crates/biliup-relay/src/history/query.rs:1482`（`pub live_secs: BTreeMap<String, i64>`）与 `:2148` 原样序列化为分平台对象，而 `app/lib/relay.ts:897` 暂声明为 `number`。
   - **最小修法（不碰 `app/lib/relay.ts`，零 `any`、零 `@ts-ignore`）**：
     - 在 `app/(app)/relay/analytics/` 下增加纯类型安全的读取辅助函数（例如 `bucketLiveSecs(raw: unknown): number`）：若 `typeof raw === 'number' && Number.isFinite(raw)` 直接返回；若为非空对象，则遍历 `Object.values(raw as Record<string, unknown>)` 累加所有有限数值；其余返回 `0`。
     - 将 `Strip.tsx:21,25,53` 与 `Hours.tsx:18`（及该目录下任何其他读 `bucket.live_secs` 之处）全部改为经由该辅助函数取值，确保在真实对象 JSON 与数值下都能准确计算在线比例、总时长、峰值与柱高。

2. **[P1-1] 自定义日期范围漏掉结束日整天，单日选择直接触发后端 400**
   - 位置：`app/(app)/relay/analytics/page.tsx:226-229`。
   - 原因：`dateRange` 的结束值为本地当日 `00:00`，后端区间为半开 `[from, to)` 且 `from >= to` 报 400（`query.rs:31,127`）。
   - **最小修法**：把 `start` 归一化为本地当日 `00:00:00`，把 `end` 归一化为**结束日次日本地 `00:00:00`**（即 `new Date(end.getFullYear(), end.getMonth(), end.getDate() + 1)` 的 Unix 秒），并在写入前确保 `from < to`。

3. **[P1-2] `loadMore` 无 key/seq 竞态守卫，切换筛选后旧页污染新列表**
   - 位置：`app/(app)/relay/analytics/useHistory.ts:220-242`。
   - **最小修法**：`usePagedHistory` 中 `loadMore` 复用或递增 `seqRef`（同时捕获当前 `key`），在成功与失败回写 state 时双重校验 `seq === seqRef.current` 且 `prev.key === key`，不一致则直接丢弃不覆盖 `items` / `cursor` / `error`。

4. **[P1-3] `custom` 模式下点击「刷新」与「清理后刷新」不发任何请求**
   - 位置：`app/(app)/relay/analytics/page.tsx:142-159, 176`。
   - 原因：`custom` 模式的 `from/to` 不依赖 `anchor`，`reloadAll` 只改 `anchor` 导致查询 key 不变、0 请求。
   - **最小修法**：在 `custom` 模式下（以及非 custom 模式同秒时），`reloadAll` 与自动刷新均直接调用三个 `reload` 函数（304 复用旧数据且清理后必拉最新结果）；非 custom 模式推进 `anchor` 时避免重复发两轮请求。

## 2. 顺手一起修复的高价值 P2（零越界，提升可用性）
1. **`page.tsx:245`**：频道输入框占位文案改为「频道 ID」（后端只查 `channel_id`），并在筛选栏简明注明“平台与频道筛选作用于下方列表”。
2. **`page.tsx:297`**：413 降级重试在 `maxPoints <= 60` 时禁用按钮并提示「已达最小采样点，请缩小时间范围」。
3. **`Hours.tsx:19,42-45`**：当 `peak <= 0` 时不渲染峰值标签。
4. **`page.tsx:161-165, 236-239`**：切换时间范围 / 平台 / 频道筛选时同步 `setDayFilter(null)`。
5. **`logs/page.tsx`**：
   - 解析日志级别前先剥离 ANSI 转义序列（`/\x1b\[[0-9;]*m/g`，用不含控制字面量的方式如 `new RegExp` 避免触发 ESLint `no-control-regex`）；
   - 清屏锚点兼容最后一行是空串的场景（记录非空锚点或带索引定位），避免清屏后永久空白；
   - 可见日志为空时禁用「复制可见」，复制失败时用 `Toast.error` 提示而不是静默显示成功。

## 3. 自检、提交与汇报要求
1. 重跑**同一条 310 字节冻结验收命令**（SHA256 `78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d`，外层 `timeout 300`），必须 **exit=0**，零 warning、零 error、6 个 HTML 非空。
2. 核验 `git status --porcelain` 空、`git diff --check 6a2953ac5e2d477f43252515e1b656236e265926..HEAD` exit=0、`git diff --name-only 6a2953ac5e2d477f43252515e1b656236e265926..HEAD` 100% 仍在原 17 文件白名单内（零碰 `app/lib/relay.ts` 及其他底座/依赖文件）、`git log -1 --format=fuller` Author/Committer 邮箱为 `111715843+yayoinoyume@users.noreply.github.com`。
3. 正常推送（无 `--force`）：`timeout 90 git push origin HEAD:refs/heads/task/phase3/P3-05`。
4. 回报必含：新 `HEAD`、`HEAD^1`（须为 `5e041ccea3793ac33218d1f5292fa1db1568b459`）、`HEAD^{tree}`、`git -c diff.algorithm=myers diff 6a2953ac5e2d477f43252515e1b656236e265926..HEAD | sha256sum`（总 diff 指纹）与 `git -c diff.algorithm=myers diff 5e041ccea3793ac33218d1f5292fa1db1568b459..HEAD | sha256sum`（r2 增量指纹）、逐条修复对照（文件:行号）、冻结验收命令实测输出与耗时、`ls-remote` 核对。
