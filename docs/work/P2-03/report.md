已完成 P2-03 的实现、验收与推送。**不自判 PASS**，结论留给放行者。

## 一、diff 摘要

**分支** `task/phase2/P2-03`（由 `session/68f590e1` 改名）
**HEAD** `353a8872c7bccea494af44948fb3e1f141acced6`｜tree `e769e722980646722509675344f1f2ef5be567a1`
**HEAD^1** `275fd8a2a92904be6b44f98d99ce551702c6c0d3`（= 基线，已核对）
**diff 指纹** `git diff 275fd8a..HEAD | sha256sum` = `37d99e9d55c6246312ecc6657f6d7ec2fe88c9d3d23c89cede06773985763f85`
**规模** 24 文件，+6112 / −662；`Cargo.lock` 零改动，根 `Cargo.toml`、`crates/biliup-relay/Cargo.toml` 零改动（未加依赖、未加 feature）
**署名** author 与 committer 都是 `YAYOIの夢 <111715843+yayoinoyume@users.noreply.github.com>`

| 类别 | 文件 |
|---|---|
| 删除 | `compat/webui.rs`（−628） |
| 新增 | `webui/{mod,state,events}.rs`、`webui/stream_list/{mod,facts,filters}.rs`、`webui/api/{mod,status,stream_control,stream_switch,admin_stream_list,history,logs}.rs` |
| 修改 | `lib.rs`（`pub mod webui` + `history_owned \|=`）、`compat/{mod,cluster,notify}.rs`、`history/mod.rs`（`START_LOCK.try_lock`）、`app_state.rs`/`config.rs`/`plugins/{bilibili,danmaku,danmaku/warning}.rs`（仅 `compat::webui::` → `webui::`） |

核心改动：真实 `webui` 模块树替换兼容层；SSE 用 `SseAuth`（判定 + `watch` 唤醒）实现无反向依赖撤权，先订阅后判权、每次唤醒复查、`Lagged` 发 `refresh/all`；`api/mod.rs` 只留 3 个共享件，7 个子模块全部显式 `use`，**无一处 `use super::*`**；`history` 保留两级并发准入、`progress_handler` 期限、ETag/304、`clean`/`status`，集群扇出走 `Peers` 接缝且单机恒空对端。

## 二、测试对照表（`biliup-relay` 651 → **703**，+52，0 failed / 0 ignored）

| 目标 | 迁入/新增 | 说明 |
|---|---|---|
| `webui/state.rs` | 5 | 4 个来自 compat 原样保留 + 1 个上游封禁时钟 |
| `webui/events.rs` | 4 | 上游唯一测试依赖 `listen::AuthState` → 改为本卡 4 条契约（先订阅不丢事件 / 全类别 / Lagged 补发 / 撤权断流） |
| `webui/stream_list/*` | **21 / 21** | mod 6 + facts 2 + filters 13 |
| `api/mod.rs` | 5 / 18 | 关键词与浏览器编辑前置校验、状态开关、监控开关匹配 |
| `api/stream_control.rs` | 7 / 11 | 5 条优先级临时跳过 + 2 条封面 |
| `api/stream_switch.rs` | 2 / 2 | |
| `api/admin_stream_list.rs` | 1 / 1 | 17 字段顺序断言 |
| `api/history.rs` | 7 / 9 | 3 conditional + 4 并发/准入/报告 |
| `api/logs.rs` | 3（新） | 日志、版本无自更新、依赖探测只读 |

**剔除**：`restart_server_process` 及全部 screen 辅助（含 `screen_session_parser_matches_named_session`）——宿主内嵌不适用；`updater`/`ensure_all_dependencies`；`peer_history`/`clean_peer`/`clean_reason`/`with_peer_clamp`（Phase 3 签名路由）；`for_cluster_snapshot`（心跳信封）。

**延后**：P2-04 共 4 条（websub、qr、monitor_target_reload、crop）+ 连带 `qr_image` 字段；Phase 3 共 13 条（11 条 node_switch/failover + 2 条 clean 路由）；P2-05 共 6 条（SSE 鉴权测试、4 条路由鉴权测试、`disabled_platform_monitors_…`）。全部逐条列在报告里，无静默丢弃。

