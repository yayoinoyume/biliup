# INV-P1-A2 证据包：bilistream 插件层与运行时引擎耦合边界

> 取证对象：`yayoinoyume/bilistream`，本地 `/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/bilistream`。
> 基准核实（本次会话实测）：`git rev-parse HEAD` = `9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`；`git status --porcelain` 输出 0 行（工作树干净）；未修改任何仓库文件。
> 方法：`rg` 精确计数 + `python3` 聚合脚本（先剥离注释/字符串，再用括号匹配定位 `#[cfg(test)] mod` 区段，从而把引用分成主代码/测试两类）；未逐行通读 3.7 万行。所有命令带 `timeout`。
> 路径约定：本文 `path:line` 一律相对 `bilistream/` 仓库根；主项目根内仅写本文件。
> 事实与推断分离：凡推断显式标「推断」；无法证实的写 `UNKNOWN`。未读取任何 cookie/凭据文件。

## 0. 结论

插件层 30 文件 25,591 行 + `runtime.rs` 5,544 行（合计 31,135 行）、375 个测试；对非 Phase 1 模块的外部引用共 **125 处**，只落在 4 个模块（`history` 60、`cluster` 35、`webui` 21、`notify` 9），`tray`/`updater` 零命中；结构是单向漏斗——**A 组是叶子底座（仅 2 处 A→A、2 处例外 A→B），B/C/D 全部汇入 A，E（runtime.rs）汇入全部**，因此拆分顺序被编译期硬约束为 A → B/C/D → E，唯一反向边是 `warning_exempt`（A）引用 `danmaku::warning`（B）。

## 1. 分文件指标表

### 1.1 30 个插件文件 + `runtime.rs`

`#[test]` 与 `#[tokio::test]` 均为精确计数（`rg -c '#\[tokio::test\]'` / `'#\[test\]'`）。

| # | 文件 | 组 | 行数 | `#[test]` | `#[tokio::test]` | 合计 | 引用的同级插件模块（次数） |
|---|---|---|---|---|---|---|---|
| 1 | `src/runtime.rs` | E | 5544 | 51 | 2 | 53 | ffmpeg 14, danmaku 23, bilibili 4, banned_keywords 5, youtube 8, twitch_live 2, niconico_live 3, danmaku_client 2, danmaku::warning 2, warning_exempt 1, priority 1, source_status 1, twitch 1 |
| 2 | `src/plugins/banned_keywords.rs` | A | 224 | 10 | 0 | 10 | — |
| 3 | `src/plugins/bilibili.rs` | B | 2012 | 10 | 6 | 16 | http 5, wbi 3, niconico 2 |
| 4 | `src/plugins/danmaku_client.rs` | B | 2936 | 39 | 3 | 42 | danmaku 19, mask_pairing 14, warning_exempt 5, violation_notice 3, bilibili 1, wbi 1 |
| 5 | `src/plugins/danmaku.rs` | B | 2134 | 10 | 6 | 16 | bilibili 21, danmaku::warning 11, warning_exempt 6, danmaku_client 2, banned_keywords 1, source_status 1, twitch 1, youtube 1 |
| 6 | `src/plugins/ffmpeg.rs` | D | 4752 | 36 | 1 | 37 | subprocess 1, danmaku::warning 1 |
| 7 | `src/plugins/holodex.rs` | C | 439 | 0 | 1 | 1 | http 1, stream_item 1 |
| 8 | `src/plugins/holodex_account.rs` | C | 89 | 0 | 0 | 0 | holodex 3 |
| 9 | `src/plugins/http.rs` | A | 103 | 0 | 1 | 1 | — |
| 10 | `src/plugins/mask_pairing.rs` | A | 288 | 6 | 0 | 6 | warning_exempt 1 |
| 11 | `src/plugins/mod.rs` | — | 42 | 0 | 0 | 0 | 声明 30 个模块 + 11 个 `pub use` 再导出 |
| 12 | `src/plugins/niconico.rs` | C | 1083 | 19 | 0 | 19 | http 3, ffmpeg 1（`PipedIngest`）, subprocess 1, source_status 1 |
| 13 | `src/plugins/niconico_live.rs` | C | 1211 | 20 | 0 | 20 | niconico 2, source_status 1, stream_item 1 |
| 14 | `src/plugins/niconico_session.rs` | C | 294 | 3 | 0 | 3 | niconico 3, http 1 |
| 15 | `src/plugins/priority.rs` | D | 616 | 9 | 0 | 9 | source_status 1, banned_keywords 2, danmaku::warning 1, twitch 2, youtube 2 |
| 16 | `src/plugins/riot.rs` | C | 83 | 2 | 0 | 2 | — |
| 17 | `src/plugins/source_status.rs` | A | 36 | 0 | 0 | 0 | — |
| 18 | `src/plugins/stream_item.rs` | A | 47 | 0 | 0 | 0 | — |
| 19 | `src/plugins/subprocess.rs` | A | 232 | 1 | 3 | 4 | — |
| 20 | `src/plugins/twitch.rs` | C | 707 | 6 | 2 | 8 | http 2, subprocess 1, source_status 1 |
| 21 | `src/plugins/twitch_live.rs` | C | 738 | 12 | 0 | 12 | twitch 2, http 2, stream_item 1 |
| 22 | `src/plugins/violation_notice.rs` | A | 253 | 6 | 0 | 6 | warning_exempt 1 |
| 23 | `src/plugins/warning_exempt.rs` | A | 708 | 11 | 0 | 11 | danmaku::warning 2（A→B 反向边） |
| 24 | `src/plugins/wbi.rs` | A | 243 | 6 | 0 | 6 | — |
| 25 | `src/plugins/youtube.rs` | C | 1766 | 28 | 0 | 28 | youtube_data 3, youtube_discovery 2, youtube_cookies 2, holodex 2, banned_keywords 2, stream_item 2, source_status 1, danmaku 1, subprocess 1 |
| 26 | `src/plugins/youtube_channel.rs` | C | 148 | 2 | 1 | 3 | http 2 |
| 27 | `src/plugins/youtube_cookies.rs` | C | 556 | 2 | 6 | 8 | subprocess 1 |
| 28 | `src/plugins/youtube_data.rs` | C | 1477 | 23 | 0 | 23 | stream_item 2, http 1, youtube_index 1 |
| 29 | `src/plugins/youtube_hours.rs` | C | 301 | 6 | 0 | 6 | youtube_data 1 |
| 30 | `src/plugins/youtube_index.rs` | C | 905 | 15 | 0 | 15 | youtube_data 3, youtube 2, youtube_hours 2, stream_item 1, youtube_discovery 1 |
| 31 | `src/plugins/youtube_websub.rs` | C | 1168 | 8 | 2 | 10 | youtube_discovery 2, http 1 |

