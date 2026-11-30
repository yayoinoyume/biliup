# 任务书：P1-01（Phase 1 底座：加密存储、配置模型、事件/日志、A 组通用插件与 B 站账号桥接）

- 主项目根绝对路径（Omarchy）：`/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>`
  - **注意**：你在远端机器 `LAPTOP-PP66IJ89-WSL2` 上执行，无法直接写 Omarchy 路径，请把完整交付报告（含提交 SHA、基准 SHA、`git diff --stat`、改动文件清单、完整未删节自测原始输出与退出码）直接输出在你的最终回复中，由编排者归档至 `docs/work/P1-01/report.md`。
- 任务号：`P1-01`
- 目标仓库：`yayoinoyume/biliup`
- 基准提交（`base_sha`）：`271851c4cc81fd7ae85c3b9136a0bb3c21281417`（来自已放行通过的 `task/phase0/P0-01`，**切勿直接基于旧 `master`**）
- 工作分支：`task/phase1/P1-01`（请先执行 `git checkout -B task/phase1/P1-01 271851c4cc81fd7ae85c3b9136a0bb3c21281417`）
- 源参考仓库：`yayoinoyume/bilistream` @ `9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`（可临时克隆至 `.work/bilistream-ref` 读取源码，**提交前务必删除 `.work/`**，严禁提交进 git）
- 冻结验收命令 SHA256：`e42ff24baf85714efe835cc9960b95503d673583a7eaf91babd7e5281073db4d`

## 1. 目标
把 `bilistream` 的底层加密存储（`storage/`）、配置模型（`config.rs`）、进程状态（`app_state.rs`）、事件总线（`events/`）、日志脱敏与捕获（`logging.rs`）、测试辅助（`test_support.rs`）以及基础通用插件 A 组（`http`、`subprocess`、`wbi`、`stream_item`、`source_status`、`banned_keywords`、`violation_notice`、`mask_pairing`、`warning_exempt`）完整迁入 `crates/biliup-relay`，并新增 **B 站账号桥接模块（`credential_bridge.rs`）** 与非 Phase 1 模块的薄适配边界（`compat`），让 `RelayService::start` 真正初始化加密存储（`data/relay/relay.db`）且 100% 跑通所有迁入的原生单元测试与新增桥接测试。

## 2. 证据（已查实的代码事实）
- `INV-P1-A1`（`docs/work/INV-P1-A1/evidence.md`）：
  - 底层 6 大模块共 6,188 行、63 个测试；Edition 2024 敏感项（`set_var`/`remove_var`/`static mut`/`gen`/`unsafe fn`）0 命中；
  - `rusqlite` 调用全为 0.32 兼容老 API，`backup`/`hooks` 零 API 调用点；仅 `revision`/`updated_at`（`u64`）需显式 `i64::try_from` / `u64::try_from` 校验以兼容无 `fallible_uint` feature 的 `rusqlite 0.32.1`；
  - `paths.rs:20-48` 硬校验 **key 文件不得位于 data 目录内**（`paths.rs:42-47`、`mod.rs:257-259`），因此 `RelayInitConfig { data_dir, key_file, ffmpeg_path }` 收口路径时，`key_file: None` 默认仍应落在 `data_dir` 外部（按原 XDG/LOCALAPPDATA + `sha256(data_dir)` 派生，或当传入显式 `key_file: Some(p)` 时严格校验不在 `data_dir` 内）；
  - `config.rs` 已全走 `storage` 文档（`config.json` / `cookies.json`），`current_exe()` 仅残留于旧路径键，必须彻底移除对 `current_exe()` 的依赖。
- `INV-P1-A2`（`docs/work/INV-P1-A2/evidence.md`）：
  - 插件 A 组（9 个文件：`http.rs`、`subprocess.rs`、`wbi.rs`、`stream_item.rs`、`source_status.rs`、`banned_keywords.rs`、`violation_notice.rs`、`mask_pairing.rs`、`warning_exempt.rs`）共 2,134 行、44 个测试；唯一反向边是 `warning_exempt.rs:111,126` 调用 `super::danmaku::warning::canonical_channel_id`。
- `INV-P1-B`（`docs/work/INV-P1-B/evidence.md`）：
  - `biliup` 现有 B 站凭据文件（`LoginInfo`，`crates/biliup/src/uploader/credential.rs:263-279`）为明文 JSON，含 `cookie_info: {"cookies":[{"name":"SESSDATA","value":"..."}, ...]}`、`token_info: {"access_token","expires_in","mid","refresh_token"}`、`sso`、`platform`；
  - `biliup` `Cargo.lock` 已包含几乎全部所需 crate，且零 `native-tls` / `openssl-sys`、单一 `libsqlite3-sys 0.30.1`；
  - `crates/biliup-cli/tests/relay_foundation.rs` 当前断言 `data/relay/relay.sqlite3` 存在。

