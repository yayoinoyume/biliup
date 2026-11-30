## P1-01 交付报告（建造者）

### 1. 交付事实

| 项 | 值 |
|---|---|
| 基准 SHA（base） | `271851c4cc81fd7ae85c3b9136a0bb3c21281417` |
| 提交 SHA（HEAD） | `6e7276aa4e7ff955df39b862d7b456d43995a2aa` |
| 分支 | `task/phase1/P1-01`（由 Lody worktree 分支 `session/178241d9` 改名而来，未 push / 未合并 / 未打 tag） |
| 主机 | `LAPTOP-PP66IJ89-WSL2`，worktree `/home/<user>/.lody/repos/github---yayoinoyume---biliup/worktrees/<SESSION_ID>` |
| 工作树 | `git status --porcelain` 为空（`.work/` 临时参考仓库已删除） |
| 越界检查 | `git diff --name-only BASE..HEAD` 35 个文件全部命中白名单；无 `crates/biliup-cli/src/**`、`app/**`、`tauri-app/**`、根 `Cargo.toml` 改动 |
| 冻结验收 | 原样执行，最终退出码 **0** |

未自判 PASS，PASS/FAIL 由编排者裁定。

### 2. 改动文件清单与 diff --stat

```
git diff --stat 271851c4cc81fd7ae85c3b9136a0bb3c21281417..HEAD
 Cargo.lock                                         |   16 +
 crates/biliup-cli/tests/relay_foundation.rs        |   11 +-
 crates/biliup-relay/Cargo.toml                     |   23 +-
 crates/biliup-relay/src/app_state.rs               |  240 +++
 crates/biliup-relay/src/compat/bilibili.rs         |    8 +
 crates/biliup-relay/src/compat/cluster.rs          |   37 +
 crates/biliup-relay/src/compat/mod.rs              |   14 +
 crates/biliup-relay/src/compat/priority.rs        |    4 +
 crates/biliup-relay/src/compat/webui.rs            |   52 +
 crates/biliup-relay/src/compat/youtube_cookies.rs  |  104 ++
 crates/biliup-relay/src/config.rs                  | 1957 ++++++++++++++++++++
 crates/biliup-relay/src/credential_bridge.rs       |  348 ++++
 crates/biliup-relay/src/events/event.rs            |  426 +++++
 crates/biliup-relay/src/events/mod.rs              |  209 +++
 crates/biliup-relay/src/events/tests.rs            |  157 ++
 crates/biliup-relay/src/lib.rs                     |   83 +-
 crates/biliup-relay/src/logging.rs                 |  911 +++++++++
 crates/biliup-relay/src/logging/test_capture.rs    |   68 +
 crates/biliup-relay/src/plugins/banned_keywords.rs |  224 +++
 crates/biliup-relay/src/plugins/channel_id.rs      |    9 +
 crates/biliup-relay/src/plugins/http.rs            |  105 ++
 crates/biliup-relay/src/plugins/mask_pairing.rs     |  288 +++
 crates/biliup-relay/src/plugins/mod.rs             |   28 +
 crates/biliup-relay/src/plugins/source_status.rs   |   36 +
 crates/biliup-relay/src/plugins/stream_item.rs     |   47 +
 crates/biliup-relay/src/plugins/subprocess.rs      |  230 +++
 .../biliup-relay/src/plugins/violation_notice.rs   |  253 +++
 crates/biliup-relay/src/plugins/warning_exempt.rs  |  708 +++++++
 crates/biliup-relay/src/plugins/wbi.rs             |  227 +++
 crates/biliup-relay/src/storage/crypto.rs          |  100 +
 crates/biliup-relay/src/storage/documents.rs       |  111 ++
 crates/biliup-relay/src/storage/mod.rs             |  708 +++++++
 crates/biliup-relay/src/storage/paths.rs           |  145 ++
 crates/biliup-relay/src/storage/tests.rs           |  563 ++++++
 crates/biliup-relay/src/test_support.rs            |  133 ++
 35 files changed, 8543 insertions(+), 40 deletions(-)
```

### 3. 改了什么（对应任务书 6 条）

