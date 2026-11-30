任务已完成并提交。以下是完整交付报告（供编排者归档至 `docs/work/P1-04/report.md`）。

---

# P1-04 交付报告（D 组 FFmpeg 推流与优先级引擎迁入）

## 0. 结论

**状态：已完成并提交**，冻结验收命令在已提交的 `task/phase1/P1-04` 上原样串行执行，退出码 `0`。

- 分支：`task/phase1/P1-04`（原 `session/ad4b75e5` 已改名，符合分支命名要求）
- 提交 SHA：`f694b99dfd1f4153fa1e8d034bcd34d95def3e39`
- 基线 SHA：`991efb133b7d3156e19910b0a1a03338bd8afeb3`
- `git merge-base 991efb1..HEAD` == `991efb133b7d3156e19910b0a1a03338bd8afeb3` ✅
- 提交后 `git status --porcelain` 为空 ✅（`.work` 已 `rm -rf`）

## 1. 改动清单（真实 diff）

```
 crates/biliup-relay/src/compat/webui.rs     |   69 +
 crates/biliup-relay/src/lib.rs              |    4 +-
 crates/biliup-relay/src/plugins/ffmpeg.rs   | 4753 ++++++++++++++++++++++++++-
 crates/biliup-relay/src/plugins/mod.rs      |    4 +-
 crates/biliup-relay/src/plugins/priority.rs |  617 ++++
 5 files changed, 5438 insertions(+), 9 deletions(-)
```

`git diff --name-only 991efb1..HEAD` 全部命中白名单 `crates/biliup-relay/src/**`，`Cargo.lock`、`crates/biliup-relay/Cargo.toml`、根 `Cargo.toml` **零改动**。

### 1.1 `plugins/ffmpeg.rs` — 4753 行（源 4752 行 + 首行 `#![allow(dead_code)]`）

完整替换 P1-03 的 12 行 `PipedIngest` 占位桩。**逐字节校验**：

```
diff <(tail -n +2 crates/biliup-relay/src/plugins/ffmpeg.rs) .work/bilistream/src/plugins/ffmpeg.rs
→ IDENTICAL
```

保留内容：FLV 直推、HLS 时移缓存（`HLS_CACHE_SEGMENT_SECS`/`LIST_SIZE`）、画面裁剪与截图取帧、卡死/低速/冻结检测（`Lowspeed`/`StreamTimeFrozen`/`NoStats`/`IdleDrain`）、断流重连、Unix 进程组强杀（`libc::kill(-pid, SIGKILL)`）、Windows `taskkill`/`wmic`（仅 `std::process::Command`）。测试 37 个（36 `#[test]` + 1 `#[tokio::test]`）。

### 1.2 `plugins/priority.rs` — 617 行（源 616 行 + 首行 `#![allow(dead_code)]`）

同样逐字节一致（`IDENTICAL`）。保留优先频道选择、禁词/警告豁免、YouTube/Twitch 联动（`get_youtube_status_ytdlp` / `get_youtube_warning_status` / `get_twitch_warning_status` / `PREFETCH_TTL` 预取槽）。测试 9 个。

### 1.3 `plugins/mod.rs`

```diff
-//! 通用插件：A 组基础能力 + B 组 B 站直播控制与弹幕客户端 + C 组多平台源检测与发现。
+//! 通用插件：A 组基础能力 + B 组 B 站直播控制与弹幕客户端 + C 组多平台源检测与发现 + D 组推流引擎。
+pub mod priority;
+pub use priority::*;
```

`pub mod ffmpeg;` 与 `pub use ffmpeg::*;` 原本已在。**无 `ambiguous_glob_reexports` 告警**（`cargo check` 0 warning 已验证）。

### 1.4 `compat/webui.rs` — 新增 `api` 与 `NetworkStatus`

