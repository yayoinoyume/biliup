# P3-MERGE 独立放行验收任务书（r1：Phase 3 合流总验收 — 前端 + Rust 后端 + 真实嵌入服务联调）

你是独立放行者（运行于 WSL2 隔离工作树，**严禁**修改任何代码、**严禁**提交/推送/合并/删除分支）。
Phase 3 全部 6 个已放行分支（`P3-00`~`P3-05`）已由建造者纯合并至 `origin/feat/relay-integration`（`bc285ad5efcc4663160871277dec4c523d7f6698`）。请基于干净 detached HEAD 独立执行全部总验收门禁，最终回复第 1 行必须精确输出 `VERDICT: PASS` 或 `VERDICT: FAIL`，紧跟单行 `jsonl` verdict 代码块（由编排者归档至 `docs/work/P3-MERGE/verdict.jsonl`）与完整中文验收报告（归档至 `docs/work/P3-MERGE/release-r1.md`）。

## 0. 环境准备与验前/验后双锚点核验
1. 环境：命令前务必 `export PATH="$HOME/.cargo/bin:$PATH"`，所有命令必须加严格 `timeout`。
2. 隔离检出：`timeout 45 git fetch origin master feat/relay-integration task/phase3/P3-00 task/phase3/P3-01 task/phase3/P3-02 task/phase3/P3-03 task/phase3/P3-04 task/phase3/P3-05 && git checkout --detach bc285ad5efcc4663160871277dec4c523d7f6698`。
3. **验前与验后**各核验一次以下全部锚点（统一使用 `git -c diff.algorithm=myers diff`），任意漂移即判 `FAIL`：
   - `HEAD == bc285ad5efcc4663160871277dec4c523d7f6698`
   - `HEAD^1 == 00353bf2e4d22b05bd4e8c7c1dc8a1beb15105ee`，`HEAD^2 == 261b359c2aae2aec8852b135d6396238b6d1689f`
   - `git rev-parse HEAD^{tree} == 7b940bd76d850518a185a7e593fdd3ffd9f07d7b`
   - `git -c diff.algorithm=myers diff 2a23793f3ea6d7121e8c6f007addc471f810fa3f..bc285ad5efcc4663160871277dec4c523d7f6698 | sha256sum == 7af4a9795d6c7276c757f908ad095b6150997d14867ef066a142c1dfdd42ff83`
   - 变更规模精确 73 文件，且 `Cargo.toml` / `Cargo.lock` / `package.json` / `package-lock.json` 均不在变更清单内；
   - Git 署名：`2a23793f3ea6d7121e8c6f007addc471f810fa3f..bc285ad5efcc4663160871277dec4c523d7f6698` 全部提交的 Author 与 Committer 邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`；
   - `git diff --check 2a23793f3ea6d7121e8c6f007addc471f810fa3f..bc285ad5efcc4663160871277dec4c523d7f6698` exit=0；`git status --porcelain` 空；
   - `git ls-remote --heads origin master feat/relay-integration task/phase3/P3-00 task/phase3/P3-01 task/phase3/P3-02 task/phase3/P3-03 task/phase3/P3-04 task/phase3/P3-05` 8 分支精确一致：
     - `master` = `98370ec7cdfbc12003f945f3d529b3e173b1f9e2`
     - `feat/relay-integration` = `bc285ad5efcc4663160871277dec4c523d7f6698`
     - `task/phase3/P3-00` = `eec6c71fd97639a8e9c5e31dd41300d30771a633`
     - `task/phase3/P3-01` = `6a2953ac5e2d477f43252515e1b656236e265926`
     - `task/phase3/P3-02` = `3c180f154a8b0133eaac45d0f6bfab3bfcd976b2`
     - `task/phase3/P3-03` = `a79bb0c9db8cfa4b9462d044a489dd4d1124bece`
     - `task/phase3/P3-04` = `89babbcdd7044cff74d7941d32d444bd6a8a3c22`
     - `task/phase3/P3-05` = `261b359c2aae2aec8852b135d6396238b6d1689f`

## 1. 卫生硬门禁（delta 必须严格 == 0）
- 验前记录 `~/.config/bilistream/keys` 文件数量与列表 SHA256、`/tmp/bilistream-*` 数量、现有 `biliup`/headless chromium 进程。
- 验后（完成全部 A/B/C 门禁后）对比：**`~/.config/bilistream/keys` 新增数严格 == 0**、`/tmp/bilistream-*` delta == 0、无残留测试/服务/浏览器进程。

## 2. 门禁 A：前端合体构建与静态检查（310B，SHA256 `78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d`）
1. 若缺 `node_modules`，执行 `timeout 300 npm ci`（记录 `package-lock.json` sha256 前后一致）。
2. 原样写入并校验 `wc -c == 310` 且 `sha256sum == 78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d`，外层 `timeout 300` 执行（必须 exit=0、0 error / 0 warning、6 个 HTML 非空）：
```bash
npm run build && npx tsc --noEmit && npx eslint --max-warnings=0 "app/lib/relay*.ts" "app/ui/relay" "app/(app)/relay" && test -f out/relay.html && test -f out/relay/setup.html && test -f out/relay/manage.html && test -f out/relay/settings.html && test -f out/relay/analytics.html && test -f out/relay/logs.html
```

## 3. 门禁 B：Rust 后端全量冻结验收（437B，SHA256 `662e3c8eca40c520597ed5226cc0c3898527fd8fcc60ab22cb290e93a23a9685`）
1. 原样写入并校验 `wc -c == 437` 且 `sha256sum == 662e3c8eca40c520597ed5226cc0c3898527fd8fcc60ab22cb290e93a23a9685`，外层 `timeout 1200`（允许隔离 worktree 首次冷编译完整跑完）执行，必须 exit=0：
```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo test --locked -p biliup-cli --lib access && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```
2. 执行 `timeout 300 cargo build --locked -p biliup-cli --bin biliup`，确认产出 `target/debug/biliup`（依赖门禁 A 刚生成的 `out/`）。

## 4. 门禁 C：真实嵌入式 `biliup` 前后端隔离联调（严禁污染 `$HOME`）
1. 创建隔离目录 `TMP_E2E=$(mktemp -d /tmp/p3-merge-rel-XXXXXX)`，设置独立 `HOME`、`XDG_CONFIG_HOME`、`XDG_DATA_HOME`、`BILISTREAM_KEY_FILE`，在独立 cwd 下以随机空闲端口启动：
   `target/debug/biliup server --bind 127.0.0.1 --port <PORT> --relay-listen off --relay-url http://127.0.0.1:<PORT>/relay`。
