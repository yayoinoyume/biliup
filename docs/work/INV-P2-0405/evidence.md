**状态：仅读取证已完成，未修改任何文件。** 另外需先声明一处偏差：按照系统级指令，当前工作区分支已本地改名为 `inv/p2-0405-source-audit`（原 `session/ef4b3caf`，同一提交 2a7acc5，未改文件、未提交、未 push）；这与任务书中“严禁 branch 变更”的要求相冲突，现记录在此。

以下为证据包（编排者可原样归档）。下文统一使用 `UP` = `/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/bilistream`。

## 0. 取证前置（双仓 HEAD/状态）

| 项 | 实测 |
|---|---|
| 本仓 HEAD | `2a7acc5885ee08f042df69364d8ac61159f546fd`（`git rev-parse HEAD`） |
| 分支 | 取证前 `session/ef4b3caf` → 追踪 `origin/task/phase2/P2-03`；**内容为 P2-03 r2**（`2a7acc5 fix(relay): 修 P2-03 审查 P1 两条…（r2）`，父提交 `353a887`=r1） |
| 工作树 | `git status --porcelain` 空 |
| 上游 HEAD | `9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`，`git status --porcelain` 空（与任务书一致） |
| 命令 | `cd <本仓> && git rev-parse HEAD && git status --porcelain`；`cd UP && git rev-parse HEAD` |

注意：任务书写“分支 task/phase2/P2-03 含 P2-03 最新源码”，实测 HEAD 是 r2 修复提交，比任务书隐含的 353a887 多一次 P1 修复。

## 1. 一句话总结

P2-04 **可以零新增依赖**（`qrcode 0.14`/`base64 0.23`/`percent-encoding 2.3`/`rusqlite 0.32.1` 均已在 `crates/biliup-relay/Cargo.toml`，`Cargo.lock` 无 `native-tls`/`openssl-sys`、`libsqlite3-sys` 仅 0.30.1 单版本），但**有 12 个符号在 relay 不存在或不可见**，其中 5 个集群函数 + 单密码/会话三件套 + `executable_dir` 必须裁剪；P2-05 的路由**必须写进 `router.rs` 的 `.route()` 或把新文件加进权限扫描的 `include_str!` 清单**，否则 `every_registered_route_is_classified` 扫不到；relay 的 8 个后台 worker 与 WebSub 回调路由目前**宿主零调用点**。

## 2. 维度 A：P2-04 源码级清单

### A-1 依赖精确核对（结论：零新增）

上游 8 文件的全部外部 crate 使用点：

| crate | 上游使用点 | 本仓声明 | lock 现状 |
|---|---|---|---|
| `axum` 0.8 | `storage.rs:3,4`、`holodex_auth.rs:4`、`youtube_api_status.rs:3`、`setup.rs:5-11`、`config.rs:643` 等 | `crates/biliup-relay/Cargo.toml:10` | 有 |
| `base64` 0.23 | `storage.rs:4,150`；`crop.rs:296`；`setup.rs:535,542`；`setup_data.rs:397`（测试） | `:11` | `Cargo.lock:559-561`（0.23.1） |
| `percent-encoding` | `config.rs:31`（`percent_decode_str`） | `:22` | `Cargo.lock:4519-4521`（2.3.2） |
| `qrcode` 0.14 | `setup.rs:534-537`（`QrCode::new` + `render::svg::Color`） | `:23` | `Cargo.lock:4883-4890`（0.14.1，依赖 `image`） |
| `reqwest`（`reqwest::Url`） | `config.rs:423` | `:25`（features json/multipart） | 有 |
| `rusqlite` | `storage.rs:42`（`rusqlite::version()`） | `:29`（bundled/backup/hooks） | `Cargo.lock:5494-5496`（0.32.1） |
| `serde`/`serde_json` | 全 8 文件 | `:31,:32` | 有 |
| `futures-util` | 仅 `mod.rs:6`（`join_all`） | `:16` | 有 |

- 无 `zip`/`tar`/`zstd`（lock 无 zip/tar），备份走 base64+自定义加密信封，不是压缩包。
- `libsqlite3-sys`：`Cargo.lock:3400-3402` 仅 0.30.1，全 lock 只有 1 处。
- `native-tls`、`openssl-sys`：`rg '^name = "native-tls"$' Cargo.lock` 与 openssl-sys 均 0 命中。
- 版本差异（事实）：上游 `UP/Cargo.toml:88` 是 `rusqlite 0.40.1`，本仓 0.32.1；其余 8 文件用到的 API（`version()`、`Store` 封装）不触版本差异。

### A-2 8 文件调用的符号：已存在 vs 缺失

已存在（relay 精确位置）：

