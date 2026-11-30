## VERDICT: NO_BLOCK

## 1. 绑定信息

| 项 | 值 |
|---|---|
| 受审 SHA | `574db234c41f341301f4297125ebe18394bcc3de` |
| 基准 SHA | `f694b99dfd1f4153fa1e8d034bcd34d95def3e39` |
| r1 SHA | `5a3f4665f25b4b1a22587e4cbbe14e71ea0a73a3` |
| `merge-base(base, HEAD)` | `f694b99dfd1f4153fa1e8d034bcd34d95def3e39` ✅ |
| `merge-base(r1, HEAD)` | `5a3f4665f25b4b1a22587e4cbbe14e71ea0a73a3` ✅ |
| 审前全量 diff 指纹 | `40e2e2568b4998ff060b0503ae3fc590bd9135a0799805267ecd5bd8a8c86b86` |
| 审前增量 diff 指纹 | `e22e74d06a97b19339a0b6472973b31e08e686ce9d90cd6af3504fff465d0b09` |
| 审后全量 diff 指纹 | `40e2e2568b4998ff060b0503ae3fc590bd9135a0799805267ecd5bd8a8c86b86` ✅ 一致 |
| 审后增量 diff 指纹 | `e22e74d06a97b19339a0b6472973b31e08e686ce9d90cd6af3504fff465d0b09` ✅ 一致 |
| `git status --porcelain` | 空（审前/审后均空） |
| `git diff --check` | 退出码 0 |

审查方式：只读静态审查。**未运行** `cargo build` / `cargo check` / `cargo test` / 任何编译或测量命令；未修改仓库、未提交。本 worktree 内不存在建造者的 verify 原始日志（无 `.work/`、`docs/` 只有站点目录），因此本报告不引用任何测试通过数、警告数、5 次复测数字。

审查前将本地分支 `session/9ab58615` 重命名为 `review/P1-05-r2` 后 `--detach` 到受审 SHA。

## 2. 问题计数

- P0：**0**
- P1：**0**
- P2：**9**（新增 7，r1 遗留 2）
- 结论：**NO_BLOCK**

## 3. 规格轴

### 3.1 白名单与依赖红线（我自己的命令输出）

```
$ git diff --name-only f694b99..574db23 | rg -v '^crates/biliup-relay/(src|tests)/'
WHITELIST_OK
```

全量改动 12 个文件，全部落在两条白名单路径内：`compat/{cluster,history,mod,notify,priority,webui}.rs`、`config.rs`、`lib.rs`、`plugins/ffmpeg.rs`、`runtime.rs`、`storage/mod.rs`、`tests/phase1_lifecycle.rs`。`Cargo.lock`、根 `Cargo.toml`、`crates/biliup-relay/Cargo.toml`、`crates/biliup-cli/**`、`app/**`、`tauri-app/**` 零改动。

红线逐条命中如下（均为我跑的 `rg` 结果）：

| 检查 | 命令结果 |
|---|---|
| `textwrap` | 0 命中 |
| `winapi` / `windows-sys` / `windows_sys` | 0 命中 |
| `#[ignore]` | 0 命中 |
| `runtime.rs` 内 `current_exe` / `global_paths` | 0 命中 |
| `lib.rs` / `runtime.rs` crate 级 `#![allow(...)]` | 0 命中（只有 `compat/*.rs` 模块级 `#![allow(dead_code)]`，允许） |
| `compat/priority.rs` | `git cat-file -e HEAD:...` → `DELETED` ✅ |
| `config.rs:1092` | 已切 `crate::plugins::priority::clear_prefetched_playable_stream()` ✅ |
| `runtime.rs` 测试数 | 56（53 上游 + 3 新增 wrap 测试），无删减 |

### 3.2 r1 阻塞项核销

**P1-1（`lib.rs` 停机所有权与 Drop 兜底）→ 已闭合。** 我逐段验证了因果链：

