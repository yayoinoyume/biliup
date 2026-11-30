# INV-02 证据包：biliup 仓库全面取证（基线 98370ec7）

> 取证对象：`yayoinoyume/biliup`，本地 `.../worktrees/<SESSION_ID>/biliup`。
> 基准 SHA 核实：`git rev-parse HEAD` = `98370ec7cdfbc12003f945f3d529b3e173b1f9e2`，`git status --porcelain` 为空（工作副本干净），分支 `session/da969131`。
> remote：`https://github.com/yayoinoyume/biliup.git`；无任何 git tag（`git tag` 输出为空）。
> 取证时间：2026-11-23。方法：只读 `cat -n` / `rg -n` / `find` / `git log` / `git status` / `python3` 解析 `Cargo.lock`、`package-lock.json`。
> 所有命令带 `timeout`。**未读取任何 `.env*` 文件**（仓库根存在 `.env`、`.env.development`、`.env.production`，仅从 `ls` 看到文件名与大小）。
> **路径约定**：本文所有 `path:line` 均相对仓库根 `.../worktrees/<SESSION_ID>/biliup/`。
> 事实与推断分离：凡推断均显式标注「推断」；未证实一律写 `UNKNOWN`。

规模事实（`find crates -name "*.rs" | xargs wc -l`）：crates 下 Rust 源码合计 199,680 行，其中 `crates/biliup-cli/src` 单独 156,773 行。
测试事实：`#[test]`/`#[tokio::test]` 共 1602 处（rg 计数）；`crates/stream-gears/tests/*.py` 内 `def test_` 共 37 处（3+8+26）。

---

## 1. Workspace 与 5 个 crate 全景职责

### 结论
根 `Cargo.toml` 是 resolver 3 的 5 成员 workspace，版本 1.3.5；5 个 crate 中 `stream-gears` 是唯一的 PyO3 扩展模块（产物名 `stream_gears`），其余 4 个是纯 Rust；服务端全部逻辑在 `biliup-cli`，协议/下载/投稿内核在 `biliup`，弹幕采集在 `danmaku`，弹幕转 ASS 在 `danmaku-factory`。

### 相关文件
- `Cargo.toml:1-9` — `[workspace] members`（biliup / biliup-cli / stream-gears / danmaku / danmaku-factory）与 `resolver = "3"`。
- `Cargo.toml:11-12` — `[workspace.package] version = "1.3.5"`。
- `Cargo.toml:14-42` — workspace 公共依赖（含 `tokio 1`、`reqwest 0.13.4`、`serde_yaml 0.9.34`、`toml 0.8`、`error-stack 0.6.0`、`bon 3.7.2`、`quick-xml 0.37`）。
- `Cargo.toml:45-61` — `profile.dev` / `profile.release` / `profile.minimal`（release 开 LTO、`codegen-units = 1`、`strip`；minimal 追加 `panic = "abort"`）。
- `crates/biliup/Cargo.toml:4` — `edition = "2024"`；`:10-44` 依赖（`rsa 0.9.8`、`md-5`、`m3u8-rs 6`、`nom 8`、`reqwest-middleware 0.5` + `reqwest-retry 0.9`、`libsm 0.6.0`）；`:53-54` `features.cli = ["clap"]`。
- `crates/biliup/src/lib.rs:7-14` — 模块树 `client / downloader / error / tools / uploader`，并 `pub use uploader::bilibili; pub use uploader::credential;`。
- `crates/biliup/src/downloader.rs:1-9` — 子模块 `error / flv_parser / flv_writer / hls / httpflv / index_tap / live / preview / util`。
- `crates/biliup-cli/Cargo.toml:10-12` — `[[bin]] name = "biliup", path = "src/main.rs"`。
- `crates/biliup-cli/Cargo.toml:16` — 依赖别名 `danmaku-client = { package = "danmaku", ... }`。
- `crates/biliup-cli/Cargo.toml:21-29` — 外部 git 依赖 `mesio-engine / flv-fix / hls-fix / hls / flv / pipeline-common / ts`，全部固定 `rev = dcdb80ee607ff6a991e5ddd86a0084a01bd945ac`（仓库 `hua0512/rust-srec`）。
- `crates/biliup-cli/Cargo.toml:64` — `sqlx 0.8`（`runtime-tokio-rustls` + `sqlite`）；`:71` `rust-embed 8.7.2`；`:73` `ormlite 0.24.1`；`:77` `axum-login 0.18.0`；`:78` `password-auth 1.0.0`；`:80-83` `tower-sessions 0.14`（`signed`）+ `tower-sessions-sqlx-store 0.15`；`:98-103` `iroh 1.2`（`default-features = false, features = ["tls-ring"]`）、`iroh-tickets`、`iroh-relay`、`ring 0.17.14`、`sha2 0.10`。
- `crates/stream-gears/Cargo.toml:7-9` — `[lib] name = "stream_gears", crate-type = ["cdylib", "lib"]`；`:12-15` 默认 feature `extension-module`（`pyo3/extension-module`）；`:18` `pyo3 0.27.1`（`abi3-py39`、`anyhow`）。
- `crates/stream-gears/pyproject.toml:1-7` — maturin 构建、`module-name = "stream_gears.stream_gears"`；`:10` PyPI 包名 `biliup`；`:17` `requires-python = ">=3.9"`。
- `crates/stream-gears/src/lib.rs:132-141` `PySegment` pyclass；`:187-203` 下载 pyfunction；`:316-442` 登录/投稿 pyfunction；`:548-566` `#[pymodule]` 导出 `upload / download / login_by_cookies / send_sms / login_by_qrcode / get_qrcode / login_by_sms / login_by_web_cookies / login_by_web_qrcoce` 等。
- `crates/stream-gears/src/login.rs`（62 行）、`src/uploader.rs`（237 行）— PyO3 侧的登录与上传封装；`crates/stream-gears/biliup/plugins/bili_webup.py`（1039 行）— 旧 Python 插件目录残留。
- `crates/danmaku/Cargo.toml:54-56` — `tokio-tungstenite 0.29`（`rustls-tls-native-roots`）、`rustls 0.23`（`aws-lc-rs`、`std`）、`rustls-platform-verifier 0.7`；`:58-67` 平台 feature：`twitch / twitcasting / bilibili / douyu / huya / douyin / youtube` 全为默认。
- `crates/danmaku/src/lib.rs:39-53` — 模块 `client / codec / error / message / output / protocols`，re-export `DanmakuRecorder/RecorderConfig/RecorderHandle/XmlWriter/create_platform`。
- `crates/danmaku-factory/Cargo.toml:5-6` — 描述「Safe native Rust XML to ASS danmaku conversion」；`src/lib.rs:22/32/44` — `convert_xml_to_ass`、`convert_normalized_xml_to_ass`、`convert_normalized_xml_to_writer`。

### 复现命令
```bash
cd <repo>/biliup
sed -n "1,10p" Cargo.toml
find crates -name Cargo.toml | sort
rg -n "crate-type|pyo3|cdylib" crates/stream-gears/Cargo.toml
```

### 数据流 / 调用链
`biliup-cli`（bin `biliup`）→ 依赖 `biliup`（直播探测/下载内核 + 投稿 API）、`danmaku`（弹幕采集）、`danmaku-factory`（XML→ASS）、`mesio-engine` 等 rust-srec 组件。`stream-gears` 不参与 `biliup` 二进制，只被 maturin 编成 Python 扩展；它与 `biliup` crate 的关系是 `crates/stream-gears/Cargo.toml:27 biliup = { path = "../biliup" }`。

### 风险点
- `biliup-cli` 直接 vendor 了 rust-srec 的 7 个 git crate（固定 rev，不在 crates.io），离线构建需要这些 commit 可达（`Cargo.lock` 内已锁定）。
- `crates/stream-gears` 是 `cdylib` + PyO3 `extension-module`，默认 feature 下不链接 libpython；把它并入其它产物必须显式处理 feature（`Cargo.toml:11-15` 注释已说明）。
- `edition = "2024"` 意味着工具链必须支持 edition 2024（推断：≥ rustc 1.85），全仓未声明 `rust-version`（见维度 9）。

### UNKNOWN
- 未找到任何 workspace 级的 `rust-version` / `rust-toolchain.toml`（`rg rust-version **/Cargo.toml` 无输出，仓库根 `ls -a | rg toolchain` 无输出）。MSRV 具体数值 `UNKNOWN`。
- `crates/stream-gears/biliup/plugins/bili_webup.py` 是否仍被发布流程使用：`UNKNOWN`（未追 CI 引用）。

---

## 2. 启动入口、运行模式与生命周期

### 结论
单二进制 `biliup` 由 clap 定义 15 个顶层变体（含 2 个带子命令的 `User` / `Node`），无参或 `start` 时默认进 `server`；`server` 的启动链是 `main → entry::parse → entry::dispatch → entry::serve → lib::serve_on → ApplicationController::serve → axum::serve`，后台任务在 `serve_on` 与 `ServiceRegister::new` 两处 `tokio::spawn`，停机由 `axum` 的 `with_graceful_shutdown` + SIGINT/SIGTERM 或外部 future 触发。