合计：插件 30 文件 25,591 行 / 290 + 32 = 322 个测试；`runtime.rs` 5,544 行 / 53 个测试；总计 **31,135 行 / 375 个测试**（`#[test]` 341、`#[tokio::test]` 34）。
分组小计（行数 / 测试）：A 组 2,134 / 44；B 组 7,082 / 74；C 组 10,965 / 158；D 组 5,368 / 46；`mod.rs` 42 / 0；E 组 5,544 / 53。

### 1.2 组间依赖矩阵（按引用次数）

| 边 | 次数 | 构成 |
|---|---|---|
| A→A | 2 | mask_pairing→warning_exempt 1、violation_notice→warning_exempt 1 |
| A→B | 2 | `warning_exempt.rs:111,126` → `super::danmaku::warning::canonical_channel_id` |
| B→A | 39 | danmaku_client→mask_pairing 14 / warning_exempt 5 / violation_notice 3 / wbi 1；danmaku→warning_exempt 6 / banned_keywords 1 / source_status 1；bilibili→http 5 / wbi 3 |
| B→B | 54 | danmaku→bilibili 21 / warning 11 / danmaku_client 2；danmaku_client→danmaku 19 / bilibili 1 |
| B→C | 4 | danmaku→twitch 1 / youtube 1；bilibili→niconico 2 |
| C→A | 31 | youtube→banned_keywords 2 / stream_item 2 / source_status 1 / subprocess 1；youtube_data→stream_item 2 / http 1；niconico→http 3 / subprocess 1 / source_status 1；twitch→http 2 / subprocess 1 / source_status 1；twitch_live→http 2 / stream_item 1；youtube_index→stream_item 1；niconico_live→stream_item 1 / source_status 1；niconico_session→http 1；youtube_channel→http 2；youtube_cookies→subprocess 1；youtube_websub→http 1；holodex→http 1 / stream_item 1 |
| C→B | 1 | youtube→danmaku 1 |
| C→C | 31 | youtube_index→youtube_data 3 / youtube 2 / youtube_hours 2 / youtube_discovery 1；youtube→youtube_data 3 / youtube_discovery 2 / youtube_cookies 2 / holodex 2；youtube_data→youtube_index 1；niconico_live→niconico 2；niconico_session→niconico 3；holodex_account→holodex 3；twitch_live→twitch 2 |
| C→D | 1 | `niconico.rs:10` → `super::ffmpeg::PipedIngest` |
| D→A | 4 | ffmpeg→subprocess 1；priority→source_status 1 / banned_keywords 2 |
| D→B | 2 | `ffmpeg.rs:14`、`priority.rs:7` → `danmaku::warning` |
| D→C | 4 | priority→twitch 2 / youtube 2 |
| E→A | 7 | runtime→banned_keywords 5 / source_status 1 / warning_exempt 1 |
| E→B | 31 | runtime→danmaku 23 / bilibili 4 / danmaku_client 2 / danmaku::warning 2 |
| E→C | 14 | runtime→youtube 8 / niconico_live 3 / twitch_live 2 / twitch 1 |
| E→D | 15 | runtime→ffmpeg 14 / priority 1 |
| （mod.rs） | 11 | 仅 `pub mod` / `pub use` 声明，非运行时依赖 |

结构事实：A 组对外零依赖（除内部 2 处）；D 组只被 E 与 C（1 处类型）引用；E 引用全部四组。

### 1.3 二级子模块（不在 30 文件清单内，但被清单内文件直接引用）

| 文件 | 行数 | 测试 | 被谁引用 | 对非 Phase 1 模块的引用 |
|---|---|---|---|---|
| `src/plugins/danmaku/warning.rs` | 971 | 12 | danmaku 11、ffmpeg 1、priority 1、warning_exempt 2 | `crate::webui::state::request_status_refresh` ×2（`263`、`617`） |
| `src/plugins/youtube_discovery/mod.rs` | 1813 | 23 | youtube 2、youtube_index 1、youtube_websub 2 | `cluster::yt_index_role`/`YtIndexRole::Owner`/`Peer`/`with_yt_index_role` ×5、`webui::stream_list::wake` ×2 |
| `src/plugins/youtube_discovery/rss.rs` | 1170 | 15 | youtube_discovery/mod | 无 |

## 2. 对非 Phase 1 模块的完整外部符号清单（核心产出）

提取规则：匹配 `crate::M::…`、`bilistream::M::…`（`runtime.rs:9` 用 `use crate as bilistream;` 后全部走 `bilistream::` 前缀），以及被 `use …::{self}` 导入后的裸 `M::…`；`M ∈ {history, webui, cluster, notify, tray, updater}`。共 **125 处**、**58 条唯一符号路径**，主代码 98 处 / 仅测试 27 处。

| 目标模块 | 命中 | 主代码 | 仅测试 | 唯一符号 |
|---|---|---|---|---|
| `history` | 60 | 40 | 20 | 31 |
| `cluster` | 35 | 31 | 4 | 16 |
| `webui` | 21 | 19 | 2 | 7 |
| `notify` | 9 | 8 | 1 | 4 |
| `tray` | 0 | 0 | 0 | 0 |
| `updater` | 0 | 0 | 0 | 0 |

`tray`/`updater` 验证命令：`rg -n 'crate::(tray|updater)|bilistream::(tray|updater)|\btray::|\bupdater::' src/plugins src/runtime.rs` → 无输出。
（旁证：`runtime/launch.rs:460` 起的 `run_tray_app` 引用 tray，属 `src/runtime/launch.rs`，不在本任务取证范围。）