2. 验证 6 个嵌入页面路由（`/relay`、`/relay/setup`、`/relay/manage`、`/relay/settings`、`/relay/analytics`、`/relay/logs`）：全部 HTTP 200，且响应体 SHA256 与 `out/*.html` 逐字节一致。
3. 若本机已有 Headless Chromium（不安装任何新软件），在**未配置态**先打开 `/relay` 观察前端表现（是否正常呈现未配置引导或自动跳转 `/relay/setup`，有无 uncaught pageerror；注：未配置态 4 条只读 GET 返回 500 已知属上游既有行为，只如实记录、不单独作为合流 FAIL）。
4. 通过 `POST /v1/relay/setup/save-config` 写入最小配置（返回 200）后：
   - 验证至少 10 条核心只读 GET（含 `health`、`version`、`status`、`config`、`channels`、`areas`、`logs`、`setup-status`、`history/status`、`history/stats`）全部 HTTP 200 且返回有效 JSON，**0 个 500**；
   - 验证 SSE `/v1/relay/events` 返回 HTTP 200 且 `content-type: text/event-stream`（正常握手/保活）；
   - 在**已配置态**用本机已有 Headless Chromium 逐页打开 6 个 `/relay*` 页面，确认 **0 console error、0 uncaught pageerror、0 个 5xx**（若本机无浏览器则写入「未核边界」）。
5. 发送 `SIGTERM` 优雅停止 `biliup`，确认干净退出无残留进程，删除 `$TMP_E2E` 及临时脚本。

## 5. 验后清理（必须执行，释放 WSL2 磁盘）
- 验后双锚点与卫生核验全部完成后，执行 `rm -rf target` 释放构建产物，汇报释放体积与 `df -h .`。

## 6. 输出格式
- 第 1 行精确输出：`VERDICT: PASS` 或 `VERDICT: FAIL`。
- 紧跟单行 `jsonl` verdict 代码块（含 `task_id`="P3-MERGE", `round`="r1", `verdict`, `sha`, `base`, `tree`, `diff_sha256`, `fe_cmd_sha256`, `fe_exit`, `fe_duration_sec`, `be_cmd_sha256`, `be_exit`, `be_duration_sec`, `e2e_pages_matched`, `e2e_configured_5xx`, `e2e_browser_errors`, `hygiene_delta`, `disk_cleaned`, `unverified_boundaries`），随后附完整中文验收报告。
