VERDICT: BLOCK

## 审前/审后校验

- 审前/审后 `HEAD`：`353a8872c7bccea494af44948fb3e1f141acced6`
- `HEAD^1`：`275fd8a2a92904be6b44f98d99ce551702c6c0d3`
- `git status --porcelain`：两次均为空
- 全量 diff SHA256：两次均为 `37d99e9d55c6246312ecc6657f6d7ec2fe88c9d3d23c89cede06773985763f85`，无 drift
- `git diff --check`：exit=0
- 白名单：24 个文件全部在 `crates/biliup-relay/src/**`；`Cargo.lock`、根 `Cargo.toml`、`crates/biliup-relay/Cargo.toml`、`crates/biliup-cli/**`、`app/**` 零改动
- 作者/提交者：均为 `YAYOIの夢 <111715843+yayoinoyume@users.noreply.github.com>`
- 上游参考源 HEAD：`9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`，与任务书一致
- 未触发 `review_voided(drift)`、`sha_mismatch`

### P0（阻塞，致命缺陷/安全漏洞/破坏性回归）

无。P0=0。

### P1（阻塞，正确性/并发/契约/生命周期/测试保真缺陷）

**P1-1 SSE 的 `history` 事件在真实写入路径上永远到不了面板**

- 证据链：
  - `crates/biliup-relay/src/webui/events.rs:83`：`let rx = state.subscribe_events();`
  - `crates/biliup-relay/src/app_state.rs:173-174`：`subscribe_events` 返回 `inner.events.subscribe()`；`app_state.rs:166-171` 只做 `AppState → ui_events` 的单向转发。
  - `crates/biliup-relay/src/history/mod.rs:770`：统计写入线程调用 `crate::ui_events::publish(crate::ui_events::HISTORY);`，**只**发到 `ui_events` 静态总线。
  - `crates/biliup-relay/src/ui_events.rs:23-31`：`ui_events` 是独立 `OnceLock` 总线，与 `AppState.inner.events` 不是同一条。
- 后果：历史写入提交后，SSE 不会收到 `history` 事件；面板不会实时重取历史。任务书要求的五个事件类别中 `HISTORY` 实际失效。
- 测试保真：`webui/events.rs:207-218` 的“全类别”测试用 `state.publish(kind)` 发 `HISTORY`，没有覆盖真实生产者 `history/mod.rs:770`，因此测试绿但生产链路断。
- 最小修法：将 `history/mod.rs:770` 改为 `crate::webui::events::publish(crate::webui::events::HISTORY);`（与上游 `bilistream` 一致；`AppState::publish` 会继续转发到 `ui_events`，现有 `history/relay_tests.rs:247` 仍能收到）。或者反过来让 SSE 订阅 `ui_events::subscribe()`，但那会破坏当前按 `AppState` 隔离的测试语义；优先改前一处。另补一条从 `ui_events::publish(HISTORY)` 到 SSE 的测试。

**P1-2 `get_deps_status` 在 async handler 内同步执行三个外部进程，阻塞 tokio worker**

- 证据：
  - `crates/biliup-relay/src/webui/api/logs.rs:73-74`：`pub async fn get_deps_status()` 直接调用同步 `deps_status()`。
  - `logs.rs:61-64`：串行调用 `probe(ffmpeg)`、`probe(yt-dlp)`、`probe(streamlink)`。
  - `logs.rs:51-58`：`std::process::Command::status()`，无 `spawn_blocking`、无超时。
- 后果：每个请求占用 tokio 工作线程执行同步子进程；任一外部命令卡住（PATH 中的异常二进制、挂载点故障等）会无限期阻塞 worker，并发请求可耗尽 runtime。任务书第 3.4.7 条明确要求核查并避免此风险。
- 最小修法：把处理改为
  ```rust
  let status = tokio::task::spawn_blocking(deps_status).await
      .unwrap_or_else(|_| DepsStatus { ffmpeg:false, yt_dlp:false, streamlink:false, ready:false });
  Json(status)
  ```
  同时给 `probe` 加有界等待（超时后 `kill`），或改用 `tokio::process::Command` + `tokio::time::timeout`（需确认 `tokio` 的 `process` feature 不改变 `Cargo.lock`）。至少先保证不阻塞 runtime。

