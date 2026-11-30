# 任务书：P2-02（`history.sqlite` 统计引擎全量迁入与 `RelayService` 生命周期接线）

## 1. 目标（一句话）
在已放行通过的 `P2-01` 提交（`d281319de5ac010b6586d3fa18a660d642f3e1ab`，分支 `task/phase2/P2-01`）基础上，切出新分支 `task/phase2/P2-02`，从 `bilistream@9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287` 完整迁入 **`src/history/**` 统计引擎**（schema v8 10 表 / 17 索引 / 1 视图 / 10 触发器、单写线程、query、live_book、bili、maintain、enrich、capture、5 个 fixtures 夹具文件及全部纯引擎原生测试），删除占位桩 `compat/history.rs` 并全面切换到真实 `crate::history`（闭合 P2-5 `SessionGuard`），将 writer 变更通知直连 `crate::ui_events::publish(crate::ui_events::HISTORY)`，并安全接入 `RelayService` 的可重复启停生命周期（`events::seal()` 前注册启动、`shutdown()` 时 flush 并回收后台线程与任务），**`Cargo.lock` 零改动、零警告、0 ignored、5 次并行复测全绿**。

## 2. 起点与参考源
- **目标仓库**：`yayoinoyume/biliup`（当前隔离 worktree，执行机 `LAPTOP-PP66IJ89-WSL2`）
- **起点 SHA**：`d281319de5ac010b6586d3fa18a660d642f3e1ab`（先执行 `timeout 30 git checkout -B task/phase2/P2-02 d281319de5ac010b6586d3fa18a660d642f3e1ab`，确认 `git merge-base d281319de5ac010b6586d3fa18a660d642f3e1ab HEAD == d281319de5ac010b6586d3fa18a660d642f3e1ab`）
- **上游参考仓库**：`https://github.com/yayoinoyume/bilistream.git` @ `9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`
  - 可浅克隆到 `.work/bilistream` 并核对 `git -C .work/bilistream rev-parse HEAD == 9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`；
  - **提交前务必 `rm -rf .work`**，保证 `git status --porcelain` 完全为空。
- **开工前必读现有文件**：先阅读当前仓库的 `crates/biliup-relay/Cargo.toml`、`crates/biliup-relay/src/lib.rs`、`crates/biliup-relay/src/events/mod.rs`、`crates/biliup-relay/src/ui_events.rs`、`crates/biliup-relay/src/compat/{mod,history,cluster,notify}.rs`、`crates/biliup-relay/src/runtime.rs` 与 `crates/biliup-relay/src/plugins/{bilibili,ffmpeg}.rs`，摸清现有生命周期、事件总线复位/封口机制和函数签名后再动手。

## 3. 具体交付清单（完整语义迁入，严禁静默删减或弱化测试）
### 3.1 迁入 `crates/biliup-relay/src/history/**` 与 `fixtures/`
从 `bilistream/src/history/` 完整迁入以下模块与测试夹具（保真迁入 schema v8 SQL、迁移闸门、损坏库 `.corrupt` 改名保留 WAL、单写线程、查询/合并结构、live_book 账簿、B 站观察/StopLiveData 补全与脱敏、保留期/prune/WAL 预算/incremental vacuum、capture 脱敏）：
- `crates/biliup-relay/src/history/mod.rs`
- `crates/biliup-relay/src/history/schema.rs`
- `crates/biliup-relay/src/history/writer.rs`
- `crates/biliup-relay/src/history/query.rs`
- `crates/biliup-relay/src/history/live_book.rs`
- `crates/biliup-relay/src/history/bili.rs`
- `crates/biliup-relay/src/history/maintain.rs`
- `crates/biliup-relay/src/history/enrich.rs`
- `crates/biliup-relay/src/history/capture.rs`
- `crates/biliup-relay/src/history/event.rs`
- `crates/biliup-relay/src/history/tests.rs` & `completion_tests.rs`（测试分界见 3.5）
- `crates/biliup-relay/src/history/fixtures/` 下全部 5 个文件原样拷入：`history-v6-28a20792.sqlite`、`README.md`、`room_get_info.json`、`stoplivedata_live_session.json`、`stoplivedata_unknown_key.json`（确认测试定位 fixtures 路径基于 `CARGO_MANIFEST_DIR` 正确解析，跑测试绝不污染或修改已跟踪的 fixture 文件）。

