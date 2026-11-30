## 取证前置

| 项 | 结果 |
|---|---|
| 仓库 | `github---yayoinoyume---bilistream`，工作区 `/home/<user>/.lody/repos/.../worktrees/691f52b7-...` |
| HEAD | `9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`（与任务书目标一致，已核对） |
| `git status --porcelain` | 空（0 行） |
| 是否执行 `git checkout --detach` | **未执行**：HEAD 已等于目标提交，且 detach 属于改状态，与只读角色冲突 |
| 是否改分支名 | **未改**：同上 |
| 是否跑测试 | 未跑（只做静态清点） |

---

## 1. 结论（三句话）

1. `src/history` 是**单文件 SQLite 统计库 + 单一写线程 + 只读查询 API**：库名 `data/history.sqlite`，schema v8，共 10 张表 / 17 个索引 / 1 个视图 / 10 个触发器；对外只暴露 `start/flush/clear/refresh_config/emit/emit_at/recording_enabled/bili_sample_secs/open_session_seq/SessionGuard` 这套小接口，但内部对 `config/storage/events/cluster/notify/plugins/webui` 六个模块有 69 处硬引用。
2. `src/webui` 是**一个 admin axum 应用（119 条路由，全部挂在 `/api`，全量走 `require_webui_auth`）+ 一个独立公开监听器（5 条只读路由）+ 内嵌静态前端资产**；状态缓存是真的（`StatusData` 在 `AppState` 进程内，后台 worker 定时刷新），SSE 只发“变更提示”不发数据。
3. `history` 与 `webui` **不是单向依赖**：`webui/api/history.rs` 直接用 `history::schema::open_ro/open_rw` 和 `history::query::*`；而 `history` 的 writer 线程反过来调 `crate::webui::events::publish(HISTORY)`；`history` 的测试还直接调用 `webui::server::build_app`。拆这两个模块必须先处理这 3 条反向边。

---

## 2. `src/history/**` 全貌（问题 1）

### 2.1 文件清单 / 行数 / 测试数

| 文件 | 行数 | `#[test]`+`#[tokio::test]` | 说明 |
|---|---|---|---|
| `src/history/mod.rs` | 702 | 0 | 门面：HANDLE、`start()`、writer 线程、`SessionGuard`、sampler |
| `src/history/schema.rs` | 373 | 0 | v8 基线 SQL、版本闸门、`open_rw`/`open_ro` |
| `src/history/writer.rs` | 883 | 0 | 事件 → 行；`Writer::new/heartbeat/commit_refs/...` |
| `src/history/query.rs` | 2228 | 0 | 只读查询：`parse/summary/sessions/events/stats` + 跨节点 merge |
| `src/history/live_book.rs` | 957 | 10 | B 站 `live_key` 账簿（含 summary claim） |
| `src/history/bili.rs` | 705 | 5 | B 站开播/下播观察、GetInfo 兜底、summary sync |
| `src/history/maintain.rs` | 557 | 0 | 保留期、prune、WAL 预算、incremental vacuum |
| `src/history/enrich.rs` | 313 | 5 | `StopLiveData` 拉取与白名单脱敏 |
| `src/history/capture.rs` | 104 | 1 | 警告帧落盘到 `src/history/fixtures/` |
| `src/history/event.rs` | 4 | 0 | 3 行 re-export：`pub use crate::events::event::*` |
| `src/history/tests.rs` | 4103 | 107 | 主测试体（含 `#[path]` 挂载下面两个） |
| `src/history/completion_tests.rs` | 1000 | 14（其中 1 个 `#[ignore]`） | 停机/flush/保留期/迁移 |
| `src/history/performance_tests.rs` | 132 | 2（**均 `#[ignore]`**） | 需要 `BILISTREAM_HISTORY_BENCH_DB` 环境变量 |
| 合计（不含 `fixtures/`） | **≈12148** | **144**（139 常跑 + 3 ignore + 2 perf ignore… 见下注） | |

注：`#[ignore]` 共 4 处 → `completion_tests.rs:662`、`performance_tests.rs:6`、`performance_tests.rs:44`、`webui/api/stream_control.rs:1302`。history 侧 ignore 计数为 3。

`fixtures/`：`history-v6-28a20792.sqlite`（二进制）、`README.md`(87)、`room_get_info.json`(90)、`stoplivedata_live_session.json`(10)、`stoplivedata_unknown_key.json`(11)。

### 2.2 测试名列表

