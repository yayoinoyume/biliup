## 0. 取证前提

- 工作区：`/home/<user>/.lody/repos/github---yayoinoyume---biliup/worktrees/<SESSION_ID>`
- `git checkout --detach 574db234…` 已执行，`git rev-parse HEAD` = `574db234c41f341301f4297125ebe18394bcc3de`（exit=0）
- 未改任何文件、未写文件、未提交、未跑 cargo（会写 `target/`）
- 分支重命名**未执行**：调查员角色禁止改变仓库状态，且当前在 detached HEAD，`git branch -m` 对已切换走的分支不适用。

---

## 1. 结论

`/v1/*` 路由在 `router.rs` 单点装配、`ServiceRegister` 走 axum `State`/`FromRef` 注入、权限由 `permissions.rs:required_permission` 的「路由→权限点」表 + `access.rs:require_permission` 中间件（401 裸码 / 403 JSON）统一裁决；`RelayService` 已在 `biliup-cli` 完成构造、`start()`、`/v1/relay/health`、`cleanup()` 四点接线，但**只 start 了存储、从未 spawn 监控循环**，且 `RelayInitConfig.ffmpeg_path` 被赋值却无人读取；P1-05 r2 的 9 条 P2 全部在 574db234 现场可逐行定位。

---

## 2. 相关文件（按调查问题分组）

### 2.1 路由与 API 规范

| 位置 | 事实 |
|---|---|
| `crates/biliup-cli/src/server/router.rs:57` | `pub fn router(service_register: ServiceRegister) -> Router<()>`：全部路由在单个函数里 `.route("/v1/...")` 平铺 |
| `crates/biliup-cli/src/server/router.rs:371` | `/static/{path}` 独立路由（录像/日志文件） |
| `crates/biliup-cli/src/server/router.rs:372` | `/v1/relay/health`（唯一 relay 路由） |
| `crates/biliup-cli/src/server/router.rs:374-375` | `.merge(douyu_validation::router())` + `.with_state(service_register)` |
| `crates/biliup-cli/src/server/app.rs:81` | `server::router::router(service_register.clone()).route("/v1/ws/logs", get(ws_logs))` |
| `crates/biliup-cli/src/server/app.rs:82-85` | `fleet.router()` merge，然后 `fleet.guard(...)` 包一层 |
| `crates/biliup-cli/src/server/app.rs:86-91` | `with_optional_auth` → `Extension(fleet.capability())` → `auth_layer` → `development_cors()` → `fallback(static_handler)` |
| `crates/biliup-cli/src/server/infrastructure/service_register.rs:24` | `#[derive(FromRef, Clone)]`，所以 handler 可 `State(ServiceRegister)` 或 `State<Arc<DownloadManager>>` |
| `crates/biliup-cli/src/server/api/relay.rs:6` | `State(services): State<ServiceRegister>` → `Json(services.relay.health())` |
| `crates/biliup-cli/src/server/api/live_preview.rs:527` | `State(managers): State<Arc<DownloadManager>>`（子状态提取的真实范例） |
| `crates/biliup-cli/src/server/api/access.rs:141` | 中间件 `request.extensions_mut().insert(caller)`；handler 用 `Caller` 提取（`ws.rs:30`） |
| `Cargo.lock:450-453` | `axum 0.8.9` |
| `crates/biliup-cli/Cargo.toml:59-60` | `axum = { version = "0.8", features = ["macros","ws"] }`、`tower-http = { version = "0.6.2", features = ["fs","cors"] }` |

**SSE / 流式 / WS 现有范例**

| 位置 | 事实 |
|---|---|
| `crates/biliup-cli/src/server/api/live_preview.rs:636-651` | `danmaku_response` → `Sse::new(stream).keep_alive(KeepAlive::new().interval(15s))` |
| `crates/biliup-cli/src/server/api/live_preview.rs:586-613` | `danmaku_events`：`futures::stream::unfold` → `Event::default().event(kind).data(json)`；`Lagged` 跳过、`Closed` 结束 |
| `crates/biliup-cli/src/server/api/live_preview.rs:653-672` | `HoldPermit`：连接许可随流活（drop 即释放） |
| `crates/biliup-cli/src/server/api/live_preview.rs:918-933` | chunked 媒体流：`Body::from_stream(stream)` + 手写 `Content-Type` / `no-store` / `X-Accel-Buffering: no` |
| `crates/biliup-cli/src/server/api/ws.rs:28-48` | WS 范例：Origin 白名单（32-35）→ 信号量并发上限（36-41）→ `ws.on_upgrade` + `caller.revoked()` select（43-48） |
| `crates/biliup-cli/src/server/api/ws.rs:73-107` | `websocket_origin_allowed`：必须是同 Host 或 `localhost:3000` 等开发源 |
| `crates/biliup-cli/src/server/api/live_rates.rs:130` | 第二个 WS 端点 `ws_live_rates` |

