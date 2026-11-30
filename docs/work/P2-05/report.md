状态：**P2-05 完成并已推送**（`task/phase2/P2-05` = `3121b7d`，冻结命令 exit=0）。

# P2-05 施工报告

## 1. 指纹与分支

| 项 | 值 |
|---|---|
| 分支 | `task/phase2/P2-05`（会话分支已改名；未碰 `master`） |
| `HEAD` | `3121b7d802684cc0832c4be33f44759079d6231a` |
| `HEAD^1` | `3a8191c37e13a8b881b4e950eb9d7cafa2bf228f`（= BASE，链条直连） |
| `tree` | `6c993c958f1b861894a3648b0839d0ea05e4a9eb` |
| `git diff BASE..HEAD \| sha256sum` | `426a41ee05694b7f4b27cb5f2eab0883230f254f5cc0caa6088e6c13e4265983` |
| 署名 | `git log -1 --format=fuller` → Author/Commit 均 `YAYOIの夢 <111715843+yayoinoyume@users.noreply.github.com>`（环境变量 `GIT_AUTHOR_EMAIL=yayoi13@yayoi.uk` 存在，已用显式覆盖） |
| `ls-remote` | `feat/relay-integration=3a8191c`（纯快进同步完成）、`task/phase2/P2-04=3a8191c`、`task/phase2/P2-05=3121b7d`、`master=98370ec`（未动） |

改动 18 文件 +1140/−38，全部在白名单内；`Cargo.toml`/`Cargo.lock`/`app/**`/`tauri-app/**`/`fleet*.rs` 零改动（`libsqlite3-sys=1`、`native-tls=0`、`openssl-sys=0` 由冻结命令末段校验通过）。

| 文件 | 增删 |
|---|---|
| `crates/biliup-cli/src/server/api/relay.rs` | +287 |
| `crates/biliup-cli/src/server/app.rs` | +5/−1 |
| `crates/biliup-cli/src/server/infrastructure/permissions.rs` | +246 |
| `crates/biliup-cli/src/server/infrastructure/service_register.rs` | +1/−1 |
| `crates/biliup-cli/src/server/router.rs` | −1 |
| `crates/biliup-cli/tests/relay_foundation.rs` | +367 |
| `crates/biliup-relay/src/compat/cluster.rs` | +30 |
| `crates/biliup-relay/src/config.rs` | +7/−4 |
| `crates/biliup-relay/src/lib.rs` | +98 |
| `crates/biliup-relay/src/plugins/danmaku.rs` | +1 |
| `crates/biliup-relay/src/plugins/mod.rs` | +1/−1 |
| `crates/biliup-relay/src/plugins/niconico_session.rs` | +1/−1 |
| `crates/biliup-relay/src/plugins/youtube_websub.rs` | +13/−2 |
| `crates/biliup-relay/src/webui/api/setup.rs` | +46/−1 |
| `crates/biliup-relay/src/webui/api/status.rs` | +2/−4 |
| `crates/biliup-relay/src/webui/api/storage.rs`（存储模块文件） | +1/−1 |
| `crates/biliup-relay/src/webui/events.rs` | +48 |
| `crates/biliup-relay/src/webui/mod.rs` | +7 |

## 2. 上游路径核验（`yayoinoyume/bilistream@9fcf7cf`，浅克隆已删）

`src/webui/server.rs` 原文（挂在上游 `nest("/api", …)` 下）：

| 上游原文 | 方法 | handler |
|---|---|---|
| `/niconico/session` | GET | `api::niconico_session_status` |
| `/niconico/session/check` | POST | `api::check_niconico_session` |
| `/youtube/cookies` | GET / POST / DELETE | `api::youtube_cookie_status` / `import_youtube_cookies` / `clear_youtube_cookies` |

本任务统一改挂 `/v1/relay/…` 前缀，字面量按上表原文拼接。

## 3. 全量路由挂载表（63 条受保护 + 1 条公开 = 64）

全部在 `api/relay.rs` 用完整字面量 `.route("/v1/relay/…")` 声明，`.merge` 进 `protected_routes`（在 `with_optional_auth` 之前、`fleet.guard` 之内，不经过 fleet 守卫）；`/v1/relay/health` 已从 `router.rs` 删除，只由 `api::relay::router()` 注册。

