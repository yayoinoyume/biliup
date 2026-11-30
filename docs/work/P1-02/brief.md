# 任务书：P1-02（Phase 1 B 组：B 站直播控制、弹幕命令与违规遮罩体系 + P1-01 存储重启硬门槛修复）

- 主项目根绝对路径（Omarchy）：`/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>`
  - **注意**：你在远端机器 `LAPTOP-PP66IJ89-WSL2` 上执行，无法直接写 Omarchy 路径，请把完整交付报告（含提交 SHA、基准 SHA、`git diff --stat`、改动文件清单、完整未删节自测原始输出与退出码）直接输出在你的最终回复中，由编排者归档至 `docs/work/P1-02/report.md`。
- 任务号：`P1-02`
- 目标仓库：`yayoinoyume/biliup`
- 基准提交（`base_sha`）：`6e7276aa4e7ff955df39b862d7b456d43995a2aa`（来自已验收 PASS 的 `task/phase1/P1-01`，**切勿直接基于旧 `master` 或 `P0-01`**）
- 工作分支：`task/phase1/P1-02`（起手执行 `git checkout -B task/phase1/P1-02 6e7276aa4e7ff955df39b862d7b456d43995a2aa`）
- 源参考仓库：`yayoinoyume/bilistream` @ `9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`（可临时克隆至 `.work/bilistream-ref` 只读参考源码，**提交前务必删除 `.work/`**，严禁提交进 git）
- 冻结验收命令 SHA256（无末尾换行）：`5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79`

## 1. 目标
完成两项核心工作：
1. **兑现 P1-01 审查/放行硬门槛**：解决 `storage::init` / `RelayService::shutdown` 无法同进程释放与重启的缺陷、消除测试对真实 `$HOME/.config/bilistream/keys` 的副作用、加固 `key_file` 软链校验并补齐 3 处关键测试覆盖（旧 `bilistream.db` 迁移、`StandaloneEncrypted` 枚举分支、墙钟断言抗抖动）；
2. **迁入 B 组核心（B 站直播控制 + 弹幕命令 + 弹幕客户端与违规警告体系）**：将 `bilistream` 的 `plugins/bilibili.rs`、`plugins/danmaku.rs`、`plugins/danmaku/warning.rs`、`plugins/danmaku_client.rs`（4 文件共 8,053 行、86 个原生测试）完整迁入 `crates/biliup-relay/src/plugins/`，替换 P1-01 的 `compat/bilibili.rs` 占位桩，为尚未迁入的 `history` / `notify` / `webui` / `cluster` 与 C 组极少跨引用提供清晰的薄适配层，实现全部原生与新增测试 100% 通过。

## 2. 证据（已查实的代码事实）
- **P1-01 审查与放行记录（`docs/work/P1-01/review.md`、`verdict.jsonl`）**：
  - P1-01 已在 `6e7276aa4e7ff955df39b862d7b456d43995a2aa` 验收 PASS（`biliup-relay` 119 passed / 0 failed / 0 ignored）。
  - 审查者将以下缺陷列为 P1-02 必改硬门槛：
    1. `storage/mod.rs:626,640-642` 中 `REGISTERED` / `GLOBAL` 用 `OnceLock` 导致同进程 `start -> shutdown -> start` 永久失败，`shutdown` 未释放 SQLite 连接、worker 线程与 `instance.lock` 文件锁，且 `relay_foundation` 第二个 `--auth` 实例触发单进程告警停在 disabled；
    2. `lib.rs:199-206` 与 `relay_foundation.rs:90` 传 `key_file: None`，每次跑测试往真实 `$HOME/.config/bilistream/keys/` 落孤儿密钥文件；
    3. `storage/mod.rs:277,637` 仅用词法 `std::path::absolute` 校验 `key_file` 不在 `data_dir` 内，软链可绕过；
    4. `storage/mod.rs:293-299` 的旧 `bilistream.db`（含 `-wal/-shm`）迁移无测试；
    5. `credential_bridge.rs:145` 的 `load_credentials(&RelayBiliAccountSource::StandaloneEncrypted)` 分支无测试；
    6. `events/tests.rs:155-156` 墙钟断言（50ms / 1µs）在慢机或高负载下有抖动风险。