**错误 / 响应格式 / 日志 / schema**

| 位置 | 事实 |
|---|---|
| `crates/biliup-cli/src/server/errors.rs:9-17` | `AppError { Unknown, Custom(String) }` |
| `crates/biliup-cli/src/server/errors.rs:28-39` | `report_to_response`：一律 500，`tracing::error!` 后返回 `Json(ApiError)` |
| `crates/biliup-cli/src/server/errors.rs:40-46` | `ApiError { errors: Vec<HashMap<String,String>>, message: String }`（唯一统一 JSON 错误体） |
| `crates/biliup-cli/src/server/api/access.rs:104-111` | 403 = `(403, Json({"message": "没有权限执行此操作"}))` |
| `crates/biliup-cli/src/server/api/access.rs:119` | 401 = 裸 `StatusCode::UNAUTHORIZED`，**无 body** |
| `crates/biliup-cli/src/server/router.rs:377-385` | `no_store` 中间件（configuration 路由禁止 HTTP 缓存） |
| 全仓 grep `utoipa|openapi` | **0 命中**：没有任何 API schema 注解 |
| `crates/biliup-cli/src/server/api/spa.rs:12-38` | `static_handler`：只试 `path` 与 `path + ".html"`，查不到直接 `404`，**没有 catch-all 回 index.html** |
| `crates/biliup-cli/src/server/app.rs:91` | SPA 只作为 `fallback`，`/v1/*` 全部先注册 → 结构上不会冲突 |

### 2.2 权限与 `--auth`

| 位置 | 事实 |
|---|---|
| `crates/biliup-cli/src/server/infrastructure/permissions.rs:16-24` | `enum Role { Admin, Operator, Viewer }` |
| `permissions.rs:31-56` | 角色→权限点矩阵（Operator 含 `RelayView`、`RelayControl`；Viewer 含 `RelayView`） |
| `permissions.rs:86-127` | `enum Permission`，含 `RelayView`(120)/`RelayControl`(122)/`RelayConfig`(124)/`RelayCluster`(126) |
| `permissions.rs:130-150` | `Permission::ALL`（19 个） |
| `permissions.rs:156-162` | `required_permission(method, route, raw_path)`；`"/v1/relay/health" if get => RelayView` |
| `permissions.rs` 末尾 `_ => return None` | 未登记路由返回 `None` → `RouteRequirement::AdminOnly`（`policy.rs:83-85`），默认拒绝 |
| `crates/biliup-cli/src/server/api/access.rs:113-144` | `require_permission`：`AuthSession` 无 user → 401；`MatchedPath` 取路由模板（123-125），回退 `uri.path()`；`RouteRequirement::of(method, route, raw_path)`（126）；不满足 → 403；插入 `Caller` |
| `access.rs:21-24` | `RECHECK_INTERVAL`：生产 30s，测试 100ms（长连接握手后复查） |
| `access.rs:155-166` | `cut_off_when_revoked`：只截断「成功 + 无 Content-Length + size_hint 非精确」的流 |
| `access.rs:147-150` | `--auth` 关闭：`unrestricted` 只塞 `Caller::unrestricted()` |
| `policy.rs:27-34` | `Subject::unrestricted()` = role Admin + `auth_enabled=false` |
| `policy.rs:36-42` | 零鉴权下 `UserManage` 仍为 false |
| `crates/biliup-cli/src/lib.rs:231-238` | 非回环 + 无 `--auth` → 直接拒绝启动 |
| `crates/biliup-cli/src/cli.rs:172-174` | clap：`--auth`（default false） |
| `crates/biliup-cli/src/entry.rs:215/225/316-321` | `auth` 透传到 `serve`/`bind`/`serve_on` |
| `app/lib/use-me.ts:26-29, 57-60` | 前端已声明 4 个 relay 权限点与中文标签 |