### 相关文件
- `crates/biliup-cli/src/main.rs:4-7` — `#[tokio::main]`，`entry::parse(std::env::args_os())` 后 `entry::run(cli)`。
- `crates/biliup-cli/src/entry.rs:32` — `with_default_command`：空参数补成 `server`，`start` 别名归一为 `server`（测试断言见 `:343-355`）。
- `crates/biliup-cli/src/entry.rs:48` — `parse`；`:135` `run`；`:142` `dispatch`；`:146-259` 逐命令分派。
- `crates/biliup-cli/src/cli.rs:21` — `#[command(author, version, about)]`；`:45-232` `Commands` 变体：`Login(45) / Renew(47) / Upload(49) / Append(78) / Show(104) / Comments(110) / Reply(127) / DumpFlv(142) / Download(147) / Server(163) / Season(200) / User(202) / Node(207) / List(212)`。
- `crates/biliup-cli/src/cli.rs:163-198` — `Server` 参数：`--bind / --port / --auth / --secure-session-cookie / --config / --fleet / --relay-bind / --relay-url`。
- `crates/biliup-cli/src/cli.rs:235-260` — `UserAction::{List, ResetPassword}`、`NodeAction::{Join, Leave, Status}`。
- `crates/biliup-cli/src/entry.rs:146-258` — `Login/Renew/Upload/Append/Show/Comments/Reply/DumpFlv/Download/Server/User/Node/Season/List` 的实际调用；`Server` 分支在 `:212-242` 组装 `ServeOptions`。
- `crates/biliup-cli/src/entry.rs:270-296` — `ServeOptions` 结构（`bind/port/listener/shutdown/work_dir/ffmpeg/render_tools_dir/log_handle/config/user_cookie/fleet`）。
- `crates/biliup-cli/src/entry.rs:302-329` — `serve`：切工作目录、注册 ffmpeg/render-tools、绑定或复用 listener，转 `crate::serve_on`。
- `crates/biliup-cli/src/lib.rs:79-90` — `bind()`（`tokio::net::TcpListener::bind`）。
- `crates/biliup-cli/src/lib.rs:100-211` — `serve_on` 全流程；`:111` `validate_server_exposure`（非 loopback 且无 `--auth` 直接拒绝）；`:119` `ConnectionManager::new_pool("data/data.sqlite3")`；`:123-147` workbench/clip 收尾；`:149-156` 注册 CLI cookie 文件；`:158-164` 配置来源二选一；`:176` `retention::spawn_sweeper`；`:177` `auto_clip::runner::install`；`:178-182` `DownloadManager::new(pool1,pool2,pool)`；`:183-189` `ServiceRegister::new`；`:191-195` 导入 streamers；`:197` `fleet::start`；`:200-209` `ApplicationController::serve`。
- `crates/biliup-cli/src/server.rs:1-12` — server 模块根：`api / app / auto_clip / common / config / core / errors / fleet / infrastructure / router / services / workbench`。
- `crates/biliup-cli/src/server/app.rs:32-132` — `ApplicationController::serve`；`:42-46` `SqliteStore::new(pool).migrate()`；`:48` `douyu_keeper.start()`；`:51-55` 会话过期清理任务（60s 周期）；`:61-71` `SessionManagerLayer`（cookie 名 `biliup.sid`，`Expiry::OnInactivity(7 天)`）；`:75-76` `AuthManagerLayerBuilder`；`:80-91` 组装路由 + `fleet.router()` + `fleet.guard()` + `Extension(fleet.capability())` + `auth_layer` + `development_cors()` + `fallback(static_handler)`；`:97-109` `axum::serve(...).with_graceful_shutdown(...)`。
- `crates/biliup-cli/src/server/app.rs:175-186` — `shutdown_signal`：先等外部 shutdown future 或 OS 信号，再 `fleet.shutdown().await`。
- `crates/biliup-cli/src/server/app.rs:190-215` — `os_shutdown_signal`：`signal::ctrl_c()` 与 Unix `SignalKind::terminate()` 二选一。
- `crates/biliup-cli/src/server/core/download_manager.rs:39-59` — `DownloadManager::new`：`async_channel::bounded(16)`、两个 `Slots`、`Monitor::new`、`UActor::new` 后 `tokio::spawn(u_actor.run())`；`:64-67` `resize_pools` 运行时改容量；`:179-187` `cleanup`；`:190-196` `Drop` 里 `u_kill.abort()`。
- `crates/biliup-cli/src/server/core/slots.rs:27-79` — 容量可调槽位（`Mutex` 记账 + `Notify`），`Slot::drop` 归还（`:87-92`）。
- `crates/biliup-cli/src/server/core/monitor.rs:52-103` — `Monitor` 结构，`new` 里 `tokio::spawn(actor.run())`；`:124-318` `check_next_room`（每房间一轮探测，含池槽位获取与 `LiveStatus` 分支）；`:288-299` 拿到下载槽位后 `tokio::spawn(start_download_workflow(...))`；`:586-622` 每平台一个监控 tokio task（`spawn_monitor_task`）；`:624-666` 平台任务登记/复用。
- `crates/biliup-cli/src/server/infrastructure/service_register.rs:68-127` — 特性服务装配：`builtin_plugins` 注册（`:82-84`）、`ClipExports`/`RenderJobs`、`ClipPublisher::new(...).spawn()`（`:103`）、`DouyuCookieKeeper`、`spawn_room_cover_refresh`（`:112`）、`SystemMonitor::spawn()`（`:125`）。
- `crates/biliup-cli/src/server/infrastructure/service_register.rs:144-152` — `cleanup`：abort 封面刷新、`renders.shutdown()`、`douyu_keeper.stop()`、`managers.cleanup()`、`observations.flush()`。
- `crates/biliup-cli/src/server/infrastructure/context.rs:333-360` — `Stage` / `WorkerStatus`（阶段×状态机的枚举）。
- `crates/biliup-cli/src/server/config.rs:626-649` — 默认 `event_loop_interval = 30s`、`checker_sleep = 10s`、`pool1_size = 5`、`pool2_size = 3`、`live_merge_minutes = 10`。

### 复现命令
```bash
cd <repo>/biliup
rg -n "^\s{4}(Login|Renew|Upload|Server|User|Node|List)" crates/biliup-cli/src/cli.rs
rg -n "tokio::spawn|spawn\(" crates/biliup-cli/src/server/core/monitor.rs | head
rg -n "with_graceful_shutdown|ctrl_c|terminate" crates/biliup-cli/src/server/app.rs
```

### 数据流 / 调用链
`main.rs:4` → `entry::parse`（`cli.rs:21`）→ `entry::dispatch`（`entry.rs:142`）→ `Commands::Server` 分支（`entry.rs:212`）→ `entry::serve`（`entry.rs:302`）→ `lib::serve_on`（`lib.rs:100`）→ 建库/收尾/配置/`DownloadManager`/`ServiceRegister`/`fleet::start` → `ApplicationController::serve`（`app.rs:32`）→ `server::router::router`（`router.rs:57`）→ `axum::serve`（`app.rs:97`）。
录制侧：`Monitor::spawn_monitor_task`（`monitor.rs:586`）→ `check_next_room`（`:124`）→ `LivePlugin::check_stream` → `try_acquire_download_slot`（`:320`）→ `tokio::spawn(start_download_workflow)`（`:288-299`）→ `DownloaderRuntime::download`（`core/downloader.rs:195`）→ 上传 `UActor::run`（`core/common/upload.rs:1920`）。
停机：OS 信号或外部 future → `shutdown_signal`（`app.rs:175`）→ `fleet.shutdown()` → `axum` graceful shutdown → `serve_on` 返回 → `DownloadManager::drop`（`download_manager.rs:190`）abort 上传 Actor。

### 风险点
- `biliup-cli` 依赖进程工作目录（`data/`、日志、录制目录都相对 cwd）：`lib.rs:119` 直接写死 `data/data.sqlite3`，`app.rs:390` 用 `std::env::current_dir()` 解析静态文件。嵌入或改变工作目录会改变数据落点。
- `serve_on` 里数据库连接池最大 2 连接（`connection_pool.rs:149-151`），后台任务数量上限受此约束。
- `Monitor` 的监控任务是弱引用升级模式（`monitor.rs:593-609`），`DownloadManager` 被 drop 后监控任务退出；任何让 `ServiceRegister` 生命周期短于 Axum 服务的改动都会静默停掉录制。

### UNKNOWN
- 无参启动时 `Commands::Server` 的 `--relay-bind` 默认端口 19160（`fleet/mod.rs:63`）是否与本机其它服务冲突：`UNKNOWN`（未做端口占用检查）。

---

## 3. B站认证、凭据管理与 API 客户端

### 结论
`crates/biliup` 已有完整「登录 + 凭据持久化 + 投稿/稿件/评论/合集/封面上传」客户端，浏览器 Cookie、App 扫码、密码、短信、Web 扫码五条登录路径都在；凭据是本地 JSON 文件（默认 `cookies.json`）加 `data/data.sqlite3` 的 `configuration` / `uploadstreamers.user_cookie` 引用；**未检索到任何直播开播、推流地址申请、直播信息修改接口**，直播相关只有「读」：房间初始化、拉流地址、主播头像/nav。

### 相关文件
- `crates/biliup/src/client.rs:12-57` — `StatelessClient`（固定 UA、`connect_timeout 60s`、`ExponentialBackoff` 最多 5 次重试）与 `retryable`。
- `crates/biliup/src/client.rs:59-86` — `StatefulClient`（`reqwest_cookie_store` + `buvid`）。
- `crates/biliup/src/client.rs:94-112` — `generate_buvid`。
- `crates/biliup/src/uploader/credential.rs:505-508` — `Credential(StatefulClient)` 与 `new(proxy)`。
- `crates/biliup/src/uploader/credential.rs:517` `validate_tokens`；`:568` `renew_tokens`；`:613` `login_by_password`；`:668` `login_by_sms`；`:701/710/751` 短信与极验（`send_sms` / `send_sms_handle_recaptcha` / `send_sms_with_recaptcha`）；`:820` `login_by_qrcode`（App 扫码轮询）；`:872` `get_web_buvid`；`:891` `get_qrcode`；`:911` `get_key`；`:939` `login_by_web_qrcode`；`:974` `login_by_web_cookies`；`:1022` `sign`（appkey/appsec 签名）；`:1031/1060` cookie 提取。
- `crates/biliup/src/uploader/credential.rs:162-233` — 凭据落盘：`write_login_info_unlocked`、`save_login_info`、`renew_login_info_file`、`bilibili_from_info`、`bilibili_from_cookies`（`:60`）。
- `crates/biliup/src/uploader/credential.rs:99` `normalize_credential_path`；`:147` `lock_credential_file`（进程级写锁，防并发写坏）。
- `crates/biliup/src/uploader/credential.rs:262-287` — 凭据 JSON 结构：`LoginInfo { cookie_info, sso, token_info, platform }`、`TokenInfo { access_token, expires_in, mid, refresh_token }`、`OAuthInfo`。
- `crates/biliup/src/uploader/bilibili.rs:474` — `BiliBili` 客户端；`:481` `submit`；`:487` `submit_by_bcut_android`；`:537` `submit_by_app`；`:587` `submit_by_web`；`:626/631/656` `edit` / `edit_by_web` / `edit_by_app`；`:706` `video_data`；`:733` `studio_data`；`:752` `my_info`；`:788` `comments`；`:823` `reply_comment`；`:857` `archive_pre`；`:867` `recommend_tag`；`:898` `cover_up`；`:927-999` `archives` / `recent_archives_page` / `all_archives`。
- `crates/biliup/src/downloader/live/bilibili.rs:18` — `BILIBILI_API_BASE = "https://api.live.bilibili.com"`；`:245` `getInfoByRoom`；`:308` `getRoomPlayInfo`；`:421` `play-gateway/master/url`；`:454` `api.bilibili.com/x/web-interface/nav`。
- `crates/biliup-cli/src/server/infrastructure/models/upload_streamer.rs:9-59` — `uploadstreamers` 表模型，`:45` `user_cookie: Option<String>`（每个投稿模板可指向不同凭据文件 → 多账号）。
- `crates/biliup-cli/src/lib.rs:149-156` — 启动时把 CLI `--user-cookie` 文件登记进 `configuration`（调用 `repositories::register_bilibili_cookie`）；定义在 `repositories.rs:273`。
- `crates/biliup-cli/src/server/infrastructure/models/live_streamer.rs:9-45` — `livestreamers` 表模型（`url / remark / upload_streamers_id / format / override / preprocessor / segment_processor / downloaded_processor / postprocessor`）。
- `crates/biliup-cli/src/uploader.rs:130` `login`；`:159` `renew`；`:167` `upload_by_command`；`:211` `upload_by_config`；`:264` `append`；`:300` `show`；`:313` `comments`；`:336` `reply`；`:363` `list`；`:419` `cover_up`；`:437` `upload`；`:638/653/693/724/742/757` 五种交互式登录入口。
- `crates/biliup-cli/src/server/api/auth.rs:9-15` — Web 登录路由：`/v1/users/login`、`/v1/users/register`、`/v1/users/biliup`、`/v1/logout`。
- `crates/biliup-cli/src/server/api/endpoints.rs` — `get_qrcode` / `login_by_qrcode` 等 B站扫码登录的 HTTP 端点（注册于 `router.rs:364-365`）。
- `crates/biliup-cli/src/server/infrastructure/users.rs`（1228 行）— `axum-login` 的 `Backend` 实现（Web 用户认证，与 B站账号分离）。