**`tests.rs`（107）** —
`an_open_relay_session_reports_its_in_window_run_events`、`the_window_boundary_is_the_same_for_the_list_and_the_summary`、`bili_live_window_totals_repeat_across_overlapping_queries`、`new_file_is_incremental_vacuum_and_corrupt_file_is_recreated`、`a_corrupt_file_keeps_its_wal_beside_the_aside`、`read_path_indexes_exist_after_migration`、`a_fresh_database_is_v8_without_the_dead_rollup_table`、`the_v6_fixture_is_what_28a20792_wrote`、`a_fresh_v8_database_has_exactly_the_schema_of_a_bumped_28a20792_v6`、`the_v6_to_v8_bump_adds_the_prune_index_and_keeps_every_row`、`a_shipped_v7_file_gains_the_prune_index_without_rewriting_rows`、`the_prune_asks_about_newer_lives_through_an_index`、`a_bumped_28a20792_database_is_written_and_read_through_the_normal_apis`、`versions_one_to_five_are_refused_and_left_untouched`、`version_zero_with_tables_is_refused_and_left_untouched`、`a_version_newer_than_this_build_is_refused_and_left_untouched`、`a_refused_file_with_a_crash_left_wal_is_left_byte_identical`、`a_v6_file_with_a_crash_left_wal_upgrades_with_the_wal_applied`、`live_row_reads_the_outcome_from_the_stored_phase`、`a_truncated_bucket_series_says_so`、`schema_has_no_revenue_column_and_only_seven_end_reasons`、`unknown_key_fixture_loaded_whole_is_a_failed_fetch`、`live_session_fixture_is_valid_and_keeps_only_the_allowlist`、`stop_live_data_failure_paths`、`failed_summary_leaves_totals_null_and_duration_is_our_own`、`online_peak_comes_from_our_samples`、`missing_live_key_is_pending_while_open_then_skipped`、`getinfo_fixture_has_no_usable_key_and_a_real_one_is_adopted`、`session_adopts_key_from_getinfo_after_start`、`audience_broadcast_follows_bilibili_live_or_source_id`、`live_book_merge_is_order_independent_bounded_and_redacted`、`heartbeat_book_is_stripped_from_the_browser_cluster_view`、`crash_sweep_closes_older_boot_sessions_as_process_restart`、`every_end_reason_round_trips_and_open_session_has_none`、`rtmp_key_never_reaches_db_bytes_or_api_bodies`、`rollup_is_half_open_idempotent_and_exact`、`raw_is_deleted_only_below_watermark_and_past_retention`、`rollups_and_events_expire_at_their_edges`、`params_are_validated_and_clamped`、`stats_tier_points_and_mean`、`sessions_gaps_cursor_and_neighbours`、`events_filter_by_comma_severity_and_kind_prefix`、`peer_errors_map_to_normative_reasons`、`summary_kpis_and_revenue_free_output`、`capture_writes_only_to_the_git_ignored_fixtures_dir`、`clamped_to_days_is_set_only_when_parse_cut_the_range`、`missing_live_key_logs_no_value_and_session_totals_stay_null`、`string_ids_round_trip_percent_encoded_in_query_and_path`、`boot_part_never_repeats_after_restart_or_restore_from_backup`、`peer_body_must_be_a_valid_history_query`、`peer_parts_are_read_only_and_expose_nothing_beyond_the_admin_view`、`retention_deletes_old_rows_and_repeated_ticks_keep_the_db_bounded`、`kpis_count_run_time_completed_runs_and_all_notification_attempts`、`starts_are_half_open_and_appear_only_in_their_start_bucket`、`opening_count_is_one_per_broadcast_not_per_relay_session`、`opening_count_falls_back_to_the_source_id_then_the_session`、`one_broadcast_across_two_nodes_counts_once`、`availability_and_recovery_do_not_use_the_fifty_gap_display_cap`、`non_failure_gaps_and_unrecovered_tails_are_downtime_but_not_recovery`、`delayed_exit_classification_keeps_the_captured_process_exit_time`、`reliability_excludes_open_unclassified_and_planned_terminal_runs`、`empty_stats_parts_never_define_the_merge_grid`、`session_stats_and_online_peak_respect_session_and_range_boundaries`、`clear_empties_every_recorded_table_but_keeps_the_process_book`、`observations_for_a_cleared_session_are_dropped_not_reinserted`、`live_totals_from_a_28a20792_peer_merge_by_their_stated_source`、`cut_off_then_v2_is_one_row_upgraded_to_the_labelled_reason`、`v2_then_cut_off_keeps_the_labelled_reason_and_one_row`、`v2_alone_is_one_row_and_a_later_cut_is_a_new_row`、`repeated_warning_is_one_row_but_a_different_warning_is_kept`、`a_rolled_back_batch_forgets_its_violation_row`、`cut_off_session_with_v2_reason_has_exact_json_fields`、`cut_off_session_with_plain_msg_only`、`cut_off_session_with_only_fallback_has_flag_but_no_detail`、`every_stock_fallback_is_never_a_session_detail`、`cut_off_session_v2_then_plain_msg_shows_v2`、`warning_only_or_non_bili_stopped_sessions_have_no_cut_fields`、`multiple_cut_offs_show_the_latest_non_fallback_detail`、`a_cut_recorded_after_the_session_ended_is_not_its_end`、`the_ended_event_of_a_cut_off_session_uses_the_cut_off_label`、`session_item_serializes_end_fields_as_a_bare_bool_and_string`、`ruling4_a_warning_dialog_never_sets_the_cut_off_fields`、`l4_a_dialog_or_mask_right_after_a_warning_keeps_its_own_row`、`l4_only_cut_off_with_v2_merges_and_a_dialog_cut_keeps_its_row`、`l3_v2_reason_survives_a_restart_and_a_late_plain_cut_off_row`、`ruling4_a_full_screen_mask_warning_never_sets_the_cut_off_fields`、`warning_stop_without_a_real_reason_has_no_detail`、`a_warning_stop_older_than_600_seconds_does_not_mark_the_session`、`a_cut_wins_over_a_warning_stop`、`a_plain_warning_that_did_not_stop_never_marks_the_session`、`ruling4_old_mask_cut_off_rows_are_read_as_stored`、`ruling4_old_dialog_cut_off_rows_are_read_as_stored`、`ruling3_new_rows_store_the_spaced_titles`、`ruling3_old_title_rows_still_work_because_kinds_decide`、`a_start_restricted_note_has_its_own_kind_and_title`

**`completion_tests.rs`（14）** —
`queued_shutdown_facts_are_committed_before_flush_ack_and_reopen`、`failed_or_closed_writer_never_acknowledges_a_successful_flush`、`stalled_writer_flush_times_out_without_blocking_the_other_consumer`、`compact_frames_keep_independent_metrics_and_session_identity`、`newer_schema_is_refused_without_replacing_existing_history`、`failed_batch_rolls_back_rows_and_writer_identity_maps`、`delayed_counts_use_captured_session_and_late_samples_update_one_rollup`、`retention_hides_incomplete_groups_preserves_actives_and_never_reuses_ids`、`event_book_boot_and_reserved_rollup_retention_is_bounded`、`pinned_reader_pauses_writes_and_checkpoint_resumes_within_file_budget`、`pinned_reader_bounds_wal_across_a_complete_maintenance_tick`、`a_down_node_keeps_one_segment_while_probes_disagree`、`clear_control_refuses_an_open_relay_and_deletes_what_it_drained`、`exports_sanitized_real_writer_query_responses`（`#[ignore]`）

**`live_book.rs`（10）** — `restored_open_key_is_unknown_until_one_eligible_lookup_confirms_it`、`restored_old_broadcast_is_retired_without_inventing_its_stop_time`、`the_heartbeat_wire_carries_five_phases_and_refuses_unknown_ones`、`restoration_does_not_quarantine_a_newer_live_fact_observed_during_startup`、`observed_stop_keeps_old_key_closed_across_a_quick_new_broadcast`、`expired_claim_gets_new_round_and_cannot_be_overwritten_by_old_winner`、`fresh_generation_zero_claim_competes_in_first_round_and_expiry_creates_a_later_round`、`a_future_dated_abandoned_claim_does_not_reserve_work_forever`、`same_round_concurrent_claims_converge_before_request_and_failed_is_terminal`、`durable_book_restores_claims_metadata_and_totals_across_restarts`

**`enrich.rs`（5）** — `negative_fraction_is_invalid_and_positive_fraction_is_not_a_count`、`lost_claim_cancels_before_first_request_and_before_delayed_retry`、`future_fetch_errors_cannot_leak_body_or_live_key_into_warning`、`capture_allowlist_rejects_nested_or_string_values_in_numeric_fields`、`live_key_parser_accepts_opaque_keys_but_rejects_sentinels_and_unbounded_values`

**`bili.rs`（5）** — `room_lookup_requires_local_cookie_room_and_execution_or_recorder_permission`、`ownerless_offline_observation_waits_for_recorder_grace_and_stopped_peer_reschedules`、`getinfo_response_cannot_cross_a_room_or_broadcast_transition`、`cancelled_worker_releases_local_flight_but_claim_remains_bounded`、`merged_heartbeat_claims_allow_one_fetch_and_finished_summary_replays_once`

**`capture.rs`（1）** — `warning_frame_shape_keeps_only_the_command_keys_and_reason`
**`performance_tests.rs`（2，全 ignore）** — `history_existing_database_query_latency`、`history_real_cadence_storage_and_latency`

### 2.3 数据库与 schema

- 库文件：`data/history.sqlite`（`src/history/mod.rs:2` 注释；`src/history/mod.rs:211` `dir.join("history.sqlite")`）。WAL 模式、`-wal`/`-shm` 旁路文件（`schema.rs:188-194` pragmas；`schema.rs:244-247` 改名保留）。
- 版本：`SCHEMA_VERSION = 8`（`schema.rs:7`），可从 v6/v7 升级（`schema.rs:12`、`schema.rs:349-364`）。

