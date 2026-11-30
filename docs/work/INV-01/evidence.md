# INV-01 证据包：bilistream 仓库全面彻查

- 目标仓库：yayoinoyume/bilistream
- 取证工作副本：/home/<user>/.lody/repos/github---yayoinoyume---bilistream/worktrees/<SESSION_ID>
- HEAD：9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287（与任务书基准 SHA 一致，`git rev-parse HEAD`）
- 工作副本状态：`git status --porcelain` 输出为空（干净）
- 规模实测：`src` + `src-tauri/src` + `tests` 共 177 个 .rs 文件、126,795 行；`webui/src` 47 个 .js 文件、17,193 行；`webui/src/index.html` 2,785 行；CSS 合计 7,111 行（shared 3,219 / styles 3,670 / responsive 222）
- 测试实测：Rust 内联测试 1,392 个 `#[test]` / `#[tokio::test]`；前端 `webui/tests/*.test.mjs` 32 个
- 取证方式：只读命令 + `rg` / `nl` 逐段读原文；未打开任何本地凭据文件（仓库外 cookies、keys、data 目录一律未读）
- 所有命令均带 `timeout`；本文所有行号均来自 HEAD 工作副本原文

## 1. 全景功能清单（一个不漏）

### 1.1 运行形态与命令行

| 形态 | 入口 / 触发 | 证据 |
| --- | --- | --- |
| 控制台 WebUI（Linux/macOS 默认） | `cli_main` → `run_webui_app` | `src/runtime/launch.rs:483-516`、`:583-584` |
| 系统托盘（Windows 默认） | `default_tray()` 为 `cfg!(target_os = windows)`，`run_tray_app` | `src/runtime/launch.rs:50-52`、`:460-481`、`:580-581` |
| Tauri 桌面壳（独立 workspace 成员） | `src-tauri/src/lib.rs` 的 `run()` 启动同一后端 | `src-tauri/src/lib.rs:51-121` |
| 离线清除面板密码后退出 | `--reset-panel-password` | `src/runtime/launch.rs:108-117`、`:530-538` |

命令行参数（解析实现 `src/runtime/launch.rs:89-215`，帮助文本 `:54-72`）：

| 参数 | 作用 | 证据 |
| --- | --- | --- |
| `--bind ADDR` | 监听地址，默认 `127.0.0.1`，可被 `BILISTREAM_BIND` 覆盖 | `src/runtime/launch.rs:118`、`:149` |
| `-p, --port PORT` | WebUI 端口，默认 `3150`，可被 `BILISTREAM_PORT` 覆盖 | `:122-127`、`:169-174` |
| `--password PASSWORD` | 首启密码引导（env `BILISTREAM_PASSWORD`） | `:119`、`:150-152` |
| `--password-file PATH` | 从私有文件读首启密码 | `:153-160` |
| `--restart-password-file PATH` | 内部重启的一次性密码交接 | `:161-168`、`:31-50` |
| `--ffmpeg-log-level error|info|debug` | ffmpeg 日志级别，默认 `error` | `:128-136`、`:175-183` |
| `--tray` / `--webui` | 托盘 / 控制台模式互斥切换 | `:184-195` |
| `--reset-panel-password` | 清空面板密码与会话后退出 | `:108-117` |
| `-h/--help`、`-V/--version` | 帮助/版本 | `:147-148`、`:539-546` |

记录：`launch_rejects_unknown_subcommand` 表明不存在 `setup` 等子命令（`src/runtime/launch.rs:934-938`）。

### 1.2 WebUI 页面与操作（单页 6 个标签 + 设置向导 + 裁剪弹窗）

标签定义：`webui/src/index.html:516-551`。

| 标签 | 页面内容 | 证据 |
| --- | --- | --- |
| 总览 | 多节点卡片、Bilibili、YouTube、Twitch、Niconico、优先频道、直播与预告列表 | `webui/src/index.html:554`（各卡片标题 561/593/727/890/1053/1216，列表 1322-1324） |
| 管理 | 分区管理（增删改）、频道配置管理（增删改） | `:1403-1551`（标题 1407-1409、1473-1475） |
| 系统设置 | 基础设置、平台设置、API 密钥、集群节点、公开状态页、高级（含安全） | `:1552-2130`（标题 1556/1662/1746/1818/1942/1989，安全小节 1996） |
| 系统日志 | 服务端日志流（SSE 触发刷新） | `:2131-2173`（标题 2134-2136） |
| 统计 | 转播状态、推流时长、观众、推流质量、推流可靠性、开播日历、节点对比、最近事件、本场详情 | `:2174-2309`（标题 2177-2300） |
| 通知 | 渠道（QQ）、规则、开播关注、高级 | `:2310-2677`（标题 2321/2426/2450/2531） |
| 裁剪弹窗 | 视频裁剪配置（截图取帧 + 框选） | `:2678`（标题文本同处） |

### 1.3 首次设置向导（3 步）

| 步骤 | 内容 | 证据 |
| --- | --- | --- |
| 入口 | 页面内 `#setup-page`，可先「已有备份？直接恢复」 | `webui/src/index.html:194-209` |
| 第一步 | Bilibili 扫码登录 / 登录状态检查 / 显示二维码 | `:210-235` |
| 第二步 | 房间号、检测间隔（默认 60 秒）、自动封面、弹幕指令、防撞车 | `:236-269`（间隔默认值 `:247`） |
| 第三步 | 添加频道与选择分区（YouTube/Twitch/Niconico 目标与分区、Holodex 收藏导入） | `:270-475` |
| 完成时密码 | 可在向导最后一步设置面板密码 | `docs/remote-access.md:9` |

向导后端：`GET /api/setup-status`、`POST /api/setup/save-config`、`/api/setup/login`、`/api/setup/qrcode`、`/api/setup/poll-login`、`/api/setup/bili-room`、`/api/setup/holodex-favorites`（`src/webui/server.rs:236-247`）；实现 `src/webui/api/setup.rs:21`、`:85`、`:546`、`:577`、`:610`、`:156`。

### 1.4 后台常驻任务（服务启动时全部拉起）

`src/webui/server.rs:47-58` 一次性启动：

| 任务 | 启动函数 | 证据 |
| --- | --- | --- |
| 状态刷新（B站/YT/TW/NC/优先频道） | `api::start_status_refresh_worker` | `src/webui/server.rs:47` → `src/webui/api/status.rs:37-60` |
| YouTube 发现（RSS/WebSub/上传列表/Data API） | `youtube_discovery::start_discovery_worker` | `src/webui/server.rs:48` → `src/plugins/youtube_discovery/mod.rs:1250` |
| YouTube 索引存储刷新 | `youtube_index::start_store_refresh_worker` | `src/webui/server.rs:49` → `src/plugins/youtube_index.rs:547` |
| 直播与预告列表服务 | `stream_list::start_stream_list_worker` | `src/webui/server.rs:50` → `src/webui/stream_list/mod.rs:424` |
| Twitch 直播列表 | `twitch_live::start_twitch_live_worker` | `src/webui/server.rs:51` |
| Niconico 会话日检 | `niconico_session::start_session_worker` | `src/webui/server.rs:52` → `src/plugins/niconico_session.rs` |
| Niconico 直播列表 | `niconico_live::start_niconico_live_worker` | `src/webui/server.rs:53` |
| WebSub 回调服务 | `youtube_websub::start_websub_worker` | `src/webui/server.rs:54-55` → `src/plugins/youtube_websub.rs:57-60` |
| 集群心跳/选举 | `cluster::start_cluster_worker` | `src/webui/server.rs:56` |
| 集群成员关系恢复 | `cluster::membership::start_recovery_worker` | `src/webui/server.rs:57` |
| 公开状态页监督 | `webui::public::start_public_status_supervisor` | `src/webui/server.rs:58` → `src/webui/public/server.rs:213` |
| 统计写入线程 | `history::start` | `src/runtime/launch.rs:327` → `src/history/mod.rs:200-280` |
| QQ 通知 worker | `notify::start` | `src/runtime/launch.rs:328` → `src/notify/worker.rs:97` |
| 事件总线封存 | `events::seal` | `src/runtime/launch.rs:329` |
| 监控主线程 | `spawn_monitor_loop`（独立 current_thread runtime） | `src/runtime/launch.rs:330-331`、`:404-438` |
| 依赖/资源补齐 | `deps::ensure_all_dependencies` | `src/runtime/launch.rs:342-349` → `src/deps.rs:46` |

### 1.5 托盘功能

| 平台 | 能力 | 证据 |
| --- | --- | --- |
| Linux/macOS（`ksni`） | 图标、菜单「打开控制面板」「退出」、单击打开浏览器、启动时自动打开浏览器 | `src/tray.rs:11-86`（菜单 32-56、自动开浏览器 71-79） |
| Windows（`trayicon` + Win32 消息循环） | 左键打开、右键菜单、退出时 `PostQuitMessage` | `src/tray.rs:88-179` |
| Tauri | 自带托盘图标与菜单（open/quit），关窗只隐藏 | `src-tauri/src/lib.rs:60-66`、`:67-96` |
| `tauri-build` feature | `run_tray` 为空实现，避免双托盘 | `src/tray.rs:4-8` |

### 1.6 弹幕控制指令（B站直播间）

白名单与入口：`src/plugins/danmaku_client.rs:1316-1359`（主播 UID = `DedeUserID`，非主播仅当 `enable_danmaku_command` 才可用 `%转播`；`%查询` 对所有人开放）。

| 指令 | 行为 | 证据 |
| --- | --- | --- |
| `%查询` | 回复 YT/TW 当前频道+分区；附公开状态页广告 `网页详情：<url>` | `src/plugins/danmaku.rs:876-909`、`src/config.rs:421-458` |
| `%转播%<YT/TW>%<频道名>%<分区别名>` | 切换转播目标（校验平台、频道存在、分区别名解析） | `src/plugins/danmaku.rs:913-1010` 起，失败分支贯穿 1010-1270 |
| 非主播且指令关闭 | 仅记录拒绝日志，不回复 | `src/plugins/danmaku_client.rs:1353-1359`、`src/plugins/danmaku.rs:1276` 附近 |

### 1.7 自动行为（开播/关播/标题/分区/封面/公告/换台/防撞车）

| 行为 | 触发条件 | 证据 |
| --- | --- | --- |
| 自动开播 `startLive` | B站房间未开播且选中源可播 | `src/runtime.rs:1805-1856`（调用 1809） |
| 自动改标题 | 房间标题 ≠ 配置标题（开播后或已开播时） | `:1812-1816`、`:1872-1895` |
| 自动改分区 | 分区 ID 与配置不同 | `:1896-1906`、`update_area` `:3617` |
| 自动换封面 | `auto_cover` 且标题/分区/视频 ID 变化 | `:1858-1870`、`:1907-1919`、`spawn_cover_update` `:1367` |
| 换台提示弹幕 | 标题中频道名变化 | `:1882-1893` |
| 源结束公告 + 自动停播 | 源确认离线且房间仍开播 | `announce_stream_end` `:2222-2286`；`stop_room_after_source_end` `:2291-2329` |
| 结束弹幕只发一次 / 集群门控 | 会话级 `end_announce` 与活动节点判定 | `:2256-2272` |
| 防撞车 | `enable_anti_collision`，检测标题多频道关键字 | `:2836-2845`、`is_multi_channel_stream` `:3743`、`handle_collisions` `:3804` |
| 违规词跳过 | 命中标题/频道词库则不转播并发提示 | `:1297-1312`、`:1312-1366` |
| 警告/切断后的临时跳过与豁免 | 见第 5 节 | `src/plugins/danmaku/warning.rs`、`src/plugins/warning_exempt.rs` |
| LoL 玩家 ID 检查 | 分区 86 且开启 LoL 监控时按 Riot API 检查 | `src/runtime.rs:2945-2956`、`:3527-3616`、`src/plugins/riot.rs:7` |
| 优先频道自动切流 | 优先频道可播且 `auto_restart` | `:3262-3304`、`:3323` 起；文档 `docs/advanced-settings.md:38-52` |
| 源结束后自动停播策略 | 播满阈值立即停，否则等一个监控间隔 | `:2288-2329`、`auto_stop_delay` `:644` 起；文档 `docs/advanced-settings.md:64-68` |