### 复现命令
```bash
cd <repo>/biliup
rg -n "startLive|StartLive|app-room/v1|live/version|push_url" --glob "*.rs" crates/   # 无输出 = 未检索到直播控制接口
rg -n "pub async fn (login_by_|renew_tokens|validate_tokens)|pub fn (save_login_info|bilibili_from_cookies)" crates/biliup/src/uploader/credential.rs
```

### 数据流 / 调用链
CLI：`biliup login`（`entry.rs:147`）→ `uploader::login`（`uploader.rs:130`）→ `Credential::login_by_*`（`credential.rs:613/668/820/939/974`）→ `save_login_info`（`:207`）写 JSON。
Web：`POST /v1/login_by_qrcode`（`router.rs:365`）→ `endpoints::login_by_qrcode` → 同一 `Credential`；配置读取走 `GET /v1/configuration`（`router.rs:310-315`，带 `no_store` 中间件）。
投稿：`ServiceRegister.client`（`service_register.rs:77` `StatelessClient::default()`）→ `uploadstream_hook`/`server/common/upload.rs:754 submit_to_bilibili` / `:809 edit_to_bilibili` → `bilibili.rs:481/487/537/587`。

### 风险点
- 凭据文件是明文 JSON（`LoginInfo` 含 `access_token`/`refresh_token`/`cookie_info`），仅靠文件锁与 `Debug` 脱敏（`credential.rs:289-337`）保护；`GET /v1/configuration` 直接返回配置，依赖 `no_store` 与权限点 `config.view`。
- 数据库文件权限被收紧到 `0600`（`connection_pool.rs:118-146`），但凭据 JSON 的权限未见同等处理（`UNKNOWN`：未在 `credential.rs` 找到 `set_permissions`）。
- 多账号只体现在「多个投稿模板各自 `user_cookie`」，没有账号级隔离模型；直播能力的 cookie 来自 `DanmakuSource.cookie`（`live/mod.rs:427-437`）与配置里的平台 cookie。

### UNKNOWN
- 是否存在除投稿之外的作品管理接口（删除稿件、合集创建）：仅见 `season` 合集相关命令（`cli.rs:199-200` → `season_cli.rs`），具体覆盖范围未逐函数核对。
- `login_by_browser`（`uploader.rs:724`）在无浏览器环境的行为：未读实现，`UNKNOWN`。

---

## 4. 直播监控与下载引擎

### 结论
`biliup` 用「平台插件 trait + 每平台一个监控 task」的结构监控 21 个平台（含 B站/YouTube/Twitch/斗鱼/虎牙/抖音/快手/YY/Acfun/AfreecaTV/Bigo/CC/Inke/Kilakila/Missevan/Niconico/Picarto/TTingLive/Twitcasting/General 兜底），下载器有 6 类实现（FFmpeg 子进程、进程内 FLV/HLS（stream-gears 同名实现）、Streamlink 子进程、yt-dlp/ytarchive 子进程、mesio 进程内管线、边录边传同步下载器），并发由 `Slots`（pool1/pool2）限流，任务状态机在 `Stage × WorkerStatus`。

### 相关文件
- `crates/biliup/src/downloader/live/mod.rs:77-96` — `LivePlugin` trait：`name()`、`matches(url)`、`check_stream(LiveRequest) -> LiveStatus`、`check_streams_batch`。
- `crates/biliup/src/downloader/live/mod.rs:99-130` — `BatchCheckRequest` / `LiveRequest`。
- `crates/biliup/src/downloader/live/mod.rs:401-405` — `LiveStatus::{Live { stream }, Offline}`。
- `crates/biliup/src/downloader/live/mod.rs:407-424` — `LiveStream`（`raw_stream_url / stream_headers / suffix / danmaku / downloader_hint / runtime_options`）。
- `crates/biliup/src/downloader/live/mod.rs:426-437` — `DanmakuSource`（弹幕源与 cookie）。
- `crates/biliup/src/downloader/live/mod.rs:490-496` — `DownloaderHint::{StreamGears, Ffmpeg, Streamlink, YtDlp}`。
- `crates/biliup/src/downloader/live/mod.rs:498-521` — `builtin_plugins()` 完整列表（Acfun/AfreecaTV/Bigo/Bilibili/CC/Douyin/Douyu/Huya/Inke/Kilakila/Kuaishou/Missevan/Niconico/Picarto/TTingLive/Twitcasting/TwitchVideos/Twitch/Youtube/YY/General）。
- `crates/biliup/src/downloader/live/` — 各平台实现：`bilibili.rs`(965)、`douyu.rs`(1721)+`douyu_cookie.rs`(168)+`douyu_refresh.rs`(1045)+`douyu_signature.rs`(932)、`douyin.rs`(1149)、`huya.rs`(917)+`huya_wup.rs`(453)、`twitch.rs`(836)、`youtube.rs`(1144)、`kuaishou.rs`(258)、`general.rs`(302) 等。
- `crates/biliup/src/downloader/httpflv.rs:19-37` — `download` / `parse_flv`；`:530-543` `Connection::new/read_frame`。
- `crates/biliup/src/downloader/hls.rs:52-59` `HlsContainer`；`:175` `download`；`:421-461` `TsFile`。
- `crates/biliup/src/downloader/flv_parser.rs`(1103)、`flv_writer.rs`(219)、`index_tap.rs`(183)、`util.rs`(553)、`preview.rs`(3178) — FLV/HLS 解析、切片回调、预览旁路。
- `crates/biliup-cli/src/server/core/downloader.rs:38` `DownloadConfig`；`:124-145` `DownloaderType`（含 `Ytarchive / SyncDownloader / StreamGears / Ffmpeg / FfmpegExternal / FfmpegInternal / Streamlink / YtDlp / Mesio`）；`:148-155` `DownloaderRuntime`；`:159-181` `from_type`；`:195-223` `download`/`stop`；`:226` `SegmentInfo`；`:297` `DownloadStatus`；`:310` `DanmakuClient` trait。
- `crates/biliup-cli/src/server/core/live.rs:182-226` — `downloader_runtime`：未显式配置时 `StreamGears` 提示被改写成 `Mesio`（`:194-203`），要求 mp4 时改 `Ffmpeg`（`:188-196`）；`:228-248` `streamlink_runtime`；`:275-286` `ytdlp_runtime`；`:320-350` `danmaku_client`。
- `crates/biliup-cli/src/server/core/downloader/ffmpeg_downloader.rs`(646)、`stream_gears.rs`(258)、`streamlink.rs`(741)、`ytdlp.rs`(499)、`mesio.rs`(971)、`sync_downloader.rs`(690)、`ws_expire.rs`(178)、`cover_downloader.rs`(150)。
- `crates/biliup-cli/src/server/core/downloader/stream_gears.rs:4-16` — 名为 StreamGears 的下载器实际调用 `biliup::downloader::{hls, httpflv}`（纯 Rust 实现，不经过 Python 扩展）。
- `crates/biliup-cli/src/tools.rs:1-10` — ffmpeg 查找顺序（配置 `ffmpeg_path` → 宿主内置 → `PATH`）；`:227` `locate_ffmpeg`；`:241` `ffmpeg_command`。
- `crates/biliup-cli/src/server/core/downloader/ytdlp.rs:60-91` — `ytdlp_bin`/`ytarchive_bin` 默认 `yt-dlp`/`ytarchive`；`:164-283` 两个后端的参数拼装与错误识别。
- `crates/biliup-cli/src/server/core/downloader/mesio.rs` — 进程内 FLV/HLS 下载 + 修复管线（依赖 rust-srec 的 `mesio-engine`/`flv-fix`/`hls-fix`）。
- `crates/biliup-cli/src/server/core/monitor.rs:320-331` `try_acquire_download_slot`；`:333-383` `batch_verdict`（同平台批量探测 + 缓存）；`:385-397` `plugin_for`。
- `crates/biliup-cli/src/server/infrastructure/context.rs:23-51` `Context`（worker + pool + stream）；`:149-175` `Worker`；`:279-309` `change_status`；`:333-360` `Stage`/`WorkerStatus`。
- `crates/biliup-cli/src/server/common/upload.rs:1154` `upload`（录制完成后的处理入口）；`:1904-2024` `UActor` 及其 `WorkerStatus` 迁移。

### 复现命令
```bash
cd <repo>/biliup
rg -n "Arc::new\(" crates/biliup/src/downloader/live/mod.rs | head -25
rg -n "pub enum DownloaderType|pub enum DownloaderRuntime" -A 20 crates/biliup-cli/src/server/core/downloader.rs
rg -n "Command::new|tools::command" crates/biliup-cli/src/server/core/downloader/*.rs | head
```

### 数据流 / 调用链
`Monitor::spawn_monitor_task`（`monitor.rs:586`）→ `check_next_room`（`:124`）→ `plugin.check_stream`（`live/mod.rs:80`）→ 返回 `LiveStatus::Live{stream}` → 建/续场次（`workbench::store`）→ `try_acquire_download_slot`（`:320`）→ `tokio::spawn(start_download_workflow)`（`:288-299`）→ `downloader_runtime`（`live.rs:182`）→ `DownloaderRuntime::download`（`downloader.rs:195`）→ 分段回调 `SegmentEvent` → `common/upload.rs::upload`（`:1154`）→ `UActor` 占上传池（`:1920`）。

### 风险点
- 同一进程内同时存在 `reactor` 式的「每平台一个监控 task」（`monitor.rs:586`）与「每次开播一个录制 task」（`:288`），录制 task 持有下载槽位直到流程结束；槽位泄漏会让 `pool1_size` 永久占用。
- `DownloaderType::Streamlink | YtDlp | Ytarchive` 走 `from_type` 会警告并降级为 `StreamGears`（`downloader.rs:172-179`），只有 `live::downloader_runtime` 路径能正确构造这三类。
- `ffmpeg-internal` 从未接通，实际按 external 跑（`downloader.rs:161-168` 注释）。
- 平台插件中的部分实现依赖外部签名/加密细节（如 `douyu_signature.rs` 932 行），平台改动会直接让探测失败。

### UNKNOWN
- 21 个插件里哪些支持「批量检测」`check_streams_batch`：未逐个核对实现，`UNKNOWN`。
- `preview.rs`（3178 行）在录制链路上的确切开销：未量化，`UNKNOWN`。


---

## 5. 弹幕模块能力盘点

### 结论
`crates/danmaku` 已经是纯 Rust 的多平台直播弹幕采集库，B站直播弹幕 WebSocket 客户端**已实现**（auth packet、心跳 30s、zlib/brotli 解压、`NOTIFICATION` 解析、SC/礼物/舰长去重），输出为 B站兼容的 `<d p="...">` XML；`crates/danmaku-factory` 是 XML→ASS 的原生 Rust 排版实现（替代外挂 DanmakuFactory）。两者都只做「采集/转换」，**没有任何发送弹幕、送礼、进入房间、控制直播的写接口**。

