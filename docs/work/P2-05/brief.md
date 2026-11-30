# P2-05 建造者任务书（Phase 2 收官：/v1/relay/* 全量挂载、三级权限统一、SSE 撤销断流、WebSub 验签入口与 8 后台 Worker 生命周期收口）

## 0. 授权与起点硬约束（用户已明确批准）
- **敏感区批准**：用户已于 2026-11-25 明确批准 `P2-05` 涉及的鉴权权限变更、对外 `/v1/relay/*` 接口路径、`/v1/relay/storage/restore` 局部 48MiB 放开、YouTube WebSub 免 Cookie 验签入口、8 个后台 Worker 随主服务统一启停，以及将已放行 `P2-04` 快进同步到 `origin/feat/relay-integration`。
- **分支与起点准备（严禁碰 `master`，严禁 `--force`）**：
  1. 先把当前本地会话分支改名为 `task/phase2/P2-05`；
  2. 核对远端分支：`origin/feat/relay-integration` 应为 `cda17eaf9103a9e4b2d9f87b8c1ff03b93126079`、`origin/task/phase2/P2-04` 应为 `3a8191c37e13a8b881b4e950eb9d7cafa2bf228f`、`origin/master` 为 `98370ec7cdfbc12003f945f3d529b3e173b1f9e2`；
  3. 确保本地分支起点严格等于 `3a8191c37e13a8b881b4e950eb9d7cafa2bf228f`（即 `P2-04` 放行 PASS 锚点）；
  4. 将已放行的 `3a8191c37e13a8b881b4e950eb9d7cafa2bf228f` **纯快进**推送同步到开发集成分支：`git push origin 3a8191c37e13a8b881b4e950eb9d7cafa2bf228f:refs/heads/feat/relay-integration`（严禁 `--force`，若非快进立即停止汇报）；
  5. 全部 `P2-05` 提交建立在 `3a8191c37e13a8b881b4e950eb9d7cafa2bf228f` 之上，推送到 `origin/task/phase2/P2-05`，**严禁**改动或推送 `master`，也不要把未放行的 `P2-05` 推到 `feat/relay-integration`。
- **Git 署名规范**：author 与 committer 均使用 `111715843+yayoinoyume@users.noreply.github.com`（注意检查环境变量 `GIT_AUTHOR_EMAIL` / `GIT_COMMITTER_EMAIL` 是否覆盖 `-c`，提交前先显式设置并提交后 `git log -1 --format=fuller` 核验）。
- **零新增外部依赖**：严禁改动根目录 `Cargo.toml`、任意 `crates/*/Cargo.toml` 与 `Cargo.lock`（保持 `libsqlite3-sys == 1`、`native-tls == 0`、`openssl-sys == 0`）。

## 1. 改动文件白名单（越界即判违规）
只允许修改以下文件（禁止改动 `Cargo.toml`、`Cargo.lock`、`app/**`、`tauri-app/**`、`crates/biliup-cli/src/server/api/fleet*.rs`）：
1. `crates/biliup-relay/src/**`
2. `crates/biliup-cli/src/lib.rs`
3. `crates/biliup-cli/src/server/app.rs`
4. `crates/biliup-cli/src/server/router.rs`
5. `crates/biliup-cli/src/server/api/relay.rs`
6. `crates/biliup-cli/src/server/infrastructure/permissions.rs`
7. `crates/biliup-cli/src/server/infrastructure/service_register.rs`（仅在确需调整注入时最小改动）
8. `crates/biliup-cli/tests/relay_foundation.rs`

## 2. 上游精确路径核验（严禁猜测）
请将 `yayoinoyume/bilistream@9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287` 浅克隆至 `/tmp`（核对完即删），读取上游 `src/webui/server.rs` 原文核实以下两组被历史文档脱敏的路径精确字面量：
- `status::niconico_session_status`（GET）与 `status::check_niconico_session`（POST）
- `storage::{youtube_cookie_status, import_youtube_cookies, clear_youtube_cookies}`（GET/POST/DELETE）
核实后全部统一挂载在 `/v1/relay/...` 前缀下，并在施工报告中列出核实后的完整原文路径。

## 3. 核心实现要求

