# P2-03 Builder r2 Report (session <SESSION_ID>, op P2-03-builder-r2)

r2 修复已完成并推送，**不自判 PASS**，结论留给放行者。

## 一、提交

| 项 | 值 |
|---|---|
| 分支 | `task/phase2/P2-03` |
| 新 **HEAD** | `2a7acc5885ee08f042df69364d8ac61159f546fd` |
| **HEAD^1** | `353a8872c7bccea494af44948fb3e1f141acced6`（= 被审查提交，未 amend、未 force） |
| 基线→HEAD 全量指纹 | `git diff 275fd8a2a92904be6b44f98d99ce551702c6c0d3..HEAD | sha256sum` = `4b90f6484595733bfafd058a14e35d44af209515e577a3b2eda296545551c0ee` |
| r1→r2 增量指纹（编排者核验） | `git diff 353a8872c7bccea494af44948fb3e1f141acced6..2a7acc5885ee08f042df69364d8ac61159f546fd | sha256sum` = `ed6d0aadde8aa350bd0c64bb26ede87e5eda63b11c57926cc4b6edc7ad73b74c` |
| 基线→HEAD 统计 | **25 文件，+6266 / −663** |
| 署名 | `YAYOIの夢 <111715843+yayoinoyume@users.noreply.github.com>`（author 与 committer，提交时用显式环境变量） |
| `Cargo.lock` / 根 `Cargo.toml` / relay `Cargo.toml` | 相对基线 **零改动** |
| `git status --porcelain` | 空；`git diff --check 275fd8a..HEAD` exit=0 |

本轮只改 4 个文件（全部在 `crates/biliup-relay/src/**`）：
`history/mod.rs`(1/1)、`history/relay_tests.rs`(+41)、`webui/api/logs.rs`(+77/−7)、`webui/events.rs`(+43/−1)。

## 二、三条修复与新增测试（均先 RED 后 GREEN）

**P1-1 历史事件断链** — `history/mod.rs:770`
写入线程由 `crate::ui_events::publish(HISTORY)` 改为 `crate::webui::events::publish(crate::webui::events::HISTORY)`：`AppState::publish` 先发 AppState 总线（SSE 订阅者），再转发 `ui_events`（既有订阅者），两条路都在。
新测试 `history::relay_tests::a_committed_batch_reaches_the_sse_stream_as_history`：
- 旧生产者：**FAILED，10.01s**（"SSE 未在期限内收到 history 事件"）
- 修复后：**ok，0.01s**（走真实 `SessionGuard` → 写入线程 → 总线 → SSE body 字节）
原有 `a_committed_batch_publishes_the_history_ui_event` 仍绿（`ui_events` 侧未退化）。

**P1-2 async 内阻塞探测** — `webui/api/logs.rs`
`get_deps_status` → `tokio::task::spawn_blocking(deps_status)`；`probe` 拆成 `probe_with(program, timeout)`，单命令期限 **2s**，`try_wait()` 轮询，超时 `kill()` + `wait()` 回收后返回 `false`（不留僵尸），失败同样回收。
新测试 `webui::api::logs::tests::a_slow_probe_times_out_without_leaving_a_zombie`：慢脚本自写 pid 后 `sleep 30`，断言 `false`、`elapsed < 2s`、`/proc/<pid>/stat` 非 `Z` 态、进程已退出。

**P2-4 watch 关闭忙循环** — `webui/events.rs`
`changed.changed()` 返回 `Err` 时立即 `return None` 断流（原 `continue` 会空转）；为可测性拆出 `sse_stream_with(...)`，`sse_stream` 保持原签名。
新测试 `webui::events::tests::a_dropped_watch_sender_ends_the_stream`：
- 旧 `continue` 分支：**FAILED，1.00s**
- 修复后：**ok，0.00s**

## 三、修正后的测试对照表（分母已改正）

| 目标文件 | 迁入/新增 | 说明 |
|---|---|---|
| `webui/state.rs` | 5 | 4 个从 compat 原样保留 + 1 个上游封禁时钟 |
| `webui/events.rs` | **5** | 4 条 SSE 契约 + r2 新增 `a_dropped_watch_sender_ends_the_stream` |
| `webui/stream_list/*` | **21 / 21** | mod 6 + facts 2 + filters 13，0 ignored |
| `webui/api/mod.rs` | **5 / 22** | 见下方 17 条清单 |
| `webui/api/status.rs` | — | 上游该文件无原生测试 |
| `webui/api/stream_control.rs` | 7 / 11 | 5 条优先级临时跳过 + 2 条封面 |
| `webui/api/stream_switch.rs` | 2 / 2 | |
| `webui/api/admin_stream_list.rs` | 1 / 1 | 17 字段顺序断言 |
| `webui/api/history.rs` | 7 / 9 | 3 conditional + 4 并发/准入/报告 |
| `webui/api/logs.rs` | **4** | 日志、版本无自更新、依赖只读、r2 新增超时回收 |
| `history/relay_tests.rs` | **+1** | r2 新增真实链路 SSE 回归 |