### 3.2 斩断反向循环依赖 & 替换 `compat/history.rs`
1. **直连 `ui_events`（消灭 `history -> webui` 循环依赖）**：将 `history/mod.rs` 中 `crate::webui::events::publish(crate::webui::events::HISTORY)` 直接改为 `crate::ui_events::publish(crate::ui_events::HISTORY)`。
2. **删除 `crates/biliup-relay/src/compat/history.rs`**：在 `compat/mod.rs` 移除 `pub(crate) mod history;`，在 `lib.rs` 将 `pub use compat::history;`（或原 re-export）切换为真实 `pub mod history;`，保证 `crate::history` 对 `runtime.rs`、`plugins/**` 及后续 P2-03 API 层提供完整真实语义（特别确保 `SessionGuard` 真实关联 `live_key`、`run_exited_with_diagnostic_at(at, ...)` 真实落库，彻底闭合历史遗留项 P2-5）。
3. **最小薄兼容对接（单机语义）**：
   - `compat/cluster.rs`：确保提供 `history` 所需的 `local_monitoring_allowed(&Config) -> bool`（单机 `true`）与 `peer_live_books(&str) -> Vec<crate::history::live_book::BiliLiveBook>`（单机空 `Vec`），并标注待 Phase 5 集群替换；
   - `compat/notify.rs`：确保提供 `is_recorder() -> bool`（单机 `false`），并标注待 Phase 4 通知替换；
   - 核对 `plugins/bilibili.rs` 是否已具备 `bili_room_info`、`history_account_ready`、`bili_stop_live_data`（以及 `plugins/ffmpeg.rs` 的 `is_ffmpeg_running`、`get_ffmpeg_network_stats`、`get_ffmpeg_speed`）；如有签名小差异，按 `biliup-relay` 现有真实实现对齐，不得引入任何网络请求或假数据。

### 3.3 接入 `RelayService` 可重复启停生命周期（核心工程要求）
1. **启动顺序**：在 `RelayService::start()` 完成 `storage` 初始化之后、`events::seal()`（若当前已启用 seal 或即将接入）**之前**启动 `history::start()`，确保 `events::register("history", 1024, ...)` 在封口前完成注册，不会静默漏收事件。
2. **支持同进程多次 `start -> shutdown -> start`（彻底解决原版 `OnceLock` 不可重启问题）**：
   - 原版 `bilistream` 使用 `static HANDLE: OnceLock<Handle>` 且后台 `history-writer` 线程与 `sampler`/`summary_sync` tokio 任务永不停止，会导致 `biliup-relay` 在同一进程里多次 `RelayService::start() -> shutdown() -> start()`（含测试切换不同 `data_dir`）时串库、卡死或泄漏线程/任务。
   - 请改造 `history` 句柄管理为可安全关闭与重启的受控状态（例如受锁保护的 `Handle` + `Control::Shutdown` / 取消通知 + `JoinHandle` 等待 `history-writer` 优雅退出并释放 SQLite RW 连接 + 取消/停止 `sampler` 与 `summary_sync` 任务），并在 `history::shutdown(flush_timeout)` 中：
     a) 先 flush 已入队事件（受 `flush_timeout` 约束，默认 `Duration::from_secs(2)`）；
     b) 停止后台 `sampler` / `summary_sync` 任务并通知 `history-writer` 线程退出且回收句柄（限时等待防止卡死）；
     c) 重置进程级运行态（`OPEN_SEQ`、`OPEN_ROOM`、`live_book`、`HANDLE` 等），并配合 `events` 生命周期保证下一次 `RelayService::start()` 在新目录干净重新注册与建库。
   - 在 `RelayService::shutdown()` 中：停止监控引擎后、释放 `storage::shutdown()` **之前**，调用 `history::shutdown(Duration::from_secs(2))`（确保最后一批事件落盘且关闭 `history.sqlite` 文件句柄后再关 storage）。
   - 同步核查 `RelayService::Drop` 边界：不会在关闭前泄漏 `history` 句柄，且保持 `P2-01` 建立的监控线程清理状态机、epoch 防护与 `phase1_lifecycle` 全部 6 个测试 100% 绿灯。