### 3.1 全量 `/v1/relay/*` 路由挂载与作用域（`api/relay.rs` + `app.rs` + `router.rs`）
1. **静态扫描强合规**：所有受保护的 `/v1/relay/*` 路由必须在 `crates/biliup-cli/src/server/api/relay.rs` 中使用**完整字面量** `.route("/v1/relay/...", ...)` 显式声明（**禁止**用 `.nest("/v1/relay", ...)` 导致 `permissions.rs` 路由扫描器提取短路径漏扫）；并将 `/v1/relay/health` 统一收归 `api::relay::router()`（从 `router.rs` 移除重复注册）。
2. **鉴权层作用域硬边界**：
   - 在 `app.rs` 中，受保护的 `api::relay::router(services.clone())` 必须 merge 到 `protected_routes` 且在 `with_optional_auth(protected_routes, enable_login_guard)` **之前**；
   - **严禁**把 relay 路由放进 `fleet.router()` 或经过 `fleet.guard`。
3. **单路由 48MiB 放开**：
   - **仅对** `POST /v1/relay/storage/restore` 单独挂载 `.layer(axum::extract::DefaultBodyLimit::max(48 * 1024 * 1024))`（遵循 `router.rs:161/207/208/236` 先例）；
   - 绝不放宽全局或其它 `/v1/relay/*` 路由的 body limit。
4. **Axum 0.8 签名适配**：
   - `crop::get_crop` / `crop::get_ffmpeg_cache` 形参为裸 `String`，在路由层用 `|Path(platform): Path<String>| ...` 包装；
   - `biliup-relay` 暴露干净的 `AppState` / handler 公共入口（如 `RelayService::app_state()` 或 `biliup_relay::webui::app_state()`），在 `api/relay.rs` 中无痛对接宿主 `Router<()>`，不破坏既有 `ServiceRegister` 状态结构。
5. **YouTube WebSub 回调免登录但验签入口**：
   - 挂载 `GET / POST /v1/relay/websub/youtube` 到 `with_optional_auth` **之外**（因为 YouTube Hub 推送不带浏览器 Cookie），直接复用 `biliup_relay::plugins::youtube_websub` 原有 `verify_token` + `X-Hub-Signature` HMAC 校验与 `BODY_LIMIT`；
   - 同时检查 `youtube_websub.rs` 中生成或校验回调路径的逻辑（不破坏既有单测，确保 `/v1/relay/websub/youtube` 路径一致可用）；
   - 在 `permissions.rs` 的免扫白名单中精确登记 `"/v1/relay/websub/youtube"` 并附注释说明其自带 Hub HMAC/verify_token 鉴权。
6. **明确不挂载**：
   - 集群路由（`/cluster/v1/history`、`/cluster/capabilities`，留 Phase 5）；
   - 淘汰路由（`/update/{check,status,download}`、`/setup/login` `trigger_login`、旧单密码鉴权/登出路由）。

### 3.2 冻结权限矩阵（`permissions.rs`）
1. 将 `crates/biliup-cli/src/server/api/relay.rs` 加入 `permissions.rs` 中 `every_registered_route_is_classified` 的 `include_str!` 源码列表，确保每一条注册路由都被静态强检查覆盖，零盲区。
2. 精确按以下三级角色矩阵实现 `required_permission(method, route, raw_path)`（Admin=全开；Operator=RelayView+RelayControl；Viewer=RelayView）：
   - **`Permission::RelayView`**（GET 只读类）：
     - `GET /v1/relay/health`
     - `GET /v1/relay/status`
     - `GET /v1/relay/network-status`
     - `GET /v1/relay/events`（SSE）
     - `GET /v1/relay/version`
     - `GET /v1/relay/logs`
     - `GET /v1/relay/deps/status`
     - `GET /v1/relay/channels`
     - `GET /v1/relay/areas`
     - `GET /v1/relay/areas/catalog`
     - `GET /v1/relay/banned-keywords`
     - `GET /v1/relay/holodex/streams`
     - `GET /v1/relay/holodex/auth/status`
     - `GET /v1/relay/youtube/keys`
     - `GET /v1/relay/history/status`
     - `GET /v1/relay/history/summary`
     - `GET /v1/relay/history/sessions`
     - `GET /v1/relay/history/events`
     - `GET /v1/relay/history/stats`
     - `GET /v1/relay/config`（已脱敏）
     - `GET /v1/relay/player-filter`
     - `GET /v1/relay/manage/areas`
     - `GET /v1/relay/manage/channels`
     - `GET /v1/relay/setup-status`
     - `GET /v1/relay/setup/bili-room`
     - `GET /v1/relay/crop/{platform}`
     - `GET /v1/relay/ffmpeg-cache/{platform}`
     - `GET /v1/relay/<niconico-session精确路径>`
   - **`Permission::RelayControl`**（运维控制/切流/手动刷新/抓帧/清历史）：
     - `POST /v1/relay/start`
     - `POST /v1/relay/stop`
     - `POST /v1/relay/restart`
     - `POST /v1/relay/danmaku`
     - `POST /v1/relay/cover`
     - `POST /v1/relay/area`
     - `POST /v1/relay/title`
     - `POST /v1/relay/channel`
     - `POST /v1/relay/toggle-youtube-monitor`
     - `POST /v1/relay/toggle-twitch-monitor`
     - `POST /v1/relay/toggle-niconico-monitor`
     - `POST /v1/relay/priority-channel/release-warning`
     - `POST /v1/relay/holodex/switch`
     - `GET /v1/relay/refresh/youtube`
     - `GET /v1/relay/refresh/twitch`
     - `GET /v1/relay/refresh/niconico`
     - `GET /v1/relay/refresh/priority-channel`
     - `POST /v1/relay/<niconico-session精确路径>/check`
     - `POST /v1/relay/history/clean`
     - `POST /v1/relay/crop/capture/{platform}`
   - **`Permission::RelayConfig`**（仅 Admin：配置/凭据/存储备份恢复/频道分区增删改/向导保存与扫码绑定）：
     - `POST /v1/relay/config`
     - `POST /v1/relay/priority-channel`
     - `POST /v1/relay/banned-keywords`
     - `GET /v1/relay/storage`
     - `POST /v1/relay/storage/backup`
     - `POST /v1/relay/storage/restore`
     - `GET / POST / DELETE /v1/relay/<youtube-cookies精确路径>`
     - `POST /v1/relay/player-filter`
     - `POST / PUT / DELETE /v1/relay/manage/areas`
     - `POST / PUT / DELETE /v1/relay/manage/channels`
     - `POST /v1/relay/channels/resolve-youtube`
     - `POST /v1/relay/setup/save-config`
     - `POST /v1/relay/setup/holodex-favorites`
     - `GET /v1/relay/setup/login-status`
     - `GET /v1/relay/setup/qrcode`
     - `POST /v1/relay/setup/poll-login`
     - `POST /v1/relay/crop/update`
     - `POST /v1/relay/ffmpeg-cache/update`
