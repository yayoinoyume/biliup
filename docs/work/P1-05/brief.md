# 任务书：P1-05（Phase 1 收官卡：E 组核心调度运行时 `runtime.rs` 迁入与 `RelayService` 生命周期接线）

## 1. 目标（一句话）
在已放行通过的 `P1-04` 提交（`f694b99dfd1f4153fa1e8d034bcd34d95def3e39`，分支 `task/phase1/P1-04`）基础上，切出新分支 `task/phase1/P1-05`，从 `bilistream@9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287` 完整迁入 **E 组核心调度运行时 `runtime.rs`**（~5,544 行 / 53 个原生测试），彻底移除 `textwrap` 与淘汰的 `launch.rs` 耦合，删除旧占位桩 `compat/priority.rs` 并接通 `config.rs` 真实优先频道预取槽清理，同时把 `RelayService` 的优雅停机生命周期与引擎主循环边界打通，**零新增第三方依赖、零警告、506+ 测并发稳定通过**，正式完成 Phase 1 全部核心转播引擎迁入。

## 2. 起点与参考源
- **目标仓库**：`yayoinoyume/biliup`（当前隔离 worktree，执行机 `LAPTOP-PP66IJ89-WSL2`）
- **起点 SHA**：`f694b99dfd1f4153fa1e8d034bcd34d95def3e39`（先执行 `timeout 30 git checkout -B task/phase1/P1-05 f694b99dfd1f4153fa1e8d034bcd34d95def3e39`，确认 `git merge-base f694b99dfd1f4153fa1e8d034bcd34d95def3e39 HEAD == f694b99dfd1f4153fa1e8d034bcd34d95def3e39`）
- **上游参考仓库**：`https://github.com/yayoinoyume/bilistream.git` @ `9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`
  - 可浅克隆到 `.work/bilistream` 并核对 `git -C .work/bilistream rev-parse HEAD == 9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`；
  - **提交前务必 `rm -rf .work`**，保证 `git status --porcelain` 完全为空。

## 3. 具体交付清单（完整语义迁入，严禁静默删减或弱化测试）
1. **迁入 `crates/biliup-relay/src/runtime.rs`**（对照源 `bilistream/src/runtime.rs`，53 个测试：51 `#[test]` + 2 `#[tokio::test]`）：
   - **去 `launch.rs` 耦合**：不迁入被 `biliup-cli` 淘汰替换的 CLI/tray/单密码入口 `src/runtime/launch.rs`；删除顶部 `mod launch;` / `pub use launch::{...};`，保留极简幂等 `fn init_logger() {}`（注释说明日志初始化已由宿主 `biliup-cli` 统一负责）；将 `graceful_shutdown()` 调整为 `pub(crate) async fn graceful_shutdown()`（并公开/内部暴露 `run_bilistream` 供 `RelayService` 按需驱动）；
   - **去 `textwrap` 依赖**（严禁引入 `textwrap` crate）：仅替换 `:3504` 处唯一的 `textwrap::fill(title_text, max_w)`，使用已声明的 `unicode_width`（`UnicodeWidthStr` / `UnicodeWidthChar`）实现简洁的按显示宽度折行辅助函数 `wrap_display_width(text: &str, max_width: usize) -> Vec<String>`，保持终端状态框排版与原有全部 53 个测试语义等价；
   - 其余核心逻辑（选源探测、优先频道自动切流、防撞车、违规词跳过、LoL Riot ID 监控、B 站开播/换标题/换分区/换封面/人脸与封禁码处理、推流会话状态机与断流重连、自动停播延迟策略、换台/结束弹幕公告、全部 53 个测试）**原样保真迁入**，不得删减逻辑或修改断言。