1. **依赖对齐**：`crates/biliup-relay/Cargo.toml` 只加实际编译所需 crate，全部复用 `Cargo.lock` 既有版本（`ring 0.17.14`、`sha2 0.10.9`、`md-5 0.10.6`、`base64 0.23.1`、`zeroize 1.9.0`、`getrandom 0.3.4`、`lazy_static 1.5.0`、`percent-encoding 2.3.2`、`unicode-width 0.2.2`、`chrono`、`regex`、`libc`、工作区 `serde/serde_json/tokio/tracing/tracing-subscriber/reqwest/thiserror`）。未引入 `native-tls`、`openssl-sys`、第二个 `libsqlite3-sys`，也未引入 `zip/open/textwrap/ksni/trayicon/winapi`。`Cargo.lock` 仅新增 16 行依赖边（无新包、无版本漂移）。
2. **底层基建与路径收口**：迁入 `storage/{crypto,documents,paths,mod,tests}.rs`。主库统一为 `<data_dir>/relay.db`（`storage::DB_FILE`），旧 `bilistream.db` 原地改名导入（含 `-wal/-shm`），加密上下文仍为 `bilistream/v1/...`、备份 envelope `BSTRSEC1/BSTRBAK1` 原样保留 → 旧库与旧备份格式 100% 兼容。彻底移除 `current_exe()`/`executable_dir()`/`global_paths()`：新增 `storage::init(data_dir, key_file)`，`RelayInitConfig.key_file=None` 时按 `XDG/LOCALAPPDATA + sha256(data_dir)` 派生默认密钥，双处硬校验"key 不得在 data_dir 内"（`init` 与 `Store::open`）。`revision`/`updated_at` 改为显式 `u64::try_from` / `i64::try_from`（负数/超范围报 `InvalidData`）。`wbi.rs` 缓存收口到 `<data_dir>/.wbi_cache`。未迁入 `deps.rs`。
3. **A 组插件**：9 个文件全部迁入，44 个原生测试保留；`canonical_channel_id` 提炼为 `plugins/channel_id.rs` 纯函数，`warning_exempt` 改为 `super::channel_id::...`，行为字节级一致（TW 小写 + trim）。
4. **薄适配边界**：新增 `src/compat/`（`webui`、`cluster`、`youtube_cookies`、`priority`、`bilibili`），每文件顶部中文注明替换时机（P1-02/P1-03/Phase 2）。`parse_bind` 与 Netscape Cookie 校验是**真实实现**（非空过）；`bilibili::renew` 不做网络调用，返回明确错误。
5. **B 站账号桥接**：`credential_bridge.rs` 定义可序列化 `RelayBiliAccountSource{StandaloneEncrypted, BiliupCookieFile{path}}`、`RelayBiliCredentials`（含 `access_token/refresh_token/mid/buvid3`）、`into_config_credentials()`，9 个单测（正常解析、缺字段点名、空值、坏 JSON、无 token 块、两条来源结果一致、未配置、文件不可读、Debug 脱敏、枚举 JSON round-trip）。错误消息只点名字段名，`Debug` 全 `[redacted]`。全部使用合成占位 JSON。
6. **RelayService::start / 探活**：`start` 改为真正 `storage::init`（失败返回 `RelayError::Storage`），成功后 `state="ready"`、`storage_ready=true`；`shutdown()` 幂等。`relay_foundation.rs` 断言改为 `data/relay/relay.db` 且新增"密钥不得在 `data/relay/` 内"。

### 4. 三处需要编排者裁决/知悉的实现取舍（未擅自扩范围）

- **`serde_json` 需 `float_roundtrip`**：`storage::learned_hour_weights…` 测试首轮失败（1 ULP 偏差），根因是工作区 `serde_json` 未开该 feature（原仓库显式开启）。已在 `crates/biliup-relay/Cargo.toml` 以 `features = ["float_roundtrip"]` 开启（仅影响解析精度，不新增 crate）。
- **两个原 `#[ignore]` 测试改为真跑**（任务书要求 0 ignored）：`events::saturated_emit_latency`（10 万次 emit 延迟断言）与 `plugins::subprocess::process_tests::subprocess_fixture`（子进程夹具，同步去掉 `--ignored` 参数），实测均通过。
- **`plugins/http.rs` 测试服务端由 axum 改为裸 tokio TCP chunked 响应**：为达成"禁止引入非必需依赖"，保持同一断言（`content_length()==None` → `InvalidData`），不引入 `axum`/`futures-util`。
- 另：`lib.rs` 顶部加 `#![allow(dead_code)]`——Phase 1 只落底座，消费者（监控/WebUI/集群）尚未接入，否则 84 条 dead_code 告警淹没验收输出；Phase 2 接入后可删除该行。

### 5. 验收命令与完整未删节原始输出

命令（原样，外层仅用 `timeout 2400` 包裹整个脚本以满足超时约束；`git status --porcelain` 为空、已提交）：

```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```

退出码：**`ACCEPT_EXIT=0`**

判定要点：`biliup-relay` **119 passed / 0 failed / 0 ignored**（≥110）；`relay_foundation` 1 passed（health `ready`、`--auth` 401、`data/relay/relay.db` 落盘、无 `.key`）；`serve_on_listener` 1 passed；`permissions` 12 passed；`cargo check --workspace --all-targets` 通过；`libsqlite3-sys` = 1、`native-tls|openssl-sys` = 0。

