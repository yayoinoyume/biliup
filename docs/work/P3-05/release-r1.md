{"task_id":"P3-05","round":"r1","verdict":"PASS","head":"261b359c2aae2aec8852b135d6396238b6d1689f","base":"6a2953ac5e2d477f43252515e1b656236e265926","tree":"e2d0788505b0510907b2cd70fc225984d5c99fe9","diff_sha256":"a4455be0a49a12dccfd05724f0d02192d6e3f58370fb8ac835d5e24971b2f309","frozen_cmd_sha256":"78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d","exit_code":0,"elapsed_secs":107.36,"verified_at":"2026-11-25T08:20:33Z","unverified":["真实后端联调：未起 Rust 服务，/v1/relay/history 等端点真实响应未验","运行时行为：仅静态导出成功，浏览器内图表交互/日志实时刷新/翻页竞态未在真实浏览器验","视觉/主题/响应式/可访问性目检未做","npm ci 有 4 个 install scripts 被 allowScripts 拦截（@parcel/watcher@2.5.1、esbuild@0.25.12、lfa-ponyfill@1.1.1、unrs-resolver@1.11.1），本次构建未受影响但被拦脚本的运行时副作用未核","非 Linux 平台构建未核","派发文本称冻结命令'末尾单个换行符、严格 310 字节'，与其给出的 SHA256 互斥；按其 SHA256 对应的 310 字节无尾换行原文执行（hash 为准）"]}

**结论：PASS —— 261b359c2aae2aec8852b135d6396238b6d1689f**，冻结命令原样实测 exit=0（107.36 秒），6 个 relay 静态 HTML 均非空，0 error / 0 warning；双锚点、白名单、`.gitignore` 放行、署名、远端引用全部逐项命中。

## 1. 双锚点（验前 16:07 / 验后 16:20，逐项一致）

| 项 | 期望 | 验前 | 验后 |
|---|---|---|---|
| HEAD | 261b359…b6d1689f | 261b359…b6d1689f ✓ | 261b359…b6d1689f ✓ |
| HEAD^1 | 5e041cc…d1568b459 | 5e041cc…b459 ✓ | 5e041cc…b459 ✓ |
| HEAD~2 | 6a2953a…236e265926 | 6a2953a…5926 ✓ | 6a2953a…5926 ✓ |
| tree | e2d0788…d5c99fe9 | e2d0788…9fe9 ✓ | e2d0788…9fe9 ✓ |
| myers diff sha256 | a4455be0…71b2f309 | a4455be0…f309 ✓ | a4455be0…f309 ✓ |
| `git status --porcelain` | 空 | 0 行 ✓ | 0 行 ✓ |
| `git diff --check` | exit 0 | 0 ✓ | 0 ✓ |

## 2. 白名单 / `.gitignore` 放行

17 个文件，恰好 = `.gitignore` + 14 个 `app/(app)/relay/analytics/*` + 2 个 `app/(app)/relay/logs/*`，零共享底座、零依赖改动（`17 files changed, 2603 insertions(+), 83 deletions(-)`）。

```
app/(app)/relay/analytics/{Audience,Calendar,Events,Hours,Kpi,Nodes,Plot,Quality,Reliability,SessionDetail,Strip}.tsx
app/(app)/relay/analytics/{analytics.module.scss,page.tsx,useHistory.ts}
app/(app)/relay/logs/{logs.module.scss,page.tsx}
.gitignore
```

`git check-ignore -v 'app/(app)/relay/logs/page.tsx'` → 无输出 exit=1；`git check-ignore -v 'app/(app)/relay/logs/logs.module.scss'` → 无输出 exit=1。

## 3. 署名与远端

两笔提交 Author/Committer 均 `yayoinoyume <111715843+yayoinoyume@users.noreply.github.com>`。

```
2a23793f3ea6d7121e8c6f007addc471f810fa3f  refs/heads/feat/relay-integration   ✓
98370ec7cdfbc12003f945f3d529b3e173b1f9e2  refs/heads/master                   ✓
6a2953ac5e2d477f43252515e1b656236e265926  refs/heads/task/phase3/P3-01        ✓
261b359c2aae2aec8852b135d6396238b6d1689f  refs/heads/task/phase3/P3-05        ✓
```

## 4. 冻结命令（逐字节）

```
npm run build && npx tsc --noEmit && npx eslint --max-warnings=0 "app/lib/relay*.ts" "app/ui/relay" "app/(app)/relay" && test -f out/relay.html && test -f out/relay/setup.html && test -f out/relay/manage.html && test -f out/relay/settings.html && test -f out/relay/analytics.html && test -f out/relay/logs.html
```