3. 注意同一路径不同 HTTP 方法的精准区分（`/v1/relay/config`、`/v1/relay/banned-keywords`、`/v1/relay/player-filter`、`/v1/relay/manage/areas`、`/v1/relay/manage/channels` 都是 GET -> `RelayView`，写方法 -> `RelayConfig`），并在 `permissions.rs` 单元测试中覆盖每条双方法路由和三角色矩阵。

### 3.3 SSE 撤销断流双保险（`webui/events.rs` + `api/relay.rs`）
- `GET /v1/relay/events` 在 `api/relay.rs` 中提取宿主 `caller: Caller`：
  - 一方面宿主中间件 `access::require_permission` 会通过 `cut_off_when_revoked` 在会话失效/降权时截断流；
  - 另一方面，在 `biliup-relay/src/webui/events.rs` 提供接受外部终止 future（如 `sse_events_with_shutdown` 或 `SseAuth` 桥接）的入口，把 `caller.revoked()` 接入内部 SSE stream，确保 `--auth` 下用户改密/删号/降权后 SSE 流在 `RECHECK_INTERVAL` 内立刻终止、任务退出无泄漏。

### 3.4 8 个后台 Worker 随 `RelayService` 统一启停（离线安全、可重启）
- 将以下 8 个后台 worker 接入 `RelayService` 生命周期，并由 `RelayService` 内部统一持有其 guard/handle：
  1. `webui::api::status::start_status_refresh_worker`
  2. `webui::stream_list::start_stream_list_worker`
  3. `plugins::youtube_discovery::start_discovery_worker`
  4. `plugins::youtube_index::start_store_refresh_worker`
  5. `plugins::twitch_live::start_twitch_live_worker`
  6. `plugins::niconico_session::start_session_worker`
  7. `plugins::niconico_live::start_niconico_live_worker`
  8. `plugins::youtube_websub::start_websub_worker`
- **关键要求**：
  - 在 `RelayService::shutdown()` 中，必须**先**显式释放/终止全部 8 个 worker 句柄，**再**执行 `history::shutdown` 与 `storage::shutdown`，避免停机期间后台任务撞上已关闭存储；
  - 支持同进程 `start -> shutdown -> start` 可重启，无句柄泄漏、无残留任务；
  - 核查 8 个 worker 在空配置/离线环境下是否会主动发外网请求：确保不会污染离线单测（同时可在 `RelayInitConfig` 提供合理字段，例如 `start_background_workers: bool`（默认 `true`，生产 `biliup server` 启用），且专门写离线测试开启 8 个 worker 验证启停回收与零外网崩溃）；
  - 核查 `crates/biliup-relay/src/lib.rs` 与 `plugins/ffmpeg.rs` 中 3 处 `#[doc(hidden)]`（P2-G 临时出口）：确认它们是否仍为 `tests/phase1_lifecycle.rs` 唯一必需，清理任何多余临时出口并保留 `phase1_lifecycle` 全部 6 项测试全绿。

