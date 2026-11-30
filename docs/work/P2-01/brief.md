# P2-01 任务书：Phase 2 底座加固（并发停机安全 + 真实 StatusData 缓存 + ui_events 广播总线）

## 1. 背景与目标
Phase 1（P1-01 ~ P1-05）已全部通过独立放行验收（最新提交 `574db234c41f341301f4297125ebe18394bcc3de`）。
在迁入 `history.sqlite`（P2-02）与挂载 `/v1/relay/*` 并发控制 API（P2-03~P2-05）前，必须先在 `crates/biliup-relay` 内打牢三项底座：
1. **消除 P1-05 独立审查 r2 明确指出的 6 条 Phase 2 前置并发/安全/跨平台隐患（P2-A ~ P2-F）**；
2. **落地真实的进程内 `StatusData` 状态缓存与 `BiliStatus::apply_network`**（闭合 r1/r2 遗留 P2-3，对照上游 `bilistream@9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287` 的 `src/webui/state.rs` 与 `src/app_state.rs`）；
3. **落地独立无环的 UI 变更广播模块 `crates/biliup-relay/src/ui_events.rs`**（对照上游 `src/webui/events.rs` 的类别常量与 `broadcast` 通道），提前斩断 P2-02 `history` 对 `webui` 的反向循环依赖。

## 2. 基准分支、路径白名单与红线
- **基准提交 (BASE)**：`574db234c41f341301f4297125ebe18394bcc3de`（分支 `task/phase1/P1-05`）
- **目标开发分支**：基于 `574db234c41f341301f4297125ebe18394bcc3de` 创建新分支 `task/phase2/P2-01`（严禁修改 `master`、严禁 force push、严禁 `git push`）
- **上游参考源**：`https://github.com/yayoinoyume/bilistream.git` @ `9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`（如需查阅可浅克隆至 `/tmp/ref-bilistream-p201`，严禁污染工作树）
- **严格路径白名单（超出即 BLOCK）**：
  - `crates/biliup-relay/src/**`
  - `crates/biliup-relay/tests/**`
- **严禁改动路径**：
  - `Cargo.lock`、根 `Cargo.toml`、`crates/biliup-relay/Cargo.toml`（**本卡零依赖改动**）
  - `crates/biliup-cli/**`、`app/**`、`tauri-app/**`
- **代码红线**：
  - 全 `crates/biliup-relay` 零 `textwrap`、零 `winapi`/`windows-sys`、零 `#[ignore]`；
  - `lib.rs` 禁止 crate 级 `#![allow(...)]`；
  - `cargo check --locked -p biliup-relay --all-targets` 必须 **0 error、0 warning**；
  - 严禁触网、严禁访问真实账号凭据、严禁留下孤儿/僵尸进程或污染 `$HOME/.config/bilistream/keys/`。

## 3. 具体交付清单（逐条必达，含精确对标）

### 3.1 修复 `RelayService` 并发启停、超时防护与 Drop 句柄释放（闭合 P2-A ~ P2-D）
位置：`crates/biliup-relay/src/lib.rs`
1. **P2-A（Drop 释放存储句柄）**：
   - 将 `cleaned: Arc<AtomicBool>` 的状态检查纳入 `RelayService::Drop` 判断：当 `!inner.engine_owned`，**或**虽然 `inner.engine_owned == true` 但 `inner.monitor.as_ref().is_some_and(|m| m.is_finished())` 且确认后台清理已完成（`cleaned == true`、无进行中的 `cleanup_pending`）时，释放 `inner.storage.take()` 并调用 `storage::shutdown()`；仅在监控线程确实仍在运行或仍在执行收尾清理时跳过 `storage::shutdown()`，并在注释明确边界。
2. **P2-B（并发 spawn/stop epoch 防护）**：
   - 为 `Monitor` 与 `Inner` 引入单调递增的 `epoch: u64`（及 `engine_owned_epoch: Option<u64>`）；
   - `spawn_monitor_loop_with` 递增 epoch 并记录 `engine_owned_epoch = Some(epoch)`；
   - `stop_monitor_loop` 取出旧 monitor 时记下其 `epoch`，await 完成后复位 `engine_owned` 前**必须校验** `inner.engine_owned_epoch == Some(epoch)`，避免旧 stop 抹掉新 spawn 的所有权标记。
