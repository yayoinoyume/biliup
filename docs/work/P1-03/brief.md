# 任务书：P1-03（Phase 1 C 组：多平台直播源检测与发现体系完整迁入）

- 主项目根绝对路径（Omarchy）：`/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>`
  - **注意**：你在远端机器 `LAPTOP-PP66IJ89-WSL2` 上执行，无法直接写 Omarchy 路径，请把完整交付报告（含提交 SHA、基准 SHA、`git diff --stat`、改动文件清单、设计取舍、完整未删节的冻结验收命令原始输出与退出码、跳过项与风险）直接输出在你的最终回复中，由编排者归档至 `docs/work/P1-03/report.md`。
- 任务号：`P1-03`
- 目标仓库：`yayoinoyume/biliup`
- 基准提交（`base_sha`）：`24e48cf5a5473955365780d16c450e13d79b980a`（来自已验收 PASS 的 `task/phase1/P1-02`，**切勿直接基于旧 `master`、`P0-01` 或 `P1-01`**）
- 工作分支：`task/phase1/P1-03`（起手执行 `timeout 30 git checkout -B task/phase1/P1-03 24e48cf5a5473955365780d16c450e13d79b980a`）
- 源参考仓库：`https://github.com/yayoinoyume/bilistream.git`（固定参考提交 `9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`，可浅克隆到临时目录 `.work/bilistream` 读取源码，**提交前务必彻底删除 `.work/`**）

## 1. 目标（一句话）
将 `bilistream` 的 Phase 1 C 组多平台源检测与发现体系（YouTube / Twitch / Niconico / Holodex / Riot，共 17 个源码文件、13,948 行、196 个原生测试）完整迁入 `crates/biliup-relay/src/plugins/`，彻底替换 `compat/sources.rs` 与 `compat/youtube_cookies.rs` 占位桩让 B 组弹幕校验和 Niconico 封面抓取接入真实实现，补齐 C 组所需的 `compat/cluster.rs` / `compat/webui.rs` / `compat/ffmpeg.rs` 薄适配层，移除 `youtube_hours.rs` 中的 `current_exe()` 路径依赖，实现全部原生与既有测试 100% 通过。

## 2. 证据（已查实的代码事实）
- **P1-02 已验收 PASS（`24e48cf5a5473955365780d16c450e13d79b980a`）**：`biliup-relay` 实测 211 passed / 0 failed / 0 ignored；`libsqlite3-sys`=1、`native-tls`/`openssl-sys`=0。
- **INV-P1-A2（`docs/work/INV-P1-A2/evidence.md`，源 `bilistream@9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`）**：
  - C 组 17 个文件完整清单（合计 13,948 行、196 个原生测试）：
    1. `src/plugins/holodex.rs`（439 行，1 测）
    2. `src/plugins/holodex_account.rs`（89 行，0 测）
    3. `src/plugins/niconico.rs`（1,083 行，19 测）——注意第 10 行引用 `super::ffmpeg::PipedIngest`（C→D 唯一 1 处）
    4. `src/plugins/niconico_live.rs`（1,211 行，20 测）
    5. `src/plugins/niconico_session.rs`（294 行，3 测）
    6. `src/plugins/riot.rs`（83 行，2 测）
    7. `src/plugins/twitch.rs`（707 行，8 测）
    8. `src/plugins/twitch_live.rs`（738 行，12 测）
    9. `src/plugins/youtube.rs`（1,766 行，28 测）
    10. `src/plugins/youtube_channel.rs`（148 行，3 测）
    11. `src/plugins/youtube_cookies.rs`（556 行，8 测）
    12. `src/plugins/youtube_data.rs`（1,477 行，23 测）
    13. `src/plugins/youtube_hours.rs`（301 行，6 测）——注意 `youtube_hours.rs:124` 使用 `std::env::current_exe()` 仅作非测试开关，实际持久化走 `crate::storage::write_document`
    14. `src/plugins/youtube_index.rs`（905 行，15 测）
    15. `src/plugins/youtube_websub.rs`（1,168 行，10 测）
    16. `src/plugins/youtube_discovery/mod.rs`（1,813 行，23 测）
    17. `src/plugins/youtube_discovery/rss.rs`（1,170 行，15 测）
  - C 组对非 Phase 1 模块的外部符号（精确边界）：
    - `webui`：`webui::stream_list::{wake, any_leased}`（niconico_live / twitch_live / youtube_index / youtube_discovery）、`webui::listen::listen_bind`（youtube_websub）
    - `cluster`：`cluster::{yt_index_role, YtIndexRole, YtIndexPayload, cluster_monitored_channels, may_subscribe_websub}` 以及测试辅助 `cluster::with_yt_index_role`（youtube_data / youtube_index / youtube_websub / youtube_discovery）
    - `history` / `notify` / `tray` / `updater`：C 组零引用！
  - C 组第三方依赖：`biliup/Cargo.lock` 已有 `axum 0.8.9`、`base64 0.23.1`、`hmac 0.12.1`、`sha1 0.10.7`（及 `0.11.0`）、`tower 0.5.3`、`percent-encoding 2.3.2`、`lazy_static 1.5.0`、`futures-util`、`serde_urlencoded`、`reqwest-middleware`、`reqwest-retry`、`getrandom`、`libc` 等。`youtube_websub.rs:345-356` 仅调用 `Hmac::<Sha1>::new_from_slice` + `update` + `verify_slice`，可直接复用 `Cargo.lock` 现有版本，避免新增无关包版本！