### 1.8 QQ 通知（`src/notify/`）

- 私有 C2C 消息，目标为绑定的管理员 openid：`src/notify/qq/api.rs:88-109`、`:97`。
- 绑定流程：WebUI 开窗 → 显示 6 位配对码 → 管理员私聊发送该码绑定；默认窗口 300 秒、最长 600 秒、最多 5 次错误：`src/notify/bind.rs:12-18`、`:1-8`。
- 管理员只读指令：`status` / `event` / `quota` / `help`（可带前导 `/`）：`src/notify/commands.rs:24-48`、帮助文本 `:452-462`。
- 通知类型可逐项开关、冷却、确认时长、静默时段、文本/ markdown 样式：`src/notify/config.rs:25-79`。
- 开播/下播关注列表（最多 50 个频道，跨集群同步关注项）：`src/notify/watch_config.rs:10-19`；事件渲染 `src/notify/live_events.rs:655`。
- 群聊/频道消息：未发现实现（只有 C2C），见 10 节 UNKNOWN。

### 1.9 统计（`src/history/`）

- SQLite `history.sqlite` 位于数据目录：`src/history/mod.rs:207-211`。
- 记录转播会话、每次 ffmpeg run、退出码/失败、事件、观众采样、通知发送、开播日历数据：表结构 `src/history/schema.rs:29-193`。
- WebUI 统计页 API：`/api/history/status|summary|sessions|events|stats|clean`（`src/webui/server.rs:126-131`）。
- 保留策略默认 raw 7 天 / 分钟汇总 90 天 / 事件 180 天 / 事件 20 万行 / 512MB：`src/config.rs:850-868`。

### 1.10 公开状态页（独立端口、只读）

- 独立 axum 监听（默认 `127.0.0.1:23234`）：`src/webui/public/server.rs:1-7`、`:287-296`；端口默认值 `src/config.rs:486-488`。
- 路由：`/status`、`/streams`、`/areas`、`/health`、`/t/{key}` 缩略图：`src/webui/public/server.rs:168-170`、`:194-195`。
- 只读、无登录；所有路由为 GET：同文件 `:5-7`。

### 1.11 多节点集群（`src/cluster/`）

- 能力：节点身份（Ed25519）、心跳、选举/故障转移、围栏（fencing）、设置同步、共享 YouTube 索引、成员管理（创建/加入/离开/运维操作）、历史汇总：`src/cluster/mod.rs:1-44`。
- 默认参数：心跳 5 秒、故障转移 15 秒、租约 20 秒：`src/config.rs:507-517`。
- 集群 API 路由：`src/webui/server.rs:93-125`、`:137-185`。

### 1.12 更新、依赖与备份

- 自更新：查 GitHub latest release → 下载 → 校验路径白名单 → 解包替换二进制与 webui/docs；不自动重启：`src/updater.rs:38-70`、`:147-163`、`:166-230`、`:233-278`。
- 依赖补齐：Windows 自动下载 yt-dlp/ffmpeg 并尝试装 Deno；Linux 仅打印安装提示：`src/deps.rs:46-101`、`:126-188`、`:250-305`。
- 加密备份导出/恢复：`src/storage/mod.rs:464-520`；WebUI 路由 `/api/storage/backup`、`/api/storage/restore`（`src/webui/server.rs:195-201`）。

## 2. 源码模块与核心调用链

### 2.1 模块职责（`src/lib.rs:1-20` 的顶层模块 + 子模块）

| 模块 | 职责 | 证据 |
| --- | --- | --- |
| `main` / `runtime::cli_main` | 进程入口、参数、模式选择 | `src/main.rs:7-10`、`src/runtime/launch.rs:518-585` |
| `runtime` | 监控主循环、开播/推流/结束编排、状态机 | `src/runtime.rs:2727-3260` |
| `config` | 配置读写/合并/凭据提取/默认值补齐 | `src/config.rs:136-224`、`:984-1015` |
| `storage` | 机密文档库（SQLite + AES-GCM）、备份、单实例锁 | `src/storage/mod.rs`、`src/storage/crypto.rs`、`src/storage/paths.rs` |
| `app_state` | 进程级日志/状态/事件总线/集群状态 | `src/app_state.rs:13-90` |
| `events` | 进程内无阻塞事件总线（按消费者注册，容量 64） | `src/events/mod.rs:24`、`:106` |
| `logging` | 日志格式、脱敏、单行安全诊断 | `src/logging.rs` |
| `plugins::bilibili` | B站 API（登录、开播、标题/分区/封面、弹幕、缩略图） | `src/plugins/bilibili.rs` |
| `plugins::wbi` | WBI 签名与磁盘缓存 | `src/plugins/wbi.rs:13-140` |
| `plugins::danmaku_client` | 原生 WebSocket 弹幕客户端、警告/切断处理 | `src/plugins/danmaku_client.rs` |
| `plugins::danmaku` | 指令解析、警告跟踪、违规提示 | `src/plugins/danmaku.rs`、`src/plugins/danmaku/warning.rs` |
| `plugins::ffmpeg` | ffmpeg 进程监督、推流、HLS 时移缓存、统计、卡死检测 | `src/plugins/ffmpeg.rs` |
| `plugins::youtube*` | yt-dlp 探测、Cookie、Data API 配额、RSS/WebSub 发现、索引、时长统计 | `src/plugins/youtube.rs` 等 |
| `plugins::twitch*` | GraphQL 状态 + streamlink 取流、直播列表 | `src/plugins/twitch.rs`、`twitch_live.rs` |
| `plugins::niconico*` | 频道节目单解析、streamlink 摄取、会话检测 | `src/plugins/niconico.rs`、`niconico_live.rs`、`niconico_session.rs` |
| `plugins::holodex` / `priority` / `riot` / `banned_keywords` / `warning_exempt` | 列表与优先频道、Riot、违规词、豁免 | `src/plugins/*.rs` |
| `webui` | Axum 服务、认证、SSE、静态资源、公开页、重启、会话 | `src/webui/*` |
| `webui::api` | 全部 HTTP 处理器（按域分文件） | `src/webui/api/*.rs` |
| `cluster` | 多节点选举/心跳/围栏/同步/成员 | `src/cluster/*` |
| `notify` | QQ 通知、绑定、台账、开播关注 | `src/notify/*` |
| `history` | 统计库、采样、写入线程、清理 | `src/history/*` |
| `tray` / `updater` / `deps` | 托盘、自更新、依赖补齐 | `src/tray.rs`、`src/updater.rs`、`src/deps.rs` |
| `src-tauri` | Tauri 壳（独立包 `bilistream-tauri`） | `src-tauri/Cargo.toml:1-23`、`src-tauri/src/lib.rs` |

### 2.2 启动链（真实调用顺序）

1. `src/main.rs:7-10` → `bilistream::runtime::cli_main()`。
2. `cli_main`：安装进程级 rustls provider（`src/runtime/launch.rs:519`，实现 `src/lib.rs:38-42`）；Windows 按需分配控制台（`src/runtime/launch.rs:217-292`、`:523-528`）。
3. 解析参数 → `AppState::new().install()`（`src/runtime/launch.rs:557`）→ 初始化日志捕获（`:558`）→ 安装监听/密码引导（`:559-566`）。
4. 首启判定：`config.json` 或 `cookies.json` 缺失即首启（`src/runtime/launch.rs:568-578`）。
5. 进入 `run_webui_app` 或 `run_tray_app`（`src/runtime/launch.rs:580-584`）。
6. `BackendRuntime::start`（`src/runtime/launch.rs:311-357`）：`prepare_auth`（`:319`，内含集群成员初始化 `src/webui/listen.rs:118-141`）→ `bind_webui(port)`（`:322`）→ `history::start`（`:327`）→ `notify::start`（`:328`）→ `events::seal`（`:329`）→ `spawn_monitor_loop`（`:330-331`）→ 后台 `serve_prepared`（`:332-341`）→ 后台依赖补齐（`:342-349`）。
7. `spawn_monitor_loop` 新建名为 `bilistream-monitor` 的 current_thread runtime 线程（`src/runtime/launch.rs:412-418`），先 `wait_until_config_ready`（`:387-402`），再循环 `run_bilistream`，出错后 5 秒重试（`:423-430`）。
8. `serve_prepared` 启动全部后台 worker 并 `axum::serve`（`src/webui/server.rs:38-79`，worker 47-58）。

### 2.3 监控主循环 `run_bilistream`（`src/runtime.rs:2727-3260`）

1. 停止遗留 ffmpeg（`:2734-2737`）；刷新凭据（`:2740` → `src/config.rs:1344-1353`）。
2. 载入配置 `load_pass_config`（`:2747`）、集群执行权等待 `wait_out_cluster_block`（`:2749`）。
3. 同步弹幕客户端 `sync_danmaku_client`（`:2759`）、等待房间封禁 `wait_out_bili_room_lock`（`:2763`，`room_init.lock_till` 见 `src/plugins/bilibili.rs:341-353`）。
4. 无源配置则跳过（`require_a_configured_source` `:2767`）；配置变更则回到循环头（`:2771-2775`）。
5. 探测源：`probe_pass_sources`（`:2777-2789`）→ `observe_source_warnings`（`:2790-2801`）。
6. 读 B 站房间状态 `observe_bili_room`（`:2803-2814`），发布 WebUI 状态 `publish_webui_status`（`:2816`）。
7. 构造候选 `stream_candidates`（`:2821`）→ 过滤（违规词/警告跳过）`filter_stream_candidates`（`:2823`）→ 优先频道覆盖 `overlay_priority`（`:2831-2833`）→ `select_stream`（`:2834`、`:2861`）。
8. 防撞车 `handle_collisions`（`:2836-2845`）；无直播进入预告/空闲等待分支（`:3180-3258`）。
9. 选中后：集群推流许可 `cluster::local_may_push`（`:2936`）、分区纠正 `check_area_id_with_title`（`:2943`）、LoL 检查（`:2945-2956`）、关闭弹幕指令（`:2959-2961`）。
10. `align_bili_room`（`:2963-2982` → `:1799-1922`）：必要时 `bili_start_live`、改标题、改分区、换封面。
11. 通知开播源 `notify::live_source`（`:2991-2996`）→ `run_push_loop`（`:3014-3034`）。
12. 循环结束后按 `EndAction` 分支处理：结束弹幕、自动停播、恢复弹幕指令、中断提示（`:3087-3179`）。

### 2.4 推流循环与断流重连 `run_push_loop`（`src/runtime.rs:2370-2558`）

1. 每轮先检查集群许可，失去执行权则 `ClusterHandoff`（`:2395-2399`）。
2. 计算平台代理/裁剪/缓存参数 `platform_push_options`（`:2401` → `:1933-1966`）。
3. 调 `ffmpeg::ffmpeg`（`:2407-2420`），成功后开启统计会话并绑定 run（`:2422-2436`）。
4. 挂上监控任务 `attach_push_monitors`（`:2438-2440`，实现 `:2017`）。
5. 等 ffmpeg 退出 `wait_for_push_exit`（`:2442`，实现 `:1991`）。
6. 2 秒后重新探测源 `refetch_source`（`:2450-2460`），用 `StreamEndState::on_refetch` 判定断流/结束（`:2456`，状态机 `:443-567`）。
7. 取消信号（集群交接/手动重启/手动停止）（`:2491-2504`）；新直播 `NewBroadcast`（`:2505-2507`）；源结束 `SourceEnded`（`:2509-2511`）；B站停播 `BiliStopped`（`:2513-2515`）；手动重启 `IntentionalRestart`（`:2517-2523`）。
8. 仍在直播则更新 m3u8 URL 并 1 秒后重启推流（`:2533-2550`）。