### 2.1 `history`（31 符号 / 60 次；主 40 / 测 20）

| 符号路径 | 次数 | 主/测 | 首次主代码位置 | 全部位置（文件×次数） |
|---|---|---|---|---|
| `crate::history::EventKind` | 14 | 4 / 10 | `danmaku_client.rs:839`、`ffmpeg.rs:248` | danmaku_client×13, ffmpeg×1 |
| `crate::history::STOCK_FALLBACKS` | 4 | 4 / 0 | `danmaku_client.rs:790` | danmaku_client×4 |
| `crate::history::EndReason` | 3 | 2 / 1 | `runtime.rs:220` | runtime×3 |
| `crate::history::bili::observe_room_status_at` | 3 | 3 / 0 | `bilibili.rs:395`、`danmaku_client.rs:1248` | bilibili×1, danmaku_client×2 |
| `crate::history::emit` | 3 | 3 / 0 | `runtime.rs:1845`、`bilibili.rs:335` | runtime×1, bilibili×2 |
| `crate::history::emit_at` | 3 | 3 / 0 | `danmaku_client.rs:1266`、`ffmpeg.rs:277` | danmaku_client×1, ffmpeg×2 |
| `crate::history::EventKind::BiliStartFailed` | 2 | 1 / 1 | `bilibili.rs:429` | bilibili×2 |
| `crate::history::EventKind::FfmpegStuck` | 2 | 1 / 1 | `ffmpeg.rs:257` | ffmpeg×2 |
| `crate::history::SessionGuard` | 2 | 2 / 0 | `runtime.rs:2373` | runtime×2 |
| `crate::history::on_bili_stopped` | 2 | 2 / 0 | `runtime.rs:3051`、`bilibili.rs:691` | runtime×1, bilibili×1 |
| `crate::history::open_session_seq` | 2 | 2 / 0 | `bilibili.rs:421`、`danmaku_client.rs:1215` | bilibili×1, danmaku_client×1 |
| `crate::history::{EndReason, EventKind}`（花括号导入） | 1 | 0 / 1 | —（`danmaku_client.rs:1804` 测试内） | danmaku_client×1 |
| `crate::history::EventKind::BiliCounts` | 1 | 1 / 0 | `danmaku_client.rs:932` | danmaku_client×1 |
| `crate::history::EventKind::BiliStartRestricted` | 1 | 1 / 0 | `runtime.rs:1845` | runtime×1 |
| `crate::history::EventKind::RoomLocked` | 1 | 1 / 0 | `bilibili.rs:335` | bilibili×1 |
| `crate::history::SessionGuard::start_with_area` | 1 | 1 / 0 | `runtime.rs:2424` | runtime×1 |
| `crate::history::VIOLATION_WINDOW_SECS` | 1 | 1 / 0 | `danmaku_client.rs:738` | danmaku_client×1 |
| `crate::history::bili::observe_room_status` | 1 | 1 / 0 | `bilibili.rs:575` | bilibili×1 |
| `crate::history::bili_sample_secs` | 1 | 1 / 0 | `danmaku_client.rs:1224` | danmaku_client×1 |
| `crate::history::capture::warning_frame` | 1 | 1 / 0 | `danmaku_client.rs:52` | danmaku_client×1 |
| `crate::history::enrich::FETCH_TIMEOUT` | 1 | 1 / 0 | `bilibili.rs:759` | bilibili×1 |
| `crate::history::enrich::parse_live_key` | 1 | 1 / 0 | `bilibili.rs:576` | bilibili×1 |
| `crate::history::on_bili_started` | 1 | 1 / 0 | `bilibili.rs:577` | bilibili×1 |
| `crate::history::recording_enabled` | 1 | 1 / 0 | `danmaku_client.rs:1214` | danmaku_client×1 |
| `crate::history::enrich::FetchResult::Finished` | 1 | 0 / 1 | 仅测试（bilibili） | bilibili×1 |
| `crate::history::enrich::fetch_with_retry_guarded` | 1 | 0 / 1 | 仅测试（bilibili） | bilibili×1 |
| `crate::history::enrich::parse_room_live_key` | 1 | 0 / 1 | 仅测试（bilibili） | bilibili×1 |
| `crate::history::enrich::redact_room_info` | 1 | 0 / 1 | 仅测试（bilibili） | bilibili×1 |
| `crate::history::event::Event` | 1 | 0 / 1 | 仅测试（`danmaku_client.rs:1803`） | danmaku_client×1 |
| `crate::history::schema::open_rw` | 1 | 0 / 1 | 仅测试（danmaku_client） | danmaku_client×1 |
| `crate::history::writer::Writer::new` | 1 | 0 / 1 | 仅测试（danmaku_client） | danmaku_client×1 |

### 2.2 `webui`（7 符号 / 21 次；主 19 / 测 2）

| 符号路径 | 次数 | 主/测 | 位置（文件×次数） |
|---|---|---|---|
| `crate::webui::state::request_status_refresh` | 7 | 7 / 0 | bilibili×5（首 `:586`）, danmaku×2（`1279`/`1280`） |
| `crate::webui::stream_list::wake` | 5 | 5 / 0 | niconico_live×3（首 `:411`）, twitch_live×1（`:335`）, youtube_index×1（`:543`） |
| `crate::webui::state::update_status_cache_with` | 3 | 3 / 0 | runtime×1（`:178`）, bilibili×2（首 `:583`） |
| `crate::webui::api::current_network_status` | 2 | 0 / 2 | 仅 ffmpeg 测试 |
| `crate::webui::stream_list::any_leased` | 2 | 2 / 0 | niconico_live×1（`:433`）, twitch_live×1（`:279`） |
| `crate::webui::listen::listen_bind` | 1 | 1 / 0 | youtube_websub×1（`:679`） |
| `crate::webui::public::snapshot::invalidate_public_status_snapshot` | 1 | 1 / 0 | danmaku×1（`:1279`） |