### 相关文件
- `crates/danmaku/src/lib.rs:1-53` — crate 文档（平台清单）、模块与 re-export；文档中把 bilibili 标为 planned（`:11`），与实现不符（`protocols/bilibili.rs` 1393 行已实现）。
- `crates/danmaku/src/protocols/mod.rs:43-93` `ConnectionInfo`；`:95-135` `HeartbeatConfig`（文本/二进制心跳）；`:139-177` `DecodeResult`；`:186-224` `PlatformContext`；`:228-282` `Platform` trait（只有 `get_connection_info / heartbeat_config / decode_message / decode_recording_message / is_text_protocol / poll_messages / poll_interval`）。
- `crates/danmaku/src/protocols/mod.rs:285-316` — `create_platform(url)`：按 URL 关键字分派 bilibili/twitch/twitcasting/douyu/huya/douyin/youtube。
- `crates/danmaku/src/protocols/bilibili.rs:43` — `DEFAULT_WS_URL = "wss://broadcastlv.chat.bilibili.com/sub"`；`:241` `room/v1/Room/room_init`；`:280` `xlive/web-room/v1/index/getDanmuInfo`；`:333` 由 `host:port` 拼 `wss://.../sub`。
- `crates/danmaku/src/protocols/bilibili.rs:751-783` — `Platform for Bilibili`：取真实房间号、取 token、`build_auth_packet`、`ConnectionInfo::with_registration`。
- `crates/danmaku/src/protocols/bilibili.rs:785-787` — 心跳二进制包、30 秒间隔。
- `crates/danmaku/src/protocols/bilibili.rs:789-818` — `decode_message` / `decode_recording_message`（SC 去重）。
- `crates/danmaku/src/protocols/bilibili.rs:821-864` — `decode_notifications`：`NOTIFICATION` 解消息、`HEARTBEAT_REPLY` 人气值被忽略、`AUTH_REPLY` 校验 code。
- `crates/danmaku/src/protocols/bilibili.rs:874-889` — `build_packet`（16 字节头：长度/头长/版本/操作码/序列）。
- `crates/danmaku/src/protocols/bilibili.rs:891-899` — `decompress_zlib` / `decompress_brotli`。
- `crates/danmaku/src/codec/` — `protobuf.rs`(407) 抖音 protobuf、`tars.rs`(669) 虎牙 TARS、`stt.rs`(143) 斗鱼 STT。
- `crates/danmaku/src/client.rs:33-98` `RecorderConfig`（`url / output_file / raw / detail / live_tx`）；`:102-127` `RecorderHandle::{stop, rolling}`；`:130-215` `DanmakuRecorder`；`:216-660` 连接/轮询/重连（`run` / `poll_and_run` / `connect_and_run` / `run_websocket_connection` / `run_tcp_connection`）；`:776-785` `platform_tls_connector`（显式 `rustls::crypto::aws_lc_rs::default_provider()` + `with_platform_verifier()`）。
- `crates/danmaku/src/output/xml.rs:1-11` — 输出格式声明（B站兼容 `d` 标签 + 扩展 `s`/`o` 标签）；`:31-48` `XmlWriterConfig`（`save_raw / save_detail / save_interval`）；`:124-182` `XmlWriter`；`:183-254` `write_event`；`:316-414` `write_chat` / `write_gift` / 通知写入；`:420-450` `finish` / `rename`。
- `crates/danmaku-factory/src/lib.rs:16-46` — `version` + 三个转换入口；`src/api.rs:18-83` `ConvertOptions` / `ConvertStats`；`:91-162` `ErrorKind` / `ConvertError`；`src/native/*` — `parse.rs`(769)、`layout.rs`(1646)、`writer.rs`(283)、`number.rs`(316)、`special.rs`(268)、`transaction.rs`(401)、`limits.rs`(140)。
- `crates/biliup-cli/src/server/core/live.rs:320-350` — `danmaku_client(...)` 把配置转成 `RustDanmakuClient::new(RecorderConfig)`，并把 `live_tx` 广播接到 `danmaku-client`（crate 别名见 `crates/biliup-cli/Cargo.toml:16`）。
- `crates/biliup-cli/src/server/api/live_preview.rs:526/566` — `get_live_danmaku` / `get_live_danmaku_multi`（SSE 推送实时弹幕）；`:611-658` 订阅 `broadcast::Receiver<DanmakuEvent>` 并 `Sse::new(stream)`。
- `crates/biliup-cli/src/server/common/processing/danmaku.rs`(902) + `danmaku_tests.rs`(641) — 录制后弹幕处理。
- `crates/biliup-cli/src/server/api/danmaku_density.rs:1-44` — 弹幕密度曲线端点（路由 `router.rs:339-342`）。

### 复现命令
```bash
cd <repo>/biliup
rg -n "pub trait Platform" -A 55 crates/danmaku/src/protocols/mod.rs
rg -n "DEFAULT_WS_URL|getDanmuInfo|AUTH_REPLY|HEARTBEAT_REPLY" crates/danmaku/src/protocols/bilibili.rs
rg -n "aws_lc_rs" crates/danmaku/src/client.rs
```

### 数据流 / 调用链
录制侧：`live::danmaku_client`（`live.rs:320`）→ `danmaku::DanmakuRecorder::start`（`client.rs:197`）→ `create_platform`（`protocols/mod.rs:285`）→ `get_connection_info`（B站：`bilibili.rs:756`）→ WS 连接（`client.rs:787`）→ `decode_recording_message`（`bilibili.rs:797`）→ `XmlWriter::write_event`（`xml.rs:183`）→ 落 `.xml` 文件。
预览侧：同一条 `broadcast::Sender<DanmakuEvent>`（`live.rs:324/345-347`）→ `GET /v1/danmaku?ids=...` SSE（`live_preview.rs:566`）→ 前端 `app/lib/danmaku-feed.ts:65` 的 `EventSource`。
转 ASS：`danmaku_factory::convert_xml_to_ass`（`crates/danmaku-factory/src/lib.rs:22`），被 `server/common/processing/danmaku.rs` 调用（推断：该文件 902 行承担录后弹幕处理，未见完整调用点，标注为推断）。

### 风险点
- `Platform` trait 没有任何「发送」方法（`mod.rs:228-282`），要发弹幕必须新增方法或另起客户端，现有 trait 无法复用。
- `danmaku` 固定使用 `aws-lc-rs` 作为 rustls provider（`client.rs:777`），而 `biliup-cli` 直接依赖 `ring`（`Cargo.toml:103`）且 `iroh` 用 `tls-ring`；两套 provider 同时编进同一二进制（见维度 9）。
- B站心跳回包中的人气值被丢弃（`bilibili.rs:837-840`），没有在线人数/热度数据流。
- XML 写入器允许 `save_raw` 落原文（`xml.rs:31-38`），原文可能含完整用户标识，属于隐私面。

### UNKNOWN
- 与 `bilistream` 的协议/输出格式差异：`bilistream` 仓库不在本任务范围（工作区纪律 + 任务书只给 `biliup`），**未对照，UNKNOWN**。
- `crates/danmaku` 是否覆盖 B站「表情包/大航海」全部 `cmd`：只核对了 `decode_notifications` 的分支，具体 cmd 清单未穷举，`UNKNOWN`。

---

## 6. 数据库、配置与持久化体系

### 结论
持久化是**两个独立 SQLite 库 + 文件目录约定**：主库 `data/data.sqlite3`（sqlx `Migrator`，19 个迁移，ormlite 0.24 做模型映射，连接池上限 2、文件权限 0600），控制面库 `data/fleet.sqlite3`（独立 `fleet_migrations/`，7 个迁移）；配置来源二选一（`--config` 的 toml/yaml 文件，或数据库 `configuration` 表里的 `config` 行），没有环境变量覆盖层，也没有 `data/` 之外的可配置数据根。

