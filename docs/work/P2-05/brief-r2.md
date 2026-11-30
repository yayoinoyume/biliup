# P2-05 建造者返工任务书（r2：根治放行 FAIL 的 413/RST 竞态 + 清掉 r1 审查低风险 P2）

`P2-05` 在 r1 独立只读审查已获 `NO_BLOCK`（P0=0/P1=0/P2=10），但在 WSL2 独立放行验收（`P2-05-releaser-r1`）中触发了 **`VERDICT: FAIL`**（唯一阻塞点：冻结命令在 `relay_foundation` 失败，exit=101）。这是第 1 次打回，请在本会话原工作树（`task/phase2/P2-05`，起点 `HEAD == 3121b7d802684cc0832c4be33f44759079d6231a`）直接**新增修复提交**，完成以下最小修复并重新自测推送。

## 0. Git 与范围硬约束（严禁违规）
1. **基于 `HEAD == 3121b7d802684cc0832c4be33f44759079d6231a` 新增提交**：**严禁** `git commit --amend`、**严禁** `rebase`、**严禁** `git push --force`。推送仅限 `timeout 90 git push origin HEAD:refs/heads/task/phase2/P2-05`。
2. **禁止触碰其他分支**：`master`（`98370ec7cdfbc12003f945f3d529b3e173b1f9e2`）、`feat/relay-integration`（`3a8191c37e13a8b881b4e950eb9d7cafa2bf228f`）、`task/phase2/P2-04`（`3a8191c37e13a8b881b4e950eb9d7cafa2bf228f`）均保持原样不动。
3. **白名单严格不变**（全量 `git diff --name-only 3a8191c37e13a8b881b4e950eb9d7cafa2bf228f..HEAD` 仍必须全部落入以下 8 条，零改动 `Cargo.toml`、`crates/*/Cargo.toml`、`Cargo.lock`、`app/**`、`tauri-app/**`、`fleet*.rs`）：
   - `crates/biliup-relay/src/**`
   - `crates/biliup-cli/src/lib.rs`
   - `crates/biliup-cli/src/server/app.rs`
   - `crates/biliup-cli/src/server/router.rs`
   - `crates/biliup-cli/src/server/api/relay.rs`
   - `crates/biliup-cli/src/server/infrastructure/permissions.rs`
   - `crates/biliup-cli/src/server/infrastructure/service_register.rs`
   - `crates/biliup-cli/tests/relay_foundation.rs`
4. **Git 署名规范**：Author 与 Committer 邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`（提交后用 `git log -1 --format=fuller` 核验）。

## 1. 必修项（r1 放行 FAIL 根因）
- **失败位置**：`crates/biliup-cli/tests/relay_foundation.rs:84-95,433-440`（测试 `relay_routes_enforce_the_three_role_matrix_and_the_restore_body_limit`）。
- **失败事实**：WSL2 32 vCPU 实测 14 次运行失败 2 次（冻结命令 1 次、`relay_foundation` 3 次中 1 次、单测 10 次中 1 次）：
```text
panicked at crates/biliup-cli/tests/relay_foundation.rs:92:10:
发送大请求: reqwest::Error { kind: Request, url: "http://127.0.0.1:<port>/v1/relay/config",
  source: hyper_util::client::legacy::Error(SendRequest, hyper::Error(Io,
  Os { code: 104, kind: ConnectionReset, message: "Connection reset by peer" })) }
