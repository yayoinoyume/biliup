## P3-05 修复报告（r2）

**状态：已修复全部 1 个 P0 + 3 个 P1 + 5 个 P2，校验通过并已推送。** 冻结验收命令 exit=0（12 秒），工作树干净，未碰 `app/lib/relay.ts` 及任何底座/依赖。

---

### 1. 提交与指纹

| 项 | 值 |
|---|---|
| HEAD | `261b359c2aae2aec8852b135d6396238b6d1689f` |
| HEAD^1 | `5e041ccea3793ac33218d1f5292fa1db1568b459` ✅ |
| HEAD^{tree} | `e2d0788505b0510907b2cd70fc225984d5c99fe9` |
| 总 diff 指纹（`6a2953a..HEAD`，myers） | `a4455be0a49a12dccfd05724f0d02192d6e3f58370fb8ac835d5e24971b2f309` |
| r2 增量指纹（`5e041cc..HEAD`，myers） | `23013863665f08dd280a64f2ba6f6810e93c8350e3d89feddcb588b3f1ee2189` |
| 本次提交 | 6 files changed, 115 insertions(+), 46 deletions(-) |

`git status --porcelain` → 0 行；`git diff --check 6a2953a..HEAD` → exit=0；`git diff --name-only 6a2953a..HEAD` → 仍是原 16 个白名单文件，**无 `app/lib/relay.ts`、无依赖、无底座**。

签名（`git log -1 --format=fuller`）：Author 与 Committer 均为 `111715843+yayoinoyume@users.noreply.github.com`。

### 2. 逐条修复对照

**[P0-1] 分平台 `live_secs` 变 NaN**

后端实证复核：`crates/biliup-relay/src/history/query.rs:1482` `pub live_secs: BTreeMap<String, i64>`（`BucketParts`），序列化在 `:2148` 原样输出。同时确认 `KpiParts.live_secs`（:1447）与 `NodeParts.live_secs`（:1500）是 `i64`，`calendar` 是 `Vec<(i64,i64,i64)>`——只有时间桶受影响。

- `app/(app)/relay/analytics/useHistory.ts:73` 新增 `bucketLiveSecs(raw: unknown): number`：数字直接返回，对象遍历 `Object.values` 累加有限数值，其余 0。零 `any`、零 `@ts-ignore`。
- `Strip.tsx:22`（在线比例）、`:26`（合计时长）、`:54`（tooltip 时长）全部改为经 helper。
- `Hours.tsx:19` 先生成 `secs[]` 再算峰值与柱高，`:38` 柱高、`45` 峰值标签都用 `secs[index]`。

两种 JSON 形状（对象 / 数字）都能算对，等 r3 统一修 `relay.ts` 类型时无需再动这两个组件。

**[P1-1] 自定义区间漏掉结束日 / 单日报 400**

`page.tsx:223-236`：`start` 归一化到本地当日 00:00，`end` 归一化为**次日** 00:00（`:230` 的 `getDate() + 1`），`:233` 校验 `from >= to` 直接不发请求，避免后端半开区间 `[from,to)` 的 400（`query.rs:127`）。

**[P1-2] `loadMore` 无竞态守卫**

`useHistory.ts:238` 递增 `seqRef`，成功/失败回写时 `:246` 先比 `seq !== seqRef.current` 直接丢弃，再在 `:250/:262` 校验 `prev.key === key` 才写 `items`/`cursor`/`error`。换筛选或刷新后旧页不会再污染新列表。

**[P1-3] custom 模式刷新 0 请求**

`page.tsx:142` 的 `refresh()` 取代原 `reloadAll`：非 custom 且 `now !== anchor` 时推进 anchor（key 变化触发重发）；**custom 模式恒走三个 `reload()`**（`:148-150`），同一秒也走 reload。自动刷新（`:155`）改为 `setInterval(refresh, 60000)`，与按钮同一路径。清理成功后的刷新（`:186` 附近）同样走 `refresh`。