### 3.4 依赖与 `rusqlite 0.32.1` 适配红线（`Cargo.lock` 必须零改动！）
1. **严禁新增任何外部 crate，严禁改动 `Cargo.lock`**（`git diff Cargo.lock` 必须为空）。
2. `history/mod.rs` 的 `boot_id()` 原用 `getrandom::fill`：请复用 `crates/biliup-relay/Cargo.toml` 中已有的随机数依赖（如 `rand` 或 `getrandom`），零新增依赖。
3. `completion_tests.rs` 原用 `rusqlite::hooks::{AuthAction, AuthContext, Authorization, TransactionOperation}`：
   - 先检查 `crates/biliup-relay/Cargo.toml` 的 `rusqlite` 特性。如果给已有 `rusqlite` 增加 `"hooks"` 特性**不会修改 `Cargo.lock`** 且 `cargo check --locked` 通过、且 `rusqlite 0.32.1` 支持对应 authorizer API，则允许仅改 `crates/biliup-relay/Cargo.toml` 对应这一行；
   - 若会触发 `Cargo.lock` 变更或 `0.32.1` 缺少对应 hook 签名，则不改 `Cargo.toml`，在 `completion_tests.rs` 中用等价且严格不降级的 SQLite 只读/防写机制实现相同断言（并在报告中如实说明）。
4. 核对 `rusqlite 0.32.1` 与上游 `0.40.1` 的任何细微 API 差异并做最小等价适配，确保零 warning。

### 3.5 测试迁入精确口径（0 ignored 硬红线）
1. **必须全量迁入并全部通过的原生测试（共 124 个，0 ignored）**：
   - `live_book.rs`（10 个）
   - `bili.rs`（5 个）
   - `enrich.rs`（5 个）
   - `capture.rs`（1 个）
   - `completion_tests.rs`（13 个非 ignore 测试；排除上游本身 `#[ignore]` 且依赖 `webui::api::history` 的 `export_browser_history_fixture`）
   - `tests.rs`（全部 90 个纯统计引擎测试）
2. **明确延后、本卡不迁入（严禁写成 `#[ignore]`，严禁提前偷渡 P2-03/Phase 5 代码）的跨层测试（共 17 个 + 2 个性能 bench + 1 个 fixture 导出）**：
   - 依赖 `webui::api::history`（`api::answer` / `PeerRequest` / `Peers` / `Scope`）的 15 个测试（`cluster_scope_merges_peers_and_reports_missing_nodes`、`peer_errors_map_to_normative_reasons`、`clamped_to_days_is_in_the_response_only_when_clamped`、`string_ids_round_trip_percent_encoded_in_query_and_path`、`peer_body_must_be_a_valid_history_query`、`peer_parts_are_read_only_and_expose_nothing_beyond_the_admin_view`、`smaller_retention_peer_is_partial_not_missing_on_every_route`、`offline_smaller_peer_is_only_in_missing_nodes`、`reliability_excludes_open_unclassified_and_planned_terminal_runs`、`absent_local_history_keeps_real_peer_sessions_summary_and_samples`、`mixed_retention_keeps_peer_samples_on_the_coordinator_grid`、`shorter_raw_retention_uses_rollups_and_a_nonduplicated_raw_tail`、`a_peer_grid_that_does_not_match_the_query_is_reported_as_missing`、`short_coordinator_retention_does_not_truncate_a_longer_peer`、`cluster_merge_keeps_cut_fields_and_accepts_an_older_peer_without_them`）→ 延后至 **P2-03**；
   - `every_history_route_is_401_without_a_session`（依赖 `webui::server::build_app`）→ 延后至 **P2-05**；
   - `heartbeat_book_is_stripped_from_the_browser_cluster_view`（依赖 `cluster::empty_node`）→ 延后至 **Phase 5**；
   - `performance_tests.rs`（2 个 `#[ignore]` 基准测试）与 `export_browser_history_fixture`（1 个 `#[ignore]` 夹具导出）→ 本卡不迁入。
   - 请在最终报告中清晰列出“已迁入测试数”和“按任务书延后的 17+3 项清单”，便于 P2-03/P2-05 逐项闭环。
3. **本卡必须新增的真实联动测试（至少 4 个）**：
   - `RelayService::start -> SessionGuard 写入 -> shutdown(flush) -> 只读打开 data_dir/history.sqlite 验证落盘行数与 live_key/run_exited_at`；
   - 同进程二次 `RelayService::start(dir_a) -> shutdown -> start(dir_b) -> shutdown` 切换不同数据目录，验证两份 `history.sqlite` 互相独立、无跨库污染、无死锁与线程泄漏；
   - `history-writer` 落盘后真实向 `crate::ui_events` 发出 `HISTORY` 变更信号（订阅 `ui_events` 收到变更）；
   - 转播会话开启期间（`SessionGuard` 存活）调用 `history::clear` 被正确拒绝，结束后 `clear` 成功。
