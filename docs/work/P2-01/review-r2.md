VERDICT: BLOCK

# P2-01 r2 独立审查（审查者 / 只读，本轮不跑任何 cargo）

## 0. 受审版本与指纹

| 项 | 值 |
|---|---|
| HEAD（r2） | `e3d9ff21954a78be1ded9f9e15c86a559a1e61a6` |
| 父提交 | `bb0be5696cd9bb6de6d8462ffca255b4c639d705`（= r1；父链 `574db234 → bb0be56 → e3d9ff2`，`git log bb0be56..HEAD` 仅 1 个提交，未 amend/rebase） |
| BASE | `574db234c41f341301f4297125ebe18394bcc3de` |
| 审前 `git diff BASE..HEAD \| sha256sum` | `f82727a27a1cb4224f6556db03637af6af623a9a8a41b46d1ff74fa4901fffe0` |
| 审后同命令 | `f82727a27a1cb4224f6556db03637af6af623a9a8a41b46d1ff74fa4901fffe0`（一致） |
| 审前/审后 `git status --porcelain` | 空 / 空 |
| `git diff --check BASE..HEAD` | 自跑 exit=0（r1 的 P2-9 已闭合） |
| diff 规模 | 7 文件 +986 / −61；r2 单独 6 文件 +293 / −85 |
| 分支 | `review/P2-01-r2-readonly`（detach 到 HEAD，worktree 零产物） |

无漂移，`review_voided(drift)` 不适用。diff 与建造者摘要绑定同一 SHA `e3d9ff21`，无 `sha_mismatch`。
**但本次材料只有 verify 摘要表，没有原始命令行日志**；按纪律视为未提供证据，最终验收由放行者自跑。

## 1. 白名单与红线（全部自跑）

| 检查项 | 结果 | 证据 |
|---|---|---|
| 改动 100% 命中 `crates/biliup-relay/src/**`、`tests/**` | 通过 | `git diff --name-status` 7 文件，无越界 |
| `Cargo.lock` / 根与 crate `Cargo.toml` / `biliup-cli` / `app` / `tauri-app` | 零改动 | 同上 |
| 零 `textwrap` / `winapi` / `windows-sys` / `#[ignore]` | 通过 | `rg` 无命中 |
| `lib.rs` 无 crate 级 `#![]` | 通过 | `rg '^#!\[' crates/biliup-relay/src/lib.rs` 无输出 |
| 其它模块首行 `#![allow(dead_code)]` | 均为 BASE 既有 | `git show 574db234:.../ffmpeg.rs\|app_state.rs` 首行已存在 |
| `git diff --check BASE..HEAD` | exit=0 | 自跑 |

## 2. 规格轴

### 2.1 r1 P1 逐条核销

**P1-1（room 生产路径恒 0）：闭合。**
- 新增 `runtime.rs:1664-1672 new_bili_status`：`room: cfg.bililive.room.into()`（`room: i32 → i64`，无截断）、`enable_danmaku_command` 同源。
- 每轮 pass `runtime.rs:2880` 用它起手，`apply_live_status` 只写 is_live/title/area/online/live_start_ts，**不触碰 room**（`webui.rs:167-182`）。
- 唯一落盘点 `runtime.rs:1681 publish_webui_status → update_status_cache(StatusData{bilibili: bili_status,..})`，全 src 仅此一处 `BiliStatus{` 字面量，不存在第二个写者把 room 盖回 0。
- 单测 `runtime.rs:5612`：room=4321、title 为空。r1 的因果链已断。

**P1-2 / P1-3（停机等待窗口漏放新代、旧线程误杀新推流）：闭合。**
- `lib.rs:288-296`：`monitor.take()` 与 `inner.cleanup_pending.store(true)` 在同一把 `self.inner` 锁内完成；`spawn_monitor_loop_with` 在 `lib.rs:213-217` 用同一把锁读该标志 → 等待窗口内不可能放行新代。
- 旧线程终态 `lib.rs:258-259` 先 `cleaned=true` 后 `pending=false`，且 `graceful_shutdown()` 在置位之前执行完 → 一旦 `pending` 被撤销，全局停机已结束，不存在“旧清理杀新推流”。
- 新用例 `lib.rs:670-724`：等待期间轮询 `spawn` 必得 `CleanupPending`，放行后 `Stopped`；再起 epoch=2 并直接调 `release_engine_ownership(&mut inner,1)` 验证旧代不清新代。