### 相关文件
- `crates/biliup-cli/src/server/infrastructure/connection_pool.rs:3-5` — sqlx `Migrator`/`SqlitePoolOptions`；`:74-87` `new_pool`（`sqlx::migrate!()` + `reconcile_applied_migrations` + `migrator.run`）；`:93-102` `new_pool_with`（独立库，直接用给定 Migrator，不做校验和对齐）；`:104-157` `connect`（建父目录、`sqlite://`、Unix `0600` 收紧 `.db/-wal/-shm`、`max_connections(2)`）。
- `crates/biliup-cli/src/server/infrastructure/connection_pool.rs:159-330` — 历史迁移校验和对齐逻辑（CRLF/旧摘要白名单），`:342-366` CRLF 摘要计算。
- `crates/biliup-cli/src/lib.rs:119-121` — 主库固定路径 `data/data.sqlite3`。
- `crates/biliup-cli/src/server/fleet/mod.rs:58-63` — `FLEET_MIGRATOR = sqlx::migrate!("./fleet_migrations")`、`FLEET_DB = "data/fleet.sqlite3"`、`NODE_FILE = "data/node.json"`、`DEFAULT_RELAY_PORT = 19160`。
- `crates/biliup-cli/build.rs:11` — `const MIGRATION_DIRS: &[&str] = &["migrations", "fleet_migrations"]`（迁移字节参与校验和，改一行就等于改历史）。
- `crates/biliup-cli/migrations/1_initial.sql:1/29/40/64/75` — 初始 5 表：`uploadstreamers`、`streamerinfo`、`livestreamers`、`filelist`、`configuration`。
- `crates/biliup-cli/migrations/6_web_users.sql:7-17` — `web_users`（`role` CHECK 三角色、`session_version`、`last_login_at`），`:19-22` 把旧单管理员迁进来。
- `crates/biliup-cli/migrations/7_clip_workbench.sql:10-29` — `streamerinfo` RENAME 为 `stream_sessions`、`filelist.streamer_info_id` RENAME 为 `session_id`、新建 `segments`。
- `crates/biliup-cli/migrations/8_segment_retention.sql:8-20` — `segments.delete_after`、`segment_pins`。
- `crates/biliup-cli/migrations/9_markers.sql:7-19` — `markers`。
- `crates/biliup-cli/migrations/10_clips.sql:10-35` — `clips`；`11_clip_submit_guard.sql:7-9` 投稿守卫列；`12_auto_clip_jobs.sql:14-40` `auto_clip_jobs`；`13_clip_suggestions.sql:11-31` `clip_suggestions`；`14_auto_clip_job_estimate.sql:3` 估算列。
- `crates/biliup-cli/migrations/15_service_feature_baseline.sql:19/41/45/55/58/67/82/87/99/104` — `douyu_cookie_keeper`、`segments.recorded_at_ms`、`stream_session_ids`、`stream_sessions.kind`、`session_group_members`、`session_merge_candidates`、`render_recipes`、`render_assets`、`render_recipe_assets`、`render_jobs`；`:132-165` `render_sources`、`render_job_assets`、`upload_observation_tasks`、`upload_observation_files`。
- `crates/biliup-cli/migrations/16_room_listing_index.sql`、`17_processed_video_sources.sql:5-11`（`processed_video_sources`）、`19_recording_pause.sql:1`（`livestreamers.recording_paused`）。
- `crates/biliup-cli/migrations/18_editor_projects.sql` — 编辑器域 30 张表/索引：`:5 editor_projects`、`:16 editor_revisions`、`:24 editor_sources`、`:33 editor_suggestion_uses`、`:44 editor_assets`、`:56 editor_resources`、`:68 editor_brand_files`、`:80 editor_sound_folders`、`:85 editor_sound_files`、`:94 editor_provider_keys`、`:100 editor_model_settings`、`:106 editor_graphics`、`:115 editor_project_fonts`、`:130 editor_recent_media`、`:141 editor_agent_threads`、`:145 editor_agent_turns`、`:161 editor_agent_edits`、`:170 editor_agent_plans`、`:176 editor_agent_images`、`:186 editor_agent_files`、`:203 editor_exports`、`:224 output_covers`、`:238 output_publications`、`:259 editor_generation_jobs`、`:274 editor_shaders`、`:285 editor_analysis_profiles`、`:296 editor_analysis_restores`、`:311 editor_resource_state`、`:333 editor_web_sources`、`:345 editor_downloads`、`:369 editor_revision_notes`、`:382 editor_history_cursor`、`:389 editor_history_links`。
- `crates/biliup-cli/fleet_migrations/1_fleet.sql:7/16/32` — `fleet_identity`、`fleet_nodes`、`fleet_join_tokens`；`2_rooms.sql:7/41/70` — `fleet_templates`、`fleet_rooms`、`fleet_node_accounts`；`3_config.sql:8/16` — `fleet_config`、`fleet_nodes.config_override`；`4_labels.sql:4` — `required_labels`；`5_ha.sql:6/27` — `ha_pair`、`ha_sessions`；`6_ha_role.sql:4` — `ha_pair.leader_node_id`；`7_override_segment_time_placeholder_null.sql`。
- `crates/biliup-cli/src/server/config.rs:21-24` — `Config`（`bon::Builder + serde + struct_patch::Patch`）；`:26-585` 全量配置字段（下载器、分段、上传池、平台 cookie/CDN、auto_clip、preview 等）；`:589-648` 默认值；`:729-750` `load`（只认 `.toml` / `.yaml` / `.yml`，其它扩展名报错）；`:753-755` `load_or_create`。
- `crates/biliup-cli/src/lib.rs:158-164` — 配置来源：给了 `--config` 就读文件，否则 `repositories::get_config(&conn_pool)`。
- `crates/biliup-cli/src/server/infrastructure/repositories.rs:86-99` — `get_config` 从 `configuration` 表读 `key = "config"` 的 JSON。
- `crates/biliup-cli/src/server/infrastructure/service_register.rs:23-26` — 目录常量：`CLIPS_DIR = "clips"`、`RENDERS_DIR = OUTPUT_DIR`（`common/processing/mod.rs:14` `"renders"`）。
- `crates/biliup-cli/src/server/workbench/mod.rs:5` — 关键帧索引缓存在 `data/index/`。
- `crates/biliup-cli/src/server/fleet/layers.rs:216-...` — 「Fleet 全局 ⊕ 节点覆盖」配置合并（`merge(live, base, delivered)`）。
- `crates/biliup-cli/src/server/infrastructure/models/{live_streamer,upload_streamer,hook_step}.rs` — ormlite 模型（`#[ormlite(table = ...)]`、JSON 列）。
- `schemas/editor/project.schema.json`、`schemas/editor/edit-ops.schema.json` — 编辑器工程/编辑操作的 JSON Schema（`crates/biliup-cli/Cargo.toml:34` 的 `jsonschema` 用于离线校验）。

### 复现命令
```bash
cd <repo>/biliup
rg -n "CREATE TABLE|ALTER TABLE|CREATE INDEX" crates/biliup-cli/migrations | wc -l
rg -n "new_pool|sqlx::migrate!|max_connections" crates/biliup-cli/src/server/infrastructure/connection_pool.rs
rg -n "pub fn load|toml|yaml" crates/biliup-cli/src/server/config.rs | head
```

### 数据流 / 调用链
启动：`serve_on`（`lib.rs:119`）→ `ConnectionManager::new_pool`（`connection_pool.rs:74`）→ `sqlx::migrate!()`（`:78`）→ `migrator.run`（`:82`）。
配置：`Config::load(path)`（`config.rs:729`）或 `repositories::get_config`（`repositories.rs:86`）→ `Arc<RwLock<Config>>`（`lib.rs:175`）→ `ServiceRegister.config`（`service_register.rs:37`）→ 各 API 的 `get_configuration/put_configuration`（`router.rs:310-315`）。
控制面：`fleet::start`（`lib.rs:197`）→ `FLEET_MIGRATOR`（`fleet/mod.rs:59`）→ `data/fleet.sqlite3`；节点身份写 `data/node.json`（`node_cli.rs:10-21`）。

### 风险点
- 「已发布的迁移文件是只读历史」（`connection_pool.rs:28` 注释）：任何改动都会造成 SHA-384 校验和不匹配；`reconcile_applied_migrations` 只放行白名单里的两类历史差异（`:159-330`），改迁移很可能直接启动失败。
- 主库连接池上限 2（`:149-151`），所有 API + 后台任务共享；长事务或扫描会互相阻塞。
- 配置只有「文件 or 数据库」二选一（`lib.rs:158-164`），没有合并层；`--config` 模式下 `PUT /v1/configuration` 的写入不会回写文件（推断：未追 `configuration.rs` 的写路径，标注推断）。
- 数据目录全部相对 cwd（`data/`、`clips/`、`renders/`、`data/index/`），换工作目录等于换整套数据。

### UNKNOWN
- `data/data.sqlite3` 是否存在启动时的自动备份/轮转：未检索到相关代码，`UNKNOWN`。
- 编辑器工程数据（`editor_*`）的体积与清理策略：未核对 retention 是否覆盖这些表，`UNKNOWN`。

---

## 7. 后端 HTTP/WebSocket API 与安全机制

### 结论
Web 服务是 **axum 0.8.9**（`tower-http` 提供 CORS/静态文件、`axum-login 0.18` + `tower-sessions`(SQLite store) 做会话认证、`rust-embed` 把 Next.js 静态导出嵌进二进制）；路由以 `/v1/*` 为主，`router.rs` 内 152 处 `.route(` 调用（其中 109 处是单行字面路径），另有 `auth/web_users/fleet/fleet_ha/douyu_validation` 各自独立的 `router()` 通过 `.merge()` 叠加；实时通道是 2 个 WebSocket（`/v1/ws/logs`、`/v1/ws/live-rates`）+ 3 个 SSE（直播预览、实时弹幕），其余靠前端 SWR 轮询。

### 相关文件
- `crates/biliup-cli/src/server/router.rs:57` — `pub fn router(service_register: ServiceRegister) -> Router<()>`；`:374` `.with_state(service_register)`。
- `crates/biliup-cli/src/server/router.rs:59-371` — 主路由表（活动事件、文件、上传队列、主播、预览、弹幕、场次、切片、渲染、编辑器（约 51 条 `/v1/editor/*`）、配置、自动切片、用户、B站代理、二维码登录、静态文件）。
- `crates/biliup-cli/src/server/router.rs:373` — `.merge(crate::server::api::douyu_validation::router())`。
- `crates/biliup-cli/src/server/router.rs:377-384` — `no_store` 中间件（`/v1/configuration` 用，禁止缓存凭据）。
- `crates/biliup-cli/src/server/router.rs:371` — `/static/{path}`；`:386-401` `using_serve_file_from_a_route`；`:409-476` `resolve_static_path`/`resolve_media_path`（拒绝 `/`、``、`..`、绝对路径、越界符号链接，只放行 6 种媒体扩展名与 3 个日志文件，清单在 `:54-55`）。
- `crates/biliup-cli/src/server/api/mod.rs:1-58` — API 模块清单与每模块职责注释（fleet、HA、preview、renders、sessions、spa、ws 等）。
- `crates/biliup-cli/src/server/app.rs:80-91` — 路由组装：`router(...)` + `/v1/ws/logs` + `fleet.router()` + `fleet.guard()` + `with_optional_auth` + `Extension(fleet.capability())` + `auth_layer` + `development_cors()` + `fallback(static_handler)`。
- `crates/biliup-cli/src/server/app.rs:137-158` — `development_cors`：仅放行 `http://localhost:3000`、`allow_credentials(true)`、暴露 5 个自定义头。
- `crates/biliup-cli/src/server/app.rs:162-172` — `with_optional_auth`：`--auth` 开时 `route_layer(require_permission)` + `admin_router` + `me_router` + `auth::router`；关时 `route_layer(unrestricted)`。
- `crates/biliup-cli/src/server/api/access.rs:28-51` — `Caller`（`can / can_access / revoked`）；`:104` `forbidden`；`:113` `require_permission`；`:147` `unrestricted`（视为超管）。
- `crates/biliup-cli/src/server/infrastructure/permissions.rs:13-16` — `Role::{Admin, Operator, Viewer}`；`:75-110` — `Permission::{StreamerView, PreviewView, RecordingControl, StreamerEdit, StreamerHooks, UploadSubmit, TemplateEdit, AccountManage, ConfigView, ConfigEdit, LogView, FileView, UserManage, ClipEdit, NodeManage}`；`:141` 起是「路径 → 权限点」的集中映射。
- `crates/biliup-cli/src/server/api/auth.rs:9-15` — 认证路由（login/register/biliup/logout）。
- `crates/biliup-cli/src/server/api/web_users.rs:21-31` — `/v1/web-users*`、`/v1/me`、`/v1/me/password`；`:36` 未启用认证时的 `unrestricted_me_router`；`:242-243` 测试里 merge `me_router()` 与 `auth::router()`。
- `crates/biliup-cli/src/server/api/fleet.rs:35-114` — 控制面路由（`/v1/fleet/nodes`、`join-tokens`、`local-node`、`rooms/{id}/pause`、`accounts`、`alerts`、`summary`、`ha/*`、`/v1/node/revoked*`），28 处 `.route(`。
- `crates/biliup-cli/src/server/api/ws.rs:26-53` — `ws_logs`（`WebSocketUpgrade` + Origin 校验，失败返回 403）；`:55` Origin 校验函数；`:89-207` 日志跟随（先发最后 50 行，再增量读）。
- `crates/biliup-cli/src/server/api/live_rates.rs` — `/v1/live-rates` 与 `/v1/ws/live-rates`（`router.rs:131-132`）。
- `crates/biliup-cli/src/server/api/live_preview.rs:28` — `axum::response::sse::{Event, KeepAlive, Sse}`；`:103` `get_live_stream`（HTTP 预览流）；`:210` `release_live_stream`；`:375` `get_live_url`；`:526/566` 弹幕 SSE；`:649` `Sse::new(...)`；预览租约在 `crates/biliup-cli/src/server/api/live_preview/lease.rs:1-12`（页面会话/连接心跳）。
- `crates/biliup-cli/src/server/api/spa.rs:9-11` — `#[derive(Embed)] #[folder = "../../out/"] struct Assets`；`:14-40` SPA 静态处理（尝试 `<path>.html` 再退回资源）；`:43-48` 首页。
- `crates/biliup-cli/src/server/api/system_stats.rs:1-91` — `/v1/system-stats`（CPU/内存/磁盘/网速）。
- `crates/biliup-cli/src/server/api/redact.rs`（247 行）、`infrastructure/policy.rs`（191 行）— 非超管的数据脱敏与授权决策点。
- `crates/biliup-cli/tests/serve_on_listener.rs`、`crates/biliup-cli/tests/tools_endpoint.rs` — 服务层集成测试。

