# INV-P2-0304 证据包：Phase 2 剩余三卡（P2-03 / P2-04 / P2-05）施工蓝图精查

## 0. 取证前置（做什么、看的是哪个版本、哪些没看到）

| 项 | 事实 |
|---|---|
| 取证方式 | 全程只读：read / grep / find / git（status、log、rev-parse、ls-tree、cat-file）、`timeout` 包住每条命令 |
| 未做 | 未跑 cargo / npm / 任何构建（不产 `target/`）、未改任何仓库文件、未提交、未 push、未切 checkout |
| 自己动过的唯一仓库状态 | 按系统指令把当前工作区分支 `session/7e036387` 改名为 `inv-p2-0304-blueprint-audit`（`git branch -m`，无 commit、无 push、HEAD 未变） |
| 本报告写在哪 | 只新建本文件，未改其他任何文件 |

### 0.1 两个代码库的现场身份（实测）

| 代号 | 绝对路径 | 分支 / HEAD | 与任务书的关系 |
|---|---|---|---|
| **BS** | `/home/<user>/.lody/repos/github---yayoinoyume---bilistream/worktrees/<SESSION_ID>` | `inv-p2-0304-blueprint-audit` / `9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287` | 任务书要求核验的目标：**一致**（`git rev-parse HEAD` 逐字符相同，`git status --porcelain` 为空） |
| **BU** | `/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/biliup` | `session/da969131` / `98370ec7cdfbc12003f945f3d529b3e173b1f9e2` | 任务书给的宿主侧参照物：**能读，但它不是 Phase 1/2 的工作分支** |
| **DOC** | `/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work` | — | P2-01 / P2-02 / INV-P2-A / INV-P2-B / PHASE2-PLAN 原文 |

### 0.2 必须先讲的最大取证缺口（影响第 3、4、5 维度）

**BU 里没有 `crates/biliup-relay`，也没有任何 `/v1/relay/*` 路由。**实测：

```
$ cd BU && git rev-parse HEAD
98370ec7cdfbc12003f945f3d529b3e173b1f9e2
$ git ls-tree -r --name-only master | grep -c 'crates/biliup-relay/'      -> 0
$ git ls-tree -r --name-only session/983345e3 | grep -c 'crates/biliup-relay/' -> 0
$ git ls-tree -r --name-only session/cde80651 | grep -c 'crates/biliup-relay/' -> 0
$ grep -rn '"\/v1\/relay' crates/biliup-cli/src | wc -l                  -> 0
$ grep -rn 'biliup_relay' crates/biliup-cli/src | wc -l                    -> 0
$ git cat-file -t 574db234c41f341301f4297125ebe18394bcc3de                  -> fatal: could not get object info
$ git cat-file -t d281319de5ac010b6586d3fa18a660d642f3e1ab                  -> fatal: could not get object info
$ git cat-file -t bb0be5696cd9bb6de6d8462ffca255b4c639d705                  -> fatal: could not get object info
```

结论：P2-01（`bb0be56`）/ P2-02（`90ac4b6`）的代码在**另一个克隆**（INV-P2-B 记的是 `github---yayoinoyume---biliup`），本任务书授权的两个路径都拿不到它们的源码。因此：

- `crates/biliup-relay/src/api/**`、`compat/webui.rs`、`ui_events.rs` 的**源码级**逐行事实：`UNKNOWN`（只有报告里的行号，见 §2.9）。
- `permissions.rs` 里的 `relay.*` 权限点在**本 checkout 一个都没有**（`Permission` 只有 15 个，见 `BU/crates/biliup-cli/src/server/infrastructure/permissions.rs:84-127`）；INV-P2-B 说 Phase 1 分支已有 4 个（`RelayView`/`RelayControl`/`RelayConfig`/`RelayCluster`），**那部分只能引用报告，不能引用源码**。
- 下文凡"报告口径"一律标注 **〔报告〕**，凡我亲眼看到的标 **〔实测〕**。

---

## 1. 结论

**一句话**：P2-03 / P2-04 要迁的 24 个文件、90 个非 ignore 测试、119 条 `/api/*` 路由已经逐文件点清且无遗漏；真正的硬约束不在业务代码，而在三处结构性事实——`use super::*;` 把 `crate::cluster::*` / `crate::plugins::*` / `crate::updater` 绑进了 23 个文件的命名空间；`libsqlite3-sys` 两边版本不同（`0.38.2` vs `0.30.1`），rusqlite 必须回钉；宿主 `biliup-cli` 现有的 `/v1/configuration` 是**整份覆盖、没有 If-Match/版本号**，bilistream 的 `secret_revision` CAS 不能"复用"，只能新写。

补充三条事实性判断（不构成方案）：

1. **依赖侧没有阻塞项，但有 4 处必须动 `Cargo.toml`**：`tower-http` 特性（`BU` 只开 `fs`+`cors`，BS 的 `CompressionLayer`/`SetResponseHeaderLayer` 用不了）、`base64` 主版本（`0.22` vs `0.23`）、`rusqlite`（BS `0.40.1` 必须降到与 sqlx 0.8.6 同一条 `libsqlite3-sys` 线）、`percent-encoding`（BS 有，BU 只有 `urlencoding`）。`axum` 两边都是 0.8.9，路由语法两边**都已经**是 `{param}`，无 `:param` 残留（`grep` 命中 0）。
2. **SSE 撤销断流不需要新机制**：`biliup-cli` 已有的 `Caller::revoked()` + `cut_off_when_revoked` 正好覆盖 bilistream `events.rs` 手写的"每次唤醒复查 revision"语义，但两者的**判定粒度不同**（bilistream 认 `password revision`，biliup-cli 认 `user.role + session_auth_hash`），迁移时必须显式选定一个，否则 `events.rs:37-85` 的 `AuthGeneration` 逻辑无处落脚。
3. **P2-05 的权限表能整表落在 4 个已登记的 relay 点上**（view / control / config / cluster），不需要发明第 5 个点；但 `/api/logs`、`/api/storage/*`、`/api/setup/login` 这些"既有 relay 语义又有现成横切资源"的路由需要明确选一个，本报告给了逐条建议并标注"现有 / 新增"。

---

## 2. 相关文件（path:line，全部实读）

### 2.1 P2-03 逐文件底座（BS）

| 文件 | 行数 | 非 ignore 测试 | 关键位置 |
|---|---|---|---|
| `BS/src/app_state.rs` | 240 | 3 | `AppState` 单例 `:21-27`；日志环 `LOG_CAPACITY=500` `:11`；事件总线 `EVENT_BUS_CAPACITY=64` `:12`；`publish` `:201`；`subscribe_events` `:205`；`update_status_cache_with` `:160`；`request_status_refresh` `:193` |
| `BS/src/webui/mod.rs` | 14 | 0 | 模块出口 `:1-14`（`pub mod api/listen/public/state/server`，`pub(crate) mod assets/sessions/static_assets/stream_list`） |
| `BS/src/webui/server.rs` | 352 | 0 | `serve_prepared` `:41-79`（启动 11 个后台 worker）；`build_app` `:82`；**119 条 `.route(`**；`require_webui_auth` 包整层 `:306`；`Extension(auth)` `:307`；响应头 5 层 `:309-332`；`.nest("/api", api_router)` `:334`；`fallback_service(static_assets)` `:335` |
| `BS/src/webui/events.rs` | 143 | 1 | 5 个事件常量 `:14-24`；`publish` `:28`；`sse_events` `:37-88`（先订阅再判权 `:43-45`，每次唤醒复查 `AuthGeneration` `:51-56`、`:66-71`）；`Lagged`→`refresh/all` `:78-80` |
| `BS/src/webui/api/mod.rs` | 744 | 22 | `ApiResponse{success,data,message}` `:83-102`；`config_save_status`（`WouldBlock`→409）`:49-62`；**mega-prelude `use crate::cluster::*` `:19-28` / `use crate::plugins::*` `:29-34` / `use crate::updater` `:35`**；22 个测试覆盖 `validate_websub`/`validate_edit_preconditions`/`crop_config_from_update` 等别的文件的辅助函数 `:104-744` |
| `BS/src/webui/api/status.rs` | 617 | 0 | `start_status_refresh_worker` `:37-60`；`StatusRefreshWorker` `Drop` 复位 `:28-35`；`refresh_status_snapshot` `:62`；5 个 `refresh_*_status_cache_with_config` `:122/155/190/223/262`；`apply_realtime_stream_metrics` `:341`；`get_status` `:359`；`apply_effective_local_monitor_state` `:417`；`get_network_status` `:441`；4 个 `refresh_*` 端点 `:450/485/519/554`；`niconico_session_status` `:596`；`check_niconico_session` `:607` |
| `BS/src/webui/api/stream_control.rs` | 1476 | 11 | `start_stream` `:19`；`stop_stream` `:65`；`restart_stream` `:85`；`release_priority_warning` `:111`；`restart_server_process` `:245`（screen 自重启，淘汰候选）；`send_danmaku` `:369`；`update_cover` `:433`（只认 `cover.jpg`/`pic_for_crop.jpg` `:437-442`）；`update_area` `:472`；`update_title` `:495`；`update_channel` `:526`；`get_channels` `:665`；`get_areas` `:671`；`get_banned_keywords` `:683`；`update_banned_keywords` `:719`；`toggle_*_monitor` `:773/819/869` |
| `BS/src/webui/api/stream_switch.rs` | 555 | 2 | `SwitchStreamRequest` `:20-31`；`save_stream_switch_config` `:116`；`switch_stream` `:133` |
| `BS/src/webui/stream_list/mod.rs` | 544 | 6 | `start_stream_list_worker` `:435`；`current` `:353`；`wake` `:372`；`build` `:316`；Holodex 节流 `:137-205` |
| `BS/src/webui/stream_list/facts.rs` | 125 | 2 | `resolve_stream_facts` `:28`；`list_content` `:59` |
| `BS/src/webui/stream_list/filters.rs` | 318 | 13 | `filter_streams` `:34`；`filter_streams_at` `:60`（2 小时宽限等） |
| `BS/src/webui/api/admin_stream_list.rs` | 202 | 1 | `AdminStreamListItem` 17 字段 `:15-34`；`StreamListQuery` `:66`；`get_stream_list` `:75` |
| `BS/src/webui/api/history.rs` | 1412 | 9 | `PEER_TIMEOUT=3s`/`QUERY_TIMEOUT=2s`/`QUERY_ADMISSION_TIMEOUT=750ms` `:24-26`；**`MAX_RESPONSE_BYTES = 1024*1024` `:27`**；`COORDINATORS=2`/`QUERIES=2` 信号量 `:31-33`；`install_query_deadline`（rusqlite `progress_handler`）`:35-42`；`conditional_ok`（ETag/304）`:71-123`；`handle` `:748`；5 个读端点 `:780/787/794/801/1001`；`clean` `:829`；`peer_history` `:1024`；`CLEAN_TIMEOUT=30s`/`CLEAN_PEER_TIMEOUT=35s` `:810/814` |
| `BS/src/webui/api/setup.rs` | 981 | 6 | `check_setup` `:21`；`get_logs_endpoint` `:74`；`save_setup_config` `:280`（`:488` 写入 session cookie）；`get_version` `:795`；`get_deps_status` `:807`；**updater 区 `:637-780`（`check_updates`/`download_update`/`update_status`/`schedule_update_restart`）** |
| `BS/src/webui/state.rs` | 592 | 3 | `StatusData` `:6-12`；`BiliStatus` 26 字段 `:47-93`；`NetworkStatus`；`apply_status_cache_config` |

