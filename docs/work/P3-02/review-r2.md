锚点第三次复核仍完全一致（HEAD/tree/两段 diff sha/status 空/diff --check exit=0），无漂移。以下为上轮报告的原文重发。

VERDICT: NO_BLOCK

## 0. 锚点与合规核验（审前 = 审后，零漂移）

| 项 | 结果 |
|---|---|
| `HEAD` | `3c180f15…76b2` ✅ |
| `HEAD^{tree}` | `513b39f5…cb8f` ✅ |
| `HEAD^1` / `HEAD~2` | `0667984f…b2aa` / `6a2953ac…5926` ✅（2 提交，直连 P3-01 底座） |
| 总 diff sha256 | `20ad4d1d…e990` ✅ |
| r2 增量 diff sha256 | `cdbc567e…fd34` ✅ |
| `git status --porcelain` | 0 行 ✅ |
| `git diff --check` | exit=0 ✅ |
| 白名单 | 总 12 个文件；增量仅 6 个（FaceAuthModal / NetworkPanel / PriorityCard / StatusCards / StreamList / Wizard）✅ 零共享底座/依赖改动 |
| 署名 | 两个提交 Author=Committer=`111715843+yayoinoyume@users.noreply.github.com` ✅ |
| `ls-remote` | master=`98370ec7`、relay-integration=`2a23793f`、P3-01=`6a2953ac`、P3-02=`3c180f15` 全对 ✅ |

diff 指纹两次一致，无 `review_voided(drift)`。**未收到建造者 verify 原始日志**，故不做 diff↔verify 的 SHA 绑定；最终 verdict 仍归放行者。

## 1. 规格轴（做没做对、做多没做多）

r2 只含 P1-1 + 7 条 P2 的修复，无越界、无顺带重构。逐条核对：

- **P1-1 轮询竞态**（`Wizard.tsx:130-141 / 160-167 / 169-193 / 196-218`）
  - 场景 A（timer 已置 null、poll 飞行中离开）：cleanup 置 `aliveRef=false` 且 `pollSeqRef+1`，`.then/.catch` 首行即拦截，不 setState、不重建 timer ✅
  - 场景 B（QR 请求飞行中离开）：同上，`requestQrCode` 的 `then/catch/finally` 三处都过 `aliveRef && seq` 守卫，旧实例的 promise 拿的是旧 ref，绝不在新实例上落状态 ✅
  - 场景 C（快速连点）：`loadingQr || polling` 前置守卫 + `seq` 作废旧链；旧请求的 `finally` 因 `seq !== pollSeqRef.current` 不会误置 `loadingQr=false`（新请求自己收尾）✅
  - 场景 D（success/expired/error/切步）：非 `waiting` 一律 `stopPolling()`，清 timer 并 `setPolling(false)`；切步不卸载组件，轮询在终态自行收敛，回到第 1 步可看到 `pollResult` ✅
  - 额外核对：`stopPolling` 仅被轮询终态两处调用（`:181`、`:190`），不存在与 QR 请求并发的路径；`pollTimer` 不存在双 timer 覆盖（新请求前先 clear，`waiting` 递归发生在旧 timer 已触发并置 null 之后）。
- **7 条 P2**：`monoHint` 改引 `relay.module.scss`（该类在 `:227` 真实存在，旧 `relay-overview` 里没有）；`storage_error` danger Banner + 「首次配置已完成」加 `!storage_error` 互斥；`login.error` → `RelayError` + 「登录状态未知」灰标；`refreshedLockRef` 按 `lock_till` 幂等；`PriorityCard` 失败后刷新 config baseline；`StreamList` 排除 `past`；`NetworkPanel` 中性「依赖检查中」。全部落位 ✅

## 2. 标准轴（规范 + 缺陷 + 打假 3 问）

- 6 文件均 `'use client'`；零 Semi `Modal/SideSheet` 直引（FaceAuthModal 走 `FormDialog`）；零裸 `fetch`；零 `any`/`@ts-ignore`/`eslint-disable`；零 `console.*` 残留；零权限回归 ✅
- **StatusCards 死循环问答**：`StatusCards.tsx:103-108` 先写 ref 再 `onRefresh()`。后端在 `lock_till` 过 1 秒仍返回同一 `lock_till` 时，deps（`lockRemaining`/`lockTill`）不变且 ref 命中 → 只触发一次，不循环；新封禁 `lock_till` 不同 → 正常再触发一次 ✅（`onRefresh` 每渲染换身份，但被 ref 兜住）
- **PriorityCard 问答**：`ShellFooter.tsx:37-47` 用 `try/catch` 包住 `await onOk()`，`throw saveError` 被吞、弹窗不关、Toast 不被冲掉 ✅。`void config.mutate()` 属全仓 18 处同款写法（`grep` 实测），无用户可见故障。
- **打假 3 问**：① 无写死常量/样例顶真实数据——`storage_error`、`lock_till`、`deps.ready`、`status` 均为后端真实字段（`crates/.../setup.rs:23,34`、`stream_list/filters.rs:60-101` 的兜底 `true` 确实会放行 `past`）；② 按钮真发请求：`relaySetupQrCode`→`/v1/relay/setup/qrcode`、`relaySetupPollLogin`→`/setup/poll-login`（`app/lib/relay.ts:1309,1315`），`onRefresh`→`status.mutate()`；③ 声称的 `path:line` 全在 `page.tsx`/`setup/page.tsx` 实际挂载路径上。

## 3. 问题清单（P0/P1：无；P2 不阻塞）

- **P2-1 `NetworkPanel.tsx:52`**：`deps` 请求失败时标签永久显示「依赖检查中」，与下方 `RelayError` 语义冲突。最小修法：`deps.error ? '依赖未知' : (deps.data ? … : '依赖检查中')`。
- **P2-2 `Wizard.tsx:216`**（防御性，当前不可达）：`finally` 只在 `seq` 未变时清 `loadingQr`；若将来在 QR 请求飞行中新增 `stopPolling()` 调用（如取消按钮/切步），`loadingQr` 会永久为 true。最小修法：`stopPolling` 内补 `setLoadingQr(false)`。当前无此调用路径，故不阻塞。
- **P2-3 `PriorityCard.tsx:100`**：若连 config 重拉也失败，`void` 丢弃的 promise 可能产生 unhandled rejection（仅控制台噪音，`config.error` 会走 `RelayError`）。最小修法：`config.mutate().catch(() => {})`；与全仓惯例一致，可不动。

## 4. 条件模式

- **决策一致性**：未触发。r2 只改 UI 状态与清理逻辑，未动公共接口、数据模型、路由或权限。
- **证据真实性**：已触发并核对。`storage_error`、`status="past"`、`lock_till` 均在 Rust 侧有真实来源，无凭空字段。

## 5. 结论

P1-1 已彻底清零，7 条 P2 无回归，双锚点/白名单/署名/红线全通过 → **NO_BLOCK**。三条 P2 可留到后续小修，不阻塞交付。

未做：未跑任何验收/构建命令（放行者职责）；未写入任何文件（本机为隔离 worktree，报告由编排者归档至 `docs/work/P3-02/review-r2.md`）。风险：建造者 verify 日志未随材料到达，本轮结论仅基于源码与 git 指纹。