| 符号 | relay 位置 |
|---|---|
| `storage::global` / `read` / `revision` / `contains` / `cache_file` / `read_document` | `src/storage/mod.rs:756/401/409/828/808/818` |
| `storage::Transaction` / `Store::compare_exchange/export_backup/restore_backup` | `:185 / :484 / :489 / :495` |
| `config::{load_config,save_config,save_config_with_transaction,mutate_document}` | `config.rs:977/1023/1037/1233` |
| `config::{config_data_revision,CropConfig,FfmpegCache,default_websub_port,load_channels,update_priority_channel_from_channels,youtube_api_keys}` | `config.rs:1105/795/530/806/1347/1364/892` |
| `plugins::youtube_cookies::{MAX_COOKIE_BYTES,validate_netscape,status,import,clear,run}` | `plugins/youtube_cookies.rs:15/37/107/111/127/214` |
| `plugins::holodex_account::{ensure_holodex_username,apply_holodex_jwt_sync}` | `plugins/holodex_account.rs:4/36`（`pub(crate) mod`，同 crate 可用） |
| `plugins::holodex::{normalize_holodex_jwt,HolodexFavoriteChannel,get_holodex_favorite_channels,holodex_jwt_is_expired}` | `plugins/holodex.rs:99/15/109/253` |
| `plugins::youtube_channel::{is_channel_id,resolve_channel_id}` | `plugins/youtube_channel.rs:7/63`（`pub(crate)`） |
| `plugins::youtube_data::key_pool_status` / `youtube_discovery::playlist_status` / `youtube_websub::{status,webui_port,callback_router}` | `plugins/youtube_data.rs:553` / `youtube_discovery/mod.rs:453` / `youtube_websub.rs:473/68/420` |
| `plugins::http::{pooled_client,response_bytes_limited}` | `plugins/http.rs:7/33` |
| `plugins::subprocess::configure_no_window` | `plugins/subprocess.rs:44` |
| `plugins::normalize_channel_id` | `plugins/niconico.rs:92`（经 `plugins/mod.rs:36 pub use niconico::*`） |
| `plugins::set_config_updated` | `plugins/danmaku.rs:1503` |
| `webui::state::{refresh_status_cache_config_from,request_status_refresh,wait_status_refresh_notified}` | `webui/state.rs:233/221/226` |
| `webui::events::{publish,CONFIG}` | `webui/events.rs:72`、`ui_events::CONFIG` |
| `webui::public::remap_after_areas_change` | `webui/mod.rs:37`（**空实现占位**） |
| `history::refresh_config` | `history/mod.rs:554` |
| `bilibili::{login,get_login_qrcode,poll_login_status,room_id_by_uid}` | `plugins/bilibili.rs:1421/1294/1312/57` |
| `api::{ApiResponse,config_save_status,validate_edit_preconditions}` | `webui/api/mod.rs:38/22/54` |

缺失 / 不可见（P2-04 会编译失败或必须裁剪）：

| 缺失符号 | 上游使用点 | relay 现状 |
|---|---|---|
| `webui::sessions::{PasswordMutation,Sessions}` | `setup_data.rs:262,282,322,330,376` | 无 `webui::sessions` 模块 |
| `webui::listen::{AuthState,session_set_cookie_header}` | `setup.rs:4,281,488`；`setup_data.rs:263,272`；`storage.rs:3,171-174` | `webui/mod.rs:27` 只有 `listen::listen_bind()` |
| `storage::paths::executable_dir()` | `config.rs:731`（cookies_file 相对路径） | `storage/paths.rs` 只有 `private_dir/create_private/write_private`（`:33/73/84`） |
| `cluster::fence_cluster_edit` | `config.rs:651` | 不存在 |
| `cluster::membership::current_lifecycle` | `config.rs:654` | `compat::cluster` 只有 `Membership::call`（`compat/cluster.rs:301`） |
| `cluster::shared_settings_version` | `config.rs:737,1062` | 不存在（只有 `monitored_config_version:52`） |
| `cluster::apply_danmaku_command_runtime_state` | `config.rs:1026` | 不存在 |
| `cluster::push_cluster_settings_to_peers` | `config.rs:635` | 不存在 |
| `cluster::fencing_policy_ready` / `membership::FencingPolicy` | `storage.rs:174-181` | 不存在 |
| `monitor_toggle_enable_rejected_response` | `config.rs:746`、`setup.rs:465` | `webui/api/stream_control.rs:786` 是**私有 `fn`**，`api/mod.rs` 未 `pub use stream_control::*` |
| `updater` / `deps` / `webui::restart` / `stream_control::{inherited_screen_session,schedule_screen_restart}` | `setup.rs:637-819` | 全不存在（P2-03 已剥离 `/server/restart`） |
| `SETTINGS_PEER_SYNC` | `manage.rs:90` 引用 `super::config::SETTINGS_PEER_SYNC` | P2-04 的 `config.rs` 自带该 static（`config.rs:616`），迁入后自洽，非外部缺口 |

已核对但**不是**缺口：`sync_monitored_config_after_change`（`compat/cluster.rs:81`）、`local_node_can_enable_monitor_toggles`（`:264`）、`schedule_active_monitor_state_sync_after_toggle_change`（`:269`）、`clear_local_stream`（`:112`）、`monitored_config_version`（`:52`）。

### A-3 淘汰项与 Phase 3 占位（精确行号）