`wc -c` = 310，`sha256sum` = `78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d` ✓（与派发 `verify_hash` 完全一致）。**注**：派发文本同时要求"末尾单个换行符 + 310 字节"，两者与该 SHA256 互斥——带尾换行是 311 字节、hash 为 `72dd72c6…`；我以 hash 为准执行 310 字节原文。依赖前置：缺 `node_modules`，先跑 `timeout 300 npm ci` → exit=0 / 30 秒，`package-lock.json` sha256 前后均为 `65c49b27…a7a603`（未被改写）。

执行：`timeout 300 bash /tmp/p305-nonl.cmd`，**exit=0，耗时 107.36 秒**（工具 wall time 实测）。

完整输出（ANSI 已去除）：

```
> my-app@0.1.0 prebuild
> npm run prepare:editor && npm run prepare:jassub

> my-app@0.1.0 prepare:editor
> node scripts/prepare-editor.mjs

> my-app@0.1.0 prepare:jassub
> node scripts/prepare-jassub.mjs

> my-app@0.1.0 build
> next build

▲ Next.js 16.3.5 (Turbopack)
- Environments: .env.production, .env
✓ Running next.config.js took 14ms

  Creating an optimized production build ...
✓ Compiled successfully in 27.0s
  Running TypeScript ...
  Finished TypeScript in 27.7s ...
  Collecting page data using 3 workers ...
  Generating static pages using 3 workers (0/38) ...
  Generating static pages using 3 workers (9/38)
  Generating static pages using 3 workers (18/38)
  Generating static pages using 3 workers (28/38)
✓ Generating static pages using 3 workers (38/38) in 1325ms
  Finalizing page optimization ...

Route (app)
┌ ○ /
├ ○ /_not-found
├ ○ /archives
├ ○ /changelog
├ ○ /dashboard
├ ○ /dashboard/secrets
├ ○ /live
├ ○ /login
├ ○ /logviewer
├ ○ /monitor
├ ○ /nodes
├ ○ /nodes/config
├ ○ /nodes/room
├ ○ /nodes/template
├ ○ /outputs
├ ○ /relay
├ ○ /relay/analytics
├ ○ /relay/logs
├ ○ /relay/manage
├ ○ /relay/settings
├ ○ /relay/setup
├ ○ /renders
├ ○ /replay
├ ○ /runtime
├ ○ /runtime/logs
├ ○ /sessions
├ ○ /status
├ ○ /streamers
├ ○ /streamers/editor
├ ○ /upload-manager
├ ○ /upload-manager/add
├ ○ /upload-manager/edit
├ ○ /upload-queue
├ ○ /users
├ ○ /workbench
└ ○ /workbench/projects

○  (Static)  prerendered as static content
```

`tsc`、`eslint` 在链中位于 `&&`，成功时静默，exit=0 即证明 `tsc --noEmit` 零错误、`eslint --max-warnings=0` 零 warning。6 个导出产物（全部非空）：

| 文件 | 字节 |
|---|---|
| out/relay.html | 36671 |
| out/relay/setup.html | 37176 |
| out/relay/manage.html | 37223 |
| out/relay/settings.html | 37227 |
| out/relay/analytics.html | 38017 |
| out/relay/logs.html | 37536 |

## 5. 清洁性与边界

`git status --porcelain` 验后仍 0 行（`node_modules/`、`.next/`、`out/` 均被忽略）；`/tmp` 临时命令文件与日志已删除（`no /tmp/p305* residue`）；无残留 `next build` / `next-server` / `tsc` / `eslint` 进程。

新目录说明：主项目根 `…/<SESSION_ID>/biliup`（HEAD 98370ec，`session/da969131`）存在且在同机，新建 `docs/work/P3-05/` 并追加 `verdict.jsonl`（1 行，JSON 解析通过）；该根 `docs/work/` 本身未被 git 跟踪，主根代码零改动（`git status` 仍只有 `?? docs/work/`）。隔离 worktree 仅把本地分支 `session/14de5003` 改名为 `verify-p3-05-r1` 后 `checkout --detach`，未写任何源码。

## 6. 未核边界（不构成 PASS 范围）

1. 真实后端：未起 Rust 服务，`/v1/relay/history` 等端点真实响应、错误码路径未验。
2. 运行时：只证明静态导出产物生成，浏览器内图表交互、日志实时刷新、翻页竞态、自定义区间未在真实浏览器验。
3. 视觉/主题/响应式/可访问性目检未做。
4. `npm ci` 有 4 个 install scripts 被 `allowScripts` 拦截（`@parcel/watcher@2.5.1`、`esbuild@0.25.12`、`lfa-ponyfill@1.1.1`、`unrs-resolver@1.11.1`），本次构建未受影响，被拦脚本的运行时副作用未核。
5. 非 Linux 平台构建未核。
6. 派发文本"尾换行 + 310 字节"与给出的 SHA256 互斥（见 §4），按 hash 原文执行。

未写 `docs/ledger.md`，未写叶子 done，未提交/推送/合并，未改任何源码——PASS 后的落地由编排者处理。