**测试写法与数量（实测）**

| 位置 | 事实 |
|---|---|
| `permissions.rs:472, 516, 558, 581, 594, 613, 694` | 7 个单测：`every_registered_route_is_classified`、`roles_follow_the_approved_matrix`、`validating_douyu...`、`static_route_distinguishes_logs...`、`static_route_classifies_the_decoded...`、`ha_pairing_...`、`names_match_the_frontend_contract` |
| `policy.rs:121, 137, 147, 169, 177` | 5 个单测（permissions + policy = **12**，与任务书「12 个」吻合的组合） |
| `access.rs:512, 552, 583, 600, 630, 675` | 6 个单测（另有 6 个，属独立分组） |
| `access.rs:203-283` | `ROUTES` 是**手写常量表**；其中 **0 处含 `relay`**（`grep -n relay access.rs` 无命中） |
| `permissions.rs:463-514` | `every_registered_route_is_classified` 只扫 6 个源文件：`router.rs`、`app.rs`、`api/web_users.rs`、`api/fleet.rs`、`api/fleet_ha.rs`、`api/douyu_validation.rs` |
| `crates/biliup-cli/tests/relay_foundation.rs:138-196` | 1 个测试：auth=false 时 `/v1/relay/health` → 200 + `state=ready` + `storage_ready=true`；断言 `data/relay/relay.db` 存在、目录内无 `*.key` |
| `relay_foundation.rs:168-171` | auth=true → **401** |
| `relay_foundation.rs:84-100, 24-40` | 停机断言：发 oneshot 后 20s 内结束且端口不可连；HTTP 用裸 `TcpStream` 手写请求 |
| `crates/biliup-cli/tests/serve_on_listener.rs:24-75` | 预绑定 listener + 宿主 shutdown：`GET /` 得 200、`data/data.sqlite3` 存在、停机后端口关闭 |

### 2.3 `RelayService` 在 `biliup-cli` 的接线

| 位置 | 事实 |
|---|---|
| `crates/biliup-cli/src/server/infrastructure/service_register.rs:55` | 字段 `pub relay: Arc<biliup_relay::RelayService>` |
| `service_register.rs:121` | `relay: Arc::new(biliup_relay::RelayService::new())`（`ServiceRegister::new`） |
| `crates/biliup-cli/src/server/services/streamers.rs:217` | 测试替身处再次 `RelayService::new()` |
| `crates/biliup-cli/src/lib.rs:192-210` | `relay.start(RelayInitConfig { data_dir: "data/relay", key_file: None, ffmpeg_path })` |
| `crates/biliup-cli/src/lib.rs:211-213` | 启动失败只 `tracing::warn!`，不阻断服务 |
| `crates/biliup-cli/src/server/api/relay.rs:6-8` | 健康端点 |
| `crates/biliup-cli/src/server/app.rs:101-107` | `axum::serve(...).with_graceful_shutdown(shutdown_signal(...))` |
| `crates/biliup-cli/src/server/app.rs:175-188` | `shutdown_signal`：宿主 shutdown 或 Ctrl+C/SIGTERM → abort deletion task → `fleet.shutdown()` → `service_register.cleanup()` |
| `service_register.rs:146-147` | `cleanup()` 第一件事就是 `self.relay.shutdown().await` |
| `crates/biliup-relay/src/lib.rs:48-55` | `RelayInitConfig::default()` = `data_dir: "data/relay"`, `key_file: None` |
| `crates/biliup-relay/src/storage/mod.rs:23` | `pub const DB_FILE: &str = "relay.db"` |
| `crates/biliup-relay/src/storage/mod.rs:668-701` | `init(data_dir, key_file)`：绝对化路径、校验密钥在 data 之外、登记 `REGISTERED`、打开 `Store` |
| `crates/biliup-relay/src/storage/paths.rs:8, 13-34` | 密钥解析：`BILISTREAM_KEY_FILE` 优先 → `XDG_CONFIG_HOME`/`HOME/.config` → `bilistream/keys/<sha256(data)>​.key`；Windows 用 `LOCALAPPDATA` |
| **宿主 0 命中** | `grep -rn spawn_monitor_loop crates/biliup-cli/`：**无任何调用**；监控循环只在 `biliup-relay` 内部与 `tests/phase1_lifecycle.rs` 被启动 |