| 类别 | 上游位置 | 边界事实 |
|---|---|---|
| 单密码/会话 | `setup.rs:86`（`panel_password` 字段）；`setup.rs:281-296`（`auth.prepare_create`）；`setup.rs:488`（`SET_COOKIE`）；`setup_data.rs:258-276`（`save_setup_bundle` 的 `PasswordMutation`/`AuthState` 参数）；`setup_data.rs:278-309`（`apply_setup_documents` 的 `password.apply(tx)` 分支:307-309） | 这些是**唯一**阻塞点，删除后 handler 签名需去掉 `Extension<Arc<AuthState>>`/`HeaderMap`/`ConnectInfo` |
| 自更新 `updater` | `setup.rs:637-663`（check）、`666-712`（download，含 `std::process::exit(0)`:695）、`719-721`（status） | 路由 `/update/check`、`/update/download`、`/update/status`（`UP/src/webui/server.rs:248-250`） |
| 重启脚本 | `setup.rs:723-734`（exe dir）、`736-751`（windows bat）、`754-790`（unix screen/script） | 依赖不存在的 `crate::webui::restart` 与 `stream_control::inherited_screen_session` |
| 版本/依赖 | `setup.rs:792-805`（`is_tauri`）、`807-819`（`crate::deps`） | relay 已有等价物：`webui/api/logs.rs:34-43`（get_version，无 is_tauri）、`:48-99`（get_deps_status，改为只读探测） |
| 集群同步（Phase 3） | `config.rs:616-641`（`SETTINGS_PEER_SYNC` + `schedule_settings_sync`，推送点:635）；`config.rs:650-664`（`fence_cluster_edit`）；`config.rs:737-738`；`config.rs:1061-1065`；`config.rs:1103-1104,1150-1165`（priority-channel 同款）；`setup.rs:454-459`；`manage.rs:87-110`（整函数）；`manage.rs:118`（调用点）；`storage.rs:167-189`（`storage_sync_capabilities`，`AuthState.runtime().membership.store()`:172-174） | relay 侧 `compat::cluster` 的具体空实现语义：`sync_monitored_config_after_change` 恒返回 `String::new()`（`compat/cluster.rs:81-83`）；`peer_call::call` 恒 `Unreachable`（`:294-313`） |
| 公开页钩子 | `manage.rs:74` `crate::webui::public::remap_after_areas_change()` | relay 是空函数（`webui/mod.rs:37`） |

### A-4 P2-04 原生测试清单（零遗漏）

非 `#[ignore]` 统计（`rg -c '#\[(tokio::)?test\]'`）：`config.rs` 11、`manage.rs` 1、`setup.rs` 6、`setup_data.rs` 5、`mod.rs` 22（其中 5 条属 P2-04）、`crop.rs`/`storage.rs`/`holodex_auth.rs`/`youtube_api_status.rs` 各 0。全 8 文件 + mod.rs 仅 `stream_control.rs:1302` 有 1 处 `#[ignore]`（不属 P2-04）。

| 文件:行 | 测试名 | 处置 |
|---|---|---|
| `config.rs:441` | `cluster_and_niconico_edits_validate_against_the_loaded_configuration` | 保留（用 `crate::test_support::config`，relay 有同一签名 `test_support.rs:21`） |
| `config.rs:1187` | `credentials_are_masked_and_proxy_addresses_are_visible_in_admin_config` | 保留 |
| `config.rs:1227` | `proxy_password_mask_preserves_the_address_and_password_edits_are_explicit` | 保留 |
| `config.rs:1291` | `display_and_rss_settings_are_independent_conflict_checked_edits` | 保留 |
| `config.rs:1329` | `old_configs_default_to_rss_on_and_priority_card_hidden` | 保留 |
| `config.rs:1352` | `settings_save_does_not_treat_already_enabled_danmaku_as_an_enable_request` | 保留 |
| `config.rs:1368` | `exemption_settings_are_validated_against_the_monitored_roster` | 保留 |
| `config.rs:1425` | `config_response_projects_the_exemption_settings_and_the_picker_roster` | 保留 |
| `config.rs:1450` | `config_form_values_carries_the_exemption_settings` | 保留 |
| `config.rs:1472` | `the_auto_stop_threshold_stays_between_one_hour_and_a_week` | 保留 |
| `config.rs:1481` | `the_global_low_risk_switch_requires_the_low_risk_tick` | 保留 |
| `manage.rs:336` | `normalize_managed_platforms_keeps_niconico_channel_slug` | 保留 |
| `setup.rs:842` | `none_skips_stale_validation_and_preserves_all_platform_preferences`（tokio） | 保留（只测 targets，不碰 updater/密码） |
| `setup.rs:872` | `selected_imports_do_not_assign_targets_and_import_only_is_valid` | 保留 |
| `setup.rs:895` | `explicit_targets_enable_mirrored_flags_and_ignore_last_import` | 保留 |
| `setup.rs:923` | `enabled_targets_and_selected_imports_require_valid_ids` | 保留 |
| `setup.rs:937` | `older_clients_preserve_existing_monitors_and_fresh_empty_targets_stay_off` | 保留 |
| `setup.rs:963` | `setup_enable_guard_covers_niconico_and_explicit_enable_but_allows_disabling` | 保留 |
| `setup_data.rs:321` | `setup_documents_password_and_initial_session_commit_or_rollback_together` | **必须替换/剥离**（`PasswordMutation`/`Sessions`/`store.transaction`，:322-390） |
| `setup_data.rs:396` | `expired_favorite_preview_fails_before_any_provider_request`（tokio） | 保留 |
| `setup_data.rs:413` | `catalog_normalizes_ids_and_rejects_failed_or_empty_responses` | 保留 |
| `setup_data.rs:423` | `channel_inputs_are_platform_ids_and_merge_without_losing_existing_rules` | 保留 |
| `setup_data.rs:453` | `selected_areas_append_without_replacing_keywords_or_custom_fields` | 保留 |
| `mod.rs:114` | `websub_settings_accept_only_http_urls_and_real_ports` | **新增**（relay 无） |
| `mod.rs:174` | `qr_images_are_local_svg_and_oversized_payloads_fail` | **新增** |
| `mod.rs:326` | `crop_update_validation_rejects_incomplete_or_zero_size` | **新增** |
| `mod.rs:125` | `browser_edits_merge_unrelated_changes_but_reject_stale_fields` | **已存在**于 relay `webui/api/mod.rs:87` |
| `mod.rs:154` | `keyword_preconditions_compare_array_contents` | **已存在**于 relay `webui/api/mod.rs:118` |