**表（10）**
| 表 | 行 | 关键字段 |
|---|---|---|
| `meta` | `schema.rs:30` | `key/value`（`legacy_unattributed_before`、`session_id_highwater`，`schema.rs:185`） |
| `boots` | `schema.rs:31-33` | `boot_id/node/started_at/last_seen_at/version` |
| `sessions` | `schema.rs:34-44` | `eid UNIQUE`、`node/boot_id/seq`、`platform CHECK('YT','TW','NC')`、`live_key`、`area_v2`、`room`、`pruned`、`watched_count`、`source_id`、`end_reason` CHECK 7 值 |
| `runs` | `schema.rs:47-51` | `session_id FK … ON DELETE CASCADE`、`exit_code/success/counted_failure/diagnostic/stuck_reason` |
| `node_segments` | `schema.rs:53-56` | `observer/subject/state/reason/initial/minority` |
| `events` | `schema.rs:57-60` | `kind/subject/severity CHECK('info','warn','error')/title/detail/session_id` |
| `notify_sends` | `schema.rs:62-65` | `event_key/phase/ok/code/suppressed/undelivered/dedup_key/mode/trace_id/test` |
| `samples_1m` | `schema.rs:72-76` | 分钟 rollup，PK `(bucket,metric,node,session_id)` WITHOUT ROWID |
| `sample_frames` | `schema.rs:77-78` | 一帧 5 个指标列组（b/f/s=1/2/3，o=10，w=11），PK `(ts,node,session_id)` |
| `"bili_lives"` | `schema.rs:173-182` | `live_key PK`、`summary_phase CHECK(pending/claimed/failed/done/skipped)`、`summary_node/summary_at/summary_generation`、6 个统计列 |

**视图（1）** `samples_raw`（`schema.rs:79-89`）：把 `sample_frames` 展开成每指标一行；等值极值存 NULL，用 `sum/count` 还原。

**触发器（10）** `samples_raw_insert_/delete_{b,f,s,o,w}`（`schema.rs:90,99,106,115,122,131,138,147,154,163`）：写视图即写帧、合并时取 min/max、和为 0 时删帧。

**索引（17）** `schema.rs:45,46,52,61,66,67,68,69,70,71,170,171,172,183,184` + v8 新增 `bili_lives_room_started`（`schema.rs:184`，迁移时 `CREATE INDEX IF NOT EXISTS`，`schema.rs:353-357`）。

**迁移逻辑**（`schema.rs:349-364`）：`version == 0` → 整段 `V8_BASELINE`；`version < 8` → 只建 `bili_lives_room_started` 索引；最后 `user_version = 8`，全程 `unchecked_transaction` + `commit`，不重写行。开库前的纯字节闸门在 `probe_header`（`schema.rs:263-300`）、`refusal`（`schema.rs:302-318`）：v0 且有表 / v>8 / v<6 一律拒绝且不改文件；损坏时改名 `<name>.sqlite.corrupt` 并保留 `-wal`（`schema.rs:196-249`）。

### 2.4 对外 API 与 `SessionGuard`

模块可见性：`pub mod event`、`pub mod live_book`；其余 `pub(crate)`（`mod.rs:5-13`）。

| 项 | 位置 | 行为 |
|---|---|---|
| `pub fn bili_sample_secs() -> u64` | `mod.rs:99` | 读原子变量，默认 5 |
| `pub fn open_session_seq(room: u64) -> Option<u64>` | `mod.rs:105` | 仅当 `OPEN_SEQ!=0 && OPEN_ROOM==room` 返回值 |
| `pub fn recording_enabled() -> bool` | `mod.rs:120` | `HANDLE.is_some() && enabled` |
| `pub fn emit(kind: EventKind)` / `emit_at(at, kind)` | `mod.rs:125,129` | 直通 `crate::events::emit`，有界队列满则丢 |
| `pub async fn flush(timeout) -> bool` | `mod.rs:135-146` | 经控制队列请求 writer flush |
| `pub async fn clear(timeout) -> Result<u64,String>` | `mod.rs:148-164` | 转播中拒绝；writer 线程删表并 `live_book::clear()` |
| `pub async fn start()` | `mod.rs:200-292` | 读配置 → `storage::global().data_dir()` → 建 `Shared` → `events::register("history", 1024, enabled)` → 起 `history-writer` 线程 → `spawn(sampler)` + `spawn(summary_sync)` |
| `pub fn refresh_config(cfg)` | `mod.rs:294-306` | 更新采样间隔、`Shared.cfg`、capture 开关、secrets |
| `pub use bili::{on_bili_started, on_bili_stopped}` | `mod.rs:21`、`bili.rs:…` | B 站开/停播钩子 |
| `pub struct SessionGuard { seq: u64, done: bool }` | `mod.rs:538-541` | 见下 |

**`SessionGuard` 完整签名与行为**（`mod.rs:538-668`）

| 方法 | 行 | 行为 |
|---|---|---|
| `start(&Config, platform, channel_id, channel_name, title)` | `544-553` | 转调 `start_with_area(..., None, None)` |
| `start_with_area(&Config, platform, channel_id, channel_name, title, area_v2: Option<u64>, source_id: Option<&str>)` | `554-602` | ① 先 `refresh_config(cfg)`；② `seq = SEQ.fetch_add(1)+1`；③ `room = cfg.bililive.room.max(0)`；④ `live_book::merged(cfg).open_key(room)` 取 `live_key`，若 `needs_revalidation` 则丢弃；⑤ `platform` 白名单收敛到 `YT/TW/NC`；⑥ `emit(SessionStarted{seq,platform,channel_id,channel_name,title,live_key,source_id,area_v2,room})`（字段经 `logging::safe_text` 截断 80/160）；⑦ 置 `OPEN_ROOM/OPEN_SEQ`；⑧ 若 `live_key.is_none()` 且 HANDLE 存在 → `tokio::spawn(bili::adopt_room_live_key_for_observation)` 兜底，成功后补发 `SessionLiveKey{seq, live_key}` |
| `run_started(&self, run: u64)` | `604-606` | `emit(FfmpegStarted{seq, run})`（**不是** `record_ffmpeg_started`） |
| `seq(&self) -> u64` | `608-610` | 供 `run_history.attach(guard.seq(), run.id())` |
| `run_exited_at(&self, at, run, code: Option<i32>, success, counted_failure)` | `614-623` | 转调 `run_exited_with_diagnostic_at(..., None)` |
| `run_exited_with_diagnostic_at(&self, at, run, code, success, counted_failure, diagnostic: Option<&str>)` | `625-645` | `emit_at(at, FfmpegExited{...})`，`diagnostic` 截断 100（**不是** `record_ffmpeg_exited`） |
| `finish(mut self, reason: EndReason)` | `647-649` | `end(reason)` |
| `fn end(&mut self, reason)` | `651-661` | 幂等；`OPEN_SEQ.compare_exchange(seq, 0)`；`emit(SessionEnded{seq, reason})` |
| `impl Drop for SessionGuard` | `663-667` | `self.end(EndReason::Aborted)` —— 任何 `?`/`continue`/panic/取消都落 `aborted` |

`EndReason` 7 值：`source_ended/bili_stopped/user_stop/intentional_restart/cluster_handoff/process_restart/aborted`（`schema.rs:40-42` CHECK；`src/events/event.rs:7-27`）。