- `pub mod api`：阶段替换注释已标注（待 Phase 2 迁入 `webui/api/status.rs`）。
- `pub(crate) async fn current_network_status() -> NetworkStatus`：按源 `webui/api/status.rs:301-339` 实现，**数据是真的**——`crate::plugins::is_ffmpeg_running().await` / `is_ffmpeg_hls_cache_active()` / `get_ffmpeg_network_stats()` / `get_ffmpeg_speed()` / `get_ffmpeg_cache_speed()`，没有写死常量。
- `state::NetworkStatus`：按源 `webui/state.rs:135-152` 定义（含 `serde` 默认值与 `skip_serializing_if`）。
- `ffmpeg.rs::tests::stale_session_cannot_register_a_worker_for_replacement` **零改动通过**（实测 `plugins::ffmpeg::` 37 passed）。

### 1.5 `lib.rs`

```diff
-// 阶段替换：C 组插件仍按源仓库的 crate::cluster / crate::webui 路径引用，
+// 阶段替换：C/D 组插件仍按源仓库的 crate::cluster / crate::history / crate::webui 路径引用，
-pub(crate) use compat::{cluster, webui};
+pub(crate) use compat::{cluster, history, webui};
```

原因：迁移代码按源仓库路径写 `crate::history::emit_at` / `crate::history::EventKind::FfmpegStuck`，而本 crate 原先只有 `crate::compat::history`。加一行别名即可，避免改动已迁入代码的调用路径。

### 1.6 明确「核验后未改动」

- `compat/history.rs`：**未改动**。核验结果——`emit_at(at: u64, kind: EventKind)` 与源 `src/history/mod.rs:129` 完全一致；`EventKind::FfmpegStuck { seq: u64, run: u64, reason: &'static str }` 与源 `src/events/event.rs:258` 完全一致。无需补齐。
- `compat/cluster.rs`：**未改动**。`pub fn local_monitoring_allowed(_config: &Config) -> bool` 已存在（单机语义 `true`）。

### 1.7 依赖与洁净度

- 零新增依赖：`Cargo.toml`/`Cargo.lock` 均未出现在 diff 中。D 组只用已锁定的 `lazy_static` + `libc`。
- `#![allow(dead_code)]` 只在 `ffmpeg.rs`、`priority.rs` 两个文件顶部局部标注，**未恢复 crate 级 allow**。实测「按需」成立：移除该行会产生 5 条 dead-code 警告（`with_ffmpeg_session`、`observe_priority_sources`、`session_label`、`warning_test_support::run`、`ReaderFixture::started`——这些都是等 `runtime` 迁入才会被接线的公共面）。
- 静态核查（在已提交 HEAD 上）：`winapi|windows_sys|windows-sys` = **0**；`#[ignore` = **0**；`current_exe()/global_paths()` = **0**；`ffmpeg.rs`/`priority.rs` 无写宿主机 `$HOME`、无 `dirs::home_dir`。
- `#[cfg(windows)]`（ffmpeg.rs:755）与 `#[cfg(target_os = "windows")]`（ffmpeg.rs:3201）两处块只使用 `tokio::time::timeout` + `std::process::Command`（`taskkill`、`wmic`）。

## 2. 命令与输出

### 2.1 冻结验收命令（原样串行，SHA256 未校验脚本本体、命令逐字未改）

```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```

- 首次运行（冷缓存）退出码 `0`，耗时 373 s。
- 提交后在 `f694b99` 上复跑：**`FROZEN_EXIT=0`**，耗时 115 s（含下面 5 次复测）。

分段结果：

| 段 | 结果 | 退出码 |
| --- | --- | --- |
| `cargo test -p biliup-relay`（lib） | `453 passed; 0 failed; 0 ignored` | 0 |
| 同上（无集成测试目标 / doctests） | `0 passed; 0 failed` | 0 |
| `relay_foundation` | `1 passed; 0 failed` | 0 |
| `serve_on_listener` | `1 passed; 0 failed` | 0 |
| `permissions`（`--lib` 过滤） | `12 passed; 0 failed`（1240 filtered） | 0 |
| `cargo check --locked --workspace --all-targets` | 0 error（耗时 1m07s） | 0 |
| `libsqlite3-sys` 计数 | `1` | 0 |
| `native-tls` / `openssl-sys` | 0 命中 | 0 |