### 2.2 P2-04 逐文件（BS）

| 文件 | 行数 | 非 ignore 测试 | 关键位置 |
|---|---|---|---|
| `BS/src/webui/api/config.rs` | 1493 | 11 | `credential_mask` `:10`；`proxy_display` `:25`；`config_response` `:100`（`secret_revision` 写入 `:206`）；`UpdateConfigRequest` 46 字段 `:211-282`；`validate_edit_preconditions` `:353`；`validate_websub` `:421`；**CAS 判定 `:680-683`**；`schedule_settings_sync` `:618`；`update_config` `:643`；`update_priority_channel` `:1094` |
| `BS/src/webui/api/manage.rs` | 354 | 1 | `Area`/`AreasData`/`Channel`/`ChannelsData` `:5-44`；`read_managed_document` `:63`；`mutate_managed_document` `:67`（`areas.json` `:73`）；`schedule_managed_document_sync_after_change` `:87`；8 个 CRUD `:148-333` |
| `BS/src/webui/api/setup.rs` | 981 | 6 | 同 §2.1；`SetupConfigRequest` 30 字段 `:85-119`；`setup_targets` `:120`；`setup_roster` `:175`；`qr_code_data_url` `:534`；`poll_login` `:577`；`resolve_bili_room` `:610` |
| `BS/src/webui/api/setup_data.rs` | 499 | 5 | `preview_setup_favorites` `:13`；`parse_area_catalog` `:59`；`get_area_catalog` `:107`；`merge_channels`/`merge_areas` `:198/239`；`apply_setup_documents` `:278`（事务 + 回滚，测试 `:321`）；`resolve_youtube_channel` `:481` |
| `BS/src/webui/api/crop.rs` | 491 | 0 | `CaptureFrameRequest` `:5`；`capture_frame` `:9`（**裸 `std::process::Command` 起 yt-dlp `:59`、`tokio::process` 起 streamlink `:156`、ffmpeg 抓帧 `:214-232`**）；`update_crop` `:317`；`crop_config_from_update` `:367`；`get_crop` `:393`；`update_ffmpeg_cache` `:427`（`clamp(1,60)`）；`get_ffmpeg_cache` `:466` |
| `BS/src/webui/api/storage.rs` | 189 | 0 | `storage_status` `:38`；`youtube_cookie_status` `:49`；`import_youtube_cookies` `:63`；`clear_youtube_cookies` `:70`；`get_player_filter` `:77`/`save_player_filter` `:87`（1 MiB + `\0` 拒绝）；`export_storage_backup` `:115`（**body 带 `password`**）；`restore_storage_backup` `:145`（**48 MiB 先查长度 `:149`，再 base64 解码**）；`storage_sync_capabilities` `:167` |
| `BS/src/webui/api/holodex_auth.rs` | 94 | 0 | `auth_status` `:7`（读 `holodex_api_key`/`holodex_jwt`，不写） |
| `BS/src/webui/api/youtube_api_status.rs` | 27 | 0 | `get_status` `:8`（key 只回指纹；拼 `youtube_data::key_pool_status`/`playlist_status`/`websub::status`） |

### 2.3 `src/webui/api/` 内**不属** P2-03 / P2-04 的剩余文件（零遗漏点清单）

| 文件 | 行数 | 测试 | 归属（依 PHASE2-PLAN / INTEGRATION-PLAN 原文） |
|---|---|---|---|
| `BS/src/webui/api/cluster.rs` | 913 | 3 | 不在 P2-03/04 列表内；INTEGRATION-PLAN:90 说集群"独立保留为可选高级模块（后期再评估）"→ 本报告不给工期，只标"未纳入" |
| `BS/src/webui/api/cluster_membership.rs` | 910 | 0 | 同上 |
| `BS/src/webui/api/cluster_membership_tests.rs` | 1973 | 16 | 同上（纯测试文件） |
| `BS/src/webui/api/notify.rs` | 2116 | 12 | INTEGRATION-PLAN:88（QQ C2C 通知）；PHASE2-PLAN 的 P2-03/04 条目**未列**→ 未纳入 |
| `BS/src/webui/api/notify_forward.rs` | 204 | 0 | 同上（peer 凭据转发的落地端） |

> 这 5 个文件合计 6116 行 / 31 测试，是"零遗漏"审计里唯一没被 P2-03/04 覆盖的 `api/` 表面积；P2-05 挂载路由时它们没有目标路径，必须显式决定"不挂"。

### 2.4 宿主侧挂载与鉴权（BU，本 checkout 实测）

| 位置 | 事实 |
|---|---|
| `BU/crates/biliup-cli/src/server/router.rs:57` | `pub fn router(service_register: ServiceRegister) -> Router<()>`：151 次 `.route(` 平铺注册，末尾 `.merge(douyu_validation::router())`、`.with_state(service_register)` `:374-375` |
| `BU/crates/biliup-cli/src/server/router.rs:54` | `pub(crate) const ALLOWED_LOG_FILES = ["ds_update.log","download.log","upload.log"]`（`/static/{path}` 的日志白名单） |
| `BU/crates/biliup-cli/src/server/router.rs:377-385` | `no_store` 中间件只贴在 `/v1/configuration` |
| `BU/crates/biliup-cli/src/server/app.rs:81-91` | `router(...)` → `.route("/v1/ws/logs")` → `merge(fleet.router())` → `fleet.guard(...)` → `with_optional_auth(...)` → `Extension(fleet.capability())` → `auth_layer` → `development_cors()` → `fallback(static_handler)` |
| `BU/crates/biliup-cli/src/server/app.rs:162-174` | `with_optional_auth`：`--auth` 开 → `merge(web_users::admin_router()).route_layer(require_permission).merge(me_router()).merge(auth::router())`；关 → `route_layer(access::unrestricted)` |
| `BU/crates/biliup-cli/src/server/app.rs:196-205` | `shutdown_signal`：abort 会话清理 → `fleet.shutdown()` → `service_register.cleanup()` |
| `BU/crates/biliup-cli/src/server/api/access.rs:113-144` | `require_permission`：无 user→401（无 body）`119`；`MatchedPath`→模板 `122-125`；`RouteRequirement::of` `126`；不满足→403 JSON `104-111`；塞 `Caller` `141`；响应后 `cut_off_when_revoked` `142` |
| `BU/crates/biliup-cli/src/server/api/access.rs:21-27` | `RECHECK_INTERVAL`：生产 30s / 测试 100ms |
| `BU/crates/biliup-cli/src/server/api/access.rs:84-101` | `SessionWatch::revoked`：轮询 `get_user` + `session_auth_hash` + `satisfies(requirement)` |
| `BU/crates/biliup-cli/src/server/api/access.rs:153-166` | `cut_off_when_revoked`：只截"成功 + 无 Content-Length + size_hint 非精确"的响应 |
| `BU/crates/biliup-cli/src/server/infrastructure/policy.rs:81-86` | `RouteRequirement::of`：`None` → `AdminOnly`（默认拒绝） |
| `BU/crates/biliup-cli/src/server/infrastructure/permissions.rs:156` | `required_permission(method, route, raw_path)`，末尾 `_ => return None` |
| `BU/crates/biliup-cli/src/server/infrastructure/permissions.rs:449-457` | 路由扫描测试只 `include_str!` 6 个文件：`router.rs`、`app.rs`、`api/web_users.rs`、`api/fleet.rs`、`api/fleet_ha.rs`、`api/douyu_validation.rs` |
| `BU/crates/biliup-cli/src/server/infrastructure/permissions.rs:461-468` | 免鉴权白名单：`/v1/users/login`、`/v1/users/register`、`/v1/users/biliup`、`/v1/logout`、`/v1/me`、`/v1/me/password` |
| `BU/crates/biliup-cli/src/server/infrastructure/permissions.rs:662-676` | `names_match_the_frontend_contract`：`include_str!("../../../../../app/lib/use-me.ts")` 与后端起名必须一一对应 |
| `BU/crates/biliup-cli/src/server/api/access.rs:183-259` | 角色矩阵手写常量 `ROUTES`（**0 条 relay 路径**） |
| `BU/crates/biliup-cli/src/server/api/endpoints.rs:287-315` | `get_configuration` 脱敏（`redact::mask_api_keys` `292`、`caller.can_access(Field::ConfigSecrets)` `293`）；`put_configuration` 收 `Json<Config>` 整份覆盖 `:303-315`（**无 If-Match / 无 revision / 无 CAS**） |
| `BU/crates/biliup-cli/src/lib.rs:213-220` | `validate_server_exposure`：非回环 + `--auth` 关 → 拒绝启动 |
| `BU/crates/biliup-cli/src/server/api/live_preview.rs:613-672` | 现有 SSE 范例：`stream::unfold` `:613`、`HoldPermit` `:645/655-672`、`Sse::new().keep_alive(15s)` `:649-651` |
| `BU/crates/biliup-cli/src/server/api/ws.rs:28-48` | 长连接撤销范例：Origin 校验 `32-35` → 并发上限 `36-41` → `tokio::select!{ ws… , caller.revoked() }` `43-48` |
| `BU/crates/biliup-cli/src/server/api/auth.rs:9-16` | 公开路由：`/v1/users/login`、`/v1/users/register`、`/v1/users/biliup`、`/v1/logout` |

### 2.5 bilistream 侧鉴权与"要淘汰"的入口（BS）

| 位置 | 事实 |
|---|---|
| `BS/src/webui/listen.rs:19` | `PasswordBootstrap`；`:53` `install_bootstrap`；`:85` `install_listen` |
| `BS/src/webui/listen.rs:143-200` | `AuthState`（`sessions` + `changed` 广播 + `notify_changed`） |
| `BS/src/webui/listen.rs:272-282` | `browser_mutation_allowed`：**same-origin + revision 一致**（写操作的 CSRF 面） |
| `BS/src/webui/listen.rs:703` | `AuthGeneration(pub Option<u64>)`：SSE/写路由共享的"凭据代次" |
| `BS/src/webui/listen.rs:918-930` | `is_public_api_path`：只有 `/health`、`/auth`、`/login`、`/logout`（含 `/api` 前缀版本）免鉴权 |
| `BS/src/webui/listen.rs:932` | `session_set_cookie_header`：`bilistream_session`、HttpOnly、SameSite=Lax |
| `BS/src/webui/sessions.rs:113-155` | `PasswordMutation`（改 password + 失效旧 token） |
| `BS/src/webui/api/stream_control.rs:1105` | 测试 `priority_release_route_requires_browser_auth_and_same_origin` —— 迁移到无 same-origin 的宿主时这条测试会红 |

