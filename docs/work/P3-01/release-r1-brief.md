# P3-01 独立放行验收任务书（r1：WSL2 隔离验证 Phase 3 前端底座）

你是独立放行者（运行于 WSL2 隔离工作树，**严禁**修改任何仓库代码、**严禁**提交/推送/合并/删除分支）。
`P3-01` 提交 `6a2953ac5e2d477f43252515e1b656236e265926` 已通过独立只读复审 `VERDICT: NO_BLOCK`（P0=0 / P1=0 / P2=5）。请基于干净 detached HEAD 独立执行全部前端放行门禁，最终回复第 1 行必须精确输出 `VERDICT: PASS` 或 `VERDICT: FAIL`，紧跟单行 `jsonl` verdict 代码块（由编排者归档至 `docs/work/P3-01/verdict.jsonl`）与完整中文验收报告（归档至 `docs/work/P3-01/release-r1.md`）。

## 0. 环境准备与验前/验后双锚点核验
1. 隔离检出：`timeout 45 git fetch origin && git checkout --detach 6a2953ac5e2d477f43252515e1b656236e265926`。
2. 依赖安装：若工作树缺 `node_modules`，运行 `timeout 300 npm ci`（严禁修改 `package-lock.json`，只读安装）。
3. **验前与验后**各核验一次以下全部锚点（统一使用 `git -c diff.algorithm=myers diff`），任意漂移直接判 `FAIL`：
   - `HEAD == 6a2953ac5e2d477f43252515e1b656236e265926`
   - `HEAD^1 == 98c1eeaf37f6e1a4f37928eb841aeda362ad0e68`
   - `HEAD^1^1 == 2a23793f3ea6d7121e8c6f007addc471f810fa3f`
   - `git rev-parse HEAD^{tree} == 027554a1699acff73309e93547087a95e16d2de7`
   - 全量 diff：`git -c diff.algorithm=myers diff 2a23793f3ea6d7121e8c6f007addc471f810fa3f..6a2953ac5e2d477f43252515e1b656236e265926 | sha256sum == f0fb969f4e673b4254cffcff5fb14a9f073f1f977bb7b418c2faf45d729dade1`
   - 增量 diff：`git -c diff.algorithm=myers diff 98c1eeaf37f6e1a4f37928eb841aeda362ad0e68..6a2953ac5e2d477f43252515e1b656236e265926 | sha256sum == b1c83913531b5327d52eecabf15bfd70bf635198dfdfa6158a32edc3839ec19f`
   - 恰 15 个白名单文件，零改动 `package.json`/`package-lock.json`/`Cargo.toml`/`Cargo.lock`/`crates/**`/`tauri-app/**`/`next.config.*`/`tsconfig.json`/`eslint.config.*`/`.gitignore`；
   - Git 署名：Author 与 Committer 均为 `111715843+yayoinoyume@users.noreply.github.com`；
   - `git diff --check 2a23793f3ea6d7121e8c6f007addc471f810fa3f..6a2953ac5e2d477f43252515e1b656236e265926` exit=0；`git status --porcelain` 为空；
   - `git ls-remote --heads origin master feat/relay-integration task/phase3/P3-00 task/phase3/P3-01` 四分支精确匹配（`master=98370ec7cdfbc12003f945f3d529b3e173b1f9e2`、`feat/relay-integration=2a23793f3ea6d7121e8c6f007addc471f810fa3f`、`task/phase3/P3-00=eec6c71fd97639a8e9c5e31dd41300d30771a633`、`task/phase3/P3-01=6a2953ac5e2d477f43252515e1b656236e265926`）。

## 1. 冻结验收命令（347 字节，SHA256 `7e7df368d1e43d360823394f0610a55558070421f014d28a4259470e4c2ac8ff`）
```bash
npx eslint --max-warnings=0 "app/lib/relay*.ts" "app/ui/relay" "app/(app)/relay" && npx eslint "app/(app)/layout.tsx" && npx tsc --noEmit && npm run build && test -f out/relay.html && test -f out/relay/setup.html && test -f out/relay/manage.html && test -f out/relay/settings.html && test -f out/relay/analytics.html && test -f out/relay/logs.html
```
- 执行前必须用 `printf "%s" "$CMD" | wc -c`（须为 `347`）与 `printf "%s" "$CMD" | sha256sum` 核验严格等于 `7e7df368d1e43d360823394f0610a55558070421f014d28a4259470e4c2ac8ff`；
- 外层 `timeout 300` 完整执行冻结命令，记录精确退出码、耗时与每一步结果（要求全部新增 relay 文件 0 error / 0 warning、`layout.tsx` 0 error、`tsc --noEmit` 0 error、`npm run build` 成功且 6 个 `out/relay*.html` 均存在非空）。

## 2. 专项复核（对应审查提示）
1. **63 条受保护路由全量差集与两条斜杠常量逐字节复核**：用只读脚本独立核验 `crates/biliup-cli/src/server/api/relay.rs` 63 条受保护路由与 `app/lib/relay.ts` + `app/lib/relay-events.ts` 路径集合差集为 0/0，且 `RELAY_NICONICO_SESSION` / `RELAY_YOUTUBE_COOKIES` 与后端逐字节 SHA256 相等。
2. **前端静态导出产物抽查**：核实 `out/relay.html`、`out/relay/setup.html`、`out/relay/manage.html`、`out/relay/settings.html`、`out/relay/analytics.html`、`out/relay/logs.html` 文件大小均 > 0，且无 `[id]` 动态路由目录。
3. **卫生检查**：验前验后 `~/.config/bilistream/keys` delta == 0、`/tmp/bilistream-*` delta == 0、无残留 node/next 进程、`git status --porcelain` 空。

## 3. 验后清理（释放 WSL2 空间）
- 验后清理本隔离 worktree 的 `node_modules`、`.next`、`out`（若有）并汇报 `df -h .`。

## 4. 输出格式
- 第 1 行：`VERDICT: PASS` 或 `VERDICT: FAIL`。
- 紧跟 `jsonl` 单行 JSON verdict（字段含 `task_id`="P3-01", `round`="r1", `verdict`, `sha`, `head`, `base`, `prev_sha`, `tree`, `diff_sha256`, `inc_diff_sha256`, `frozen_cmd_sha256`, `command`, `exit_code`, `duration_sec`, `expected_matched`, `route_diff_missing`, `out_html_count`, `hygiene_delta`, `disk_cleaned`, `unverified_boundaries`），随后附完整验收报告。