**RelayView（GET，三档都能看，28 条）**：`/health`（宿主 `relay::health`）、`/version`、`/status`、`/events`（SSE，特殊：宿主中间件 `cut_off_when_revoked` + 本文件撤销桥）、`/network-status`、`/logs`、`/deps/status`、`/config`（脱敏）、`/channels`、`/areas`、`/areas/catalog`、`/banned-keywords`、`/holodex/streams`、`/holodex/auth/status`、`/youtube/keys`、`/history/{status,summary,sessions,events,stats}`、`/player-filter`、`/manage/areas`、`/manage/channels`、`/setup-status`、`/setup/bili-room`、`/crop/{platform}`（`Path` 闭包包装）、`/ffmpeg-cache/{platform}`（同上）、`/niconico/session`。

**RelayControl（20 条）**：POST `/start` `/stop` `/restart` `/danmaku` `/cover` `/area` `/title` `/channel` `/toggle-youtube-monitor` `/toggle-twitch-monitor` `/toggle-niconico-monitor` `/priority-channel/release-warning` `/holodex/switch` `/history/clean` `/crop/capture/{platform}` `/niconico/session/check`；GET `/refresh/{youtube,twitch,niconico,priority-channel}`（手动刷新归控制）。

**RelayConfig（20 条路径 / 26 个方法项，仅 Admin）**：GET+POST `/config`；POST `/priority-channel` `/banned-keywords` `/player-filter` `/channels/resolve-youtube` `/setup/save-config` `/setup/holodex-favorites` `/setup/poll-login` `/crop/update` `/ffmpeg-cache/update` `/storage/backup` `/storage/restore`；POST+PUT `/manage/areas` `/manage/channels`；DELETE `/manage/areas/{id}` `/manage/channels/{name}`；GET `/storage` `/setup/login-status` `/setup/qrcode`；GET/POST/DELETE `/youtube/cookies`。

**公开（1 条，登录之外）**：GET/POST `/v1/relay/websub/youtube` → `youtube_websub::callback_method_router()`（沿用 `verify_token` + `X-Hub-Signature` HMAC，自带 `DefaultBodyLimit` 256KiB）。

特殊中间件：仅 `POST /v1/relay/storage/restore` 单路由 `.layer(DefaultBodyLimit::max(48 * 1024 * 1024))`，其余仍为 Axum 默认 2MiB。**未挂载**：全部 `/cluster/*`（含 `/cluster/v1/history`、`/cluster/capabilities`，留 Phase 5）、`/update/*`、`/setup/login`（`trigger_login`）、旧单密码鉴权/登出。

## 4. 8 个后台 Worker 与 P2-G 收敛

`RelayService` 新增私有 `Workers`，持有 8 个句柄：状态刷新、预告列表、YouTube 发现、YouTube 索引刷新、Twitch 直播、Niconico 会话、Niconico 直播、WebSub。`shutdown()`/`Drop` 均**先**显式 `stop()` 释放全部 worker，**再**走 `history::shutdown` 与 `storage::shutdown`；`start → shutdown → start → shutdown` 两轮离线单测验证句柄回收（`background_workers_start_and_stop_with_the_service`）。空配置下 8 个 worker 只读配置并退避（发现工作器仅打一条 WARN），零外网请求。

`#[doc(hidden)]` 3 处审计：`spawn_monitor_loop_with`、`local_publisher_running`、`ffmpeg::track_local_publisher_for_test` **三处都仍被 `tests/phase1_lifecycle.rs` 使用**（第 145/167/146 行），无多余出口可清；`phase1_lifecycle` 6/6 全绿。

## 5. P2-04 r2 遗留清理

1. `plugins/danmaku.rs` 读写 `DANMAKU_RUNNING`/`STOP_SIGNAL` 的单测补 `crate::storage::lock_test_global()`。
2. `compat/cluster.rs`：`else if` 分支补与 `runtime.rs:1500` 同句 `tracing::info!("弹幕命令已禁用，停止弹幕客户端")` + Phase 3 前置条件注释；新增离线单测「运行中 stand-in → 禁用走 `stop_danmaku`」（断言门闸翻转且留下停止信号）。
3. `config.rs::mutate_document` 的 `crate::storage::global()` 移入 `tokio::task::spawn_blocking`。
4. 补迁 `setup::check_login_status`（`GET /v1/relay/setup/login-status`，RelayConfig）+ 离线单测。
5. 拆除已激活的项级 `#[allow(dead_code)]`（`status.rs` 两处 niconico handler、`setup.rs::save_setup_config`）；`storage_sync_capabilities` 属集群路由，保留 allow 但注释改为 Phase 5；`biliup-relay` 单独编译 0 warning。

## 6. 实测命令与结果

