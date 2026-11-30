# 调查任务书：INV-P2-0304（Phase 2 剩余三卡 P2-03 / P2-04 / P2-05 施工蓝图精查）

## 1. 目标（一句话）
只读精查 `bilistream@9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287` 的 `src/webui/**` 与 `biliup` 的 `crates/biliup-cli/src/server/**`，为 `P2-03`（第一批业务 API）、`P2-04`（第二批业务 API）和 `P2-05`（`/v1/relay/*` 全量挂载与权限统一）出具一份**逐文件、逐函数、逐依赖、可直接转化为施工白名单与验收标准**的证据包。

## 2. 纪律红线
- **严格只读**：不修改任何仓库文件、不切分支/不写 commit、不跑 `cargo`/`npm` 构建（避免生成产物）。
- **所有结论必须附带确切文件路径与行号**；查不到的明确标 `UNKNOWN`，绝不猜测。
- **参考路径**：当前工作区为 `yayoinoyume/bilistream`（核验 `HEAD == 9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`）；需要对照 `biliup` 宿主侧与历史证据时，只读查看：
  - `/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/biliup/Cargo.toml`
  - `/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/biliup/crates/biliup-cli/Cargo.toml`
  - `/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/biliup/crates/biliup-cli/src/server/`
  - `/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INV-P2-A/evidence.md`
  - `/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INV-P2-B/evidence.md`
  - `/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/P2-01/review-r3.md`（若存在）及 `/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/P2-02/review-r2.md`
- **严禁读取任何凭据/密钥文件**（`.env`、cookies、keyfile 等）。
- **所有 shell 命令必须加 `timeout`**。

## 3. 必查 6 大维度
1. **`P2-03`（第一批 API）逐文件施工清点**：
   - 覆盖：`src/app_state.rs`、`src/webui/mod.rs`、`src/webui/server.rs`（公共辅助与路由组装）、`src/webui/events.rs`（SSE 变更流）、`src/webui/api/status.rs`（含后台状态刷新 worker）、`stream_control.rs`、`stream_switch.rs`、`stream_list.rs`、`admin_stream_list.rs`、`history.rs`（ETag + 1MiB 限制 + clean）、`setup.rs` 中的 `logs`/`deps`/`version` 等。
   - 给出每个文件的：行数、非 ignore 测试数、公开/内部 handler 列表、请求/响应字段摘要、对 `config`/`storage`/`history`/`plugins`/`runtime`/`cluster`/`notify` 的全部引用点（重点标出对 `cluster`/`notify` 的引用如何先经 `compat` 过渡）。
2. **`P2-04`（第二批 API）逐文件施工清点**：
   - 覆盖：`config.rs`（脱敏 GET + `secret_revision` CAS POST + 优先频道）、`manage.rs`（频道/分区 CRUD）、`setup.rs`、`setup_data.rs`（向导/Holodex 收藏/YouTube Handle/B站扫码登录/房间号）、`crop.rs`（抓帧裁剪/时移）、`storage.rs`（备份/48MiB 恢复/YouTube Cookies/player-filter）、`holodex_auth.rs`、`youtube_api_status.rs` 以及 `src/webui/api/` 下所有其余文件（确保零遗漏！）。
   - 给出：**明确淘汰/不迁入清单**（如旧单密码 `auth.rs`、自更新 `updater`、桌面托盘等）及对应替换/剥离位置；标出敏感路径（48MiB body limit、加密备份恢复、B站扫码凭据桥接、YouTube Cookies 写入）。
3. **外部 crate 依赖精准核查**：
   - 核对 `P2-03` 与 `P2-04` 代码实际 import 的全部第三方 crate 与 `biliup/Cargo.toml` + `crates/biliup-cli/Cargo.toml` 的版本对照。
   - 重点排查：`axum` 0.8 路由语法差异（`:param` → `{param}`）、`tokio-stream`/`futures`、`tower-http`、`qrcode`/`base64`/`percent-encoding` 等；**明确哪些可零新增依赖直接复用，哪些需新增，且严禁引入 `native-tls`/`openssl-sys` 或第二份 `libsqlite3-sys`**。
4. **跨 crate 分层边界与 SSE 撤销断流方案**：
   - 比较“API handler 放 `crates/biliup-relay/src/api/**` 并导出无认证 `axum::Router<Arc<RelayService>>` 给 `biliup-cli` 统一挂 `/v1/relay/*`” vs “放 `biliup-cli`”的利弊，给出最优无环架构与 `Cargo.toml` 最小改动清单。
   - 精确对接 `biliup-cli` 现有 SSE / `HoldPermit` / `--auth` 会话撤销断流机制（带 `biliup-cli` 精确文件行号）。
   - 检查 `P2-01` 遗留 `P2-3`/`P2-5` 与 `P2-02` 遗留 `P2-1~P2-7`（从 `docs/work/P2-02/review-r2.md` 读取），列明建议在 `P2-03` 顺手闭合的小项。
5. **`P2-05` 路由与 `permissions.rs` 权限映射全表**：
   - 完整列出 `bilistream` 全部 `/api/*` + 公开 5 路由 + `/websub/youtube` 映射到 `biliup-cli` 的 `/v1/relay/*` 目标路径、HTTP 方法、对应 `relay.*` 细粒度权限点（对照 `biliup-cli/src/server/infrastructure/permissions.rs` 现有命名规范），以及 `biliup-cli` 路由扫描测试需要扩展的文件清单。
6. **风险与未知项**：明确标注潜在阻塞、并发/体量风险与未查清点。

## 4. 交付要求
- 请将完整结构化证据包直接写入你的最终回复（同时若可写，可保存副本到 `/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INV-P2-0304/evidence.md`；无论是否落盘，最终回复必须包含完整正文供编排者归档）。