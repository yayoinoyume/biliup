# 任务书：P2-03（业务 API 处理器层 — 第一批：状态/SSE/控制/切流/预告/历史/日志）

## 1. 目标（一句话）
在已正式放行 PASS 并同步到远端 `origin/feat/relay-integration` 的 `P2-02` 提交（`275fd8a2a92904be6b44f98d99ce551702c6c0d3`，tree `cbafa6ffbc3693c3283734c7c34f669487a8d5b4`）基础上，切出新分支 `task/phase2/P2-03`，从 `bilistream@9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287` 完整迁入**第一批业务 API 处理器层与对应后台 worker**（`webui/state`、`webui/events` SSE 含无反向依赖撤权钩子、`webui/stream_list/**`、`webui/api/{mod,status,stream_control,stream_switch,admin_stream_list,history,logs}`），移除 `compat/webui.rs` 占位层，并顺手收口 `P2-02 r3` 遗留的 2 条高价值小 P2（`history_owned |= ` 与 `shutdown_blocking` `try_lock`），保证**`Cargo.lock` 零改动、零警告、0 ignored、默认并发 5/5 全绿**。

## 2. 起点、参考源与路径白名单
- **目标仓库**：`yayoinoyume/biliup`（执行机 `LAPTOP-PP66IJ89-WSL2`，当前 worktree）
- **起点分支与 SHA**：`275fd8a2a92904be6b44f98d99ce551702c6c0d3`（`origin/feat/relay-integration`）
  - 先核验：`timeout 30 git fetch origin feat/relay-integration && timeout 30 git checkout -B task/phase2/P2-03 275fd8a2a92904be6b44f98d99ce551702c6c0d3`
  - 确认 `git rev-parse HEAD == 275fd8a2a92904be6b44f98d99ce551702c6c0d3` 且 `git config user.email` 为 `111715843+yayoinoyume@users.noreply.github.com`（用户默认要求：所有提交署名必须为 GitHub noreply 邮箱）。
- **上游参考源**：`https://github.com/yayoinoyume/bilistream.git` @ `9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`
  - 可浅克隆到 `.work/bilistream` 并核对 `HEAD == 9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`；**提交前务必 `rm -rf .work`**，确保 `git status --porcelain` 完全为空。
- **严格路径白名单**：
  - 允许修改/新增/删除：仅限 `crates/biliup-relay/src/**`（若确实需要调整 `crates/biliup-relay/Cargo.toml`，只允许启用 `Cargo.lock` 中已存在 crate 的 feature 且必须保持 `Cargo.lock` 零改动；优先保持 `Cargo.toml` 与 `Cargo.lock` 均零改动！）。
  - **严禁改动**：`crates/biliup-cli/**`、`app/**`、根 `Cargo.toml`、`Cargo.lock`（路由挂载、权限表与前端接线留给 `P2-05`）。

## 3. 具体交付清单（保真迁入，严禁弱化测试或偷渡 P2-04 / Phase 3）

### 3.1 建立真实 `crates/biliup-relay/src/webui/` 模块树并替换 `compat/webui.rs`
1. 删除 `crates/biliup-relay/src/compat/webui.rs`，在 `compat/mod.rs` 移除 `pub(crate) mod webui;`，在 `lib.rs` 将 `webui` 切换为真实 `pub mod webui;`（保留 `lib.rs` 既有 `pub use webui::state::{...};` 导出，不破坏任何已有调用方）。
2. `webui/mod.rs`：导出 `pub mod api; pub mod events; pub mod state; pub mod stream_list;` 与 `pub fn parse_bind(input: &str) -> Result<IpAddr, String>`（保留原 `compat/webui.rs` 语义与测试）。
3. `webui/state.rs`：从原 `compat/webui.rs` 的 `state` 完整搬正，并与上游 `BS/src/webui/state.rs` 核对 `StatusData` / `NetworkStatus` 等结构体字段，确保第一批 API 所需字段齐全无删减。

### 3.2 SSE 变更流与无反向依赖撤权钩子（`webui/events.rs`）
1. 复导出 `crate::ui_events::{STATUS, CLUSTER, CONFIG, HOLODEX, HISTORY, publish}`；
2. 迁入 `sse_events` 逻辑，支持 **`biliup-cli` 撤销断流而不引入反向依赖**：
   - 设计清晰的撤权检查抽象（例如 `pub type SseAuthChecker = Arc<dyn Fn() -> Pin<Box<dyn Future<Output = bool> + Send>> + Send + Sync>` 或轻量 trait/struct，默认允许闭包）；
   - **严守上游正确顺序**：先订阅 `AppState::current().subscribe_events()`，再执行首次权限检查（防竞态漏事件）；每次唤醒（收到事件或心跳周期）复查撤权钩子，一旦返回 `false` 立即结束流（断流）；收到 `broadcast::error::RecvError::Lagged(_)` 时发出 `refresh` / `all` 同步事件；
   - **优先零新增依赖**：直接用已有 `axum::response::sse::{Event, KeepAlive, Sse}` + `futures_util::stream::unfold`（已在 `biliup-relay/Cargo.toml` 中），不新增 `Cargo.lock` 改动！
   - 新增真实单元/异步测试覆盖：① 先订阅再判权不丢事件；② 正常推送各事件类别；③ `Lagged` 触发 `refresh/all`；④ 撤权钩子翻 `false` 后流立即终止断流。

