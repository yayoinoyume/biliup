# P3-04 独立只读复审任务书（r2：核验 r1 BLOCK 唯一 P0-1 加密备份恢复闭环 + 8 条 P2 清零且零回归）

你是独立只读审查者（**严禁**修改任何仓库文件，**严禁**提交/推送，**严禁**安装依赖或跑重型构建；最终回复正文第一行必须是 `VERDICT: NO_BLOCK` 或 `VERDICT: BLOCK`，由编排者归档至 `docs/work/P3-04/review-r2.md`）。

## 0. 审前/审后双锚点与合规硬核验（myers 口径）
1. 进入仓库后执行 `git fetch origin task/phase3/P3-04 && git checkout --detach 89babbcdd7044cff74d7941d32d444bd6a8a3c22`；审前与审后各核验一次以下指纹，必须严格一致：
   - `HEAD == 89babbcdd7044cff74d7941d32d444bd6a8a3c22`
   - `HEAD^1 == 7d8841b9cbbc5723dcd7710d5abe91ff7d503891`；`HEAD~2 == 6a2953ac5e2d477f43252515e1b656236e265926`（共 2 提交，直连已放行 P3-01 底座，无 rebase/force）
   - `git rev-parse HEAD^{tree} == e4227abe3f1e65e27049be5c350e63459b24bffb`
   - 总 diff：`git -c diff.algorithm=myers diff 6a2953ac5e2d477f43252515e1b656236e265926..89babbcdd7044cff74d7941d32d444bd6a8a3c22 | sha256sum == bc462ed43ba6f47bef73e75c20e4f79947347588e0a5a59080856c05db12d67a`
   - r2 增量 diff：`git -c diff.algorithm=myers diff 7d8841b9cbbc5723dcd7710d5abe91ff7d503891..89babbcdd7044cff74d7941d32d444bd6a8a3c22 | sha256sum == c87f2fbbc25d5c4404af0474eb2b7117e897dde00657e4f7114049c122a01595`
   - `git status --porcelain` 空；`git diff --check 6a2953ac5e2d477f43252515e1b656236e265926..89babbcdd7044cff74d7941d32d444bd6a8a3c22` exit=0
2. 白名单与零越界核验：
   - `git diff --name-only 6a2953ac5e2d477f43252515e1b656236e265926..89babbcdd7044cff74d7941d32d444bd6a8a3c22` 仍仅包含原 18 个白名单文件（100% 位于 `app/(app)/relay/settings/**`）；
   - 零改动后端、共享底座、依赖或其他页卡文件。
3. Git 署名与远端分支核验：
   - r2 提交 Author 与 Committer 邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`；
   - `git ls-remote --heads origin master feat/relay-integration task/phase3/P3-01 task/phase3/P3-04` 确认 `master=98370ec7cdfbc12003f945f3d529b3e173b1f9e2`、`feat/relay-integration=2a23793f3ea6d7121e8c6f007addc471f810fa3f`、`task/phase3/P3-01=6a2953ac5e2d477f43252515e1b656236e265926`、`task/phase3/P3-04=89babbcdd7044cff74d7941d32d444bd6a8a3c22`。

## 1. r2 必核清单（逐行对照仓库 Rust 源码实证）
1. **[P0-1 清零验证] `settings/page.tsx` + `StoragePanel.tsx` 空目录恢复闭环与已配置防 409**：
   - 核查 `useSWR` 已移入 `PermissionGate perm="relay.config"` 内部（Viewer 不再触发 `/config` 请求）；`useSearchParams` 被 `Suspense` 包裹兼容静态导出，支持 `?tab=` 查询串；
   - 核查 `relayGetConfig()` 失败/无配置时页面不锁死：自动默认选中「存储与备份」Tab，其余 5 个依赖 `config` 的 Tab 渲染清晰引导 + 重试 + 前往 `/relay/setup` 链接；
   - 核查 `StoragePanel.tsx`：`status.configured === true` 时禁用上传/口令/提交并展示清晰提示，彻底消除已配置实例必 409 死操作；`status.configured === false`（且 `status.ready`）时开放恢复（≤32MiB、口令 ≥12、`FormDialog` 二次确认、恢复成功清空口令+重置 file input DOM ref+调用 `onRestored` 刷新 config 与 storage）；
   - 核查边缘场景：若仅存在 `cookies.json`（无 `config.json`）导致后端返 409 时，前端是否能清晰显示后端错误提示而不静默吞掉或卡死（此边缘差异记 P2 即可，确认不崩不吞错）。
2. **[8 条 P2 清零与防回归核验]**（尤其重点核查第 1、3、4、6 项）：
   - **重点 1（`ProviderCredentials.tsx`）**：对照 `crates/biliup-relay/src/webui/api/config.rs`，确认提交 `holodex_jwt: ""` 是否真的是后端合法的“清除 JWT”语义（还是后端需要 `clear_holodex_jwt: true` 或拒绝空串？必须查 Rust 源码给出行号实证！）；
   - **`BannedKeywords.tsx`**：保存前保序去重 `[...new Set(...)]`，不破坏 `expected` 比对；
   - **`PlayerFilter.tsx`**：加载中不渲染可编辑表单；GET 失败显示错误 + 显式「按新文档（修订号 0）创建」按钮，不再把网络/权限错误伪装成文档不存在；
   - **`WarningExempt.tsx`**：目录为空且已选非空时禁保存并给明确提示；未知违规原因原样保留不静默丢失；
   - **`shared.tsx`**：写入成功与 `after()` 刷新失败拆开处理，刷新失败只 warning Toast，不误报“保存失败”；
   - **重点 2（`BiliAccountPanel.tsx`）**：`setInterval(async)` 改为串行递归 `setTimeout`，逐行检查取消/卸载/重复生成二维码/终态收口时是否存在卸载竞态或定时尾流；文案已去除内部字段名；
   - **`YoutubeCookies.tsx`**：清除弹窗内可看到 409/错误 Banner，不被遮挡；
   - **`settings.module.scss`**：二维码 `#fff` 已加原因注释。
3. **[红线复核]**：全部 18 文件保持 `'use client'`、零 Semi `Modal/SideSheet` 直引、零裸 `fetch`、零 `any` / `@ts-ignore` / `eslint-disable`、零动态路由、零 Phase 4/5 与废弃项。

## 2. 裁决标准
- 若 P0-1 彻底清零、r2 增量未引入任何新的 P0/P1 回归（特别是 Holodex JWT 清除契约与 B 站扫码轮询清理均严密无误）、双锚点/白名单/红线全过 → 输出 `VERDICT: NO_BLOCK`；
- 否则输出 `VERDICT: BLOCK` 并给出精确 `文件:行号`、因果推演与最小修复方案。