### 路由分组（按 `router.rs` 前缀统计，行号为该组首条）
| 组 | 代表路径 | 位置 |
| --- | --- | --- |
| 活动/文件 | `/v1/activity-events`、`/v1/files/location`、`/v1/upload-queue` | `router.rs:59-70` |
| 主播 | `/v1/streamers`、`/v1/streamers/{id}/{pause,cover,avatar,live-url,danmaku}` | `router.rs:107-127` |
| 概览/分页 | `/v1/overview`、`/v1/streamers/page` | `router.rs:94-99` |
| 预览/弹幕/码率 | `/v1/live*`、`/v1/ws/live-rates`、`/v1/danmaku` | `router.rs:128-132` |
| 场次 | `/v1/sessions*`（含 keyframes/media/thumb/clips） | `router.rs:134-150`、`247-300` |
| 切片 | `/v1/clips/*`、`/v1/publish-jobs/*` | `router.rs:261-308` |
| 渲染/输出 | `/v1/renders*`、`/v1/render-*`、`/v1/outputs/*` | `router.rs:158-166`、`287-296` |
| 编辑器 | `/v1/editor/*`（约 51 条） | `router.rs:153-243` |
| 配置 | `/v1/configuration`（GET/PUT，`no_store`） | `router.rs:310-315` |
| 自动切片 | `/v1/auto-clip/*`、`/v1/sessions/{id}/auto-clip`、`suggestions` | `router.rs:317-342` |
| 账号/模板 | `/v1/streamer-info*`、`/v1/upload/streamers*`、`/v1/users*` | `router.rs:344-360` |
| B站 | `/bili/archive/pre`、`/v1/get_qrcode`、`/v1/login_by_qrcode` | `router.rs:362-365` |
| 运维 | `/v1/status`、`/v1/tools`、`/v1/uploads`、`/static/{path}` | `router.rs:367-371` |
| Fleet/HA | `/v1/fleet/*`、`/v1/node/revoked*` | `api/fleet.rs:35-114` |
| Web 用户 | `/v1/web-users*`、`/v1/me*` | `api/web_users.rs:21-36` |
| 认证 | `/v1/users/{login,register,biliup}`、`/v1/logout` | `api/auth.rs:11-15` |
| 日志 WS | `/v1/ws/logs` | `app.rs:81` |

### 复现命令
```bash
cd <repo>/biliup
rg -c "\.route\(" crates/biliup-cli/src/server/router.rs    # 152
rg -n "Sse|WebSocketUpgrade|EventSource" crates app | head
rg -n "Permission::|require_permission" crates/biliup-cli/src/server/api/access.rs | head
```

### 数据流 / 调用链
请求 → `development_cors` → `auth_layer`（`app.rs:89`）→ `route_layer(require_permission)`（`app.rs:165`）→ handler（`router.rs` 各条）→ `ServiceRegister`（`FromRef`，`service_register.rs:30`）→ Repositories/Workbench → SQLite。
未命中路由 → `fallback(static_handler)`（`app.rs:91`）→ `spa::static_handler`（`spa.rs:14`）→ 嵌入的 `../../out/` 资源。
实时：弹幕 `broadcast` → SSE（`live_preview.rs:649`）；日志 WebSocket 直接 tail 文件（`ws.rs:212-231`）。

### 风险点
- `/v1/configuration` 含账号凭据，仅靠 `no_store` + `config.view/config.edit` 权限点；`unrestricted` 模式（未开 `--auth`）下任何本机/反代可达者都是超管（`app.rs:168-171`）。
- `/static/{path}` 是「目录 basename + 扩展名白名单」模型（`router.rs:441-476`），与媒体目录耦合；新增媒体类型或日志文件名要同时改白名单。
- CORS 只放行 `http://localhost:3000`（`app.rs:147`），远程开发前端会被浏览器拦；WebSocket 另有 Origin 校验（`ws.rs:55`）。
- 路由层权限是「默认拒绝」的集中映射表（`permissions.rs:141` 起）；新增路由若不同步更新映射，会被 `require_permission` 拒绝（严格模式）——`access.rs` 内有 62 处 `.route(`用于权限矩阵测试的路由搭建。

### UNKNOWN
- 是否存在请求体大小/速率限制的全局中间件：只见个别路由的 `DefaultBodyLimit`（如 `router.rs:161/207/208/236`），全局限流未见，`UNKNOWN`。
- TLS 终止：服务本身只讲明文 HTTP（`app.rs:62-68` 注释），是否由外部反代承担 TLS 取决于部署，仓库内无内置 TLS 监听。

---

## 8. 前端 WebUI 与 Tauri 桌面端架构

### 结论
WebUI 是 **Next.js 16.3.5 App Router + React 19.3.0 + Semi Design 2.103.0 + SWR 2.5.1**，`next.config.js` 配 `output: "export"` 纯静态导出到 `out/`，由 Rust 侧 `rust-embed` 编进二进制（`spa.rs:10`）；状态用 SWR + 本地 `use-*` hooks，没有 Redux/Zustand，也**没有 i18n 框架**（`<html lang="zh-Hans">` 写死，`layout.tsx:11`）；Tauri 端是 Tauri 2.11.6 外壳，内置 `biliup-cli` 作为库，在进程内起真实 HTTP 服务，再让 WebView 导航到 `http://127.0.0.1:<port>/`。

### 相关文件
- `package.json:5-14` — scripts（`dev/build/start/lint` + `predev`/`prebuild` 的 `prepare:editor`、`prepare:jassub`）。
- `package.json:15-33` — 运行时依赖：`@douyinfe/semi-ui`/`semi-icons` 2.103、`next ^16.3.5`、`react`/`react-dom ^19.3.0`、`swr ^2.5.1`、`artplayer 5.4.0`、`hls.js 1.7.3`、`mpegts.js 1.8.2`、`jassub 2.5.18`、`qrcode.react`、`uplot`、`react-json-tree`、`typegpu 0.12.6`、`ajv 8.20.0`。
- `package.json:34-44` — devDependencies（`typescript ^6.0.3`、`sass`、`eslint 9` + `eslint-config-next`）。
- `package-lock.json` — 实际锁定版本：next 16.3.5、react/react-dom 19.3.0、semi-ui 2.103.0、swr 2.5.1、typescript 6.0.3、artplayer 5.4.0、jassub 2.5.18、hls.js 1.7.3。
- `next.config.js:4-9` — `output: "export"`、`images.unoptimized: true`、`agentRules: false`。
- `tsconfig.json`（783 字节）— 路径别名与编译目标（未逐行引用）。
- `app/layout.tsx:1-35` — 根布局：`use client`、`react19-adapter`、首屏主题内联脚本、`lang="zh-Hans"`。
- `app/(app)/layout.tsx:45-152` — 侧栏信息架构：5 组 10 项 `NAV_GROUPS`（概览/监控大屏、直播管理/直播场次/剪辑台/压制与导出、投稿管理/上传队列/B站稿件、运行状态/空间配置、任务平台/用户管理），每项带 `perm: Permission`；`:155-165` `EXTRA_PAGE_PERMS`（子页面权限）；`:170-179` `pagePermission`。
- `app/(app)/**/page.tsx` — 页面路由：`archives`、`changelog`、`dashboard(+secrets)`、`live`、`logviewer`、`monitor`、`nodes(+config/room/template/ha)`、`outputs`、`renders`、`replay`、`runtime(+logs)`、`sessions`、`status`、`streamers(+editor)`、`upload-manager(+add/edit)`、`upload-queue`、`users`、`workbench(+projects)`；登录页在 `app/(auth)/login`。
- `app/lib/api-streamer.ts:9` — `API_BASE + input` 的 `fetch(..., { credentials: "include" })` 包装；`:31` `fetcher`（SWR 全局 fetcher）。
- `app/lib/` — 45 个数据/逻辑模块：`use-dashboard.ts`、`use-fleet.ts`、`use-live-rates.ts`、`use-system-stats.ts`、`use-me.ts`、`renders.ts`、`sessions.ts`、`clips.ts`、`publish.ts`、`auto-clip.ts`、`danmaku-feed.ts`（SSE `EventSource`）、`preview-lease.ts`、`editor/*`（agent/analysis/api 等）。
- `app/ui/` — 组件目录：`auto-clip`、`AvatarCard`、`editor`、`outputs`、`plugins`、`publish`、`renders`、`runtime`、`shell`、`StreamerActions`、`upload-queue`。
- `app/lib/use-dashboard.ts:196-201` — SWR + `refreshInterval` 的轮询刷新模式；`renders.ts:80` `refreshInterval: 2000`。
- `tauri-app/src-tauri/Cargo.toml:2-5` — `biliup-desktop` 1.3.5、`edition = "2021"`；`:9-14` `crate-type = ["staticlib","cdylib","rlib"]`；`:20-27` `tauri 2` / `tauri-plugin-single-instance` / `tauri-plugin-dialog` / `biliup-cli = { path = "../../crates/biliup-cli" }`；`:33-35` 独立 workspace。
- `tauri-app/src-tauri/Cargo.lock` — 实际版本：`tauri 2.11.6`、`wry 0.55.1`、`tao 0.35.3`、`tauri-plugin-dialog 2.7.3`、`tauri-plugin-single-instance 2.4.5`。
- `tauri-app/src-tauri/tauri.conf.json:6-8` — `build.frontendDist = "../static"`；`:15-19` bundle resources 把 `crates/biliup-cli/assets/render-tools/` 打进 `render-tools/`；`:20` `targets: "all"`。
- `tauri-app/src-tauri/src/main.rs:4-6` — 转 `biliup_desktop_lib::run()`。
- `tauri-app/src-tauri/src/lib.rs:46-95` — `run()`：`tauri::Builder` + 单实例插件 + dialog 插件 + `setup`（建 1280x800 窗口，非主线程确定数据目录）。
- `tauri-app/src-tauri/src/lib.rs:99-208` — `start()`：`set_current_dir(data_dir)`、`init_tracing_with`、绑定本地 listener、`ServeOptions { user_cookie: "cookies.json", listener, shutdown, ffmpeg, render_tools_dir, .. }`、`async_runtime::spawn(entry::serve(options))`。
- `tauri-app/src-tauri/src/lib.rs:211-240` — 轮询 `web_ui_ready(port)`（200ms 间隔、`STARTUP_TIMEOUT`），就绪后 `window.navigate("http://127.0.0.1:{port}/")`。
- `tauri-app/src-tauri/src/data_dir.rs`（449 行）— 数据目录解析与旧目录迁移。