3. **P2-C（stop 超时后 `cleanup_pending` 防旧线程误杀新推流）**：
   - 为 `Inner` 增加 `cleanup_pending: Arc<AtomicBool>`：当 `stop_monitor_loop` 等待超时、监控线程尚未完成收尾时，置位 `cleanup_pending = true`；监控线程完成 `stop_danmaku + graceful_shutdown` 后在收尾处将其复位为 `false`；
   - `spawn_monitor_loop_with` 在 `cleanup_pending == true` 期间**拒绝启动新循环**（返回清晰的公开枚举如 `pub enum MonitorSpawnOutcome { Started, AlreadyRunning, CleanupPending }`），并记录 `tracing::warn!`；保持 `RelayService::start` / `shutdown` / `health` 既有签名不被破坏。
4. **P2-D（明确区分停机结果，不再用模糊 bool）**：
   - 定义公开枚举 `pub enum MonitorStopOutcome { NotRunning, Stopped, TimedOut }`（实现 `Debug, Clone, Copy, PartialEq, Eq`）；
   - 让 `stop_monitor_loop(&self) -> MonitorStopOutcome` 明确区分「没有运行中的循环」「已确认停机并完成清理」「等待超时、清理尚未确认完成」（超时仍记录 `tracing::error!` 且不阻塞 `shutdown()` 兜底）；
   - 提供可测试的超时时长方法 `stop_monitor_loop_with_timeout(&self, timeout: Duration) -> MonitorStopOutcome`，便于单元测试在几十毫秒内真实覆盖超时路径与 `cleanup_pending` 拒启行为。

### 3.2 修复测试注入函数安全性与跨平台编译门（闭合 P2-E、P2-F）
位置：`crates/biliup-relay/src/plugins/ffmpeg.rs`、`crates/biliup-relay/tests/phase1_lifecycle.rs`
1. **P2-F（`track_local_publisher_for_test` 锁内判重防覆盖）**：
   - 在 `plugins/ffmpeg.rs` 的 `track_local_publisher_for_test` 中，先获取 `FFMPEG_SUPERVISOR.lock().await`，若 `guard.is_some()` 直接返回 `Err(io::Error::new(io::ErrorKind::AlreadyExists, ...))`，并在**同一临界区内**完成子进程 spawn 与写入 `*guard = Some(...)`，彻底消除 TOCTOU 与误杀已有推流的风险。
2. **P2-E（Linux 平台条件编译门）**：
   - 遵循项目既有惯例，给 `plugins/ffmpeg.rs` 中依赖 `sleep` 的 `track_local_publisher_for_test` 与 `tests/phase1_lifecycle.rs` 中依赖 `/proc/<pid>/stat` 和 `sleep` 的本地进程停机用例加上 `#[cfg(target_os = "linux")]`（保留不依赖 `/proc`/`sleep` 的基础存储读写重启断言在全平台可编可跑）。

### 3.3 落地真实进程内 `StatusData` 状态缓存与 `BiliStatus::apply_network`（闭合 P2-3）
位置：`crates/biliup-relay/src/compat/webui.rs`（或独立清晰模块 `crates/biliup-relay/src/state.rs` 并由 `compat/webui.rs` 桥接重导出，确保 `runtime.rs` 等既有内部调用点零破坏）
对照上游 `bilistream@9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287` 的 `src/webui/state.rs` 与 `src/app_state.rs`：
1. 完整补齐 `BiliStatus::apply_network(&mut self, net: NetworkStatus)`（填充 `ffmpeg_running`、速度、码率、fps、帧数、时长、时移、历史曲线等全部字段，保持字段名与 serde 序列化与上游一致）；
2. 补齐进程内真实状态缓存（如 `OnceLock<RwLock<StatusData>>` + `tokio::sync::Notify` 刷新唤醒器）：
   - `status_snapshot() -> StatusData`（读取当前缓存快照，并可实时合并 `current_network_status()`）；
   - `update_status_cache(StatusData)` 与 `update_status_cache_with<F: FnOnce(&mut StatusData)>(f: F)`（真实写入缓存而非丢弃）；
   - `refresh_status_cache_config_from(&Config)`（把配置中的 `room`、平台监控开关、优先频道等真实写入 `StatusData`，解决 `BiliStatus.room` 长期未赋值问题）；
   - `request_status_refresh()` 与 `wait_status_refresh_notified()`（为 P2-03 后台状态刷新 worker 提供唤醒原语）；
3. 检查 `runtime.rs` 的状态发布点（如 `publish_webui_status`），确保状态写入真实落入缓存且 `BiliStatus.room` 与 `apply_network` 数据完整可用（仅做最小必要接线，严禁修改 `runtime.rs` 原有 53+3 个测试或业务逻辑）。