## 3. 具体要做什么（严格按以下清单落实）
1. **完整迁入 C 组 17 个源码文件**至 `crates/biliup-relay/src/plugins/`：
   - 原样保留全部业务逻辑与 **196 个原生测试**（绝不删测试、绝不使用 `#[ignore]`）；
   - `plugins/mod.rs` 按原 `bilistream/src/plugins/mod.rs` 声明并再导出对应模块（`holodex`、`holodex_account`、`niconico`、`niconico_live`、`niconico_session`、`riot`、`twitch`、`twitch_live`、`youtube`、`youtube_channel`、`youtube_cookies`、`youtube_data`、`youtube_discovery`、`youtube_hours`、`youtube_index`、`youtube_websub` 及 `pub use`）；
   - **彻底移除旧占位桩**：删除 `compat/sources.rs` 与 `compat/youtube_cookies.rs`（同步更新 `compat/mod.rs`、`lib.rs`、`config.rs`、`plugins/bilibili.rs`、`plugins/danmaku.rs`），使 B 组弹幕校验 YT/TW、B 站 Niconico 封面抓取、配置 Netscape Cookie 校验全部切至真实 C 组模块！
2. **移除 `youtube_hours.rs` 中的 `current_exe()` 依赖**：
   - 将 `youtube_hours.rs:124` 的 `std::env::current_exe().ok().filter(|_| !cfg!(test))` 替换为纯布尔持久化开关（`!cfg!(test)`），不再调用 `current_exe()` 构造无用路径，保留其全部原生 6 个测试不变。
3. **补齐最小清晰薄适配层（全部带中文阶段替换注释）**：
   - **`compat/ffmpeg.rs`（或由 `plugins/mod.rs` 临时导出，待 P1-04 替换）**：为 `niconico.rs:10` 的唯一 C→D 引用提供 `#[derive(Clone, Debug)] pub struct PipedIngest { pub program: String, pub args: Vec<String> }`（精确匹配 `bilistream/src/plugins/ffmpeg.rs:73-77`）；
   - **`compat/cluster.rs`**：补齐 `YtIndexRole`（`Standalone` / `Owner` / `Peer(Arc<YtIndexPayload>)`，含 `is_peer()`）、`YtIndexPayload`（含 `version` / `videos` / `discovered` 及 `answers()`）、`yt_index_role()`（单机默认返回 `Standalone`；`#[cfg(test)]` 下用 `tokio::task_local!` 实现 `with_yt_index_role`，保证 `youtube_discovery` 和 `youtube_index` 的全部原生聚类角色测试零改动原样通过！）、`cluster_monitored_channels(cfg: &Config) -> HashSet<String>`（参照源实现单机返回空集或配置频道集合，对齐调用语义）、`may_subscribe_websub(cfg: &Config) -> bool`（单机模式返回 `true`），均标注待 Phase 5 替换；
   - **`compat/webui.rs`**：补齐 `stream_list::{wake(), any_leased() -> bool /* false */}` 与 `listen::listen_bind() -> IpAddr /* 127.0.0.1 */`，标注待 Phase 2 替换。