**P1-4（超时置位与线程复位非原子 → 永久 CleanupPending）：主路径闭合，但早退分支未闭合（见 3.1 的 P1）。**
- 交错枚举（stop 的 s1=store pending true、s2=load cleaned；线程正常终态 t1=store cleaned true、t2=store pending false，t1<t2）：
  - `s2=true` → stop 在 `lib.rs:317` 复位 pending → 终态 false；
  - `s2=false` → 则 t1>s2>s1，故 t2>s1，线程的 t2 落在 stop 置位之后 → 终态 false。
  两种收敛，外加 stop future 在 await 中途被 drop/cancel 时 pending 由线程 t2 收敛。**正常终态块（258-259）已闭合。**
- 但 `lib.rs:237-243` 的“运行时创建失败”早退分支顺序仍是 `pending=false → cleaned=true`，与上述证明前提相反，见 P1。

### 2.2 3.5 测试清单（7 项）逐条落点
1. epoch 防护：`lib.rs:404-409`（纯逻辑）+ `715-723`（真实代际隔离）。真实“旧 stop 与新 spawn 并发”已被 pending 占位消掉，属设计使然。
2. TimedOut + CleanupPending + 复位后可重启：`lib.rs:636-666`（50ms 超时、门控线程，非固定 sleep）。
3. 三态：`lib.rs:607-666`（NotRunning / Stopped / TimedOut）。
4. Drop 释放：`lib.rs:734-...`（自然结束后直接 drop、weak 断言、同目录重开）+ 集成 `tests/phase1_lifecycle.rs:338-369`。
5. P2-F 重复登记：`plugins/ffmpeg.rs:916-943`（同临界区判重 + spawn + 写 guard）+ 用例 `4791-4813`（第二次 `AlreadyExists`、首进程仍在、结束 `stop_ffmpeg()` 清理）。
6. StatusData / apply_network / refresh：`webui.rs:529-608`（12 字段逐一对齐 `NetworkStatus`；缓存真实读写；snapshot 合并实时网络）。
7. ui_events：`ui_events.rs:45-58 publish/subscribe`，`69-101` 用例（`recv_until` 过滤其它事件与 `Lagged`；无订阅者静默不 panic）。

### 2.3 规格轴 P2
- **P2-1 niconico 门控仍与运行态不一致**：`compat/webui.rs:431` 只看 `niconico_configured`；`runtime.rs:1723` 是 `enable_monitor && niconico_configured`。`enable_monitor=false` 且已配置时，配置刷新写 `Some`、下一轮 pass 写 `None`，卡片抖动。r1 的 P2-2 只修了 YT/TW。修法：`if cfg.niconico.enable_monitor && crate::plugins::niconico_configured(&cfg.niconico)`。
- **P2-2 app_state 双发仍保留**：`app_state.rs:168` 新增 `crate::ui_events::publish(kind)`，不在 3.4 清单里，且使同一变更同时进两条总线。修法：删掉该行，或注释声明唯一权威总线。

## 3. 标准轴

### 3.1 P1（阻塞）监控线程“运行时创建失败”早退分支的终态写入顺序反了，仍可永久 CleanupPending

证据（自读源码，`crates/biliup-relay/src/lib.rs`）：

```
237  Err(error) => {
238      tracing::error!("监控循环运行时创建失败：{error}");
240      // 引擎从未启动，直接标记清理完成，避免宿主重复停机。
241      thread_pending.store(false, Ordering::SeqCst);
242      thread_cleaned.store(true, Ordering::SeqCst);
243      return;
...
258  thread_cleaned.store(true, Ordering::SeqCst);   // 正常终态：先 cleaned
259  thread_pending.store(false, Ordering::SeqCst);  // 再 pending
```

