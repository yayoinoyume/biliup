# P3-00 建造者任务书（Phase 2 收尾同步 + `serve_on_listener` 密钥隔离与 r2 高价值 P2 清债）

## 0. 授权与起点硬约束（用户已明确批准）
- **同步授权**：用户已明确批准将已放行的 `P2-05`（`2a23793f3ea6d7121e8c6f007addc471f810fa3f`）**纯快进**同步到开发集成分支 `origin/feat/relay-integration`（严禁 `--force`，绝不触碰 `master`）。
- **分支与起点操作（严格按顺序）**：
  1. 核对远端分支：`origin/master == 98370ec7cdfbc12003f945f3d529b3e173b1f9e2`、`origin/feat/relay-integration == 3a8191c37e13a8b881b4e950eb9d7cafa2bf228f`、`origin/task/phase2/P2-05 == 2a23793f3ea6d7121e8c6f007addc471f810fa3f`；
  2. 执行纯快进同步：`timeout 60 git push origin 2a23793f3ea6d7121e8c6f007addc471f810fa3f:refs/heads/feat/relay-integration`（严禁 `--force`，若非快进立即停止汇报）；
  3. 将当前本地会话分支改名/切换到 `task/phase3/P3-00`，起点严格等于 `2a23793f3ea6d7121e8c6f007addc471f810fa3f`；
  4. 全部提交建立在 `2a23793f3ea6d7121e8c6f007addc471f810fa3f` 之上，推送到 `origin/task/phase3/P3-00`（严禁修改或推送 `master`，也不要把未放行的 `P3-00` 推到 `feat/relay-integration`）。