```text
    Finished `test` profile [unoptimized + debuginfo] target(s) in 0.10s
     Running unittests src/lib.rs (target/debug/build/biliup-relay/47ad9d66ed1f5241/out/biliup_relay-47ad9d66ed1f5241)

running 119 tests
test app_state::tests::distinct_app_states_do_not_share_event_bus ... ok
test config::tests::blank_node_id_never_runs_anywhere ... ok
test app_state::tests::distinct_app_states_do_not_share_cluster_maps ... ok
test config::tests::channel_deserializes_niconico_platform_and_restream_name ... ok
test config::tests::api_keys_split_on_lines_and_commas_without_duplicates ... ok
test config::tests::credentials_debug_never_contains_cookie_values ... ok
test config::tests::danmaku_advert_budget_counts_the_prefix ... ok
test config::tests::danmaku_advert_needs_a_url_that_fits ... ok
test config::tests::config_snapshot_debug_never_contains_the_saved_json ... ok
test config::tests::missing_priority_channel_clears_previous_ids ... ok
test config::tests::public_status_defaults_to_disabled_on_loopback ... ok
test config::tests::cluster_config_without_public_status_still_loads ... ok
test config::tests::public_status_runs_only_on_the_chosen_node ... ok
test app_state::tests::distinct_app_states_do_not_share_status_or_logs ... ok
test config::tests::cookie_debug_shows_the_name_but_never_the_value ... ok
test config::tests::validate_accepts_an_explicit_public_bind ... ok
test config::tests::atomic_write_replaces_target_without_leftover_tmp ... ok
test config::tests::config_debug_never_contains_a_stream_key_api_key_or_session ... ok
test config::tests::mask_proxy_hides_only_the_userinfo ... ok
test config::tests::the_danmaku_budget_counts_wide_characters_as_two_columns ... ok
test config::tests::merge_rejects_conflicting_deletion_and_preserves_other_keys ... ok
test config::tests::validate_rejects_unusable_settings ... ok
test credential_bridge::tests::a_missing_cookie_is_named_without_its_value ... ok
test credential_bridge::tests::a_relay_document_without_a_token_block_still_reads_cookies ... ok
test credential_bridge::tests::credentials_convert_to_the_config_shape_and_never_debug_their_values ... ok
test credential_bridge::tests::the_source_enum_round_trips_through_json ... ok
test events::tests::preseal_full_closed_and_independent_consumers_are_counted ... ok
test plugins::banned_keywords::tests::empty_keyword_list_never_matches ... ok
test plugins::banned_keywords::tests::hit_matches_keyword_in_topic ... ok
test plugins::banned_keywords::tests::hits_are_empty_when_nothing_matches ... ok
test logging::tests::exit_status_reports_numeric_code_or_signal ... ok
test plugins::banned_keywords::tests::keyword_list_reads_string_entries_only ... ok
test plugins::banned_keywords::tests::missing_key_is_distinct_from_an_empty_list ... ok
test logging::tests::failure_reports_bound_repetition_without_losing_counts_or_real_recovery ... ok
test plugins::banned_keywords::tests::clean_stream_has_no_hit ... ok
test plugins::banned_keywords::tests::hit_matches_keyword_in_title ... ok
test events::tests::startup_fact_precedes_the_consumer_ready_barrier ... ok
test events::tests::one_event_is_shared_and_registration_cannot_replace_a_sealed_receiver ... ok
test credential_bridge::tests::an_unreadable_file_reports_a_redacted_error ... ok
test credential_bridge::tests::empty_values_and_broken_json_are_refused_without_echoing_content ... ok
test plugins::banned_keywords::tests::hit_returns_the_first_matching_keyword ... ok
test credential_bridge::tests::reads_cookies_and_token_info_from_a_biliup_file ... ok
test plugins::banned_keywords::tests::hits_collect_every_match_in_list_order ... ok
test plugins::banned_keywords::tests::streaming_hit_matches_keyword_in_title_or_joined_topic ... ok
test credential_bridge::tests::a_store_without_cookies_reports_not_configured ... ok
test config::tests::public_status_node_id_ignores_surrounding_space ... ok
test config::tests::settings_are_readable_without_credentials ... ok
test plugins::subprocess::process_tests::subprocess_fixture ... ok
test plugins::mask_pairing::tests::a_stale_dialog_does_not_capture_a_later_mask ... ok
test plugins::mask_pairing::tests::a_dialog_after_the_overlay_window_acts_alone ... ok
test plugins::mask_pairing::tests::a_dialog_before_the_mask_acts_and_the_mask_only_follows_its_classes ... ok
test plugins::mask_pairing::tests::a_dialog_after_the_mask_wakes_the_leader_and_stays_a_follower ... ok
test logging::tests::no_console_print_formats_a_secret_value ... ok
test plugins::mask_pairing::tests::a_dialog_inside_the_overlay_window_only_refines_the_hold ... ok
test logging::tests::signed_human_duration_has_consistent_unit_boundaries ... ok
test plugins::violation_notice::tests::high_risk_and_mixed_specific_classes_take_the_generic_row ... ok
test plugins::warning_exempt::tests::every_matched_class_is_returned_not_just_the_highest ... ok
test plugins::warning_exempt::tests::exempt_entries_store_canonical_identity_and_match_the_hold ... ok
test plugins::warning_exempt::tests::ids_round_trip_and_unknown_ids_are_rejected ... ok
test plugins::warning_exempt::tests::game_mode_off_is_medium ... ok
test plugins::warning_exempt::tests::pushed_reasons_keep_known_ids_once_and_report_unknown_ones ... ok
test plugins::warning_exempt::tests::the_decision_needs_a_known_ticked_reason_an_exempt_channel_and_cooldown_room ... ok
test plugins::warning_exempt::tests::the_cooldown_allows_one_restart_per_channel_episode_within_thirty_minutes ... ok
test plugins::wbi::tests::mixin_key_accepts_full_wbi_key ... ok
test plugins::warning_exempt::tests::the_high_risk_classes_are_distinct_and_matched_by_fragment ... ok
test plugins::wbi::tests::wbi_cache_dir_lives_below_the_data_directory ... ok
test plugins::warning_exempt::tests::the_three_idle_variants_are_low_risk ... ok
test plugins::wbi::tests::mixin_key_rejects_short_wbi_key ... ok
test plugins::wbi::tests::wbi_key_from_url_extracts_file_stem ... ok
test plugins::warning_exempt::tests::unknown_empty_and_stock_text_match_nothing ... ok
test plugins::mask_pairing::tests::no_dialog_leaves_the_mask_a_leader_and_the_window_expires ... ok
test config::tests::yesterday_config_can_enable_new_fields_without_false_conflict ... ok
test storage::tests::authenticated_envelopes_reject_tamper_and_record_swap ... ok
test plugins::wbi::md5_hex_tests::matches_known_digests ... ok
test plugins::wbi::tests::w_rid_hashes_sorted_encoded_params ... ok
test storage::tests::a_28a20792_config_with_a_niconico_cookie_file_key_still_loads ... ok
test plugins::warning_exempt::tests::a_pushed_roster_drops_identities_it_no_longer_has ... ok
test storage::tests::old_format_channel_keys_are_refused_by_name_without_their_content ... ok
test config::tests::managed_replacement_initializes_and_supports_edits ... ok
test plugins::violation_notice::tests::an_unknown_channel_falls_back_to_todays_generic_text ... ok
test logging::tests::components_are_short_stable_and_do_not_require_runtime_state ... ok
test plugins::violation_notice::tests::the_owner_lines_are_used_verbatim ... ok
test storage::tests::warning_exempt_cooldown_document_validates_its_shape ... ok
test events::tests::synchronous_and_foreign_runtime_producers_do_not_wait_for_consumers ... ok
test plugins::violation_notice::tests::a_long_channel_name_is_shortened_so_the_copy_fits ... ok
test tests::a_fresh_service_reports_disabled_without_touching_disk ... ok
test test_support::tests::config_fixture_is_a_valid_config ... ok
test tests::default_data_dir_is_the_relative_relay_directory ... ok
test plugins::violation_notice::tests::every_line_fits_the_cap ... ok
test plugins::violation_notice::tests::the_copy_never_quotes_the_reason_or_the_filter_words ... ok
test logging::tests::preserves_only_credential_free_loopback_root_access_links ... ok
test logging::tests::fail_closed_diagnostics_retain_http_and_error_classes ... ok
test logging::tests::preserves_allowlisted_public_identity_without_extra_query_credentials ... ok
test events::tests::saturated_emit_latency ... ok
test config::tests::concurrent_config_edits_preserve_unrelated_fields ... ok
test plugins::subprocess::process_tests::rejects_excessive_output ... ok
test config::tests::cancelled_caller_does_not_abandon_a_managed_transaction ... ok
test credential_bridge::tests::standalone_and_file_sources_yield_the_same_credentials ... ok
test storage::tests::a_fresh_store_seeds_an_empty_player_filter_document ... ok
test logging::tests::one_line_text_keeps_unicode_and_makes_control_input_inert ... ok
test plugins::http::tests::caps_chunked_response_without_content_length ... ok
test storage::tests::newer_schema_is_rejected_without_lowering_it ... ok
test storage::tests::transaction_rollback_and_cas_keep_published_values_current ... ok
test storage::tests::missing_or_wrong_key_never_reinitializes_existing_database ... ok
test logging::tests::redacts_urls_headers_tokens_and_malformed_continuations_before_shortening ... ok
test storage::tests::concurrent_updates_are_serialized_and_instance_is_exclusive ... ok
test storage::tests::fencing_schema_is_atomic_and_cannot_be_lowered_by_later_membership_writes ... ok
test storage::tests::first_protected_write_upgrades_atomically_and_reopen_never_downgrades ... ok
test plugins::subprocess::process_tests::drains_both_pipes_larger_than_os_buffers ... ok
test tests::start_opens_the_encrypted_store_and_shutdown_is_idempotent ... ok
test tests::crypto_provider_can_be_installed_repeatedly ... ok
test plugins::subprocess::process_tests::enforces_deadline_without_blocking_runtime ... ok
test storage::tests::a_28a20792_backup_with_a_niconico_cookie_document_restores_without_it ... ok
test storage::tests::learned_hour_weights_keep_f64_precision_through_backup_and_reopen ... ok
test storage::tests::a_leftover_niconico_cookie_document_is_never_exported ... ok
test storage::tests::restore_old_cluster_backup_into_running_empty_store_is_immediately_safe ... ok
test storage::tests::portable_backup_restores_using_different_machine_key ... ok
test storage::tests::restore_refuses_pending_state_and_preserves_allowed_destination_identity_and_hold ... ok
test storage::tests::protected_and_legacy_clusters_export_unjoined_and_off_without_changing_source ... ok

test result: ok. 119 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 10.31s

   Doc-tests biliup_relay

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

warning: unreachable call
   --> crates/biliup-cli/src/server/api/clips.rs:677:26
    |
677 |         Err(e) => return internal(e),
    |                          ^^^^^^^^ - any code following this expression is unreachable
    |                          |
    |                          unreachable call
    |
    = note: `#[warn(unreachable_code)]` (part of `#[warn(unused)]`) on by default