### 2.4 `biliup-relay@574db234` 公开面与 P2 定位

**公开/内部接口行号**

| 位置 | 事实 |
|---|---|
| `lib.rs:33` | `pub const DB_FILE`（转引 `storage::DB_FILE`） |
| `lib.rs:42-55` | `RelayInitConfig`；`lib.rs:58-65` `RelayHealthSnapshot` |
| `lib.rs:136` | `RelayService::new()` |
| `lib.rs:140-153` | `start()`：`create_dir_all` + `storage::init`，**不使用 `cfg.ffmpeg_path`** |
| `lib.rs:155-166` | `health()` 只读内存快照 |
| `lib.rs:169` / `lib.rs:180` | `spawn_monitor_loop` / `spawn_monitor_loop_with`（后者 `#[doc(hidden)]`） |
| `lib.rs:230` | `stop_monitor_loop() -> bool` |
| `lib.rs:258-272` | `shutdown()`：停循环 → 兜底 `stop_danmaku()` + `graceful_shutdown()` → `storage::shutdown()` |
| `lib.rs:281-292` | `impl Drop for RelayService` |
| `lib.rs:302-307` | `local_publisher_running()`（`#[doc(hidden)]`） |
| `lib.rs:310` | `install_crypto_provider()` |
| `storage/mod.rs:56/65/185` | `Document` / `Store` / `Transaction` |
| `storage/mod.rs:626-631` | `GLOBAL`、`REGISTERED`、`INITIALIZING`、`TEST_STORE_LOCK`（`#[cfg(test)]`） |
| `storage/mod.rs:715` / `749` | `global()` / `shutdown()` |
| `storage/mod.rs:767/777/784/787/791` | `cache_file` / `read_document` / `read_text` / `contains` / `write_document` |
| `compat/webui.rs:29` | `current_network_status()` |
| `compat/webui.rs:106/132` | `StatusData` / `BiliStatus`（`room:134`、`ffmpeg_running:137`） |
| `compat/webui.rs:172/189` | `apply_live_status` / `apply_room_lock` |
| `compat/webui.rs:259` | `update_status_cache` |
| `compat/history.rs:344/350/360` | `SessionGuard` / `start` / `start_with_area` |
| `compat/history.rs:398` | `run_exited_with_diagnostic_at` |
| `compat/history.rs:382` | `live_key: None` |
| `plugins/ffmpeg.rs:905` / `915` | `is_ffmpeg_running` / `track_local_publisher_for_test` |
| `plugins/ffmpeg.rs:1242/1249/1264/1289` | `stop_ffmpeg` / `fence_ffmpeg` / `stop_ffmpeg_session_with` / `transition_ffmpeg_session` |
| `plugins/ffmpeg.rs:1008` | `get_ffmpeg_network_stats` |
| `plugins/danmaku.rs:1285` | `stop_danmaku()` |
| `runtime.rs:41` / `runtime.rs:2785` | `pub(crate) graceful_shutdown()` / `pub(crate) run_bilistream()`：宿主无法直接调用 |
| `plugins/youtube_websub.rs:34/420` | `CALLBACK_PATH = "/websub/youtube"` / `pub fn callback_router() -> Router`；宿主 `grep callback_router crates/biliup-cli/src` **0 命中**（未挂载） |

**9 条 P2 现场定位**

