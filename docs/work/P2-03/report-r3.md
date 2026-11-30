# P2-03 建造者 r3 极小修复报告（归档自 session <SESSION_ID> / operationId P2-03-builder-r3）

r3 极小修复已完成并推送，**不自判 PASS**。

## 一、提交与指纹

| 项 | 值 |
|---|---|
| 分支 | `task/phase2/P2-03` |
| 新 **HEAD** | `cda17eaf9103a9e4b2d9f87b8c1ff03b93126079` |
| **HEAD^1** | `2a7acc5885ee08f042df69364d8ac61159f546fd` ✅（= r2 提交，未 amend、未 force） |
| 基线→HEAD 全量指纹 | `git diff 275fd8a..HEAD | sha256sum` = `7cf547f1ffb05080294332a41a4b128051b8525d2aa9acad34e47d2e98a54079`（25 文件，+6395/−665） |
| r2→HEAD 增量指纹 | `git diff 2a7acc5..HEAD | sha256sum` = `9159893fcbb67a9f1dde246e98b2afaf90cfc585e4a32f552550779200335666`（4 文件，+160/−33） |
| 本轮文件 | `webui/api/logs.rs`(+109/−26)、`webui/api/stream_control.rs`(+27)、`history/relay_tests.rs`(+22/−5)、`app_state.rs`(+2/−2) |
| 作者/提交者 | `YAYOIの夢 <111715843+yayoinoyume@users.noreply.github.com>`（两者一致，提交时显式设环境变量） |
| 禁动项 | `webui/state.rs` **未触碰**；`Cargo.lock`、根/relay `Cargo.toml`、`crates/biliup-cli/**`、`app/**` 相对基线 **零改动** |
| 卫生 | `git status --porcelain` 空；`git diff --check 275fd8a..HEAD` exit=0 |

## 二、P1-1（ffmpeg 探测参数）— 先 RED 后 GREEN

`crates/biliup-relay/src/webui/api/logs.rs`
- `probe` / `probe_with(program, args: &[&str], timeout)` 现在接受参数切片；
- `FFMPEG_VERSION_ARGS = ["-version"]`，`TOOL_VERSION_ARGS = ["--version"]`（yt-dlp / streamlink）；
- 新增 `deps_status_with(ffmpeg, yt_dlp, streamlink)` 注入接缝，`deps_status()` 只是传入默认命令名的薄包装；
- 顺手 **r2 P2-9**：`try_wait()` 的 `Err(error)` 拆成独立分支，先 `tracing::debug!("依赖探测等待失败：{error}")` 再 kill+wait 返回 false。

测试（确定性、不联网、无 `#[ignore]`）：
- `webui::api::logs::tests::ffmpeg_is_probed_with_its_single_dash_version_flag`
  - 临时脚本模拟 ffmpeg：首参 `-version` 退 0、`--version` 退 **8**；yt-dlp 脚本只认 `--version`
  - 把常量改回 `--version`：**FAILED**（`ffmpeg 必须以 -version 判为可用`）
  - 改回 `-version`：**ok**
- `webui::api::logs::tests::a_real_ffmpeg_on_path_answers_its_single_dash_version_flag`：仅当 PATH 中确有 ffmpeg 才断言 `probe_with("ffmpeg", &["-version"])`；**本机 PATH 无 ffmpeg，实测走跳过分支**（不失败、不 ignore）。

## 三、三条顺手清理 + 一条注释

| 项 | 改动 | 验证 |
|---|---|---|
| r2 P2-2 | `stream_control.rs` 新增 `mod monitor_target_tests`，迁入上游 `monitor_target_reload_needed_only_for_enable_or_enabled_channel_change` 全部 6 组断言 | 该测试 ok（`api/mod.rs` 分母改为 **6/22**） |
| r2 P2-5 | 慢命令脚本 `sleep 30` → `exec sleep 30`；超时测试追加断言 `/proc/<pid>/stat` 状态既非 `Z` 也非 `S` | `a_slow_probe_times_out_without_leaving_a_zombie` ok |
| r2 P2-6 | SSE 真实链路测试改为「循环里只记录失败原因 → `guard.finish` + `relay.shutdown()` + `drop(harness)` → 最后统一 `panic!`」，断言失败不再残留写入线程与临时库 | 测试仍绿 |
| r2 P2-7 | `AppState::publish` 注释改为事实：`inner.events` 驱动 P2-03 起的面板 SSE 订阅者；`ui_events` 是给 Phase 1/2 遗留订阅者复用的进程级广播总线，两条都要发 | 纯注释 |