### 3.5 `P2-04` 尾项与 r2 审查遗留清理（一并闭合）
1. **补迁 `setup::check_login_status`**（3 行左右，对接既有 B 站凭据检查逻辑），挂 `GET /v1/relay/setup/login-status`（`RelayConfig`），并补 1 条离线单测；
2. **必修并发测试锁（P2-04 r2 #1）**：给 `crates/biliup-relay/src/plugins/danmaku.rs` 第 ~1922 行及所有读写 `DANMAKU_RUNNING`/`STOP_SIGNAL` 的单测补齐 `let _guard = crate::storage::lock_test_global();`；
3. **顺修 P2-04 r2 #2/#4/#5/#6**：
   - `compat/cluster.rs` 为 `apply_danmaku_command_runtime_state` 补一条离线“运行中 stand-in -> 禁用触发 `stop_danmaku`”单测 + `else if` 分支补与 `runtime.rs:1500` 对齐的 `tracing::info!` + 标注 Phase 3 前置条件注释；
   - `webui/api/config.rs:1240` `mutate_document` 把同步 `crate::storage::global()` 移入 `tokio::task::spawn_blocking`；
   - 拆除 `P2-04` 留下的已激活项级 `#[allow(dead_code)]`，确保 `biliup-relay` 单独编译 0 warning。

## 4. 必补测试与门槛（全离线、零 `#[ignore]`、零联网）
1. **`permissions.rs` 单测**：
   - `every_registered_route_is_classified` 纳入 `api/relay.rs` 并 100% 通过；
   - 覆盖所有新增 `/v1/relay/*` 路由（特别是 GET/POST 同路径不同权重的双方法路由）及 Admin/Operator/Viewer 三角色矩阵断言；
   - `use-me.ts` 契约测试保持全绿（未动 `Permission` 枚举名）。
2. **`crates/biliup-cli/tests/relay_foundation.rs` 端到端集成测试**（离线内存 SQLite + 本地测试服务，不联网、不污染真实密钥目录）：
   - **未登录 401**：`--auth` 开启时，无 Cookie 访问 `RelayView` / `RelayControl` / `RelayConfig` 代表路由均返回 `401`；
   - **三级角色矩阵 403/200**：
     - Viewer：访问 `RelayView` 路由（如 `GET /v1/relay/status`、`GET /v1/relay/config`、`GET /v1/relay/history/status`、`GET /v1/relay/manage/areas`、`GET /v1/relay/setup-status`）不返回 401/403；访问 `RelayControl`（如 `POST /v1/relay/stop`、`POST /v1/relay/history/clean`）和 `RelayConfig`（如 `POST /v1/relay/config`、`GET /v1/relay/storage`、`GET /v1/relay/setup/login-status`、`GET /v1/relay/setup/qrcode`）返回 `403`；
     - Operator：访问 `RelayView` 与 `RelayControl` 不返回 401/403；访问 `RelayConfig`（如 `POST /v1/relay/config`、`POST /v1/relay/storage/restore`、`POST /v1/relay/manage/areas`、`GET /v1/relay/setup/qrcode`、`POST /v1/relay/setup/save-config`）返回 `403`；
     - Admin：访问 `RelayView` / `RelayControl` / `RelayConfig` 全部放行（不返回 401/403），且对未注册的 `/v1/relay/cluster/v1/history`、`/v1/relay/update/check` 返回 `404`；
   - **48MiB 局部 body limit 验证**：
     - 向 `POST /v1/relay/storage/restore` 发送超过默认 2MiB（如 3MiB）的合法 JSON 请求体，不被 Axum 默认 2MiB 限制拒成 `413 Payload Too Large`（进入 handler 校验）；
     - 向另一个普通 POST 路由（如 `POST /v1/relay/config` 或 `POST /v1/relay/player-filter`）发送同样 >2MiB 请求体，仍返回 `413 Payload Too Large`，证明未全局放宽；
   - **SSE 撤销断流验证**：
     - `--auth` 开启下，Viewer/Admin 建立 `GET /v1/relay/events` SSE 连接并确认收到响应头 `text/event-stream`；随后改密或停用/降权该用户，在合理超时（如 2s，测试模式 `RECHECK_INTERVAL=100ms`）内确认 SSE 流干净结束（EOF）；
   - **WebSub 回调免登录但验签验证**：
     - `--auth` 开启下，无 Cookie 访问 `GET /v1/relay/websub/youtube` 与 `POST /v1/relay/websub/youtube` **不返回 401**（不被登录墙拦截），且伪造/缺失签名或无效 token 被 WebSub 自身校验拒绝；
   - **8 个后台 Worker 随 `RelayService` 启停验证**：
     - 在隔离临时 `data_dir` + `BILISTREAM_KEY_FILE` 下，启用 8 个后台 worker 执行 `RelayService::start -> shutdown -> start -> shutdown` 两次完整生命周期，确认成功启动、干净退出、无 panic、无残留任务。