1. `select!` 两个分支都落到同一收尾：`lib.rs:207-219`，无论收到停止信号、任务自然结束还是通道被丢弃，都在同一 `local.block_on` 内执行 `plugins::stop_danmaku().await` + `runtime::graceful_shutdown().await`。
2. `cleaned` 在 `block_on` 返回后置位（`lib.rs:220`，SeqCst），与 `JoinHandle` 完成同序，不存在"任务结束但清理未置位"的窗口（`task.is_finished()` 为真时 `store` 必已执行）。
3. `stop_monitor_loop` 恢复顺序：`take` → `send(true)` → `timeout(10s, task)` → 读 `cleaned` 才复位 `engine_owned`（`lib.rs:230-250`）。
4. `shutdown` 在 `stop_monitor_loop` 之后按 `engine_owned` 兜底（`lib.rs:260-267`），再 `storage.take()` + `storage::shutdown()`（`lib.rs:269-277`）。"先 `stop_monitor_loop()` 再 `shutdown()`" 不再丢清理：第一次 stop 已在监控线程内完成清理并把 `engine_owned` 复位。
5. 直接 `drop`：`Drop::drop` 提前 return 不影响字段 drop，`Inner.monitor: Option<Monitor>` 一定会 drop，`Monitor::drop` 发停止信号（`lib.rs:93-96`），线程自行收尾。该路径不再留下运行的弹幕/ffmpeg。
6. 锁与 await：`spawn_monitor_loop_with` 全程无 await 且持锁到末尾（`lib.rs:180-227`）；`stop_monitor_loop` 只在语句级 `take`（`lib.rs:231`）；`shutdown` 的 `if lock(&self.inner).engine_owned`（`lib.rs:262`）是 `if` 条件表达式，`MutexGuard` 在条件求值结束、进入 body 之前即 drop，body 内的两个 await 不持锁，也不会 self-deadlock。
7. 停引擎可重入：`stop_danmaku` 在 `!is_danmaku_running()` 时直接 return（`plugins/danmaku.rs:1285-1289`），`stop_ffmpeg` 走 `stop_locked` 对空 supervisor 无操作（`plugins/ffmpeg.rs:1298`），所以"线程收尾 + shutdown 兜底"双跑不会重复杀进程。

**P1-2（`tests/phase1_lifecycle.rs` + `plugins/ffmpeg.rs` 真停机测试）→ 已闭合（非空验证）。**

- 引擎真实存在：`tests:130-141` 通过 `spawn_monitor_loop_with` 注入任务，任务内调用 `track_local_publisher_for_test()`；后者真实 `Command::new("sleep")` + `ProcessSupervisor::spawn` 并写入真 supervisor（`plugins/ffmpeg.rs:915-936`）。
- 停机真发生：监控线程收尾调用 `stop_ffmpeg()` → `stop_locked` → `FfmpegProcess::kill()` 遍历 children `kill().await`（`plugins/ffmpeg.rs:663-680`、`:1298-1320`），tokio 的 `kill` 会 kill + reap。
- 断言可观察：`tests:171-199` 四项断言（弹幕 running 变 false、停止信号为 true、`is_ffmpeg_running()` 变 false、`/proc/<pid>/stat` 确认子进程退出），若引擎没启动，`engine_is_up`（`tests:143-167`）先返回 false 直接断言失败。
- 三条路径覆盖对应：正常 `shutdown()`（`:209`）、先 stop 再 shutdown（`:255`）、直接 `drop`（`:278`）。
- `spawn_monitor_loop_with` 与生产 `spawn_monitor_loop` 共用同一条线程、停止通道、退出清理路径（`lib.rs:169-177`），不是平行假实现。

### 3.3 要求闭合的 P2 核销

| 项 | 结论 | 证据 |
|---|---|---|
| P2-1 `is_finished` 与重启 | 已闭合，残余见 P2-C | `lib.rs:87-91` 用 `cleaned || task.is_finished()`；`lib.rs:182-188` 旧循环已结束则清句柄允许重启 |
| P2-2 10s 超时与兜底 | 已闭合 | `lib.rs:39` 常量、`:238-245` timeout + `tracing::error!`，`:262-267` 兜底 |
| P2-4 `wrap_display_width` | 已闭合 | 注释 `runtime.rs:49-51`；3 个边界测试 `:81-107`，我手工推演 11 条断言全部与 `:52-78` 实现一致（0/1 宽、CJK 宽 2、emoji、`\n`、`\t`、尾空行） |
| P2-6 公开面收敛 | 已闭合 | `compat/mod.rs:14` `pub(crate) mod webui`；`compat/webui.rs:29` `pub(crate)`；`lib.rs:28-31` re-export 收 `pub(crate)`；外部只留 `local_publisher_running`（`lib.rs:303-306`）。我全仓 `rg` 确认 cli/app 等 crate 对 `StatusData`/`current_network_status`/`biliup_relay::compat` 零引用，无破坏 |

### 3.4 打假 3 问

