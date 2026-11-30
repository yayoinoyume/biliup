# P3-02 独立放行验收任务书（r1：转播总览 + 人脸认证 + 首次配置向导）

你是独立放行者（**严禁**修改任何仓库源码、**严禁**提交/推送/合并、**严禁**改写 `package-lock.json`、**严禁**向任何其他工作区目录写入 `verdict.jsonl`）。你必须在本隔离 worktree 干净 detached HEAD 上原样执行冻结验收命令，最终回复**第一行必须是**合法单行 JSON 裁决（由编排者归档至 `docs/work/P3-02/verdict.jsonl`），正文给出完整实测证据。

## 0. 验前 / 验后双锚点与合规核验（myers 口径）
1. 执行 `git fetch origin task/phase3/P3-02 && git checkout --detach 3c180f154a8b0133eaac45d0f6bfab3bfcd976b2`，验前与验后各核验一次以下指纹，必须完全一致：
   - `HEAD == 3c180f154a8b0133eaac45d0f6bfab3bfcd976b2`
   - `HEAD^1 == 0667984f9d6469da4799feb9c85581f95ba6b2aa`；`HEAD~2 == 6a2953ac5e2d477f43252515e1b656236e265926`
   - `git rev-parse HEAD^{tree} == 513b39f51d33b2ebd687b46479bf54695a7ecb8f`
   - `git -c diff.algorithm=myers diff 6a2953ac5e2d477f43252515e1b656236e265926..3c180f154a8b0133eaac45d0f6bfab3bfcd976b2 | sha256sum == 20ad4d1dc1795e154872172bf9e2c1a613ba3646dcbfa1e2da74352324d5e990`
   - `git status --porcelain` 空（注意 `node_modules/`、`.next/`、`out/` 已被 `.gitignore` 忽略）；`git diff --check 6a2953ac5e2d477f43252515e1b656236e265926..3c180f154a8b0133eaac45d0f6bfab3bfcd976b2` exit=0
2. 白名单核验：`git diff --name-only 6a2953ac5e2d477f43252515e1b656236e265926..3c180f154a8b0133eaac45d0f6bfab3bfcd976b2` 恰好 12 个文件（`app/(app)/relay/page.tsx`、`app/(app)/relay/setup/{page.tsx,Wizard.tsx}`、`app/(app)/relay/components/{FaceAuthModal.tsx,HolodexLoginModal.tsx,NetworkPanel.tsx,PriorityCard.tsx,StatusCards.tsx,StreamList.tsx,keys.ts,relay-overview.module.scss,ui.tsx}`），零改动共享底座或依赖。
3. Git 署名与远端：两笔提交的 Author/Committer 邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`；`git ls-remote --heads origin master feat/relay-integration task/phase3/P3-01 task/phase3/P3-02` 确认 `master=98370ec7cdfbc12003f945f3d529b3e173b1f9e2`、`feat/relay-integration=2a23793f3ea6d7121e8c6f007addc471f810fa3f`、`task/phase3/P3-01=6a2953ac5e2d477f43252515e1b656236e265926`、`task/phase3/P3-02=3c180f154a8b0133eaac45d0f6bfab3bfcd976b2`。

## 1. 冻结验收命令（逐字节核验 + 原样实测）
1. 若缺少 `node_modules`，先执行 `timeout 300 npm ci`（严禁修改 `package-lock.json`，核对前后 `package-lock.json` sha256 一致）。
2. 将以下单行命令原文（**无尾换行**，用 `printf '%s'` 写入 `/tmp/p302-verify.cmd`，严格 **310 字节**，SHA256 严格等于 **`78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d`**）先核验 `wc -c` 与 `sha256sum`：
```bash
npm run build && npx tsc --noEmit && npx eslint --max-warnings=0 "app/lib/relay*.ts" "app/ui/relay" "app/(app)/relay" && test -f out/relay.html && test -f out/relay/setup.html && test -f out/relay/manage.html && test -f out/relay/settings.html && test -f out/relay/analytics.html && test -f out/relay/logs.html
```
3. 使用外层 `timeout 300 bash /tmp/p302-verify.cmd` 原样执行，记录精确退出码、耗时（秒）及 6 个导出 HTML 文件字节数（确认全部非空）；验后删除 `/tmp/p302-verify.cmd` 并确认无残留子进程、工作树干净。

## 2. 放行裁决与输出格式
- 全部双锚点、白名单、署名、远端引用、命令 SHA256 校验与冻结命令实测 `exit=0`（6 个 HTML 均非空、0 error、0 warning）且无越界/残留 → 判 **`PASS`**；否则判 **`FAIL`**。
- 回复**第一行**必须是合法单行 JSON（无 Markdown 代码块包裹）：
  `{"task_id":"P3-02","round":"r1","verdict":"PASS","head":"3c180f154a8b0133eaac45d0f6bfab3bfcd976b2","base":"6a2953ac5e2d477f43252515e1b656236e265926","tree":"513b39f51d33b2ebd687b46479bf54695a7ecb8f","diff_sha256":"20ad4d1dc1795e154872172bf9e2c1a613ba3646dcbfa1e2da74352324d5e990","frozen_cmd_sha256":"78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d","exit_code":0,"elapsed_secs":0,"verified_at":"<ISO>","unverified":["..."]}`（按实测值填写）。
- 正文附完整实测证据与「未核边界」。
