# 任务书：P0-01（Phase 0 底座搭建与依赖拆雷 — LAPTOP-PP66IJ89-WSL2 执行版）

- 编排主项目根绝对路径（Omarchy）：`/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>`（**注意：你在远端构建机 `LAPTOP-PP66IJ89-WSL2` 上运行，无法直接读写 Omarchy 路径，请将完整报告内容直接输出在最终回复中，由编排者落盘到 `docs/work/P0-01/report.md`；绝不把报告文件提交进 git**）
- 任务号：`P0-01`
- 执行机器：`LAPTOP-PP66IJ89-WSL2`（`<SESSION_ID>`）
- 目标仓库：`yayoinoyume/biliup`
- 基准 SHA（`base_sha`）：`98370ec7cdfbc12003f945f3d529b3e173b1f9e2`（来自生产分支 `master`；严禁直接修改或提交到 `master`，请在当前隔离 worktree 分支上完成开发并本地中文 commit，禁止 push）
- 前次说明：前次 `P0-01-builder-r1` 在 Omarchy 机器因无 Rust 工具链且缺 2 处白名单（`streamers.rs` 与 `use-me.ts`）主动拒收、未改任何代码；现已补全白名单并切换到 `LAPTOP-PP66IJ89-WSL2` 执行。
- 用户已批准：按 `docs/work/INTEGRATION-PLAN/proposal.md` 推荐方案全功能整合（含新增 `data/relay/` 数据目录、新增 Web 权限点 `relay.*`、基于 `master` 切分支开发、高强度 Rust 编译统一在 `LAPTOP-PP66IJ89-WSL2` 执行）
- 冻结验收命令（SHA256: `5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79`）：
  ```bash
  cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
  ```

## 1. 目标
在 `biliup` Rust workspace 中建立 `crates/biliup-relay` 底座子包，完成三大前置底座能力并彻底拆除整合技术雷区，为 Phase 1 迁入 `bilistream` 转播引擎铺平道路，同时确保 `biliup` 现有功能与全部测试零回归：
1. 解决 TLS 加密底座（`ring` 与 `aws-lc-rs` 共存）与 SQLite 驱动（`libsqlite3-sys 0.30.1` 单一链接）的编译与运行时兼容；
2. 建立 `RelayService` 与 `RelayInitConfig` 生命周期/路径抽象并接入 `ServiceRegister` 与 `serve_on` 优雅启停；
3. 挂载最小路由 `GET /v1/relay/health` 并完成 `permissions.rs` 与 `app/lib/use-me.ts` 权限点登记与集成测试。

## 2. 证据
- 根 `Cargo.toml:1-9` 为 resolver 3 的 5 成员 workspace，全部 `crates/*` 使用 `edition = "2024"`；
- `Cargo.lock` 实测：`sqlx-sqlite 0.8.6` 依赖 `libsqlite3-sys 0.30.1`；同时编入 `ring 0.17.14` 与 `aws-lc-rs 1.17.1`，全仓无 `native-tls` / `openssl-sys`，全仓未调用 `rustls::crypto::CryptoProvider::install_default`（仅 `crates/danmaku/src/client.rs:777` 显式传入 `aws_lc_rs::default_provider()`）；
- `crates/biliup-cli/src/main.rs:4-7` 与 `crates/biliup-cli/src/lib.rs:100-211`（`serve_on`）为服务入口；
- `crates/biliup-cli/src/server/infrastructure/service_register.rs:31-152` 为 `ServiceRegister`（全仓除 `service_register.rs:113` 外，仅有 `crates/biliup-cli/src/server/services/streamers.rs:214-233` 的 `#[cfg(test)]` 存在结构体字面量构造）；
- `crates/biliup-cli/src/server/infrastructure/permissions.rs:75-145` 为集中权限枚举与默认拒绝路由映射表；`every_registered_route_is_classified`（`:450`）扫描所有路由，`names_match_the_frontend_contract`（`:657-670`）强校验 `Permission::ALL` 与 `app/lib/use-me.ts:10-26` 一致。