### 2.6 后台 worker 的启动点（P2-03 必须一起搬，否则状态永远不刷新）

`BS/src/webui/server.rs:41-79` 一个函数里起了 11 个：`init_log_buffer` `:51`、`start_status_refresh_worker` `:52`、youtube discovery `:53`、youtube index store `:54`、stream_list `:55`、twitch_live `:56`、niconico_session `:57`、niconico_live `:58`、websub（`set_webui_port` `:59`）`:60`、cluster `:61`、membership recovery `:62`、public status supervisor `:63`。

### 2.7 路由表原始提取（BS 119 条，`server.rs` 行号）

见 §5.1 全表；提取方式：按 `.route(` 做括号配平，逐条展开（命令见 §3）。

### 2.8 公开 5 路由 + WebSub（BS）

| 位置 | 事实 |
|---|---|
| `BS/src/webui/public/server.rs:166-197` | `public_router()`：`/status` `:168`、`/streams` `:169`、`/areas` `:170` 嵌在 `/api/public` `:196`；`/health` `:194`、`/t/{key}` `:195`；`RequestBodyLimitLayer(MAX_BODY_BYTES)` `:197` |
| `BS/src/webui/public/server.rs:213` | `start_public_status_supervisor` → **独立监听端口** `:287-296`（不是 `/api` 下的路由） |
| `BS/src/plugins/youtube_websub.rs:33` | `CALLBACK_PATH = "/websub/youtube"` |
| `BS/src/plugins/youtube_websub.rs:370-421` | `verify_handler`（`hub.mode=subscribe` 回 challenge，限流 `:370-377`）；`push_handler`（**HMAC-SHA1 `x-hub-signature` 校验** `:379-421`，常量时间比较 `:345-356`）；`callback_router()` `:419-422`（`DefaultBodyLimit`） |

### 2.9 只能引报告、不能引源码的 relay 事实（〔报告〕）

| 报告位置 | 声称的事实（我无法在本 checkout 验证） |
|---|---|
| `DOC/INV-P2-B/evidence.md:120-127` | Phase 1 分支 `permissions.rs` 已含 `RelayView`(120)/`RelayControl`(122)/`RelayConfig`(124)/`RelayCluster`(126)，`Permission::ALL` 19 个 |
| `DOC/INV-P2-B/evidence.md:31-56` | Operator 含 `RelayView`+`RelayControl`；Viewer 含 `RelayView` |
| `DOC/INV-P2-B/evidence.md:97-115` | `ServiceRegister.relay: Arc<biliup_relay::RelayService>`、`relay.start(RelayInitConfig{data_dir:"data/relay",…})`（`lib.rs:192-210`）、`cleanup()` 首件事 `relay.shutdown()` |
| `DOC/INV-P2-B/evidence.md:116-131` | relay 公开面行号：`lib.rs:140 start`、`155 health`、`169/180 spawn_monitor_loop`、`230 stop_monitor_loop`、`258-272 shutdown`、`281-292 Drop`；`runtime.rs:41/2785` 全 `pub(crate)` |
| `DOC/INV-P2-B/evidence.md:143-160` | relay 依赖：`axum 0.8`（默认特性）、`futures-util`、`rusqlite 0.32.1 bundled`、`tokio`（io-util/time/net/fs）、`serde`/`serde_json` workspace；**无 tower-http** |
| `DOC/P2-01/report.md:52-62` | 冻结链里 `S6: libsqlite3-sys 出现 1 次`、`S7: 无 native-tls / openssl-sys` —— 说明"单一 libsqlite3-sys"是被当验收项执行的 |
| `DOC/P2-02/review-r2.md:33-57` | history 引擎迁入后 `crates/biliup-relay/src/history/{mod,query,schema,writer}.rs` 行号（P2-1~P2-7 的现场） |

---

## 3. 复现步骤（可直接照抄，只读）

```bash
# 0) 身份核验
cd /home/<user>/.lody/repos/github---yayoinoyume---bilistream/worktrees/<SESSION_ID>
git rev-parse HEAD            # 9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287
git status --porcelain        # 空
cd /home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/biliup
git rev-parse HEAD            # 98370ec7cdfbc12003f945f3d529b3e173b1f9e2

# 1) 行数 / 测试数 / 公开 handler 计数（本报告所有表格数字的来源）
cd <BS>/src/webui
for f in api/*.rs events.rs state.rs stream_list/*.rs; do
  echo "$f $(wc -l < $f) tests=$(grep -c '^\s*#\[test\]\|^\s*#\[tokio::test' $f)"
done

# 2) 119 条路由的机械提取（python 括号配平，见 §5.1 全表）
python3 - <<'PY'
src=open('<BS>/src/webui/server.rs').read(); i=0; n=0
while True:
    j=src.find('.route(',i)
    if j<0: break
    k=j+len('.route('); d=1
    while d: 
        c=src[k]; d += (c=='(') - (c==')'); k+=1
    n+=1; print(src[:j].count('\n')+1, ' '.join(src[j+len('.route('):k-1].split())); i=k
print('TOTAL', n)
PY

# 3) 预置依赖约束核验
grep -n '^name = "libsqlite3-sys"$' -A1 <BS>/Cargo.lock     # 0.38.2（rusqlite 0.40.2）
grep -n '^name = "libsqlite3-sys"$' -A1 <BU>/Cargo.lock     # 0.30.1（sqlx 0.8.6）
grep -c '^name = "native-tls"$\|^name = "openssl-sys"$' <BS>/Cargo.lock <BU>/Cargo.lock   # 0 0
grep -rn 'CompressionLayer' <BU>/crates --include=*.rs      # 0 命中
grep -rn '"/v1/relay' <BU>/crates/biliup-cli/src | wc -l    # 0

# 4) 两处"会红"的既有测试（迁移时必须显式处置）
grep -n 'priority_release_route_requires_browser_auth_and_same_origin' <BS>/src/webui/api/stream_control.rs
grep -n 'every_registered_route_is_classified' <BU>/crates/biliup-cli/src/server/infrastructure/permissions.rs
```

### 3.1 关键原文（逐字）

```
BS/src/webui/server.rs:334      .nest("/api", api_router)
BS/src/webui/server.rs:335      .fallback_service(super::static_assets::router(false))
BS/src/webui/api/history.rs:27  pub(crate) const MAX_RESPONSE_BYTES: usize = 1024 * 1024;
BS/src/webui/server.rs:196-199  .route("/storage/restore", post(api::restore_storage_backup).layer(axum::extract::DefaultBodyLimit::max(48 * 1024 * 1024)))
BS/src/webui/api/storage.rs:149         if payload.backup_base64.len() > 48 * 1024 * 1024 { … "备份文件过大" }
BS/src/webui/api/config.rs:680-683      if secrets_changed && payload.expected_secret_revision.is_some_and(|revision| revision != crate::config::config_data_revision(&cfg))
BS/src/webui/api/setup.rs:488           .insert(header::SET_COOKIE, session_set_cookie_header(&token));
BU/crates/biliup-cli/src/server/api/access.rs:119     return StatusCode::UNAUTHORIZED.into_response();
BU/crates/biliup-cli/src/server/api/access.rs:104-111 403 体：{"message":"没有权限执行此操作"}
BU/crates/biliup-cli/src/server/infrastructure/permissions.rs:509  "路由 {route} 没有登记权限点，非超管会被一律拒绝；请在 required_permission 里登记"
```

---

## 4. 数据流 / 调用链（入口 → 关键函数，逐跳带行号）

### 4.1 `GET /api/status`（P2-03）

```
axum serve (server.rs:73-77)
 → router: .nest("/api", …) (server.rs:334)
 → middleware::from_fn(require_webui_auth) (server.rs:306)   [listen.rs:918 is_public_api_path 不含 /status]
 → api::get_status (api/status.rs:359)
     ├─ 读缓存 get_status_cache (app_state.rs:180)
     ├─ apply_realtime_stream_metrics (status.rs:341)   ← plugins::get_ffmpeg_speed / get_ffmpeg_network_stats / is_ffmpeg_hls_cache_active
     ├─ get_bili_live_status / get_bili_room_lock       ← plugins（api/mod.rs:29-34 prelude）
     └─ apply_effective_local_monitor_state (status.rs:417)   ← cluster 生效主判定（非 owner 隐藏 toggle）
 → Json(StatusData)  (state.rs:6-12)
```

### 4.2 状态刷新 worker（P2-03 的隐形半边）

```
serve_prepared (server.rs:41) → api::start_status_refresh_worker (status.rs:37)
  ↳ AtomicBool 去重 (status.rs:5,38)，Drop 时 abort + 复位 (status.rs:28-35)
  ↳ loop: refresh_status_snapshot (status.rs:62) → interval(≥5s) 或 15s (status.rs:44-56)
      ├─ refresh_bilibili_status_cache_with_config (status.rs:122)
      ├─ refresh_youtube_status_cache_with_config  (status.rs:155)
      ├─ refresh_twitch_status_cache_with_config   (status.rs:190)
      ├─ refresh_niconico_status_cache_with_config (status.rs:223)
      └─ refresh_priority_channel_status_cache_with_config (status.rs:262)
  ↳ update_status_cache_with (app_state.rs:160) → 内容真变才 publish(STATUS) (app_state.rs:174-176)
  ↳ 等待：tokio::select!{ sleep(interval), status_refresh_requested() } (status.rs:53-56 → app_state.rs:193/197)
```

### 4.3 `GET /api/events`（SSE，P2-03 的兼容性焦点）

```
require_webui_auth (listen.rs) → 校验 cookie + revision，塞 Extension(AuthGeneration) (listen.rs:703)
 → api::events::sse_events (events.rs:37)
     ├─ 先订阅再判权：auth.changed.subscribe() (events.rs:43) + state.subscribe_events() (events.rs:44)
     ├─ unfold 每轮：auth.access(headers) && snapshot.revision == generation.0 (events.rs:51-56, 66-71)
     ├─ tokio::select!{ auth.changed.changed() → 结束流 ; rx.recv() } (events.rs:57-63)
     ├─ Err(Lagged(_)) → Event "refresh"/"all" (events.rs:77-80)
     └─ Sse::new(stream).keep_alive(default) (events.rs:86)
宿主等价物：access.rs:153-166 cut_off_when_revoked + access.rs:84-101 SessionWatch（30s 复查）
```

