VERDICT: BLOCK

（全文已落盘：`/home/<user>/.lody/repos/github---yayoinoyume---biliup/docs/work/P2-01/review.md`；worktree 零改动，审前审后指纹一致）

## 0. 受审版本与指纹

| 项 | 值 |
|---|---|
| HEAD | `bb0be5696cd9bb6de6d8462ffca255b4c639d705` |
| BASE | `574db234c41f341301f4297125ebe18394bcc3de` |
| 审前 `git diff BASE..HEAD \| sha256sum` | `9d84c95905cfc608d935a529182ba5922c2451758b7e9b1e1844ff1470828db3` |
| 审后同命令 | `9d84c95905cfc608d935a529182ba5922c2451758b7e9b1e1844ff1470828db3`（一致） |
| 审前/审后 `git status --porcelain` | 空 / 空 |
| `git diff --check BASE..HEAD` | `exit=2`，`crates/biliup-relay/src/ui_events.rs:79: new blank line at EOF.` |
| diff 规模 | 6 文件，+759 / −42 |
| 分支 | `review/P2-01-readonly`（detach 到 HEAD） |

diff 与 verify 绑定同一 SHA，无 `sha_mismatch`；无漂移，`review_voided(drift)` 不适用。

## 1. 白名单与红线核验

| 检查项 | 结果 | 证据 |
|---|---|---|
| 改动 100% 命中 `crates/biliup-relay/src/**`、`tests/**` | 通过 | `git diff --name-status` 6 文件，`ui_events.rs` 新增 |
| `Cargo.lock`、根 `Cargo.toml`、`crates/biliup-relay/Cargo.toml` 零改动 | 通过 | 清单无这些文件 |
| `biliup-cli` / `app` / `tauri-app` 零改动 | 通过 | 同上 |
| 零 `textwrap` / `winapi` / `windows-sys` / `#[ignore]` | 通过 | `rg` 无命中 |
| `lib.rs` 无 crate 级 `#![allow]` | 通过 | `rg '^#!\['` 无输出 |
| `app_state.rs:1 #![allow(dead_code)]` | 既有、非 lib.rs，不违规 | BASE 已存在 |
| `stop/spawn_monitor_loop` 外部调用点 | 仅 tests；cli 无调用 → 返回类型改枚举无外部破坏 | `rg` |

## 2. 规格轴

### P1-1 `BiliStatus.room` 生产路径恒为 0，"长期未赋值"未闭合
- 唯一写 room：`crates/biliup-relay/src/compat/webui.rs:310`（`apply_status_cache_config`），其唯一入口 `compat/webui.rs:303` `refresh_status_cache_config_from` 在 `src/` **零调用者**（`rg` 只命中 `lib.rs:30` re-export、`webui.rs:303` 定义、`tests/phase1_lifecycle.rs:378`）。
- 生产每轮覆盖回 0：`runtime.rs:2868-2872` 用 `..Default::default()`（room=0）→ `runtime.rs:2874` → `runtime.rs:1669` `update_status_cache(StatusData{ bilibili: bili_status, .. })` 全量替换。
- 结论：任务书 3.3.3"确保 `BiliStatus.room` 数据完整可用"未达成；打假 3 问第 3 条命中。
- 最小修法（1 行数据填充，不改逻辑）：`runtime.rs:2869` 的 `BiliStatus {` 内加 `room: cfg.bililive.room.into(),`。

### P1-2 `cleanup_pending` 置位语义未达 P2-C 目标
- 任务书 3.1 P2-C 目标是"等待超时、线程未收尾时置位，期间拒绝新循环"，实现只在 `await` 返回后置位（`lib.rs:299`），等待期间不设防。这是标准轴 P1-3/P1-4 的规格面。

### P2-1（做多）`app_state.rs` 双发不在 3.4 清单
- `app_state.rs:166-169` 新增 `crate::ui_events::publish(kind)`。3.4 未要求改 `AppState::publish`。文件在白名单内，非越界；引入重复广播面（见 P2-8）。

### P2-2 平台门控与 runtime 不一致
- `compat/webui.rs:476` `platform_channel_configured` = name 或 id 非空（不看 `enable_monitor`）；`runtime.rs:1671`/`:1691` = `enable_monitor && !channel_id.is_empty()`。
- 结果：`enable_monitor=false` 且已填频道时，配置刷新写 `Some(..)`、下一轮 pass 写 `None`，卡片状态抖动。
- 最小修法：门控函数与 runtime 完全同式。

### P2-3 `MonitorSpawnOutcome::AlreadyRunning` 零测试
- 唯一返回点 `lib.rs:220`，全仓无断言。修法：在 `monitor_stop_reports_all_three_outcomes`（`lib.rs:532`）`Started` 后立刻再 spawn 一次，断言 `AlreadyRunning`。