warning: unreachable call
   --> crates/biliup-cli/src/server/api/editor.rs:369:65
    |
369 |         Err(error) => (StatusCode::INTERNAL_SERVER_ERROR, error.to_string()).into_response(),
    |                                                           ----- ^^^^^^^^^ unreachable call
    |                                |
    |                                                           any code following this expression is unreachable

warning: unreachable call
   --> crates/biliup-cli/src/server/api/editor.rs:504:65
    |
504 |         Err(error) => (StatusCode::INTERNAL_SERVER_ERROR, error.to_string()).into_response(),
    |                                                           ----- ^^^^^^^^^ unreachable call
    |                                                           |
    |                                                           any code following this expression is unreachable

warning: unreachable call
   --> crates/biliup-cli/src/server/api/editor.rs:662:65
    |
662 |         Err(error) => (StatusCode::INTERNAL_SERVER_ERROR, error.to_string()).into_response(),
    |                                ----- ^^^^^^^^^ unreachable call
    |                                                           |
    |                                                           any code following this expression is unreachable

warning: unreachable call
   --> crates/biliup-cli/src/server/api/renders.rs:189:30
    |
189 |         Err(error) => return internal(error),
    |                              ^^^^^^^^ ----- any code following this expression is unreachable
    |                              |
    |                              unreachable call