1. **有没有写死常量顶替真实数据？** 无。`monitored_config_version` 是真实归一化 JSON 哈希（`compat/cluster.rs:52-78`，含 `channels.json`/`areas.json` 实读）；`current_network_status` 真实读 ffmpeg 原子指标（`compat/webui.rs:29-56`）；`track_local_publisher_for_test` 是真子进程（`ffmpeg.rs:915-919`）。
2. **操作有没有真发信号/真落盘？** 有。停机真 `kill` + `storage::shutdown()`（`lib.rs:275-277`）；配置写入真落盘并由集成测试重载校验（`tests:209-252`）；预取槽清理由真实插件函数执行。
3. **声称的条目是否真在核心路径？** 是。`lib.rs:216-217` 位于 `select!` 之后、`block_on` 之内，是每次监控线程退出的必经路径，不是旁路。

### 3.5 规格偏差（非阻塞）

- 任务书 3.3 写 `service.rs`，实际在 `lib.rs`（r1 已按此审，`RelayService` 本就在 lib.rs）。
- 任务书 3.3 第 3 项要求 `current_network_status()`，r2 改为公开的等价包装 `local_publisher_running()`。语义等价（`lib.rs:303-306` 直接转调），且满足 "空闲态 `ffmpeg_running == false`"。

## 4. 标准轴（P2 明细与最小修法）

### P2-A `Drop` 路径永不释放全局存储句柄

`lib.rs:289-291`：`engine_owned == true` 时直接 return，连"监控线程已收尾完成（`Monitor::is_finished()` 为真）"也不释放；且没有任何代码在 CPU 线程收尾后帮你复位 `engine_owned`。后果：`drop(relay)` 后 `GLOBAL` 里的 `Arc<Store>` 与 SQLite 实例锁存活到进程结束（或下一次 `storage::init/shutdown`）。`tests:293` 用 `biliup_relay::storage::shutdown()` 手动补收尾，恰好掩盖了这一点（测试注释也自认"引擎清理期间 store 不被动"，但实际是任何时候都不动）。

影响有限（同路径 `init` 会复用、不同路径 `init` 会替换并 drop 旧句柄），但属隐藏泄漏。最小修法：把 `cleaned` 提升到 `Inner`，`Drop` 里改为"仅当 `monitor.is_none() || !monitor.is_finished()` 才保留 store，否则照常 `storage.take()` + `storage::shutdown()`"。

### P2-B 并发 `spawn`/`stop` 会错误复位 `engine_owned`

`lib.rs:226` 每次 spawn 置 `true`；`lib.rs:247-249` 在 await 之后**无条件**置 `false`，没有校验这个 `Monitor` 是否仍是 `Inner` 里那一个。交错：T1 `stop_monitor_loop` 已 take 旧 monitor 并在 await；T2 `spawn_monitor_loop_with` 因 `inner.monitor == None` 直接新建（`lib.rs:181-188`）；T1 完成后把 `engine_owned` 抹成 `false`。此时若走 `shutdown`/`drop`，会误判"引擎已无需清理"并释放存储，而 T2 的线程正在用 store。当前 Phase 1 没有并发调用方，Phase 2 的启动控制 API 会暴露该窗口。

最小修法：给 `Monitor`/`Inner` 加单调 `epoch: u64`，`stop_monitor_loop` 记下取出时的 epoch，复位前比对 `inner.engine_owned_epoch == epoch`。

### P2-C stop 超时后再 spawn，旧线程会杀掉新循环的 ffmpeg

`lib.rs:238-245` 超时后 `task` 被 take/detach、`monitor` 已在 `:231` 被取走（`Inner.monitor == None`）。此后 `spawn_monitor_loop_with` 的 `:181` 看到 `None` 直接放行新建。旧线程一旦从卡点恢复，就会执行 `lib.rs:216-217` 的 `stop_danmaku + graceful_shutdown`，把新循环刚拉起的推流杀掉。触发需要 10s 卡顿 + 立即重启，属低概率但结构性问题。

最小修法：`Inner` 加 `cleanup_pending: Arc<AtomicBool>`，超时置 true、线程收尾置 false；`spawn_monitor_loop_with` 在 pending 期间拒绝启动（返回 `Result` 或记日志并放弃）。

### P2-D `stop_monitor_loop` 的 bool 无法区分"没有循环"与"超时未清理"