3. **`biliup-relay` 测试门槛**：lib 测试数 `>= 744`（原 742 + `check_login_status` + `apply_danmaku_command_runtime_state` 运行中停机测试等），`phase1_lifecycle` 6/6 全绿，0 failed / 0 ignored。

## 5. 冻结验收命令与完工自测（严禁自判 PASS）
环境变量：`export PATH="$HOME/.cargo/bin:$PATH"`、`export CARGO_INCREMENTAL=0`、隔离密钥 `KEY_TMP=$(mktemp -d /tmp/p205-builder-keys-XXXXXX) && export BILISTREAM_KEY_FILE="$KEY_TMP/test.key"`（测完删除 `$KEY_TMP`）；若缺少 `out/` 或 `resources/editor/export-runtime.js`，先跑 `timeout 300 npm ci && timeout 300 npm run build`。
1. **原样执行冻结命令**（命令文本 437 字节无尾随换行，SHA256 == `662e3c8eca40c520597ed5226cc0c3898527fd8fcc60ab22cb290e93a23a9685`，外层 `timeout 600`）：
```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo test --locked -p biliup-cli --lib access && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```
2. **零警告检查**：`touch crates/biliup-relay/src/lib.rs && timeout 180 cargo check --locked -p biliup-relay --all-targets`（0 error / 0 warning，随后 `git checkout -- crates/biliup-relay/src/lib.rs`）；同时核对 `crates/biliup-cli` 本次改动文件无新增 warning。
3. **连续 5 次默认并发复测**：
   - `timeout 180 cargo test --locked -p biliup-relay`（5/5 全绿，未加 `--test-threads=1`）；
   - `timeout 180 cargo test --locked -p biliup-cli --test relay_foundation`（至少连续 3 次全绿）。
4. **卫生与锚点核查**：
   - `~/.config/bilistream/keys` 与 `/tmp/bilistream-*` delta == 0；无残留 `sleep`/僵尸/孤儿进程；
   - `git status --porcelain` 空；`git diff --check 3a8191c37e13a8b881b4e950eb9d7cafa2bf228f..HEAD` exit=0；
   - 推送 `timeout 90 git push origin HEAD:refs/heads/task/phase2/P2-05`（禁 `--force`，禁碰 `master`）；
   - `git ls-remote --heads origin feat/relay-integration task/phase2/P2-04 task/phase2/P2-05 master` 核对：`feat/relay-integration == 3a8191c37e13a8b881b4e950eb9d7cafa2bf228f`、`task/phase2/P2-04 == 3a8191c37e13a8b881b4e950eb9d7cafa2bf228f`、`task/phase2/P2-05 == HEAD`、`master == 98370ec7cdfbc12003f945f3d529b3e173b1f9e2` 未动。

## 6. 汇报要求
最终回复正文直接输出完整施工报告（编排者归档至 `docs/work/P2-05/report.md`），必含：
- `HEAD`、`HEAD^1`（与 `BASE=3a8191c37e13a8b881b4e950eb9d7cafa2bf228f` 链条）、`tree`、`git diff 3a8191c37e13a8b881b4e950eb9d7cafa2bf228f..HEAD | sha256sum` 全量指纹、改动文件清单与增删行数、白名单与零依赖变更核对、noreply 署名核对、`ls-remote` 四分支核对；
- 全量 `/v1/relay/*` 挂载路由总表（含从上游核实的两组精确路径原文、HTTP 方法、handler、权限级别、特殊中间件如 48MiB/SSE/WebSub）；
- 8 个后台 Worker 接入 `RelayService` 启停与 `P2-G` 收敛清单；
- `P2-04` r2 遗留清理清单；
- 全部实测命令、退出码、用时、测试计数、并发复测结果、卫生 delta 与未覆盖边界。