warning: unreachable call
   --> crates/biliup-cli/src/server/api/renders.rs:430:30
    |
430 |         Err(error) => return internal(error),
    |                              ^^^^^^^^ ----- any code following this expression is unreachable
    |                              |
    |                              unreachable call

warning: unreachable call
   --> crates/biliup-cli/src/server/api/renders.rs:574:30
    |
574 |         Err(error) => return internal(error),
    |                              ^^^^^^^^ ----- any code following this expression is unreachable
    |                              |
    |                              unreachable call

warning: `biliup-cli` (lib) generated 7 warnings
    Finished `test` profile [unoptimized + debuginfo] target(s) in 0.22s
     Running tests/relay_foundation.rs (target/debug/build/biliup-cli/96ec967b2fac1358/out/relay_foundation-96ec967b2fac1358)

running 1 test
2026-11-24 00:05:04  INFO biliup_cli: environment loaded and configuration parsed, initializing Postgres connection and running migrations...
2026-11-24 00:05:04  INFO biliup_cli::server::infrastructure::connection_pool: migrations enabled, running...
2026-11-24 00:05:04  INFO biliup_cli::server::infrastructure::service_register: initializing utility services...
2026-11-24 00:05:04  INFO biliup_cli::server::infrastructure::service_register: utility services initialized, building feature services...
2026-11-24 00:05:04  INFO biliup_cli::server::core::download_manager: Added plugin[Acfun]
2026-11-24 00:05:04  INFO biliup_cli::server::core::download_manager: Added plugin[AfreecaTV]
2026-11-24 00:05:04  INFO biliup_cli::server::core::download_manager: Added plugin[Bigo]
2026-11-24 00:05:04  INFO biliup_cli::server::core::download_manager: Added plugin[Bilibili]
2026-11-24 00:05:04  INFO biliup_cli::server::core::download_manager: Added plugin[CC]
2026-11-24 00:05:04  INFO biliup_cli::server::core::download_manager: Added plugin[Douyin]
2026-11-24 00:05:04  INFO biliup_cli::server::core::download_manager: Added plugin[Douyu]
2026-11-24 00:05:04  INFO biliup_cli::server::core::download_manager: Added plugin[Huya]
2026-11-24 00:05:04  INFO biliup_cli::server::core::download_manager: Added plugin[Inke]
2026-11-24 00:05:04  INFO biliup_cli::server::core::download_manager: Added plugin[Kilakila]
2026-11-24 00:05:04  INFO biliup_cli::server::core::download_manager: Added plugin[Kuaishou]
2026-11-24 00:05:04  INFO biliup_cli::server::core::download_manager: Added plugin[Missevan]
2026-11-24 00:05:04  INFO biliup_cli::server::core::download_manager: Added plugin[Niconico]
2026-11-24 00:05:04  INFO biliup_cli::server::core::download_manager: Added plugin[Picarto]
2026-11-24 00:05:04  INFO biliup_cli::server::core::download_manager: Added plugin[TTingLive]
2026-11-24 00:05:04  INFO biliup_cli::server::core::download_manager: Added plugin[TwitCasting]
2026-11-24 00:05:04  INFO biliup_cli::server::core::download_manager: Added plugin[TwitchVideos]
2026-11-24 00:05:04  INFO biliup_cli::server::core::download_manager: Added plugin[Twitch]
2026-11-24 00:05:04  INFO biliup_cli::server::core::download_manager: Added plugin[Youtube]
2026-11-24 00:05:04  INFO biliup_cli::server::core::download_manager: Added plugin[YY]
2026-11-24 00:05:04  INFO biliup_cli::server::core::download_manager: Added plugin[General]
2026-11-24 00:05:04  INFO biliup_cli::server::infrastructure::service_register: feature services successfully initialized!
2026-11-24 00:05:04  INFO biliup_cli: imported database streamers imported=0
2026-11-24 00:05:04  INFO iroh_relay::server::http_server: [HTTP/WS] relay: serving on 0.0.0.0:19160
2026-11-24 00:05:04  INFO biliup_cli::server::fleet::relay: fleet relay listening (plain HTTP) addr=0m0.0.0.0:19160
2026-11-24 00:05:05  INFO biliup_cli::server::fleet::controller: fleet controller endpoint ready endpoint_id=b4b9b0a5f6d81eddc19fc21d9a73b1c1db11e7a8b412b7dcf41ea566bb8ad83e relays=["http://127.0.0.1:19160/"]
2026-11-24 00:05:05  INFO biliup_cli: migrations successfully ran, initializing axum server...
2026-11-24 00:05:05  INFO biliup_cli::server::app: routes initialized, listening on 127.0.0.1:37543
2026-11-24 00:05:05 ERROR endpoint{id=b4b9b0a5f6}: iroh::socket::transports::relay: relay_recv_channel closed
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Cleanup complete
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: exit download manager
2026-11-24 00:05:05  INFO biliup_cli::server::core::monitor: RoomsHandle killed
2026-11-24 00:05:05  INFO biliup_cli::server::app: Deletion task cancelled on shutdown
2026-11-24 00:05:05  INFO biliup_cli: environment loaded and configuration parsed, initializing Postgres connection and running migrations...
2026-11-24 00:05:05  INFO biliup_cli::server::infrastructure::connection_pool: migrations enabled, running...
2026-11-24 00:05:05  INFO biliup_cli::server::infrastructure::service_register: initializing utility services...
2026-11-24 00:05:05  INFO biliup_cli::server::infrastructure::service_register: utility services initialized, building feature services...
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Acfun]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[AfreecaTV]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Bigo]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Bilibili]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[CC]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Douyin]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Douyu]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Huya]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Inke]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Kilakila]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Kuaishou]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Missevan]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Niconico]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Picarto]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[TTingLive]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[TwitCasting]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[TwitchVideos]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Twitch]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Youtube]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[YY]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[General]
2026-11-24 00:05:05  INFO biliup_cli::server::infrastructure::service_register: feature services successfully initialized!
2026-11-24 00:05:05  WARN biliup_cli: 转播底座启动失败，健康快照会停在 disabled error=转播存储初始化失败: 转播存储路径已初始化
2026-11-24 00:05:05  INFO biliup_cli: imported database streamers imported=0
2026-11-24 00:05:05  INFO iroh_relay::server::http_server: [HTTP/WS] relay: serving on 0.0.0.0:19160
2026-11-24 00:05:05  INFO biliup_cli::server::fleet::relay: fleet relay listening (plain HTTP) addr=0m0.0.0.0:19160
2026-11-24 00:05:05  INFO biliup_cli::server::fleet::controller: fleet controller endpoint ready endpoint_id=d38eabe7908c0f86c9e13110f6d955ebb64b3dfe16f0b3aedb46f008eec705c2 relays=["http://127.0.0.1:19160/"]
2026-11-24 00:05:05  INFO biliup_cli: migrations successfully ran, initializing axum server...
2026-11-24 00:05:05  INFO biliup_cli::server::app: routes initialized, listening on 127.0.0.1:37381
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Cleanup complete
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: exit download manager
2026-11-24 00:05:05  INFO biliup_cli::server::app: Deletion task cancelled on shutdown
2026-11-24 00:05:05  INFO biliup_cli::server::core::monitor: RoomsHandle killed
2026-11-24 00:05:05  WARN netwatch::netmon::linux: netlink connection lost, reconnecting
test relay_health_is_ready_behind_optional_auth ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.40s