| P2 | 位置 | 证据 |
|---|---|---|
| P2-A Drop 永不释放全局存储 | `lib.rs:286-291` | `if inner.engine_owned { return; }` 早于 `if inner.storage.take().is_some() { storage::shutdown(); }` |
| P2-B 并发 spawn/stop 错误复位 `engine_owned` | `lib.rs:226` vs `lib.rs:247-249` | spawn 在锁内置 true；stop 在 `await`（`lib.rs:238`）**之后**才置 false → 期间新 spawn 置的 true 被覆盖 |
| P2-C 超时后旧线程杀新 ffmpeg | `lib.rs:238-245`（超时告警）→ `lib.rs:261-267`（兜底）→ `plugins/ffmpeg.rs:1242-1233` | `stop_ffmpeg()` → `stop_ffmpeg_internal` → `stop_ffmpeg_matching(None, …)`，`expected=None` 即停「当前任意」推流 |
| P2-D `bool` 无法区分「无循环/超时未清理」 | `lib.rs:230-235` | 无 monitor 时 `return false`；超时分支也会走到 `return false`（`lib.rs:246-249` 仅在 `cleaned` 为真时置 false 并 return true） |
| P2-E 测试与注入函数 Linux-only、无平台门 | `plugins/ffmpeg.rs:915-916`（`Command::new("sleep")`）、`tests/phase1_lifecycle.rs:9-12, 208/254/277` | 该文件 `grep cfg(unix)|cfg(target_os` **0 命中**；`sleep` 在 Windows 不存在 |
| P2-F 注入函数静默覆盖运行中的 supervisor | `plugins/ffmpeg.rs:926-943` | `*FFMPEG_SUPERVISOR.lock().await = Some(FfmpegProcess{…})` 直接替换，无「已存在」检查 |
| P2-G 测试放宽的公开面无编译期隔离 | `lib.rs:179-180`、`lib.rs:302`、`plugins/ffmpeg.rs:914-915` | 三处均为 `#[doc(hidden)] pub`，而非 `cfg(test)`/feature 门 |
| P2-3 `StatusData.bilibili.ffmpeg_running/room` 未被填充 | `compat/webui.rs:134/137` | 全仓 `grep apply_network` **0 命中**；只有 `apply_live_status`(172)、`apply_room_lock`(189)，都不写这两个字段 |
| P2-5 `SessionGuard` 无 live_key / run_exited_at | `compat/history.rs:344-347, 382` | 结构体只有 `seq, done`；`start_with_area` 硬编码 `live_key: None`；`run_exited_with_diagnostic_at`(398) 带 `at` 参数但不落存储 |

**依赖现状（哪些不用新增）**

| crate | 位置 | 结论 |
|---|---|---|
| `axum 0.8`（lock 0.8.9） | `biliup-cli/Cargo.toml:59`、`biliup-relay/Cargo.toml:10` | 两边都有；cli 带 `macros`+`ws`，relay 用默认特性 |
| `tower-http 0.6.2`（lock 0.6.11，`fs`+`cors`） | 仅 `biliup-cli/Cargo.toml:60` | relay 没有 tower-http |
| `tower 0.5.2` | `biliup-cli/Cargo.toml:80`、relay 仅 dev-dependencies | 已有 |
| `futures 0.3.31` / `futures-util 0.3` | 根 `Cargo.toml:26` / `biliup-relay/Cargo.toml:16` | 已有 |
| `rusqlite 0.32.1`（bundled） | 仅 `biliup-relay/Cargo.toml:29` | **cli 没有** |
| `serde` / `serde_json` | 根 `Cargo.toml:16-17`（workspace） | 两边都用 workspace |
| `tokio` | 根 `Cargo.toml:25`；cli `:38` 加 `io-std`；relay `:37` 加 `io-util/time/net/fs` | 已有 |
| `tokio-stream` | `Cargo.lock:6743-6745` v0.1.18 | **只在 lock 里（传递依赖）**，两个 crate 均未声明、源码 `grep tokio_stream` 0 命中 |
| `utoipa` / OpenAPI | 全仓 0 命中 | 不存在 |
| 其余 workspace 级 | 根 `Cargo.toml:33-34, 41`：`thiserror 2`、`error-stack 0.6.0`、`reqwest 0.13.4`；`:29` `tracing`；`:20` `bytes` | 已有 |

---

## 3. 复现步骤（可照着做，只读）

```bash
cd /home/<user>/.lody/repos/github---yayoinoyume---biliup/worktrees/<SESSION_ID>
git rev-parse HEAD                      # 574db234c41f341301f4297125ebe18394bcc3de
git status --porcelain                  # 空
grep -n "relay/health" crates/biliup-cli/src/server/router.rs
grep -rn "spawn_monitor_loop" crates/biliup-cli/          # 0 命中
grep -rn "apply_network" crates/                           # 0 命中
grep -rn "callback_router" crates/biliup-cli/src           # 0 命中
grep -n "fn " crates/biliup-cli/src/server/infrastructure/permissions.rs   # 7 个 #[test]
```

既有测试的原始报错/断言原文（供对齐格式）：