## 3. 标准轴

### P1-3 stop 等待期间 spawn 被放行，旧线程收尾真实杀掉新推流
1. `lib.rs:282` `monitor.take()` → `Inner.monitor=None`。
2. `lib.rs:291` `timeout(timeout, task).await`（默认 10s，`lib.rs:36`）；此刻 `Inner.cleanup_pending` 仍 `false`（置位在 `lib.rs:299`，超时后）。
3. 新 spawn（`lib.rs:214` 读到 false；`lib.rs:218-222` 因 monitor=None 跳过；`lib.rs:225-270` 起新代，`engine_owned_epoch=Some(new)`）。
4. 旧线程 `lib.rs:253-256` → `runtime::graceful_shutdown()`（`runtime.rs:41-43`）→ `stop_ffmpeg()`（`ffmpeg.rs:1250-1264`）→ `stop_ffmpeg_matching(None, true, ..)` 无差别停止全局所有推流子进程。
5. 新代推流被杀，`engine_owned` 仍 true。

窗口是整个 `await` 期（默认 10s，`shutdown()` 同路径），非纳秒级。现有 `lib.rs:591-624` 主动构造该交错并断言 `Started`，但新任务没起引擎，测不出误杀。

最小修法（两路都有终态）：
```rust
let Some(mut monitor) = monitor else { return MonitorStopOutcome::NotRunning };
monitor.cleanup_pending.store(true, Ordering::SeqCst); // 立刻占位
let epoch = monitor.epoch;
// ...原 timeout 逻辑...
if !cleaned.load(Ordering::SeqCst) { return MonitorStopOutcome::TimedOut; } // 线程收尾自行 store(false)
monitor.cleanup_pending.store(false, Ordering::SeqCst);
let mut inner = lock(&self.inner);
release_engine_ownership(&mut inner, epoch);
MonitorStopOutcome::Stopped
```

### P1-4 超时置位与线程复位非原子 → 永久卡死 `CleanupPending`
- 线程顺序：`lib.rs:257` pending=false → `lib.rs:258` cleaned=true。
- stop 顺序：`lib.rs:297` 读 cleaned → `lib.rs:299` pending=true。
- 交错：`297` 读到 false（258 未执行），线程执行 257，stop 执行 299 → pending 永久 true，无人复位。
- 后果：`lib.rs:214` 之后每次 `CleanupPending`；`start()`/`shutdown()`/`Drop`（`lib.rs:153-166`、`311-333`、`336-356`）均不复位。`biliup-cli` 持长生命周期 `Arc<RelayService>`（`server/infrastructure/service_register.rs:55,121`），命中一次需重启进程。
- 窗口窄，但状态机不闭合、后果不可恢复；任务书 3.1 P2-C 明确要求避免。
- 最小修法：采用 P1-3 改法后窗口自然消失；若保留现结构，置位后重读 cleaned，已 cleaned 则回滚 pending 并走 release 分支。

### P2-4 `shutdown()` 复位无 epoch 校验
- `lib.rs:313-321` 无条件 `if engine_owned { stop_danmaku; graceful_shutdown; engine_owned=false; engine_owned_epoch=None }`。等待期间新 spawn 可成功 → 抹掉新代所有权并再跑一次全局 `stop_ffmpeg()`。
- 最小修法：复用 `release_engine_ownership` 的 epoch 校验，或仅 `TimedOut` 且 epoch 未变时才兜底。

### P2-5 Drop 漏释放边界
- `lib.rs:344-349` `cleanup_done` 依赖 `inner.monitor`，stop 超时后 monitor 已 take；即使线程已收尾（cleaned=true、pending=false），`is_some_and` 恒 false → 永不释放 storage。
- 任务书 3.1 P2-A 字面允许，但注释只写"仍在运行或收尾"，需明示该分支。
- 最小修法：`let cleanup_done = !pending && monitor.as_ref().is_none_or(|m| m.is_finished());`

### P2-6 非 Linux 目标出 unused import / dead_code 警告
- `tests/phase1_lifecycle.rs:13 Future`、`:14 Path`、`:15 Arc, Mutex`、`:16 Instant`、`:18-21 priority::*`、`:23 local_publisher_running`、`:40 CHANNEL_ID`、`:46 prefetched` 只被 cfg(linux) 函数/测试使用。
- 本机无 `deny(warnings)`/`[lints]`，不会编译失败；但 3.2 P2-E 要求全平台可编，交叉目标会带 warning。
- 最小修法：这些 import/常量/helper 各自加 `#[cfg(target_os = "linux")]`。