### 4.4 `GET /api/history/{summary,sessions,events,stats}`（P2-03）

```
handler (history.rs:780/787/794/801)
 → handle(name, params, headers) (history.rs:748)
 → handle_admitted (history.rs:752)        [先占 QUERIES，失败 429 "统计查询繁忙" (history.rs:55-60)]
 → answer (history.rs:578) → answer_inner (history.rs:633)
     ├─ decode 查询串 (history.rs:561)
     ├─ gather (history.rs:492)             [仅 coordinator 抢 COORDINATORS=2 (history.rs:31)]
     │    ├─ 本地：read_database (history.rs:439) → rusqlite，progress_handler 截止 (history.rs:35-42)
     │    └─ 远节点：PEER_TIMEOUT=3s (history.rs:24) → cluster::peer_call
     └─ conditional_ok (history.rs:71-123)   [>1 MiB→413；ETag=SHA256(schema_version‖query_key‖body)；命中 If-None-Match→304]
```

### 4.5 `POST /api/config`（P2-04 的 CAS 焦点）

```
update_config (config.rs:643)
 ├─ load_config + config_data_revision (读端 config.rs:206 同源)
 ├─ validate_edit_preconditions (config.rs:353)      [页面"期望值"三方校验，冲突→EDIT_CONFLICT]
 ├─ 凭据字段变更 + expected_secret_revision 不匹配 → 冲突 (config.rs:680-683)
 ├─ resolve_proxy_input / proxy_password_range (config.rs:17-73)  [代理地址里的旧凭据保留语义]
 ├─ save_config
 ├─ schedule_settings_sync (config.rs:618)           [仅监控目标/设置真变才下行]
 └─ cluster: sync_monitored_config_after_change / push_monitored_config_to_peers / apply_cluster_node_mode_locally
```

### 4.6 `POST /api/storage/restore`（P2-04 最敏感路径）

```
restore_storage_backup (storage.rs:145)
 → spawn_blocking
     ├─ len(base64) > 48 MiB → InvalidInput "备份文件过大" (storage.rs:149-151)
     ├─ base64 STANDARD decode (storage.rs:152-154)
     ├─ storage::global()?.restore_backup(&payload.password, &bytes) (storage.rs:155)  ← body 内明文 password 再认证
     ├─ events::publish(CONFIG) (storage.rs:156)
     ├─ plugins::set_config_updated() (storage.rs:157)
     └─ state::request_status_refresh() (storage.rs:158)
```

请求体：`RestoreRequest{ password, backup_base64 }`（storage.rs:140-143）；导出同构 `BackupRequest{ password }`（:111-113）。

### 4.7 宿主请求 → 权限（P2-05 挂载后必须走这条）

```
axum serve (app.rs:96-107)
 → fallback(static_handler) (app.rs:91)
 → development_cors (app.rs:88)
 → auth_layer (tower-sessions + axum-login) (app.rs:89)
 → with_optional_auth (app.rs:162-174)
      auth=true → route_layer(require_permission) (app.rs:165)
        → require_permission (access.rs:113): user? → MatchedPath → RouteRequirement::of (policy.rs:81-86)
          → required_permission (permissions.rs:156) → None 即 AdminOnly（默认拒绝）
          → Subject::satisfies (policy.rs:56-61) → 403 forbidden() (access.rs:104-111)
          → extensions.insert(Caller) (access.rs:141) → cut_off_when_revoked (access.rs:142)
      auth=false → route_layer(access::unrestricted) (app.rs:169)
```

### 4.8 长连接撤销（宿主）

```
handler 拿 Caller (access.rs:36-72)
 → Caller::revoked() (access.rs:62-69) → SessionWatch::revoked (access.rs:84-101)
     ↳ 每 RECHECK_INTERVAL(30s)：get_user + session_auth_hash + satisfies(requirement)
 → SSE/流：中间件层 cut_off_when_revoked (access.rs:153-166) 用 take_until 截断
 → WS：handler 内 tokio::select!{ work, caller.revoked() } (ws.rs:43-48)
```

---

## 5. 六维明细

### 5.1 维度 1 —— P2-03 逐文件施工清点

**（a）文件 / 行数 / 测试 / handler（全部实测）**

| 文件 | 行 | 测试 | pub/(crate) fn 数 | handler（行号） |
|---|---|---|---|---|
| `app_state.rs` | 240 | 3 | 19 | 非 handler；install/current/init_log_buffer/add_log_line/get_logs/update_status_cache(+_with)/get_status_cache/request_status_refresh/status_refresh_requested/publish/subscribe_events |
| `webui/mod.rs` | 14 | 0 | 0 | 模块出口 |
| `webui/server.rs` | 352 | 0 | 6 | bind_webui:21、start_webui:25、start_webui_on_listener:31、serve_prepared:41、build_app:82、static_asset_dir:340 |
| `webui/events.rs` | 143 | 1 | 1 | sse_events:37（pub(super)） |
| `api/status.rs` | 617 | 0 | 20 | get_status:359、get_network_status:441、refresh_youtube:450、refresh_twitch:485、refresh_niconico:519、refresh_priority_channel:554、niconico_session_status:596、check_niconico_session:607 + worker 12 个 |
| `api/stream_control.rs` | 1476 | 11 | 26 | start_stream:19、stop_stream:65、restart_stream:85、release_priority_warning:111、restart_server_process:245、send_danmaku:369、update_cover:433、update_area:472、update_title:495、update_channel:526、get_channels:665、get_areas:671、get_banned_keywords:683、update_banned_keywords:719、toggle_youtube_monitor:773、toggle_twitch_monitor:819、toggle_niconico_monitor:869 |
| `api/stream_switch.rs` | 555 | 2 | 1 | switch_stream:133 |
| `webui/stream_list/mod.rs` | 544 | 6 | 5 | start_stream_list_worker:435、current:353、wake:372、any_leased:378 |
| `webui/stream_list/facts.rs` | 125 | 2 | 1 | resolve_stream_facts:28 |
| `webui/stream_list/filters.rs` | 318 | 13 | 1 | filter_streams:34 |
| `api/admin_stream_list.rs` | 202 | 1 | 2 | map_stream_list:36、get_stream_list:75 |
| `api/history.rs` | 1412 | 9 | 20 | status:1001、summary:780、sessions:787、events:794、stats:801、clean:829、peer_history:1024、peer_clean:884 |
| `api/setup.rs`（P2-03 部分） | 981 | 6 | — | get_logs_endpoint:74、get_version:795、get_deps_status:807 |
| `api/mod.rs` | 744 | 22 | 0 | 公共层：ApiResponse、config_save_status、mega-prelude |

**（b）请求 / 响应外形（字段级，实测）**

| 端点 | 请求 | 响应 |
|---|---|---|
| `POST /api/start` | `{platform?: "YT"|"TW"|"NC"}`（stream_control.rs:15-18） | ApiResponse<Value> |
| `POST /api/danmaku` | `{message: String}`（:365-368） | 上游含"频率过快"→429（:386-393） |
| `POST /api/cover` | `{image_path}`，只接受 cover.jpg / pic_for_crop.jpg（:398-401、:437-442） | 404 / 400 / 500 |
| `POST /api/holodex/switch` | `{channel_id, area_id?, title?, topic_id?, status?, platform?, external_link?, twitch_channel_id?}`（stream_switch.rs:20-31） | ApiResponse |
| `GET /api/holodex/streams` | StreamListQuery（admin_stream_list.rs:66） | Json<Value>，item 17 字段（:15-34） |
| `GET /api/history/*` | HashMap<String,String> 查询串 + If-None-Match | `{"success":true,"data":…}` + ETag + Cache-Control: private, no-cache；>1 MiB→413 |
| `GET /api/status` | 无 | StatusData{bilibili, youtube?, twitch?, niconico?, priority_channel?}（state.rs:6-12） |
| `GET /api/events` | 无（cookie） | text/event-stream，事件名 status/cluster/config/holodex/history |
| `GET /api/logs` | 无 | `{success:true, logs:String}`（setup.rs:69-72） |
| `GET /api/deps/status` | 无 | impl IntoResponse（setup.rs:807，数据来自 src/deps.rs） |
| `GET /api/version` | 无 | VersionInfo（setup.rs:790） |

**（c）对 config/storage/history/plugins/cluster/notify 的引用点（每文件计数，实测）**

| 文件 | crate::cluster | crate::notify | crate::storage | crate::history | crate::plugins |
|---|---|---|---|---|---|
| status.rs | 1 | 0 | 0 | 0 | 23 |
| history.rs | 4 | 2（:939 recorder_status、:943 dropped()["commands"]） | 5 | 16 | 0 |
| stream_control.rs | 2 | 1 | 6 | 0 | 28 |
| stream_switch.rs | 1 | 0 | 2 | 0 | 14 |
| config.rs | 6 | 0 | 1 | 1 | 18 |
| setup.rs | 1 | 0 | 4 | 0 | 4 |
| setup_data.rs | 0 | 0 | 4 | 0 | 9 |
| manage.rs | 0 | 0 | 1 | 0 | 3 |
| crop.rs | 0 | 0 | 1 | 0 | 2 |
| storage.rs | 2 | 0 | 6 | 0 | 4 |
| events.rs | 0 | 0 | 2（测试建 Store） | 0 | 0 |
| stream_list/mod.rs | 0 | 0 | 0 | 0 | 16 |

**（d）compat 过渡的真实入口：不是某几行，而是整个 prelude**

- `api/mod.rs:1-46` 一次性 use 进来 axum / futures_util / serde / serde_json + `crate::webui::state::*` + `crate::cluster::{…}`（:19-28，12 函数 + 6 类型）+ `crate::config::{load_config, ClusterConfig, ClusterPeer, Config}` + `crate::plugins::{…15 个}`（:29-34）+ `crate::updater`（:35）。
- 依赖它的文件共 **23 个**（`grep -l 'use super::\*;'` 实测）：api/{admin_stream_list,cluster,cluster_membership,cluster_membership_tests,config,crop,history,manage,mod,notify,setup,setup_data,status,storage,stream_control,stream_switch}.rs、stream_list/{facts,filters,mod}.rs、public/{payload,server,snapshot,thumbnails}.rs。
- 事实后果：**单文件搬迁不是"复制文件"，而是重写 import 头**；`crate::updater` 会随 prelude 进入每个 `use super::*;` 文件——这就是"淘汰自更新"必须先于/同步于 P2-04 的原因。
- `events.rs` 不吃 prelude（只 `use crate::AppState`），是 P2-03 里**唯一**可直接脱离 `api/mod.rs` 的文件（events.rs:1-10）。