因果链（`t1=241`、`t2=242`；`s1=lib.rs:294`、`s2=lib.rs:312`）：
1. 线程被调度到 t1 后、t2 前挂起（抢占窗口可远大于纳秒）。
2. stop 拿到锁：take()+s1 —— pending 置 true（与线程同一个 Arc，已核对 spawn 时 `inner.cleanup_pending = cleanup_pending`）。
3. stop 等待超时 → s2 读到 `cleaned=false` → `lib.rs:314` 返回 `TimedOut`，保留占位。
4. 线程恢复，只执行 t2，返回，**不再写 pending**。
5. 终态：`pending=true` 永久，`cleaned=true`，`monitor=None`，`engine_owned=true`。
   - `spawn_monitor_loop_with` 永远在 `lib.rs:214-217` 返回 `CleanupPending`；
   - `shutdown()` 走 `NotRunning`，只清 `engine_owned`（`346-348`），**不清 pending**（唯一清点是 317 或线程 241/259）；
   - `Drop` 在 `lib.rs:374-380` 命中 `!cleanup_done` 直接 return → 全局存储句柄也不释放。

触发条件：`Builder::new_current_thread().enable_all().build()` 返回 Err（该分支存在的理由），叠加 stop 定时器正好落在 t1/t2 之间。概率极低，但后果是实例级不可恢复，且正是本卡要闭合的同一不变量（建造者声明“任意交错都收敛”，此分支不成立）。

最小修法（一行换序，或抽成两处共用的 helper 防再漂移）：
```rust
thread_cleaned.store(true, Ordering::SeqCst);
thread_pending.store(false, Ordering::SeqCst);
```

### 3.2 P2（不阻塞）

- **P2-3 监控线程 panic 时占位永不撤销（建造者请裁定项）**：裁定为 P2。理由：panic 意味着 `stop_danmaku/graceful_shutdown` 确实没跑，保守拒启语义上说得通，且 3.1 的 P2-A~F 未要求 panic 兜底；但实例同样永久不可恢复，建议顺手把 stop 侧改成“join 已返回（含 JoinError）即撤销占位并释放本代所有权”，或包 `catch_unwind`。
- **P2-4 `AlreadyRunning` 断言有竞态**：`lib.rs:624-630` 第一次 `spawn(|| async {})` 的任务可能在线程池里抢先跑完并置 `cleaned`，第二次 spawn 就会返回 `Started` 而非 `AlreadyRunning`。修法：改用 `gated_monitor()` 并等 `monitor_started` 后再断言（同文件已有该 helper）。
- **P2-5 shutdown 兜底与并发 spawn 的残余窗口**：`lib.rs:328-355`，`NotRunning` 用 `engine_owned_epoch`（= 上一代），在 `stop_danmaku/graceful_shutdown` 的 await 期间若 pending 已被旧线程撤销，新 spawn 可成功，随后这次全局 `graceful_shutdown` 会杀掉新代推流；epoch 校验（`346`）只防清所有权，不防误杀。单线程顺序调用下不可达，P2-03 接并发 API 前建议用单飞锁串行化 start/spawn/stop/shutdown。
- **P2-6 Drop 在“仍在收尾”时跳过 `storage::shutdown()` 后无人补**：`lib.rs:374-380`。规格 3.1 P2-A 明确允许跳过，仅记录：drop 之后没有第二次机会，全局 Store 句柄会活到进程退出。建议注释点明或由调用方保证先 shutdown。
- **P2-7 `Monitor::is_finished()` 把 `task.is_finished()` 当作“清理已完成”**：`lib.rs:102-106`，panic 时也返回 true，`spawn`/Drop 因此把“清理没跑”当“跑完”。与 P2-3 同一类，修 P2-3 时一并收紧。

## 4. 打假 3 问

1. **写死常量/样例数据顶替真实数据？** 无。room 来自 `cfg.bililive.room`；`status_snapshot`（`webui.rs:268-275`）读真实缓存并合并 `current_network_status()`；`apply_network`（`191-203`）与 `NetworkStatus` 12 字段一一对应；`apply_status_cache_config` 逐字段取 cfg 真值。测试 fixture 只在测试里。
2. **只改内存假状态？** 否。缓存写入 `AppState` 的 `RwLock`（`app_state.rs:129-151`），生产写点 `runtime.rs:236/1681`；`ui_events::publish` 是真 `broadcast::send`（`ui_events.rs:36-38`）；停机占位、spawn 拒绝、Drop 释放都走真实字段。
3. **声称“已实现/已测试”的 path:line 是否在核心路径？** 除 3.1 的早退分支外，均为核心路径：room（`1664 → 2880 → 1681`）、占位（`290-294`，被 `213-217` 读取）、Drop（`369-381`）、P2-F 判重（`916-943`，被集成测试 `146` 调用）。

