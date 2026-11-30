# P3-05 独立只读复审任务书（r2：核验 r1 BLOCK 的 1 P0 + 3 P1 彻底清零且零回归）

你是独立只读审查者（**严禁**修改任何仓库文件，**严禁**提交/推送，**严禁**安装依赖或跑重型构建；最终回复正文第一行必须是 `VERDICT: NO_BLOCK` 或 `VERDICT: BLOCK`，由编排者归档至 `docs/work/P3-05/review-r2.md`）。

## 0. 审前/审后双锚点与合规硬核验（myers 口径）
1. 进入仓库后执行 `git fetch origin task/phase3/P3-05 && git checkout --detach 261b359c2aae2aec8852b135d6396238b6d1689f`；审前与审后各核验一次以下指纹，必须严格一致：
   - `HEAD == 261b359c2aae2aec8852b135d6396238b6d1689f`
   - `HEAD^1 == 5e041ccea3793ac33218d1f5292fa1db1568b459`；`HEAD~2 == 6a2953ac5e2d477f43252515e1b656236e265926`（共 2 提交，直连已放行 P3-01 底座，无 rebase/force）
   - `git rev-parse HEAD^{tree} == e2d0788505b0510907b2cd70fc225984d5c99fe9`
   - 总 diff：`git -c diff.algorithm=myers diff 6a2953ac5e2d477f43252515e1b656236e265926..261b359c2aae2aec8852b135d6396238b6d1689f | sha256sum == a4455be0a49a12dccfd05724f0d02192d6e3f58370fb8ac835d5e24971b2f309`
   - r2 增量 diff：`git -c diff.algorithm=myers diff 5e041ccea3793ac33218d1f5292fa1db1568b459..261b359c2aae2aec8852b135d6396238b6d1689f | sha256sum == 23013863665f08dd280a64f2ba6f6810e93c8350e3d89feddcb588b3f1ee2189`
   - `git status --porcelain` 空；`git diff --check 6a2953ac5e2d477f43252515e1b656236e265926..261b359c2aae2aec8852b135d6396238b6d1689f` exit=0
2. 白名单与零越界核验：
   - `git diff --name-only 6a2953ac5e2d477f43252515e1b656236e265926..261b359c2aae2aec8852b135d6396238b6d1689f` 仍仅包含原 17 个白名单文件（`.gitignore` + 14 个 `analytics/*` + 2 个 `logs/*`）；
   - `git diff --name-only 5e041ccea3793ac33218d1f5292fa1db1568b459..261b359c2aae2aec8852b135d6396238b6d1689f` 仅包含 6 个文件：`Hours.tsx`, `Strip.tsx`, `analytics.module.scss`, `page.tsx`, `useHistory.ts`, `logs/page.tsx`；
   - **明确允许未改 `app/lib/relay.ts`**（编排者刻意保留 4 路并行零冲突，将在合流收尾阶段统一修 `relay.ts` 类型定义）；零改动任何共享底座或依赖文件。
3. Git 署名与远端分支核验：
   - r2 提交 Author 与 Committer 邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`；
   - `git ls-remote --heads origin master feat/relay-integration task/phase3/P3-01 task/phase3/P3-05` 确认 `master=98370ec7cdfbc12003f945f3d529b3e173b1f9e2`、`feat/relay-integration=2a23793f3ea6d7121e8c6f007addc471f810fa3f`、`task/phase3/P3-01=6a2953ac5e2d477f43252515e1b656236e265926`、`task/phase3/P3-05=261b359c2aae2aec8852b135d6396238b6d1689f`。

## 1. r2 必核清单（逐行对照源码实证）
1. **[P0-1 清零验证]** 核查 `useHistory.ts` 的 `bucketLiveSecs(raw: unknown): number` 及 `Strip.tsx` / `Hours.tsx` 全部调用点：
   - 当后端 `crates/biliup-relay/src/history/query.rs:1482,2148` 返回 `{"YT":120,"TW":60,"NC":0}` 对象、空对象 `{}`、含 null/NaN 字段对象或纯数字时，是否均能精确返回非负有限数值（绝不出现 `NaN`、字符串拼接或异常）？
   - 确认全目录不再有直接拿 `bucket.live_secs` 做数值运算的漏网之处；零 `any`、零 `@ts-ignore`。
2. **[P1-1 清零验证]** 核查 `page.tsx` 自定义日期范围构造：
   - `start` 归一化本地 `00:00`、`end` 归一化**次日**本地 `00:00`，单日选择（`start === end`）变为 `[当日00:00, 次日00:00)` 且 `from < to`，多日选择包含结束日全天；
   - 检查当用户输入非法区间或清空日期时是否安全不崩溃、不发 400 请求。
3. **[P1-2 清零验证 & 重点排查回归]** 核查 `useHistory.ts` 的 `usePagedHistory`：
   - `loadMore` 是否在成功与失败路径均校验 `seq === seqRef.current` 且 `prev.key === key`；
   - **特别排查潜在回归**：建造者提到「`loadMore` 递增 `seqRef` 会丢弃正在飞的 `reload` 结果」——请逐行追踪 `reload` 与 `loadMore` 并发时的状态机（`loading` / `loadingMore` / `error` / `items`）：当 `loadMore` 恰好在 `reload` 飞行中触发（或 `reload` 在 `loadMore` 飞行中触发）时，会不会导致 `loading` 永远卡在 `true`、按钮永久禁用或列表状态卡死？请给出精确代码行号推演！
4. **[P1-3 清零验证]** 核查 `page.tsx` 的 `refresh()`（手动刷新、60 秒自动刷新、清理历史成功后刷新）：
   - `custom` 模式下点击刷新、自动刷新、清理成功后是否确实真实重发三个请求？
   - 非 `custom` 模式下是否仍不重复发两轮请求？`setInterval(refresh, 60000)` 依赖闭包是否会捕获旧 `range` / `custom` / `reload` 导致 stale closure？**务必重点核查 `useEffect` 依赖数组与 `refresh` 稳定引用！**
5. **[P2 顺手修复与红线复核]** 核查 5 项 P2（频道 ID 文案与筛选范围提示、413 在 `maxPoints <= 60` 时禁用与文案、`Hours.tsx` 峰值为 0 不渲染峰值标签、切换筛选重置 `dayFilter`、`logs/page.tsx` 的 ANSI 剥离/非空锚点/空日志禁用复制/复制失败 Toast），并确认增量中零 `any`、零 `@ts-ignore`、零 `eslint-disable`、零 Semi `Modal/SideSheet` 直引、零裸 `fetch`。

## 2. 裁决标准
- 若原 1 个 P0 + 3 个 P1 全部彻底清零，且 r2 增量**未引入**任何新的 P0/P1 缺陷（特别是 stale closure 或 loading 卡死等并发回归），全部双锚点/白名单/红线通过 → 输出 `VERDICT: NO_BLOCK`；
- 否则输出 `VERDICT: BLOCK` 并给出精确 `文件:行号`、因果推演与最小修复方案。