## 四、测试对照（`biliup-relay` 651 → **709**，0 failed / 0 ignored）

| 目标 | 迁入/新增 | 备注 |
|---|---|---|
| `webui/state.rs` | 5 | 语义按裁决保持不变 |
| `webui/events.rs` | 5 | 4 条 SSE 契约 + 唤醒端释放断流 |
| `webui/stream_list/*` | 21 / 21 | 0 ignored |
| `webui/api/mod.rs` | **6 / 22** | r3 迁入 `monitor_target_reload_needed…` |
| `webui/api/status.rs` | — | 上游无原生测试 |
| `webui/api/stream_control.rs` | 8 / 11 | 5 条优先级 + 2 条封面 + 1 条 reload（该条来自 api/mod.rs） |
| `webui/api/stream_switch.rs` | 2 / 2 | |
| `webui/api/admin_stream_list.rs` | 1 / 1 | |
| `webui/api/history.rs` | 7 / 9 | 2 条 → Phase 3 |
| `webui/api/logs.rs` | **5** | 日志/版本/只读探测/ffmpeg 单横线（新）/超时回收 |
| `history/relay_tests.rs` | +1 | 真实链路 SSE 回归 |

**台账（r2 P2-3/P2-4/P2-8 已闭合）**
- `stream_control` → **P2-05**（3 条，依赖宿主鉴权路由）：`priority_release_route_requires_browser_auth_and_same_origin`、`priority_release_has_no_public_route`、`priority_release_router_success_and_stale_credentials_are_isolated`
- `history` → **Phase 3**（2 条，依赖集群 peer 签名路由）：`cluster_clean_route_is_members_only_and_post_only`、`clean_reason_speaks_the_dashboard_wording`
- `api/mod.rs` 剩余 **16** 条：P2-04 三条（websub / qr / crop）、Phase 3 十一条、`disabled_platform_monitors_keep_configured_channel_status` **已按你最终裁决淘汰**（沿用 P2-01「关闭监控即隐藏卡片」，`state.rs` 不改）、`screen_session_parser_matches_named_session` 剔除
- **登记至 P2-05 接线前完成**：`start_status_refresh_worker` 生产接线、`start_stream_list_worker` 生产接线、`get_deps_status` 增加 60 秒结果缓存

## 五、门槛结果（HEAD = cda17ea）

```
冻结命令（SHA256 5e10d3ba…，外层 timeout 600）→ exit=0，222s
  biliup-relay 709 passed; 0 failed; 0 ignored
  relay_foundation 1｜serve_on_listener 1｜permissions 12 (1240 filtered)
  cargo check --workspace --all-targets OK；libsqlite3-sys==1；无 native-tls/openssl-sys

零警告 touch lib.rs && cargo check -p biliup-relay --all-targets → exit=0，0 error / 0 warning（7s）

5 次默认并发复测
  run1 29s（含编译）/ run2 13s / run3 13s / run4 13s / run5 13s → 5/5 全绿，每次 709 passed

隔离：keys delta=0，/tmp/bilistream-* delta=0；git status 空；git diff --check exit=0
```

## 六、推送

```
$ timeout 90 git push origin HEAD:refs/heads/task/phase2/P2-03
   2a7acc5..cda17ea  HEAD -> task/phase2/P2-03        PUSH_EXIT=0   （fast-forward，无 --force）

$ git ls-remote --heads origin
275fd8a2a92904be6b44f98d99ce551702c6c0d3  refs/heads/feat/relay-integration   ← 未动
98370ec7cdfbc12003f945f3d529b3e173b1f9e2  refs/heads/master                   ← 未动
cda17eaf9103a9e4b2d9f87b8c1ff03b93126079  refs/heads/task/phase2/P2-03        ← 本次
```

跳过项：本机无 ffmpeg，真实 `-version` 退出码只在 fake 脚本上验证；`cargo fmt` 仍未跑（toolchain 无 rustfmt）。风险：`get_deps_status` 仍无缓存，高频轮询最多占 blocking 线程池约 6s（已登记 P2-05 加 60s 缓存）。