### 2.5 结束链

- `end_action` 决定 `Skip*` / `AnnounceEnd` / `BiliStoppedQuietly` / `AnnounceInterrupted`（`src/runtime.rs:586-616`，调用 `:3087-3093`）。
- `announce_stream_end` 发结束弹幕并触发自动停播（`:2222-2286`）。
- `stop_room_after_source_end` 计算延迟并 `bili_stop_live`（`:2291-2329`）。
- 统计会话关闭与结束原因：`history_end_reason`（`:216-235`）、`guard.finish(...)`（`:3047-3049`）。

## 3. 上游平台支持与拉流机制

### 3.1 支持的源平台

| 平台 | 配置结构 | 取流方式 | 证据 |
| --- | --- | --- | --- |
| YouTube | `Youtube`：`channel_id`、`quality`、`cookies_file`、`cookies_from_browser`、`proxy`、`deno_path`、`crop`、`ffmpeg_cache` | yt-dlp 解析 m3u8 → ffmpeg 直推 | `src/config.rs:663-686`；`src/plugins/youtube.rs:976-1016` |
| Twitch | `Twitch`：`channel_name`(login)、`channel_id`、`proxy_region`、`quality`、`proxy`、`crop`、`ffmpeg_cache` | GraphQL 判活 + streamlink 取 m3u8（多地区回退） | `src/config.rs:640-659`；`src/plugins/twitch.rs:109-170`、`:380-440` |
| Niconico | `Niconico`：`channel_id` 或 `live_id`、`quality`、`user_session`、`session_check_enabled`、`proxy`、`crop`、`ffmpeg_cache`（默认开启 12 秒） | 频道页解析节目单 + streamlink `--stdout` 管道进 ffmpeg | `src/config.rs:726-798`；`src/plugins/niconico.rs:191-232`、`:641-700` |
| 优先频道 | `PriorityChannel`（仅 YouTube/Twitch） | 复用上面两条路径 | `src/config.rs:559-589`；`docs/advanced-settings.md:147` |
| Holodex（元数据/列表，不是拉流源） | `holodex_api_key` / `holodex_jwt` | 列表与收藏 API | `src/config.rs:155-171`；`src/plugins/holodex.rs:37`、`:115`、`:165`、`:199` |

TwitCasting：仓库内未发现任何代码或文档提及（`rg` 无命中），见第 10 节 UNKNOWN。

### 3.2 直播状态检测方式与轮询

| 平台 | 判活方式 | 轮询/节流 | 证据 |
| --- | --- | --- | --- |
| YouTube | 索引（RSS/WebSub/上传列表/videos.list）+ yt-dlp 兜底与安全探测 | 监控间隔 = `cfg.interval`；索引信任时 yt-dlp 约 5 分钟一次安全探测；RSS 约 3 分钟 | `src/plugins/youtube.rs:233-279`；`src/config.rs:166-176`；`docs/youtube-discovery.md:9-16`；`src/runtime.rs:3218` |
| Twitch | `gql.twitch.tv/gql` 查 `user.stream`（15 秒超时） + streamlink 取流 | 每轮监控 | `src/plugins/twitch.rs:380-440`、`:421-422` |
| Niconico | 先解析频道/节目页，再 streamlink `--json` 复核 | 每轮监控 | `src/plugins/niconico.rs:641-700`；`src/runtime.rs:953` |
| B站房间 | `get_info`（WBI 签名）+ `room_init` 封禁时间 | WebUI 状态 worker 周期 = `cfg.interval`（最小 5 秒） | `src/plugins/bilibili.rs:355-409`；`src/webui/api/status.rs:44-50`、`:119` |
| 弹幕连接 | 60 秒无帧超时，120 秒无活动判死 | 30 秒心跳 | `src/plugins/danmaku_client.rs:1001-1073` |

### 3.3 外部工具依赖、调用参数与超时

| 工具 | 调用点与关键参数 | 超时/退出处理 | 证据 |
| --- | --- | --- | --- |
| ffmpeg（直推） | `-nostdin -stats -loglevel <lvl>` + 源输入 + 裁剪或 `-c copy` + `-max_muxing_queue_size 8192 -flvflags no_duration_filesize -muxdelay 0 -muxpreload 0 -f flv <rtmp>` | 启动 30 秒无统计判卡死；低速 60 秒；stream_time 冻结 10 秒 | `src/plugins/ffmpeg.rs:2541-2556`、`:2455-2482`、`:25-38`、`:1114` 起 |
| ffmpeg（HLS 时移缓存） | `-rtbufsize 100M`，`-c copy -f hls -hls_time 2 -hls_list_size 30 -hls_delete_threshold 10 -hls_flags delete_segments+append_list+omit_endlist` | 缓存启动超时按延迟计算（`cache_startup_timeout_secs`） | `src/plugins/ffmpeg.rs:2676-2710`、`:92-95` |
| ffmpeg（源输入） | HLS：`-http_proxy`（可选）、`-http_persistent 0 -thread_queue_size 2048`、`-re`、`-fflags +genpts -i <url>`；管道：`-f mpegts -i pipe:0` | 同进程监督 | `src/plugins/ffmpeg.rs:870-896`、`:2443-2448` |
| yt-dlp | `--js-runtimes deno:<path>`（可选）、`--proxy`、`-f <quality> --print id -g https://www.youtube.com/channel/<id>/live`；运行时追加 `--ignore-config --no-cookies --no-cookies-from-browser`，再按需 `--cookies-from-browser` 或 `--cookies <临时文件>` | 45 秒；输出 8MiB 上限；超时杀子进程 | `src/plugins/youtube.rs:988-1016`、`:25`；`src/plugins/youtube_cookies.rs:253-264`；`src/plugins/subprocess.rs:18`、`:77-157` |
| streamlink（Twitch） | `streamlink <url> <quality>` + 地区参数 `--twitch-proxy-playlist=...` | 45 秒；非零退出解析 stderr；未装/插件缺失有专门文案 | `src/plugins/twitch.rs:131-170`、`:16`、`:277-319` |
| streamlink（Niconico） | `--niconico-user-session <session>`、`--http-proxy`（可选）、`--ffmpeg-copyts --stdout <url> <quality>`；状态用 `--json` | 45 秒 | `src/plugins/niconico.rs:191-232`、`:646-663`、`:45` |
| Deno | 仅作为 yt-dlp 的 JS runtime 传入 | 由 yt-dlp 管理 | `src/plugins/youtube.rs:991-997`；`src/deps.rs:164-184` |
| renice / wmic | 给 ffmpeg/摄取进程提升优先级（`renice -n -10` / `wmic ... setpriority 128`） | 失败只告警 | `src/plugins/ffmpeg.rs:3177-3245` |
| taskkill / 进程组 | Windows `taskkill /F /T /PID`；Unix 对进程组 `SIGKILL` | 结束摄取进程树 | `src/plugins/ffmpeg.rs:745-793` |
| tar / zip | 自更新解包（Unix `tar -xzf`，Windows zip） | 失败返回错误 | `src/updater.rs:233-259` |
| powershell / icacls / screen | Windows 通知与目录 ACL；Linux 重启依赖 screen | 失败降级/返回消息 | `src/runtime/launch.rs:676-708`；`src/storage/paths.rs:70-87`；`src/webui/api/stream_control.rs:245-300` |

### 3.4 Cookie / 登录态读取

| 对象 | 存储 | 注入方式 | 证据 |
| --- | --- | --- | --- |
| B站账号 | 加密文档 `cookies.json`（`cookie_info.cookies` + `token_info`） | 每请求显式 `Cookie: SESSDATA=...;bili_jct=...;DedeUserID=...;DedeUserID__ckMd5=...` | `src/config.rs:934-981`；`src/plugins/bilibili.rs:100-108` |
| B站凭据刷新 | 距上次更新 > 3 天则 `renew()` | OAuth refresh token | `src/config.rs:21`、`:1344-1353`；`src/plugins/bilibili.rs:1496-1510` |
| YouTube cookies | 加密文档 `cookies.txt`（Netscape） | 每次 yt-dlp 运行写临时私有文件（`0600`，随机目录），跑完回收并有并发队列 | `src/plugins/youtube_cookies.rs:36-85`、`:149-177`、`:230-288` |
| YouTube 浏览器 Cookie | 配置 `cookies_from_browser` | `--cookies-from-browser <browser>` | `src/plugins/youtube_cookies.rs:254-255` |
| Niconico | 配置 `user_session`（写入即加密存储） | streamlink `--niconico-user-session`（命令行参数） | `src/config.rs:742-746`；`src/plugins/niconico.rs:222-231` |

### 3.5 外部请求的通用上限

- 统一客户端池：连接 10 秒、总 30 秒，最多 4 个代理键：`src/plugins/http.rs:7-30`。
- 响应体上限采用流式检查，错误不带 URL：`src/plugins/http.rs:32-60`。
- 子进程：最多 4 个并发槽、输出 8MiB 上限、必带 deadline：`src/plugins/subprocess.rs:18-19`、`:77-157`。

## 4. B站接口与直播间控制

### 4.1 全部调用的 B 站接口

| 用途 | 方法 / 路径 | 关键参数与实现 | 证据（bilistream 调用点） |
| --- | --- | --- | --- |
| uid → 直播间号 | GET `room/v2/Room/room_id_by_uid?uid=` | 无凭据，带 UA/Referer | `src/plugins/bilibili.rs:57-72` |
| 直播姬版本 info | GET `xlive/app-blink/v1/liveVersionInfo/getHomePageLiveVersion` | 结果缓存 24 小时 | `src/plugins/bilibili.rs:121-163` |
| 房间封禁/开播锁 | GET `room/v1/Room/room_init?id=` | 解析 `lock_till`，等待解锁 | `src/plugins/bilibili.rs:341-353`、`:277-341`；等待逻辑 `src/runtime.rs:150-185` |
| 房间状态 | GET `room/v1/Room/get_info?`（WBI 签名） | `live_status` 1=直播，0/2=未播 | `src/plugins/bilibili.rs:398-409`、`:356-396` |
| 开播（拿推流地址/推流码） | POST `room/v1/Room/startLive?` | appkey + 时间戳 + MD5 签名；响应 `data.rtmp.addr/code` 写入配置并保存 | `src/plugins/bilibili.rs:436-589`（签名 437-476，RTMP 552-568） |
| 关播 | POST `room/v1/Room/stopLive` | 表单带 `csrf`/`csrf_token` | `src/plugins/bilibili.rs:662-701` |
| 改标题 | POST `room/v1/Room/update` | 表单 `room_id/platform/title/csrf` | `src/plugins/bilibili.rs:600-651` |
| 改分区 | POST `room/v1/Room/update` | 表单 `area_id/activity_id` 等 | `src/plugins/bilibili.rs:996-1029`；封装 `src/runtime.rs:3617-3629` |
| 上传封面图 | POST `x/upload/web/image?csrf=` | multipart：`bucket=live`、`dir=new_room_cover`、`file` | `src/plugins/bilibili.rs:910-943` |
| 提交封面 | POST `xlive/app-blink/v1/preLive/UpdatePreLiveInfo` | 表单带 `cover`（上一步 `data.location`） | `src/plugins/bilibili.rs:949-981` |
| 发送弹幕 | POST `msg/send` | 表单 `msg/roomid/csrf/rnd` | `src/plugins/bilibili.rs:810-903` |
| 下播数据统计 | GET `xlive/app-blink/v1/live/StopLiveData?live_key=` | 只读，10 秒超时，响应做白名单字段抽取 | `src/plugins/bilibili.rs:716-736`；`src/history/enrich.rs` |
| 房间信息（live_key 兜底） | GET `xlive/app-blink/v1/room/GetInfo?platform=pc` | 只读 | `src/plugins/bilibili.rs:738-753` |
| 扫码登录取码 | POST `passport-tv-login/qrcode/auth_code` | appkey `4409e2ce8ffd12b8` + appsec 签名 | `src/plugins/bilibili.rs:1157-1177`（appkey 1159，appsec 1165） |
| 扫码轮询 | POST `passport-tv-login/qrcode/poll` | 86039=等待、86038=过期 | `src/plugins/bilibili.rs:1183-1230`、`:1312-1350` |
| Token 刷新 | POST `passport-login/oauth2/refresh_token` | 用 `token_info.refresh_token`；实现 `renew_tokens` 在 1240，请求在 1263 | `src/plugins/bilibili.rs:1240-1289` |
| WBI 签名 key | GET `x/web-interface/nav` | 取 `wbi_img.img_url`/`sub_url`，本地缓存 12 小时 | `src/plugins/wbi.rs:98-140`、`:13` |
| 分区目录 | GET `room/v1/Area/getList` | 首次设置用官方分区列表 | `src/webui/api/setup_data.rs:5`、`:107-125` |
| 直播缩略图 | GET `i.ytimg.com/vi/<id>/sddefault.jpg` / `static-cdn.jtvnw.net/previews-ttv/live_user_<id>-640x360.jpg` | 按平台拼 URL | `src/plugins/bilibili.rs:1609-1611`、`:1513-1595` |
| 登录态初始化 | `passport.bilibili.com/api/v2/sso`、`passport.biligame.com/api/v2/sso`、`passport.bigfunapp.cn/api/v2/sso` | 写入 `cookies.json` 的 `sso` 字段 | `src/plugins/bilibili.rs:1404-1411`、`:1478-1485` |