### 3.4 落地独立无环的 UI 变更广播总线 `ui_events`
位置：`crates/biliup-relay/src/ui_events.rs`（并在 `lib.rs` 声明 `pub mod ui_events;`，同时在 `compat/webui.rs` 中提供薄导出 `pub mod events { pub use crate::ui_events::*; }` 以便后续迁入上游 `history`/`webui` 代码时零路径冲突）
对照上游 `bilistream@9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287` 的 `src/webui/events.rs:10-39`：
1. 定义类别常量：`STATUS = "status"`、`CLUSTER = "cluster"`、`CONFIG = "config"`、`HOLODEX = "holodex"`、`HISTORY = "history"`；
2. 提供进程内轻量 `broadcast::Sender<&'static str>` 底座：
   - `pub fn publish(kind: &'static str)`（无订阅者时安全静默，不 panic）；
   - `pub fn subscribe() -> tokio::sync::broadcast::Receiver<&'static str>`；
   - 保持纯内存、零认证耦合（认证与撤销断流将由 P2-03/P2-05 在 `biliup-cli` SSE handler 层用 `Caller::revoked()` 统一实现）。

### 3.5 补全针对性单元测试与生命周期回归测试
在 `crates/biliup-relay/src/lib.rs`（或独立单元测试模块）与 `crates/biliup-relay/tests/phase1_lifecycle.rs` 中新增纯本地、零外网测试，真实覆盖：
1. **P2-B epoch 防护测试**：模拟旧 `stop` 与新 `spawn` 交错，验证旧 `stop` 绝不会抹掉新 `spawn` 的 `engine_owned`；
2. **P2-C 超时 + `cleanup_pending` 测试**：使用短超时（如 50ms）对刻意阻塞的假监控任务调用 `stop_monitor_loop_with_timeout`，验证返回 `MonitorStopOutcome::TimedOut`、`cleanup_pending` 生效期间新 `spawn` 返回 `CleanupPending`、旧任务释放后 `cleanup_pending` 复位且允许重新 `spawn`；
3. **P2-D `MonitorStopOutcome` 三态测试**：覆盖 `NotRunning`、`Stopped`、`TimedOut`；
4. **P2-A Drop 释放测试**：监控任务已自然结束且完成清理后直接 `drop(relay)`，验证无需手工调 `storage::shutdown()` 即可立刻释放全局存储并在同目录重开；
5. **P2-F 重复登记测试**：`track_local_publisher_for_test` 连续调用两次，第二次返回 `AlreadyExists` 且不破坏第一个子进程（记得测试结束清理）；
6. **P2-3 `StatusData` + `apply_network` + `refresh_status_cache_config_from` 测试**：验证 `room`、`ffmpeg_running`、网络指标、`update_status_cache_with` 与 `status_snapshot` 真实生效；
7. **`ui_events` 广播测试**：验证 `subscribe` + `publish(HISTORY / STATUS)` 收到准确事件，无订阅者时 `publish` 不报错。

## 4. 冻结验收命令（SHA256 = `5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79`）
```bash
export PATH="$HOME/.cargo/bin:$PATH"
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```
（若隔离 worktree 缺失 `out/` 或 `resources/editor/export-runtime.js`，先跑 `npm ci && npm run build` 补齐 gitignore 前端产物，确认 `git status --porcelain` 为空。）

## 5. 自测与交付要求
1. 跑完冻结验收命令退出码 `0`；
2. `cargo check --locked -p biliup-relay --all-targets` 必须 **0 error、0 warning**；
3. 连续运行 5 次 `cargo test --locked -p biliup-relay` 必须 **5/5 全绿**（预期测试数 > 512，0 failed / 0 ignored），复测后确认零残留 `sleep` 进程、零僵尸进程、零默认密钥目录污染；
4. 确认所有改动文件 100% 命中白名单，`Cargo.lock`/`Cargo.toml`/`biliup-cli`/`app`/`tauri-app` 零改动，`git status --porcelain` 为空，不主动 push、不合并 `master`；
5. 在最终回复中输出完整结构化交付报告（含新提交 SHA、基准 SHA、diff 统计、3.1~3.5 逐条实现位置、冻结命令与 5 次复测实测输出、以及 `run.json` 代码块，供编排者归档至 `docs/work/P2-01/report.md` 与 `.work/runs/P2-01.builder.1.json`）。