### P2（非阻塞，优化建议与后续接线注意事项）

1. **SSE 默认放行**：`webui/events.rs:86` 在没有 `Extension<SseAuth>` 时使用 `SseAuth::allow_all()`；目前路由未挂载，P2-05 必须注入鉴权层，否则 SSE 是公开的。最小修法：P2-05 的中间件同时注入 `SseAuth`；若遗漏应升级为 P1。

2. **`release_priority_warning` 去掉处理器级鉴权**：`webui/api/stream_control.rs:112` 不再接收 auth；P2-05 必须用中间件做同源/代次校验。当前未挂载路由，风险暂为潜在；挂载遗漏则为 P1。

3. **两个后台 worker 只有定义，没有调用方**：`webui/api/status.rs:61`、`webui/stream_list/mod.rs:437` 均无仓库内调用；`RelayService` 也没有持有 handle。P2-05 必须启动并保存 handle，在 shutdown 前 drop/abort，否则状态与预告不会刷新，退出时也没有主动停止。`Drop` 只 `abort()`、不 join，且先复位 `STARTED` 再等旧任务退出，重启窗口内可能出现两个 worker 短暂并存；最小修法：由 `RelayService` 持有并在 shutdown 中 await/abort 后再复位，补一个启动-停止-再启动测试。

4. **`watch` 通道关闭时 `continue` 会忙循环**：`webui/events.rs:104-106` 对 `changed.changed()` 的 `Err` 没有断流，只是 `continue`。当前 `SseAuth` 始终持有 sender，正常不可达；但任务书要求“watch 通道关闭及时断流”。最小修法：把该分支改为 `let r = changed.changed(); if r.is_err() { return None; } continue;`。

5. **`/api/deps/status` 字段形状与上游前端不兼容**：`webui/api/logs.rs:43-47` 返回 `ffmpeg/yt_dlp/streamlink/ready`，上游返回 `in_progress/complete/progress/total/message`；`get_version` 也去掉了 `is_tauri`（`logs.rs:26-29`）。P2-05 前端若读旧字段会拿到空值。最小修法：P2-05 同步改前端，或临时返回兼容字段。

6. **async handler 内同步读 SQLite 文档**：`stream_control.rs:534/540/552` 的 `get_channels`/`get_areas`/`get_banned_keywords`，以及 `stream_switch.rs:170` 的 `channels.json` 读取，均在 async handler 内调用同步 `storage::read_document`。SQLite 写锁竞争下会阻塞 worker。最小修法：包 `spawn_blocking` 或换成异步存储读取。

7. **Phase 3/4 薄桩会显示“假 0/假状态”**：
   - `compat/cluster.rs:253-312`：`local_node_is_active_owner -> true`、`is_standby -> false`、`peer_call -> Unreachable`；单机符合，但集群开启后状态与历史都会表现为“单机/对端全不可达”。
   - `compat/notify.rs:45-52`：`recorder_status -> "none"`、`dropped -> {commands:0,...}`；`history::status_value` 会把这些零值当成真实计数返回。
   - `webui/api/history.rs:663-677` 的 `clean` 只清本机。
   最小修法：保持注释；Phase 3/4 接线前不要在 UI 上把这些零值解释为“无丢弃/无对端”，或从响应中暂时省略未实现字段。

8. **P2-02 两条小 P2 收口核查**：
   - `lib.rs:195` 的 `inner.history_owned |= history_owned;` 正确，已闭合。
   - `history/mod.rs:485-490` 的 `START_LOCK.try_lock()` 不会死锁（tokio Mutex 的 `try_lock` 不阻塞）；拿不到锁时 `warn` 并跳过停机。残留风险仅在 `start()` 与 `Drop` 并发：若 start 之后才完成，writer 可能继续存活。建议补一个“启动中 Drop”的回归测试，并明确 start 完成后由谁负责清理。最小修法：成功 `start` 后若服务已 Drop，立即执行一次带超时的 shutdown；或记录 owner 让下一次启动/退出兜底。