## 3. 做什么
1. **依赖对齐（`crates/biliup-relay/Cargo.toml` 与 `Cargo.lock`）**：
   - 仅添加 P1-01 实际编译所需的最小 crate，优先复用 `biliup` workspace 与 `Cargo.lock` 已有版本（如 `reqwest = { workspace = true }`、`serde`、`serde_json`、`serde_urlencoded`、`tokio`、`tracing`、`tracing-subscriber`、`chrono`、`regex`、`thiserror`、`async-trait`、`ring = "0.17.14"`、`rusqlite = { version = "0.32.1", features = ["bundled", "backup", "hooks"] }`、`rustls`、`sha2 = "0.10"`、`hmac = "0.12"`、`md-5 = "0.10"`、`base64 = "0.23"`、`zeroize = "1.8"`、`getrandom = "0.3"`、`lazy_static = "1.4"`、`anyhow = "1.0"`、`percent-encoding = "2.3"`、`libc = "0.2"` 等）。
   - **禁止**引入 `native-tls`、`openssl-sys`、第二个 `libsqlite3-sys`，**禁止**引入 `zip`、`open`、`textwrap`、`ksni`、`trayicon`、`winapi` 等非 P1-01 所需依赖。
   - 若 `hmac 0.12` / `md-5 0.10` 与原版 `0.13` / `0.11` 有 trait 导入差异，做最小等价适配，确保加密/签名结果字节级一致。
2. **迁入底层基建与路径收口（`crates/biliup-relay/src/`）**：
   - 迁入 `storage/`（`crypto.rs`、`documents.rs`、`paths.rs`、`mod.rs`、`tests.rs`）：
     - 将主加密数据库统一命名为 `relay.db`（落于 `<data_dir>/relay.db`，兼容保留对旧 `bilistream.db` 导入/备份格式的完整兼容）；
     - 彻底移除 `current_exe()` 路径依赖，支持通过 `RelayInitConfig { data_dir, key_file, .. }` 注入路径并保留“key 不得在 data_dir 内部”的安全硬校验；
     - 用显式 `i64::try_from` / `u64::try_from` 适配 `rusqlite 0.32.1`（拒绝负数或超范围值）；
     - 保留全部加密文档读写、事务写入、加密备份导出/恢复能力及 18 个 storage 原生测试。
   - 迁入 `config.rs`（25 测）、`app_state.rs`（3 测）、`events/`（`event.rs`、`mod.rs`、`tests.rs`，5 测）、`logging.rs` + `logging/test_capture.rs`（10 测）、`test_support.rs`（1 测）。
   - 不迁入 `deps.rs`（留待后续工具管理阶段按需适配，避免引入 `zip` 与旧 `webui::assets` 耦合）。
3. **迁入通用基础插件 A 组（`crates/biliup-relay/src/plugins/`）**：
   - 迁入 `http.rs`、`subprocess.rs`、`wbi.rs`（缓存路径收口到 `data_dir/.wbi_cache`，不得读 `current_exe()`）、`stream_item.rs`、`source_status.rs`、`banned_keywords.rs`、`violation_notice.rs`、`mask_pairing.rs`、`warning_exempt.rs`，完整保留全部 44 个原生测试；
   - 解除 `warning_exempt.rs` 对 `danmaku::warning::canonical_channel_id` 的反向边：将 `canonical_channel_id` 提炼到独立纯函数（如 `plugins/channel_id.rs` 或 `warning_exempt.rs` 公开导出供后续 `danmaku::warning` 复用），行为与原版 100% 一致。
4. **建立薄适配边界（`crates/biliup-relay/src/compat/` 或内部模块重导出）**：
   - 为尚未迁入的 `webui`（如 `parse_bind`、`events::publish`、`state::StatusData` / `request_status_refresh`、`stream_list::wake`、`public::remap_after_areas_change`）、`cluster`（`ClusterState`、`membership::Membership`）、以及 `plugins` 后续模块（如 `youtube_cookies::validate_netscape` / `cleanup_stale`、`priority::clear_prefetched_playable_stream`、`set_config_updated`）提供最小、清晰、带中文注释说明“待 P1-02/P1-03/Phase 2/Phase 5 替换”的薄适配层，保证不删减任何迁入的原生测试，且 `storage/documents.rs` 中的 Netscape cookie 基础格式校验保持真实有效（不写空过假校验）。