合计 `biliup-relay`：**651 → 706**（+55），0 failed / 0 ignored。

**`api/mod.rs` 缺失 17 条逐条去向**（上游 22 条 / 迁入 5 条：`browser_edits_merge_unrelated_changes_but_reject_stale_fields`、`keyword_preconditions_compare_array_contents`、`active_owner_status_preserves_configured_monitor_toggles`、`standby_status_hides_every_runtime_monitor_toggle`、`monitor_toggle_match_requires_top_level_and_platform_flags`）：

| # | 缺失测试 | 去向 |
|---|---|---|
| 6 | `websub_settings_accept_only_http_urls_and_real_ports` | P2-04（`validate_websub` in `api/config.rs`） |
| 7 | `qr_images_are_local_svg_and_oversized_payloads_fail` | P2-04（`qr_code_data_url` in `api/setup.rs`） |
| 8 | `monitor_target_reload_needed_only_for_enable_or_enabled_channel_change` | P2-04（函数本卡暂放 `stream_control.rs`） |
| 9 | `crop_update_validation_rejects_incomplete_or_zero_size` | P2-04（`api/crop.rs`） |
| 10 | `node_switch_toggle_resolution_prefers_authoritative_export_over_stale_snapshot` | Phase 3 |
| 11 | `node_switch_toggle_resolution_applies_freshly_enabled_export` | Phase 3 |
| 12 | `node_switch_preserves_known_all_off_cache` | Phase 3 |
| 13 | `node_switch_toggle_resolution_uses_current_local_toggles` | Phase 3 |
| 14 | `node_switch_toggle_resolution_falls_back_to_local_desired_state` | Phase 3 |
| 15 | `node_switch_toggle_resolution_accepts_authoritative_exported_all_off` | Phase 3 |
| 16 | `cluster_failover_target_validation_rejects_unknown_nodes` | Phase 3 |
| 17 | `failover_without_an_owner_skips_handoff_and_can_force_recovery` | Phase 3 |
| 18 | `failover_with_an_owner_prepares_normal_handoff` | Phase 3 |
| 19 | `node_switch_channel_resolution_prefers_current_exported_config` | Phase 3 |
| 20 | `monitor_toggle_sync_generation_rejects_stale_work` | Phase 3（`api/cluster.rs`） |
| 21 | `disabled_platform_monitors_keep_configured_channel_status` | P2-05 / 待用户裁决（按指示本轮**未动** `state.rs` 语义） |
| 22 | `screen_session_parser_matches_named_session` | 随 `restart_server_process`/screen 辅助剔除（宿主内嵌不适用） |

## 四、门槛结果（HEAD = 2a7acc5）

```
冻结命令（SHA256 5e10d3ba…，外层 timeout 600）→ exit=0，218s
  biliup-relay    706 passed; 0 failed; 0 ignored
  relay_foundation 1｜serve_on_listener 1｜permissions 12 (1240 filtered)
  cargo check --workspace --all-targets OK；libsqlite3-sys==1；无 native-tls/openssl-sys

零警告 touch lib.rs && cargo check -p biliup-relay --all-targets → exit=0，0 error / 0 warning（7s）

5 次默认并发复测（无 --test-threads）
  run1 30s（含编译）/ run2 13s / run3 12s / run4 13s / run5 13s → 5/5 全绿，每次 706 passed

隔离：keys delta=0，/tmp/bilistream-* delta=0；git status 空；git diff --check exit=0
```

## 五、推送

```
$ timeout 90 git push origin HEAD:refs/heads/task/phase2/P2-03
   353a887..2a7acc5  HEAD -> task/phase2/P2-03        PUSH_EXIT=0   （fast-forward，无 --force）
```

跳过项：`cargo fmt` 仍未跑（toolchain 无 rustfmt）；P2-4 的 RED 验证靠临时还原分支跑单测，未留独立脚本。风险：`get_deps_status` 现在最坏情况下会占一个 blocking 线程约 6s（三个命令各 2s 上限），若有人高频轮询该端点，会消耗 blocking 池；本轮未加缓存或节流。