### 2.3 `cluster`（16 符号 / 35 次；主 31 / 测 4）

| 符号路径 | 次数 | 主/测 | 位置（文件×次数） |
|---|---|---|---|
| `crate::cluster::yt_index_role` | 7 | 7 / 0 | youtube_data×4（首 `:795`）, youtube_index×3（首 `:473`） |
| `crate::cluster::YtIndexRole::Peer` | 3 | 3 / 0 | youtube_data×2（`:795`/`:894`）, youtube_index×1（`:518`） |
| `cluster::*`（`use bilistream::cluster::{self, ClusterStreamIdentity}`） | 2 | 2 / 0 | `runtime.rs:9`；`danmaku.rs:6` 为 `use crate::cluster::{monitored_config_version, sync_monitored_config_after_change};` |
| `crate::cluster::YtIndexRole::Owner` | 2 | 2 / 0 | youtube_index×2（`:474`/`:531`） |
| `crate::cluster::local_monitoring_allowed` | 2 | 2 / 0 | danmaku_client×1（`:1217`）, ffmpeg×1（`:2929`） |
| `crate::cluster::YtIndexPayload` | 1 | 1 / 0 | youtube_index×1（`:20`） |
| `crate::cluster::cluster_monitored_channels` | 1 | 1 / 0 | youtube_index×1（`:534`） |
| `crate::cluster::may_subscribe_websub` | 1 | 1 / 0 | youtube_websub×1（`:736`） |
| `crate::cluster::peer_exempt_cooldowns_hit` | 1 | 1 / 0 | warning_exempt×1（`:297`） |
| `cluster::local_monitoring_allowed`（裸路径，runtime） | 4 | 4 / 0 | runtime×4（`:2240`/`:2256`/`:2317`/`:2454`） |
| `cluster::monitored_config_version`（裸路径） | 4 | 0 / 4 | 仅 runtime 测试（`:4204`/`:4232`/`:4372`/`:4415`） |
| `cluster::local_may_push` | 2 | 2 / 0 | runtime（`:2395`/`:2936`） |
| `cluster::local_monitoring_block_reason` | 2 | 2 / 0 | runtime（`:1475`/`:3038`） |
| `cluster::clear_local_stream` | 1 | 1 / 0 | runtime（`:3075`） |
| `cluster::record_stream_exit` | 1 | 1 / 0 | runtime（`:2081`） |
| `cluster::wait_for_local_monitoring` | 1 | 1 / 0 | runtime（`:1494`） |

注：`danmaku.rs:6` 的 `sync_monitored_config_after_change` 未在上表单列（同一导入语句计为 `cluster::*` 1 次）；按符号计它属于第 17 个唯一符号。

### 2.4 `notify`（4 符号 / 9 次；主 8 / 测 1）

| 符号路径 | 次数 | 主/测 | 位置（文件×次数） |
|---|---|---|---|
| `crate::notify::live_ended` | 5 | 5 / 0 | runtime×5（首 `:1563`） |
| `crate::notify::live_ended_with` | 2 | 1 / 1 | danmaku_client×2（首 `:191`） |
| `crate::notify::live_events::LiveSource` | 1 | 1 / 0 | runtime（`:13`） |
| `crate::notify::live_source` | 1 | 1 / 0 | runtime（`:2991`） |

### 2.5 定义处签名（边界函数/常量/结构体，`1–5` 行）