### 复现命令
```bash
cd <repo>/biliup
rg -n "output|unoptimized" next.config.js
rg -n "href: '/|perm:" "app/(app)/layout.tsx" | head -30
rg -n "rust_embed|folder =" crates/biliup-cli/src/server/api/spa.rs
rg -n "entry::serve|WebviewUrl|navigate" tauri-app/src-tauri/src/lib.rs
```

### 数据流 / 调用链
构建：`npm run build`（`package.json:7`，`prebuild` 先跑 `scripts/prepare-editor.mjs`、`prepare-jassub.mjs`）→ `next build` 产出 `out/` → `rust-embed` 在编译期嵌入（`spa.rs:10` `../../out/`）→ 未命中路由回落 `static_handler`（`app.rs:91`）。
运行时：浏览器 → `fetch(API_BASE + "/v1/...")`（`api-streamer.ts:9`，带 cookie）→ axum 路由；长连接走 `EventSource("/v1/danmaku?ids=...")`（`danmaku-feed.ts:65`）与 WebSocket（码率/日志）。
桌面端：Tauri `setup` → 数据目录 → `entry::serve`（进程内 axum）→ WebView 导航到本地 HTTP（`lib.rs:234-240`）；退出事件 `RunEvent::Exit` → `stop_server`（`lib.rs:85-88`）。

### 风险点
- 前端是**静态导出**：没有 Next 服务端运行时，任何 SSR/Route Handler 能力都不可用；新增依赖若需要服务端渲染会在 `next build` 阶段失败。
- `rust-embed` 的 `folder = "../../out/"`（`spa.rs:10`）意味着 Rust 编译前必须先产出 `out/`；干净检出直接 `cargo build` 会因缺目录失败（推断，未实测构建）。
- 前端无 i18n 框架，界面文案硬编码中文；新增多语言要引入框架并改所有页面。
- Tauri 与 CLI 是**两个独立 workspace**（`tauri-app/src-tauri/Cargo.toml:33-35`），依赖版本不会随根 workspace 统一升级。
- 桌面端把 `cookies.json` 固定放在数据目录（`lib.rs:181`），与 Web 的 `configuration.bilibili-cookies` 是同一份凭据的两条引用路径。

### UNKNOWN
- `app/` 的完整构建是否在 CI 中执行 `npm run build`：`test.yml` 里 node 仅用于 `stream-gears` 测试准备（见维度 9），未确认 WebUI 构建任务，`UNKNOWN`。
- 前端 debounce/虚拟列表等性能实现的具体覆盖：未逐文件核对，`UNKNOWN`。

---

## 9. 构建、打包、测试与外部依赖

### 结论
Rust 侧 4 个 crate 全部 `edition = "2024"`，桌面端独立 workspace 仍是 `edition = "2021"`，全仓无 `rust-version`/`rust-toolchain`；TLS 栈**全部是 rustls**（无 `native-tls`、无 `openssl-sys`），但**同时编入两套 crypto provider**（`aws-lc-rs` 与 `ring`），并且 `reqwest 0.12.28` 与 `0.13.4` 两个大版本共存；构建产物有 3 条独立链路（Cargo 二进制、maturin 的 Python wheel、Tauri 桌面包），CI 用 `cargo test --locked --workspace`。

### 相关文件（语言/工具链/依赖）
- `crates/biliup/Cargo.toml:4`、`crates/biliup-cli/Cargo.toml:4`、`crates/stream-gears/Cargo.toml:4`、`crates/danmaku/Cargo.toml:4`、`crates/danmaku-factory/Cargo.toml:4` — 全部 `edition = "2024"`。
- `tauri-app/src-tauri/Cargo.toml:5` — 桌面端 `edition = "2021"`，`:33-35` 独立 workspace（不继承根 profile，`:36-40` 自行重复 release 配置）。
- 全仓 `rg -n "rust-version" **/Cargo.toml` 无输出；仓库根 `ls -a | rg toolchain` 无输出 → 无 MSRV 声明（`UNKNOWN`）。
- `Cargo.lock`（750 个 `[[package]]`，`rg -c "^name = "` 计数）实测版本：`axum 0.8.9`、`sqlx 0.8.6`、`reqwest 0.13.4` **与** `reqwest 0.12.28`、`rustls 0.23.41`、`aws-lc-rs 1.17.1`、`ring 0.17.14`、`tokio-rustls 0.26.4`、`tokio-tungstenite 0.29.0`、`rustls-platform-verifier 0.7.0`、`webpki-roots 0.26.11 + 1.0.8`、`iroh 1.2.0`、`pyo3 0.27.2`。
- `Cargo.lock` 反向依赖（用 python3 + tomllib 计算）：`aws-lc-rs <= rustls 0.23.41, rustls-webpki, quinn-proto`；`ring <= biliup-cli 1.3.5, rustls 0.23.41, quinn-proto, iroh 相关`；`native-tls`/`openssl`/`openssl-sys` **无任何反向依赖**（仅有 `openssl-probe`，被 `rustls-native-certs` 使用）。
- 根 `Cargo.toml:40` 定义 `reqwest 0.13.4`（`cookies/form/query`）；`crates/biliup-cli/Cargo.toml:61` 追加`json/multipart`，`crates/biliup/Cargo.toml:42` 追加 `charset/http2/brotli/gzip/json/stream`；`crates/biliup-cli/Cargo.toml:64` `sqlx` 用 `runtime-tokio-rustls`；`:87` `tokio-tungstenite 0.29`；`:98` `iroh` 用 `tls-ring`。
- `crates/danmaku/Cargo.toml:54-56` — `tokio-tungstenite` 的 `rustls-tls-native-roots` + `rustls`(aws-lc-rs) + `rustls-platform-verifier`；`crates/danmaku/src/client.rs:776-785` — 显式 `aws_lc_rs::default_provider()`。
- `crates/biliup-cli/Cargo.toml:103` — `ring = "0.17.14"`（直接依赖，用于 fleet 相关）。
- `crates/biliup-cli/Cargo.toml:21-29` — 7 个 rust-srec git 依赖，同一 `rev`。

### 相关文件（打包/CI/测试）
- `Dockerfile:2-21` — 阶段 1 `node:lts AS webui-builder`（拷贝仓库、构建 WebUI）；`:23-28` 阶段 2 `rust:latest AS binary-builder`（下载并 SHA256 校验 NotoSansSC/NotoEmoji 字体后 `cargo build --locked --release -p biliup-cli --bin biliup`）；`:30-121` 运行镜像 `python:3.13-slim-trixie`（`pip3 install yt-dlp>=2025.7.21 streamlink>=7.5.0`，apt 装编码/媒体依赖，拷入二进制与 `crates/biliup-cli/assets/render-tools`）；`:121-124` `ENTRYPOINT ["biliup"]` + `CMD ["server","--bind","0.0.0.0","--auth"]`。
- `docker-compose.yml:1-13` — 镜像 `ghcr.io/biliup/caution:latest`、端口 `${BILIUP_PORT:-19159}:19159`、卷 `${BILIUP_DATA:-./data}:/opt`、`command: server --bind 0.0.0.0 --auth`。
- `.github/workflows/test.yml:13-58` — `rust` job：node 20、`dtolnay/rust-toolchain@stable`、`cargo test --locked --workspace`；`:60-70+` 另一个 job（python/wheel 相关，未逐行引用）。
- `.github/workflows/ci.yml:37-38` — `cargo` 相关 job 同样用 stable 工具链（79 行文件）。
- `.github/workflows/release.yml`(268)、`docker-publish.yml`(189)、`desktop-publish.yml`(140)、`npm-publish.yml`(66)、`docs-publish.yml`(46) — 5 条发布链路。
- `crates/stream-gears/pyproject.toml:1-19` — maturin 构建 `stream_gears` 扩展、PyPI 包名 `biliup`、`requires-python >= 3.9`。
- `npm/`（`biliup/bin/biliup.js`、`platforms/{darwin-arm64,linux-arm64-gnu,linux-arm-gnueabi,linux-x64-gnu,linux-x64-musl,...}`、`scripts/`、`tests/`）— npm 分发预编译二进制。
- `scripts/prepare-editor.mjs`、`scripts/prepare-jassub.mjs` — 前端构建前置脚本。
- `crates/biliup-cli/assets/render-tools/` — ffmpeg/字体等随包资源（`tauri.conf.json:17-19` 也引用）。
- 测试规模：1602 处 `#[test]`/`#[tokio::test]`；`crates/biliup/tests/console_detection.rs`、`crates/biliup-cli/tests/*.rs`、`crates/danmaku-factory/tests/{golden,errors,in_process,differential}`、`crates/stream-gears/tests/test_{smoke,package,errors}.py`（37 个 Python 用例）。
- `.gitmodules:1-3` — 唯一子模块 `docs/themes/adidoks`（`https://github.com/aaranxu/adidoks.git`，当前 checkout `5c69827`）。
- `docs/config.toml` + `docs/content/{docs,blog,authors,privacy-policy}` — 文档站（Zola 风格主题 adidoks）。

### 复现命令
```bash
cd <repo>/biliup
rg -n "^edition" crates/*/Cargo.toml tauri-app/src-tauri/Cargo.toml
python3 - <<"PY"
import tomllib
d=tomllib.load(open("Cargo.lock","rb"))
for p in d["package"]:
    if p["name"] in ("aws-lc-rs","ring","rustls","reqwest","native-tls","openssl-sys"):
        print(p["name"], p["version"])
PY
rg -n "cargo test|rust-toolchain" .github/workflows/*.yml | head
```

### 数据流 / 调用链
Rust 二进制：`cargo build -p biliup-cli` → `target/release/biliup` → Docker 运行镜像（`Dockerfile:35`）/ Tauri bundle（`tauri.conf.json:15-19`）/ npm `platforms/*`。
Python 包：`maturin build`（`crates/stream-gears/pyproject.toml`）→ wheel（模块 `stream_gears.stream_gears`）→ PyPI 包 `biliup`。
WebUI：`npm run build` → `out/` → `rust-embed`（`spa.rs:10`）编入二进制，Docker 阶段 1 与 CI 各自构建。

### 风险点
- **双 crypto provider**：`rustls 0.23` 默认启用 `aws-lc-rs`，同时 `biliup-cli` 直接依赖 `ring`、`iroh` 走 `tls-ring`；同一进程里若某处用 `ClientConfig::builder()`（走进程默认 provider）而未显式指定，运行时会因「多个 provider 已编译」而需要显式选择（rustls 的 `CryptoProvider::install_default` 语义）。全仓 `rg "install_default|CryptoProvider"` **无命中**，只有 `danmaku/src/client.rs:777` 显式传入 provider（错误信息里以 `String::from_utf8` 等无关命中为主）。
- **两个 reqwest 大版本并存**（0.12.28 / 0.13.4）：类型不互通，cookie store / middleware / retry 只在 0.13 侧生效；新增 HTTP 客户端时要确认走哪个版本。
- `sqlx` 用 `runtime-tokio-rustls`，与 `native-tls` 无关；若有依赖隐式拉 `native-tls` 会引入 OpenSSL 系统库要求。当前 `Cargo.lock` 无 `native-tls`（事实）。
- 迁移文件字节参与校验和（`build.rs:1-20`），`--locked` + `sqlx::migrate!()` 意味着改迁移 = 改二进制行为 + 老库启动校验。
- Docker 运行镜像基于 `python:3.13-slim-trixie` 且运行时 `pip install yt-dlp/streamlink`，与 Rust 侧 `yt-dlp`/`streamlink` 子进程方案耦合（版本由镜像内 pip 决定）。