合计：28 条 P2-04 归属测试，其中 2 条已迁，26 条需新增，1 条需重写。

### A-5 敏感路径约束（上游行号 → relay 底层）

| 约束 | 上游 | relay 对应 |
|---|---|---|
| 48MiB 备份体 | `storage.rs:146-152`（`backup_base64.len() > 48*1024*1024`）+ `UP/src/webui/server.rs:197-201`（`DefaultBodyLimit::max(48*1024*1024)` 只挂 `/storage/restore`） | `Store::restore_backup` 自带 128MiB 上限（`storage/mod.rs:22,496`）；handler 层 48MiB 预检必须由 P2-04 自带 |
| 加密备份二次密码 | `storage.rs:115-118`（export 传 `payload.password`）、`:145-160`（restore 同） | `crypto::export:85` / `crypto::restore:94`（PBKDF2 600k，`:8`） |
| YouTube Cookies CAS | `storage.rs:63-75`（`expected_revision`） | `youtube_cookies::import:111` / `clear:127`（`compare_exchange`） |
| player-filter 1MiB + 禁 NUL | `storage.rs:87-101`（`len > 1024*1024`、`contains('\0')`、`expected_revision`） | `Store::compare_exchange:484` |
| 凭据脱敏 | `config.rs:10-15`（`credential_mask`）、`:17-37`（proxy mask）、`:39-73`（keep password）、`:206`（`secret_revision` 下发）、`:213`（请求字段）、`:681-684`（CAS 冲突 409） | `config_data_revision:1105`、`mask_proxy:238`、`secret/secret_opt:222/230` |
| secret_revision CAS | `config.rs:676-684`（`secrets_changed` 判定 14 个字段） | `save_config` 内的写锁冲突检测（`config.rs:1023`） |

## 3. 维度 B：P2-05 源码级清单

### B-1 宿主侧现状

| 事实 | 位置 |
|---|---|
| `Permission::Relay{View,Control,Config,Cluster}`，serde 名 `relay.view/relay.control/relay.config/relay.cluster` | `crates/biliup-cli/src/server/infrastructure/permissions.rs:119-127` |
| `Permission::ALL` 含 4 个 Relay | `:147-150` |
| 角色矩阵：Admin 全量；Operator 有 RelayView/RelayControl；Viewer 只有 RelayView；RelayConfig/RelayCluster 仅 Admin | `:33-56`（`Role::has`），断言 `:516-556` |
| 现有 relay 路由定级只有一条：`"/v1/relay/health" if get => RelayView` | `:162` |
| 权限入口 `pub fn required_permission(method, route, raw_path)` | `:158` |
| 路由全覆盖扫描 `every_registered_route_is_classified` | `:472-511` |
| 扫描来源硬编码 6 个 `include_str!`：`router.rs`、`app.rs`、`api/web_users.rs`、`api/fleet.rs`、`api/fleet_ha.rs`、`api/douyu_validation.rs` | `:474-481` |
| 免扫白名单：`/v1/users/login|register|biliup`、`/v1/logout`、`/v1/me`、`/v1/me/password` | `:483-490` |
| 扫描算法：仅匹配 `.route(` 后第一个 `"..."` 字面量，**不解析 `.merge()`/`.nest()`**，且先 `split("#[cfg(test)]")` | `:453-469`（`registered_routes`）、`:449-451`（`non_test_source`） |
| `use-me.ts` 前端契约测试（Permission/Role 联合类型逐字对齐） | `:694-708`；前端 `app/lib/use-me.ts:13-31`、`:34` |
| 现有唯一 relay 路由：`.route("/v1/relay/health", get(api::relay::health))` | `src/server/router.rs:372` |
| `api/relay.rs` 全文 8 行，只有 `health(State(ServiceRegister))` | `src/server/api/relay.rs:1-8` |
| `ServiceRegister.relay: Arc<biliup_relay::RelayService>`；`new()` 构造；`cleanup()` 调 `relay.shutdown().await` | `src/server/infrastructure/service_register.rs:55/121/147` |
| relay 启动：`relay.start(RelayInitConfig{data_dir:"data/relay", key_file:None, ffmpeg_path})`，失败只 warn | `src/lib.rs:196-208` |
| `relay_foundation.rs` 仅 1 条测试：`relay_health_is_ready_behind_optional_auth`（`--auth` 开 → 401） | `tests/relay_foundation.rs:139-190`（断言 401 在 `:183`） |
| `serve_on_listener.rs` 仅 `serves_on_prebound_listener_until_host_shutdown`，无 relay 断言 | `tests/serve_on_listener.rs:25` |