### 5.2 维度 2 —— P2-04 逐文件施工清点 + 淘汰清单 + 敏感路径

**（a）逐文件边界（实测）**

| 文件 | 施工边界 |
|---|---|
| `config.rs`（1493） | 读端 `config_response` 出 60+ 键，凭据只出 *_mask / *_configured（secret_revision 在 :206）；写端 46 字段 Option<T> 局部更新 + `expected` 三方校验 + `expected_secret_revision` CAS；逻辑全在 handler 内 |
| `manage.rs`（354） | 文档库 areas.json / channels.json；写路径统一 `mutate_managed_document`（:67）+ 冲突映射（:113-126）+ `schedule_managed_document_sync_after_change`（:87，areas.json 有额外广播 :73） |
| `setup.rs`（981） | check_setup（判 config.json/cookies.json 存在）→ storage 语义；save_setup_config（30 字段 + `apply_setup_documents` 事务 + 写 session cookie :488）；扫码 3 端点（:511/:546/:577）；resolve_bili_room:610 |
| `setup_data.rs`（499） | preview_setup_favorites（Holodex 收藏预览，过期判定，测试 :396）；get_area_catalog（parse_area_catalog:59 归一化/拒空）；apply_setup_documents:278（合并 + 事务/回滚，测试 :321）；resolve_youtube_channel:481 |
| `crop.rs`（491） | 4 个对外端点 + 2 个按平台读端点；capture_frame 需要 yt-dlp（:59）/ streamlink（:156）/ ffmpeg（:214）三个外部程序；update_ffmpeg_cache 写 cfg.*.ffmpeg_cache 并 clamp(1,60) |
| `storage.rs`（189） | 全部走 `crate::storage::global()`（同步 API + spawn_blocking）；错误映射集中 :8-35；storage_status 直接 `rusqlite::version()`（:44） |
| `holodex_auth.rs`（94） | 只读；依赖 plugins::holodex_account::{apply_holodex_jwt_sync, ensure_holodex_username} |
| `youtube_api_status.rs`（27） | 只读；依赖 3 个 plugin 状态函数 |

**（b）明确淘汰 / 不迁入清单（含替换位置）**

| 淘汰项 | 现场位置 | 现状 | 替代 / 处置（只陈述事实） |
|---|---|---|---|
| 单 password 登录 + 会话 | `BS/src/webui/listen.rs:19/53/85/143-200`、`sessions.rs:113-155`、`server.rs:85-88`（/auth、/auth/password、/login、/logout） | 单密码 + 加密 store 内 session 表 | 宿主已有 /v1/users/login、/v1/logout、/v1/me、/v1/me/password（BU api/auth.rs:9-16、api/web_users.rs:28-36）+ 三角色（permissions.rs:16-56） |
| 自更新（updater） | `BS/src/updater.rs`（516）、`server.rs:248-250`、`setup.rs:637-780`（含双平台 `schedule_update_restart` :736/:754）、src/deps.rs 部分 | 下载 + 替换自身 exe + 重启 | 宿主 router.rs 内无对应路由（151 条 `.route(` 中无 update 语义）；处置＝不迁 |
| screen 自重启 | `stream_control.rs:245-367`（restart_server_process/current_screen_session/schedule_screen_restart） | 依赖 GNU screen 会话名 | 宿主无 screen 运行时依赖；处置＝不迁 |
| 桌面托盘 | `BS/src/tray.rs`（179）、`src-tauri/` | ksni / trayicon | 宿主是纯 CLI 二进制；不迁 |
| 公开页独立端口 | `public/server.rs:213/287-296` | 单独 listener | 宿主单端口模型（app.rs:96-107）；端口模型需 P2-05 决定 |
| runtime 直调 | `BS/src/runtime.rs`（5544；graceful_shutdown:41、run_bilistream:2785 均 pub(crate)） | 宿主无法调 | 〔报告〕relay 侧同构 pub(crate)（INV-P2-B:131） |
| 集群 / 通知 API | `api/cluster*.rs`、`api/notify*.rs`（6116 行 / 31 测试） | — | 未纳入 P2-03/04（PHASE2-PLAN 原文未列） |

**（c）敏感路径清单**

| 敏感面 | 位置 | 事实 |
|---|---|---|
| 48 MiB 恢复体 | `server.rs:196-199` + `storage.rs:149` | axum DefaultBodyLimit 与 handler 内二次长度检查各一套，两处都要搬 |
| 加密备份导出/恢复 | `storage.rs:115-170` | 请求体带明文 password 做二次认证；恢复后广播 CONFIG + 刷新状态 |
| B 站扫码凭据桥接 | `setup.rs:499-609` + bilibili::login/get_login_qrcode/poll_login_status + `storage.rs:45-75`（cookies.json） | 登录态落加密 store；check_setup 只判存在性 |
| YouTube Cookies 写入 | `storage.rs:54-75` + plugins::youtube_cookies::{status,import,clear} | `{content, expected_revision}`，CAS 写入 |
| player-filter | `storage.rs:77-113` | 1 MiB + 禁 NUL；写 invalid_words.txt |
| 凭据脱敏 | `config.rs:10-99`（credential_mask/proxy_display/resolve_proxy_input）+ `config.rs:206` | 读端只出 mask；写端 *_keep_password 表示沿用旧值 |
| 配置整份覆盖的旧接口 | `BU api/endpoints.rs:303-315` | Json<Config> 直接覆盖、无版本号 → 不能承载 CAS 语义 |

### 5.3 维度 3 —— 外部 crate 依赖精准核查

**（a）P2-03 / P2-04 代码实际 import 的第三方根（实测）**

axum、futures_util、serde、serde_json、sha2、tokio、tower、tower_http、base64、chrono（仅 stream_list/filters.rs 与 history 时间轴）、qrcode（setup.rs:534）、rusqlite（history.rs:35-42、storage.rs:44）。

**（b）与两个 Cargo.toml 的对照**

| crate | BS 声明（行号） | BU/cli 声明（行号） | lock 实测 | 结论 |
|---|---|---|---|---|
| axum | `BS/Cargo.toml:68` "0.8"（默认特性） | `cli/Cargo.toml:58` 0.8 + macros,ws | 两边 0.8.9 | 零新增 |
| tower | `BS:69` 0.5 | `cli:79` 0.5.2 | — | 零新增（ServiceBuilder 可直接用） |
| tower-http | `BS:70-77` 0.7 + compression-br/compression-gzip/cors/fs/limit/set-header | `cli:59` 0.6.2 + fs/cors | BS 0.7.0（另有 0.6.11 传递）、BU 0.6.11 | **必须加特性**：compression-gzip/compression-br、set-header、limit；主版本 0.7 vs 0.6.2 需统一。BU 内 `grep CompressionLayer` = 0 命中 |
| base64 | `BS:78` 0.23 | `cli:66` 0.22 | BS 0.21.7/0.22.1/0.23.0 三份；BU 0.22.1/0.23.1 | **风险**：storage.rs:4/152、setup.rs:534-545、api/mod.rs 测试都用 STANDARD 引擎；0.22→0.23 必须择一 |
| qrcode | `BS:53` 0.14 | `cli:50` 0.14 | — | 零新增 |
| percent-encoding | `BS:57` 2.3.1 | 无；cli 用 urlencoding 2.1.3（`cli:69`） | — | 目标文件实际使用：0 命中（未发现直接 import） |
| futures-util | `BS:62` 0.3 | 无 futures-util；有 futures 0.3.31（`cli:45`、`BU/Cargo.toml:26`） | — | events.rs:6、api/mod.rs:7 用 futures_util → **需新增或改用 futures** |
| sha2 | `BS:51` 0.10 | `cli:102` 0.10 | — | 零新增 |
| chrono | BS 0.4.34 | `BU/Cargo.toml:31` 0.4 + serde | — | 零新增 |
| tokio | `BS:47` 1.36 full | `cli:37` workspace + io-std | — | 零新增（sync/time/process 已在 workspace 特性） |
| serde/serde_json | `BS:45-46` | `BU/Cargo.toml:16-17` workspace | — | 零新增 |
| rusqlite | `BS:88` 0.40.1 + bundled,backup,fallible_uint,hooks | 无 | BS rusqlite 0.40.2 → libsqlite3-sys 0.38.2；BU sqlx 0.8.6 → libsqlite3-sys 0.30.1 | **硬约束**：同一二进制只能一份 libsqlite3-sys（links="sqlite3"，〔推断：cargo 硬错误〕）；〔报告〕relay 已钉 rusqlite 0.32.1，P2-01 冻结链 S6 即"libsqlite3-sys 出现 1 次" |
| native-tls / openssl-sys | 0 | 0 | 两边 lock 命中 0 | 红线可守 |
| ring / aws-lc-rs | ring 0.17.14（`BS:85`） | ring 0.17.14 + aws-lc-rs 1.17.1 / aws-lc-sys 0.42.0（经 quinn-proto、rustls-webpki） | — | P2-03/04 无需新增 TLS 依赖；aws-lc-sys 是否真编译 UNKNOWN（未构建） |

**（c）axum 0.8 路由语法核查**

- 两边**已是** `{param}`：BS 全为 {id}/{platform}/{name}；BU 全为 {id}/{cid}/{jid}。
- `:param` 残留：`grep -rn '\"/[a-z/]*:[a-z]' BS/src/webui/server.rs BS/src/webui/public/server.rs` → 0 命中。
- 唯一注意点：BS 两条路由用**闭包**做 handler（server.rs:285-295、:296-306）；跨 crate 搬迁时应换成具名 `async fn`（闭包 handler 的 Handler 实现带生命周期约束）。

### 5.4 维度 4 —— 跨 crate 分层边界与 SSE 撤销断流

**（a）两种摆法的客观约束**