## 5. 条件模式

- **决策一致性：触发。** 本卡改公开枚举、`stop_monitor_loop` 返回类型、缓存归属与新增总线。核对：枚举名/变体与 3.1 P2-C/P2-D 完全一致；`stop_monitor_loop` 签名未再变；`webui::events` 为薄导出（`compat/webui.rs:69-72`）；cli 无调用点，无外部破坏。偏离：app_state 双发（P2-2）、Drop 用 `is_finished()` 替代严格 `cleaned`（P2-7，仅在 panic 时不等价）。
- **证据真实性：触发。** 任务书要求对照上游 `bilistream@9fcf7cf`。本轮按纪律**未触网、未拉上游源码**，故“字段/serde 与上游一致”“配置映射等价”两条仍**未核**（承接 r1 同项）。

## 6. r2 新增变动专项裁定

- **`FFMPEG_TEST_GUARD`（`plugins/ffmpeg.rs:3282-3284`，`#[cfg(test)] pub(crate)`）**：可接受。
  - 无死锁：加锁顺序唯一 —— relay 测试 `ENGINE_SERIAL → TEST_STORE_LOCK → FFMPEG_TEST_GUARD`（`lib.rs:610-614` 等），ffmpeg 测试只取 `FFMPEG_TEST_GUARD`（`4336/4686/4701`）；relay 测试持锁期间监控线程只锁 `FFMPEG_SUPERVISOR`（tokio Mutex，`ffmpeg.rs:713` 等），不碰该 guard；ffmpeg 测试不取 `ENGINE_SERIAL/TEST_STORE_LOCK`（`rg` 无命中）→ 无环。
  - 不污染生产：`#[cfg(test)]`，非测试编译不出现；文件在白名单内。代价是 lib 测试内 ffmpeg 与 relay 生命周期用例串行（builder 已声明），可接受。
  - 唯一提醒（P2，不阻塞）：这是测试设施新增全局符号，若人类要求零新增，可迁到独立 integration 文件，但会失去对私有 `inner` 的代际断言。
- **监控线程 panic 未兜底**：见 P2-3，裁定 **P2**，不构成本轮 P1。

## 7. 未核项

1. 未跑任何 `cargo`（只读审查）：0 error/0 warning、522+6、5 次复测、冻结链均由放行者复核；本轮材料无原始日志。
2. 上游 `src/webui/state.rs` / `src/app_state.rs` 未拉取，字段/serde 映射等价性未核。
3. 非 Linux 目标未交叉编译（r1 P2-6 仅为静态核对：`tests/phase1_lifecycle.rs:11-32/56-57` 的 linux-only import/常量/helper 已逐项 `#[cfg]`，`Arc` 用全路径）。
4. 真实联网转播/真实推流未验证（禁触网）。

## 8. 结论

**VERDICT: BLOCK** — P0=0；P1=1（`lib.rs:237-243` 早退分支终态顺序反了，仍可永久 CleanupPending；一行换序即可闭合，主路径已验证正确）；P2=7（不阻塞）。
r1 的 P1-1/P1-2/P1-3 与 P1-4 主路径均已闭合；r1 的 P2-2/3/4/5/6/7/8/9 已闭合或按 P2 降级记录。r2 新增的 `FFMPEG_TEST_GUARD` 无死锁、不越界；panic 兜底裁定为 P2。

---

审查正文已写回 `/home/<user>/.lody/repos/github---yayoinoyume---biliup/docs/work/P2-01/review.md`；r1 原文备份在 `docs/work/P2-01/.backups/review.md.20261124-1508.bak`（sha256 `60d0b715…`）。审前审后 diff 指纹 `f82727a2…` 一致，`git status` 空，`git diff --check` exit=0。

未做：未跑编译/测试，未核上游源码。风险：P1 只在 `build()` 失败分支暴露，主路径不受影响；P2-5 的并发窗口会在 P2-03 接 API 后放大。