9. **测试与报告口径不一致**：报告写 `api/mod.rs 5 / 18`，上游实际该文件有 **22** 个测试；本地 5 个。缺失的 17 个按类别可解释为 P2-04（websub/qr/monitor_target/crop）4 条、Phase 3 的 node_switch/failover 10 条、P2-05（disabled_platform/monitor_toggle_sync_generation）2 条、screen 1 条；没有发现静默删除，但报告缺少其声称的“第 6 节逐条清单”，分母也错误。最小修法：修正报告测试表，逐条列出 17 条延后/剔除项。

10. **测试模块中的 `use super::*`**：生产模块已全部显式导入；但 `webui/api/admin_stream_list.rs:94`、`history.rs:829/971`、`logs.rs:79`、`stream_control.rs:840/1039`、`stream_switch.rs:495`、`events.rs:127`、`stream_list/facts.rs:67` 的测试模块仍使用 `use super::*`。若按任务书“无一处”字面执行，这是 P2；不影响生产解耦，最小修法是把测试导入也展开，或把任务书要求限定为生产模块。

## 条件模式

- **决策一致性：触发。** `webui/state.rs:243/359` 在监控关闭时把平台卡片置空，与上游“保留已配置频道状态”相反；但这是本仓库 P2-01 已落地的约定，报告也列为待用户裁决的第 1 条（`disabled_platform_monitors_keep_configured_channel_status` 未迁入）。审查结论：这不是本卡新引入的代码缺陷；需要用户确认产品语义。若用户要求“与上游保真优先”，则该测试/行为应作为 P1 规格偏差处理。
- **证据真实性：部分触发。** 上游 SHA 已核对；代码对照主要基于 `bilistream@9fcf7cf6`。但建造者报告的测试分母（`api/mod.rs 5/18`）与上游实际 22 不符，且缺少承诺的逐条延后清单，因此报告中的测试统计不能单独作为证据；未发现被静默删除的测试。

## 测试与上游保真对照抽查结论

- 静态核对（未自行运行 cargo，遵守审查纪律）：
  - 新增/迁入测试：`stream_list` 21/21；`stream_control` 7/11（4 条鉴权/路由测试留 P2-05）；`history` 7/9（2 条 Phase 3 clean 路由测试留 Phase 3）；`api/mod` 5/22（17 条按上述类别延后，报告分母写错）；`events` 4 条契约测试替代上游 1 条 `AuthState` 测试；`state` 5 条 + `webui/mod` 1 条 parse_bind；`logs` 3 条；`admin_stream_list` 1 条；`stream_switch` 2 条。
  - 无新增 `#[ignore]`；`tests` 目录与源码测试属性总数相对 base 为 +52 量级，与报告 `651 → 703` 基本一致（静态属性计数为 704，存在一个统计口径差异，未发现被忽略测试）。
  - `stream_list` 的 21 条测试与上游完全一致；`facts.rs`、`filters.rs` 与上游逐字一致；`admin_stream_list` 字段映射与上游一致。
  - 操作全局单例的测试（`state`、`logs`）使用 `storage::lock_test_global()`；`history` 使用独立 SQLite/semaphore，不私造第二把全局串行锁；`stream_control` 使用局部 `WarningTracker`；临时 SQLite 有 `remove_sqlite` 收尾。
  - 生产模块无 `use super::*`；无 `compat::webui` 残留；无 `restart_server_process`、screen 辅助、`updater`、`ensure_all_dependencies`、`peer_history`/`clean_peer` 偷渡。
  - `Cargo.lock`/`Cargo.toml` 零改动；作者/提交者邮箱符合要求。
- 主要保真结论：除 P1-1 的 HISTORY 总线断链和 P1-2 的同步外部进程外，核心迁移（状态缓存、SSE 顺序与撤权、流列表、控制器前置校验、历史 ETag/并发、日志只读探测）与上游/任务书基本一致。P2-02 两条小 P2 已完成，`history_owned |=` 正确；`shutdown_blocking` 无死锁，但有启动/Drop 竞态的残留清理风险。