warning: unreachable call
   --> crates/biliup-cli/src/server/api/clips.rs:677:26
    |
677 |         Err(e) => return internal(e),
    |                          ^^^^^^^^ - any code following this expression is unreachable
    |                          |
    |                          unreachable call
    |
    = note: `#[warn(unreachable_code)]` (part of `#[warn(unused)]`) on by default

warning: unreachable call
   --> crates/biliup-cli/src/server/api/editor.rs:369:65
    |
369 |         Err(error) => (StatusCode::INTERNAL_SERVER_ERROR, error.to_string()).into_response(),
    |                                                           ----- ^^^^^^^^^ unreachable call
    |                                                           |
    |                                                           any code following this expression is unreachable

warning: unreachable call
   --> crates/biliup-cli/src/server/api/editor.rs:504:65
    |
504 |         Err(error) => (StatusCode::INTERNAL_SERVER_ERROR, error.to_string()).into_response(),
    |                                                           ----- ^^^^^^^^^ unreachable call
    |                                                           |
    |                                                           any code following this expression is unreachable

warning: unreachable call
   --> crates/biliup-cli/src/server/api/editor.rs:662:65
    |
662 |         Err(error) => (StatusCode::INTERNAL_SERVER_ERROR, error.to_string()).into_response(),
    |                                                           ----- ^^^^^^^^^ unreachable call
    |                                |
    |                                                           any code following this expression is unreachable

warning: unreachable call
   --> crates/biliup-cli/src/server/api/renders.rs:189:30
    |
189 |         Err(error) => return internal(error),
    |                              ^^^^^^^^ ----- any code following this expression is unreachable
    |                              |
    |                              unreachable call

warning: unreachable call
   --> crates/biliup-cli/src/server/api/renders.rs:430:30
    |
430 |         Err(error) => return internal(error),
    |                              ^^^^^^^^ ----- any code following this expression is unreachable
    |                              |
    |                              unreachable call

warning: unreachable call
   --> crates/biliup-cli/src/server/api/renders.rs:574:30
    |
574 |         Err(error) => return internal(error),
    |                              ^^^^^^^^ ----- any code following this expression is unreachable
    |                              |
    |                              unreachable call