| 约束 | 证据 |
|---|---|
| 依赖方向不能反 | 〔报告〕biliup-cli 已依赖 biliup-relay（service_register.rs:55、INV-P2-B:97-115）。handler 若写进 cli，relay 的 AppState/StatusData/history::query/storage::Store 必须全 pub；写在 relay，cli 只需认识一个 Router |
| state 类型必须对齐 | `BU router.rs:57` 返回 Router<()>（末尾 .with_state(service_register) :375）；axum merge/nest 要求同 state 类型（〔推断〕）→ relay 只能交出 Router<Arc<RelayService>> 或已 with_state 收成 Router<()> 的成品 |
| 权限层是整层包 | app.rs:162-174 的 route_layer(require_permission) 只包当时已注册的路由；在它之后 merge 的 /v1/relay/* 不受保护，且扫描测试也抓不到 |
| 路由扫描测试是白名单式 | permissions.rs:449-457 只 include_str! 6 个文件；写成 api/relay.rs 子 router 再 merge 则 every_registered_route_is_classified 扫不到 |
| 前端权限点契约 | permissions.rs:662-676 要求后端 Permission 与 app/lib/use-me.ts 一一对应；新增权限点必须同步改前端 TS union |
| handler 放 CLI 的代价 | BS handler 全是 use super::* + load_config() + storage::global() 同步单例；cli 是 State<Arc<RwLock<Config>>>/State<ConnectionPool>（api/endpoints.rs:287-315）→ 等于逐函数重写 |

**（b）Cargo.toml 最小改动清单（只列必须动的项）**

| 文件 | 必须改什么 | 依据 |
|---|---|---|
| `BU/Cargo.toml:1-8` [workspace] members | 若要 relay 进 workspace，需加 "crates/biliup-relay"（本 checkout 只有 5 个成员） | `git ls-tree` 0 命中 |
| `BU/crates/biliup-cli/Cargo.toml` | 加 biliup-relay = { path = "../biliup-relay" }（当前 `grep biliup_relay` = 0） | 同上 |
| `cli/Cargo.toml:59` | tower-http 加特性 compression-gzip/compression-br、set-header、limit | CompressionLayer/SetResponseHeaderLayer/RequestBodyLimitLayer 均在特性后，cli 现只开 fs+cors |
| `cli/Cargo.toml` | 若保留 futures_util 用法 → 加 futures-util = "0.3"；否则改用已有 futures | events.rs:6、api/mod.rs:7 |
| relay 的 rusqlite | 必须与 sqlx 0.8.6 同一条 libsqlite3-sys（〔报告〕已钉 0.32.1） | 两 lock 版本不同（0.38.2 / 0.30.1） |
| base64 | 统一到 0.22（宿主声明）或 0.23（源声明），不能两边都留 | BS:78 vs cli:66 |

**（c）SSE 撤销断流的对接点（宿主精确行号）**

| 能力 | 宿主现状 | 与 BS 语义的差 |
|---|---|---|
| 握手期鉴权 | access.rs:113-144（cookie → user → 权限 → Caller） | BS 是 require_webui_auth + AuthGeneration（listen.rs:703）；宿主无"凭据代次" |
| 流中复查 | access.rs:84-101 每 30s 查 role + session_auth_hash | BS 每次事件唤醒都查 revision（events.rs:51-56、66-71）→ 宿主粒度粗（最多 30s 才断） |
| 截断实现 | access.rs:153-166 take_until(caller.revoked())，仅"成功 + 无 Content-Length + 精确 size_hint 为空" | BS 是 unfold 里 return None；Sse 两边都适用；带 Content-Length 的普通 JSON 宿主不截断（设计如此） |
| 并发上限/许可 | live_preview.rs:645-672 HoldPermit；ws.rs:36-41 日志信号量 | BS 的 SSE 只有广播容量 64（app_state.rs:12），无连接数上限 |
| --auth 关闭 | access.rs:147-150 只塞 Caller::unrestricted()；revoked() 永不完成（access.rs:64-67） | BS 无密码时 public 路径外仍需 cookie（listen.rs:918-930）→ 两边"无鉴权"语义不同 |

**（d）P2-01 / P2-02 遗留小项（〔报告〕原文行号）**

| 来源 | 编号 | 现象 | 报告行号 | 与 P2-03 的关系 |
|---|---|---|---|---|
| P2-01/review-r3.md | P2-3 | panic 时 cleaned 恒假 → TimedOut 保留 pending=1，Drop 连带跳过 storage::shutdown() | lib.rs:255 / :308 / :369-376 | 与 API 无直接耦合，但 panic 态会经 status 反射到页面 |
| 同上 | P2-5 | shutdown 兜底与并发 spawn 的误杀窗口 | lib.rs:324-355 | P2-03 让 /api/stop 可达后，窗口变成可远程触发 |
| 同上 | P2-6/P2-7 | Drop 在收尾中跳过 shutdown 无人补；is_finished() 把 task.is_finished() 当清理完成 | lib.rs:369-381 / lib.rs:107-111 | /api/status 的 ffmpeg_running 直接受影响 |
| P2-01/review-r3.md | P2-8/P2-9/P2-10 | Niconico 回归断言单边；mark_monitor_cleaned 文档不符；AppState::publish 转发写全局 | webui.rs:592-598 / lib.rs:400-407 / app_state.rs:168-170 | P2-10 与 P2-03 的 ui_events 接线同源 |
| P2-02/review-r2.md | P2-1 | SessionStarted 入队早于 ACTIVE_GUARDS.fetch_add → clear 可删刚提交的行 | history/mod.rs:835 vs :848 | /api/history/clean 是暴露此窗口的第一条远程路径 |
| 同上 | P2-2 | Drop 路径 Ok(_) => break 吞掉 flush 失败 | history/mod.rs:491-493 | 停机丢数据，影响 /history/status 可信度 |
| 同上 | P2-3/P2-4 | ORPHANED 单向不可复位；写线程早死后 HANDLE 残留、ACTIVE 仍真 | history/mod.rs:121/260/468/516、361-364/658-662 | /api/history/status 会照常返回（页面看不出） |
| 同上 | P2-5 | 补发 ProcessStarted 的契约放在 lib.rs 而非 history::start | lib.rs:178-185 | 新增"重启统计"入口会漏 boot 行 |
| 同上 | P2-6/P2-7 | 测试未锁 boots 行数；非 Linux 断言假绿 | relay_tests.rs:330-345、113-115 | 验收标准不要照抄这两类断言 |

建议在 P2-03 顺手闭合（按"接线前风险"排序）：P2-02 P2-1（clean 远程可达）、P2-01 P2-5（stop 远程可达）、P2-02 P2-3/P2-4（health 说谎）。其余可继续保留。
### 5.5 维度 5 —— P2-05 路由与 permissions.rs 权限映射全表

说明：路径列是 bilistream 的**实际**路径（`server.rs` 全部 `.route()` 挂在 `.nest("/api", …)` 下，见 `server.rs:334`），行号是对应 `.route(` 在 `server.rs` 的行。权限点：`RelayView`/`RelayControl`/`RelayConfig`/`RelayCluster` 是〔报告〕Phase 1 分支已登记的点（INV-P2-B:120-127），本 checkout **没有**；`log.view` 是本 checkout 已登记的点（`permissions.rs` 里 `/v1/ws/logs` → `LogView`）。

| server.rs 行 | 方法 | bilistream 路径 | /v1/relay 目标 | 权限点 | 归属卡 |
|---|---|---|---|---|---|
| 84 | GET | /api/health | /v1/relay/health（〔报告〕宿主已存在） | 公开 | P2-05 |
| 85 | GET | /api/auth | —（淘汰） | — | P2-05 |
| 86 | POST | /api/auth/password | —（淘汰 → /v1/me/password） | — | P2-05 |
| 87 | POST | /api/login | —（淘汰 → /v1/users/login） | — | P2-05 |
| 88 | POST | /api/logout | —（淘汰 → /v1/logout） | — | P2-05 |
| 89 | GET | /api/version | /v1/relay/version | RelayView | P2-03 |
| 90 | GET | /api/status | /v1/relay/status | RelayView | P2-03 |
| 91 | GET | /api/events | /v1/relay/events（SSE） | RelayView | P2-03 |
| 92 | GET | /api/network-status | /v1/relay/network-status | RelayView | P2-03 |
| 93 | GET | /api/cluster/status | （不挂：未纳入 P2-03/04） | RelayCluster（若挂，仅超管） | 延后 |
| 94 | POST | /api/cluster/heartbeat | （不挂：未纳入 P2-03/04） | RelayCluster（若挂，仅超管） | 延后 |
| 95 | POST | /api/cluster/self-check | （不挂：未纳入 P2-03/04） | RelayCluster（若挂，仅超管） | 延后 |
| 99 | POST | /api/cluster/drain | （不挂：未纳入 P2-03/04） | RelayCluster（若挂，仅超管） | 延后 |
| 100 | POST | /api/cluster/auto-failover | （不挂：未纳入 P2-03/04） | RelayCluster（若挂，仅超管） | 延后 |
| 104 | POST | /api/cluster/failover | （不挂：未纳入 P2-03/04） | RelayCluster（若挂，仅超管） | 延后 |
| 105 | POST | /api/cluster/restart-node | （不挂：未纳入 P2-03/04） | RelayCluster（若挂，仅超管） | 延后 |
| 106 | POST | /api/cluster/public-status | （不挂：未纳入 P2-03/04） | RelayCluster（若挂，仅超管） | 延后 |
| 110 | POST | /api/cluster/apply-public-status | （不挂：未纳入 P2-03/04） | RelayCluster（若挂，仅超管） | 延后 |
| 114 | GET | /api/cluster/export-config | （不挂：未纳入 P2-03/04） | RelayCluster（若挂，仅超管） | 延后 |
| 115 | GET | /api/cluster/yt-index | （不挂：未纳入 P2-03/04） | RelayCluster（若挂，仅超管） | 延后 |
| 116 | POST | /api/cluster/apply-node-mode | （不挂：未纳入 P2-03/04） | RelayCluster（若挂，仅超管） | 延后 |
| 120 | POST | /api/cluster/sync-config | （不挂：未纳入 P2-03/04） | RelayCluster（若挂，仅超管） | 延后 |
| 121 | POST | /api/cluster/cache-active-monitor-state | （不挂：未纳入 P2-03/04） | RelayCluster（若挂，仅超管） | 延后 |
| 125 | POST | /api/cluster/push-config | （不挂：未纳入 P2-03/04） | RelayCluster（若挂，仅超管） | 延后 |
| 126 | GET | /api/history/status | /v1/relay/history/status | RelayView | P2-03 |
| 127 | GET | /api/history/summary | /v1/relay/history/summary | RelayView | P2-03 |
| 128 | GET | /api/history/sessions | /v1/relay/history/sessions | RelayView | P2-03 |
| 129 | GET | /api/history/events | /v1/relay/history/events | RelayView | P2-03 |
| 130 | GET | /api/history/stats | /v1/relay/history/stats | RelayView | P2-03 |
| 131 | POST | /api/history/clean | /v1/relay/history/clean | RelayConfig（破坏性） | P2-03 |
| 132 | POST | /api/cluster/v1/history | （不挂：peer 签名通道，cookie 鉴权不适用） | — | 延后 |
| 136 | POST | /api/cluster/v1/history/clean | （同上） | — | 延后 |
| 137 | GET | /api/cluster/membership | （不挂：未纳入 P2-03/04） | RelayCluster | 延后 |
| 138 | POST | /api/cluster/create | （不挂：未纳入 P2-03/04） | RelayCluster | 延后 |
| 139 | POST | /api/cluster/prepare-join | （不挂：未纳入 P2-03/04） | RelayCluster | 延后 |
| 140 | POST | /api/cluster/membership/operations | （不挂：未纳入 P2-03/04） | RelayCluster | 延后 |
| 144 | GET | /api/cluster/membership/operations/{id} | （不挂：未纳入 P2-03/04） | RelayCluster | 延后 |
| 148 | POST | /api/cluster/membership/operations/{id}/retry | （不挂：未纳入 P2-03/04） | RelayCluster | 延后 |
| 152 | POST | /api/cluster/membership/leave | （不挂：未纳入 P2-03/04） | RelayCluster | 延后 |
| 153 | POST | /api/cluster/v1/hello | （不挂：peer 签名通道） | — | 延后 |
| 159 | POST | /api/cluster/v1/pairing/reserve | （不挂：peer 签名通道） | — | 延后 |
| 165 | POST | /api/cluster/v1/settings | （不挂：peer 签名通道） | — | 延后 |
| 166 | POST | /api/cluster/v1/membership/forward | （不挂：peer 签名通道） | — | 延后 |
| 167 | GET+POST | /api/cluster/v1/notify/openid | （不挂：peer 签名通道） | — | 延后 |
| 171 | POST | /api/cluster/v1/notify/credentials | （不挂：peer 签名通道） | — | 延后 |
| 175 | POST | /api/cluster/v1/operation/prepare | （不挂：peer 签名通道） | — | 延后 |
| 176 | POST | /api/cluster/v1/operation/decision | （不挂：peer 签名通道） | — | 延后 |
| 177 | POST | /api/cluster/v1/operation/abort | （不挂：peer 签名通道） | — | 延后 |
| 178 | POST | /api/cluster/v1/operation/finish | （不挂：peer 签名通道） | — | 延后 |
| 179 | POST | /api/cluster/v1/operation/status | （不挂：peer 签名通道） | — | 延后 |
| 180 | POST | /api/cluster/v1/membership/recognition | （不挂：peer 签名通道） | — | 延后 |
| 186 | GET+POST | /api/config | /v1/relay/config | GET=RelayView（脱敏）/ POST=RelayConfig | P2-04 |
| 187 | GET+PUT | /api/notify | （不挂：未纳入 P2-03/04） | — | 延后 |
| 188 | GET | /api/notify/status | （不挂：未纳入 P2-03/04） | — | 延后 |
| 189 | POST | /api/notify/test | （不挂：未纳入 P2-03/04） | — | 延后 |
| 190 | DELETE | /api/notify/openid | （不挂：未纳入 P2-03/04） | — | 延后 |
| 191 | POST+DELETE | /api/notify/bind | （不挂：未纳入 P2-03/04） | — | 延后 |
| 195 | GET | /api/storage | /v1/relay/storage | RelayConfig | P2-04 |
| 196 | POST | /api/storage/backup | /v1/relay/storage/backup | RelayConfig | P2-04 |
| 197 | POST | /api/storage/restore | /v1/relay/storage/restore（48 MiB） | RelayConfig | P2-04 |
| 202 | GET | /api/cluster/capabilities | （不挂：未纳入 P2-03/04） | RelayCluster | 延后 |
| 203 | GET+POST+DELETE | /api/youtube/cookies | /v1/relay/youtube/cookies | RelayConfig | P2-04 |
| 209 | GET+POST | /api/player-filter | /v1/relay/player-filter | GET=RelayView / POST=RelayConfig | P2-04 |
| 213 | POST | /api/priority-channel | /v1/relay/priority-channel | RelayConfig | P2-04 |
| 214 | POST | /api/priority-channel/release-warning | /v1/relay/priority-channel/release-warning | RelayControl | P2-04 |
| 218 | POST | /api/start | /v1/relay/start | RelayControl | P2-03 |
| 219 | POST | /api/stop | /v1/relay/stop | RelayControl | P2-03 |
| 220 | POST | /api/restart | /v1/relay/restart | RelayControl | P2-03 |
| 221 | POST | /api/server/restart | —（淘汰：screen 自重启） | — | P2-05 |
| 222 | POST | /api/danmaku | /v1/relay/danmaku | RelayControl | P2-03 |
| 223 | POST | /api/cover | /v1/relay/cover | RelayControl | P2-03 |
| 224 | POST | /api/area | /v1/relay/area | RelayControl | P2-03 |
| 225 | POST | /api/title | /v1/relay/title | RelayControl | P2-03 |
| 226 | GET | /api/channels | /v1/relay/channels | RelayView | P2-03 |
| 227 | POST | /api/channels/resolve-youtube | /v1/relay/channels/resolve-youtube | RelayView（只读查询用 POST） | P2-04 |
| 231 | GET | /api/niconico/session | /v1/relay/niconico/session | RelayView | P2-03 |
| 232 | POST | /api/niconico/session/check | /v1/relay/niconico/session/check | RelayControl | P2-03 |
| 233 | GET | /api/areas | /v1/relay/areas | RelayView | P2-03 |
| 234 | GET | /api/areas/catalog | /v1/relay/areas/catalog | RelayView | P2-04 |
| 235 | POST | /api/channel | /v1/relay/channel | RelayControl | P2-03 |
| 236 | GET | /api/setup-status | /v1/relay/setup-status | RelayView（含 storage_error 文本，需复核） | P2-04 |
| 237 | GET | /api/logs | /v1/relay/logs | log.view（现有横切点）或 RelayConfig | P2-03 |
| 238 | POST | /api/setup/save-config | /v1/relay/setup/save-config | RelayConfig | P2-04 |
| 239 | POST | /api/setup/holodex-favorites | /v1/relay/setup/holodex-favorites | RelayConfig | P2-04 |
| 243 | GET | /api/setup/login-status | /v1/relay/setup/login-status | RelayConfig | P2-04 |
| 244 | POST | /api/setup/login | /v1/relay/setup/login | RelayConfig | P2-04 |
| 245 | GET | /api/setup/qrcode | /v1/relay/setup/qrcode | RelayConfig | P2-04 |
| 246 | POST | /api/setup/poll-login | /v1/relay/setup/poll-login | RelayConfig | P2-04 |
| 247 | GET | /api/setup/bili-room | /v1/relay/setup/bili-room | RelayConfig | P2-04 |
| 248 | GET | /api/update/check | —（淘汰：updater） | — | P2-05 |
| 249 | GET | /api/update/status | —（淘汰：updater） | — | P2-05 |
| 250 | POST | /api/update/download | —（淘汰：updater） | — | P2-05 |
| 251 | GET | /api/deps/status | /v1/relay/deps/status | RelayConfig（暴露本机程序/路径） | P2-03 |
| 252 | GET | /api/holodex/streams | /v1/relay/holodex/streams | RelayView | P2-03 |
| 256 | GET | /api/holodex/auth/status | /v1/relay/holodex/auth/status | RelayConfig | P2-04 |
| 257 | GET | /api/youtube/keys | /v1/relay/youtube/keys | RelayConfig | P2-04 |
| 258 | POST | /api/holodex/switch | /v1/relay/holodex/switch | RelayControl | P2-03 |
| 259 | GET | /api/refresh/youtube | /v1/relay/refresh/youtube | RelayControl | P2-03 |
| 260 | GET | /api/refresh/twitch | /v1/relay/refresh/twitch | RelayControl | P2-03 |
| 261 | GET | /api/refresh/niconico | /v1/relay/refresh/niconico | RelayControl | P2-03 |
| 262 | GET | /api/refresh/priority-channel | /v1/relay/refresh/priority-channel | RelayControl | P2-03 |
| 266 | GET | /api/banned-keywords | /v1/relay/banned-keywords | RelayView | P2-03 |
| 267 | POST | /api/banned-keywords | /v1/relay/banned-keywords | RelayConfig | P2-03 |
| 268 | POST | /api/toggle-youtube-monitor | /v1/relay/toggle-youtube-monitor | RelayControl | P2-03 |
| 269 | POST | /api/toggle-twitch-monitor | /v1/relay/toggle-twitch-monitor | RelayControl | P2-03 |
| 270 | POST | /api/toggle-niconico-monitor | /v1/relay/toggle-niconico-monitor | RelayControl | P2-03 |
| 274 | GET | /api/manage/areas | /v1/relay/manage/areas | RelayConfig | P2-04 |
| 275 | POST | /api/manage/areas | /v1/relay/manage/areas | RelayConfig | P2-04 |
| 276 | PUT | /api/manage/areas | /v1/relay/manage/areas | RelayConfig | P2-04 |
| 277 | DELETE | /api/manage/areas/{id} | /v1/relay/manage/areas/{id} | RelayConfig | P2-04 |
| 278 | GET | /api/manage/channels | /v1/relay/manage/channels | RelayConfig | P2-04 |
| 279 | POST | /api/manage/channels | /v1/relay/manage/channels | RelayConfig | P2-04 |
| 280 | PUT | /api/manage/channels | /v1/relay/manage/channels | RelayConfig | P2-04 |
| 281 | DELETE | /api/manage/channels/{name} | /v1/relay/manage/channels/{name} | RelayConfig | P2-04 |
| 282 | POST | /api/crop/capture/{platform} | /v1/relay/crop/capture/{platform} | RelayConfig（起 yt-dlp/streamlink/ffmpeg） | P2-04 |
| 283 | POST | /api/crop/update | /v1/relay/crop/update | RelayConfig | P2-04 |
| 284 | POST | /api/ffmpeg-cache/update | /v1/relay/ffmpeg-cache/update | RelayConfig | P2-04 |
| 285 | GET | /api/crop/{platform} | /v1/relay/crop/{platform} | RelayView | P2-04 |
| 296 | GET | /api/ffmpeg-cache/{platform} | /v1/relay/ffmpeg-cache/{platform} | RelayView | P2-04 |

**（a）计数核对**：上表 119 行 = `grep -c '\.route(' BS/src/webui/server.rs` 的 119（含 3 条常量路径 `/cluster/self-check`、`/cluster/yt-index`、`/cluster/apply-public-status`，已按 `src/cluster/self_check.rs:11`、`src/cluster/yt_index.rs:22`、`src/webui/api/cluster.rs:295` 展开）。归属分布：P2-03 41 条、P2-04 34 条、P2-05（淘汰/公开）9 条、延后 35 条。

**（b）公开 5 路由 + WebSub（不在 `/api` 下，P2-05 要单独决定）**

| 位置 | 方法 | 路径 | 现状 | 建议（仅事实性映射） |
|---|---|---|---|---|
| `public/server.rs:194` | GET | `/health` | 独立端口，零鉴权 | 宿主已有 `/v1/relay/health`；是否保留独立 listener UNKNOWN |
| `public/server.rs:195` | GET | `/t/{key}` | 缩略图缓存 | 需按 key 校验，无 cookie |
| `public/server.rs:168` | GET | `/api/public/status` | 只读快照 | 公开，无 `relay.*` 点 |
| `public/server.rs:169` | GET | `/api/public/streams` | 只读快照 | 同上 |
| `public/server.rs:170` | GET | `/api/public/areas` | 只读快照 | 同上 |
| `plugins/youtube_websub.rs:421` | GET | `/websub/youtube` | `hub.mode=subscribe` 回 challenge，限流 | **不能进 `--auth` 保护层**：hub 不带 cookie，进了就 401 |
| `plugins/youtube_websub.rs:421` | POST | `/websub/youtube` | HMAC-SHA1 `x-hub-signature` 校验（`:345-356`），常量时间比较 | 鉴权靠 HMAC，不靠 cookie |

**（c）路由扫描 / 角色矩阵测试必须扩展的文件清单（BU）**

| 测试 | 现在扫什么 | 必须加什么 |
|---|---|---|
| `permissions.rs:449-458` `every_registered_route_is_classified` | 6 个 `include_str!`：`router.rs`、`app.rs`、`api/web_users.rs`、`api/fleet.rs`、`api/fleet_ha.rs`、`api/douyu_validation.rs` | relay 路由所在文件（若新建 `api/relay.rs` **必须**加入，否则扫描不到、默认 AdminOnly）；`permissions.rs:461-468` 的 `unguarded` 白名单要加 `/v1/relay/health`（若它要公开） |
| `api/access.rs:183-259` `ROUTES` 手写矩阵 + `:261` `expected()` | 0 条 relay 路径 | 按 §5.5 全表每行加 `(method, /v1/relay/…)` 与期望 `(operator, viewer)` |
| `permissions.rs:662-676` `names_match_the_frontend_contract` | `app/lib/use-me.ts` 的 `Permission`/`Role` union | 若新增 relay 权限点，前端 union 必须同步（否则该测试直接红） |
| `BU/crates/biliup-cli/tests/relay_foundation.rs`（〔报告〕存在） | 〔报告〕auth=false → 200、auth=true → 401 | 补 403（viewer 访问 `RelayConfig` 路由）与 304/SSE 断流用例 |

**（d）施工白名单种子（P2-03 / P2-04）**

- P2-03：`app_state.rs`、`webui/{mod,server,events,state}.rs`、`webui/stream_list/**`、`api/{status,stream_control,stream_switch,admin_stream_list,history}.rs`、`api/setup.rs`（仅 `check_setup`/`get_logs_endpoint`/`get_version`/`get_deps_status` 四处）、`api/mod.rs`（拆分而非整搬）。
- P2-04：`api/{config,manage,setup_data,crop,storage,holodex_auth,youtube_api_status}.rs` + `api/setup.rs` 其余部分（剔除 `:637-780`）。
- 两卡共同的“不得新增”清单（实测可守）：`native-tls`、`openssl-sys`、第二份 `libsqlite3-sys`。

---

## 6. 风险点（改动可能影响哪里）

| # | 风险 | 证据 | 影响面 |
|---|---|---|---|
| R1 | `use super::*;` 断链 | `api/mod.rs:19-35` + 23 个文件（§5.1d） | 任何“复制文件”式搬迁都编不过；必须先拆 prelude |
| R2 | `crate::updater` 随 prelude 进入每个派生文件 | `api/mod.rs:35` | P2-04 若不先剥离，会把淘汰的 updater 编进宿主二进制 |
| R3 | `libsqlite3-sys` 双版本 | BS lock `0.38.2`（rusqlite 0.40.2）vs BU lock `0.30.1`（sqlx 0.8.6） | 同二进制两份 `links="sqlite3"`；且 BS 源码按 0.40 API 写（`fallible_uint`/`hooks`/`progress_handler`） |
| R4 | `base64` 0.22 vs 0.23 | `BS/Cargo.toml:78`、`cli/Cargo.toml:66`，lock 里 BS 同时有 0.21/0.22/0.23 三份 | 编译期可能“碰巧过”，但 API 混用会在 `Engine` trait 边界炸 |
| R5 | `tower-http` 0.7 vs 0.6.2 + 缺特性 | `BS/Cargo.toml:70-77`、`cli/Cargo.toml:59`，BU 全仓 `CompressionLayer` 0 命中 | `build_app` 的 5 层响应头 + 压缩层搬不过去 |
| R6 | 两套体量限制容易漏一半 | `server.rs:196-199`(48 MiB) + `storage.rs:149`；`history.rs:27`(1 MiB) + `:71-79` | 漏 axum 层 → OOM；漏 handler 层 → 413 永远不触发 |
| R7 | 鉴权模型替换丢掉 same-origin 保护 | `listen.rs:272-282`（`browser_mutation_allowed`）vs BU 无对应中间件（`grep same_origin` 在 server 代码 0 命中，只有 WS Origin） | `/api/start`、`/api/config`、`/api/storage/*` 变成仅靠 SameSite=Lax 的写接口；`stream_control.rs:1105` 的测试会红 |
| R8 | SSE 撤销语义降级 | BS `events.rs:51-71`（每次唤醒查 revision）vs BU `access.rs:84-101`（30s 轮询 role+auth_hash） | 改密/降权后最多 30s 才断；且“凭据代次”概念消失 |
| R9 | 挂载顺序决定“有没有鉴权” | `app.rs:162-174`（`route_layer` 只包当时已注册路由） | 在 `with_optional_auth` 之后 merge 的 relay 路由**完全无鉴权**，且 `every_registered_route_is_classified` 抓不到 |
| R10 | 权限点与前端契约 | `permissions.rs:662-676` | 新增 `relay.*` 却没改 `app/lib/use-me.ts` → 测试红；反过来前端判断了后端不下发的点 → 页面永远 false |
| R11 | Peer 签名路由与 cookie 鉴权不兼容 | `server.rs:132-180` 共 23 条 `/cluster/v1/*`（`peer_auth::HELLO_REQUEST_BYTES` 等自有体量限制） | 这些路由若挂到 `/v1/relay/*` 并被 `route_layer` 包住，`--auth` 开启时 peer 请求会被 401 |
| R12 | WebSub 回调不能进保护层 | `youtube_websub.rs:419-422` + `:345-356` | 挂错位置 → Google 推送一律 401，实时发现静默失效（无告警） |
| R13 | 只搬 handler 不搬 worker | `server.rs:41-79` 的 11 个 worker | `/api/status` 永远空、`/api/holodex/streams` 永远空、`/api/events` 永无事件（不报错，只是静默） |
| R14 | 并发/体量 | `history.rs:31-33`（COORDINATORS=2、QUERIES=2）+ `:55-60`（429）+ `app_state.rs:12`（广播 64） | 宿主多用户并发下，统计查询的“繁忙”语义与 SSE 落后（`Lagged`）语义都要重新定标 |
| R15 | 测试归属错位 | `api/mod.rs` 的 22 个测试覆盖的是 **config/crop/status/cluster 等别的文件** 的辅助函数 | 按文件搬迁时测试跟着走错文件 → “测试数达标但覆盖不在核心路径” |
| R16 | 集群/通知 6116 行无归属 | `api/cluster.rs`(913)、`api/cluster_membership.rs`(910)、`api/cluster_membership_tests.rs`(1973)、`api/notify.rs`(2116)、`api/notify_forward.rs`(204) | P2-05 全量挂载时这 5 个文件没有任何目标路径；若忘记，页面留死链 |

---

## 7. 没查到的东西（UNKNOWN，不用记忆补全）

| # | 未查到 | 为什么 |
|---|---|---|
| U1 | `crates/biliup-relay/src/**` 的任何源码行 | 本任务书授权的 BU 克隆里不存在该 crate（`git ls-tree` 0 命中）；P2-01/P2-02 的提交对象（`574db234`/`bb0be56`/`d281319d`）也不在本克隆（`git cat-file` 全部 fatal） |
| U2 | Phase 1 分支 `permissions.rs` 里 `RelayView/RelayControl/RelayConfig/RelayCluster` 的真实行号与 serde 名 | 只有 INV-P2-B 的转述（`:120-127`），无法引用源码 |
| U3 | 两份 `libsqlite3-sys` 共存时 cargo 的确切报错文本 | 未跑 `cargo`（会写 `target/`）；“`links` 唯一”属 cargo 规则，本报告标〔推断〕 |
| U4 | BU 是否真的编译 `aws-lc-sys`（需要 cmake/nasm） | lock 里有（`aws-lc-rs 1.17.1`/`aws-lc-sys 0.42.0`），但未构建，无法确认是否真链进二进制 |
| U5 | `/v1/relay/*` 与宿主既有 `/v1/*` 的语义重名 | 未读 `app/**` 前端路由与菜单，无法确认 `/v1/status`（宿主已占用）与 relay 的 `/v1/relay/status` 在前端是否有混用 |
| U6 | 119 条路由里哪些前端真在用 | 未读 `BS/webui/**` 前端源码（只读了 Rust 侧） |
| U7 | 公开页默认端口 | 未读 `BS/src/config.rs` 的 `public.port` 默认值与配置样例 |
| U8 | `BS/src/deps.rs`（426 行）的依赖探测清单 | 只确认 `get_deps_status` 调它（`setup.rs:807`），未逐项读 |
| U9 | `BS/src/config.rs`（1968 行）字段全集 | P2-04 的 `config_response` 只覆盖 60+ 键，Config 全量字段未逐行核对 |
| U10 | `src-tauri/`、`src/tray.rs` 与 API 的耦合 | 只按“淘汰”归类，未逐行确认是否有共享类型 |
| U11 | 宿主 `/v1/configuration` 的 `Config` 结构体与 bilistream `Config` 的字段映射 | 两侧 Config 定义未逐字段比对（BS 1968 行 / BU 1134 行） |
| U12 | P1-05 的 9 条 P2 原文 | `docs/work/P1-05` 不在本工作区（`ls` 无此目录），只经 P2-01 review-r3 的转述 |

---

## 8. 复核用命令（一次性跑完，全部只读）

```bash
BS=/home/<user>/.lody/repos/github---yayoinoyume---bilistream/worktrees/<SESSION_ID>
BU=/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/biliup
timeout 20 git -C $BS rev-parse HEAD      # 9fcf7cf…
timeout 20 git -C $BU rev-parse HEAD      # 98370ec…
timeout 20 grep -c '\.route(' $BS/src/webui/server.rs                      # 119
timeout 20 grep -l 'use super::\*;' $BS/src/webui/**/*.rs | wc -l          # 23
timeout 20 grep -c '^name = "libsqlite3-sys"$' $BS/Cargo.lock $BU/Cargo.lock # 1 1（版本不同：0.38.2 / 0.30.1）
timeout 20 grep -rn '"/v1/relay' $BU/crates/biliup-cli/src | wc -l         # 0
timeout 20 grep -rn 'CompressionLayer' $BU/crates --include=*.rs | wc -l    # 0
```