5. **新增 B 站账号桥接模块（`crates/biliup-relay/src/credential_bridge.rs`）**：
   - 定义清晰、可序列化的 `RelayBiliAccountSource` 枚举：
     - `StandaloneEncrypted`（使用转播模块 `relay.db` 内加密存储的 `cookies.json`）；
     - `BiliupCookieFile { path: PathBuf }`（复用 `biliup` 现有明文 `cookies.json` 文件）。
   - 提供只读解析函数：从 `biliup` 格式 JSON（含 `cookie_info.cookies` 数组与 `token_info`）提取 `RelayBiliCredentials { sessdata, bili_jct, dede_user_id, dede_user_id_ck_md5, access_token, refresh_token, mid }`，并能转换为 `config.rs` 所需的 B 站凭据结构；缺失必要字段时返回明确语义错误且错误消息中**绝不泄露 cookie/token 明文**。
   - 编写充分的单元测试（全部使用合成占位 JSON：正常解析、缺字段报错、错误脱敏校验、与 `StandaloneEncrypted` 切换读取验证）。
6. **升级 `RelayService::start` 与探活测试**：
   - 更新 `crates/biliup-relay/src/lib.rs`：保持 `RelayInitConfig`、`RelayService`、`RelayHealthSnapshot`、`install_crypto_provider` 对外签名向后兼容；`RelayService::start` 改为真正初始化 `storage`（落盘 `<data_dir>/relay.db` 并生效 `cfg.key_file`；未显式传入 `key_file` 时使用符合“不在 data_dir 内”约束的默认 key 路径），完成后更新健康快照 `state: "ready"`、`storage_ready: true`；`shutdown()` 保持幂等安全。
   - 同步更新 `crates/biliup-cli/tests/relay_foundation.rs` 中的落盘文件断言，从旧的 `data/relay/relay.sqlite3` 更新为统一的 `data/relay/relay.db`（并确认 key 文件未被错误写进 `data/relay/` 内部）。

## 4. 不许碰（严格路径白名单，仅允许改动下列路径）
```
Cargo.lock
crates/biliup-relay/Cargo.toml
crates/biliup-relay/src/**
crates/biliup-relay/tests/**
crates/biliup-cli/tests/relay_foundation.rs
```
- 严禁修改 `master` 分支、严禁 `git push`、严禁改动 `crates/biliup-cli/src/**`、`app/**`、`tauri-app/**`、`Cargo.toml` 或任何白名单外文件。
- 严禁读取任何真实 cookie/凭据文件或连接外部服务器（含 `<TEST_HOST>`）。

## 5. 约束
- **WSL2 环境前置**：
  1. 执行 Rust 命令前先 `export PATH="$HOME/.cargo/bin:$PATH"`；
  2. 新隔离 worktree 在运行 `biliup-cli` 测试或 `cargo check --workspace` 前，先执行 `timeout 300 npm ci && timeout 300 npm run build` 生成被 gitignore 忽略的 `out/` 与 `resources/editor/export-runtime.js`；
  3. 提交前务必删除临时参考目录 `.work/`，并确保 `git status --porcelain` 完全为空。
- 所有命令必须包裹 `timeout`（例如 `timeout 900`），并在报告中给出完整未删节的验收命令原始输出与退出码（不要省略测试通过行）。
- 迁入测试不得删除或用 `#[ignore]` 跳过；`crates/biliup-relay` 单元测试总数应达到 **≥ 110 个且 0 failed / 0 ignored**。
- 提交使用清晰中文 commit message 到分支 `task/phase1/P1-01`。

## 6. 验收标准（冻结，SHA256=`e42ff24baf85714efe835cc9960b95503d673583a7eaf91babd7e5281073db4d`）
在 `git status --porcelain` 为空的已提交 `task/phase1/P1-01` 上，原样执行下方单行命令且最终退出码为 `0`：
```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```
并且：
1. `git diff --name-only 271851c4cc81fd7ae85c3b9136a0bb3c21281417..HEAD` 全部命中第 4 节白名单；
2. `cargo test --locked -p biliup-relay` 实测通过数 ≥ 110、0 failed、0 ignored（覆盖 storage、config、events、logging、app_state、A 组插件、credential_bridge 与 RelayService）；
3. `relay_foundation` 验证 `data/relay/relay.db` 真实加密库落盘且 `/v1/relay/health` 返回 `ready`、`--auth` 返回 401；
4. `libsqlite3-sys` 在 `Cargo.lock` 中严格为 1 个，`native-tls` / `openssl-sys` 为 0 个；
5. `cargo check --locked --workspace --all-targets` 零错误通过。