| 符号 | 定义 | 签名 |
|---|---|---|
| `history::emit` | `src/history/mod.rs:125` | `pub fn emit(kind: EventKind)` |
| `history::emit_at` | `src/history/mod.rs:129` | `pub fn emit_at(at: u64, kind: EventKind)` |
| `history::open_session_seq` | `src/history/mod.rs:105` | `pub fn open_session_seq(room: u64) -> Option<u64>` |
| `history::recording_enabled` | `src/history/mod.rs:120` | `pub fn recording_enabled() -> bool` |
| `history::bili_sample_secs` | `src/history/mod.rs:99` | `pub fn bili_sample_secs() -> u64` |
| `history::STOCK_FALLBACKS` | `src/history/mod.rs:31` | `pub(crate) const STOCK_FALLBACKS: [&str; 4]`（danmaku_client 走 `crate::` 可见性） |
| `history::VIOLATION_WINDOW_SECS` | `src/history/writer.rs:30`，`mod.rs:24` 再导出 | `pub(crate) const VIOLATION_WINDOW_SECS: i64 = 60;` |
| `history::SessionGuard` | `src/history/mod.rs:538` | `pub struct SessionGuard { seq: u64, done: bool }` |
| `history::SessionGuard::start` | `src/history/mod.rs:544` | `pub fn start(cfg: &Config, platform: &str, channel_id: &str, channel_name: &str, title: Option<&str>) -> Self` |
| `history::SessionGuard::start_with_area` | `src/history/mod.rs:553` | `pub fn start_with_area(…, area_v2: Option<u64>, source_id: Option<&str>) -> Self` |
| `history::start` | `src/history/mod.rs:200` | `pub async fn start()` |
| `history::flush` | `src/history/mod.rs:135` | `pub async fn flush(timeout: Duration) -> bool` |
| `history::on_bili_started` | `src/history/bili.rs:101` | `pub fn on_bili_started(cfg: &Config, live_key: &str)` |
| `history::on_bili_stopped` | `src/history/bili.rs:337` | `pub fn on_bili_stopped(cfg: &Config)` |
| `history::bili::observe_room_status` | `src/history/bili.rs:81` | `pub(crate) fn observe_room_status(room: u64, live: bool)` |
| `history::bili::observe_room_status_at` | `src/history/bili.rs:85` | `pub(crate) fn observe_room_status_at(room: u64, live: bool, at: u64)` |
| `history::capture::warning_frame` | `src/history/capture.rs:59` | `pub(crate) fn warning_frame(cmd: &str, data_keys: &[String], reason: Option<&str>)` |
| `history::enrich::FETCH_TIMEOUT` | `src/history/enrich.rs:128` | `pub(crate) const FETCH_TIMEOUT: Duration = Duration::from_secs(10);` |
| `history::enrich::parse_live_key` | `src/history/enrich.rs:77` | `pub(crate) fn parse_live_key(value: &Value) -> Option<String>` |
| `webui::state::request_status_refresh` | `src/webui/state.rs:237` | `pub fn request_status_refresh()` |
| `webui::state::update_status_cache_with` | `src/webui/state.rs:231` | `pub fn update_status_cache_with(update: impl FnOnce(&mut StatusData))` |
| `webui::stream_list::wake` | `src/webui/stream_list/mod.rs:372` | `pub(crate) fn wake()` |
| `webui::stream_list::any_leased` | `src/webui/stream_list/mod.rs:378` | `pub(crate) fn any_leased() -> bool` |
| `webui::listen::listen_bind` | `src/webui/listen.rs:103` | `pub fn listen_bind() -> IpAddr` |
| `webui::public::snapshot::invalidate_public_status_snapshot` | `src/webui/public/snapshot.rs:138` | `pub(crate) fn invalidate_public_status_snapshot()` |
| `webui::api::current_network_status` | `src/webui/api/status.rs:301` | `pub(crate) async fn current_network_status() -> NetworkStatus` |
| `cluster::local_monitoring_allowed` | `src/cluster/fencing.rs:68` | `pub fn local_monitoring_allowed(cfg: &Config) -> bool` |
| `cluster::local_monitoring_block_reason` | `src/cluster/fencing.rs:94` | `pub(crate) fn local_monitoring_block_reason(cfg: &Config) -> Option<String>` |
| `cluster::wait_for_local_monitoring` | `src/cluster/fencing.rs:78` | `pub(crate) async fn wait_for_local_monitoring(cfg: &Config)` |
| `cluster::local_may_push` | `src/cluster/fencing.rs:229` | `pub fn local_may_push(cfg: &Config, stream: Option<ClusterStreamIdentity>) -> bool` |
| `cluster::clear_local_stream` / `record_stream_exit` | `src/cluster/fencing.rs:250` / `:255` | `pub fn clear_local_stream()`；`pub fn record_stream_exit(success: bool)` |
| `cluster::monitored_config_version` | `src/cluster/version.rs:46` | `pub fn monitored_config_version(cfg: &Config) -> String` |
| `cluster::yt_index_role` | `src/cluster/yt_index.rs:89` | `pub(crate) fn yt_index_role() -> YtIndexRole` |
| `cluster::YtIndexRole` | `src/cluster/yt_index.rs:26` | `pub(crate) enum YtIndexRole`（`Owner` / `Peer(..)`） |
| `cluster::cluster_monitored_channels` | `src/cluster/yt_index.rs:200` | `pub(crate) fn cluster_monitored_channels(cfg: &Config) -> HashSet<String>` |
| `cluster::may_subscribe_websub` | `src/cluster/yt_index.rs:192` | `pub(crate) fn may_subscribe_websub(cfg: &Config) -> bool` |
| `cluster::YtIndexPayload` | `src/cluster/types.rs:362` | `pub struct YtIndexPayload` |
| `cluster::peer_exempt_cooldowns_hit` | `src/cluster/state.rs:105` | `pub(crate) fn peer_exempt_cooldowns_hit(…)` |
| `notify::live_ended` | `src/notify/mod.rs:244` | `pub fn live_ended(cause: crate::events::BroadcastEndCause)` |
| `notify::live_ended_with` | `src/notify/mod.rs:249` | `pub fn live_ended_with(…)` |
| `notify::live_source` | `src/notify/mod.rs:233` | `pub fn live_source(info: live_events::LiveSource)` |
| `notify::live_events::LiveSource` | `src/notify/live_events.rs:608` | `pub struct LiveSource`（调用处构造 `stream_key`/`platform`/`channel`/`title`，见 `runtime.rs:2991-2995`） |
| `notify::start` / `NotifyWorker` | `src/notify/mod.rs:344` / `:335` | `pub fn start() -> Option<NotifyWorker>`；`pub struct NotifyWorker(tokio::task::JoinHandle<()>)` |

## 3. 关键全局状态与进程生命周期钩子

### 3.1 `OnceLock` / `LazyLock` / `lazy_static` 全局对象

| 文件 | 位置 | 对象 | 机制 |
|---|---|---|---|
| `runtime.rs` | `:3631` | `MESSAGE_TIME_RE: OnceLock<Result<Regex, _>>` | 函数内 `static` OnceLock |
| `plugins/bilibili.rs` | `:21` | `lazy_static!{…}`（URL/房间常量） | lazy_static |
| `plugins/bilibili.rs` | `:26` / `:79` | `BILI_STATUS_CLIENTS` / `BILI_ROOM_CLIENTS`：`OnceLock<(reqwest::Client, ClientWithMiddleware)>` | OnceLock |
| `plugins/danmaku.rs` | `:27` / `:112` | 两个 `lazy_static!{}` | lazy_static |
| `plugins/danmaku_client.rs` | `:742` | `RECENT: OnceLock<Mutex<HashMap<u64,(Instant, EndDetail)>>>` | OnceLock |
| `plugins/danmaku/warning.rs` | `:86` | `WARNINGS: OnceLock<Arc<WarningTracker>>` | OnceLock |
| `plugins/ffmpeg.rs` | `:126` | `FFMPEG_SUPERVISOR: Arc<ProcessSupervisor>`、`FFMPEG_SPEED`/`FFMPEG_BITRATE_KBPS`/`LAST_PROGRESS_TIME` 等 20+ 个 | lazy_static |
| `plugins/ffmpeg.rs` | `:174` | `SOURCE_ORDINALS: LazyLock<Mutex<HashMap<(String,String),u64>>>` | LazyLock |
| `plugins/http.rs` | `:9` | `CLIENTS: OnceLock<Mutex<Vec<ClientEntry>>>` | OnceLock |
| `plugins/mask_pairing.rs` | `:82` | `STATES: OnceLock<Mutex<HashMap<u64, State>>>` | OnceLock |
| `plugins/niconico.rs` | `:15` | `lazy_static!{}` | lazy_static |
| `plugins/niconico_session.rs` | `:44` | `CHECK_LOCK: LazyLock<tokio::sync::Mutex<()>>` | LazyLock |
| `plugins/riot.rs` | `:24` | `CLIENT: OnceLock<reqwest::Client>` | OnceLock |
| `plugins/twitch_live.rs` | `:111` | `STATE: LazyLock<Mutex<PollState>>` | LazyLock |
| `plugins/wbi.rs` | `:21` | `lazy_static!{}` | lazy_static |
| `plugins/youtube.rs` | `:34/:49/:56/:63/:74` | 5 个 `OnceLock<Option<Regex>>` | OnceLock |
| `plugins/youtube_channel.rs` | `:48` | `PATTERNS: LazyLock<Vec<Regex>>` | LazyLock |
| `plugins/youtube_cookies.rs` | `:137` | `QUEUES: OnceLock<Mutex<HashMap<PathBuf, Arc<AsyncMutex<()>>>>>` | OnceLock |
| `plugins/youtube_discovery/rss.rs` | `:38/:43` | 2 个 `OnceLock<Regex>` | OnceLock |
| `plugins/youtube_index.rs` | `:187` | `TAG: OnceLock<String>` | OnceLock |
| `plugins/youtube_websub.rs` | `:73` | `SECRET: OnceLock<String>` | OnceLock |