- **`INV-P1-A2`（`docs/work/INV-P1-A2/evidence.md`）B 组精确盘点**：
  - B 组 4 个源码文件共 8,053 行、**86 个原生测试**：
    - `src/plugins/bilibili.rs`：2,012 行，16 测试（10 `#[test]` + 6 `#[tokio::test]`）
    - `src/plugins/danmaku.rs`：2,134 行，16 测试（10 `#[test]` + 6 `#[tokio::test]`）
    - `src/plugins/danmaku/warning.rs`：971 行，12 测试
    - `src/plugins/danmaku_client.rs`：2,936 行，42 测试（39 `#[test]` + 3 `#[tokio::test]`）
  - B 组依赖外部 crate：`anyhow`、`byteorder`、`flate2`、`futures-util`、`tokio-tungstenite`（必须用 rustls，禁 native-tls）、`qrcode`、`reqwest-middleware`、`reqwest-retry` 等（`INV-P1-B` 已确认绝大多数已在 `Cargo.lock` 中）。
  - B 组跨模块引用已完全摸清：
    - **B→A**：全部在 P1-01 已就位（`http`、`wbi`、`mask_pairing`、`warning_exempt`、`violation_notice`、`banned_keywords`、`source_status`、`channel_id`）；
    - **B→C（仅 4 处）**：`danmaku.rs:4-5,1344`（`twitch::get_twitch_status`、`youtube::{get_youtube_status, get_youtube_area_topic}`、`niconico_channel_identity`）与 `bilibili.rs:1528,1555`（`niconico::{niconico_cover_thumbnail_url, CHANNEL_PAGE_USER_AGENT}`）；
    - **B→非 Phase 1**：`history`（`EventKind`、`EndReason`、`STOCK_FALLBACKS`、`VIOLATION_WINDOW_SECS`、`emit`/`emit_at`、`open_session_seq`、`recording_enabled`、`bili_sample_secs`、`on_bili_started`/`on_bili_stopped`、`bili::observe_room_status(_at)`、`capture::warning_frame`、`enrich::{FETCH_TIMEOUT, parse_live_key, parse_room_live_key, redact_room_info, FetchResult, fetch_with_retry_guarded}`，以及 `danmaku_client.rs:1803-1829` 测试用到的 `history::{event::Event, schema::open_rw, writer::Writer}`）、`webui`（`state::{request_status_refresh, update_status_cache_with}`、`public::snapshot::invalidate_public_status_snapshot`）、`cluster`（`monitored_config_version`、`sync_monitored_config_after_change`、`local_monitoring_allowed`）、`notify`（`live_ended_with`）。

## 3. 做什么
1. **依赖最小化对齐（`crates/biliup-relay/Cargo.toml` 与 `Cargo.lock`）**：
   - 仅添加 B 组编译运行所需的最小依赖，优先复用 `Cargo.lock` 已有版本；
   - `tokio-tungstenite` 必须启用 `rustls` 特性且关闭默认/native-tls 特性（如 `default-features = false, features = ["connect", "handshake", "rustls-tls-webpki-roots"]` 或与 `Cargo.lock` 对齐的 rustls 特性）；
   - **硬红线**：`Cargo.lock` 中 `libsqlite3-sys` 必须严格保持 **1 个**，`native-tls` 与 `openssl-sys` 必须严格 **0 个**；严禁引入 `zip`/`open`/`textwrap`/`ksni`/`trayicon`/`winapi`。
