# P3-04 修复任务书（r2：彻底清零 r1 审查 P0-1 加密备份恢复闭环 + 高价值 P2）

独立只读审查者（`P3-04-reviewer-r1`）对 `7d8841b9cbbc5723dcd7710d5abe91ff7d503891` 给出 `VERDICT: BLOCK`（**P0=1，P1=0**）。请在**当前 `task/phase3/P3-04` 分支**上直接追加一个干净的修复提交（**严禁** `--force`、**严禁** `rebase/amend` 改写已推送历史，确保新提交 `HEAD^1 == 7d8841b9cbbc5723dcd7710d5abe91ff7d503891`），全部改动继续严格限制在 `app/(app)/relay/settings/**` 原 18 文件白名单内（零改动后端、共享底座、依赖或其他页卡文件）。

## 1. 必须修复（P0-1：不改后端，前端完整打通“空目录恢复”闭环并消除“已配置实例必 409”死操作）
审查者查明的完整因果链：
- 后端 `storage::restore_backup`（`crates/biliup-relay/src/storage/mod.rs:533-540`）基于安全保护，**仅允许在空数据目录（无 `config.json` 与 `cookies.json`，即 `status.configured === false`）执行恢复**，已配置实例固定返回 HTTP 409 `AlreadyExists`。
- 当前 `settings/page.tsx:29,63` 强依赖 `relayGetConfig()` 返回 `data` 才渲染全部 Tabs（含「存储与备份」Tab），导致：① 首次安装/空目录用户从 `/relay/setup` 点「从加密备份恢复」跳到 `/relay/settings` 时根本看不到 `StoragePanel`；② 已配置实例能看到恢复按钮，但点了 100% 必报 409！

**精准修复方案（严格在 18 文件白名单内完成闭环）**：
1. **解耦 `settings/page.tsx` 与 `relayGetConfig()`（同时把 `useSWR` 移入 `PermissionGate perm="relay.config"` 内部，顺手解决 P2-14）**：
   - 支持 URL 查询串 `?tab=storage`（或类似 `tab` 参数，用 `Suspense` 包裹 `useSearchParams` 兼容 Next 静态导出）；
   - 当 `relayGetConfig()` 失败/无配置（例如新安装空数据目录，此时 `config.json` 尚不存在）时，**不要把整个设置页锁死在错误空屏**！仍然渲染页面与「存储与备份」Tab（当配置缺失时默认切到「存储与备份」Tab，其余依赖 `config` 的 Tab 显示清晰提示“尚未完成初始化，请先前往首次配置向导或在下方恢复加密备份”并提供重试与前往 `/relay/setup` 链接），使空数据目录用户可直接进入 `StoragePanel` 恢复备份；恢复成功后 `onRestored` 触发 `config.mutate()` 与存储状态刷新，全部配置页即刻可用！
2. **在 `StoragePanel.tsx` 严格按 `status.configured` 分流恢复能力**：
   - 当 `status.configured === true`（实例已有配置）时：**禁用恢复上传/提交按钮**，并给出明确中文说明 Banner：“当前实例已存在配置；为防误覆盖生产数据，后端仅允许在空数据目录（首次安装/清空数据目录后）恢复加密备份。如需导出当前配置，请使用上方「导出加密备份」。”——彻底消除必报 409 的死按钮；
   - 当 `status.configured === false`（且 `status.ready` 正常）时：完整开放加密备份恢复（文件 ≤ 32MiB、`fileToBase64`、口令非空且 ≥ 12 位、`FormDialog` 二次确认、调用 `relayStorageRestore`，恢复成功后清空口令、重置 file input DOM value（清 ref）并调用 `onRestored` 刷新 `config` 与存储状态）。

## 2. 顺手一起修复的高价值 P2（零越界，每项极简稳健）
1. **`ProviderCredentials.tsx:134-150`**：补齐 Holodex JWT 清除能力（接入 `clearRequested`/`onClearChange` 并在清除时提交 `holodex_jwt: ""`），或与文案严格一致，消除“文案声称有清除按钮但实际无法清除”的矛盾。
2. **`BannedKeywords.tsx:20-23`**：保存前对关键词列表保序去重（`[...new Set(...)]`），与文案一致。
3. **`PlayerFilter.tsx:33-36, 87-105`**：加载中禁用输入避免覆盖用户刚输入内容；当 GET 失败时不自动把网络/权限错误伪装成“文档不存在”，而是显式展示错误并提供「按新文档（修订号 0）创建」显式按钮供用户确认后再进入创建表单。
4. **`WarningExempt.tsx:62-90`**：当 `exempt_channel_catalog` 为空数组且当前已选豁免列表非空时，禁止保存并提示“频道目录加载失败，已禁止保存以防误清空豁免名单，请刷新重试”；同时保留历史未知违规原因 id 原样回传（不静默丢弃）。
5. **`shared.tsx:127-145`**：把“配置写入成功”和 `await onSaved()`（刷新配置）拆开处理，刷新失败只弹 warning Toast，不误报成“保存失败”。
6. **`BiliAccountPanel.tsx:51-80, 157`**：把 `setInterval(async)` 改为串行递归 `setTimeout`（含卸载/取消守卫，防止单次请求超过 2 秒产生并发轮询）；将文案中的内部标识 `relaySetupStatus`/`config.json`/`cookies.json` 改为用户易懂的中文描述。
7. **`YoutubeCookies.tsx:120-140`**：清除确认弹窗打开期间发生 409/错误时，在弹窗内清晰展示错误（或冲突时关闭弹窗聚焦 banner），不被弹窗遮挡。
8. **`settings.module.scss:110`**：对二维码白底 `#fff` 补充清晰注释说明为何保留纯白背景（保障深色主题下手机扫码识别率）。

## 3. 自检、提交与汇报要求
1. 重跑**同一条 310 字节冻结验收命令**（SHA256 `78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d`，外层 `timeout 300`），必须 **exit=0**，零 error、零 warning、6 个 HTML 非空。
2. 核验 `git status --porcelain` 空、`git diff --check 6a2953ac5e2d477f43252515e1b656236e265926..HEAD` exit=0、`git diff --name-only 6a2953ac5e2d477f43252515e1b656236e265926..HEAD` 100% 仍在原 18 文件白名单内、`git log -1 --format=fuller` Author/Committer 邮箱为 `111715843+yayoinoyume@users.noreply.github.com`。
3. 正常推送（无 `--force`）：`timeout 90 git push origin HEAD:refs/heads/task/phase3/P3-04`。
4. 回报必含：新 `HEAD`、`HEAD^1`（须为 `7d8841b9cbbc5723dcd7710d5abe91ff7d503891`）、`HEAD^{tree}`、`git -c diff.algorithm=myers diff 6a2953ac5e2d477f43252515e1b656236e265926..HEAD | sha256sum`（总 diff 指纹）与 `git -c diff.algorithm=myers diff 7d8841b9cbbc5723dcd7710d5abe91ff7d503891..HEAD | sha256sum`（r2 增量指纹）、逐条修复对照（文件:行号）、冻结验收命令实测输出与耗时、`ls-remote` 核对。