```
- **根因**：HTTP/1.1 向 2MiB 上限的 `/v1/relay/config` 发送 3MiB 请求体时，服务端 Axum/hyper 检测到超限后立即写出 `HTTP/1.1 413 Payload Too Large` 并关闭连接（不排空客户端未写完的剩余 body），内核返回 TCP RST；`reqwest` 的 `SendRequest` 在写完前撞上 RST 直接报错，丢弃了已到达接收缓冲区的 `413` 响应。
- **修复要求**：
  1. 在 `crates/biliup-cli/tests/relay_foundation.rs` 中将大请求体发送/接收改为**全双工并发读写**（使用 `tokio::net::TcpStream::into_split()`：写端任务异步写入请求头（带 `Connection: close`）与请求体，遇 `BrokenPipe` / `ConnectionReset` / `ConnectionAborted` 正常结束不 panic；读端并发 `read_to_end` 读取完整响应并带超时保护，严格解析状态行并返回 HTTP 状态码）；
  2. 将 WebSub 300KiB 超限 413 用例（当前行 510-515）也一并复用全双工读写或确保同等免疫提前关连接 RST；
  3. **严禁**把 `ConnectionReset` 当成 413 放行——必须真实验证服务端返回了 `HTTP/1.1 413` 状态码！

## 2. 顺手清掉 r1 审查确认的低风险 P2（全在白名单内，控制改动最小）
1. **SSE 撤销复查收口（r1 P2-1 / P2-2 / P2-3，`crates/biliup-cli/src/server/api/relay.rs:252-297`）**：
   - 若 `!caller.subject.auth_enabled`，`session_revocation` 直接返回 `host`（关闭 `--auth` 时即便带旧有效 cookie 也不误断流）；
   - 未设置 `BILISTREAM_SSE_RECHECK_MS` 时，直接返回 `caller.revoked()`，**不再额外起第二条 30s `watch_session` 轮询**（消除生产默认双倍查库）；
   - 仅当显式设置了 `BILISTREAM_SSE_RECHECK_MS` 且解析值在 `100..=30_000` 毫秒闭区间内时，才并联 `watch_session`（在注释中写明上下限，消除 `1ms` 紧循环隐患）；
2. **Router 挂载顺序（r1 P2-5，`crates/biliup-cli/src/server/app.rs:82-89`）**：
   - 将 `.merge(api::relay::router(...))` 移到 `fleet.guard(...)` 之后、`with_optional_auth` 之前，避免 `/v1/relay/*` 形式上穿过 fleet 三层中间件；
3. **Niconico Session Worker 单例守卫（r1 P2-6，`crates/biliup-relay/src/webui/api/niconico_session.rs:215` 与 `crates/biliup-relay/src/lib.rs`）**：
   - 为 `start_session_worker()` 补齐与其余 7 个 worker 一致的 `static STARTED: AtomicBool` 单例守卫 + `Drop` 复位，返回 `Option<SessionWorker>`，在 `lib.rs` 相应适配；
4. **`shutdown()` 持锁收敛（r1 P2-7，`crates/biliup-relay/src/lib.rs:409-412`）**：
   - 先 `let workers = { lock(&self.inner).workers.take() };` 释放锁后再调用 `workers.stop()`；
5. **移除文件级 `#![allow(dead_code)]`（r1 P2-8，`crates/biliup-relay/src/webui/api/niconico_session.rs:1`、`crates/biliup-relay/src/webui/api/youtube_websub.rs:1`）**：
   - 移除这两个已挂载模块的文件级 allow，如有个别确需保留项仅做局部精确标注，保证 `biliup-relay` 依然 **0 error / 0 warning**；
6. **集成测试稳固（r1 P2-9，`crates/biliup-cli/tests/relay_foundation.rs`）**：
   - 为 `BILISTREAM_SSE_RECHECK_MS` 加 `Drop` 守卫（与 `KeyFileEnv` 一致，避免失败时残留 env）；
   - 修正未挂载 404 用例路径，使用上游真实路径 `/v1/relay/cluster/v1/history/clean` 与 `/v1/relay/update/check`；
   - 角色矩阵内对不依赖外部配置的明确只读端点（`/v1/relay/status`、`/v1/relay/history/status`、`/v1/relay/setup-status`）断言 2xx（其余维持语义断言，不放过 404）；
7. **文档更正（r1 P2-10）**：在 r2 报告中明确注明 `GET /v1/relay/config` 为 `RelayView`、`POST /v1/relay/config` 为 `RelayConfig`。

## 3. 完工自测与稳定性硬门槛（所有命令加 timeout，严禁自判 PASS）
环境变量：`export PATH="$HOME/.cargo/bin:$PATH"`、`export CARGO_INCREMENTAL=0`、隔离密钥 `KEY_TMP=$(mktemp -d /tmp/p205-builder-r2-keys-XXXXXX) && export BILISTREAM_KEY_FILE="$KEY_TMP/test.key"`（测完删除 `$KEY_TMP`）。
1. **原样执行冻结验收命令**（437 字节无尾随换行，SHA256 == `662e3c8eca40c520597ed5226cc0c3898527fd8fcc60ab22cb290e93a23a9685`，外层 `timeout 600`）：
```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo test --locked -p biliup-cli --lib access && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```
2. **零警告检查**：`touch crates/biliup-relay/src/lib.rs && timeout 180 cargo check --locked -p biliup-relay --all-targets`（0 error / 0 warning，随后 `git checkout -- crates/biliup-relay/src/lib.rs`），且本次改动文件 0 新增 warning。
3. **强稳定性复测（本次重点）**：
   - 连续 **30 次**单跑失败用例：`for i in $(seq 1 30); do timeout 60 cargo test --locked -p biliup-cli --test relay_foundation relay_routes_enforce_the_three_role_matrix_and_the_restore_body_limit -- --exact || exit 1; done`（必须 **30/30 全绿**）；
   - 连续 **5 次**整文件复测：`for i in $(seq 1 5); do timeout 120 cargo test --locked -p biliup-cli --test relay_foundation || exit 1; done`（必须 **5/5 全绿**）；
   - 连续 **5 次**默认并发复测：`for i in $(seq 1 5); do timeout 180 cargo test --locked -p biliup-relay || exit 1; done`（必须 **5/5 全绿**，禁加 `--test-threads=1`）。
4. **卫生与锚点核查**：
   - `~/.config/bilistream/keys` 与 `/tmp/bilistream-*` delta == 0；无残留测试 `sleep`/僵尸/孤儿进程；
   - `git status --porcelain` 空；`git diff --check 3a8191c37e13a8b881b4e950eb9d7cafa2bf228f..HEAD` exit=0；
   - 推送 `timeout 90 git push origin HEAD:refs/heads/task/phase2/P2-05`；
   - `git ls-remote --heads origin feat/relay-integration task/phase2/P2-04 task/phase2/P2-05 master` 确认四条分支精确值。

## 4. 汇报要求
最终回复正文直接输出 r2 施工报告（由编排者归档至 `docs/work/P2-05/report-r2.md`），必含：
- 新 `HEAD`、`HEAD^1`（须为 `3121b7d802684cc0832c4be33f44759079d6231a`）、`HEAD^{tree}`、全量 `git -c diff.algorithm=myers diff 3a8191c37e13a8b881b4e950eb9d7cafa2bf228f..HEAD | sha256sum` 与增量 `git -c diff.algorithm=myers diff 3121b7d802684cc0832c4be33f44759079d6231a..HEAD | sha256sum`、文件清单、白名单与零依赖核对、noreply 署名核对、`ls-remote` 四分支核对；
- 413/RST 根治方案与 7 项 r1 P2 清债逐条对照（含文件:行号）；
- 冻结命令实测结果、30/30 单测 + 5/5 `relay_foundation` + 5/5 `biliup-relay` 复测明细、0 warning 检查与卫生 delta。