4. 保持原有 528 个测试（522 lib + 6 `phase1_lifecycle`，如删除 `compat/history.rs` 含少量旧桩测试请在报告中写明删减对照）全部通过；总通过数应达到 **≥ 646**，**0 failed / 0 ignored**。

## 4. 不许碰（严格路径白名单）
```
crates/biliup-relay/src/**
crates/biliup-relay/tests/**
crates/biliup-relay/Cargo.toml   # 仅允许按 3.4 开启已有依赖 rusqlite 的 hooks 特性且 Cargo.lock 零改动；若不需要则不改
```
- **严禁改动**：`Cargo.lock`、根 `Cargo.toml`、`crates/biliup-cli/**`、`app/**`、`tauri-app/**` 或任何白名单外文件。
- **严禁**：新增任何 `#[ignore]`、crate 级 `#![allow(...)]`、`todo!()`、`dbg!()`、`println!()`、`winapi`、`windows-sys`、`textwrap`。
- **严禁**：修改 `master` 或任何旧任务分支；严禁 `git push` / 合并 / rebase 既有历史提交。
- **严禁**：读取任何真实凭据/cookie 文件或发起真实外部网络请求。

## 5. 环境、防爆盘与交付规范
1. **前置环境变量（硬要求）**：
   ```bash
   export PATH="$HOME/.cargo/bin:$PATH"
   export CARGO_INCREMENTAL=0
   export TMP_KEY_DIR="/tmp/p202-builder-keys-$$"
   mkdir -p "$TMP_KEY_DIR"
   export BILISTREAM_KEY_FILE="$TMP_KEY_DIR/master.key"
   ```
   - 记录测试前后 `ls -1 ~/.config/bilistream/keys 2>/dev/null | wc -l`，确认 delta = 0。
2. **前端 gitignore 产物补齐**：若本隔离 worktree 缺少 `out/` 或 `resources/editor/export-runtime.js`，先运行 `timeout 300 npm ci && timeout 300 npm run build` 补齐（两者均被 `.gitignore`，`git status --porcelain` 必须仍为空）。
3. **超时与卫生**：每条命令必须加 `timeout`；提交前务必 `rm -rf .work "$TMP_KEY_DIR"`，核对 `git status --porcelain` 为空、`git diff --check d281319de5ac010b6586d3fa18a660d642f3e1ab..HEAD` 退出码 0；提交后把清晰中文 commit message 提交到分支 `task/phase2/P2-02`（不 push）。
4. **报告输出**：在最终回复中完整给出：新提交 SHA、`git rev-parse HEAD^1`、总 diff 指纹（`git diff d281319de5ac010b6586d3fa18a660d642f3e1ab..HEAD | sha256sum`）、`git diff --stat` 与 `git diff --name-only`、各模块与适配决策说明、测试迁移明细（已迁入 + 延后 17+3 项 + 新增联动测试）、冻结验收命令原始输出与退出码、`touch` 后 0 warning 验证、连续 5 次并行复测输出、密钥目录 delta 与残留进程核查。**不得自判 PASS**。

## 6. 验收标准（冻结，SHA256=`5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79`，不含末尾换行）
在 `git status --porcelain` 为空的已提交 `task/phase2/P2-02` 上，原样执行下方单行命令且退出码为 `0`：
```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```
并且同时满足：
1. `git merge-base d281319de5ac010b6586d3fa18a660d642f3e1ab HEAD == d281319de5ac010b6586d3fa18a660d642f3e1ab`，且 `git diff --name-only d281319de5ac010b6586d3fa18a660d642f3e1ab..HEAD` 全部命中第 4 节白名单，`Cargo.lock` 零改动；
2. `cargo test --locked -p biliup-relay` 全部通过（总数 ≥ 646，0 failed / 0 ignored），且连续 5 次 `CARGO_INCREMENTAL=0 cargo test --locked -p biliup-relay` 5/5 全绿；
3. `touch crates/biliup-relay/src/lib.rs && CARGO_INCREMENTAL=0 cargo check --locked -p biliup-relay --all-targets` 0 error / 0 warning；
4. `relay_foundation` (1 passed)、`serve_on_listener` (1 passed)、`permissions` (12 passed)、`cargo check --locked --workspace --all-targets` 0 error；`libsqlite3-sys`=1、`native-tls`/`openssl-sys`=0；无 `sleep`/僵尸/孤儿进程；密钥目录 delta=0。