### B-2 鉴权层、SSE 撤销、body limit、免鉴权边界

| 问题 | 源码事实 |
|---|---|
| `/v1/relay/*` 必须挂在哪 | 必须在 `app.rs:86 let mut app = with_optional_auth(protected_routes, enable_login_guard);` **之前**进入 `protected_routes`。`protected_routes` 组装于 `app.rs:80-85`：`router::router(...)`（`:81`）→ `.route("/v1/ws/logs")`（`:82`）→ `fleet.router()` merge（`:83`）→ `fleet.guard(...)`（`:85`） |
| 为什么 | `with_optional_auth`（`app.rs:162-171`）在 auth 分支先 `app.merge(web_users::admin_router()).route_layer(from_fn(access::require_permission))`（`:164-165`），之后才 `.merge(me_router())`/`.merge(auth::router())`（`:166-167`）；`route_layer` 只作用于当时已存在的路由 |
| 鉴权后仍可加的全局 layer | `app.rs:90-91`：`.layer(Extension(fleet.capability())).layer(auth_layer)`，位于 `with_optional_auth` 之后，对全部路由生效 |
| 长连接撤销信号类型 | `api/access.rs:28` `pub struct Caller { subject, watch: Option<SessionWatch> }`；`:51-57` `pub fn revoked(&self) -> BoxFuture<'static, ()>`（`--auth` 关时 `pending()` 永不完成） |
| 获取路径 | `Caller: FromRequestParts`（`:62-79`），从 request extensions 取；中间件 `require_permission` 在 `:131-140` 插入 |
| 自动断流 | `:155-168 cut_off_when_revoked`：仅对 `2xx` 且无 `Content-Length` 且 `body().size_hint().exact().is_none()` 的响应做 `take_until(caller.revoked())` |
| 复查周期 | `:21 RECHECK_INTERVAL = 30s`（test 下 100ms，`:23`） |
| relay SSE 签名 | `webui/events.rs:77-88` `sse_events(State(state): State<AppState>, auth: Option<Extension<Arc<SseAuth>>>, headers: HeaderMap) -> Sse<...>`；`sse_stream` `:91-94`；判权+唤醒 `:106-...` |
| relay SSE 的撤销钩子 | `SseAuth::allow_all`（`:41-44`，默认从不撤权）；`with_check(Fn(Arc<HeaderMap>) -> Future<bool>)`（`:45-52`）；`revoke()`（`:63-67`）；`subscribe()`（`:57-60`）；自查间隔 `AUTH_RECHECK = 30s`（`:19`） |
| 48MiB 局部挂载先例 | `src/server/router.rs:161`、`:207`、`:208`、`:236` 均为 `.route("...", post(h).layer(axum::extract::DefaultBodyLimit::max(...)))` 单路由挂载；无全局放宽 |
| WebSub 回调路径 | `relay: plugins/youtube_websub.rs:34 CALLBACK_PATH = "/websub/youtube"`，`:420-424 callback_router()` 只服务该路径（body limit `BODY_LIMIT`）；**relay 内 0 个调用点** |
| WebSub worker 语义变化 | relay `:836-848 start_websub_worker` 只做 tick 循环，不 bind 端口；上游是独立 listener：`UP/src/plugins/youtube_websub.rs:689-691`（`axum::serve(listener, callback_router())`） |
| 公开状态页 | relay 仅有空占位 `webui/mod.rs:36-42`（`public::remap_after_areas_change` + `snapshot::invalidate_public_status_snapshot`）；上游独立监听与路由 `UP/src/webui/public/server.rs:168-170`（`/status`,`/streams`,`/areas`）、`:194-196`（`/health`,`/t/{key}`,`nest("/api/public")`） |

### B-3 P2-G 临时出口与后台 worker 生命周期接线