| 项 | 结果 |
|---|---|
| 冻结命令（437 字节，SHA256=`662e3c8eca40c520597ed5226cc0c3898527fd8fcc60ab22cb290e93a23a9685`，外层 `timeout 600`） | **exit=0，285s** |
| └ `biliup-relay` lib | 746 passed / 0 failed / 0 ignored（≥744） |
| └ `tests/phase1_lifecycle.rs` | 6/6 passed |
| └ `relay_foundation` | 4 passed（401、三角色 403/200、未挂载 404、48MiB 局部、SSE 断流、WebSub） |
| └ `serve_on_listener` / `permissions` / `access` | 1 / 13 / 7 passed |
| └ `cargo check --workspace --all-targets` | 通过（仅既有 `unreachable call`×7 与 `danmaku` 的 `nom` unused-dep，均非本次文件） |
| 零警告 | `touch lib.rs` + `cargo check -p biliup-relay --all-targets`：**0 error / 0 warning**，9.4s，随后 `git checkout --` 复原 |
| 5× 并发复测 | `biliup-relay` 5/5 全绿（每次 746+6，14–15s，未加 `--test-threads=1`） |
| 3× 集成复测 | `relay_foundation` 3/3 全绿（每次 4 passed，3.4–3.5s） |
| 卫生 | `git status --porcelain` 空；`git diff --check BASE..HEAD` exit=0；`~/.config/bilistream/keys` 最新文件仍是 Nov 24（delta=0）；`/tmp/bilistream-*` 最新仍为 Nov 25 00:08（本次运行 0 新增）；无 zombie/孤儿/sleep 残留；`.work/` 与上游浅克隆已删 |

## 7. 决策与偏差（需编排者知悉）

1. **未给 `RelayInitConfig` 加 `start_background_workers` 字段**：`crates/biliup-relay/tests/phase1_lifecycle.rs` 不在白名单且用结构体字面量构造该类型，加字段即破坏它。改用 `RelayService::with_background_workers()`（`ServiceRegister::new` 中启用），语义等价、零白名单外改动。
2. **SSE 复查间隔**：`access::RECHECK_INTERVAL` 在非 `cfg(test)` 编译下是 30s，而 `access.rs` 不在白名单，集成测试无法把它压到 100ms。故在 `api/relay.rs` 里并联两条终止条件：`Caller::revoked()`（宿主唯一真相）+ 一次更短的会话复查，间隔默认 `= access::RECHECK_INTERVAL`，可用 `BILISTREAM_SSE_RECHECK_MS` 覆盖（测试用 100ms）。这是为了满足「2s 内 EOF」而引入的唯一测试可见旋钮。
3. **WebSub POST 的 401 是处理器自己的 401**（`Hub::accept` 对缺失/错误签名返回 `UNAUTHORIZED`），所以「POST 不返回 401」字面不可满足。改用两条更强证据：无 Cookie `GET` 得 WebSub 自己的 **404**（被登录墙拦下只会是 401），300KiB `POST` 得 **413**（WebSub 自己的 256KiB 上限生效）。另：`PUT` 的 405 在裸 TCP 客户端上观测不到响应字节，已从断言中移除，不作为证据。
4. **48MiB 两条断言走 `reqwest`**（crate 常规依赖，测试目标可见）：裸 TCP 客户端在服务端提前回 413 并 RST 时读不到响应，`reqwest` 能稳定拿到 413。
5. `plugins::niconico_session` 模块与 `SessionStatus` 提升为 `pub`，否则 pub handler 签名触发 `private_interfaces` 警告（破坏 0 warning 门槛）。

## 8. 未覆盖边界

- 真实联网转播/推流、真实 YouTube Hub 回调（Hub secret 是进程内随机值，测试无法签名）。
- SSE 复查的 30s 生产默认值未做端到端计时，只验证了 100ms 测试档。
- 集群路由故意 404（Phase 5），`/update/*`、`trigger_login` 未挂。
- 非 Linux 目标未编译验证。

---

需要你（编排者）拍板的三件事：

1. 认不认第 7 节两条偏差（尤其 `BILISTREAM_SSE_RECHECK_MS` 这个环境变量旋钮）——要改成别的方式需要动 `access.rs`（当前白名单外）。
2. 是否把 `P2-05` 快进合入 `feat/relay-integration`（我按授权只推了任务分支，没动集成分支）。
3. `P2-04` r2 的 7 条 P2（panic 兜底、并发单飞锁等）仍挂在 Phase 2 收尾清单上，是否并入下一单元。

未验证项：真实 Hub/转播链路与 Windows/macOS 编译；这些都可能在真实环境暴露问题。