事实补充：`startLive` 使用固定 appkey `aae92bc66f3edfab` 与硬编码 secret `af125a0d5279fd576c1b4418a3e8276d`（`src/plugins/bilibili.rs:437-438`）；扫码登录使用另一硬编码 appsec（`:1165`、`:1192`）。

### 4.2 开播错误码与风控处理

| 错误码 | 处理 | 证据 |
| --- | --- | --- |
| `60024` / `60043` | 判定需要人脸验证；优先用响应 `data.qr`，否则拼 `face-auth-middle.html` 链接，返回前缀 `FACE_AUTH_REQUIRED:` | `src/plugins/bilibili.rs:504-538`（URL 517-526） |
| `60031` | 临时封禁；返回前缀 `BILI_START_TEMP_BAN:`，再由 `room_init.lock_till` 等待或关闭监控 | `src/plugins/bilibili.rs:539-544`；`src/runtime.rs:1828-1854`；常量 `src/plugins/bilibili.rs:165` |
| 其他非 0 | 统一返回「开播失败（错误码 X）：message」 | `src/plugins/bilibili.rs:545-548` |
| 标题审核失败 | 文案中含「未能通过审核」时给出专门提示 | `src/plugins/bilibili.rs:634-641` |
| 下播响应 | 缺 `code` 或非 0 均报错 | `src/plugins/bilibili.rs:695-701` |
| 弹幕限流码 | `10030`/`10031`，重试退避 2 秒 | `src/plugins/bilibili.rs:772-808` |

控制台侧把 `FACE_AUTH_REQUIRED:` 转成 JSON（含二维码 data URL 字段 `qr_image`）：`src/webui/api/stream_control.rs:39-61`。

### 4.3 推流地址生命周期

- `startLive` 成功后，`cfg.bililive.bili_rtmp_url` / `bili_rtmp_key` 被改写并立即 `save_config`（`src/plugins/bilibili.rs:552-568`）。
- 推流 URL 拼接与使用：`src/plugins/ffmpeg.rs` 的 `rtmp_url_key` 参数（`FfmpegRequest` 定义 `:57-68`），ffmpeg 最后参数即该串（`:2553`）。
- 推流码/URL 作为日志脱敏对象：`secrets_of`（`src/history/mod.rs:190-196`）与全局 `safe_diagnostic`（`src/logging.rs`）。

### 4.4 WBI 签名

- 固定 64 元素重排表 + 取前 32 生成 mixin key：`src/plugins/wbi.rs:15-19`、`:55-71`。
- 参数按 key 排序、值 percent-encode、追加 mixin key 后 MD5：`:79-87`；对外入口 `signed_query`（被 `get_info` 与 `getDanmuInfo` 使用，`src/plugins/bilibili.rs:404`、`src/plugins/danmaku_client.rs:1084`）。
- 磁盘缓存：`.wbi_cache/{img_key,sub_key,timestamp}`，位于可执行文件同目录，12 小时有效：`src/plugins/wbi.rs:21-39`、`:101-120`。

## 5. 原生弹幕客户端与远程控制

### 5.1 协议与帧格式（`src/plugins/danmaku_client.rs`）

| 项 | 值 | 证据 |
| --- | --- | --- |
| 头长度 | 16 字节 | `:235`、`:250-265` |
| 头字段 | u32 总长 / u16 头长 / u16 协议 / u32 操作码 / u32 序号（大端） | `:308-312` |
| 协议版本 | 0=明文、2=zlib、3=brotli | `:241-243`、`:282-287` |
| 操作码 | 2=心跳、5=消息、7=认证 | `:246-248` |
| 解码上限 | 解码后 16MiB、嵌套 8 层、包数 4096 | `:236-238`、`:300-338` |
| 认证包 | JSON `{uid, roomid, protover:2, platform:web, type:2, key:token}` | `:1157-1174` |
| 心跳包 | 空体 OP=2 | `:1176-1178` |
| 弹幕服务器信息 | `getDanmuInfo`（WBI 签名，带 Cookie） | `:1079-1154`（URL 1107-1111） |
| 连接地址 | `wss://<host_list[0]>/sub` | `:991-993` |
| 兜底 host | `broadcastlv.chat.bilibili.com`、`tx-sh-live-comet-04...`、`tx-bj-live-comet-04...`，空 token | `:981-987` |
| 心跳间隔 | 30 秒 | `:1001` |
| 收帧超时 | 60 秒 | `:1022` |
| 连接判死 | 120 秒无任何活动 | `:1007`、`:1053-1056`、`:1067-1071` |
| 重连 | 正常结束 2 秒后重连；异常第 n 次等待 min(5n,60) 秒；最多 10 次 | `:1605-1675` |

### 5.2 命令分发（`process_captured_danmaku_command`）

| `cmd` | 行为 | 证据 |
| --- | --- | --- |
| `DANMU_MSG` | 取 `info[1]` 文本、`info[2][0]` UID、`info[2][1]` 昵称；主播 UID 走全部指令，非主播受开关限制 | `:1288-1364` |
| `WATCHED_CHANGE` / `ONLINE_RANK_COUNT` | 只统计观众数 | `:1287`、`:1254-1258`、`:888-938` |
| `WARNING` / `FULL_SCREEN_MASK_OPEN` | 先停播、再发提示（StopFirst） | `:798-815`、`:1366-1400` |
| `CUT_OFF` / `CUT_OFF_V2` / `ANCHOR_ECOLOGY_LIVING_DIALOG` | 记录违规原因，按规则停播/提示 | `:805-815`、`:820-887` |
| `LIVE` / `PREPARING` | 仅记录房间状态 | `:1365`、`:1248-1251` |
| `SUPER_CHAT_MESSAGE(_JP)` / `GUARD_BUY` / `INTERACT_WORD(_V2)` / `ROOM_REAL_TIME_MESSAGE_UPDATE` | 记录事件/统计 | `:1485-1523` |
| 其他（`STOP_LIVE_ROOM_LIST`、`ROOM_LIVE_FORBID` 等） | 忽略 | `:1523-1547` |

### 5.3 警告/切断处理链

1. 从 `WARNING` / `CUT_OFF(_V2)` / 对话框读取 `违规原因`、`处罚结果`（按标签定位而非位置）：`src/plugins/danmaku_client.rs:377-400`、`:666-736`。
2. 记录窗口内违规（`VIOLATION_WINDOW`）：`:737-779`。
3. `violation_stop` 决定停播顺序：`:798-815`。
4. 停播：`bili_stop_live`，并 `notify::live_ended(WarningCut)`：`:1366-1400`。
5. 发送违规提示弹幕（含「稍后自动恢复」/「暂停转播 … 请换台」）：`:135-188`、`:189-200`。
6. 警告跟踪器与豁免策略：`src/plugins/danmaku/warning.rs`、`src/plugins/warning_exempt.rs`（配置字段 `src/config.rs:204-216`；规则文档 `docs/advanced-settings.md:54-62`）。

### 5.4 远程控制边界（事实）

- 只认主播 UID（`DedeUserID`）或显式开启的 `%转播` 所有人可用；没有额外 UID 白名单文件：`src/plugins/danmaku_client.rs:1316-1359`。
- 指令执行会重新 `load_config`（`src/plugins/danmaku.rs:865-874`），并校验频道属于当前平台列表（`:970-1010`）。
- 开播/关播不存在于弹幕指令中：指令只做换台与查询（`:875-1010`）；停止推流来自 WebUI `/api/stop` 或流程内部。
- 弹幕客户端生命周期由 `run_danmaku` / `stop_danmaku` 与全局原子量控制：`src/plugins/danmaku.rs:23-32`、`:1191`、`:1284`；主循环每轮 `sync_danmaku_client`：`src/runtime.rs:1436-1449`、`:2759`。

## 6. 配置、数据库与凭据加密体系

### 6.1 `config.json`（逻辑文档名）字段

注意：配置不再以同名文件存在，文档 id 沿用 `config.json`，实际存放在 `bilistream.db` 的 `documents` 表（`src/storage/mod.rs:30-46`；读取 `src/config.rs:1008-1015`）。

| 字段 | 含义/默认 | 证据 |
| --- | --- | --- |
| `auto_cover` | 自动换封面 | `src/config.rs:141` |
| `enable_anti_collision` | 防撞车 | `:142` |
| `interval` | 监控轮询秒数（无 serde 默认，向导默认 60） | `:143`、`webui/src/index.html:247` |
| `auto_stop_after_source_end` | 默认 true | `:146-147` |
| `auto_stop_threshold_hours` | 默认 3 | `:150-151`、`:870-872` |
| `bililive` | B站房间/推流码/凭据 | `:152`、`:593-600` |
| `twitch` / `youtube` / `niconico` | 平台配置 | `:153-154`、`:218` |
| `holodex_api_key` / `holodex_jwt` / `holodex_jwt_refreshed_at` / `holodex_username` / `holodex_skip_jwt_verify` | Holodex 凭据与开关 | `:155-165` |
| `holodex_monitor_gate` | 默认 true（yt-dlp 兜底反向开关） | `:166-171` |
| `youtube_api_key` | 可多 key（换行/逗号） | `:172-176`、`:887-895` |
| `youtube_rss_enabled` | 默认 true | `:177-179` |
| `youtube_websub_callback_url` / `youtube_websub_port` | WebSub 回调 URL / 端口（默认 3151） | `:180-186`、`:813-815` |
| `riot_api_key` / `enable_lol_monitor` / `lol_monitor_interval` | Riot/LoL 检查 | `:187-189` |
| `anti_collision_list` | 频道名 → 优先级 | `:190` |
| `show_priority_channel` / `show_twitch` / `show_niconico` | 仅界面显示，不影响监控 | `:191-197` |
| `priority_channel` | 优先频道 | `:198-199`、`:559-589` |
| `enable_youtube_monitor` / `enable_twitch_monitor` | 默认 true | `:200-203` |
| `warning_hold_exempt` / `_reasons` / `_all_low_risk` | 违规后豁免 | `:204-216` |
| `cluster` | 多节点配置 | `:220`、`:301-348` |
| `history` | 统计配置（本机，不同步不备份） | `:221-224`、`:821-846` |