模块级细分（用于证明 407 + 37 + 9）：

```
cargo test --locked -p biliup-relay --lib plugins::ffmpeg::   → running 37 tests / 37 passed (416 filtered)
cargo test --locked -p biliup-relay --lib plugins::priority:: → running  9 tests /  9 passed (444 filtered)
```

### 2.2 五次并发稳定性复测（提交后在 `f694b99` 上）

```
RUN 1 exit=0 test result: ok. 453 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 10.89s
RUN 2 exit=0 test result: ok. 453 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 11.04s
RUN 3 exit=0 test result: ok. 453 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 11.32s
RUN 4 exit=0 test result: ok. 453 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 11.03s
RUN 5 exit=0 test result: ok. 453 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 10.67s
```

5/5 全绿，无全局状态串扰（`FFMPEG_SUPERVISOR` / `FFMPEG_COUNTER_TEST_LOCK` 未互相拖垮）、无端口/进程竞态。提交前同样跑过 5 次，也是 5/5 × 453 passed。

### 2.3 biliup-relay 0 warning

```
cargo check --locked -p biliup-relay --all-targets (touch 强制重编译)
→ check_exit=0 warnings=0 errors=0
```

（`cargo check --workspace --all-targets` 里出现的 7 条 `unreachable_code` 来自 `crates/biliup-cli/src/server/api/*`，1 条 `unused dependency nom` 来自 `crates/danmaku`，均为既有问题，不在 `biliup-relay`，不在白名单内，未触碰。）

## 3. 环境前置

- Rust 路径：每条命令前 `export PATH="$HOME/.cargo/bin:$PATH"`。
- 前端产物缺失（`out/`、`resources/editor/export-runtime.js`、`node_modules/` 三个都无），已按要求先跑 `npm ci && npm run build`，退出码 `0`（日志收尾 `EXIT=0`）。这些产物全部被 `.gitignore` 覆盖，未进入提交。
- 上游源：`git clone --depth 1 https://github.com/yayoinoyume/bilistream.git .work/bilistream`，`rev-parse HEAD` = `9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287` ✅（无需二次 fetch）。
- 提交前 `rm -rf .work`，`git status --porcelain` 为空 ✅。

## 4. 未验证 / 风险

1. **Windows 分支未实际编译运行**：`#[cfg(windows)]` 的 `taskkill`/`wmic` 路径只做静态核查（确认仅用 `std::process::Command`），本次验收在 Linux/WSL2 上，Windows 目标未交叉编译。
2. **dead-code 被局部 allow 掩盖**：`with_ffmpeg_session`、`observe_priority_sources`、`session_label`、`warning_test_support::{run, ReaderFixture::started}` 目前无调用方（等 `runtime` 迁入才接线）。这是阶段性的、有意为之；Phase 2 接线时应移除这两个文件的 `#![allow(dead_code)]`，否则真死代码不会被发现。
3. `compat/webui.rs::api::current_network_status` 为阶段实现：字段集合与源一致，但源里同样发送它的 `apply_realtime_stream_metrics` 等调用方尚未迁入，因此本阶段只有 `ffmpeg.rs` 的测试在消费它（1 个用例，已通过）。
4. `cargo check --workspace --all-targets` 的输出里有既存的 `biliup-cli`/`danmaku` 警告，未处理（白名单外，且非本次引入）。

---

**需要编排者决定的：**

1. 是否放行本 SHA `f694b99`（我按规矩不自判 PASS）。
2. 归档报告时，请把第 4 节第 2 条（dead-code allow 的移除时机）写进 Phase 2 的任务书，否则后续接线时容易漏掉。

**可能改变判断的：** 全部结论都基于本机一次真实运行（`FROZEN_EXIT=0` + 5/5 × 453），未在 Windows 上验证；分支未 push、未合并、未打 tag。