- **Git 署名规范**：Author 与 Committer 邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`（提交前显式设置环境变量，提交后用 `git log -1 --format=fuller` 核验）。
- **零新增外部依赖**：严禁改动根 `Cargo.toml`、任意 `crates/*/Cargo.toml` 与 `Cargo.lock`。

## 1. 改动文件白名单（越界即判违规）
只允许修改以下 7 个文件（禁止改动 `Cargo.toml`、`Cargo.lock`、`app/**`、`tauri-app/**`、`fleet*.rs`）：
1. `crates/biliup-cli/tests/serve_on_listener.rs`
2. `crates/biliup-cli/tests/relay_foundation.rs`
3. `crates/biliup-cli/src/lib.rs`
4. `crates/biliup-cli/src/server/app.rs`
5. `crates/biliup-cli/src/server/api/relay.rs`
6. `crates/biliup-relay/src/lib.rs`
7. `crates/biliup-relay/src/plugins/niconico_session.rs`
（若 `crates/biliup-relay/src/plugins/youtube_websub.rs` 需微调注释/reset 语义，可纳入第 8 条白名单，仅限 `WEBUI_PORT` 相关最小改动。）

## 2. 必须完成的 7 项修复清单
1. **【核心】根治 `serve_on_listener.rs` 向真实 `$HOME/.config/bilistream/keys` 落盘新 `.key`（P2-05 放行 r2 唯一扣分项）**：
   - 在 `crates/biliup-cli/tests/serve_on_listener.rs` 中创建一个独立于 `work_dir`（即位于 `data_dir` 之外）的 `tempfile::tempdir()`，通过 `Drop` 守卫在测试期间设置 `BILISTREAM_KEY_FILE` 指向该临时目录内的 `relay.key`，测试结束/panic 后恢复原环境变量；
   - 在测试前后统计 `$HOME/.config/bilistream/keys` 下的 `.key` 集合，断言测试结束时该目录**零新增** `.key` 文件！
2. **加强 `relay_foundation.rs` 断言真实性（r2 审查 P2-1 / P2-2 / P2-4）**：
   - `/v1/relay/storage/restore` 3MiB 用例：不得只写 `assert_ne!(restore, 413)`；核实处理器对非法/空备份 payload 的真实返回码（如 400 或 200），改为精确断言到达处理器且排除 `401/403/404/405/413/500`；
   - 只读端点（含 `GET /v1/relay/config`、`GET /v1/relay/manage/areas`）在 seed 后断言真实 200（或明确排除 500），写端点统一排除 500；
   - `oversized_status_once`：为 `TcpStream::connect`、写请求头、`writing.await` 均补充有限超时，并更新注释准确描述“将超限量压到 1 字节并用有限重试兜底”。
3. **收紧 SSE override 上限（r2 审查 P2-6）**：
   - `crates/biliup-cli/src/server/api/relay.rs` 中 `sse_recheck_override()` 将有效区间从 `100..=30_000` 改为 `100..30_000`（严格小于宿主 30s 才并联，避免 `30000` 无收益双查），同步更新注释。
4. **提前登记 `set_webui_port` 并在停机时复位（r2 审查 P2-7）**：
   - 在 `crates/biliup-cli/src/lib.rs` 中拿到 `listener` 后、`service_register.relay.start(...)` 之前即调用 `biliup_relay::plugins::youtube_websub::set_webui_port(listener.local_addr()?.port())`（核查 `app.rs` 处保留或去重，保证逻辑清晰）；
   - 在 `crates/biliup-relay/src/lib.rs` 的 `shutdown()`（或对应停机路径）复位 `plugins::youtube_websub::set_webui_port(0)`，避免同进程多次启动残留旧端口。
5. **加固 `niconico_session::start_session_worker` 单例守卫（r2 审查 P2-8）**：
   - 在 `crates/biliup-relay/src/plugins/niconico_session.rs` 中先通过 `tokio::runtime::Handle::try_current()` 获取 handle（或使用局部 `Drop` 守卫在 spawn 失败/panic 时复位 `SESSION_WORKER_STARTED`），防止 `swap(true)` 后 `spawn` panic 永久卡死守卫。
6. **消除 `RelayService::shutdown()` 与并发 `start()` 的 `ready` 窗口（r2 审查 P2-9）**：
   - 在 `crates/biliup-relay/src/lib.rs` 的 `shutdown()` 中，在锁内 `workers.take()` 的同一临界区内先把 `ready = false`（并妥善处理并发 `start()` / `status()` 一致性），然后再锁外执行 `workers.stop()`。
7. **补写或保留单测覆盖**：为上述改动（如 `sse_recheck_override` 30000 边界、worker 守卫/`shutdown` 复位、`serve_on_listener` 零污染）补齐轻量断言。

## 3. 冻结验收命令与自测要求
- 环境：`export PATH="$HOME/.cargo/bin:$PATH"`，所有命令必须加严格超时；若缺 `out/` 或 `resources/editor/export-runtime.js` 先运行 `timeout 300 bash -lc "npm ci && npm run build"`（不得提交）。
- **冻结验收命令（437 字节，SHA256 `662e3c8eca40c520597ed5226cc0c3898527fd8fcc60ab22cb290e93a23a9685`）**：
```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo test --locked -p biliup-cli --lib access && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```
- 必跑自测：
  1. 先校验冻结命令长度 437 字节与 SHA256，外层 `timeout 600` 完整跑通（exit=0）；
  2. 连跑 20 次 `relay_routes_enforce_the_three_role_matrix_and_the_restore_body_limit -- --exact`（20/20 绿）；
  3. 连跑 5 次 `relay_foundation`（5/5 绿）、5 次 `serve_on_listener`（5/5 绿且确认 `~/.config/bilistream/keys` 新增数量严格 == 0！）、5 次 `biliup-relay`（5/5 绿）；
  4. `touch crates/biliup-relay/src/lib.rs && timeout 180 cargo check --locked -p biliup-relay --all-targets`（0 error / 0 warning，完后 `git checkout -- crates/biliup-relay/src/lib.rs`）；
  5. 卫生自检：`~/.config/bilistream/keys` delta == 0、`/tmp/bilistream-*` delta == 0、无残留进程、`git status --porcelain` 空、`git diff --check 2a23793f3ea6d7121e8c6f007addc471f810fa3f..HEAD` exit=0；
  6. 推送 `timeout 90 git push origin HEAD:refs/heads/task/phase3/P3-00`，并用 `git ls-remote --heads origin master feat/relay-integration task/phase2/P2-05 task/phase3/P3-00` 核对四分支。

## 4. 汇报要求
最终回复直接输出完整施工报告（由编排者归档至 `docs/work/P3-00/report.md`），必含：`HEAD`、`HEAD^1`（须为 `2a23793f3ea6d7121e8c6f007addc471f810fa3f`）、`HEAD^{tree}`、`git -c diff.algorithm=myers diff 2a23793f3ea6d7121e8c6f007addc471f810fa3f..HEAD | sha256sum`、文件清单、noreply 署名核对、`ls-remote` 四分支核对、7 项修复逐条文件:行号对照、全部实测数据与卫生 delta（重点列出 `~/.config/bilistream/keys` 跑前跑后对比 == 0）。