子结构：`BiliLive{enable_danmaku_command, room, bili_rtmp_url, bili_rtmp_key, credentials}`（`:593-600`）；`Credentials{sessdata, bili_jct, dede_user_id, dede_user_id_ckmd5, buvid3}`（`:616-622`）；`Twitch`（`:640-659`）；`Youtube`（`:663-686`）；`Niconico`（`:726-755`）；`CropConfig{width,height,x,y}`（`:802-807`）；`FfmpegCache{enabled,latency_secs}`（`:537-555`，Niconico 默认开启 12 秒 `:793-798`）；`PriorityChannel`（`:559-589`，默认分区 235）。
`ClusterConfig`（`:301-328`）含 `enabled/node_id/node_name/public_api_url/peers/priority/heartbeat_interval_secs/failover_timeout_secs/lease_ttl_secs/sync_monitored_channels/auto_failover/thresholds/public_status`；`node_id` 默认取 `BILISTREAM_NODE_ID` 或 `HOSTNAME`（`:494-501`）。
`PublicStatusConfig`（`:387-402`）默认 `127.0.0.1:23234`（`:482-492`）。
`ChannelsData{channels[]}`、`Channel{name,niconico_name,aliases,platforms{ youtube,twitch,niconico },riot_puuid}`（`:109-132`）。

### 6.2 文档集合（敏感度与备份范围）

| 文档 id | 内容 | 加密 | 证据 |
| --- | --- | --- | --- |
| `config.json` | 全部设置 | 是 | `src/storage/mod.rs:36-46`、`:96-105` |
| `cookies.json` | B站 Cookie + token | 是 | 同上 |
| `channels.json` | 频道表 | 否 | 同上 |
| `areas.json` | 分区规则/别名 | 否 | 同上 |
| `cookies.txt` | YouTube Netscape Cookie | 是 | 同上 |
| `invalid_words.txt` | LoL 过滤词 | 否 | 同上；首启写入空串 `:331-344` |
| `youtube_quota.json` / `youtube_golive_hours.json` | Data API 配额 / 开播时段统计 | 否 | 同上 |
| `warning_exempt_cooldown.json` | 豁免冷却 | 是 | 同上 |
| `niconico_cookies.txt` | 已退役，恢复时丢弃、永不导出 | — | `src/storage/mod.rs:48-51`、`:477` |

另有不进备份/同步的本地记录：`notify-config`、`notify-secrets`、`notify-openid`（`src/notify/config.rs:1-11`、`src/notify/store.rs`）；集群记录 `cluster-identity`、`cluster-membership`、`cluster-local`、`cluster-operations`（`src/storage/mod.rs:23-29`）。

### 6.3 设置数据库 `data/bilistream.db`

- 路径：数据目录下 `bilistream.db`（`src/storage/mod.rs:274`）；WAL + FULL 同步 + 外键 + 内存临时表（`:280-284`）。
- 表：`meta(name TEXT PRIMARY KEY, value TEXT)`、`documents(name TEXT PRIMARY KEY, payload BLOB, encrypted INTEGER, revision INTEGER, updated_at INTEGER)`（`:291`）。
- `meta` 键：`revision`（全局递增）、`id`（安装标识，16 字节随机 hex）、`key_check`（用密钥封装的 `bilistream-storage-key`）（`:297-330`）。
- `PRAGMA user_version` 支持到 3（`:22`、`:288-296`、`:176-197`）。
- 写入在同一事务里 `UPDATE meta SET revision=revision+1 ... RETURNING` 后 upsert 文档（`:218-235`）。
- 单实例：数据目录 `instance.lock` + `try_lock`，冲突报「此数据目录已有程序在运行」（`:261-273`）。
- 数据目录默认在可执行文件旁 `data/`，可用 `BILISTREAM_DATA_DIR` 覆盖（`src/storage/paths.rs:19-25`）。

### 6.4 统计数据库 `history.sqlite`（独立于设置库）

- 文件位于同一数据目录（`src/history/mod.rs:207-211`）；schema 版本 8（`src/history/schema.rs:7`）。
- 表/视图：`meta`、`boots`、`sessions`、`runs`、`node_segments`、`events`、`notify_sends`、`samples_1m`、`sample_frames`、视图 `samples_raw`、`bili_lives`（`src/history/schema.rs:30-193`）。
- 关键约束：`sessions.platform` 限 `YT/TW/NC`，`end_reason` 限 7 种；`events.severity` 限 3 种（`src/history/schema.rs:37-60`）。
- 采样聚合用视图 + INSTEAD OF 触发器（`src/history/schema.rs:79-170`）；bili_lives 有 `(room, started_at)` 索引（v8，`:26-28`、`:349-359`）。
- 版本策略：可打开/升级 v6、v7、v8；更新版本拒绝；缺版本号且有表则拒绝（`src/history/schema.rs:304-315`）。

### 6.5 加密与密钥

| 项 | 事实 | 证据 |
| --- | --- | --- |
| 算法 | AES-256-GCM（ring），12 字节随机 nonce，AAD = `bilistream/v1/<安装id>/<文档id>/<revision>` | `src/storage/crypto.rs:28-65`；`src/storage/mod.rs:107-109` |
| 信封 | 密文前缀 `BSTRSEC1` | `src/storage/crypto.rs:6`、`:41-45` |
| 密钥 | 32 字节随机（getrandom） | `src/storage/paths.rs:129`；`src/storage/crypto.rs:18-22` |
| 密钥路径 | Windows `%LOCALAPPDATA%/bilistream/keys/<sha256(数据目录)>.key`；Unix `$XDG_CONFIG_HOME`（否则 `~/.config`）下同名路径 | `src/storage/paths.rs:29-41` |
| 路径约束 | 密钥不得位于数据目录内 | `src/storage/paths.rs:42-47`；`src/storage/mod.rs:256-259` |
| 权限 | 目录 0700、文件 0600；读取时校验 `mode & 077 == 0` 且属主为当前 euid | `src/storage/paths.rs:51-100`、`:134-147` |
| Windows 保护 | 密钥先用 DPAPI `CryptProtectData` 封装 | `src/storage/paths.rs:165-219` |
| 解密失败 | 报「密钥不匹配或加密数据已损坏」 | `src/storage/crypto.rs:24-26` |
| 备份密码格式 | `BSTRBAK1` + 16 字节 salt + PBKDF2-HMAC-SHA256 600,000 轮加密体；密码至少 12 字符 | `src/storage/crypto.rs:7-8`、`:67-100` |
| 上限 | 单文档 32MiB、备份 128MiB | `src/storage/mod.rs:20-21` |

### 6.6 备份导出 / 恢复语义

- 只导出 `NAMES` 里的文档；恢复会拒绝旧字段并校验结构（`src/storage/mod.rs:464-520`、`src/storage/documents.rs:29-110`）。
- 恢复只允许空安装：已有 `config.json` 或 `cookies.json` 时拒绝（`:508-515`）。
- 备份不含集群身份；恢复时若目标在集群中或存在受管记录则拒绝（`:482-505`）。
- 备份不含面板密码与会话（`docs/data-and-upgrades.md:25`）；统计库与设置库分开、互不包含（同文档 `:13-19`）。

### 6.7 迁移、兼容与并发编辑

- 旧 JSON 文件目录不再导入，直接忽略（`src/storage/mod.rs:249-255`）。
- 旧频道键 `YT_channels` / `TW_channels` 被显式拒绝并提示重新添加（`src/storage/documents.rs:11-27`）。
- 配置缺字段时用默认值补齐（`src/config.rs:1174-1193`）；并发编辑按三方合并，冲突返回 `WouldBlock` → HTTP 409（`:1152-1172`、`:1195-1245`；`src/webui/api/mod.rs:72-85`）。
- 配置缓存按文档 revision 失效（`src/config.rs:46-97`、`:984-1006`）。

## 7. WebUI 后端 API 与前端架构

### 7.1 服务组装与全局中间件

- 路由：`/api` 子路由 + 静态资源 fallback（`src/webui/server.rs:333-338`）。
- 统一安全响应头：CSP（`default-src self`，`connect-src self https://holodex.net`，`frame-ancestors none` 等）、`X-Content-Type-Options: nosniff`、`Referrer-Policy: no-referrer`、`Cache-Control: no-cache, no-store, must-revalidate`（`src/webui/server.rs:310-330`）。
- 压缩层带自定义谓词 `PeerCompression`（`src/webui/server.rs:331`）。
- 监听地址来自 `--bind` / `BILISTREAM_BIND`，默认 `127.0.0.1`（`src/webui/listen.rs:13`、`:68-108`）。
- 非回环监听且未设密码时拒绝启动（`src/webui/listen.rs:174-178`）。

### 7.2 全部 Axum 路由（注册行均指 `src/webui/server.rs`）

