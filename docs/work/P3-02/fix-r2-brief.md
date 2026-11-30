# P3-02 修复任务书（r2：清零 r1 审查 1 个 P1 及 7 条高价值 P2）

独立只读审查者（`P3-02-reviewer-r1`）对 `0667984f9d6469da4799feb9c85581f95ba6b2aa` 给出 `VERDICT: BLOCK`（**P0=0，仅 P1=1**）。请在**当前 `task/phase3/P3-02` 分支**上直接追加一个干净的修复提交（**严禁** `--force`、**严禁** `rebase/amend` 改写已推送历史，确保新提交 `HEAD^1 == 0667984f9d6469da4799feb9c85581f95ba6b2aa`），全部改动继续严格限制在 `P3-02` 原 12 文件白名单内（零改动共享底座、依赖或其它页卡文件）。

## 1. 必须修复（P1-1）

1. **[P1-1] 扫码轮询在「卸载竞态」与「重新获取二维码竞态」下不会停止**
   - 位置：`app/(app)/relay/setup/Wizard.tsx:128-135, 156-163, 183-187`。
   - 原因：`pollTimer.current = null` 后发 `relaySetupPollLogin`（或 `relaySetupQrCode` 在飞行中）时若离开页面，卸载 cleanup 看到 timer 为 null 无法拦截，请求返回后会在已卸载组件上继续每 2 秒 `startPolling` 直到二维码过期。
   - **最小修法**：
     - 维护 `aliveRef = useRef(true)`（effect mount 置 `true`、cleanup 置 `false` 并清 timer）与递增 `pollSeqRef = useRef(0)`（每次重新拉二维码/停止轮询时递增）；
     - 在 `relaySetupQrCode()` await 之后、定时器回调首行、`relaySetupPollLogin()` await 之后（setState 与递归 `startPolling` 之前），统一检查 `if (!aliveRef.current || seq !== pollSeqRef.current) return;`，彻底杜绝卸载后尾流请求和重复轮询链。

## 2. 顺手一起修复的高价值 P2（零越界，每项 1~5 行）
1. **`components/FaceAuthModal.tsx:60`**：`pageStyles.monoHint` 在 `relay-overview.module.scss` 中不存在（它在 `app/ui/relay/relay.module.scss`），改为正确的 `styles.monoHint`（或补齐局部样式类），防止长验证链接撑破弹窗。
2. **`setup/Wizard.tsx`**：当 `setup.data?.storage_error` 非空时，在顶部显式展示 danger `Banner` 提示存储不可用，避免把「存储错误导致 `needs_setup=false`」误报成「首次配置已完成」。
3. **`components/StatusCards.tsx:98-100`**：封禁倒计时归零（`lockRemaining === 0`）时，用 ref 按 `lock_till` 幂等触发一次 `onRefresh()`（严禁死循环），让封禁结束自动收敛可开播。
4. **`components/PriorityCard.tsx:126-135`**：保存报错（特别是 409 冲突）时，在 `catch` 中也执行 `void config.mutate()` 刷新最新基线。
5. **`components/StreamList.tsx:216`**：切台按钮渲染条件补上 `item.status !== 'past'`，不为已结束直播渲染「切台」。
6. **`components/NetworkPanel.tsx:34`**：`deps.data` 尚未加载完成时显示中性标签「依赖检查中」，避免加载中误显橙色「依赖待补」。
7. **`setup/Wizard.tsx:358`**：当 `login.error` 存在时呈现错误提示（复用 `RelayError`），避免接口失败时误显示「尚未登录」。
（注：指向 `/relay/settings` 的入口文案**保持不动**，因为 `P3-04` 并行已交付完整设置页，合流后即刻生效。）

## 3. 自检、提交与汇报要求
1. 重跑**同一条 310 字节冻结验收命令**（SHA256 `78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d`，外层 `timeout 300`），必须 **exit=0**，零 error、零 warning、6 个 HTML 非空。
2. 核验 `git status --porcelain` 空、`git diff --check 6a2953ac5e2d477f43252515e1b656236e265926..HEAD` exit=0、`git diff --name-only 6a2953ac5e2d477f43252515e1b656236e265926..HEAD` 100% 仍在原 12 文件白名单内、`git log -1 --format=fuller` Author/Committer 邮箱为 `111715843+yayoinoyume@users.noreply.github.com`。
3. 正常推送（无 `--force`）：`timeout 90 git push origin HEAD:refs/heads/task/phase3/P3-02`。
4. 回报必含：新 `HEAD`、`HEAD^1`（须为 `0667984f9d6469da4799feb9c85581f95ba6b2aa`）、`HEAD^{tree}`、`git -c diff.algorithm=myers diff 6a2953ac5e2d477f43252515e1b656236e265926..HEAD | sha256sum`（总 diff 指纹）与 `git -c diff.algorithm=myers diff 0667984f9d6469da4799feb9c85581f95ba6b2aa..HEAD | sha256sum`（r2 增量指纹）、逐条修复对照（文件:行号）、冻结验收命令实测输出与耗时、`ls-remote` 核对。
