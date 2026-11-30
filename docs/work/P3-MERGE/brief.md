# P3-MERGE 建造者任务书（Phase 3 六分支合流进 `feat/relay-integration` + 全栈合体自测与真后端联调）

用户已于 2026-11-25 明确批准将已完成独立审查（NO_BLOCK）与独立放行（PASS）的 Phase 3 全部 6 个任务分支合并进入 `feat/relay-integration` 并完成总验收。

## 0. 起点、精确锚点与铁律
1. 环境准备：执行 Rust/Cargo 命令前务必 `export PATH="$HOME/.cargo/bin:$PATH"`，所有命令必须加严格 `timeout`。
2. 远端锚点核验：先 `timeout 45 git fetch origin master feat/relay-integration task/phase3/P3-00 task/phase3/P3-01 task/phase3/P3-02 task/phase3/P3-03 task/phase3/P3-04 task/phase3/P3-05`，核对全部 8 个远端 SHA 精确一致，否则立即中止汇报：
   - `origin/master` == `98370ec7cdfbc12003f945f3d529b3e173b1f9e2`
   - `origin/feat/relay-integration` == `2a23793f3ea6d7121e8c6f007addc471f810fa3f`
   - `origin/task/phase3/P3-00` == `eec6c71fd97639a8e9c5e31dd41300d30771a633`
   - `origin/task/phase3/P3-01` == `6a2953ac5e2d477f43252515e1b656236e265926`
   - `origin/task/phase3/P3-02` == `3c180f154a8b0133eaac45d0f6bfab3bfcd976b2`
   - `origin/task/phase3/P3-03` == `a79bb0c9db8cfa4b9462d044a489dd4d1124bece`
   - `origin/task/phase3/P3-04` == `89babbcdd7044cff74d7941d32d444bd6a8a3c22`
   - `origin/task/phase3/P3-05` == `261b359c2aae2aec8852b135d6396238b6d1689f`
3. Git 署名硬约束：所有合并提交的 Author 与 Committer 邮箱必须为 `111715843+yayoinoyume@users.noreply.github.com`（执行前显式检查/配置本工作区 `user.email`）。
4. 严禁触碰 `master`，严禁删除或改写任何 `task/phase3/*` 分支，严禁 `--force` / `rebase` / `amend`。
5. **纯合流纪律**：严禁私自修改任何业务源码、严禁改动 `Cargo.toml` / `Cargo.lock` / `package.json` / `package-lock.json`。6 个分支经预先分析文件零冲突；若出现任何合并冲突，或在全栈联调中发现真实阻塞 Bug，**立即停止且禁止 push**，把完整冲突/复现证据回报编排者裁决。

## 1. 合并步骤（严格按序）
1. 基于 `origin/feat/relay-integration`（`2a23793f3ea6d7121e8c6f007addc471f810fa3f`）创建或切换到本地 `feat/relay-integration` 分支，确认工作树干净。
2. 第一步：`git merge --ff-only eec6c71fd97639a8e9c5e31dd41300d30771a633`（合入 `P3-00` 后端修补）。
3. 随后依次执行 5 次 `--no-ff` 合并（每步必须 0 冲突自动完成）：
   - `git merge --no-ff 6a2953ac5e2d477f43252515e1b656236e265926 -m "merge(relay): 合并 P3-01 Phase 3 前端底座"`
   - `git merge --no-ff 3c180f154a8b0133eaac45d0f6bfab3bfcd976b2 -m "merge(relay): 合并 P3-02 转播总览与首次配置向导"`
   - `git merge --no-ff a79bb0c9db8cfa4b9462d044a489dd4d1124bece -m "merge(relay): 合并 P3-03 频道分区与画面裁剪页"`
   - `git merge --no-ff 89babbcdd7044cff74d7941d32d444bd6a8a3c22 -m "merge(relay): 合并 P3-04 转播设置与加密备份恢复页"`
   - `git merge --no-ff 261b359c2aae2aec8852b135d6396238b6d1689f -m "merge(relay): 合并 P3-05 推流统计与实时日志页"`
4. 核对合并结果：`git diff --check 2a23793f3ea6d7121e8c6f007addc471f810fa3f..HEAD` exit=0；核对 `Cargo.toml` / `Cargo.lock` / `package.json` / `package-lock.json` 均不在变更清单中（仅允许 P3-00~P3-05 各自白名单文件）。

## 2. 全栈合体自测（三段全过才可推送）
验前先记录卫生基线：`~/.config/bilistream/keys` 文件数量与清单、`/tmp/bilistream-*` 数量、现有 `biliup` 进程。