### P2-7 新增测试的 wall-clock 依赖
- `tests/phase1_lifecycle.rs:343` 固定 `sleep(500ms)`；慢机器上 `is_finished()` 仍 false → Drop 不释放 → 断言失败。
- `lib.rs:548-620` 依赖 20/300/80ms 交错，时序敏感。
- 最小修法：改为 `wait_until` 轮询（上限 10s）并在失败信息带耗时。

### P2-8 `ui_events` 全局单例 + 跨模块 publish → 测试可间歇失败
- `ui_events.rs:24-36` 进程级 `OnceLock`；本模块 `SERIAL` 不外溢。`app_state.rs:168` 新增全局广播后，`app_state.rs:221-232` 与 `compat/webui.rs:585-599` 都会向总线插消息；`ui_events.rs:50-60` 的 `try_recv()` 精确断言可能收到别的 kind。
- 最小修法：测试改为"循环 try_recv 直到目标事件或超时"。

### P2-9 `git diff --check` exit=2
- `ui_events.rs:79` 末尾多余空行。删掉即可回到 exit=0（P1-05 基线为 0）。

## 4. 打假 3 问

1. **写死常量/样例数据顶替真实数据？** 无。`status_snapshot`（`webui.rs:268-275`）读真实 `AppState` 缓存并合并 `current_network_status()`；`apply_network`（`webui.rs:191-203`）与 `NetworkStatus` 12 字段一一对应，无遗漏。`apply_status_cache_config`（`webui.rs:309-478`）逐字段取 cfg 真值。
2. **只改内存假状态？** 缓存真实（`app_state.rs:129-151` 写 `RwLock`），真实调用点 `runtime.rs:236`、`plugins/bilibili.rs:583,686`、`runtime.rs:1669`（`bilistream`=`crate` 别名，`runtime.rs:2`）。`ui_events::publish` 真实 `broadcast::send`（`ui_events.rs:30-32`）。唯一"假"的是 room：只实现写函数、无生产入口（P1-1）。
3. **"已实现"的 path:line 在核心路径上？** `refresh_status_cache_config_from` 不在（P1-1）。`status_snapshot`/`wait_status_refresh_notified` 也无生产调用者，但 3.3.2 只要求"为 P2-03 提供原语"，不计缺陷。`cleanup_pending` 拒启在 `lib.rs:214` 核心路径上，但置位时机不覆盖等待窗口（P1-3）。

## 5. 条件模式

- **决策一致性：触发。** 新增公共枚举、改 `stop_monitor_loop` 返回类型、换 `StatusData` 缓存归属、新增总线。核对：枚举名/变体与 3.1 完全一致；cli 无调用点 → 不破坏外部；`webui::events` 改为 `pub use crate::ui_events::*` 符合 3.4。偏离两处：`app_state` 双发（P2-1）、`cleanup_pending` 置位时机（P1-2）。
- **证据真实性：触发。** 任务书要求对照上游 `bilistream@9fcf7cf`。本审查按纪律（不触网、不访问任务书外目录）**未拉上游源码**，故"字段/serde 与上游一致""配置映射等价"两条**未核**，仅按本仓库自洽性核对。

## 6. 新增测试评估（14 个，3.5 的 7 项全覆盖）

有效：`lib.rs:517`、`:532`（NotRunning/Stopped/TimedOut/CleanupPending 真实）、`:591`（epoch 不串代，但漏检 P1-3）、`tests:317`、`tests:331`（`storage::init` 同路径返回同一 Arc clone，weak 断言成立）、`tests:365`（`save_config` 刷新 revision，`config_is_current` 为真，函数真执行）、`ffmpeg.rs:4788`（持锁调 `ProcessSupervisor::spawn`，只读 `fencing` 不重入 `process` 锁，**无死锁**）、`webui.rs:528/560/583/601`、`ui_events.rs:49/62/69`。
弱点：`:591` 与 `tests:343` 时序敏感；`ui_events` 精确断言受跨模块 publish 干扰；`AlreadyRunning` 零覆盖。

## 7. 未核项

1. 上游 `src/webui/state.rs` / `src/app_state.rs` 未拉取，字段映射与门控是否等价未核。
2. 未跑任何 `cargo`（只读审查）：0 warning、5 次复测、冻结命令由放行者执行。
3. 真实联网转播、Windows/macOS 交叉编译未验证（P2-6 为静态推断）。
4. room 实际取值未实测，结论来自调用图静态推导。

## 8. 结论

**VERDICT: BLOCK** — P0=0；P1=3（规格轴：room 未闭合、cleanup_pending 置位语义；标准轴：旧线程误杀新推流、永久 CleanupPending）；P2=9（不阻塞）。P1-2 与 P1-3/P1-4 是同一段代码两面，一条修法可一并闭合。

未做：未跑编译/测试，未核上游源码。风险：P1-3/P1-4 修好后仍需放行者用真实 `spawn↔stop` 交错复测；P2-6 只在交叉目标暴露。