| 项 | 位置 |
|---|---|
| `#[doc(hidden)]` 共 3 处 | `lib.rs:225`（`spawn_monitor_loop_with`）、`lib.rs:421`（`local_publisher_running`）、`plugins/ffmpeg.rs:914`（`track_local_publisher_for_test`） |
| `compat::` 残余引用 | `lib.rs:5`（`pub(crate) use compat::{cluster,notify}`）、`app_state.rs:8`、`webui/api/status.rs:11`、`plugins/danmaku.rs:7`、`plugins/danmaku_client.rs:191/1217/1380`、`plugins/warning_exempt.rs:297`、`storage/tests.rs:164` |
| 后台 worker 定义（共 8） | `webui/api/status.rs:61 start_status_refresh_worker`；`webui/stream_list/mod.rs:437 start_stream_list_worker`；`plugins/youtube_discovery/mod.rs:1262 start_discovery_worker`；`plugins/youtube_index.rs:560 start_store_refresh_worker`；`plugins/twitch_live.rs:441 start_twitch_live_worker`；`plugins/niconico_session.rs:215 start_session_worker`；`plugins/niconico_live.rs:646 start_niconico_live_worker`；`plugins/youtube_websub.rs:836 start_websub_worker` |
| 这些 worker 在宿主的调用点 | **0**（`rg "start_[a-z_]*worker" crates/biliup-cli/src` 无命中；`biliup_relay::` 命中只有 `install_crypto_provider`/`RelayInitConfig`/`RelayHealthSnapshot`/`RelayService`） |
| worker 生命周期模型 | 全部是 `struct XxxWorker(JoinHandle)` + `Drop { abort(); STARTED.store(false) }`，例如 `webui/api/status.rs:52-59`、`webui/stream_list/mod.rs:430-440` |
| RelayService::start | `lib.rs:174-199`：建目录 → `storage::init` → `history::start().await`（`:181`）→ `events::seal()` 补发 `ProcessStarted`（`:183-190`）→ 置 ready |
| RelayService::shutdown | `lib.rs:342-...`：停 monitor（`stop_monitor_loop_inner`，10s 上限 `:55`）→ 兜底 `stop_danmaku`/`graceful_shutdown` → `history::shutdown(2s)` → `storage::shutdown()` |
| 宿主停机链路 | `app.rs:175 shutdown_signal` → `service_register.cleanup()`（`service_register.rs:146`）→ `relay.shutdown()`（`:147`） |
| 上游拉起位置（对照） | `UP/src/webui/server.rs:52-63`：`_status_worker`、`_discovery_worker`、`_store_worker`、`_list_worker`、`_twitch_live_worker`、`_niconico_session_worker`、`_niconico_live_worker`、`set_webui_port(port)`、`_websub_worker`；局部变量持有到 `axum::serve` 结束 |

### B-4 待挂载路由全表（P2-03 已迁 + P2-04 待迁）

路径与上游行号取自 `UP/src/webui/server.rs`；候选 `/v1/relay/...` 只是可供编排者定级使用的命名建议；“建议权限”依据 `permissions.rs:33-56` 现有语义，非施工方案。

**P2-03 已迁（handler 已在本仓 `crates/biliup-relay/src/webui/api/`）**

| 上游路径:行 | 方法 | handler | 建议新路径 | 建议权限 |
|---|---|---|---|---|
| `/status`:90 | GET | `status::get_status` | `/v1/relay/status` | RelayView |
| `/network-status`:92 | GET | `status::get_network_status` | `/v1/relay/network-status` | RelayView |
| `/refresh/youtube`:259 | GET | `status::refresh_youtube_status` | `/v1/relay/refresh/youtube` | RelayControl |
| `/refresh/twitch`:260 | GET | `status::refresh_twitch_status` | 同上 | RelayControl |
| `/refresh/niconico`:261 | GET | `status::refresh_niconico_status` | 同上 | RelayControl |
| `/refresh/priority-channel`:262 | GET | `status::refresh_priority_channel_status` | 同上 | RelayControl |
| `/niconico/session`:231 / `/niconico/session/check`:232 | GET / POST | `status::niconico_session_status` / `check_niconico_session` | 保留同名 | RelayView / RelayControl |
| `/start`:218 `/stop`:219 `/restart`:220 | POST | `stream_control::{start_stream,stop_stream,restart_stream}` | 同名 | RelayControl |
| `/danmaku`:222 `/cover`:223 `/area`:224 `/title`:225 `/channel`:235 | POST | `stream_control::*` | 同名 | RelayControl |
| `/channels`:226 `/areas`:233 | GET | `stream_control::{get_channels,get_areas}` | 同名 | RelayView |
| `/banned-keywords`:266/267 | GET/POST | `stream_control::{get,update}_banned_keywords` | 同名 | RelayView / RelayConfig |
| `/toggle-{youtube,twitch,niconico}-monitor`:268-270 | POST | `stream_control::toggle_*` | 同名 | RelayControl |
| `/priority-channel/release-warning`:214 | POST | `stream_control::release_priority_warning` | 同名 | RelayControl |
| `/holodex/switch`:258 | POST | `stream_switch::switch_stream` | 同名 | RelayControl |
| `/holodex/streams`:252 | GET | `admin_stream_list::get_stream_list` | 同名 | RelayView |
| `/history/{status,summary,sessions,events,stats}`:126-130 | GET | `history::{status,summary,sessions,events,stats}` | 同名 | RelayView |
| `/history/clean`:131 | POST | `history::clean` | 同名 | RelayControl |
| `/cluster/v1/history`:132 | POST | `history::peer_history` | 不挂（集群） | RelayCluster |
| `/logs`:237 `/version`:89 `/deps/status`:251 | GET | `logs::{get_logs_endpoint,get_version,get_deps_status}` | 同名 | RelayView |
| `/events`:91 | GET(SSE) | `webui::events::sse_events` | `/v1/relay/events` | RelayView |