**[P2-1] 频道筛选语义** — `page.tsx:255` 占位改为「频道 ID」；`:281` 新增说明「平台与频道筛选作用于下方场次与事件列表」（`.filterNote`，`analytics.module.scss`）。

**[P2-2] 413 降级边界** — `page.tsx:308` `disabled={maxPoints <= 60}`，`:311` 文案切「已达最小采样点，请缩小时间范围」。

**[P2-3] 峰值为 0 的标签** — `Hours.tsx:45` 条件改为 `tallest >= 0 && peak > 0`。

**[P2-4] 切筛选清日历** — `page.tsx:163`（时间范围）、`:235`（自定义日期）、`:245`（平台）、`:253`（频道输入）均 `setDayFilter(null)`。

**[P2-5] 日志页三处**

- `logs/page.tsx:36-38`：`ANSI_PATTERN` 用 `String.fromCharCode(27)` 拼正则，避开 `no-control-regex`；`stripAnsi` 在解析级别前先剥色，显示、搜索、复制都用剥离后的文本。
- `:147` `cutAtLastLine()` 从末尾找**最后一条非空行**作锚点，末尾是空串时不再产生永久空白；恢复全部仍清空锚点。
- `:224` 可见日志为空时禁用「复制可见」；`:163` 复制失败改用 `Toast.error` 提示，不再静默显示成功。

### 3. 冻结验收（实测）

命令长度 **310 字节**、SHA256 **`78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d`**（逐字节一致）。

```
len=310 sha=78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d exit=0 seconds=12
```

- `npm run build`：成功，`/relay` 六页全部静态导出
- `npx tsc --noEmit`：0 error
- `npx eslint --max-warnings=0 "app/lib/relay*.ts" "app/ui/relay" "app/(app)/relay"`：0 error / 0 warning
- 六个 HTML 非空：`relay 36671` / `setup 37176` / `manage 37223` / `settings 37227` / `analytics 38017` / `logs 37536` 字节

### 4. 推送与远端核对

```
（推送前）5e041ccea3793ac33218d1f5292fa1db1568b459  refs/heads/task/phase3/P3-05
     5e041cc..261b359  HEAD -> task/phase3/P3-05        ← 快进，无 --force、无 amend/rebase

（推送后）
2a23793f3ea6d7121e8c6f007addc471f810fa3f  refs/heads/feat/relay-integration   （未动）
98370ec7cdfbc12003f945f3d529b3e173b1f9e2  refs/heads/master                   （未动）
6a2953ac5e2d477f43252515e1b656236e265926  refs/heads/task/phase3/P3-01        （未动）
261b359c2aae2aec8852b135d6396238b6d1689f  refs/heads/task/phase3/P3-05        （本次）
```

### 5. 仍未覆盖（不要当已验证）

- **无运行中后端**：所有形状都是从 Rust 源码核对的静态结论，没有真实 JSON 抓包。`bucketLiveSecs` 对数字/对象双形状都兼容，即使后端未来 flatten 也不用改。
- **时区/DST**：自定义区间用 `new Date(y, m, d)` 本地构造，与 `localTzOffsetMin()` 同一时区假设；跨 DST 与极端 `tz_offset_min` 未测。
- **浏览器行为**：`DatePicker` 的实际返回值、`navigator.clipboard` 权限、uPlot 深色主题重绘，都只到类型与代码路径层面。
- **已知遗留**：清屏锚点若同一行文本重复出现，`lastIndexOf` 会定位到较晚的那次，可能多隐藏几行（短日志文本才会遇到）。
- **取舍**：`loadMore` 递增 `seqRef` 会丢弃正在飞的 reload 结果，由下一次刷新纠正——这是任务书要求的守卫方式的副作用。

---

**跳过：** 没改 `relay.ts` 的 `live_secs` 类型（按任务书留到 4 路合流）、没做虚拟滚动与刷新-分页解耦。**风险：** 以上修复都只有构建级与源码级证据，验收若要求真实后端跑一遍 304/413/429 与日历点击，仍需另派联调验收。