2. **修复 P1-01 遗留的 6 项硬门槛缺陷**：
   - **同进程可释放/可重启存储**：将 `storage::GLOBAL` 与 `REGISTERED` 改造为可安全重置的结构（如 `RwLock<Option<Arc<Store>>>`），提供 `storage::shutdown()` 真正释放存储句柄、关闭 worker 线程与文件锁并清空已注册路径，由 `RelayService::shutdown()` 调用；新增同进程 `start -> shutdown -> start` 单测验证重启无报错、数据持久化可读；
   - **消除测试污染真实 `$HOME`**：`crates/biliup-relay/src/lib.rs` 与 `crates/biliup-cli/tests/relay_foundation.rs` 的所有测试显式传入位于 `TempDir` 外部独立路径的 `key_file: Some(...)`（不在 `data_dir` 内，也不落进真实 `$HOME/.config/bilistream/keys`），同时确认 `relay_foundation` 两个服务实例（含 `--auth`）各自安全启动并正常释放，不再出现单例冲突 `WARN`；
   - **防软链绕过的 `key_file` 路径校验**：对 `data_dir` 与 `key_file` 已存在的父目录做 `fs::canonicalize` 后再校验不得落于 `data_dir` 内，并补 1 个符号链接拒绝单测；
   - **旧 `bilistream.db` 迁移测试**：补 1 个单测——先建含 `documents` 的旧 `bilistream.db`（含 `-wal`），打开存储后断言原地改名为 `relay.db`、旧文件消失、文档内容完整可读；
   - **`StandaloneEncrypted` 分支测试**：补 1 个单测走 `credential_bridge::load_credentials(&RelayBiliAccountSource::StandaloneEncrypted)` 真路径；
   - **防抖动**：将 `events::tests::saturated_emit_latency` 墙钟上限放宽到合理抗抖动阈值（如 500ms / 20µs），保留全部丢弃计数与非阻塞语义断言。
3. **完整迁入 B 组 4 个源码文件（保持全部 86 个原生测试 0 删除、0 `#[ignore]`）**：
   - 迁入 `crates/biliup-relay/src/plugins/bilibili.rs`、`danmaku.rs`、`danmaku/warning.rs`、`danmaku_client.rs`（注意 `danmaku` 若建目录模块可采用 `danmaku/mod.rs` + `danmaku/warning.rs` 或 `danmaku.rs` + `danmaku/warning.rs`，保持与原模块路径 `crate::plugins::danmaku::warning` 完全兼容）；
   - `danmaku::warning::canonical_channel_id` 直接复用/再导出 `crate::plugins::channel_id::canonical_channel_id`，保持 A↔B 无环且行为字节级一致；
   - 更新 `crates/biliup-relay/src/plugins/mod.rs` 导出 B 组模块及被 B 组/后续阶段依赖的公共函数（如 `bili_stop_live`、`send_danmaku`、`bilibili`、`danmaku`、`danmaku_client` 等）；
   - **移除 `compat/bilibili.rs` 占位桩**，将 `config.rs` 等所有调用点切到真实的 `crate::plugins::bilibili`；
   - 将 `danmaku.rs` / `bilibili.rs` 的所有测试保持纯本地 mock/合成数据，**严禁发起真实外网请求或读取真实 cookie**。
4. **完善薄适配边界（`crates/biliup-relay/src/compat/`）**：
   - 全部用清晰中文注释标明替换阶段（P1-03 / Phase 2 / Phase 4 / Phase 5）；
   - `compat/history.rs`：提供 B 组所需的类型（`EventKind`、`EndReason`、`STOCK_FALLBACKS`、`VIOLATION_WINDOW_SECS`）、无副作用记录函数（`emit`/`emit_at`/`open_session_seq`/`recording_enabled`/`bili_sample_secs`/`on_bili_started`/`on_bili_stopped`/`bili::observe_room_status(_at)`/`capture::warning_frame`）、真实可用的纯函数 `enrich::{FETCH_TIMEOUT, parse_live_key, parse_room_live_key, redact_room_info, FetchResult, fetch_with_retry_guarded}`（从原 `bilistream/src/history/enrich.rs` 精确提取或等价实现，确保 `bilibili.rs:1744-1769` 原生测试原样跑通！）；对于 `danmaku_client.rs:1803-1829` 测试用到的 `history::{event::Event, schema::open_rw, writer::Writer}`，在 `compat/history.rs` 提供最小真实 SQLite 内存实现（或等价薄实现）保证该原生测试所有断言原样通过、绝不删测试也不 `#[ignore]`；
   - `compat/notify.rs`：提供 `live_ended_with` 占位函数（标注待 Phase 4 替换）；
   - `compat/webui.rs`：补齐 `state::update_status_cache_with` 与 `public::snapshot::invalidate_public_status_snapshot`（标注待 Phase 2 替换）；
   - `compat/cluster.rs`：补齐 `monitored_config_version`（返回常量 0）、`sync_monitored_config_after_change`（no-op）、`local_monitoring_allowed`（单机模式默认返回 `true`，标注待 Phase 5 替换）；
   - `compat/sources.rs`：为尚未迁入的 C 组 4 处跨调用（`twitch::get_twitch_status`、`youtube::{get_youtube_status, get_youtube_area_topic}`、`niconico::{niconico_cover_thumbnail_url, CHANNEL_PAGE_USER_AGENT, niconico_channel_identity}`）提供最小薄桩（`niconico_channel_identity` 与 `CHANNEL_PAGE_USER_AGENT` 可直接保持原纯逻辑/常量；网络拉取类函数返回明确 `Err`/空状态不发外网请求，标注待 P1-03 替换）。