```
crates/biliup-cli/tests/relay_foundation.rs:155
    open_dir.path().join("data/relay/relay.db").exists(),
    "data/relay 下应生成加密库文件"

crates/biliup-cli/tests/relay_foundation.rs:170
    assert_eq!(status, 401, "开启 --auth 后未登录应被拦截：{body}");

crates/biliup-cli/src/server/infrastructure/permissions.rs:509
    "路由 {route} 没有登记权限点，非超管会被一律拒绝；请在 required_permission 里登记"
```

---

## 4. 数据流 / 调用链

**请求 → 授权 → 业务（实测链路）**

```
entry::serve (entry.rs:283) → bind/serve_on (entry.rs:316-321)
  → serve_on (lib.rs:98)            // install_crypto_provider、validate_server_exposure、迁移、ServiceRegister::new
    → relay.start(RelayInitConfig)   // lib.rs:199-210  只建目录 + 打开加密库
    → fleet::start                   // 生成 FleetOptions 角色
    → ApplicationController::serve   // app.rs:29
      → router(service_register.clone())        // router.rs:57  全部 /v1/*
        .route("/v1/ws/logs")                   // app.rs:81
        merge fleet.router()                    // app.rs:82-84
        fleet.guard(...)                        // app.rs:85
        with_optional_auth(...)                 // app.rs:162
          auth=false → route_layer(access::unrestricted)      // app.rs:169
          auth=true  → route_layer(access::require_permission) // app.rs:165
        .layer(Extension(FleetCapability))      // app.rs:88
        .layer(auth_layer)                      // app.rs:89
        .fallback(static_handler)               // app.rs:91
      → axum::serve(...).with_graceful_shutdown(shutdown_signal)  // app.rs:96-107
```

**单请求授权链（auth=true）**

```
require_permission (access.rs:113)
  AuthSession.user 为空 → 401 裸码 (access.rs:119)
  MatchedPath → route 模板，否则 uri.path() (access.rs:122-125)
  RouteRequirement::of(method, route, raw_path) (policy.rs:81-86)
    → required_permission (permissions.rs:156)
    → None 则 AdminOnly（默认拒绝）
  Subject::user(id, role).satisfies(requirement) (policy.rs:56-61)
    不满足 → forbidden() 403 JSON (access.rs:104-111)
  extensions.insert(Caller{subject, watch}) (access.rs:141)
  响应后 cut_off_when_revoked (access.rs:155)  // 仅无 Content-Length 的流
  长连接每 RECHECK_INTERVAL=30s 复查 session/role (access.rs:84-101)
```

**relay 健康端点链**

```
GET /v1/relay/health
  → router.rs:372 → api/relay.rs:6
  → ServiceRegister.relay.health() (service_register.rs:55)
  → RelayService::health (biliup-relay/src/lib.rs:155)
  → Inner{state, data_dir, ready, storage} 读锁快照 → Json<RelayHealthSnapshot>
```

**relay 停机链**

```
宿主 shutdown future / SIGTERM (app.rs:175-195)
  → deletion_task.abort() → fleet.shutdown() → service_register.cleanup() (app.rs:186-188)
  → cleanup (service_register.rs:146) → relay.shutdown() (147)
  → stop_monitor_loop (lib.rs:230)  // 当前必然 false：宿主从未 spawn
  → engine_owned 分支兜底 stop_danmaku + runtime::graceful_shutdown (lib.rs:261-267)
  → storage::shutdown() (lib.rs:270) → GLOBAL.take() + REGISTERED=None (storage/mod.rs:749-755)
```

**relay 存储初始化链**

```
RelayService::start (lib.rs:140)
  → create_dir_all(data_dir)
  → storage::init(data_dir, key_file) (storage/mod.rs:668)
    → paths::default_key_file: BILISTREAM_KEY_FILE | XDG/HOME/.config/bilistream/keys/<sha256>.key (paths.rs:13-34)
    → validate_key_location: 密钥必须在 data 之外 (storage/mod.rs:658-663)
    → Store::open → GLOBAL 登记 (storage/mod.rs:696-701)
```

---

## 5. 风险点（改动会影响哪里，只列事实性影响面）