**`live_book` 公开面**（`live_book.rs`）：`BiliLiveMark{room, live_key, started_at, started_by, stopped_at, summary}`(42-52)、`BiliLiveBook{entries}`(115-117)、`join`(177)、`open_key`(211)、`latest`(221)、`restore`(482)、`clear`(488)、`needs_revalidation`(495)、`begin_key_lookup`(499)、`heartbeat_book`(504)、`merged`(510)、`record_started`(524)、`set_stopped`(528)、`observe_stopped`(540)、`claim_summary`(544)、`finish_claim`(548)、`skip_summary`(559)、`should_back_off`(582)、`reset_for_test`(594)。`Debug` 对 `live_key` 打 `<redacted>`（`live_book.rs:53-60`），最多 8 条（`live_book.rs:8`）。

### 2.5 跨模块依赖边（全部 69 处，分类）

| 目标模块 | 位置 | 用途 |
|---|---|---|
| `config` | `mod.rs:73,190,204,294,545,555`；`bili.rs:5,136,371,403,445`；`maintain.rs:4`；`capture.rs:73`；`live_book.rs:510`；`tests.rs:10,1690,1696` | `HistoryConfig`/`HistoryRetention`/`Config`/`load_config` |
| `storage` | `mod.rs:113`(now)、`mod.rs:207`(global().data_dir)；`capture.rs:26`(now)；`tests.rs:32,1893` | 数据目录与时间源 |
| `events` | `mod.rs:126,130`(emit)、`mod.rs:241`(register)；`event.rs:3,4`(re-export `EventKind`/`METRICS`)；`writer.rs:593,619`(NodeState) | 与进程事件总线互操作（**核心耦合**） |
| `cluster` | `bili.rs:148,315,481`(`local_monitoring_allowed`)；`live_book.rs:512`(`peer_live_books`，见 `cluster/state.rs:120`)；`cluster/types.rs:106-110`(`bili_live: Option<BiliLiveBook>` 放进心跳类型)；`cluster/fencing.rs:448,512`(emit `LocalFault`、塞 `heartbeat_book`)；`tests.rs:1217,1690-1804` | 集群心跳携带 live book；权限判定 |
| `notify` | `bili.rs:149,316`(`is_recorder`)、`bili.rs:482`；`history/api` 侧 `webui/api/history.rs:939,943`(`recorder_status`/`dropped`)；`notify/sink.rs:38` 发 `NotifySent` | 记录器身份 + 通知统计入库 |
| `plugins` | `mod.rs:677,680,699`(`ffmpeg::is_ffmpeg_running`/`get_ffmpeg_network_stats`/`get_ffmpeg_speed`)；`bili.rs:157,179,357,373,405,418,480`(`bilibili::bili_room_info`/`history_account_ready`/`bili_stop_live_data`) | 采样与 B 站 API |
| `webui` | **`mod.rs:500`** `crate::webui::events::publish(crate::webui::events::HISTORY)`；`tests.rs:11,1895,1897,1912` | 唯一生产反向边（writer → SSE 提示）+ 测试装配 |
| `logging` | `mod.rs:382,578-580,642`；`query.rs:165`；`schema.rs:222`；`writer.rs:91` | 脱敏与截断 |

### 2.6 外部 crate 依赖（实际 import）

`rusqlite`(5 处)、`serde`/`serde_json`、`tokio`(mpsc/oneshot/time/rt)、`getrandom`(`mod.rs:178`)、`std`。Cargo 侧对应 `Cargo.toml:70` `rusqlite = { 0.40.1, features=["bundled","backup","fallible_uint","hooks"] }`。**`zip`、`axum`、`tower` 在 history 内零引用。**

---

## 3. `src/webui/**` 全貌（问题 2）

### 3.1 文件清单 / 行数 / 测试数

**Rust 后端（41 个文件，≈24600 行，199 个测试）**

| 文件 | 行 | 测试 |
|---|---|---|
| `api/notify.rs` | 2116 | 12 |
| `api/cluster_membership_tests.rs` | 1973 | 16 |
| `listen.rs` | 1721 | 14 |
| `api/config.rs` | 1493 | 11 |
| `api/stream_control.rs` | 1476 | 11（含 1 `#[ignore]`） |
| `api/history.rs` | 1412 | 9 |
| `api/cluster.rs` | 913 | 3 |
| `api/cluster_membership.rs` | 910 | — |
| `api/setup.rs` | 981 | 6 |
| `api/mod.rs` | 744 | 22 |
| `public/server.rs` | 720 | 16 |
| `public/payload.rs` | 668 | 9 |
| `api/status.rs` | 617 | — |
| `state.rs` | 592 | 3 |
| `public/thumbnails.rs` | 565 | 13 |
| `api/stream_switch.rs` | 555 | 2 |
| `stream_list/mod.rs` | 544 | 6 |
| `api/setup_data.rs` | 499 | 5 |
| `sessions.rs` | 487 | 4 |
| `api/crop.rs` | 491 | — |
| `listen_peer_tests.rs` | 419 | 5 |
| `restart.rs` | 398 | 4 |
| `public/streams/images.rs` | 401 | — |
| `api/manage.rs` | 354 | 1 |
| `server.rs` | 352 | 0 |
| `stream_list/filters.rs` | 318 | 13 |
| `public/snapshot.rs` | 302 | 6 |
| `public/streams/payload.rs` | 893 | — |
| `api/admin_stream_list.rs` | 202 | 1 |
| `api/notify_forward.rs` | 204 | — |
| `api/storage.rs` | 189 | — |
| `events.rs` | 143 | 1 |
| `stream_list/facts.rs` | 125 | 2 |
| `api/holodex_auth.rs` | 94 | — |
| `assets.rs` | 90 | 2 |
| `api/youtube_api_status.rs` | 27 | — |
| `static_assets.rs` | 254 | 2 |
| `public/streams/mod.rs` | 90 / `snapshot.rs` 232 | — |
| `mod.rs` | 14 | 0 |

**内嵌静态前端资产（`include_bytes!`，`assets.rs:9-25`，无 Rust 测试）**

| 文件 | 行 |
|---|---|
| `webui/dist/index.html` | 2785 |
| `webui/dist/{styles,shared,responsive}.css` | 各 1（压缩单行） |
| `webui/dist/js/{main,analytics,theme}.js` | 10 / 4 / 1 |
| `webui/public-dist/index.html` | 318 |
| `webui/public-dist/public.css` | 1 |
| `webui/public-dist/js/main.js` | 3 |
| `icon*.png` ×4 | 二进制 |

构建脚本 `webui/build.mjs`，源码在 `webui/{src,public-src,tests,mock}`。资产打包由 `assets.rs` 的 `BUNDLED_ASSETS` 固定 15 项 + 测试 `every_admin_and_public_asset_is_bundled`（`assets.rs:73-89`）保证不漏。

### 3.2 路由表（admin 应用，全部挂在 `/api` → `server.rs:334` `.nest("/api", api_router)`）

统一中间件：`require_webui_auth`（`server.rs:310`，实现在 `listen.rs:848`）。分三类放行：公开白名单 8 条（`listen.rs:918-930`：`/health`,`/api/health`,`/auth`,`/api/auth`,`/login`,`/api/login`,`/logout`,`/api/logout`）、`RouteClass::Bootstrap`（带 `Authorization` 直接 401）、`RouteClass::Recognition`（强制签名）；其余要么 peer 签名（`Authorization` 存在则必须命中 `TABLE`，否则 401，`listen.rs:882-893`），要么浏览器 cookie/回环免密（`listen.rs:895`）。另外 `browser_forbidden` 让浏览器永不触达 peer-only/operation 路径（`cluster/peer_call.rs:235-244`）。