| 方法 | 路径 | 处理器 / 备注 | 行 |
| --- | --- | --- | --- |
| GET | `/api/health` | 健康检查（公开） | 84 |
| GET | `/api/auth` | 认证状态 `{required, authenticated, can_create_password, can_clear_password}` | 85（结构 `src/webui/listen.rs:468-495`） |
| POST | `/api/auth/password` | 创建/修改/清除密码（同源 + 本机首设） | 86（`src/webui/listen.rs:602-696`） |
| POST | `/api/login` | 登录（失败节流） | 87（`src/webui/listen.rs:747` 起） |
| POST | `/api/logout` | 注销 | 88（`src/webui/listen.rs:820-846`） |
| GET | `/api/version` | 版本/更新信息 | 89 |
| GET | `/api/status` | 仪表盘状态快照 | 90 |
| GET | `/api/events` | SSE 事件流 | 91（`src/webui/events.rs:31-71`） |
| GET | `/api/network-status` | 网络统计 | 92 |
| GET | `/api/cluster/status` | 集群状态 | 93 |
| POST | `/api/cluster/heartbeat` | 心跳接收 | 94 |
| POST | `/api/cluster/self-check` | 自检（body 上限 1KiB） | 95-98（`APPLY_PUBLIC_STATUS_ROUTE` 常量在 `src/cluster/self_check.rs:11`） |
| POST | `/api/cluster/drain` | 排空节点 | 99 |
| POST | `/api/cluster/auto-failover` | 开关自动故障转移 | 100-103 |
| POST | `/api/cluster/failover` | 手动故障转移 | 104 |
| POST | `/api/cluster/restart-node` | 远端重启节点 | 105 |
| POST | `/api/cluster/public-status` | 设置公开状态页归属 | 106-109 |
| POST | `/api/cluster/apply-public-status` | 应用公开状态页配置 | 110-113（常量 `src/webui/api/cluster.rs:295`） |
| GET | `/api/cluster/export-config` | 导出集群配置 | 114 |
| GET | `/api/cluster/yt-index` | 共享 YouTube 索引 | 115（常量 `src/cluster/yt_index.rs:22`） |
| POST | `/api/cluster/apply-node-mode` | 应用节点角色 | 116-119 |
| POST | `/api/cluster/sync-config` | 同步配置 | 120 |
| POST | `/api/cluster/cache-active-monitor-state` | 缓存活动监控状态 | 121-124 |
| POST | `/api/cluster/push-config` | 推送配置 | 125 |
| GET | `/api/history/status` | 统计写入状态 | 126 |
| GET | `/api/history/summary` | 汇总 | 127 |
| GET | `/api/history/sessions` | 场次 | 128 |
| GET | `/api/history/events` | 事件 | 129 |
| GET | `/api/history/stats` | 指标 | 130 |
| POST | `/api/history/clean` | 清理统计 | 131（`src/webui/api/history.rs:829`） |
| POST | `/api/cluster/v1/history` | 节点历史汇入（16KiB） | 132-135 |
| POST | `/api/cluster/v1/history/clean` | 节点历史清理 | 136 |
| GET | `/api/cluster/membership` | 成员关系视图 | 137 |
| POST | `/api/cluster/create` | 创建集群 | 138 |
| POST | `/api/cluster/prepare-join` | 准备加入 | 139 |
| POST | `/api/cluster/membership/operations` | 提交成员运维 | 140-143 |
| GET | `/api/cluster/membership/operations/{id}` | 查询运维 | 144-147 |
| POST | `/api/cluster/membership/operations/{id}/retry` | 重试运维 | 148-151 |
| POST | `/api/cluster/membership/leave` | 离开集群 | 152 |
| POST | `/api/cluster/v1/hello` | 节点握手（限长） | 153-158 |
| POST | `/api/cluster/v1/pairing/reserve` | 配对预留 | 159-164 |
| POST | `/api/cluster/v1/settings` | 接收设置 | 165 |
| POST | `/api/cluster/v1/membership/forward` | 成员请求转发 | 166 |
| GET/POST | `/api/cluster/v1/notify/openid` | 拉取/推送 openid | 167-170 |
| POST | `/api/cluster/v1/notify/credentials` | 接收通知凭据 | 171-174 |
| POST | `/api/cluster/v1/operation/prepare` | 运维准备 | 175 |
| POST | `/api/cluster/v1/operation/decision` | 运维决策 | 176 |
| POST | `/api/cluster/v1/operation/abort` | 运维中止 | 177 |
| POST | `/api/cluster/v1/operation/finish` | 运维完成 | 178 |
| POST | `/api/cluster/v1/operation/status` | 运维状态 | 179 |
| POST | `/api/cluster/v1/membership/recognition` | 成员识别探测（限长） | 180-185 |
| GET/POST | `/api/config` | 读取/保存设置 | 186（`src/webui/api/config.rs:3`、`:643`） |
| GET/PUT | `/api/notify` | 通知设置 | 187（`src/webui/api/notify.rs:240`） |
| GET | `/api/notify/status` | 通知状态 | 188 |
| POST | `/api/notify/test` | 测试发送 | 189 |
| DELETE | `/api/notify/openid` | 解绑管理员 | 190 |
| POST/DELETE | `/api/notify/bind` | 开始/取消绑定 | 191-194 |
| GET | `/api/storage` | 存储状态 | 195 |
| POST | `/api/storage/backup` | 导出加密备份 | 196 |
| POST | `/api/storage/restore` | 恢复备份（48MiB） | 197-201 |
| GET | `/api/cluster/capabilities` | 存储同步能力 | 202 |
| GET/POST/DELETE | `/api/youtube/cookies` | Cookie 状态/导入/清除 | 203-208 |
| GET/POST | `/api/player-filter` | 读取/保存 LoL 过滤词 | 209-212 |
| POST | `/api/priority-channel` | 更新优先频道 | 213 |
| POST | `/api/priority-channel/release-warning` | 解除临时跳过（需同源 + 会话代次） | 214-217（`src/webui/api/stream_control.rs:111-119`） |
| POST | `/api/start` | 手动开播（可按平台取分区） | 218（`src/webui/api/stream_control.rs:19-63`） |
| POST | `/api/stop` | 手动关播 | 219（`:65-83`） |
| POST | `/api/restart` | 重启推流（停 ffmpeg + 标记手动重启） | 220（`:85-102`） |
| POST | `/api/server/restart` | 进程重启（依赖 screen 会话） | 221（`:245-292`） |
| POST | `/api/danmaku` | 发送弹幕 | 222（`:369-396`） |
| POST | `/api/cover` | 更新封面 | 223（`:433-466`） |
| POST | `/api/area` | 更新分区 | 224（`:472-489`） |
| POST | `/api/title` | 更新标题 | 225（`:495-512`） |
| GET | `/api/channels` | 频道表 | 226（`:665`） |
| POST | `/api/channels/resolve-youtube` | 解析 YouTube 频道主页/handle | 227-230（`src/webui/api/setup_data.rs:481`） |
| GET | `/api/niconico/session` | Niconico 会话状态 | 231 |
| POST | `/api/niconico/session/check` | 立即检测 | 232 |
| GET | `/api/areas` | 分区表 | 233 |
| GET | `/api/areas/catalog` | 官方分区目录 | 234（`src/webui/api/setup_data.rs:107`） |
| POST | `/api/channel` | 更新单个频道 | 235（`src/webui/api/stream_control.rs:526`） |
| GET | `/api/setup-status` | 首启状态 | 236（`src/webui/api/setup.rs:21`） |
| GET | `/api/logs` | 日志（500 行环形缓冲） | 237（`src/webui/api/setup.rs:74`、`src/app_state.rs:10`） |
| POST | `/api/setup/save-config` | 向导保存 | 238（`src/webui/api/setup.rs:85` 起） |
| POST | `/api/setup/holodex-favorites` | 预览 Holodex 收藏 | 239-242（`src/webui/api/setup_data.rs:13`） |
| GET | `/api/setup/login-status` | 登录状态 | 243（`src/webui/api/setup.rs:499`） |
| POST | `/api/setup/login` | 触发登录 | 244（`src/webui/api/setup.rs:511`） |
| GET | `/api/setup/qrcode` | 取二维码 | 245（`src/webui/api/setup.rs:546`） |
| POST | `/api/setup/poll-login` | 轮询扫码 | 246（`src/webui/api/setup.rs:577`） |
| GET | `/api/setup/bili-room` | uid → 房间号 | 247（`src/webui/api/setup.rs:610`） |
| GET | `/api/update/check` | 检查更新 | 248（`src/webui/api/setup.rs:637`） |
| GET | `/api/update/status` | 更新进度 | 249（`src/webui/api/setup.rs:719`） |
| POST | `/api/update/download` | 下载并安装更新 | 250（`src/webui/api/setup.rs:666`） |
| GET | `/api/deps/status` | 依赖下载进度 | 251（`src/webui/api/setup.rs:807`） |
| GET | `/api/holodex/streams` | 直播与预告列表 | 252-255（`src/webui/api/admin_stream_list.rs`） |
| GET | `/api/holodex/auth/status` | Holodex 登录状态 | 256 |
| GET | `/api/youtube/keys` | YouTube key 池状态 | 257 |
| POST | `/api/holodex/switch` | 切换转播目标 | 258（`src/webui/api/stream_switch.rs:133`） |
| GET | `/api/refresh/youtube` | 立即刷新 YT | 259（`src/webui/api/status.rs:450`） |
| GET | `/api/refresh/twitch` | 立即刷新 TW | 260（`src/webui/api/status.rs:485`） |
| GET | `/api/refresh/niconico` | 立即刷新 NC | 261（`src/webui/api/status.rs:519`） |
| GET | `/api/refresh/priority-channel` | 立即刷新优先频道 | 262-265（`src/webui/api/status.rs:554`） |
| GET | `/api/banned-keywords` | 违规词 | 266（`src/webui/api/stream_control.rs:683`） |
| POST | `/api/banned-keywords` | 保存违规词 | 267（`:719`） |
| POST | `/api/toggle-youtube-monitor` | 开关 YT 监控 | 268（`:773`） |
| POST | `/api/toggle-twitch-monitor` | 开关 TW 监控 | 269（`:819`） |
| POST | `/api/toggle-niconico-monitor` | 开关 NC 监控 | 270-273（`:869`） |
| GET | `/api/manage/areas` | 分区管理列表 | 274（`src/webui/api/manage.rs:148`） |
| POST | `/api/manage/areas` | 新增分区 | 275（`:164`） |
| PUT | `/api/manage/areas` | 修改分区 | 276（`:285`） |
| DELETE | `/api/manage/areas/{id}` | 删除分区 | 277（`:301`） |
| GET | `/api/manage/channels` | 频道管理列表 | 278（`:183`） |
| POST | `/api/manage/channels` | 新增频道 | 279（`:209`） |
| PUT | `/api/manage/channels` | 修改频道 | 280（`:249`） |
| DELETE | `/api/manage/channels/{name}` | 删除频道 | 281（`:316`） |
| POST | `/api/crop/capture/{platform}` | 截图取帧 | 282（`src/webui/api/crop.rs:9`） |
| POST | `/api/crop/update` | 保存裁剪 | 283（`src/webui/api/crop.rs:317`） |
| POST | `/api/ffmpeg-cache/update` | 保存时移缓存设置 | 284（`src/webui/api/crop.rs:427`） |
| GET | `/api/crop/{platform}` | 读取裁剪 | 285-295（`src/webui/api/crop.rs:393`） |
| GET | `/api/ffmpeg-cache/{platform}` | 读取缓存设置 | 296-306（`src/webui/api/crop.rs:466`） |

实测 `.route(` 注册共 119 处（`rg -c`）。

### 7.3 鉴权、CSRF/CORS、限流与请求上限

| 项 | 事实 | 证据 |
| --- | --- | --- |
| 会话鉴权 | `/api` 全路由经过 `require_webui_auth`；仅 health/auth/login/logout 公开 | `src/webui/server.rs:307`；`src/webui/listen.rs:848-930` |
| Cookie | `bilistream_session`，`HttpOnly; SameSite=Lax`，服务端会话可撤销、改密码即全端下线 | `src/webui/listen.rs:14`、`:932-938`、`:820-846`；`src/webui/events.rs:39-59` |
| 密码创建 | 仅回环监听 + 本机 socket + 无转发头 + Host 为回环时允许 | `src/webui/listen.rs:200-223`、`:538-568` |
| 登录限流 | 同一 IP 60 秒内 5 次失败即拒绝，最多记录 1024 个来源 | `src/webui/listen.rs:711-745` |
| CSRF | 修改密码与成员类浏览器变更要求同源（Origin 与 Host 严格比对）；普通设置/控制路由仅靠 SameSite=Lax，未见逐请求 Origin 校验 | `src/webui/listen.rs:511-536`、`:608`、`:270-282`；`src/webui/api/stream_control.rs:117` |
| CORS | 未安装任何 `CorsLayer`（`rg CorsLayer` 无命中）；`Cargo.toml` 启用的 `tower-http` cors feature 未被使用 | `./Cargo.toml:70-77` |
| 请求体上限 | 自检 1KiB、节点历史 16KiB、HELLO/PAIRING/OPERATION 按常量、备份恢复 48MiB | `src/webui/server.rs:95-98`、`:132-135`、`:153-185`、`:197-201` |
| 节点间鉴权 | Ed25519 签名 + 启动 nonce + 请求 nonce + 重放缓存；路由按策略表分 Bootstrap/Recognition/普通 | `src/cluster/peer_auth/identity.rs:5`；`src/webui/listen.rs:297-391`；`src/cluster/peer_auth/wire.rs:359-371`；`src/cluster/peer_call.rs:227` |
| 公开状态页 | 独立端口、只读 GET、无鉴权；请求体上限 4KiB（无任何写入路由） | `src/webui/public/server.rs:1-7`、`:27-28`、`:168-170` |

### 7.4 SSE

- 事件类型：`status`、`cluster`、`config`、`holodex`、`history`（`src/webui/events.rs:12-21`）。
- 每条事件 data 固定为 `changed`；广播滞后时发 `refresh/all`（`:60-66`）。
- 连接会持续校验会话与密码代次，改密码会立即关闭（`:37-59`）；`/api/events` 未认证直接 401（`src/webui/listen.rs:895-908`）。

### 7.5 前端技术栈、构建与嵌入