4. **顺手收口 P1-02 r2 审查留下的 2 处极小存储改进（均在白名单内）**：
   - `storage/mod.rs:681`：`REGISTERED` 同路径比对改用 `normalize_for_check` 后的规范路径，避免同一物理目录用软链/不同拼写调用 `init` 时报误导性的锁冲突错误；
   - 保持 `crates/biliup-relay/Cargo.toml` 依赖最小化：优先使用 `biliup/Cargo.lock` 现有版本（如 `hmac = "0.12"` + `sha1 = "0.10"`、`base64 = "0.23"`、`axum = "0.8"`、`tower = "0.5"`、`getrandom`、`libc`），严禁引入 `native-tls` / `openssl-sys` / 第二个 `libsqlite3-sys` / `zip` / `open` / `textwrap` / `ksni` / `trayicon` / `winapi`。
5. **代码洁净度**：
   - 仅在尚未接入 `runtime` 消费的模块顶部按需局部标注 `#![allow(dead_code)]`，不得恢复 crate 级 `#![allow(dead_code)]`；
   - 确保 `cargo check --locked -p biliup-relay --all-targets` **0 warning**（或仅无新增警告）。

## 4. 不许碰（严格路径白名单，仅允许改动下列路径）
```
Cargo.lock
crates/biliup-relay/Cargo.toml
crates/biliup-relay/src/**
crates/biliup-relay/tests/**
```
- 严禁修改 `master`、`task/phase1/P1-01` 或 `task/phase1/P1-02` 分支；严禁 `git push`；严禁改动 `crates/biliup-cli/**`（含 `serve_on_listener.rs`）、`app/**`、`tauri-app/**`、根 `Cargo.toml` 或任何白名单外文件。
- 严禁读取任何真实 cookie/凭据文件或向真实外部网络发送请求（所有测试只允许本地 mock / `127.0.0.1`）。

## 5. 约束
- **WSL2 环境前置**：
  1. 执行 Rust 命令前先 `export PATH="$HOME/.cargo/bin:$PATH"`；
  2. 若缺少前端产物 `out/` 或 `resources/editor/export-runtime.js`，先执行 `timeout 300 npm ci && timeout 300 npm run build`（均已 gitignore，不污染工作树）；
  3. 临时参考目录 `.work/` 在提交前务必彻底删除，并确认 `git status --porcelain` 完全为空。
- 所有命令必须包裹 `timeout`（如 `timeout 1800`）；冻结验收命令必须**串行原样执行**（勿并行跑多个 `cargo test` 二进制）；报告中如实粘贴各段完整测试汇总与退出码，**不要折叠改写计数行**。
- 提交使用清晰中文 commit message 到分支 `task/phase1/P1-03`。

## 6. 验收标准（冻结，SHA256=`5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79`）
在 `git status --porcelain` 为空的已提交 `task/phase1/P1-03` 上，原样执行下方单行命令且最终退出码为 `0`：
```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```
并且：
1. `git merge-base 24e48cf5a5473955365780d16c450e13d79b980a HEAD` 等于 `24e48cf5a5473955365780d16c450e13d79b980a`，且 `git diff --name-only 24e48cf5a5473955365780d16c450e13d79b980a..HEAD` 全部命中第 4 节白名单；
2. `cargo test --locked -p biliup-relay` 实测通过数 **≥ 395**、**0 failed**、**0 ignored**（覆盖既有 ~205+ 测 + C 组全部 196 个原生测试；`compat/sources.rs` 与 `compat/youtube_cookies.rs` 已彻底删除）；
3. `relay_foundation`（1 passed）、`serve_on_listener`（1 passed）、`permissions`（12 passed）、`cargo check --locked --workspace --all-targets` 零错误通过；
4. `libsqlite3-sys` 在 `Cargo.lock` 中严格为 `1` 个，`native-tls` / `openssl-sys` 为 `0` 个，未新增禁止 crate；
5. `youtube_hours.rs` 中无 `current_exe()` 调用，全 `biliup-relay` 无 `#[ignore]`。