「读/写/流」= R 只读；W 写（配置/状态/文件/外部副作用）；S 流式；P 需 peer 签名（浏览器不可达）。

| Method | Path | Handler 位置 | 类型 | 功能 | 模块 |
|---|---|---|---|---|---|
| GET | `/api/health` | `server.rs:22` | R | 存活探针 | 基础 |
| GET | `/api/auth` | `listen.rs:476` | R | 认证状态 | 认证 |
| POST | `/api/auth/password` | `listen.rs:602` | W | 改面板密码 | 认证 |
| POST | `/api/login` | `listen.rs:747` | W | 换会话 cookie | 认证 |
| POST | `/api/logout` | `listen.rs:820` | W | 登出 | 认证 |
| GET | `/api/version` | `api/setup.rs:795` | R | 版本信息 | 基础 |
| GET | `/api/status` | `api/status.rs:359` | R | 仪表盘状态快照 | 状态 |
| GET | `/api/events` | `webui/events.rs:40` | **S** | SSE 变更提示 | 状态 |
| GET | `/api/network-status` | `api/status.rs:441` | R | 实时推流指标 | 状态 |
| GET | `/api/cluster/status` | `api/cluster.rs:89` | R | 集群视图 | 集群 |
| POST | `/api/cluster/heartbeat` | `api/cluster.rs:116` | W/P | 收节点心跳（含 `bili_live`） | 集群 |
| POST | `/api/cluster/self-check` | `api/cluster.rs:140` | P | 自检（`self_check.rs:11` 路径） | 集群 |
| POST | `/api/cluster/drain` | `api/cluster.rs:158` | W/P | 排空节点 | 集群 |
| POST | `/api/cluster/auto-failover` | `api/cluster.rs:259` | W/P | 自动切主开关 | 集群 |
| POST | `/api/cluster/failover` | `api/cluster.rs:512` | W/P | 手动切主 | 集群 |
| POST | `/api/cluster/restart-node` | `api/cluster.rs:634` | W/P | 远端重启 | 集群 |
| POST | `/api/cluster/public-status` | `api/cluster.rs:381` | W | 公开页归属设置 | 集群/公开 |
| POST | `/api/cluster/apply-public-status` | `api/cluster.rs:345` | P | 下发公开页归属 | 集群/公开 |
| GET | `/api/cluster/export-config` | `api/cluster.rs:466` | R/P | 导出受管配置 | 集群 |
| GET | `/api/cluster/yt-index` | `api/cluster.rs:480` | R/P | YouTube 索引 | 集群 |
| POST | `/api/cluster/apply-node-mode` | `api/cluster.rs:495` | P | 节点角色 | 集群 |
| POST | `/api/cluster/sync-config` | `api/cluster.rs:699` | P | 同步受管配置 | 集群 |
| POST | `/api/cluster/cache-active-monitor-state` | `api/cluster.rs:733` | P | 缓存监控开关态 | 集群 |
| POST | `/api/cluster/push-config` | `api/cluster.rs:759` | W | 推配置给成员 | 集群 |
| GET | `/api/history/status` | `api/history.rs:1001` | R | 统计库状态 | **统计** |
| GET | `/api/history/summary` | `api/history.rs:780` | R | KPI 汇总 | 统计 |
| GET | `/api/history/sessions` | `api/history.rs:787` | R | 场次分页 | 统计 |
| GET | `/api/history/events` | `api/history.rs:794` | R | 事件分页 | 统计 |
| GET | `/api/history/stats` | `api/history.rs:801` | R | 时序统计 | 统计 |
| POST | `/api/history/clean` | `api/history.rs:829` | W | 清空（本地+成员） | 统计/集群 |
| POST | `/api/cluster/v1/history` | `api/history.rs:1024` | R/P | 成员自答查询 | 统计/集群 |
| POST | `/api/cluster/v1/history/clean` | `api/history.rs:884` | W/P | 成员删自己的表 | 统计/集群 |
| GET | `/api/cluster/membership` | `api/cluster_membership.rs:190` | R | 成员关系 | 集群 |
| POST | `/api/cluster/create` | `api/cluster_membership.rs:232` | W | 建集群 | 集群 |
| POST | `/api/cluster/prepare-join` | `api/cluster_membership.rs:241` | W | 准备加入 | 集群 |
| POST | `/api/cluster/membership/operations` | `api/cluster_membership.rs:290` | W | 提交操作 | 集群 |
| GET | `/api/cluster/membership/operations/{id}` | `api/cluster_membership.rs:605` | R | 查操作 | 集群 |
| POST | `…/{id}/retry` | `api/cluster_membership.rs:612` | W | 重试 | 集群 |
| POST | `/api/cluster/membership/leave` | `api/cluster_membership.rs:845` | W | 退出 | 集群 |
| POST | `/api/cluster/v1/hello` | `api/cluster_membership.rs:696` | P | 配对握手 | 集群 |
| POST | `/api/cluster/v1/pairing/reserve` | `api/cluster_membership.rs:710` | P | 预留成员位 | 集群 |
| POST | `/api/cluster/v1/settings` | `api/cluster.rs:443` | P | 应用设置 | 集群 |
| POST | `/api/cluster/v1/membership/forward` | `api/cluster_membership.rs:893` | P | 转发成员操作 | 集群 |
| GET/POST | `/api/cluster/v1/notify/openid` | `api/notify.rs:1205` / `:1177` | P | 拉/推 openid | 集群/通知 |
| POST | `/api/cluster/v1/notify/credentials` | `api/notify.rs:1246` | W/P | 转发凭据保存 | 集群/通知 |
| POST | `/api/cluster/v1/operation/{prepare,decision,abort,finish,status}` | `cluster_membership.rs:776,807,815,823,834` | P | 成员操作状态机 | 集群 |
| POST | `/api/cluster/v1/membership/recognition` | `api/cluster_membership.rs:866` | P | 密钥探针 | 集群 |
| GET/POST | `/api/config` | `api/config.rs:3` / `:643` | R/W | 读（脱敏）/写（带 `secret_revision` CAS） | 配置 |
| GET/PUT | `/api/notify` | `api/notify.rs:240` / `:830` | R/W | QQ 通知配置 | 通知 |
| GET | `/api/notify/status` | `api/notify.rs:1371` | R | 机器人状态 | 通知 |
| POST | `/api/notify/test` | `api/notify.rs:1422` | W | 发测试消息 | 通知 |
| DELETE | `/api/notify/openid` | `api/notify.rs:1084` | W | 解绑 | 通知 |
| POST/DELETE | `/api/notify/bind` | `api/notify.rs:1462` / `:1491` | W | 扫码绑定/取消 | 通知 |
| GET | `/api/storage` | `api/storage.rs:38` | R | 存储状态 | 存储 |
| POST | `/api/storage/backup` | `api/storage.rs:115` | W | 导出加密备份 | 存储 |
| POST | `/api/storage/restore` | `api/storage.rs:145` | W | 导入（body 上限 48 MiB） | 存储 |
| GET | `/api/cluster/capabilities` | `api/storage.rs:167` | R/P | 集群能力 | 集群 |
| GET/POST/DELETE | `/api/youtube/cookies` | `api/storage.rs:49,63,70` | R/W | Cookie 导入/清除 | 存储 |
| GET/POST | `/api/player-filter` | `api/storage.rs:77,87` | R/W | 过滤词 | 配置 |
| POST | `/api/priority-channel` | `api/config.rs:1094` | W | 优先频道 | 配置 |
| POST | `/api/priority-channel/release-warning` | `api/stream_control.rs:111` | W | 解除警告保持 | 控制 |
| POST | `/api/start` | `api/stream_control.rs:19` | W | 开播（含人脸认证分支） | 控制 |
| POST | `/api/stop` | `api/stream_control.rs:65` | W | 下播 | 控制 |
| POST | `/api/restart` | `api/stream_control.rs:85` | W | 重启推流 | 控制 |
| POST | `/api/server/restart` | `api/stream_control.rs:245` | W/P | 重启进程 | 控制 |
| POST | `/api/danmaku` | `api/stream_control.rs:369` | W | 发弹幕 | 控制 |
| POST | `/api/cover` | `api/stream_control.rs:433` | W | 换封面 | 控制 |
| POST | `/api/area` | `api/stream_control.rs:472` | W | 改分区 | 控制 |
| POST | `/api/title` | `api/stream_control.rs:495` | W | 改标题 | 控制 |
| GET | `/api/channels` | `api/stream_control.rs:665` | R | 频道列表 | 数据 |
| POST | `/api/channels/resolve-youtube` | `api/setup_data.rs:481` | R | Handle/URL → channel_id | 向导 |
| GET | `/api/niconico/session` | `api/status.rs:596` | R | NC 会话 | 状态 |
| POST | `/api/niconico/session/check` | `api/status.rs:607` | W | 校验 NC 会话 | 状态 |
| GET | `/api/areas` / `/api/areas/catalog` | `api/stream_control.rs:671` / `api/setup_data.rs:107` | R | 分区 | 数据 |
| POST | `/api/channel` | `api/stream_control.rs:526` | W | 改单平台频道 | 控制 |
| GET | `/api/setup-status` | `api/setup.rs:21` | R | 向导状态 | 向导 |
| GET | `/api/logs` | `api/setup.rs:74` | R | 日志尾 | 诊断 |
| POST | `/api/setup/save-config` | `api/setup.rs:280` | W | 首跑保存+建密码 | 向导 |
| POST | `/api/setup/holodex-favorites` | `api/setup_data.rs:13` | R | Holodex 收藏导入 | 向导 |
| GET | `/api/setup/login-status` | `api/setup.rs:499` | R | B 站登录态 | 向导 |
| POST | `/api/setup/login` | `api/setup.rs:511` | W | 触发登录 | 向导 |
| GET | `/api/setup/qrcode` | `api/setup.rs:546` | R | 登录二维码 | 向导 |
| POST | `/api/setup/poll-login` | `api/setup.rs:577` | W | 轮询登录 | 向导 |
| GET | `/api/setup/bili-room` | `api/setup.rs:610` | R | 解析房间号 | 向导 |
| GET | `/api/update/check` | `api/setup.rs:637` | R | 查更新 | 更新 |
| GET | `/api/update/status` | `api/setup.rs:719` | R | 更新进度 | 更新 |
| POST | `/api/update/download` | `api/setup.rs:666` | W | 下载安装 | 更新 |
| GET | `/api/deps/status` | `api/setup.rs:807` | R | 依赖状态 | 诊断 |
| GET | `/api/holodex/streams` | `api/admin_stream_list.rs:75` | R | Holodex 直播列表 | 数据 |
| GET | `/api/holodex/auth/status` | `api/holodex_auth.rs:7` | R | Holodex 授权 | 数据 |
| GET | `/api/youtube/keys` | `api/youtube_api_status.rs:8` | R | YT key 池状态 | 数据 |
| POST | `/api/holodex/switch` | `api/stream_switch.rs:133` | W | 切到某路流 | 控制 |
| GET | `/api/refresh/{youtube,twitch,niconico}` | `api/status.rs:450,485,519` | R | 手动刷新状态 | 状态 |
| GET | `/api/refresh/priority-channel` | `api/status.rs:554` | R | 刷新优先频道 | 状态 |
| GET/POST | `/api/banned-keywords` | `api/stream_control.rs:683,719` | R/W | 屏蔽词 | 配置 |
| POST | `/api/toggle-{youtube,twitch,niconico}-monitor` | `api/stream_control.rs:773,819,869` | W | 监控开关 | 配置 |
| GET/POST/PUT/DELETE | `/api/manage/areas`、`/api/manage/areas/{id}` | `api/manage.rs:148,164,285,301` | R/W | 分区 CRUD | 管理 |
| GET/POST/PUT/DELETE | `/api/manage/channels`、`/{name}` | `api/manage.rs:183,209,249,316` | R/W | 频道 CRUD | 管理 |
| POST | `/api/crop/capture/{platform}` | `api/crop.rs:9` | W | 抓帧取裁剪区域 | 裁剪 |
| POST | `/api/crop/update` | `api/crop.rs:317` | W | 存裁剪 | 裁剪 |
| POST | `/api/ffmpeg-cache/update` | `api/crop.rs:427` | W | 时移缓存 | 时移 |
| GET | `/api/crop/{platform}` / `/api/ffmpeg-cache/{platform}` | `api/crop.rs:393` / `:466` | R | 读裁剪/时移 | 裁剪 |