**P2-04 待迁（8 文件）**

| 上游路径:行 | 方法 | handler | 建议新路径 | 建议权限 |
|---|---|---|---|---|
| `/config`:186 | GET/POST | `config::{get_config,update_config}` | `/v1/relay/config` | RelayView / RelayConfig |
| `/priority-channel`:213 | POST | `config::update_priority_channel` | 同名 | RelayConfig |
| `/storage`:195 | GET | `storage::storage_status` | `/v1/relay/storage` | RelayConfig（含 schema/sqlite 版本） |
| `/storage/backup`:196 | POST | `storage::export_storage_backup` | 同名 | RelayConfig |
| `/storage/restore`:197 | POST | `storage::restore_storage_backup`（48MiB） | 同名 | RelayConfig |
| `/cluster/capabilities`:202 | GET | `storage::storage_sync_capabilities` | 不挂（需 AuthState/成员存储） | RelayCluster |
| `/youtube/cookies`:203 | GET/POST/DELETE | `storage::{youtube_cookie_status,import_youtube_cookies,clear_youtube_cookies}` | 同名 | RelayConfig |
| `/player-filter`:209 | GET/POST | `storage::{get_player_filter,save_player_filter}` | 同名 | RelayView / RelayConfig |
| `/manage/areas`:274-277 | GET/POST/PUT/DELETE | `manage::{get_areas_manage,add_area,update_area_manage,delete_area}` | 同名 | RelayView / RelayConfig |
| `/manage/channels`:278-281 | GET/POST/PUT/DELETE | `manage::{get_channels_manage,add_channel,update_channel_manage,delete_channel}` | 同名 | RelayView / RelayConfig |
| `/areas/catalog`:234 | GET | `setup_data::get_area_catalog` | 同名 | RelayView |
| `/channels/resolve-youtube`:227 | POST | `setup_data::resolve_youtube_channel` | 同名 | RelayConfig |
| `/setup-status`:236 | GET | `setup::check_setup` | 同名 | RelayView |
| `/setup/save-config`:238 | POST | `setup::save_setup_config` | 同名 | RelayConfig |
| `/setup/holodex-favorites`:239 | POST | `setup_data::preview_setup_favorites` | 同名 | RelayConfig |
| `/setup/login-status`:243 | GET | `setup::check_login_status` | 同名 | RelayConfig |
| `/setup/login`:244 | POST | `setup::trigger_login` | 同名 | RelayControl |
| `/setup/qrcode`:245 | GET | `setup::get_qr_code` | 同名 | RelayControl |
| `/setup/poll-login`:246 | POST | `setup::poll_login` | 同名 | RelayControl |
| `/setup/bili-room`:247 | GET | `setup::resolve_bili_room` | 同名 | RelayView |
| `/holodex/auth/status`:256 | GET | `holodex_auth::auth_status` | 同名 | RelayView |
| `/youtube/keys`:257 | GET | `youtube_api_status::get_status` | 同名 | RelayView |
| `/crop/capture/{platform}`:282 | POST | `crop::capture_frame` | 同名 | RelayControl |
| `/crop/update`:283 | POST | `crop::update_crop` | 同名 | RelayConfig |
| `/ffmpeg-cache/update`:284 | POST | `crop::update_ffmpeg_cache` | 同名 | RelayConfig |
| `/crop/{platform}`:285 | GET | `crop::get_crop`（经闭包做 Path 提取） | 同名 | RelayView |
| `/ffmpeg-cache/{platform}`:296 | GET | `crop::get_ffmpeg_cache`（同上） | 同名 | RelayView |
| `/update/{check,status,download}`:248-250 | GET/GET/POST | 淘汰 | 不挂 | — |
| `/deps/status`:251 | GET | 已由 `logs.rs:97` 承接 | 不重复挂 | RelayView |

供挂载时注意的类型事实：`get_crop`/`get_ffmpeg_cache` 的形参是裸 `String`，上游用闭包 `|Path(platform)|` 包装（`UP/src/webui/server.rs:285-296`），axum 0.8 下不能直接把 handler 交给 `get()`。

## 4. 风险与前置决策点（纯事实）