2. **补齐最小阶段薄适配（`crates/biliup-relay/src/compat/`）并暴露到 `lib.rs`**：
   - `crates/biliup-relay/src/compat/notify.rs`（新建，并在 `compat/mod.rs` 与 `lib.rs` 导出 `pub(crate) use compat::notify;`）：
     - 参照源 `bilistream/src/notify/live_events.rs:607-613` 与 `src/notify/mod.rs:233-254` 提供 `pub mod live_events { pub struct LiveSource { stream_key, platform, channel, title } }`、`pub fn live_source(info: live_events::LiveSource)`、`pub fn live_ended(cause: BroadcastEndCause)`（真实调用 `crate::events::emit(EventKind::BroadcastStarted / BroadcastEnded)`，并注明待 Phase 4 接入 QQ 机器人通知消费）；
   - `crates/biliup-relay/src/compat/history.rs`：
     - 补齐 `pub use crate::events::event::EndReason;` 与阶段 `SessionGuard`（参照源 `bilistream/src/history/mod.rs:538-670` 的 `start` / `start_with_area` / `record_ffmpeg_started` / `record_ffmpeg_exited` / `finish` / `Drop` 签名与事件发射语义，注明待 Phase 2 迁入 `history.sqlite` 完整替换）；
   - `crates/biliup-relay/src/compat/cluster.rs`：
     - 参照源 `bilistream/src/cluster/types.rs:205-211`、`fencing.rs:229-263`、`version.rs:46-71` 补齐 `ClusterStreamIdentity`、`local_monitoring_block_reason(&Config) -> Option<String>`（单机 `None`）、`wait_for_local_monitoring(&Config)`（单机立即返回）、`record_stream_exit(bool)`（no-op）、`local_may_push(&Config, Option<ClusterStreamIdentity>) -> bool`（单机 `true`）、`clear_local_stream()`（no-op），以及**真实确定性计算的 `monitored_config_version(&Config) -> String`**（参照源 `version.rs` 对监控相关字段归一化哈希，保证 `runtime.rs` 的 4 处 `monitored_config_version` 测试真实有效，不写死常量）；
   - **删除旧桩 `crates/biliup-relay/src/compat/priority.rs`**（闭合 P1-04 审查 P2-1）：
     - 将 `crates/biliup-relay/src/config.rs:1092` 切换为调用真实实现 `crate::plugins::priority::clear_prefetched_playable_stream()`，从 `compat/mod.rs` 删除 `pub mod priority;`，彻底删除 `compat/priority.rs`。
3. **打通 `RelayService` 生命周期接线与 Phase 1 端到端本地集成测试**：
   - 在 `crates/biliup-relay/src/lib.rs` 声明 `pub mod runtime;`；
   - 在 `crates/biliup-relay/src/service.rs`：
     - `RelayService::shutdown()` 顺序执行：通知并等待可选监控任务停止（如有）→ `crate::plugins::stop_danmaku().await` → `crate::runtime::graceful_shutdown().await`（即 `stop_ffmpeg().await`）→ 释放存储句柄（确保同进程 `start -> shutdown -> start` 仍保持完全可重启，零句柄/锁泄漏）；
     - 保持默认 `RelayService::start(cfg)` **不自动发起外部网络轮询**（确保 `biliup-cli` 的 `relay_foundation` / `serve_on_listener` 测试完全离线、快速且不触网），提供显式入口方法（如 `spawn_monitor_loop` / `stop_monitor_loop`）供 Phase 2 启动控制 API 调用；
   - 在 `crates/biliup-relay/tests/` 新增 1 个纯本地、零外网集成测试（如 `tests/phase1_lifecycle.rs`），端到端验证：
     1. `RelayService::start` 初始化独立临时 `data_dir` 与外部 `key_file`；
     2. 加密存储配置写入与重载能真实触发 `plugins::priority::clear_prefetched_playable_stream()`（验证旧桩替换生效）；
     3. `compat::webui::api::current_network_status().await` 在空闲态返回 `ffmpeg_running == false`；
     4. `RelayService::shutdown().await` 完整执行停弹幕 + 停 FFmpeg + 释放存储，同进程再次 `RelayService::start` 可干净重启且数据完整保留。