路由总量：`server.rs` 内 `.route(` **119 次**（同路径多 method 合并在一条）。

**公开监听器（独立端口，独立 Router，`public/server.rs:194-197`，全部 GET，无鉴权）**

| Method | Path | Handler | 类型 |
|---|---|---|---|
| GET | `/health` | `public/server.rs:43` | R |
| GET | `/t/{key}` | `public/thumbnails.rs`（`read_thumbnail`） | R |
| GET | `/api/public/status` | `public/server.rs:47` | R（TTL 5s + ETag） |
| GET | `/api/public/streams` | `public/server.rs:58` | R（≤30s） |
| GET | `/api/public/areas` | `public/server.rs`（`public_areas`，≤300s） | R |

监听器由 `start_public_status_supervisor`（`public/server.rs:213-243`）每 15s 决定起停，归属来自 `cluster.public_status`。

### 3.3 状态缓存链路（核对 `StatusData` / `apply_network` / `apply_live_status` / `update_status_cache`）

- `StatusData` 定义在 `webui/state.rs`（`BiliStatus` 字段见 `state.rs:60-88`），**进程内缓存**，实体在 `AppState`（`src/app_state.rs:23-38`）。
- `BiliStatus::apply_live_status(&BiliLiveStatus)`（`state.rs:95-112`）：覆盖 `is_live/title/area_id/area_name/online/live_start_ts`，`area_name` 空则回落 `plugins::area_name_or_unknown`。
- `BiliStatus::apply_room_lock`（`state.rs:114-118`）：未来 `lock_till` 才算封禁。
- `BiliStatus::apply_network(NetworkStatus)`（`state.rs:119-133`）：11 个推流指标整体覆盖（速度/码率/fps/帧数/时长/时移/历史曲线）。
- `update_status_cache(status)`（`state.rs:227-229`）/ `update_status_cache_with(fn)`（`state.rs:231`）→ `AppState::update_status_cache(_with)`（`src/app_state.rs:128,139`）。
- 刷新链路：`start_status_refresh_worker`（`api/status.rs:37-59`，`serve_prepared` 里 `server.rs:52` 启动）→ 循环调 `refresh_status_snapshot`（`api/status.rs:62-120`）→ 每次先 `refresh_status_cache_config_from`（`state.rs:250`，写回 `apply_status_cache_config`，`state.rs:256`）→ 逐平台 `refresh_{bilibili,youtube,twitch,niconico,priority_channel}_status_cache_with_config`（`api/status.rs:122,155,190,223,262`）→ 平台失败只 `warn`；未配置则清空对应平台状态；返回 `cfg.interval` 作为下轮间隔（取 `max(5)`）。
- 唤醒：`request_status_refresh`（`state.rs:237`）让 worker 立刻醒；`refresh_live_status_background`（`api/status.rs:13-26`）是 fire-and-forget 版。
- 实时指标合并：`apply_realtime_stream_metrics`（`api/status.rs:341`）——SSE 之外，`/api/status` 读缓存前用它把 ffmpeg 实时值并进去。
- 缓存变更**不自动广播**：谁改谁自己 `events::publish(STATUS|CLUSTER|CONFIG|HOLODEX|HISTORY)`（`webui/events.rs:10-24`）。