### UNKNOWN
- MSRV：无 `rust-version`，`UNKNOWN`（推断 edition 2024 需要较新 stable）。
- `aws-lc-rs` 在目标平台是否需要 cmake/NASM 等构建依赖：未在 CI 配置里确认，`UNKNOWN`。
- `test.yml` 第二个 job 的完整步骤：只读取了前 70 行，`UNKNOWN`。

---

## 10. 扩展点与架构约束（纯事实入口位置）

### 结论
新增能力的真实注册点集中在 11 处：workspace 成员表、CLI 枚举与 dispatch、API 路由表与权限映射、`ServiceRegister` 字段与构造、迁移目录、配置结构体、直播插件清单、下载器枚举与构造、弹幕平台分派、前端页面与侧栏、Tauri 启动参数。每一处都有既有同类实现可对照。

### 相关文件（按扩展类型）

**新 crate**
- `Cargo.toml:2-8` — `members` 数组；新增目录后加入此处，`version.workspace = true` 复用版本（对照 `crates/danmaku/Cargo.toml:3`）。

**新 CLI 子命令**
- `crates/biliup-cli/src/cli.rs:21-233` — `Commands` enum（每个变体上方 `///` 即 help 文案）。
- `crates/biliup-cli/src/entry.rs:142-259` — `dispatch` 的 `match`，每个命令对应一个 `uploader::*` / `*_cli::run` 调用。
- `crates/biliup-cli/src/cli.rs:235-260` — 子命令枚举 `UserAction` / `NodeAction` 的写法可直接照抄。
- `crates/biliup-cli/src/entry.rs:64-68` — `writes_log_file(command)`：决定哪些命令写日志文件（目前只有 `Server`）。

**新 API 路由**
- `crates/biliup-cli/src/server/router.rs:57-375` — 主表；handler 写在 `crates/biliup-cli/src/server/api/<module>.rs`，并在 `api/mod.rs:1-58` 注册模块。
- `crates/biliup-cli/src/server/api/mod.rs:1-58` — 模块与职责注释。
- `crates/biliup-cli/src/server/app.rs:80-86` — 需要独立 state/中间件的路由在此组装（`fleet.router()` 的写法见 `api/fleet.rs:35`）。
- `crates/biliup-cli/src/server/infrastructure/permissions.rs:141` 起 — 路径 → `Permission` 的集中映射；`:75-110` 权限点枚举。
- `crates/biliup-cli/src/server/api/access.rs:113` — 默认拒绝的 `require_permission` 中间件；`:28-51` `Caller`。
- `crates/biliup-cli/src/server/api/mod.rs` 之外的独立 router 先例：`api/douyu_validation.rs:13`、`api/auth.rs:9`、`api/fleet.rs:35`、`api/web_users.rs:21-36`。

**新后台服务 / 常驻任务**
- `crates/biliup-cli/src/server/infrastructure/service_register.rs:31-57` — `ServiceRegister` 字段（`Arc<...>` 持有句柄）。
- `crates/biliup-cli/src/server/infrastructure/service_register.rs:68-127` — 构造期 `tokio::spawn` / `spawn_*` 的既有写法（`ClipPublisher::spawn` `:103`、`spawn_room_cover_refresh` `:112`、`SystemMonitor::spawn` `:125`）。
- `crates/biliup-cli/src/server/infrastructure/service_register.rs:144-152` — `cleanup`：停机时的收尾顺序。
- `crates/biliup-cli/src/lib.rs:176-197` — 启动期任务的插入点（retention sweeper、auto_clip runner、fleet）。
- `crates/biliup-cli/src/server/core/monitor.rs:586-666` — 「每平台一个常驻 task」的模板。
- `crates/biliup-cli/src/server/core/download_manager.rs:39-59` — actor + channel 的模板。

**新数据库表 / 迁移**
- `crates/biliup-cli/migrations/` — 主库迁移，编号 `1_initial` … `19_recording_pause`；新增文件按序号命名（`build.rs:1-20` 会跟踪目录）。
- `crates/biliup-cli/fleet_migrations/` — 控制面独立库迁移（`1_fleet` … `7_override_segment_time_placeholder_null`）。
- `crates/biliup-cli/src/server/infrastructure/connection_pool.rs:78` — `sqlx::migrate!()`（主库）；`src/server/fleet/mod.rs:59` — `sqlx::migrate!("./fleet_migrations")`（fleet）。
- `crates/biliup-cli/src/server/infrastructure/models/` — ormlite 模型（`live_streamer.rs:9`、`upload_streamer.rs:9`、`hook_step.rs`），`#[ormlite(table=...)]` 与表名绑定。
- `crates/biliup-cli/build.rs:11` — 迁移目录白名单。

**新配置项**
- `crates/biliup-cli/src/server/config.rs:24-585` — `Config` 字段（`#[serde(default)]` + `#[builder(default = ...)]` + `#[patch(...)]` 三件套）。
- `crates/biliup-cli/src/server/config.rs:589-648` — 默认值函数。
- `crates/biliup-cli/src/server/config.rs:729-750` — 只接受 toml/yaml 的 `load`。
- 房间级覆盖：`crates/biliup-cli/src/server/infrastructure/models/live_streamer.rs:27-30`（`override` 列，`ConfigPatch`）+ `crates/biliup-cli/src/server/fleet/layers.rs:216` `merge`。

**新直播平台插件**
- `crates/biliup/src/downloader/live/mod.rs:77-96` — 实现 `LivePlugin`（`name/matches/check_stream`）。
- `crates/biliup/src/downloader/live/mod.rs:498-521` — 在 `builtin_plugins()` 里 `Arc::new(X::new())` 注册；`crates/biliup-cli/src/server/infrastructure/service_register.rs:82-84` 启动时逐个 `add_plugin`。
- 现有单平台范式：`crates/biliup/src/downloader/live/general.rs`（302 行）是最小实现。

**新下载器**
- `crates/biliup-cli/src/server/core/downloader.rs:124-145` — `DownloaderType`（serde `kebab-case`，即配置字符串）。
- `crates/biliup-cli/src/server/core/downloader.rs:148-181` — `DownloaderRuntime` + `from_type`。
- `crates/biliup-cli/src/server/core/downloader.rs:195-223` — `download`/`stop` 的分派。
- `crates/biliup-cli/src/server/core/live.rs:182-226` — 需要 `LiveStream` 才能构造的下载器的实际选择点。
- 现有实现目录：`crates/biliup-cli/src/server/core/downloader/{ffmpeg_downloader,stream_gears,streamlink,ytdlp,mesio,sync_downloader}.rs`。

**新弹幕平台**
- `crates/danmaku/src/protocols/mod.rs:228-282` — `Platform` trait。
- `crates/danmaku/src/protocols/mod.rs:285-316` — `create_platform` 的 URL 分派（新增平台要同时改 `crates/danmaku/Cargo.toml:58-67` 的 feature 列表）。
- 现有实现：`protocols/{bilibili,douyin,douyu,huya,twitch,twitcasting,youtube}.rs`。
- 输出：`crates/danmaku/src/output/xml.rs:183-254`（改格式的入口）。

**新前端页面**
- `app/(app)/<route>/page.tsx` — 目录即路由（静态导出）。
- `app/(app)/layout.tsx:45-152` — 侧栏 `NAV_GROUPS`（`href`/`label`/`icon`/`perm`）。
- `app/(app)/layout.tsx:155-165` — 不在侧栏的子页面权限 `EXTRA_PAGE_PERMS`。
- `app/lib/api-streamer.ts:9-31` — 统一的 `fetch` + SWR `fetcher`。

**Tauri 侧**
- `tauri-app/src-tauri/src/lib.rs:99-208` — `ServeOptions` 的全部可注入项（`listener`/`shutdown`/`work_dir`/`ffmpeg`/`render_tools_dir`/`user_cookie`）。
- `tauri-app/src-tauri/tauri.conf.json:15-19` — bundle resources 映射。
- `tauri-app/src-tauri/src/data_dir.rs` — 数据目录解析与旧数据迁移。

### 复现命令
```bash
cd <repo>/biliup
rg -n "pub struct ServiceRegister" -A 28 crates/biliup-cli/src/server/infrastructure/service_register.rs
rg -n "pub fn router" -A 6 crates/biliup-cli/src/server/router.rs
rg -n "pub enum Permission" -A 40 crates/biliup-cli/src/server/infrastructure/permissions.rs
rg -n "fn builtin_plugins" -A 24 crates/biliup/src/downloader/live/mod.rs
```

### 数据流 / 调用链
扩展点之间的依赖顺序（事实）：迁移先于 `ServiceRegister`（`lib.rs:119` 在 `:183` 之前）；`ServiceRegister` 先于路由（`:183` 在 `:200` 之前）；`builtin_plugins` 在 `ServiceRegister::new` 内注册（`service_register.rs:82-84`），因此新插件必须出现在该函数返回的列表里才生效；路由在 `ApplicationController::serve` 里才被构造（`app.rs:80-91`），因此新路由的 state 必须能由 `ServiceRegister`（`FromRef`，`service_register.rs:30`）或额外 `Extension` 提供。

### 风险点
- 权限映射（`permissions.rs:141` 起）与路由表是**两份独立清单**：加路由不加映射，在 `--auth` 模式下会被默认拒绝。
- 迁移编号是全局递增且不可改（`connection_pool.rs:28` + `build.rs`），多人并行加迁移极易撞号。
- `Config` 用 `struct_patch::Patch` 生成补丁类型（`config.rs:22-23`），新增字段需要同时满足 `serde` + `builder` + `patch` 三套派生，漏一个会编译失败（属于编译期约束，不是运行期风险）。
- `ServiceRegister` 是 `Clone` 的 `FromRef` 共享体（`service_register.rs:30`），新增 `Arc` 字段要显式在 `cleanup` 里收尾，否则停机泄漏 task。
- 前端静态导出 + 侧栏权限：新页面若不在 `NAV_GROUPS` 或 `EXTRA_PAGE_PERMS` 中，`pagePermission` 返回 `undefined`（`layout.tsx:170-179`），实际拦截行为取决于后端 `require_permission`。

### UNKNOWN
- 是否存在「插件动态加载/外部 so」机制：仅见编译期 `builtin_plugins()`，未检索到 dlopen，`UNKNOWN`。
- 新增 crate 是否需要同步 `Dockerfile` 的构建目标：`Dockerfile:28` 只显式 `-p biliup-cli`，其它 crate 作为依赖被编译；若新 crate 不被 `biliup-cli` 依赖则不会进镜像（属推断，未实测）。

---

> 取证边界声明：本文件仅记录**已读到的原文**。所有 `UNKNOWN` 项都是「未查」或「查不到」，未用记忆补全。未读取任何 `.env*`、未修改 `biliup` 仓库任何文件、未执行任何改变状态的命令（无 install/build/run）。