### 3.3 直播与预告列表引擎（`webui/stream_list/{mod.rs, facts.rs, filters.rs}`）
- 从 `BS/src/webui/stream_list/**` 完整迁入 3 个文件（`mod.rs` 含 `start_stream_list_worker` / `current` / `wake` / `build` / Holodex 节流、`facts.rs`、`filters.rs` 含 2 小时宽限等）；
- 完整保真迁入全部 **21 个原生测试**（`mod.rs` 6 + `facts.rs` 2 + `filters.rs` 13），0 ignored。

### 3.4 第一批业务 API 处理器（`webui/api/**`）
**架构硬要求**：**严禁照搬上游 `api/mod.rs` 里把 `cluster::*` / `plugins::*` / `updater` 全部 `use super::*;` 塞进 23 个文件命名空间的耦合写法！** 每个子模块使用清晰、显式 `use` 导入，彻底解耦。

1. `webui/api/mod.rs`：
   - 定义 `ApiResponse<T>`（`success` / `data` / `message`，实现 `IntoResponse`）与 `config_save_status`（`WouldBlock` -> `409 CONFLICT`，其余脱敏记错 -> `500`）；
   - 导出本卡全部第一批子模块处理器；
   - 迁入 `BS/src/webui/api/mod.rs` 中归属于本卡的原生测试（状态开关、关键词前置校验、监控开关匹配与代次校验等；归属 `P2-04` config/crop/qr 与 Phase 3 cluster failover 的测试在报告中逐条列明延后归属，绝不静默丢弃）。
2. `webui/api/status.rs`：
   - 完整迁入 `start_status_refresh_worker`、`StatusRefreshWorker`（`Drop` 干净停止并复位）、`refresh_status_snapshot`、5 个 `refresh_*_status_cache_with_config`、`apply_realtime_stream_metrics`、`current_network_status`、`get_status`、`apply_effective_local_monitor_state`、`get_network_status`、4 个 `refresh_*_endpoint`（youtube / twitch / niconico / priority-channel）、`niconico_session_status`、`check_niconico_session`。
3. `webui/api/stream_control.rs`：
   - 完整迁入 `start_stream`、`stop_stream`、`restart_stream`、`release_priority_warning`、`send_danmaku`、`update_cover`（严格保持仅允许 `cover.jpg` / `pic_for_crop.jpg` 防路径穿越边界）、`update_area`、`update_title`、`update_channel`、`get_channels`、`get_areas`、`get_banned_keywords`、`update_banned_keywords`、`toggle_youtube_monitor` / `toggle_twitch_monitor` / `toggle_niconico_monitor` 及全部 **11 个原生测试**；
   - **明确剔除** bilistream 独立版 screen 自重启 `restart_server_process`（宿主内嵌模式下不适用，报告中显式说明；若原 mod.rs 测试含 `screen_session_parser_matches_named_session` 则随其一并剔除并记明原因）。
4. `webui/api/stream_switch.rs`：
   - 完整迁入 `SwitchStreamRequest`、`save_stream_switch_config`、`switch_stream` 及全部 **2 个原生测试**。
5. `webui/api/admin_stream_list.rs`：
   - 完整迁入 `AdminStreamListItem`（17 字段）、`StreamListQuery`、`get_stream_list` 及 **1 个原生测试**。
6. `webui/api/history.rs`：
   - 完整迁入 5 个读端点 + `clean`、`ETag/304`（`conditional_ok`）、`MAX_RESPONSE_BYTES = 1024 * 1024`、`COORDINATORS = 2 / QUERIES = 2` 并发信号量、`install_query_deadline`（rusqlite `progress_handler`）、以及全部 **9 个原生测试**；
   - 对集群多节点聚合路径，通过 `compat::cluster` 单机薄桩返回空对端（不写死假数据，不迁入 `peer_history` 跨节点鉴权路由，留给 Phase 3）。
7. `webui/api/system.rs`（或 `logs.rs`）：
   - 迁入 `get_logs_endpoint`（读 `AppState::current().get_logs()`）、`get_version`（返回当前 crate 版本，**剔除**上游独立版 GitHub 自更新 `updater` 检查）、`get_deps_status`（只读探测宿主环境下 `ffmpeg`/`yt-dlp`/`streamlink` 是否可执行，**绝不迁入**独立版联网下载二进制的 `ensure_all_dependencies`），并补至少 3 个单元/集成测试（logs 返回、version 返回、deps 探测与无自更新）。