## 3. 做什么
1. **新建工作区成员 `crates/biliup-relay`**：
   - 在根 `Cargo.toml` 的 `[workspace].members` 中加入 `"crates/biliup-relay"`。
   - 新建 `crates/biliup-relay/Cargo.toml`（`edition = "2024"`、`version.workspace = true`），复用 workspace 已有依赖（`tokio`、`reqwest`、`serde`、`serde_json`、`tracing`、`thiserror` 等），绝不引入 `native-tls` 或 `openssl-sys`。
   - **SQLite 兼容拆雷**：验证并锁定与 `biliup/Cargo.lock` 现有 `libsqlite3-sys 0.30.1` 无冲突的 SQLite 方案：
     - 优先使用与 `libsqlite3-sys 0.30.1` 匹配的 `rusqlite`（如 `rusqlite = { version = "0.32.1", features = ["bundled", "backup", "hooks"] }`），确保 `Cargo.lock` 中仅存在 1 个 `libsqlite3-sys` 且 `cargo check --locked --workspace --all-targets` 通过；
     - 若实测发现无法与 `sqlx-sqlite 0.8.6` 共存，改为使用 `sqlx`（`sqlite` + `runtime-tokio-rustls`）并在最终报告中详述原因与实测输出。
2. **TLS Provider 幂等初始化拆雷**：
   - 在 `crates/biliup-relay` 中提供 `pub fn install_crypto_provider()`，幂等调用 `let _ = rustls::crypto::ring::default_provider().install_default();`（重复调用不 panic）。
   - 在 `crates/biliup-cli/src/main.rs` 启动最早期以及 `crates/biliup-cli/src/lib.rs` 的 `serve_on` 入口调用 `biliup_relay::install_crypto_provider()`（覆盖 CLI、Tauri 和集成测试三条路径）。
3. **封装 `RelayInitConfig` 与 `RelayService` 生命周期并接入 `ServiceRegister`**：
   - 在 `crates/biliup-relay` 中实现：
     - `RelayInitConfig { pub data_dir: PathBuf, pub key_file: Option<PathBuf>, pub ffmpeg_path: Option<PathBuf> }`（`Default` 使用 `PathBuf::from("data/relay")`，绝不使用 `current_exe()`）。
     - `RelayHealthSnapshot`（可 `Serialize`，含 `enabled: bool`、`state: String`、`data_dir: String`、`sqlite_driver: &'static str`、`storage_ready: bool`）。
     - `RelayService`：支持轻量默认构造（不抢占磁盘目录，避免影响全仓 4 参 `ServiceRegister::new` 的并行单元测试）、`pub async fn start(&self, cfg: RelayInitConfig) -> Result<(), ...>`（创建 `data_dir`、做一次最小 SQLite 建表/探活写入验证并标记 `state = "ready"` / `storage_ready = true`，幂等）、`pub fn health(&self) -> RelayHealthSnapshot`、`pub async fn shutdown(&self)`（幂等优雅停机并将状态置为 `stopped`）。
   - 在 `crates/biliup-cli/Cargo.toml` 引入 `biliup-relay = { path = "../biliup-relay" }`。
   - 在 `crates/biliup-cli/src/server/infrastructure/service_register.rs`：
     - 为 `ServiceRegister` 增加 `pub relay: Arc<biliup_relay::RelayService>` 字段；
     - **保持 `ServiceRegister::new(pool, config, managers, log_handle)` 原 4 参签名不变**（内部构造默认未占盘的 `Arc::new(RelayService::new())`）；
     - 在 `ServiceRegister::cleanup` 中调用 `self.relay.shutdown().await`。
   - 在 `crates/biliup-cli/src/server/services/streamers.rs`（`:214-233` 测试 fixture）：为 `ServiceRegister { ... }` 补上 `relay: Arc::new(biliup_relay::RelayService::new())`。
   - 在 `crates/biliup-cli/src/lib.rs` 的 `serve_on` 中启动 `service_register.relay.start(RelayInitConfig { data_dir: PathBuf::from("data/relay"), key_file: None, ffmpeg_path: ... }).await`。
4. **挂载 `GET /v1/relay/health` 与前后端权限契约同步**：
   - 新建 `crates/biliup-cli/src/server/api/relay.rs`，导出到 `crates/biliup-cli/src/server/api/mod.rs`，注册 `GET /v1/relay/health`，返回 `Json(service_register.relay.health())`。
   - 在 `crates/biliup-cli/src/server/infrastructure/permissions.rs`：
     - 新增 4 个权限点：`Permission::RelayView`（`"relay.view"`）、`Permission::RelayControl`（`"relay.control"`）、`Permission::RelayConfig`（`"relay.config"`）、`Permission::RelayCluster`（`"relay.cluster"`）；
     - 同步更新 `Permission::ALL`、`Role::has`（Admin 全有；Operator 拥有 `RelayView` + `RelayControl`；Viewer 拥有 `RelayView`；`RelayConfig` 与 `RelayCluster` 仅 Admin 拥有）以及 `roles_follow_the_approved_matrix` 单测；
     - 在 `required_permission` 中将 `GET /v1/relay/health` 映射到 `Permission::RelayView`，确保 `every_registered_route_is_classified` 通过。
   - 在 `app/lib/use-me.ts`：同步把 4 个新权限点（`relay.view` / `relay.control` / `relay.config` / `relay.cluster`）加入 `Permission` union 与 `PERMISSION_LABELS`（中文显示名），确保 `names_match_the_frontend_contract` 测试通过。