## 三、验收结果（均在 HEAD 353a887 上）

命令 SHA256 = `5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79`（与任务书一致，未改一字）

```
冻结命令（外层 timeout 600） → exit=0，耗时 298s
  biliup-relay      703 passed; 0 failed; 0 ignored
  relay_foundation    1 passed
  serve_on_listener   1 passed
  permissions        12 passed (1240 filtered)
  cargo check --workspace --all-targets  OK
  libsqlite3-sys == 1；无 native-tls / openssl-sys

touch lib.rs && cargo check -p biliup-relay --all-targets → exit=0，0 error / 0 warning（9s）

5 次默认并发复测（无 --test-threads）
  run1 13s / run2 14s / run3 14s / run4 13s / run5 14s → 5/5 全绿，每次 703 passed
```
前置：`out/` 与 `resources/editor/export-runtime.js` 缺失，按约定先 `npm ci`（13s）→ `npm run build`（23s），产物均被 `.gitignore` 排除。
隔离：`BILISTREAM_KEY_FILE=$KEY_TMP/test.key`；`~/.config/bilistream/keys` delta = **0**，`/tmp/bilistream-*` delta = **0**（给本卡 history 测试补了 `remove_sqlite` 收尾）。
越界：`git status --porcelain` 空；`git diff --check 275fd8a..HEAD` exit=0；全部改动落在 `crates/biliup-relay/src/**`。

## 四、推送

```
$ git push origin HEAD:refs/heads/task/phase2/P2-03
 * [new branch]  HEAD -> task/phase2/P2-03        PUSH_EXIT=0

$ git ls-remote --heads origin
275fd8a…  refs/heads/feat/relay-integration   ← 未动
98370ec…  refs/heads/master                   ← 未动
275fd8a…  refs/heads/task/phase2/P2-02
353a887…  refs/heads/task/phase2/P2-03        ← 本次
```
无 `--force`。首次 commit 被会话环境变量 `GIT_AUTHOR_EMAIL=yayoi13@yayoi.uk` 覆盖，已 `--amend --reset-author` 改回 noreply，tree 与 diff 指纹不变。

## 五、裁定与风险边界

需你裁决的 6 条（详见报告第 6 节，摘要）：
1. `disabled_platform_monitors_keep_configured_channel_status` 未迁入——本仓库自 P2-01 起是「监控关掉就隐藏平台卡片」的相反约定，且有已 PASS 的回归测试；改语义等于推翻旧结论。
2. 新增 `webui::listen`/`webui::public` 两个极小桩（否则四处调用方要改路由）。
3. `validate_edit_preconditions` 落在 `api/mod.rs`（P2-04 请导入而非复制）。
4. `release_priority_warning` 去掉鉴权入参，同源/代次门留给 P2-05 中间件（挂载前缺这层纵深防御）。
5. 两个 `niconico_session_*` 保持 `pub(crate)` + `allow(dead_code)`（P2-05 挂路由时需连带提 `SessionStatus` 可见性）。
6. `StreamListSnapshot` 两个公开状态页字段加 `allow(dead_code)`。

未核：真实联网转播/推流、真实 Router 下的状态码与同源校验（P2-05）、人脸验证 `qr_image`（P2-04）、集群真实对端（Phase 3）、Windows 目标编译、`cargo fmt`（本机无 rustfmt，与冻结命令无关）。

产物：`/home/<user>/.lody/repos/github---yayoinoyume---biliup/docs/work/P2-03/report.md`、`.../.work/runs/P2-03.builder.1.json`（刻意不写进 worktree，保持 `git status` 空）。

---
跳过项：未跑 `cargo fmt`（工具链缺 rustfmt）、未在 Windows 上编译 `read_cached_cover` 分支。风险：P2-05 挂载前 `release_priority_warning` 缺处理器级同源校验，`/api/deps/status` 的字段形状已从上游的下载进度改成只读探测结果，前端若读旧字段会拿到空值。