warning: `biliup-cli` (lib) generated 7 warnings
    Finished `test` profile [unoptimized + debuginfo] target(s) in 0.19s
     Running tests/serve_on_listener.rs (target/debug/build/biliup-cli/a86c8e04fb119624/out/serve_on_listener-a86c8e04fb119624)

running 1 test
2026-11-24 00:05:05  INFO biliup_cli: environment loaded and configuration parsed, initializing Postgres connection and running migrations...
2026-11-24 00:05:05  INFO biliup_cli::server::infrastructure::connection_pool: migrations enabled, running...
2026-11-24 00:05:05  INFO biliup_cli::server::infrastructure::service_register: initializing utility services...
2026-11-24 00:05:05  INFO biliup_cli::server::infrastructure::service_register: utility services initialized, building feature services...
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Acfun]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[AfreecaTV]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Bigo]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Bilibili]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[CC]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Douyin]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Douyu]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Huya]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Inke]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Kilakila]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Kuaishou]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Missevan]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Niconico]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Picarto]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[TTingLive]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[TwitCasting]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[TwitchVideos]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Twitch]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[Youtube]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[YY]
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Added plugin[General]
2026-11-24 00:05:05  INFO biliup_cli::server::infrastructure::service_register: feature services successfully initialized!
2026-11-24 00:05:05  INFO biliup_cli: imported database streamers imported=0
2026-11-24 00:05:05  INFO iroh_relay::server::http_server: [HTTP/WS] relay: serving on 0.0.0.0:19160
2026-11-24 00:05:05  INFO biliup_cli::server::fleet::relay: fleet relay listening (plain HTTP) addr=0m0.0.0.0:19160
2026-11-24 00:05:05  INFO biliup_cli::server::fleet::controller: fleet controller endpoint ready endpoint_id=8e056240d00644d76c992fcdebdd01697ad8e7d54c93d7b0ad78d7c47d18e253 relays=["http://127.0.0.1:19160/"]
2026-11-24 00:05:05  INFO biliup_cli: migrations successfully ran, initializing axum server...
2026-11-24 00:05:05  INFO biliup_cli::server::app: routes initialized, listening on 127.0.0.1:36781
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: Cleanup complete
2026-11-24 00:05:05  INFO biliup_cli::server::core::download_manager: exit download manager
2026-11-24 00:05:05  INFO biliup_cli::server::core::monitor: RoomsHandle killed
2026-11-24 00:05:05  INFO biliup_cli::server::app: Deletion task cancelled on shutdown
test serves_on_prebound_listener_until_host_shutdown ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.17s

warning: unreachable call
   --> crates/biliup-cli/src/server/api/clips.rs:677:26
    |
677 |         Err(e) => return internal(e),
    |                          ^^^^^^^^ - any code following this expression is unreachable
    |                          |
    |                          unreachable call
    |
    = note: `#[warn(unreachable_code)]` (part of `#[warn(unused)]`) on by default

warning: unreachable call
   --> crates/biliup-cli/src/server/api/editor.rs:369:65
    |
369 |         Err(error) => (StatusCode::INTERNAL_SERVER_ERROR, error.to_string()).into_response(),
    |                                                           ----- ^^^^^^^^^ unreachable call
    |                                                           |
    |                                any code following this expression is unreachable

warning: unreachable call
   --> crates/biliup-cli/src/server/api/editor.rs:504:65
    |
504 |         Err(error) => (StatusCode::INTERNAL_SERVER_ERROR, error.to_string()).into_response(),
    |                                                           ----- ^^^^^^^^^ unreachable call
    |                                                           |
    |                                                           any code following this expression is unreachable

warning: unreachable call
   --> crates/biliup-cli/src/server/api/editor.rs:662:65
    |
662 |         Err(error) => (StatusCode::INTERNAL_SERVER_ERROR, error.to_string()).into_response(),
    |                                                           ----- ^^^^^^^^^ unreachable call
    |                                |
    |                                                           any code following this expression is unreachable

warning: unreachable call
   --> crates/biliup-cli/src/server/api/renders.rs:189:30
    |
189 |         Err(error) => return internal(error),
    |                              ^^^^^^^^ ----- any code following this expression is unreachable
    |                              |
    |                              unreachable call

warning: unreachable call
   --> crates/biliup-cli/src/server/api/renders.rs:430:30
    |
430 |         Err(error) => return internal(error),
    |                              ^^^^^^^^ ----- any code following this expression is unreachable
    |                              |
    |                              unreachable call

warning: unreachable call
   --> crates/biliup-cli/src/server/api/renders.rs:574:30
    |
574 |         Err(error) => return internal(error),
    |                              ^^^^^^^^ ----- any code following this expression is unreachable
    |                              |
    |                              unreachable call

warning: `biliup-cli` (lib test) generated 7 warnings
    Finished `test` profile [unoptimized + debuginfo] target(s) in 0.19s
     Running unittests src/lib.rs (target/debug/build/biliup-cli/438ddbe010126f3d/out/biliup_cli-438ddbe010126f3d)