| 项 | 事实 | 证据 |
| --- | --- | --- |
| 技术栈 | 原生 ES Modules + 手写 DOM/CSS，无框架；唯一运行时依赖 `uplot` | `webui/package.json:11-16` |
| 构建 | esbuild 0.28.2，目标 chrome109 / firefox115 / safari16.4，admin 允许一个懒加载 chunk（analytics） | `webui/build.mjs:9`、`:27-47`、`:68-78` |
| dist 已提交 | 普通 Cargo 构建不需要 Node | `webui/build.mjs:1` |
| 嵌入二进制 | `include_bytes!` 打包 dist/public-dist 共 15 个文件 | `src/webui/assets.rs:5-26` |
| 安装时补齐 | 缺失资源写到可执行文件目录，不覆盖已有文件 | `src/webui/assets.rs:35-49`；`src/deps.rs:104-113` |
| 资源定位 | 优先可执行文件旁的 `webui/...`，否则用 `CARGO_MANIFEST_DIR` 作为开发回退 | `src/webui/server.rs:342-351` |
| 版本化资源 | 全部资源哈希成一个版本，index.html 里改写为 `/_assets/<hash>/...`，immutable 缓存 | `src/webui/static_assets.rs:101-153` |
| SPA 回退 | 非 public 模式下无扩展名路径回退 index.html | 同文件 `:151-153` |
| 公开页资源 | 独立 `public-dist`，共享资源白名单仅 `shared.css`、`responsive.css`、`js/theme.js` | `server.rs` 侧 `src/webui/static_assets.rs:12`；构建期模块白名单 `webui/build.mjs:10-25` |

前端源码（47 个模块）按职责：`main.js`（入口/路由）、`api.js`（fetch 封装）、`state.js`、`overview.js`、`stream-list.js` + `stream-card.js` + `stream-model.js`、`manage.js`、`settings.js`、`analytics*.js`、`notify*.js`、`logs.js`、`setup.js`、`cluster*.js`、`crop.js`、`security.js`、`theme.js`、`tooltip.js`、`dialog.js` 等（目录 `webui/src/js/`）。

### 7.6 前端测试与本地夹具

- 32 个 `node --test` 用例：`webui/tests/*.test.mjs`（脚本 `webui/package.json:9`）。
- 合成 API 服务端（不读真实配置/凭据）：`webui/mock/server.mjs:1-2`；配套夹具 `history-fixtures.mjs`、`notify-fixtures.mjs` 等。
- 浏览器截图/交互脚本：`webui/mock/capture.mjs`。

## 8. Tauri 桌面端与系统托盘

### 8.1 包与构建边界

| 项 | 事实 | 证据 |
| --- | --- | --- |
| workspace | 根包 `bilistream` 与成员 `src-tauri`，resolver 2 | `./Cargo.toml:1-3` |
| 子包 | `name = bilistream-tauri`、version 0.8.0、edition 2021、`crate-type = [rlib]` | `src-tauri/Cargo.toml:1-12` |
| 依赖 | `tauri 2`（`tray-icon`、`image-ico`）、`tauri-plugin-shell`、`bilistream = { path = .., features = [tauri-build] }` | `src-tauri/Cargo.toml:14-23` |
| 构建脚本 | 仅 `tauri_build::build()` | `src-tauri/build.rs:1-3` |
| 配置 | `frontendDist: ../webui/dist`、`windows: []`、`csp: null`、`bundle.active: false` | `src-tauri/tauri.conf.json:5-27` |
| 图标 | `icons/icon.png`、`icon.ico`、`icon.svg` | `src-tauri/tauri.conf.json:18-22`；`src-tauri/icons/` |

### 8.2 Tauri 运行时行为（`src-tauri/src/lib.rs`）

- 端口硬编码 `const PORT: u16 = 3150`（`src-tauri/src/lib.rs:8`）。
- 托盘/退出：菜单 `open` / `quit`；`quit` 先 `backend.shutdown().await` 再 `app.exit(0)`（`:13-21`、`:69-96`）。
- 窗口：关窗只 `hide()` 并 `prevent_close()`（`:60-66`）；首次打开用外部 URL `http://localhost:3150`，尺寸 1280×860（`:34-48`）。
- Linux 显示后端强制：未设 `GDK_BACKEND` 则设 `x11`，并设 `WEBKIT_DISABLE_COMPOSITING_MODE=1`、`WEBKIT_DISABLE_DMABUF_RENDERER=1`（`:23-32`）。
- 后端启动：`install_crypto_provider()`（`:52`）→ `BackendRuntime::start(PORT, error, AppState::new().install())`（`:100-116`）。
- 后端句柄由 `BackendState(tokio::sync::Mutex<Option<BackendRuntime>>)` 持有（`:10-11`）。

### 8.3 `tauri-build` feature 的条件编译差异（全仓库仅 6 处）

| 位置 | 差异 |
| --- | --- |
| `src/tray.rs:5-8` | feature 开启时 `run_tray` 为空实现（托盘归 Tauri） |
| `src/tray.rs:11`、`:89` | 非 Tauri 才有 ksni / trayicon 实现 |
| `src/updater.rs:73-87` | 更新包后缀选择（tauri 与非 tauri 走同一平台后缀） |
| `src/updater.rs:265-275` | 替换的二进制名在 tauri 构建下为 `bilistream-tauri(.exe)` |
| `src/webui/api/setup.rs:800` | `/api/version` 返回 `is_tauri` 布尔 |

### 8.4 与纯 CLI/WebUI 的耦合点（事实）

- Tauri 不使用 `frontendDist` 打包页面，而是把 WebView 指向本机 HTTP 服务；因此后端监听失败则窗口无内容（`src-tauri/src/lib.rs:34-47`、`:114`）。
- 两种模式共用 `BackendRuntime`、`AppState`、端口 3150、同一套认证与数据目录（`src-tauri/src/lib.rs:8`、`:100-116`；`src/runtime/launch.rs:311-357`）。
- 非 Tauri 模式的托盘与 Tauri 托盘互斥，避免重复图标（`src/tray.rs:4-8`）。

## 9. 构建、测试与跨平台特性

### 9.1 Cargo 配置

- feature：仅 `tauri-build = []`（`./Cargo.toml:10-11`）。
- release profile：`opt-level = z`、`lto = true`、`codegen-units = 1`、`strip = true`（`./Cargo.toml:13-17`）。
- 平台依赖：非 Windows 用 `ksni 0.3`（`:90-91`）；Windows 用 `trayicon 0.4` + `winapi`（features 含 `dpapi`、`wincrypt`、`consoleapi` 等，`:93-108`）；Unix 用 `libc`（`:110-111`）。
- 关键依赖版本：tokio 1.36 full、reqwest 0.13（rustls-no-provider）、rustls 0.23（ring）、axum 0.8、tower-http 0.7、tokio-tungstenite 0.30、rusqlite 0.40.1 bundled、ring 0.17.14、flate2、brotli 8.0.2、lazy_static 1.4（`./Cargo.toml:19-111`）。

### 9.2 CI（`.github/workflows/check.yml`）

```
npm ci --prefix webui --ignore-scripts
npm --prefix webui run check
npm --prefix webui test
cargo fmt --all --check
cargo clippy --locked -p bilistream --all-targets -- -D warnings
cargo test --locked -p bilistream
cargo build --locked -p bilistream --bin bilistream
```

证据：`.github/workflows/check.yml:26-36`；仅 `-p bilistream`，不构建/测试 `src-tauri`。

### 9.3 发布（`.github/workflows/release.yml`）

- tag 驱动，且只允许发布最新 tag（`:1-24`）。
- Linux 在 ubuntu-22.04 构建（glibc 2.35 下限）（`:41-45`），产物 `target/release/bilistream` 与 `bilistream-tauri`（`:59-73`）。
- Windows 交叉编译 `x86_64-pc-windows-gnu`，产物 `bilistream.exe`、`bilistream-tauri.exe`、`WebView2Loader.dll`（`:74-108`）。
- 打包成 `bilistream_linux.tar.gz` 与 `bilistream_windows.zip`，并输出 `SHA256SUMS`（`:148-166`）。

### 9.4 测试清单与运行方式

| 类型 | 规模 / 入口 | 运行 | 证据 |
| --- | --- | --- | --- |
| Rust 单元/集成（内联 `#[cfg(test)]`） | 1,392 个用例；最大文件 `src/history/tests.rs`(107)、`src/cluster/tests.rs`(71) | `cargo test --locked -p bilistream` | `.github/workflows/check.yml:35` |
| Rust 真实进程生命周期 | `tests/history_lifecycle.rs`（`#![cfg(unix)]`，自 re-exec + SIGKILL 场景） | 该文件中 `#[ignore]` 的夹具按需跑 | `tests/history_lifecycle.rs:1-20` |
| 前端单测 | 32 个 `*.test.mjs` | `npm --prefix webui test`（`node --test tests/*.test.mjs`） | `webui/package.json:9`；`webui/tests/` |
| 前端构建自检 | `node build.mjs --check` | `npm --prefix webui run check` | `webui/package.json:8`；`.github/workflows/check.yml:27` |
| 合成 API / 截图 | `webui/mock/server.mjs`、`capture.mjs` | 手动/脚本 | `webui/mock/server.mjs:1-2` |

### 9.5 平台条件编译地图

| 能力 | Windows | Linux | macOS | 证据 |
| --- | --- | --- | --- | --- |
| GUI 子系统 | `windows_subsystem = windows`（release） | — | — | `src/main.rs:1-5` |
| 控制台分配 | `AllocConsole` + CONOUT/CONIN | — | — | `src/runtime/launch.rs:217-292` |
| 托盘实现 | `trayicon` + Win32 消息循环 | `ksni` | `ksni` | `src/tray.rs:11`、`:89` |
| 子进程隐藏窗口 | `CREATE_NO_WINDOW | DETACHED_PROCESS` | 空实现 | 空实现 | `src/plugins/subprocess.rs:21-58` |
| 进程树终止 | `taskkill /F /T` | 进程组 `SIGKILL` | 同 Unix | `src/plugins/ffmpeg.rs:745-798` |
| 进程优先级 | `wmic setpriority` | `renice -10` | `renice -10` | `src/plugins/ffmpeg.rs:3177-3245` |
| 密钥根 | `%LOCALAPPDATA%` | `$XDG_CONFIG_HOME` 或 `~/.config` | 同 Unix | `src/storage/paths.rs:29-35` |
| 私有目录权限 | `icacls` 去继承 + 授权当前用户 | `0700` | `0700` | `src/storage/paths.rs:61-87` |
| 密钥保护 | DPAPI | 原样（依赖文件权限） | 原样 | `src/storage/paths.rs:156-219` |
| 更新解包 | zip | `tar -xzf` | `tar -xzf` | `src/updater.rs:242-259` |
| 更新包后缀 | `_windows.zip` | `_linux.tar.gz` | `_for_macos.tar.gz` | `src/updater.rs:71-87` |
| 依赖自动下载 | yt-dlp/ffmpeg/Deno | 只提示 | 只提示 | `src/deps.rs:40-43`、`:126-188`、`:250-305` |
| 通知 | PowerShell 气泡 | — | — | `src/runtime/launch.rs:676-708` |
| 重启 | 生成 `.bat` | 依赖 `screen` | 依赖 `screen` | `src/webui/restart.rs:182-193`；`src/webui/api/stream_control.rs:245-300` |

### 9.6 文档记录的已知限制（原文要点）

- 发布不含 macOS 构建，只能源码编译：`./README.md:13`。
- Windows 必须解压到可写目录（依赖与资源写回程序目录）：`docs/dependencies.md:9`。
- Linux 发布以 glibc 2.35 为下限：`.github/workflows/release.yml:41-45`。
- 桌面壳需要 Tauri 平台前置依赖，且打包功能关闭：`docs/build.md:25-27`、`src-tauri/tauri.conf.json:15-17`。
- 统计库与设置库分离，备份不含统计、镜像与历史；迁移需连同 `-wal`/`-shm` 一起复制：`docs/data-and-upgrades.md:13-19`。
- 远程访问必须 HTTPS 反代且 Origin/Host 匹配；本机才能设首密码：`docs/remote-access.md:9-21`。
- WebSub 需要独立域名与回调端口（默认 3151）：`docs/websub-tunnel.md:8-22`；`src/config.rs:813-815`。

## 10. 整合关注点（纯事实）

### 10.1 进程级全局状态（`lazy_static` / `static` / `OnceLock` / `LazyLock`）