另有进程级 `static Mutex/AtomicBool/AtomicU64` 约 40 处，代表性清单：`ffmpeg.rs:161/164/169/171`（`MANUAL_STOP`/`MANUAL_RESTART`/`STOP_RESTART_GENERATION`/`NEXT_SESSION`）、`danmaku.rs:23-25`（`DANMAKU_RUNNING`/`DANMAKU_STOP_SIGNAL`/`DANMAKU_LIFECYCLE`）、`priority.rs:26`（`PREFETCHED_PLAYABLE_STREAM`）、`youtube_index.rs:112`（`STORE`）、`youtube_data.rs:436`（`POOL`）、`twitch_live.rs:113-116`、`niconico_live.rs:156-159`、`youtube_websub.rs:57-60`、`subprocess.rs:19`（`PROCESS_SLOTS: Semaphore::const_new(4)`）、`runtime.rs:51-63`（`NO_LIVE`/`LAST_MESSAGE`/`LAST_COLLISION`/`LAST_VIDEO_ID`/`LAST_BANNED_KEYWORD_WARNING`）。

### 3.2 启动链

| 步骤 | 位置 | 事实 |
|---|---|---|
| 入口 | `runtime/launch.rs:311` | `BackendRuntime::start(port, log_level, state)` |
| 加密后端 / 日志 | `launch.rs:316-317` | `bilistream::install_crypto_provider()`、`init_logger_with_capture()` |
| WebUI 凭据 / 监听 | `launch.rs:319`、`:322` | `prepare_auth(listen_bind())`、`bind_webui(port)` |
| history 消费者注册 | `launch.rs:327` | `crate::history::start().await` |
| notify 消费者注册 | `launch.rs:328` | `let notify_worker = crate::notify::start();`（线程字段 `_notify_worker`，见 `launch.rs:301`） |
| events 封存 | `launch.rs:329` | `crate::events::seal()` |
| 监控线程 | `launch.rs:330-331` → `:404` | `spawn_monitor_loop(log_level)`；线程名 `bilistream-monitor`，独占 current-thread runtime |
| 主循环 | `runtime.rs:2727` | `async fn run_bilistream(ffmpeg_log_level: &str)`，失败后 5s 重试（`launch.rs:429`） |

### 3.3 优雅停机链

| 步骤 | 位置 | 事实 |
|---|---|---|
| 触发 | `launch.rs:306` | `pub fn request_shutdown()` → `SHUTDOWN_REQUEST.notify_one()`（`launch.rs:304`） |
| 信号 | `launch.rs:440` | `shutdown_signal()`：`SIGTERM` / `ctrl_c` / `SHUTDOWN_REQUEST` 三选一 |
| 主动停机 | `launch.rs:359` | `BackendRuntime::shutdown(mut self)`：`stop_monitor.send(true)`（`:360`）→ `dependencies.abort()` → join 监控线程 → `server.abort()` → `crate::history::flush(2s)`（`:372`） |
| Drop 兜底 | `launch.rs:381` | `Drop` 再度 `stop_monitor.send(true)` + abort（不 join、不 flush） |
| 监控线程收尾 | `launch.rs:433-434` | `stop_danmaku().await;` → `graceful_shutdown().await;` |
| runtime 收尾 | `runtime.rs:46-49` | `async fn graceful_shutdown() { stop_ffmpeg().await; }`（只停 FFmpeg） |
| 停弹幕 | `plugin/danmaku.rs:1284` | `pub async fn stop_danmaku()`：`DANMAKU_LIFECYCLE` 锁 → `set_danmaku_stop_signal(true)`（`:1293`）→ `enable_danmaku_commands(false)`（`:1295`）→ 20×100ms 轮询等待（`:1298-1302`），超时只告警不强制 |
| 停 FFmpeg | `plugins/ffmpeg.rs:1214` | `stop_ffmpeg()` → `stop_ffmpeg_internal(true)`（`:1226`）→ `stop_ffmpeg_matching`（`:1243`）→ `stop_locked`（`:1270`）→ `drop(tasks)`（`:1274`）+ `process.kill().await`（`:1275`） |
| 紧急栅栏 | `plugins/ffmpeg.rs:1219` | `fence_ffmpeg()`：取消准备/清理等待，立即向所有子进程发信号 |
| 运行中停弹幕 | `runtime.rs:1443`、`:1486` | `sync_danmaku_client` 内两处 `stop_danmaku().await` |

### 3.4 FFmpeg 进程组（Unix 生效）