5. **编写单元与集成测试**：
   - `crates/biliup-relay` 单元测试：
     - `install_crypto_provider` 重复调用幂等，且随后构造 `reqwest::Client::builder().build()` 成功；
     - `RelayService` 在临时目录 `start` → `health().storage_ready == true` → 真实 SQLite 读写探活 → `shutdown` 幂等退出。
   - `crates/biliup-cli/tests/relay_foundation.rs` 集成测试：
     - 启动真实 `serve_on`（在 `tempfile::tempdir()` 下），验证无 `--auth` 时 `GET /v1/relay/health` 返回 HTTP 200 且 JSON 包含 `"storage_ready":true`、`"state":"ready"`；
     - 验证开启 `--auth` 时未登录访问 `GET /v1/relay/health` 被拦截（401），优雅关闭信号触发后端口释放、服务正常返回。
6. **本地提交与完整回复**：
   - 先核查 `git rev-parse HEAD` 确认基于 `98370ec7cdfbc12003f945f3d529b3e173b1f9e2`；严禁改动 `master`。
   - 仅 `git add` 白名单内改动文件并做清晰中文 commit（禁止 push）。
   - 确保 `git status --porcelain` 完全干净。
   - 在最终回复中完整提供：
     1. 提交 SHA（完整 40 位）、当前分支名、worktree 绝对路径；
     2. `rustc --version && cargo --version` 输出；
     3. `git diff --name-only 98370ec7cdfbc12003f945f3d529b3e173b1f9e2..HEAD` 完整输出；
     4. SQLite 与 TLS 拆雷实测结论；
     5. 冻结验收命令（SHA256: `5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79`）的完整原始输出与退出码。

## 4. 不许碰（允许修改白名单）
仅允许新增或修改以下路径（一行一个 glob）：
- `Cargo.toml`
- `Cargo.lock`
- `crates/biliup-relay/**`
- `crates/biliup-cli/Cargo.toml`
- `crates/biliup-cli/src/main.rs`
- `crates/biliup-cli/src/lib.rs`
- `crates/biliup-cli/src/server/app.rs`
- `crates/biliup-cli/src/server/router.rs`
- `crates/biliup-cli/src/server/api/mod.rs`
- `crates/biliup-cli/src/server/api/relay.rs`
- `crates/biliup-cli/src/server/infrastructure/service_register.rs`
- `crates/biliup-cli/src/server/infrastructure/permissions.rs`
- `crates/biliup-cli/src/server/services/streamers.rs`
- `crates/biliup-cli/tests/relay_foundation.rs`
- `app/lib/use-me.ts`

严禁触碰：
- 上述白名单外的任何 `app/` 前端文件、`tauri-app/`、`migrations/`、`fleet_migrations/`、`Dockerfile`、`.env*` 等文件；
- 严禁读取 `.env*` 或任何凭据文件；
- 本阶段不迁入 `bilistream` 业务逻辑（留待 Phase 1）。

## 5. 约束
- 所有 shell/cargo 命令必须设置超时（如 `timeout 600`），并优先使用 `~/.cargo/bin`（若 PATH 未自动包含则先 `export PATH="$HOME/.cargo/bin:$PATH"` 检查）。
- 更新 `Cargo.lock` 后，必须原样运行带 `--locked` 的冻结验收命令并保证退出码 0。
- 结束前务必确认 `git status --porcelain` 为空，且不在 `master` 分支上提交。

## 6. 验收标准
1. 在干净提交上原样运行冻结验收命令（SHA256: `5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79`）：
   ```bash
   cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
   ```
   所有子命令退出码均为 0。
2. `git diff --name-only 98370ec7cdfbc12003f945f3d529b3e173b1f9e2..HEAD` 的所有文件 100% 落在第 4 节路径白名单内，且 `git status --porcelain` 为空。
3. 最终回复包含完整 40 位提交 SHA、环境版本、改动文件清单、SQLite 与 TLS 拆雷实测结论、冻结验收命令完整原始输出。