### A. 前端合体导出与静态门禁（必须先跑，生成嵌入 Rust 的 `out/` 与 `resources/editor/export-runtime.js`）
1. 若缺 `node_modules`，执行 `timeout 300 npm ci`（核对 `package-lock.json` sha256 前后不变）。
2. 原样写入并校验 310B 前端冻结命令（SHA256 == `78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d`），外层 `timeout 300` 执行：
```bash
npm run build && npx tsc --noEmit && npx eslint --max-warnings=0 "app/lib/relay*.ts" "app/ui/relay" "app/(app)/relay" && test -f out/relay.html && test -f out/relay/setup.html && test -f out/relay/manage.html && test -f out/relay/settings.html && test -f out/relay/analytics.html && test -f out/relay/logs.html
```
3. 记录精确退出码、耗时及 6 个导出 HTML 字节数（全部非空、0 error、0 warning）。

### B. Rust 后端全量测试与嵌入式编译（嵌入刚刚生成的 `out/`）
1. 原样写入并校验 437B 后端冻结命令（SHA256 == `662e3c8eca40c520597ed5226cc0c3898527fd8fcc60ab22cb290e93a23a9685`），外层 `timeout 600` 执行：
```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo test --locked -p biliup-cli --lib access && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```
2. 额外执行 `timeout 300 cargo build --locked -p biliup-cli --bin biliup` 编译真实可执行文件 `target/debug/biliup`（用于下步真实服务联调）。

### C. 真实嵌入式 `biliup` 前后端联调实测（隔离临时目录，严禁污染 `$HOME`）
1. 创建隔离临时目录 `TMP_E2E=$(mktemp -d /tmp/p3-merge-e2e-XXXXXX)`，核查 `biliup server --help` 获取正确端口/工作目录/配置参数；启动 `target/debug/biliup` 监听随机空闲 `127.0.0.1:<port>`（使用独立临时 `HOME` 或隔离数据目录，确保不往真实 `~/.config/bilistream/keys` 写任何文件）。
2. 实测全部 6 个嵌入静态前端页面路由（`/relay`、`/relay/setup`、`/relay/manage`、`/relay/settings`、`/relay/analytics`、`/relay/logs`）：确认均返回 HTTP 200 且返回有效 HTML（无 404/500，且与 `out/` 中对应页面一致）。
3. 实测核心只读 `/v1/relay/*` API（先对照 `crates/biliup-cli/src/server/api/relay.rs` 确认真实路径，至少覆盖 status、config、channels、areas、logs、analytics 等至少 6 条 GET 端点，以及至少 1 条 SSE 流端点能正常握手返回 `text/event-stream`）：确认全部返回预期状态码与有效 JSON/事件流，**0 个 500 错误**。
4. 若 WSL2 环境存在可用无头浏览器（Playwright / Chromium），用临时脚本在真实本地服务上打开 6 个 `/relay*` 页面，验证 0 console error、0 uncaught pageerror、0 5xx 请求并报告实测结果；若无浏览器环境，明确写入「未核边界」（严禁临时安装新软件或依赖）。
5. 向 `biliup` 发送 `SIGINT`/`SIGTERM` 优雅停止，确认进程干净退出无残留，删除 `$TMP_E2E` 及临时脚本。
6. 核对验后卫生：`~/.config/bilistream/keys` 新增数严格 == 0、`/tmp/bilistream-*` delta == 0、无残留进程、`git status --porcelain` 空。

## 3. 推送与磁盘清理
1. **仅当** 步骤 1（0 冲突纯合流）与步骤 2（A+B+C 全部通过、卫生 delta == 0、工作树干净）全部达标后，执行快进推送：
   `timeout 45 git push origin feat/relay-integration`（严禁 `--force`）。
2. 推送后用 `git ls-remote --heads origin master feat/relay-integration` 确认 `master` 未动且 `feat/relay-integration` 已指向新 `HEAD`。
3. 全部完成后执行 `rm -rf target` 释放 WSL2 构建目录，汇报释放体积与 `df -h .`。

## 4. 最终汇报要求（中文，由编排者归档至 `docs/work/P3-MERGE/report.md`）
- 明确给出：`HEAD`、`HEAD^{tree}`、6 次合并提交 SHA、总 diff（myers `2a23793f3ea6d7121e8c6f007addc471f810fa3f..HEAD`）SHA256 与总变更文件数。
- 给出步骤 A、B、C 的完整实测命令、退出码、耗时与关键输出摘要，以及卫生前后对比、推送结果、磁盘释放结果与「未核边界」。