| 事实 | 位置 |
|---|---|
| 摄取子进程独立进程组：`fn configure_ingest_process_group(cmd) { cmd.process_group(0) }` | `plugins/ffmpeg.rs:791-792`（非 unix 为空实现 `:798`） |
| 组内强杀：`libc::kill(-(pid as i32), libc::SIGKILL)` | `plugins/ffmpeg.rs:739`（`impl Drop for IngestProcess`，`:732-742`）、`:751`（`kill_child_tree`，`:745`） |
| 回收：`child.kill().await` + `child.wait().await` | `plugins/ffmpeg.rs:766-767` |
| Windows 走 `taskkill /F /T /PID`（5s 超时） | `plugins/ffmpeg.rs:756-763` |

## 4. 第三方 crate 引入矩阵（`Cargo.toml` 已有依赖，按文件统计使用）

`Cargo.toml` 为单 crate（`[package] name = bilistream, version = 0.8.0, edition 2021`），无 `[dev-dependencies]` 段；下列 crate 全部已在 `[dependencies]` 中声明。

| crate | 声明版本（`Cargo.toml`） | 使用文件 |
|---|---|---|
| `tokio-tungstenite` | `0.30`, features `rustls-tls-native-roots` | `danmaku_client.rs`（唯一） |
| `flate2` | `1.0` | `danmaku_client.rs` |
| `brotli` | `8.0.2` | `danmaku_client.rs` |
| `byteorder` | `1.5` | `danmaku_client.rs` |
| `futures-util` | `0.3` | `danmaku_client.rs`、`http.rs`、`niconico_live.rs`、`youtube_websub.rs` |
| `qrcode` | `0.14` | `bilibili.rs:6`（`use qrcode::QrCode`） |
| `md-5` | `0.11` | `wbi.rs:2`（`use md5::{Digest, Md5}`）、`bilibili.rs` |
| `reqwest-middleware` | `0.5`, features `form` | `bilibili.rs:9`、`twitch.rs:2-3` |
| `reqwest-retry` | `0.9` | `bilibili.rs:10-11`、`twitch.rs:4-5` |
| `sha1` / `hmac` | `0.11` / `0.13` | `youtube_websub.rs` |
| `axum` | `0.8` | `bilibili.rs`、`holodex.rs`、`http.rs`、`youtube_websub.rs` |
| `base64` | `0.23` | `holodex.rs` |
| `anyhow` | `1.0` | `bilibili.rs`、`danmaku_client.rs` |
| `serde_urlencoded` | `0.7` | `bilibili.rs`、`youtube_data.rs`、`youtube_websub.rs` |
| `percent-encoding` | `2.3.1` | `wbi.rs` |
| `lazy_static` | `1.4.0` | `bilibili.rs`、`danmaku.rs`、`ffmpeg.rs`、`niconico.rs`、`wbi.rs` |
| `unicode-width` | `0.2` | `danmaku_client.rs`、`runtime.rs` |
| `textwrap` | `0.16` | `runtime.rs` |
| `getrandom` | `0.3` | `youtube_cookies.rs`、`youtube_websub.rs` |
| `libc`（`cfg(unix)`） | `0.2` | `ffmpeg.rs`、`youtube_cookies.rs` |
| `tower` | `0.5` | `youtube_websub.rs` |

未在 `plugins/*` 与 `runtime.rs` 出现的依赖（供对照，不代表未使用）：`rusqlite`（history 侧）、`ring`、`sha2`、`zeroize`、`zip`、`ksni`/`trayicon`/`winapi`（tray）、`base64` 之外的 webui 栈等。

## 5. 复现步骤（全部只读，均带 timeout）

```bash
cd /home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/bilistream
git rev-parse HEAD            # 9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287
git status --porcelain | wc -l  # 0

# 1) 行数 + 测试数
for f in src/plugins/*.rs src/runtime.rs; do t=$(rg -c '^\s*#\[(tokio::)?test\]' "$f" || echo 0); l=$(wc -l < "$f"); echo -e "$f\t$l\t$t"; done

# 2) 外部符号（含 bilistream:: 前缀与裸路径）
rg -o -N --no-filename -P '(?:crate|bilistream)::\w+::' src/plugins/*.rs src/runtime.rs | sort | uniq -c | sort -rn
rg -n -P '(crate|bilistream)::(history|webui|cluster|notify|tray|updater)::[A-Za-z0-9_:]*' src/plugins/*.rs src/runtime.rs

# 3) 组间依赖
rg -n --no-heading -o 'super::\w+' src/plugins/*.rs src/runtime.rs | sort | uniq -c | sort -rn
rg -n 'crate::plugins::|bilistream::plugins::' src/plugins/*.rs src/runtime.rs | wc -l   # 83 + 53 = 136 处

# 4) 全局状态
rg -n 'OnceLock|lazy_static|LazyLock|once_cell' src/plugins src/runtime.rs

# 5) 生命周期
rg -n 'fn (graceful_shutdown|request_shutdown|stop_ffmpeg|stop_danmaku|shutdown)' src/plugins src/runtime.rs src/runtime/launch.rs
rg -n 'process_group|SIGKILL|start_kill|child\.kill' src/plugins/ffmpeg.rs
```

统计口径说明：主代码/测试的划分由 `python3` 脚本先剥离 `//`、`/* */`、字符串与原始字符串，再用花括号配平定位每个 `#[cfg(test)] mod …` 的起止行；命中行号落在任一测试区段内即计为「仅测试」。

## 6. 数据流 / 调用链