5. **代码洁净度**：
   - 收敛 `crates/biliup-relay/src/lib.rs` 顶部的全 crate `#![allow(dead_code)]`（若当前未接入的模块仍需要，仅在对应未接消费模块标注局部 `#[allow(dead_code)]`，避免掩盖真实死代码）；
   - 同时移除 `RelayBiliCredentials` 上不必要的明文 `Serialize`（审查者 P2-12 建议，若无调用方仅保留必要派生）。

## 4. 不许碰（严格路径白名单，仅允许改动下列路径）
```
Cargo.lock
crates/biliup-relay/Cargo.toml
crates/biliup-relay/src/**
crates/biliup-relay/tests/**
crates/biliup-cli/tests/relay_foundation.rs
```
- 严禁修改 `master` 或 `task/phase1/P1-01` 分支、严禁 `git push`、严禁改动 `crates/biliup-cli/src/**`、`app/**`、`tauri-app/**`、根 `Cargo.toml` 或任何白名单外文件。
- 严禁读取任何真实 cookie/凭据文件或连接真实 B 站/外部服务器。

## 5. 约束
- **WSL2 环境前置**：
  1. 执行 Rust 命令前先 `export PATH="$HOME/.cargo/bin:$PATH"`；
  2. 新隔离 worktree 在运行 `biliup-cli` 测试或 `cargo check --workspace` 前，先检查 `out/` 与 `resources/editor/export-runtime.js`，缺失则执行 `timeout 300 npm ci && timeout 300 npm run build`（均已 gitignore，不污染工作树）；
  3. 临时参考目录 `.work/` 在提交前务必彻底删除，并确认 `git status --porcelain` 完全为空。
- 所有命令必须包裹 `timeout`（如 `timeout 1200`），并在报告中给出完整未删节的验收命令原始输出与退出码。
- 迁入测试不得删除或使用 `#[ignore]`；`crates/biliup-relay` 单元测试总数须达到 **≥ 200 个且 0 failed / 0 ignored**。
- 提交使用清晰中文 commit message 到分支 `task/phase1/P1-02`。

## 6. 验收标准（冻结，SHA256=`5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79`）
在 `git status --porcelain` 为空的已提交 `task/phase1/P1-02` 上，原样执行下方单行命令且最终退出码为 `0`：
```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```
并且：
1. `git merge-base 6e7276aa4e7ff955df39b862d7b456d43995a2aa HEAD` 等于 `6e7276aa4e7ff955df39b862d7b456d43995a2aa`，且 `git diff --name-only 6e7276aa4e7ff955df39b862d7b456d43995a2aa..HEAD` 全部命中第 4 节白名单；
2. `cargo test --locked -p biliup-relay` 实测通过数 **≥ 200**、**0 failed**、**0 ignored**（覆盖原 P1-01 119 测 + B 组 86 测 + 新增存储重启/软链校验/旧库迁移/StandaloneEncrypted 测）；
3. `relay_foundation` 通过（1 passed），确认无单进程单例冲突警告且测试未向真实 `$HOME/.config/bilistream/keys` 写入新密钥文件；
4. `serve_on_listener`（1 passed）、`permissions`（12 passed）、`cargo check --locked --workspace --all-targets` 零错误通过；
5. `libsqlite3-sys` 在 `Cargo.lock` 中严格为 `1` 个，`native-tls` / `openssl-sys` 为 `0` 个。