running 12 tests
test server::infrastructure::permissions::tests::ha_pairing_is_node_manage_and_manual_handling_is_upload_submit ... ok
test server::infrastructure::permissions::tests::names_match_the_frontend_contract ... ok
test server::infrastructure::permissions::tests::validating_douyu_credentials_requires_configuration_editing ... ok
test server::infrastructure::permissions::tests::static_route_classifies_the_decoded_file_name ... ok
test server::workbench::editor::tests::routes_preserve_workbench_permissions ... ok
test server::fleet::node::tests::node_file_round_trips_with_owner_only_permissions ... ok
test server::infrastructure::permissions::tests::static_route_distinguishes_logs_from_recordings ... ok
test server::api::renders::tests::read_and_edit_routes_have_explicit_permissions ... ok
test server::infrastructure::permissions::tests::every_registered_route_is_classified ... ok
test server::infrastructure::permissions::tests::roles_follow_the_approved_matrix ... ok
test server::infrastructure::policy::tests::permissions_list_matches_can ... ok
test server::api::renders::tests::global_render_list_enforces_permissions_and_validates_pagination ... ok

test result: ok. 12 passed; 0 failed; 0 ignored; 0 measured; 1240 filtered out; finished in 1.31s

warning: unreachable call
   --> crates/biliup-cli/src/server/api/clips.rs:677:26
    |
677 |         Err(e) => return internal(e),
    |                          ^^^^^^^^ - any code following this expression is unreachable
    |                          |
    |                          unreachable call
    |
    = note: `#[warn(unreachable_code)]` (part of `#[warn(unused)]`) on by default

warning: unreachable call
   --> crates/biliup-cli/src/server/api/editor.rs:369:65
    |
369 |         Err(error) => (StatusCode::INTERNAL_SERVER_ERROR, error.to_string()).into_response(),
    |                                                           ----- ^^^^^^^^^ unreachable call
    |                                                           |
    |                                any code following this expression is unreachable

warning: unreachable call
   --> crates/biliup-cli/src/server/api/editor.rs:504:65
    |
504 |         Err(error) => (StatusCode::INTERNAL_SERVER_ERROR, error.to_string()).into_response(),
    |                                                           ----- ^^^^^^^^^ unreachable call
    |                                                           |
    |                                                           any code following this expression is unreachable

warning: unreachable call
   --> crates/biliup-cli/src/server/api/editor.rs:662:65
    |
662 |         Err(error) => (StatusCode::INTERNAL_SERVER_ERROR, error.to_string()).into_response(),
    |                                                           ----- ^^^^^^^^^ unreachable call
    |                                |
    |                                                           any code following this expression is unreachable

warning: unreachable call
   --> crates/biliup-cli/src/server/api/renders.rs:189:30
    |
189 |         Err(error) => return internal(error),
    |                              ^^^^^^^^ ----- any code following this expression is unreachable
    |                              |
    |                              unreachable call

warning: unreachable call
   --> crates/biliup-cli/src/server/api/renders.rs:430:30
    |
430 |         Err(error) => return internal(error),
    |                              ^^^^^^^^ ----- any code following this expression is unreachable
    |                              |
    |                              unreachable call

warning: unreachable call
   --> crates/biliup-cli/src/server/api/renders.rs:574:30
    |
574 |         Err(error) => return internal(error),
    |                              ^^^^^^^^ ----- any code following this expression is unreachable
    |                              |
    |                              unreachable call

warning: `biliup-cli` (lib) generated 7 warnings
warning: `biliup-cli` (lib test) generated 7 warnings (7 duplicates)
warning: unused dependency `nom`
  --> crates/danmaku/Cargo.toml:26:1
   |
26 | nom = "8"
   | ^^^^^^^^^
   |
   = note: `cargo::unused_dependencies` is set to `warn` by default
help: consider removing the dependency on `nom`
warning: `danmaku` (manifest) generated 1 warning
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.23s
```

### 6. 未验证 / 风险 / 待办

- **未在本机验证的**：Windows 目标（`#[cfg(windows)]` 分支未编译验证）。原 DPAPI 密钥保护需 `winapi`（任务书禁止），已改为各平台同一实现（仅靠 600/ACL 权限），已在 `storage/paths.rs` 注明"待 Phase 2 补齐"——这是对 Windows 的安全降级，需编排者裁决是否接受。
- **同进程只能初始化一次转播存储**：`storage::init` 登记进程级路径（OnceLock），`relay_foundation` 第二个 `--auth` 服务实例会出现一条 `WARN …转播存储路径已初始化`（health 停在 disabled），但该用例只断言 401，验收与生产路径（每进程一个 RelayService）不受影响；如需同进程多实例，需在 P1-02 换成实例化存储句柄而非进程级单例。
- `lib.rs` 的 `#![allow(dead_code)]` 会一并屏蔽真实死代码告警，Phase 2 接入消费者后建议删除该行复核。
- `compat/*` 与 `plugins/{priority,bilibili}` 的空实现仅保证编译与契约，真实行为随对应阶段迁入（`bilibili::renew` 现返回错误，不发起网络请求）。
- 未写 `docs/work/P1-01/report.md` 与 `.work/runs/*.json`：本机无法写主项目根（Omarchy 路径），按任务书要求全部内容在本回复内，由编排者归档；worktree 内 `.work/` 已删除，未纳入 git。
- 未 push、未合并、未打 tag；`Cargo.lock` 变更仅新增依赖边（见第 3 节）。

（跳过项：未在 Windows 目标上编译；未做真实 B 站网络调用；未对 119 个测试做变异测试。）