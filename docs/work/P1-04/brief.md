# 任务书：P1-04（Phase 1 第 4 卡：D 组 FFmpeg 推流与优先级引擎迁入）

## 1. 目标（一句话）
在已放行通过的 `P1-03` 提交（`991efb133b7d3156e19910b0a1a03338bd8afeb3`，分支 `task/phase1/P1-03`）基础上，切出新分支 `task/phase1/P1-04`，从 `bilistream@9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287` 完整迁入 **D 组 2 个核心引擎模块**（`ffmpeg.rs` + `priority.rs`，共 ~5,368 行 / 46 个原生测试），替换 `P1-03` 临时留下的 12 行 `plugins/ffmpeg.rs` 占位桩，补齐最小 `compat/` 阶段薄适配（`compat/history.rs` 的 `FfmpegStuck`、`compat/webui.rs` 的 `api::current_network_status`），实现**零新增第三方依赖、零警告、453+ 测并发稳定通过**。

## 2. 起点与参考源
- **目标仓库**：`yayoinoyume/biliup`（当前隔离 worktree，执行机 `LAPTOP-PP66IJ89-WSL2`）
- **起点 SHA**：`991efb133b7d3156e19910b0a1a03338bd8afeb3`（请先 `timeout 30 git checkout -B task/phase1/P1-04 991efb133b7d3156e19910b0a1a03338bd8afeb3`，确认 `git merge-base 991efb133b7d3156e19910b0a1a03338bd8afeb3 HEAD == 991efb133b7d3156e19910b0a1a03338bd8afeb3`）
- **上游参考仓库**：`https://github.com/yayoinoyume/bilistream.git` @ `9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`
  - 可用 `timeout 120 git clone --depth 1 https://github.com/yayoinoyume/bilistream.git .work/bilistream`（并验证 `git -C .work/bilistream rev-parse HEAD == 9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`，若浅克隆 HEAD 移动则 `git -C .work/bilistream fetch --depth 1 origin 9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287 && git -C .work/bilistream checkout --detach 9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`）。
  - **提交前必须彻底 `rm -rf .work`**，保证 `git status --porcelain` 完全为空。

## 3. 具体交付清单（完整语义迁入，严禁静默删减或弱化测试）
1. **迁入 D 组 2 个核心模块到 `crates/biliup-relay/src/plugins/`**：
   - `crates/biliup-relay/src/plugins/ffmpeg.rs`（完整替换 `P1-03` 的 12 行 `PipedIngest` 占位桩；源约 4,752 行，37 个测试：36 `#[test]` + 1 `#[tokio::test]`）：
     - 保持与 `plugins/niconico.rs` 对 `super::ffmpeg::PipedIngest` 的真实接线；
     - 完整保留 FLV 直推、HLS 时移缓存、画面裁剪与截图取帧、卡死/低速/冻结检测、断流重连、Unix 进程组强杀（`libc::kill`）、Windows `taskkill`/`wmic`（均仅用 `std::process::Command`，**零 `winapi`/`windows-sys`**）；
     - 核查 `ffmpeg.rs` 全文无 `current_exe()`、无 `global_paths()`、无写宿主机 `$HOME`、无 `#[ignore]`；
   - `crates/biliup-relay/src/plugins/priority.rs`（源约 616 行，9 个 `#[test]`）：
     - 完整保留优先频道选择、禁词/警告豁免与 YouTube/Twitch 联动逻辑。
2. **更新 `crates/biliup-relay/src/plugins/mod.rs`**：
   - 声明 `pub mod priority;`（`pub mod ffmpeg;` 已存在）；
   - 补齐 `pub use ffmpeg::*;` 与 `pub use priority::*;`（与源 `bilistream/src/plugins/mod.rs` 对齐；若出现 `ambiguous_glob_reexports` 告警，查清重名符号并保持 0 warning）。
3. **补齐最小阶段薄适配（`crates/biliup-relay/src/compat/`）**：
   - `crates/biliup-relay/src/compat/history.rs`：
     - 对照源 `bilistream/src/history/mod.rs` 确认/补齐 `EventKind::FfmpegStuck { seq, run, reason }` 变体及 `emit_at` 签名，保持与 Phase 2 真实 `history` 引擎签名 100% 一致；
   - `crates/biliup-relay/src/compat/webui.rs`：
     - 新增 `pub mod api`（标明阶段替换注释：待 Phase 2 迁入 `webui/api/status.rs` 后替换）；
     - 参照源 `bilistream/src/webui/state.rs:135-152` 定义 `NetworkStatus` 结构体，参照源 `bilistream/src/webui/api/status.rs:301-339` 实现真实的 `pub(crate) async fn current_network_status() -> NetworkStatus`（调用 `crate::plugins::is_ffmpeg_running()` 等真实状态函数，而非写死常量），确保 `ffmpeg.rs` 中的 `stale_session_cannot_register_a_worker_for_replacement` 测试零改动通过；
   - `crates/biliup-relay/src/compat/cluster.rs`：确认已提供 `local_monitoring_allowed(&Config) -> bool`（单机语义 `true`），若已存在则无需改动。