### 3.5 `compat/cluster.rs` 单机薄桩、生命周期接线与 P2-02 遗留小 P2 收口
1. `compat/cluster.rs`：按第一批 API 需要补充最小单机只读薄桩（例如 `local_monitoring_allowed`、`is_standby` -> `false`、`peer_live_books` -> 空、`cluster_status_for_api` -> 单机态等），全部标注 `// Phase 3 集群迁入后替换`。
2. `RelayService` 后台 worker 生命周期安全：确保 `StatusRefreshWorker` 与 `StreamListWorker` 可被 `RelayService` 或独立 API 入口安全启动并随 `Drop` / `shutdown` 干净停止，绝不向后续并发测试泄漏后台任务；若任何新测试操作进程级全局单例（`storage` / `history` / `events` / `RelayService`），**必须使用 `storage::lock_test_global()`**，严禁再私造第二把串行锁！
3. **顺手闭合 `P2-02 r3` 审查的 2 条高价值小 P2**（改动极小、收益高）：
   - `lib.rs`：将 `inner.history_owned = history_owned;` 改为 `inner.history_owned |= history_owned;`（防止并发 `start` 覆写丢所有权）；
   - `history/mod.rs`：在 `shutdown_blocking` 入口用 `START_LOCK.try_lock()` 保护（拿不到锁时记一条 `tracing::warn!` 并返回，与注释防线一致）。

## 4. 冻结验收命令与全部自测门槛（完工前必跑）
1. **环境变量**：
   - `export PATH="$HOME/.cargo/bin:$PATH"`
   - `export CARGO_INCREMENTAL=0`
   - 隔离默认密钥：`KEY_TMP=$(mktemp -d /tmp/p203-builder-keys-XXXXXX)` 与 `export BILISTREAM_KEY_FILE="$KEY_TMP/test.key"`（跑完删除 `$KEY_TMP`，核对 `~/.config/bilistream/keys` 与 `/tmp/bilistream-history-*` delta == 0）。
   - 若 `out/` 或 `resources/editor/export-runtime.js` 缺失，先按约定跑 `timeout 300 npm ci && timeout 300 npm run build`。
2. **冻结命令原样跑过（SHA256 = `5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79`，外层 `timeout 600`）**：
```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```
   - 要求 `exit=0`；`biliup-relay` 测试数 **`>= 690`**（原 651 + 本卡新增 >= 39），**0 failed / 0 ignored**；`biliup-cli` 1+1+12 全绿；`libsqlite3-sys == 1`；无 `native-tls`/`openssl-sys`。
3. **零警告**：`touch crates/biliup-relay/src/lib.rs && timeout 180 cargo check --locked -p biliup-relay --all-targets` exit=0，**0 error / 0 warning**。
4. **连续 5 次默认并发全量复测**：连续 5 次 `timeout 180 cargo test --locked -p biliup-relay`（不加 `--test-threads=1`），要求 **5/5 全绿**。
5. **提交与个人 fork 推送（用户已授权方案 A 默认行为）**：
   - 删除 `.work` 与任何临时文件，确认 `git status --porcelain` 空、`git diff --check 275fd8a2a92904be6b44f98d99ce551702c6c0d3..HEAD` exit=0；
   - 确认 `git config user.email` == `111715843+yayoinoyume@users.noreply.github.com`；
   - 在 `task/phase2/P2-03` 分支提交清晰中文 commit message；
   - 执行 `timeout 90 git push origin HEAD:refs/heads/task/phase2/P2-03`（**绝不碰 `master`、绝不碰 `feat/relay-integration`、绝不 `--force`**），核对 `git ls-remote --heads origin`；
   - 推送完成后如本地缓存过大可保留 `target` 供本会话万一返工复用（放行阶段由放行者清盘）。

## 5. 汇报格式（直接写在最终回复中，严禁自判 PASS）
汇报必须包含：
1. 分支、`HEAD`、`HEAD^1`（必须为 `275fd8a2a92904be6b44f98d99ce551702c6c0d3`）、全量 `git diff 275fd8a2a92904be6b44f98d99ce551702c6c0d3..HEAD | sha256sum` 指纹、改动文件清单与行数统计、`Cargo.lock`/`Cargo.toml` 改动情况；
2. 迁入文件与测试对照表（明确列出迁入测试数、剔除项及原因、延后到 P2-04/Phase 3 的测试清单）；
3. 冻结命令、零警告检查、5 次默认并发复测的精确结果与耗时；
4. `git push` 到 `origin/task/phase2/P2-03` 的输出与 `git ls-remote` 确认；
5. 未核项与已知风险边界。