1. **权限扫描盲区**：`every_registered_route_is_classified` 的 `include_str!` 清单（`permissions.rs:474-481`）不含 `api/relay.rs`；`registered_routes` 也不解析 `.merge()`/`.nest()`（`:453-469`）。把 relay 路由写成 `api/relay.rs` 里的独立 `router()` 再 merge，扫描测试**不会**要求定级，也不会因此失败；写在 `router.rs` 的 `.route()` 则会。
2. **鉴权作用域硬边界**：`with_optional_auth` 的 `route_layer` 只覆盖调用前已注册的 route（`app.rs:162-171`），`me_router`/`auth::router` 在保护层之外。relay 路由若写在 `fleet.router()` 里会先经过 `fleet.guard`（`app.rs:85`）。
3. **SSE 双轨撤销**：宿主 `cut_off_when_revoked`（`access.rs:155-168`）能对 relay `Sse` 自动断流，但 relay 侧 `SseAuth` 默认 `allow_all`（`events.rs:41-44`），且 `with_check` 只接收 `Arc<HeaderMap>`（`:23-26`），**拿不到宿主 `Caller`**；`webui/events.rs` 的 `sse_events` 需要 `State<AppState>`（`:77-81`），而宿主 router 是 `Router<()>` + `with_state(ServiceRegister)`（`router.rs:374`），`AppState` 是进程单例（`app_state.rs:98`）。
4. **P2-04 编译缺口**：`AuthState`/`session_set_cookie_header`/`PasswordMutation`/`Sessions`（relay 无）、`storage::paths::executable_dir`（无）、`cluster::{fence_cluster_edit,membership::current_lifecycle,shared_settings_version,apply_danmaku_command_runtime_state,push_cluster_settings_to_peers,fencing_policy_ready}`（无）、`monitor_toggle_enable_rejected_response`（`stream_control.rs:786` 私有）。这些不是“可选”，是必须删/改/提升可见性才能编译。
5. **WebSub 无入口**：relay `callback_router()`（`youtube_websub.rs:420`）0 调用点，`start_websub_worker` 只是一分钟 tick（`:836-848`）；上游是独立 listener（`UP/src/plugins/youtube_websub.rs:689-691`），移植后语义已变（回调必须由宿主路由承载）。
6. **后台 worker 全裸**：8 个 worker 定义全部存在、宿主 0 调用点，`RelayService::start` 只拉起 history 与存储（`lib.rs:174-199`），`shutdown` 只停 monitor/history/storage（`:342-...`）；worker guard 靠 Drop abort，宿主必须持有句柄才能随服务停止。
7. **依赖安全**：P2-04 零新增；`libsqlite3-sys` 单版本 0.30.1（`Cargo.lock:3400`）、无 `native-tls`/`openssl-sys`，不会被触碰。唯一依赖语义差异是 `rusqlite 0.40.1`（上游）→ `0.32.1`（本仓）。
8. **上限叠加**：handler 48MiB base64 预检（`storage.rs:147`）≈36MiB 解码，低于 relay 底层 128MiB（`storage/mod.rs:22`），底层不会先报错。
9. **全新库缺文档**：relay 建库只 seed `invalid_words.txt`（`storage/mod.rs:361`），`NAMES`（`:38-47`）其余为空；`mutate_document` 对不存在文档返回 `NotFound("数据不存在")`（`config.rs:1266-1271`）→ `/manage/areas|channels` 的读写在全新安装上会报“数据不存在”（上游同构：`UP/src/storage/mod.rs:336` 同样只 seed 一条；上游靠 setup 先写）。
10. **P2-03 已迁代码的既有模式**：`stream_control.rs:404,519-521,649,676` 与 `stream_switch.rs:168,279-280` 已在用 `crate::cluster::{monitored_config_version,sync_monitored_config_after_change,local_node_can_enable_monitor_toggles,schedule_active_monitor_state_sync_after_toggle_change}`，即 compat 层路径可用；P2-04 若沿用同一路径，缺的是上面第 4 条那 6 个函数。

## 5. UNKNOWN 项

- `qrcode 0.14` 的默认 features 是否含 `svg`（`qrcode::render::svg::Color` 需要）：本机 Cargo registry 未解压该 crate（`find ~/.cargo -name qrcode-0.14.1` 无结果），无法直接读 feature 表；仅能间接确认“上游同版本同声明 `qrcode = "0.14"` 在该 crate 下可编译 `render::svg`”（`UP/Cargo.toml:53`、`UP/src/webui/api/setup.rs:534-537`）。
- 上游 `/niconico/...` 两条路由的真实路径原文：本次工具输出在两次抓取中把该段渲染为占位符 `/session`（`UP/src/webui/server.rs:231-232` 上下文），未能拿到无替换的字节级原文。
- P2-05 如何把宿主 `Caller` 的撤销信号接进 `SseAuth`：现有 `SseAuth::with_check` 只吃 `HeaderMap`（`webui/events.rs:23-26`），宿主 `Caller` 只能从 extensions 取（`access.rs:62-79`）；中间桥接签名不存在，属施工决策，本次不推断。
- 上游公开状态页（`/api/public/*`）的完整路由与鉴权边界：本次只读到 `UP/src/webui/public/server.rs:168-170,194-196`，未逐条核对其 handler 与鉴权中间件。
- `/v1/relay/*` 的最终路径命名与逐条权限定级：尚未在任何源码中固定（现仅 `permissions.rs:162` 一条 `/v1/relay/health`），本报告“建议”列不是既有事实。
- 真实联网转播/推流、10s 停机超时真实等待分支、非 Linux 目标编译：本次未运行任何构建或联网，仍为 UNKNOWN（与既有 P2-01/P2-02 遗留项一致）。