`lib.rs:232-234`（无 monitor）与 `:247-249`（超时后 `cleaned == false`）都返回 `false`。文档写的是"引擎清理是否已确认完成"，但调用方很容易读成"没有循环可停"。

最小修法：返回 `Option<bool>` 或 `enum { None, Cleaned, TimedOut }`。

### P2-E 新测试与测试注入函数是 Linux-only，但没有平台门

`tests:91-100` 读 `/proc/<pid>/stat`；`plugins/ffmpeg.rs:916` 依赖 `sleep`。项目既有惯例是用 `#[cfg(target_os = "linux")]` 包住这类用例（同文件 `:4113`、`:4306`、`:4511`），新代码没有。在 Windows 上跑 `cargo test -p biliup-relay` 该集成测试会失败。

最小修法：给 `process_exited` 与三条 `#[tokio::test]` 加 `#[cfg(target_os = "linux")]`（或 `cfg(unix)`），并给 `track_local_publisher_for_test` 加同样的 cfg。

### P2-F `track_local_publisher_for_test` 会静默覆盖正在运行的 supervisor

`plugins/ffmpeg.rs:924-936` 直接 `*FFMPEG_SUPERVISOR.lock().await = Some(...)`，没有先检查 `is_some()`。若被误在已有真实推流时调用，旧 `FfmpegProcess` 会被 drop（`kill_on_drop` 杀掉真实 ffmpeg），新占位进程顶替其会话身份。

最小修法：在同一个锁内先判 `is_some()` 并返回 `io::ErrorKind::AlreadyExists`，同时把 `spawn` 与写入放进同一临界区，避免 TOCTOU。

### P2-G 为测试放宽的公开面没有编译期隔离

`lib.rs:180`（`spawn_monitor_loop_with`）、`lib.rs:303`（`local_publisher_running`）、`ffmpeg.rs:915`（`track_local_publisher_for_test`）都是 `#[doc(hidden)] pub`。集成测试在外部 crate，`cfg(test)` 覆盖不到，而任务书禁改 `Cargo.toml`（不能加 test feature），所以这是当前约束下的合理妥协，不要求本轮修。记录：Phase 2 接入真实启动控制 API 后必须删除或改用 feature gate，否则 `spawn_monitor_loop_with` 可在生产替换真实调度循环。

### 遗留 P2（本轮不在闭合清单，明确未修、不阻塞）

- **P2-3**：`StatusData.bilibili.ffmpeg_running`/`room` 仍未由 `apply_network()` 填充（`compat/webui.rs:137-172` 只有 `apply_live_status`/`apply_room_lock`；`runtime.rs:1664` `publish_webui_status` 只调前者）。与 r1 结论一致。
- **P2-5**：`SessionGuard` 仍 `live_key: None`（`compat/history.rs:382`），无 `run_exited_at`。

## 5. 条件模式

- **决策一致性：触发。** 任务书 3.3 的停机顺序（等监控停 → 停弹幕 → 停推流 → 释放存储）与实现等价：后三步由监控线程在等待窗口内完成，释放存储发生在 `stop_monitor_loop` 返回之后（`lib.rs:260-277`）。r1 要求"引擎所有权标志"的决策已由 `engine_owned` + 线程内清理落实，未偏离 D1。结论：**一致**。
- **证据真实性：触发。** 本 worktree 内没有建造者 verify 原始日志，所有测试数/警告数/5 次复测结论一律不采信；本报告的计数（56 个 runtime 测试、12 个改动文件、9 条 P2）全部来自我自己的 `rg`/`git` 输出。结论：**无可采信的外部数字，不据此判 PASS 也不据此判 BLOCK**。

## 6. 收尾

- 审前/审后全量指纹一致：`40e2e2568b4998ff060b0503ae3fc590bd9135a0799805267ecd5bd8a8c86b86`；增量指纹一致：`e22e74d0...`；无 `drift`。
- 工作树干净：`git status --porcelain` 空，未写入任何文件（未创建 `review.md`，本报告供编排者归档至 `docs/work/P1-05/review.md`）。
- 计数：P0 0 / P1 0 / P2 9 / 结论 `NO_BLOCK`。

---

跳过：没有跑任何 `cargo` 命令，因此"0 warning""≥507 passed""5/5 复测"这三条冻结验收项均由放行者独立验证，本报告不对其背书。风险：P2-B/P2-C/P2-E 在 Phase 2 接入并发启动控制 API 与 Windows 构建后会变成可见故障，届时需先修再接线。
