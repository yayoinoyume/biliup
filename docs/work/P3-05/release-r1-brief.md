# P3-05 独立放行验收任务书（r1：推流统计与开播日历 + 实时日志 + .gitignore 放行）

你是独立放行者（**严禁**修改任何仓库源码、**严禁**提交/推送/合并、**严禁**改写 `package-lock.json`）。你必须在本隔离 worktree 干净 detached HEAD 上原样执行冻结验收命令，最终回复**首行必须是**单行 JSON 裁决（供编排者写入 `docs/work/P3-05/verdict.jsonl`），正文给出完整实测证据。

## 0. 验前 / 验后双锚点与合规核验（myers 口径）
1. 执行 `git fetch origin task/phase3/P3-05 && git checkout --detach 261b359c2aae2aec8852b135d6396238b6d1689f`，验前与验后各核验一次以下指纹，必须完全一致：
   - `HEAD == 261b359c2aae2aec8852b135d6396238b6d1689f`
   - `HEAD^1 == 5e041ccea3793ac33218d1f5292fa1db1568b459`；`HEAD~2 == 6a2953ac5e2d477f43252515e1b656236e265926`
   - `git rev-parse HEAD^{tree} == e2d0788505b0510907b2cd70fc225984d5c99fe9`
   - `git -c diff.algorithm=myers diff 6a2953ac5e2d477f43252515e1b656236e265926..261b359c2aae2aec8852b135d6396238b6d1689f | sha256sum == a4455be0a49a12dccfd05724f0d02192d6e3f58370fb8ac835d5e24971b2f309`
   - `git status --porcelain` 空（验收完成后若生成未跟踪临时文件需先确认不污染已跟踪文件并确保 `git status --porcelain` 干净，注意 `node_modules/`、`.next/`、`out/` 已被 `.gitignore` 忽略）
   - `git diff --check 6a2953ac5e2d477f43252515e1b656236e265926..261b359c2aae2aec8852b135d6396238b6d1689f` exit=0
2. 白名单核验：`git diff --name-only 6a2953ac5e2d477f43252515e1b656236e265926..261b359c2aae2aec8852b135d6396238b6d1689f` 恰好 17 个文件（`.gitignore` + 14 个 `app/(app)/relay/analytics/*` + 2 个 `app/(app)/relay/logs/*`），零改动共享底座或依赖；`.gitignore` 放行验证：`git check-ignore -v app/(app)/relay/logs/page.tsx` 与 `git check-ignore -v app/(app)/relay/logs/logs.module.scss` 均无输出、exit=1。
3. Git 署名与远端：两笔提交的 Author/Committer 邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`；`git ls-remote --heads origin master feat/relay-integration task/phase3/P3-01 task/phase3/P3-05` 确认 `master=98370ec7cdfbc12003f945f3d529b3e173b1f9e2`、`feat/relay-integration=2a23793f3ea6d7121e8c6f007addc471f810fa3f`、`task/phase3/P3-01=6a2953ac5e2d477f43252515e1b656236e265926`、`task/phase3/P3-05=261b359c2aae2aec8852b135d6396238b6d1689f`。

## 1. 冻结验收命令（逐字节核验 + 原样实测）
1. 若缺少 `node_modules`，先执行 `timeout 300 npm ci`（严禁修改 `package-lock.json`）。
2. 将以下单行命令（末尾含单个换行符，严格 **310 字节**，SHA256 严格等于 **`78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d`**）写入临时文件（放在 `/tmp` 下，验后删除，不污染工作树）并先核验 `wc -c` 与 `sha256sum`：
```bash
npm run build && npx tsc --noEmit && npx eslint --max-warnings=0 "app/lib/relay*.ts" "app/ui/relay" "app/(app)/relay" && test -f out/relay.html && test -f out/relay/setup.html && test -f out/relay/manage.html && test -f out/relay/settings.html && test -f out/relay/analytics.html && test -f out/relay/logs.html
```
3. 使用外层 `timeout 300 bash <cmdfile>` 原样执行并记录精确退出码、耗时（秒）及 6 个导出 HTML 文件大小（确认全部非空），验后删除 `/tmp` 临时命令文件并核对无残留子进程、工作树干净。

## 2. 放行裁决与输出格式
- 全部双锚点、白名单、`.gitignore` 放行、署名、远端引用、命令 SHA256 校验与冻结命令实测 `exit=0`（6 个 HTML 均非空、0 error、0 warning）且无越界/残留 → 判 **`PASS`**；否则判 **`FAIL`**。
- 回复**第一行**必须是合法单行 JSON（无 Markdown 代码块包裹）：
  `{"task_id":"P3-05","round":"r1","verdict":"PASS","head":"261b359c2aae2aec8852b135d6396238b6d1689f","base":"6a2953ac5e2d477f43252515e1b656236e265926","tree":"e2d0788505b0510907b2cd70fc225984d5c99fe9","diff_sha256":"a4455be0a49a12dccfd05724f0d02192d6e3f58370fb8ac835d5e24971b2f309","frozen_cmd_sha256":"78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d","exit_code":0,"elapsed_secs":0,"verified_at":"<ISO>","unverified":["..."]}`（按实测值填写 `verdict`/`exit_code`/`elapsed_secs`/`verified_at`/`unverified`）。
- 正文附完整实测证据与「未核边界」。