4. **代码洁净度、跨平台与依赖红线**：
   - **零新增第三方依赖**：**严禁改动 `Cargo.lock` 与 `crates/biliup-relay/Cargo.toml`**；
   - 仅在尚未被 Phase 2 API 消费的局部项/模块按需保留 `#[allow(dead_code)]`，**不得恢复 crate 级 `#![allow(dead_code)]`**；确认 `cargo check --locked -p biliup-relay --all-targets` **0 warning**；
   - 确认全 `crates/biliup-relay` 零 `winapi`/`windows_sys`/`windows-sys`、零 `#[ignore]`、`runtime.rs` 零 `current_exe()` / `global_paths()`；
   - **并发稳定性核验**：连续运行 **5 次** `timeout 180 cargo test --locked -p biliup-relay`（覆盖全部单测 + 集成测试），要求 **5/5 全绿**。

## 4. 不许碰（严格路径白名单，仅允许改动下列路径）
```
crates/biliup-relay/src/**
crates/biliup-relay/tests/**
```
- 严禁改动 `Cargo.lock`、`crates/biliup-relay/Cargo.toml`、根 `Cargo.toml`、`crates/biliup-cli/**`、`app/**`、`tauri-app/**` 或任何白名单外文件。
- 严禁修改 `master`、`task/phase1/P1-01`..`P1-04` 分支；严禁 `git push`。
- 严禁读取任何真实 cookie/凭据文件或向外部网络发请求（所有测试只允许本地 mock / 合成数据）。

## 5. 约束
- **WSL2 环境前置**：
  1. 执行 Rust 命令前先 `export PATH="$HOME/.cargo/bin:$PATH"`；
  2. 若缺少 gitignore 的前端产物 `out/` 或 `resources/editor/export-runtime.js`，先运行 `timeout 300 npm ci && timeout 300 npm run build`；
  3. 提交前务必 `rm -rf .work`，确认 `git status --porcelain` 完全为空。
- 所有命令必须加 `timeout`；冻结验收命令必须**串行原样执行**；报告中完整粘贴提交 SHA、`git diff --stat f694b99dfd1f4153fa1e8d034bcd34d95def3e39..HEAD`、`git diff --name-only f694b99dfd1f4153fa1e8d034bcd34d95def3e39..HEAD`、各段测试计数、5 次并发稳定性复测输出、`biliup-relay` 0 warning 验证及退出码，由编排者归档至 `docs/work/P1-05/report.md`。
- 使用清晰中文 commit message 提交至分支 `task/phase1/P1-05`。

## 6. 验收标准（冻结，SHA256=`5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79`）
在 `git status --porcelain` 为空的已提交 `task/phase1/P1-05` 上，原样执行下方单行命令且最终退出码为 `0`：
```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```
并且：
1. `git merge-base f694b99dfd1f4153fa1e8d034bcd34d95def3e39 HEAD` == `f694b99dfd1f4153fa1e8d034bcd34d95def3e39`，且 `git diff --name-only f694b99dfd1f4153fa1e8d034bcd34d95def3e39..HEAD` 全部命中第 4 节白名单（`Cargo.lock` 与 `Cargo.toml` 零改动，`compat/priority.rs` 已彻底删除）；
2. `cargo test --locked -p biliup-relay` 实测通过数 **≥ 507**（lib ≥ 506：453 + 53 个 `runtime.rs` 测试，加上 `tests/phase1_lifecycle.rs` ≥ 1）、**0 failed**、**0 ignored**，且连续 5 次全包复测全绿；
3. `relay_foundation`（1 passed）、`serve_on_listener`（1 passed）、`permissions`（12 passed）、`cargo check --locked --workspace --all-targets` 零错误通过，`cargo check --locked -p biliup-relay --all-targets` **0 warning**；
4. `libsqlite3-sys`=1、`native-tls`/`openssl-sys`=0、全 `crates/biliup-relay` 零 `winapi`/`windows-sys`、零 `textwrap`、零 `#[ignore]`、`runtime.rs` 零 `current_exe()`。