### 3.4 SSE（`/api/events`）

- 实现 `webui/events.rs:40-97`，用 `futures_util::stream::unfold` + `axum::response::sse::Sse`。
- **事件名 = 变更类别**，payload 恒为 `"changed"`：`Event::default().event(kind).data("changed")`（`events.rs:83`）。类别常量：`status/cluster/config/holodex/history`（`events.rs:10-24`）。
- 背压：`broadcast::RecvError::Lagged` → 发 `event("refresh").data("all")`（`events.rs:85-87`）；`Closed` → 结束流（`events.rs:88`）。
- 心跳：`Sse::new(stream).keep_alive(KeepAlive::default())`（`events.rs:96`），即 axum 默认（约 15s 注释行）。
- 断连清理：**每收发一轮都重新鉴权**：`auth.access(&headers)` 校验会话有效且 `snapshot.revision == generation.0`（`events.rs:57-62, 73-78`）；同时 `changes.changed()` 一旦触发（改密码等）立即 `return None` 关流（`events.rs:63`）。测试 `credential_change_closes_idle_stream_and_subscribe_race_without_client_cooperation`（`events.rs:107-143`）覆盖“未轮询的流也会被关”。
- 授权信息在中间件里注入 `Extension<AuthGeneration>`（`listen.rs:895-905`），避免订阅与鉴权之间的空洞。

### 3.5 关键接口输入/输出契约（摘要）

| 接口 | 输入 | 输出/行为 |
|---|---|---|
| `GET /api/config` | — | `config_response(cfg)`（`api/config.rs:143-208`）：`riot/holodex/youtube` 三类密钥返回 `*_configured` 布尔 + `*_mask`（`•` 逐字符替换，`config.rs:10-15`）+ `secret_revision`；代理密码只遮 authority（`config.rs:17-38`） |
| `POST /api/config` | `UpdateConfigRequest`（`api/config.rs:211`，全部 `Option`）+ `expected_secret_revision`/`expected`（`serde(skip_serializing)`） | 保存配置、`refresh_status_cache_config_from`、`crate::history::refresh_config(&cfg)`（`config.rs:1048`）、必要时 `set_config_updated()` 与集群开关同步 |
| `GET /api/history/*` | query string（`query::Query` 字段：`from,to,bucket,tz_offset_min,calendar,channel,platform,id,limit,cursor,kinds,severities,subject,metrics,session,max_points,tier`，`history/query.rs:34-77`，`deny_unknown_fields`） | `{success:true,data:…}` + 强 ETag（`api/history.rs:70-118`）；未压缩前 >1 MiB → 413；`If-None-Match` 命中 → 304 |
| `POST /api/history/clean` | 无 body | 本地 `history::clear` 30s，再逐成员 `HISTORY_CLEAN` 35s；返回 `{rows,nodes,failed}`（`api/history.rs:829-878, 884-889`） |
| `POST /api/cluster/v1/history` | `PeerRequest{name,query}`（`api/history.rs:300-306`，16 KiB 上限） | 只读连接；`check_peer_request` 拒未知 name/非法 query，`stats` 的 `raw_from` 按本节点 `rollup_days` 截断（`api/history.rs:1041-1066`） |
| `POST /api/storage/backup` | `{password}` | `storage::Store::export_backup` → `crypto::export`（PBKDF2-HMAC-SHA256 派生，`storage/crypto.rs:67-89`），返回 `application/octet-stream` 附件 |
| `POST /api/storage/restore` | `{password, backup_base64}` | 先限 48 MiB，`crypto::restore` 解密 → JSON 校验 → **仅允许空数据目录**；集群受管状态运行时拒绝覆盖，`config.cluster.enabled` 会被清洗（`storage/mod.rs:470-520`） |
| `POST /api/start` | `{platform?: "YT"|"TW"|"NC"}` | 成功 `{}`；人脸认证返回 `{requires_face_auth:true, qr_url, qr_image}`（`api/stream_control.rs:42-58`，来源 `plugins/bilibili.rs:507-534`） |
| `POST /api/holodex/switch` | `SwitchStreamRequest{channel_id, area_id?, title?, topic_id?, status?, platform?, external_link?, twitch_channel_id?}`（`api/stream_switch.rs:20-33`） | 换转播目标并同步监控配置 |
| `POST /api/setup/save-config` | `SetupConfigRequest{panel_password?, room, auto_cover, enable_danmaku_command, interval, anti_collision, youtube_*/twitch_*/niconico_*, selected_areas[]}`（`api/setup.rs:85-109`） | 首跑写配置并建密码（`prepare_create`） |
| `POST /api/setup/holodex-favorites` | `{api_key, jwt}`（`api/setup_data.rs:8-11`） | 校验 JWT 过期 → 拉收藏 → 只留合法 channel id 去重 |
| `POST /api/channels/resolve-youtube` | `{input}`（`api/setup_data.rs:477-479`） | `plugins::youtube_channel::resolve_channel_id` → `{channel_id}` |
| `POST /api/crop/update` | `{platform, enabled, width?, height?, x?, y?}`（`api/crop.rs:308-315`） | 写 `cfg.{youtube,twitch,niconico}.crop` |
| `POST /api/ffmpeg-cache/update` | `{platform, enabled, latency_secs?}`（`api/crop.rs:421-425`） | 写时移缓存配置 |
| `POST /api/notify/bind` | `BindRequest{mode, replace}`（`api/notify.rs:1454-1459`），必须 `application/json` | 交命令给 notify worker，30s 超时 → 504（`api/notify.rs:1462-1490`） |

### 3.6 外部 crate 依赖（webui 实际 import）

`axum`(35)、`tower`(3)、`tower_http`(5：compression/set-header/limit/fs/cors)、`serde`/`serde_json`、`tokio`、`futures_util`(2)、`sha2`（ETag：`api/history.rs:79`、`public/mod.rs:…`、`static_assets.rs:…`、`sessions.rs`）、`base64`（crop/setup/storage）、`percent_encoding`（`api/config.rs`）、`qrcode`（`api/setup.rs`）、`rusqlite`（间接经 `history::schema`）。

