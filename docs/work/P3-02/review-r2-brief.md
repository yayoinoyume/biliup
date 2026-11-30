# P3-02 独立只读复审任务书（r2：核验 r1 BLOCK 唯一 P1 + 7 条 P2 清零且零回归）

你是独立只读审查者（**严禁**修改任何仓库文件，**严禁**提交/推送，**严禁**安装依赖或跑重型构建；最终回复正文第一行必须是 `VERDICT: NO_BLOCK` 或 `VERDICT: BLOCK`，由编排者归档至 `docs/work/P3-02/review-r2.md`）。

## 0. 审前/审后双锚点与合规硬核验（myers 口径）
1. 进入仓库后执行 `git fetch origin task/phase3/P3-02 && git checkout --detach 3c180f154a8b0133eaac45d0f6bfab3bfcd976b2`；审前与审后各核验一次以下指纹，必须严格一致：
   - `HEAD == 3c180f154a8b0133eaac45d0f6bfab3bfcd976b2`
   - `HEAD^1 == 0667984f9d6469da4799feb9c85581f95ba6b2aa`；`HEAD~2 == 6a2953ac5e2d477f43252515e1b656236e265926`（共 2 提交，直连已放行 P3-01 底座，无 rebase/force）
   - `git rev-parse HEAD^{tree} == 513b39f51d33b2ebd687b46479bf54695a7ecb8f`
   - 总 diff：`git -c diff.algorithm=myers diff 6a2953ac5e2d477f43252515e1b656236e265926..3c180f154a8b0133eaac45d0f6bfab3bfcd976b2 | sha256sum == 20ad4d1dc1795e154872172bf9e2c1a613ba3646dcbfa1e2da74352324d5e990`
   - r2 增量 diff：`git -c diff.algorithm=myers diff 0667984f9d6469da4799feb9c85581f95ba6b2aa..3c180f154a8b0133eaac45d0f6bfab3bfcd976b2 | sha256sum == cdbc567eb295d52c70200c82c2813f81230a193a896133a418e774b530cffd34`
   - `git status --porcelain` 空；`git diff --check 6a2953ac5e2d477f43252515e1b656236e265926..3c180f154a8b0133eaac45d0f6bfab3bfcd976b2` exit=0
2. 白名单与零越界核验：
   - `git diff --name-only 6a2953ac5e2d477f43252515e1b656236e265926..3c180f154a8b0133eaac45d0f6bfab3bfcd976b2` 仍仅包含原 12 个白名单文件；
   - `git diff --name-only 0667984f9d6469da4799feb9c85581f95ba6b2aa..3c180f154a8b0133eaac45d0f6bfab3bfcd976b2` 仅包含 6 个文件：`FaceAuthModal.tsx`, `NetworkPanel.tsx`, `PriorityCard.tsx`, `StatusCards.tsx`, `StreamList.tsx`, `Wizard.tsx`；
   - 零改动任何共享底座或依赖文件。
3. Git 署名与远端分支核验：
   - r2 提交 Author 与 Committer 邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`；
   - `git ls-remote --heads origin master feat/relay-integration task/phase3/P3-01 task/phase3/P3-02` 确认 `master=98370ec7cdfbc12003f945f3d529b3e173b1f9e2`、`feat/relay-integration=2a23793f3ea6d7121e8c6f007addc471f810fa3f`、`task/phase3/P3-01=6a2953ac5e2d477f43252515e1b656236e265926`、`task/phase3/P3-02=3c180f154a8b0133eaac45d0f6bfab3bfcd976b2`。

## 1. r2 必核清单（逐行对照源码实证）
1. **[P1-1 清零验证] `app/(app)/relay/setup/Wizard.tsx` 扫码轮询竞态与清理**：
   - 逐行追踪 `aliveRef`、`pollSeqRef`、`stopPolling()`、`startPolling(authCode, seq)`、`requestQrCode()` 以及卸载 cleanup：
     - 场景 A：`pollTimer.current = null` 且 `relaySetupPollLogin` 飞行中时离开页面 → 返回后是否 100% 拦截、绝不重建 timer 也不 setState？
     - 场景 B：`relaySetupQrCode()` 飞行中离开页面 → 返回后是否 100% 拦截、绝不启动轮询？
     - 场景 C：连续快速点击「重新获取二维码」→ 旧链是否因 `seq !== pollSeqRef.current` 彻底作废，且 `loadingQr` 不会被旧请求的 `finally` 误提前置 false？
     - 场景 D：登录成功/二维码过期/出错终态及切步时，`polling` 与 timer 是否干净收敛？
2. **[7 条 P2 清零与防回归核验]**：
   - `FaceAuthModal.tsx`：确认 `styles.monoHint` 引自 `@/app/ui/relay/relay.module.scss` 且该类确实存在，无样式错位；
   - `Wizard.tsx`：`storage_error` 非空时顶部渲染 danger Banner，且不会同时误报“首次配置已完成”；`login.error` 非空时展示 `RelayError` 与「登录状态未知」，不再误报“尚未登录”；
   - `StatusCards.tsx`：**重点防死循环检查**——`refreshedLockRef` 按 `lock_till` 幂等触发一次 `onRefresh()`：若后端在 `lock_till` 刚过 1 秒内仍返回相同 `lock_till`（仍锁定），会不会反复触发 `onRefresh`？若发生新一次封禁（不同 `lock_till`），还能正常再次触发吗？
   - `PriorityCard.tsx`：保存失败（如 409）时 `catch` 触发 `void config.mutate()`，是否存在未捕获 rejection 或打断用户错误提示的问题？
   - `StreamList.tsx`：`item.status !== 'past'` 排除已结束直播的「切台」按钮，不影响 live/upcoming；
   - `NetworkPanel.tsx`：`deps.data` 加载中显示中性「依赖检查中」，加载完按 `ready` 显示就绪/待补。
3. **[红线复核]**：6 个增量文件保持 `'use client'`、零 Semi `Modal/SideSheet` 直引、零裸 `fetch`、零 `any` / `@ts-ignore` / `eslint-disable`、零权限回归。

## 2. 裁决标准
- 若 P1-1 彻底清零、7 条 P2 无回归、全部双锚点/白名单/红线通过 → 输出 `VERDICT: NO_BLOCK`；
- 否则输出 `VERDICT: BLOCK` 并给出精确 `文件:行号`、因果推演与最小修复方案。