4. **代码洁净度、跨平台与依赖红线**：
   - **零新增依赖**：D 组仅用已锁定的 `lazy_static` 与 `libc`，**禁止改动 `Cargo.lock` 与 `crates/biliup-relay/Cargo.toml`**；
   - 仅在尚未接入 `runtime` 的 `ffmpeg.rs` 与 `priority.rs` 顶部按需局部标注 `#![allow(dead_code)]`，**不得恢复 crate 级 `#![allow(dead_code)]`**；
   - 确认 `cargo check --locked -p biliup-relay --all-targets` **0 warning**；
   - 静态核查 `crates/biliup-relay` 全目录零 `winapi` / `windows_sys` / `windows-sys`、零 `#[ignore`；核查 `ffmpeg.rs` 中所有 `#[cfg(windows)]` / `#[cfg(target_os = "windows")]` 块仅使用 `std`；
   - **并发稳定性核验**：连续运行 **5 次** `timeout 180 cargo test --locked -p biliup-relay --lib`，要求 **5/5 全部 453+ passed / 0 failed / 0 ignored**，提前排除测试间全局状态串扰（如 `FFMPEG_SUPERVISOR` / 计数器锁）或端口/进程竞态。

## 4. 不许碰（严格路径白名单，仅允许改动下列路径）
```
crates/biliup-relay/src/**
crates/biliup-relay/tests/**
```
- 严禁改动 `Cargo.lock`、`crates/biliup-relay/Cargo.toml`、根 `Cargo.toml`、`crates/biliup-cli/**`、`app/**`、`tauri-app/**` 或任何白名单外文件。
- 严禁修改 `master`、`task/phase1/P1-01`、`task/phase1/P1-02`、`task/phase1/P1-03` 分支；严禁 `git push`。
- 严禁读取任何真实 cookie/凭据文件或向外部网络发请求（所有测试只允许本地 mock / 合成数据）。

## 5. 约束
- **WSL2 环境前置**：
  1. 执行 Rust 命令前先 `export PATH="$HOME/.cargo/bin:$PATH"`；
  2. 若缺少 gitignore 的前端产物 `out/` 或 `resources/editor/export-runtime.js`，先运行 `timeout 300 npm ci && timeout 300 npm run build`；
  3. 提交前务必 `rm -rf .work`，确认 `git status --porcelain` 完全为空。
- 所有命令必须加 `timeout`；冻结验收命令必须**串行原样执行**；报告中完整粘贴提交 SHA、`git diff --stat 991efb133b7d3156e19910b0a1a03338bd8afeb3..HEAD`、`git diff --name-only 991efb133b7d3156e19910b0a1a03338bd8afeb3..HEAD`、各段测试计数、5 次并发稳定性复测输出、`biliup-relay` 0 warning 验证及退出码，由编排者归档至 `docs/work/P1-04/report.md`。
- 使用清晰中文 commit message 提交至分支 `task/phase1/P1-04`。

## 6. 验收标准（冻结，SHA256=`5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79`）
在 `git status --porcelain` 为空的已提交 `task/phase1/P1-04` 上，原样执行下方单行命令且最终退出码为 `0`：
```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```
并且：
1. `git merge-base 991efb133b7d3156e19910b0a1a03338bd8afeb3 HEAD` == `991efb133b7d3156e19910b0a1a03338bd8afeb3`，且 `git diff --name-only 991efb133b7d3156e19910b0a1a03338bd8afeb3..HEAD` 全部命中第 4 节白名单（`Cargo.lock` 与 `Cargo.toml` 零改动）；
2. `cargo test --locked -p biliup-relay` 实测通过数 **≥ 453**（407 + 37 + 9）、**0 failed**、**0 ignored**，且连续 5 次整包并行复测全绿；
3. `relay_foundation`（1 passed）、`serve_on_listener`（1 passed）、`permissions`（12 passed）、`cargo check --locked --workspace --all-targets` 零错误通过，`cargo check --locked -p biliup-relay --all-targets` **0 warning**；
4. `libsqlite3-sys`=1、`native-tls`/`openssl-sys`=0、全 `crates/biliup-relay` 零 `winapi`/`windows-sys`、零 `#[ignore]`、`ffmpeg.rs`/`priority.rs` 零 `current_exe()`。