**`zip`**：全仓仅 `src/deps.rs:341,398`、`src/updater.rs:244` 使用，**webui 内零引用**。
**`tokio-stream`**：全仓零引用。

「Phase 1 禁用的依赖」清单：**UNKNOWN**（见第 6 节）。

---

## 4. 依赖关系汇总（问题 3，供拆卡用）

### 4.1 `history → webui`（生产代码仅 1 处）
- `src/history/mod.rs:500` `crate::webui::events::publish(crate::webui::events::HISTORY)` —— writer 线程每 ≥5s 最多发一次 SSE 提示。方向是 **history 依赖 webui**，拆包时要么反转成回调特征，要么保留 `webui::events` 为独立小 crate。
- 测试侧：`history/tests.rs:11`（`webui::api::history::{PeerRequest,Peers,Scope}`）、`:1893-1897`（`storage::Store::open` + `webui::listen::AuthState::open` + `webui::server::build_app`）、`:1912`（`webui::listen::is_public_api_path`）。

### 4.2 `webui → history`
- `webui/api/history.rs:6,9,84,427,454,834,885,945,948,959,983,1058,1064` —— 查询/清理/状态全部直连 `history::{query,schema,MissingNode,clear,shared}`。
- `webui/api/history.rs:185,1150,1263` —— 测试里直接 `history::schema::open_rw`。
- `webui/api/config.rs:1048` —— 配置保存后 `history::refresh_config(&cfg)`。
- `src/runtime/launch.rs:327`（`history::start()`）、`:372`（`history::flush(2s)`）；`src/runtime.rs:2424,2480,3047`（`SessionGuard` 生命周期）。

### 4.3 与 `notify` 的耦合
- 单向事件：`notify/sink.rs:38` 发 `EventKind::NotifySent` → history writer 写 `notify_sends`（`writer.rs:419`）。**无直接函数调用**。
- 反向读：`webui/api/history.rs:939` `notify::recorder_status()`、`:943` `notify::dropped()["commands"]`；`history/bili.rs:149,316,482` `notify::is_recorder()`。
- 通知配置/凭据：`webui/api/notify.rs` 全量依赖 `crate::notify::{credentials,config,status_view,worker_running,send_command,openid_sync}`（`notify.rs:13,106,248-249,369-425,543,598-709,1491`）。
- 集群转发：`webui/api/notify_forward.rs:7` 依赖 `notify::{credentials, openid_sync::PeerLink, store, NotifyConfig, Refusal}`。

### 4.4 与 `cluster` 的耦合
- history：`live_book::merged`（`live_book.rs:510-522`）读 `cluster::peer_live_books`（`cluster/state.rs:120`）；`cluster/types.rs:106-110` 把 `BiliLiveBook` 塞进心跳类型；`cluster/fencing.rs:448-450` 发 `LocalFault`、`:512` 塞 `heartbeat_book()`；`bili.rs:148,315,481` 用 `cluster::local_monitoring_allowed` 判权限。
- webui：`server.rs:56-57` 起 `cluster::start_cluster_worker` + `membership::start_recovery_worker`；`server.rs:96,115,156-183,331` 用集群常量/`PeerCompression`；`api/history.rs:349,894` 用 `cluster::peer_call::{routes,PeerCallError,call}`；`listen.rs:856-893` 用 `peer_call::{peer_route,RouteClass,browser_forbidden,member_node_id,AuthenticatedNode}` 做鉴权分流；`listen.rs:122-182` 依赖 `membership::Membership/Runtime` 与 `peer_auth::*`。
- 路由表是双方共享的单一事实源：`cluster/peer_call.rs:194-223`（`TABLE`），`routes::HISTORY` = `POST /api/cluster/v1/history` 16 KiB→1 MiB（`peer_call.rs:53-57`），`routes::HISTORY_CLEAN` = `POST /api/cluster/v1/history/clean` 1 KiB→4 KiB（`peer_call.rs:58-62`）。

---

## 5. 风险点（改动可能影响哪里）

1. **`history::start` 必须早于事件总线 seal**（`mod.rs:241` `events::register("history", 1024, …)`；`events/mod.rs:116` `seal()`）。漏注册 = 统计静默无数据，无报错。
2. **writer 线程持有唯一 RW 连接**（`mod.rs:260-262`、`schema.rs:open_rw`）。任何在别处 `open_rw` 的行为都会破坏“单写者”前提；`webui/api/history.rs:185,1150` 已只在测试里这么做。
3. **`clear` 与转播互斥**（`mod.rs:378-380` 靠 `OPEN_SEQ`）。拆包后若丢失共享的 `OPEN_SEQ`，会允许“转播中清库”。
4. **`SessionGuard::Drop` 是 `aborted` 的唯一来源**（`mod.rs:663-667`）。任何提前 `take()`/`mem::forget`/线程迁移都会把“正常结束”记成 `aborted`。
5. **SSE 的鉴权绑定在 `AuthGeneration`**（`events.rs:57-78`）。改动 `require_webui_auth` 或会话 revision 语义会静默关流（前端表现为“刷新失效”）。
6. **`bili_lives` 存在于统计库却被集群心跳引用**（`cluster/types.rs:110`）。把 `live_book` 从 history 拆出会同时动 `cluster` 序列化契约。
7. **公开监听器与 admin 监听器共享静态资产**（`static_assets::router(true/false)`，`PUBLIC_SHARED` 白名单 `static_assets.rs:12`）。改资产目录会同时影响两页。
8. **备份恢复只在空目录生效**（`storage/mod.rs:505-513`），且 `cluster.enabled` 配置会被清洗；集群接线后这条限制更容易被触发。
9. **`history` 的 144 个测试与 `webui` 的 199 个测试全部是静态计数，未执行**；其中 `history/tests.rs` 有 6 处依赖 `webui::server::build_app` 的装配测试，拆包会连带失败。

---

## 6. 没查到 / 不能确认

- **Phase 归属**（Phase 2 核心 / Phase 4 / Phase 5）：本仓库 `docs/` 下 `grep 阶段|Phase` **零命中**，无任何阶段文档 → 无法从代码推断阶段映射。路由表中“模块”列是代码事实，“阶段”列交由编排者裁定。
- **Phase 1 禁用的依赖清单**：同样不在本仓库 → `UNKNOWN`。可确认的只有：webui 实际使用 `axum 0.8 / tower 0.5 / tower-http 0.7`，未用 `tokio-stream`，`zip 8` 仅用于依赖下载与自动更新。
- **`record_ffmpeg_started` / `record_ffmpeg_exited`**：全仓 `grep` **零命中**，任务书里的这两个名字在本提交不存在，实际方法名是 `run_started` / `run_exited_at` / `run_exited_with_diagnostic_at`。
- **运行时行为**：未启动服务、未跑 `cargo test`、未打网络请求；所有“行为”描述均来自源码与测试断言，不是实测。
- **前端 JS 逻辑**：`webui/dist/*.js` 是构建产物（10/4/1 行），未展开分析；`webui/src/**` 未清点。
- **`src/webui/api/history.rs` 的 1293 行其余部分**（测试夹具、peer clamp 细节）只做了抽样阅读，未逐行核对。
- **`fixtures/history-v6-28a20792.sqlite`** 是二进制，未解析其内容（其一致性由 `tests.rs` 的守卫测试保证）。