1. **同名不同物**：`crates/biliup-cli/src/server/fleet/relay.rs:1-8` 是 iroh relay（Fleet 控制面），与 `biliup_relay` 无关；Fleet 路由经 `fleet.router()` merge 并包 `fleet.guard`（`app.rs:82-85`）。两者共用 `/v1/node*`、`/v1/fleet*` 前缀语义，容易误判。
2. **新增 relay 路由的默认结局是「只有超管」**：`required_permission` 未登记 → `AdminOnly`（`policy.rs:83-85`）。且扫描测试只含 6 个源文件（`permissions.rs:463-470`），**`api/relay.rs` 不在其中** —— 若把新路由写成 `api/relay.rs` 里的子 router 再 merge，`every_registered_route_is_classified` 抓不到。
3. **角色矩阵测试不覆盖 relay**：`access.rs:203-283` 的 `ROUTES` 无任何 relay 路径，`/v1/relay/health` 的 401/403 只在 `tests/relay_foundation.rs:168-171`（仅验 401）覆盖。
4. **长连接第二次校验只在中间件层**：SSE/WS 握手后不再过中间件，靠 `Caller::revoked()` + 30s 复查（`access.rs:21, 84-101`）；凡返回带 `Content-Length`/精确 `size_hint` 的响应，`cut_off_when_revoked` 直接跳过（`access.rs:155-158`）。
5. **storage 是进程级单例**：`GLOBAL`/`REGISTERED`（`storage/mod.rs:626-627`）、`storage::shutdown()`（749）影响同进程所有 relay 使用者；`Drop for RelayService`（`lib.rs:286-291`）在 `engine_owned` 时直接 return，不释放句柄。
6. **`RelayInitConfig.ffmpeg_path` 是死配置**：宿主赋值（`lib.rs:203`），`start()` 不读（`lib.rs:140-153`），全 crate 仅出现在结构体/默认值/测试。
7. **测试与宿主 cwd 耦合**：`data/relay`、`data/data.sqlite3` 都是相对 cwd（`lib.rs:201`、`lib.rs:120` 附近 `ConnectionManager::new_pool("data/data.sqlite3")`）；`relay_foundation.rs:155` 硬编码 `relay.db` 与 `storage/mod.rs:23` 常量绑定。
8. **密钥路径依赖运行环境**：无 `key_file` 时读 `BILISTREAM_KEY_FILE`/`XDG_CONFIG_HOME`/`HOME`（`paths.rs:13-34`），全都没有则 `io::Error`；Unix 下还强制 600 + uid 校验（`paths.rs:117-127`）。
9. **relay 内部已有未挂载的 axum router**：`plugins/youtube_websub.rs:420 callback_router()`（路径 `/websub/youtube`）在宿主 0 引用。
10. **`runtime.rs` 全部 `pub(crate)`**（`runtime.rs:41, 2785`），宿主无法直接调用 `run_bilistream`/`graceful_shutdown`。

---

## 6. 没查到 / UNKNOWN

- `UNKNOWN` **574db234 是否 `cargo check`/`cargo test` 全绿**：本次未运行任何构建或测试（会写 `target/`，属状态改变）。
- `UNKNOWN` 任务书「现有 12 个 `permissions` 单测」的准确分组：实测 `permissions.rs` 7 + `policy.rs` 5 = 12、`access.rs` 另有 6；无法确认审查所指的是哪 12 个。
- `UNKNOWN` Phase 2 计划中的 `/v1/relay/*` 路由全集：当前代码只存在 `/v1/relay/health` 一条（`grep -rn '"/v1/relay' crates/biliup-cli/src` 仅 2 处命中：注册 + 权限）。
- `UNKNOWN` 前端是否已有消费 `/v1/relay/health` 的页面：`app/` 内 `relay` 命中项（`use-me.ts`、`use-fleet.ts`、`nodes/*`）从命名看指向 Fleet iroh relay，未逐文件确认。
- `UNKNOWN` 9 条 P2 的原始审查文本：本次通过 Nowledge Mem 记忆 `<SESSION_ID>` 取得摘要口径，`docs/work/P1-05` 原始报告不在本仓库内（`docs/` 是站点目录，`grep P1-05` 0 命中）。
- 未查看：`app/**` 具体页面实现、`tauri-app/**`、`schemas/**`。

---

**跳过/风险**：未跑任何 cargo 构建与测试，编译与测试结论全部标为 UNKNOWN；未做分支重命名（只读角色 + detached HEAD），已在开头说明。