```
runtime/launch.rs:311 BackendRuntime::start
  ├─ :327 crate::history::start()            // 注册 history 消费者
  ├─ :328 crate::notify::start()             // NotifyWorker 归 BackendRuntime 持有
  ├─ :329 crate::events::seal()
  └─ :331 spawn_monitor_loop → :404（线程 bilistream-monitor，独占 runtime）
        └─ :427 loop { run_bilistream } (runtime.rs:2727)
             ├─ 选源  select_stream (runtime.rs:838) / probe_sources (:937)
             │    ├─ 平台探测: youtube/twitch/niconico/holodex/riot 模块
             │    ├─ 过滤: banned_keywords、warning_exempt、priority
             │    └─ 集群闸门: cluster::local_monitoring_allowed / local_may_push / local_monitoring_block_reason（runtime.rs:1475/1494/2240/2395）
             ├─ B站开播: bilibili::bili_start_live (bilibili.rs:420)
             │    ├─ history::open_session_seq (bilibili.rs:421) → record_start_live_outcome → history::emit(EventKind::BiliStartFailed) (:429-431)
             │    ├─ history::bili::observe_room_status(+_at) (bilibili.rs:395/575)
             │    ├─ history::emit(EventKind::RoomLocked) (bilibili.rs:335)
             │    ├─ webui::state::update_status_cache_with / request_status_refresh (bilibili.rs:583/586)
             │    └─ history::on_bili_started (bilibili.rs:577) / on_bili_stopped (:691)
             ├─ 推流: ffmpeg::spawn_session_task (ffmpeg.rs:718) → spawn_piped_ingest (:800) / process group (:791)
             │    └─ 退出: stop_locked (:1270) → process.kill (:1275)；IngestProcess Drop → kill(-pid, SIGKILL) (:739)
             ├─ 弹幕: danmaku::run_danmaku / danmaku_client 主循环
             │    ├─ history::recording_enabled / open_session_seq / bili_sample_secs (danmaku_client.rs:1214-1224)
             │    ├─ history::capture::warning_frame (danmaku_client.rs:52) / emit_at (:1266)
             │    └─ mask_pairing / violation_notice / warning_exempt（违规与遮罩配对）
             ├─ 通知: notify::live_source (runtime.rs:2991) / notify::live_ended (:1563)
             └─ 会话收尾: SessionGuard::finish (runtime.rs:3047-3049) → history::on_bili_stopped (:3051) → cluster::clear_local_stream (:3075)

停机（watch 通道）:
  launch.rs:359 shutdown → :360 stop_monitor.send(true)
    → launch.rs:433 stop_danmaku() → danmaku.rs:1284（置停止信号 + 20×100ms 等待）
    → launch.rs:434 graceful_shutdown() → runtime.rs:46 → ffmpeg.rs:1214 stop_ffmpeg → :1275 process.kill
    → launch.rs:372 history::flush(2s)
```

## 7. 风险点（改动可能影响哪里，均为已证实事实）

1. **A 组不是纯叶子**：`warning_exempt.rs:111,126`（A）调 `danmaku::warning::canonical_channel_id`（B），构成 A↔B 环；把 A 组当「无依赖底座」先拆，会在 B 组未落地前编译失败。
2. **`danmaku::warning` 是横切模块**：除 danmaku 内部 11 处外，`ffmpeg.rs:14`、`priority.rs:7`、`warning_exempt.rs` 都直接依赖它（共 4 个文件跨 3 个组）。
3. **D 组被 C 组反向依赖**：`niconico.rs:10` 使用 `ffmpeg::PipedIngest`（C→D），FFmpeg 组不能声明「只依赖 A」。
4. **E 组的编译面覆盖全部 30 个模块**：`runtime.rs:19-34` 通过 crate 根再导出（`plugins/mod.rs` 的 11 个 `pub use`）导入 >45 个符号，任何模块缺失都会直接打断 `runtime.rs`。
5. **`history::EventKind` 是最大单点**：14 次引用（danmaku_client 13、ffmpeg 1），涉及 5 个具体变体（`BiliStartFailed`/`FfmpegStuck`/`BiliCounts`/`BiliStartRestricted`/`RoomLocked`）；枚举一变，B/D 两组同时受影响。
6. **WebUI 状态是写入方而非只读**：`webui::state::update_status_cache_with` 接受闭包直接改 `StatusData`（`bilibili.rs:583`、`runtime.rs:178`），`public::snapshot::invalidate_public_status_snapshot` 影响公共页 5s 缓存；这两处不是「日志式」副作用。
7. **集群闸门决定是否真推流**：`cluster::local_monitoring_allowed`（`danmaku_client.rs:1217`、`ffmpeg.rs:2929`、runtime 4 处）、`local_may_push`（runtime 2 处）直接决定弹幕/推流是否执行，不是可选能力。
8. **启动/停机与 history、notify 强绑定**：`launch.rs:327/328/372` 与 `:299` 的 `NotifyWorker` 字段意味着 `runtime` 无法在缺 `history`、`notify` 的情况下完成启动与优雅停机。
9. **FFmpeg 进程组是平台相关代码**：`ffmpeg.rs:739/751` 只在 `cfg(unix)` 生效，Windows 走 `taskkill`（`:753-757`）；`process_group(0)` 在非 Unix 为空实现（`:798`）。
10. **全局可变状态密度高**：插件层 20 个文件持有 `OnceLock`/`LazyLock`/`lazy_static`（45+ 处）+ 约 40 处 `static Mutex/Atomic`，`FFMPEG_SUPERVISOR` 与 `DANMAKU_LIFECYCLE` 是停机正确性的关键锁。

## 8. 没查到的东西

- **未运行构建/测试**：`cargo check`、`cargo test` 均未执行（只读取证），因此「375 个测试是否全绿」「拆组后能否编译」一律 `UNKNOWN`。
- **函数级再导出清单未逐一核对**：`runtime.rs:22-34` 从 `bilistream::plugins::{…}` 导入约 45 个自由函数/类型，本文只统计到模块级依赖与行号，未逐个反查其定义文件与签名。
- **`#[cfg(test)]` 区段判定是脚本推断**：靠括号配平 + 注释/字符串剥离，宏展开生成的代码（如 `lazy_static!` 内部、`tokio::select!`）理论上有误判可能；抽查的 14 个引用点与人工阅读一致，但未逐文件人工复核。
- **`tray`/`updater` 的调用方**：本范围（`plugins/*` + `runtime.rs`）为零命中；`runtime/launch.rs` 的 `run_tray_app`（`:460` 起）有 tray 引用，但 `launch.rs` 不在本任务取证范围，未展开。
- **`webui`/`cluster`/`notify` 的完整 API 面**：只记录了被 `plugins/*`、`runtime.rs` 引用的符号与其定义签名，未盘点这些模块对外暴露但未被引用的接口。
- **真实凭据文件**：按任务约束未读取 `.env*`、cookies、密钥文件；`youtube_cookies.rs`、`youtube_websub.rs` 的路径与密钥处理仅从源码符号层面取证。