| 全局 | 作用 | 证据 |
| --- | --- | --- |
| rustls crypto provider（进程级） | 必须在任何 reqwest client 之前安装 `ring`，否则 build panic | `src/lib.rs:31-42`；调用点 `src/runtime/launch.rs:519`、`src/runtime/launch.rs:316`、`src-tauri/src/lib.rs:52`、`tests/history_lifecycle.rs:20` |
| `PROCESS: OnceLock<AppState>` | 进程唯一 AppState（日志/状态/事件/集群状态） | `src/app_state.rs:13`、`:54-90` |
| `GLOBAL: OnceLock<Arc<Store>>` + `INITIALIZING` | 进程唯一 SQLite 文档库与初始化锁 | `src/storage/mod.rs:601-625` |
| `BILISTREAM_PATH`/`CONFIG_PATH`/`COOKIES_PATH`/`CHANNELS_PATH`/`CONFIG_CACHE` | 路径与配置解析缓存（路径由 `current_exe` 决定） | `src/config.rs:13-19`、`:101-107` |
| `PERSISTENCE_LOCK`/`CONFIG_PUBLICATION_LOCK`/`CONFIG_REVISION`/`CONFIG_TMP_COUNTER` | 配置串行化与版本号 | `src/config.rs:22-24`、`:99` |
| `NO_LIVE`/`LAST_MESSAGE`/`LAST_COLLISION`/`LAST_VIDEO_ID`/`LAST_BANNED_KEYWORD_WARNING` | 主循环去重与状态显示 | `src/runtime.rs:51-63` |
| `LISTEN: OnceLock<ListenConfig>` | 监听地址与密码引导只能设一次 | `src/webui/listen.rs:16`、`:53-60` |
| `BUS`（事件总线） | 全局广播与注册消费者 | `src/events/mod.rs:106` |
| `HANDLE: OnceLock<Handle>` + `SEQ`/`OPEN_SEQ`/`OPEN_ROOM`/`BILI_SAMPLE_SECS` | 统计写入句柄与会话协调 | `src/history/mod.rs:92-97` |
| `FFMPEG_SUPERVISOR` + 约 20 个原子统计量 | 进程级 ffmpeg 单例监督与 UI 指标 | `src/plugins/ffmpeg.rs:126-160` |
| `MANUAL_STOP`/`MANUAL_RESTART`/`STOP_RESTART_GENERATION`/`NEXT_SESSION`/`SOURCE_ORDINALS` | 推流停止/重启与序号 | `src/plugins/ffmpeg.rs:161-179` |
| 弹幕全局 | `DANMAKU_RUNNING`、`DANMAKU_STOP_SIGNAL`、`DANMAKU_LIFECYCLE`、`DANMAKU_COMMANDS_ENABLED`、`CONFIG_UPDATED` | `src/plugins/danmaku.rs:23-32` |
| 通知全局 | `WAKE`、`COMMANDS`、`COMMAND_DROPPED`、`GATEWAY_DROPPED`、`RECORDER_LEASE` | `src/notify/mod.rs:57-64` |
| 后台 worker 只启动一次标志 | `STATUS_REFRESH_WORKER_STARTED`、`LIST_WORKER_STARTED`、`WORKER_STARTED`、`REFRESH_WORKER_STARTED`、`DISCOVERY_WORKER_STARTED` | `src/webui/api/status.rs:4`；`src/webui/stream_list/mod.rs:424`；`src/plugins/youtube_websub.rs:60`；`src/plugins/youtube_index.rs:547`；`src/plugins/youtube_discovery/mod.rs:1250` |
| 公开页缓存 | `SNAPSHOT`、`REFRESH_LOCK`、缩略图缓存、CDN 头像缓存 | `src/webui/public/snapshot.rs:27-28`；`src/webui/public/streams/snapshot.rs:39`；`src/webui/public/thumbnails.rs:45-65`、`:348`；`src/webui/public/streams/images.rs:64` |
| YouTube 发现/索引/配额 | `DISCOVERY`、`PLAYLIST_STATUS`、`FIRST_SEEN`、`STORE`、`SEQ`、`POOL`、`RECENT_LIVE`、`MONITOR_WAKES`、`SKIPPED_LIVE`、`SAFETY_PROBES` | `src/plugins/youtube_discovery/mod.rs:109`、`:448`、`:569`；`src/plugins/youtube_index.rs:112-114`；`src/plugins/youtube_data.rs:436`、`:821`；`src/plugins/youtube.rs:308-326`、`:415`、`:475` |
| WBI 缓存目录 | 可执行文件旁 `.wbi_cache` | `src/plugins/wbi.rs:21-39` |
| HTTP 客户端池 | 按代理键缓存，最多 4 个 | `src/plugins/http.rs:9` |
| 依赖下载进度 | 5 个全局原子量/Mutex | `src/deps.rs:12-18` |
| 更新状态 | `UPDATE_STATUS` | `src/updater.rs:115` |

### 10.2 单实例、数据目录与工作目录假设

- 单实例锁：数据目录 `instance.lock` 的 `try_lock`（`src/storage/mod.rs:261-273`）。
- 数据目录默认 `current_exe()` 同级 `data/`，`BILISTREAM_DATA_DIR` 可改（`src/storage/paths.rs:12-25`）。
- 密钥文件默认在用户配置目录，且必须位于数据目录之外（`src/storage/paths.rs:26-48`）。
- WebUI 静态资源定位：优先 `current_exe()` 旁 `webui/...`，否则 `CARGO_MANIFEST_DIR`（`src/webui/server.rs:342-351`）。
- WBI 缓存写在可执行文件旁 `.wbi_cache`（`src/plugins/wbi.rs:35-39`）。
- 自更新临时目录 `current_exe()` 旁 `.update_temp`，解包目录 `.update_extract`（`src/updater.rs:186-191`、`:237-241`）。
- 资源补齐写入可执行文件目录（`src/deps.rs:374-384`；`src/webui/assets.rs:35-49`）。
- 重启命令保留原 cwd 与部分环境变量（`src/webui/restart.rs:122-180`）。

### 10.3 硬编码端口 / 地址 / 尺寸

| 值 | 用途 | 证据 |
| --- | --- | --- |
| `127.0.0.1` | 默认监听地址 | `src/runtime/launch.rs:118`；`src/webui/listen.rs:13` |
| `3150` | WebUI 默认端口 | `src/runtime/launch.rs:126` |
| `3150` | Tauri 固定后端端口 | `src-tauri/src/lib.rs:8` |
| `3151` | WebSub 回调默认端口 | `src/config.rs:813-815` |
| `23234` | 公开状态页默认端口 | `src/config.rs:486-488` |
| `1280 × 860` | Tauri 窗口初始尺寸 | `src-tauri/src/lib.rs:44-46` |
| 80 列 | 弹幕宽度上限 | `src/config.rs:419` |
| `wss://<host>/sub` | 弹幕连接 | `src/plugins/danmaku_client.rs:991` |

### 10.4 环境变量

| 变量 | 作用 | 证据 |
| --- | --- | --- |
| `BILISTREAM_BIND` | 监听地址 | `src/runtime/launch.rs:92` |
| `BILISTREAM_PASSWORD` | 首启密码 | `src/runtime/launch.rs:93`；`src/webui/listen.rs:127` |
| `BILISTREAM_PORT` | 端口 | `src/runtime/launch.rs:94` |
| `BILISTREAM_FFMPEG_LOG_LEVEL` | ffmpeg 日志级别 | `src/runtime/launch.rs:95` |
| `BILISTREAM_DATA_DIR` | 数据目录 | `src/storage/paths.rs:21` |
| `BILISTREAM_KEY_FILE` | 密钥文件 | `src/storage/paths.rs:26` |
| `BILISTREAM_NODE_ID` / `HOSTNAME` | 集群节点 ID 默认值 | `src/config.rs:494-501` |
| `BILISTREAM_SCREEN_SESSION` / `STY` | 进程重启的 screen 会话 | `src/webui/api/stream_control.rs:298-300` |
| `LOCALAPPDATA` / `XDG_CONFIG_HOME` / `HOME` | 密钥根目录 | `src/storage/paths.rs:29-35` |
| `USERNAME` | Windows 私有目录 ACL | `src/storage/paths.rs:74` |
| `GDK_BACKEND` / `WEBKIT_DISABLE_*` | Tauri Linux 显示兼容 | `src-tauri/src/lib.rs:26-31` |

### 10.5 信号、退出与重启

| 行为 | 实现 | 证据 |
| --- | --- | --- |
| SIGTERM / Ctrl-C | Unix 同时监听 SIGTERM 与 ctrl_c；其他平台仅 ctrl_c | `src/runtime/launch.rs:440-458` |
| 托盘「退出」 | `runtime::request_shutdown()` → 全局 `Notify` | `src/tray.rs:47-53`；`src/runtime/launch.rs:304-308` |
| 优雅退出 | 先停监控线程（watch 通道），再 `stop_danmaku`、`stop_ffmpeg`、flush 统计 | `src/runtime/launch.rs:359-375`、`:433-434`；`src/runtime.rs:45-49` |
| Drop 兜底 | 只发停止信号与 abort，不 join | `src/runtime/launch.rs:378-385` |
| 进程内重启（restart 流） | 设 `MANUAL_RESTART` → 停 ffmpeg，主循环重开 | `src/webui/api/stream_control.rs:85-102` |
| 进程重启（server/restart） | 需要 `screen` 会话；生成 `cd <cwd> && env -u BILISTREAM_PASSWORD ... <exe> <args>` | `src/webui/api/stream_control.rs:245-292`；`src/webui/restart.rs:146-162` |
| 自更新后不重启 | 仅提示手动重启 | `src/updater.rs:220-229` |

### 10.6 其他与宿主环境耦合的事实

- 进程提升优先级会调用外部命令（`renice` / `wmic`），失败仅告警：`src/plugins/ffmpeg.rs:3177-3245`。
- ffmpeg 摄取进程在 Unix 使用独立进程组，退出时对整组 `SIGKILL`：`src/plugins/ffmpeg.rs:790-798`、`:732-743`。
- yt-dlp 的 Cookie 临时文件位于数据目录 `runtime/yt-cookie-<pid>-<nonce>/cookies.txt`，并带 `child.pid` 供异常清理：`src/plugins/youtube_cookies.rs:149-210`。
- 更新安装只允许覆盖二进制、README 与 `webui/dist`、`webui/public-dist`、`docs/`：`src/updater.rs:147-163`。
- 仓库 `.gitignore` 忽略 `/data/`、根目录 `config.json`、`cookies.json`、`cookies.txt`、`channels.json`、`areas.json` 等安装期文件，并默认忽略 `*.md`（仅白名单文档入库）：`.gitignore:1-40`。
- `install.sh` 面向 Debian 12：apt 安装 ffmpeg/streamlink/yt-dlp/deno，并下载 streamlink-ttvlol 插件：`install.sh:1-35`。

### 未确认（UNKNOWN）

- TwitCasting：仓库中未发现任何实现或文档提及，判定为不支持；但未逐字核对上游 README 历史版本。
- QQ 群聊/频道消息：只看到 C2C（`/v2/users/{openid}/messages`），未发现群消息实现；是否需要未实现能力属 UNKNOWN。
- `tower-http` 的 `cors` feature 被启用但无 `CorsLayer` 使用：是遗留还是刻意，UNKNOWN。
- 默认 `config.json` 的完整样例不存在（向导生成），因此各字段在真实安装中的取值组合 UNKNOWN。
- 前端 17,193 行 JS 未逐行阅读：仅按模块边界与构建产物确认职责，个别交互细节未取证。
- 官方分区目录（`Area/getList`）的实际响应字段随 B 站变化，本次未联网抓取，字段映射仅以代码为准（`src/webui/api/setup_data.rs:59-105`）。
- 生产环境 `areas.json`、`channels.json` 的真实内容不在仓库内（`.gitignore` 已忽略），UNKNOWN。
- macOS 实机行为（ksni 托盘、`renice`、WebKit 依赖）未验证，仓库只提供条件编译与文档说明。

