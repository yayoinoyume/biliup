## 状态

r2 返工完成并已提交（新提交，未 amend/rebase）：`e3d9ff21954a78be1ded9f9e15c86a559a1e61a6`（父提交 `bb0be56`）。12 条阻断/顺手项全部闭合，冻结验收链 exit=0，五次复测 5/5 全绿。**未自判 PASS**，等独立验收。

---

# P2-01 建造者报告 r2：Phase 2 底座加固返工

- 分支：`task/phase2/P2-01`；BASE `574db234c41f341301f4297125ebe18394bcc3de`
- r1 提交：`bb0be5696cd9bb6de6d8462ffca255b4c639d705`
- **r2 提交（HEAD）：`e3d9ff21954a78be1ded9f9e15c86a559a1e61a6`**
- 未 push / 未合并 / 未打 tag

## 1. 累计改动（7 文件，全部命中原白名单）

```
 crates/biliup-relay/src/app_state.rs          |   1 +
 crates/biliup-relay/src/compat/webui.rs       | 353 ++++++++++++++++++++--
 crates/biliup-relay/src/lib.rs                | 409 ++++++++++++++++++++++++--
 crates/biliup-relay/src/plugins/ffmpeg.rs     |  49 ++-
 crates/biliup-relay/src/runtime.rs            |  30 +-
 crates/biliup-relay/src/ui_events.rs          | 103 +++++++
 crates/biliup-relay/tests/phase1_lifecycle.rs | 102 ++++++-
 7 files changed, 986 insertions(+), 61 deletions(-)
```

r2 单独：`6 files changed, 293 insertions(+), 85 deletions(-)`。`Cargo.lock` / `Cargo.toml`（根与 crate）/ `biliup-cli` / `app` / `tauri-app` 零改动。

## 2. P1 逐条闭合

### P1-1 `BiliStatus.room` 生产路径恒为 0

- `runtime.rs:1664-1672` 新增 `new_bili_status(cfg)`：`room: cfg.bililive.room.into()` + `enable_danmaku_command`，其余仍从 `Default` 起手。
- `runtime.rs:2880` 每轮构造改为 `let mut bili_status = new_bili_status(&cfg);`，之后照旧 `apply_live_status`。
- 单测 `runtime::tests::status_pass_carries_the_configured_room`（`runtime.rs:5612`）：room=4321 与 danmaku 开关断言，并断言 `title` 仍为空（证明不是被 Default 盖掉）。

### P1-2 / P1-3 / P1-4 停机等待窗口未占位 + 非原子置位

- `lib.rs:287-313` 新增 `stop_monitor_loop_inner(timeout) -> (MonitorStopOutcome, Option<u64>)`：
  - `take()` 与 `cleanup_pending.store(true, SeqCst)` **在同一把 `self.inner` 锁内**完成（`lib.rs:292-299`）——释放锁前已占位，等待窗口内 `spawn` 一律 `CleanupPending`，旧线程收尾的 `graceful_shutdown()` 不可能误杀新代推流。
  - 等待返回后若 `cleaned == true`：当前调用复位 `cleanup_pending=false` 并 `release_engine_ownership(epoch)`，返回 `Stopped`。
  - 若 `cleaned == false`：保留占位、返回 `TimedOut`，由旧线程终态复位。
- `lib.rs:258-259` 线程终态改为**先 `cleaned=true`、后 `pending=false`**。停机侧在占位后总会复查 `cleaned`，因此所有交错都收敛到“占位已撤销”，不存在永久 `CleanupPending`：
  - stop 写 pending → 线程 cleaned → 线程 pending=false → stop 读到 cleaned=true → 复位（幂等）；
  - stop 写 pending → 读 cleaned=false → 返回 TimedOut → 线程完成后复位。
- 公开签名不变：`stop_monitor_loop()`（`lib.rs:275`）、`stop_monitor_loop_with_timeout()`（`lib.rs:281`）。
- 测试重写（`lib.rs:670` `a_running_stop_rejects_a_new_monitor_until_the_thread_finishes`）：
  - **等待期间拒启**：旧代阻塞在 mpsc 门控，`stop` 正在等待（10s 未超时）时并发轮询 `spawn` 必须返回 `CleanupPending`；放行后返回 `Stopped`。
  - **代际隔离**：旧代收尾后启动新代 `epoch=2`，直接调用 `release_engine_ownership(&mut inner, 1)`，断言 `engine_owned == true` 且 `engine_owned_epoch == Some(2)`。
  - r1 里“等待期间断言 Started”的用例已删除（它掩盖了 P1-3）。
- 纯逻辑单测 `releasing_engine_ownership_is_scoped_to_its_own_epoch` 保留。

## 3. P2 逐条闭合

| 项 | 落点 |
|---|---|
| P2-2 平台门控一致 | `compat/webui.rs:477` `platform_monitored(enable_monitor, channel_id) = enable_monitor && !channel_id.is_empty()`，YouTube/Twitch 同改；单测新增“关闭监控后 `status.youtube.is_none()`” |
| P2-3 AlreadyRunning | `lib.rs:607` 三态测试：`Started` 后立刻再 `spawn` → `AlreadyRunning` |
| P2-4 shutdown epoch 校验 | `lib.rs:328-355`：`TimedOut` 用本次代次、`NotRunning` 用 `engine_owned_epoch`；仅 `engine_owned && engine_owned_epoch == Some(epoch)` 才补跑并复位；`Stopped` 不兜底 |
| P2-5 Drop 边界 | `lib.rs:374` `cleanup_done = !pending && monitor.as_ref().is_none_or(|m| m.is_finished())`，注释说明 stop 超时后线程已收尾即可释放 |
| P2-6 非 Linux 0 warning | `phase1_lifecycle.rs:11-29` 的 `Future`/`Path`/`Arc,Mutex`/`Duration,Instant`/`local_publisher_running`/`plugins::priority::*` 逐项加 `#[cfg(target_os = "linux")]`；`CHANNEL_ID`、`prefetched()` 同加；`Path` 改 `data_dir.exists()` 后不再导入 |
| P2-7 去固定 sleep | 集成 drop 用例改为 `stop_monitor_loop()`（内部等线程收尾）再 drop，删 500ms；`lib.rs` 的 400/300/80ms 固定 sleep 全换 mpsc 门控，等待改 `wait_until` 轮询（5ms 间隔、10s 上限、超时报实际耗时） |
| P2-8 ui_events 抗干扰 | `ui_events.rs:51` `recv_until`：循环 `try_recv` 过滤目标事件，跳过其它事件与 `Lagged`，1s 上限 |
| P2-9 diff --check | 删 `ui_events.rs` EOF 空行，`git diff --check BASE..HEAD` = 0 |

**额外必要的测试隔离（需审查确认）**：引擎是进程级单例，`lib.rs` 生命周期测试经监控线程调 `runtime::graceful_shutdown()`，会清空 ffmpeg 全局 supervisor，与 `ffmpeg::tests` 并发互踩（r2 首跑就出现 16 个 ffmpeg 测试连锁 `PoisonError`）。
- `plugins/ffmpeg.rs:3284` 新增 `#[cfg(test)] pub(crate) static FFMPEG_TEST_GUARD`，替换 tests 内部 `FFMPEG_COUNTER_TEST_LOCK`（3 处引用改名）。
- `lib.rs` 3 个监控测试同时持有 `ENGINE_SERIAL` + `TEST_STORE_LOCK` + `FFMPEG_TEST_GUARD`，与 ffmpeg 测试互斥。仅 `#[cfg(test)]`，不影响生产编译产物。

## 4. 验收（提交后 HEAD=`e3d9ff21`）

```
S1=0  ok. 522 passed; 0 failed; 0 ignored   (biliup-relay lib)
S1=0  ok.   6 passed; 0 failed; 0 ignored   (phase1_lifecycle)
S2=0  ok.   1 passed / 0 failed             (relay_foundation)
S3=0  ok.   1 passed / 0 failed             (serve_on_listener)
S4=0  ok.  12 passed / 0 failed             (permissions)
S5=0  cargo check --locked --workspace --all-targets
S6=0  libsqlite3-sys 恰好 1 次
S7=0  无 native-tls / openssl-sys
冻结链整体 exit=0（122s，含 workspace 重编）
```

附加核验：

```
cargo check --locked -p biliup-relay --all-targets   -> 0 error / 0 warning
git diff --check 574db234..HEAD                      -> exit 0
git status --porcelain                               -> 空
git diff --name-only 574db234..HEAD                  -> 7 文件，全部在白名单
```

五次复测（提交后）：

```
RUN1 exit=0 sec=12  ok. 522 / ok. 6 / 0
RUN2 exit=0 sec=11  ok. 522 / ok. 6 / 0
RUN3 exit=0 sec=12  ok. 522 / ok. 6 / 0
RUN4 exit=0 sec=11  ok. 522 / ok. 6 / 0
RUN5 exit=0 sec=11  ok. 522 / ok. 6 / 0
```

复测后：`pgrep -x sleep` 无输出、僵尸进程 0、`git status` 空。

## 5. run.json（attempt: 2）

```json
{
  "task": "P2-01",
  "role": "builder",
  "attempt": 2,
  "round": "r2 / 返工 r1 审查 BLOCK",
  "started_at": "2026-11-24T14:10:00+08:00",
  "finished_at": "2026-11-24T14:36:32+08:00",
  "branch": "task/phase2/P2-01",
  "base_sha": "574db234c41f341301f4297125ebe18394bcc3de",
  "previous_head_sha": "bb0be5696cd9bb6de6d8462ffca255b4c639d705",
  "head_sha": "e3d9ff21954a78be1ded9f9e15c86a559a1e61a6",
  "commit_message": "返工 r1：闭合停机等待窗口、room 生产路径与平台门控",
  "amend_or_rebase": false,
  "closes": {
    "P1-1": "runtime.rs:1664 new_bili_status 填 room；2880 使用；runtime::tests::status_pass_carries_the_configured_room",
    "P1-2": "lib.rs:287-299 take 与 cleanup_pending.store(true) 同锁完成",
    "P1-3": "lib.rs:258-259 线程终态先 cleaned 后 pending；等待结束复查 cleaned 后复位；测试 a_running_stop_rejects_a_new_monitor_until_the_thread_finishes",
    "P1-4": "同上，任何交错收敛；纯逻辑单测 releasing_engine_ownership_is_scoped_to_its_own_epoch",
    "P2-2": "compat/webui.rs:477 platform_monitored = enable_monitor && !channel_id.is_empty()；单测新增关闭监控断言",
    "P2-3": "lib.rs:607 三态测试新增 AlreadyRunning",
    "P2-4": "lib.rs:328-355 shutdown 按代兜底",
    "P2-5": "lib.rs:374 Drop 改为 !pending && is_none_or(is_finished)",
    "P2-6": "tests/phase1_lifecycle.rs:11-29 linux-only import/常量/helper 全部 cfg",
    "P2-7": "mpsc 门控替代固定 sleep；等待改 wait_until 轮询 5ms/10s 带耗时",
    "P2-8": "ui_events.rs:51 recv_until 过滤目标事件，跳过 Lagged",
    "P2-9": "删 EOF 空行；git diff --check BASE..HEAD = 0"
  },
  "extra_changes": [
    "plugins/ffmpeg.rs:3284 新增 #[cfg(test)] pub(crate) static FFMPEG_TEST_GUARD，替换 tests 内部 FFMPEG_COUNTER_TEST_LOCK（3 处）",
    "lib.rs 的 3 个监控测试同时持有 ENGINE_SERIAL / TEST_STORE_LOCK / FFMPEG_TEST_GUARD，与 ffmpeg 测试互斥（修复 r1 掩盖的偶发 PoisonError 连锁失败）"
  ],
  "commands": [
    {"cmd": "cargo check --locked -p biliup-relay --all-targets", "exit_code": 0, "note": "grep -cE '^(warning|error)' = 0"},
    {"cmd": "cargo test --locked -p biliup-relay", "exit_code": 0, "seconds": 12, "note": "522 passed lib + 6 passed integration, 0 failed, 0 ignored"},
    {"cmd": "cargo test --locked -p biliup-cli --test relay_foundation", "exit_code": 0, "note": "1 passed"},
    {"cmd": "cargo test --locked -p biliup-cli --test serve_on_listener", "exit_code": 0, "note": "1 passed"},
    {"cmd": "cargo test --locked -p biliup-cli --lib permissions", "exit_code": 0, "note": "12 passed"},
    {"cmd": "cargo check --locked --workspace --all-targets", "exit_code": 0, "seconds": 122, "note": "cli 既有 unreachable warning 与本卡无关"},
    {"cmd": "test \"$(rg -c '^name = \"libsqlite3-sys\"$' Cargo.lock)\" = \"1\"", "exit_code": 0},
    {"cmd": "! rg -q '^name = \"(native-tls|openssl-sys)\"$' Cargo.lock", "exit_code": 0},
    {"cmd": "git diff --check 574db234..HEAD", "exit_code": 0},
    {"cmd": "cargo test --locked -p biliup-relay (x5 复测)", "exit_code": 0, "seconds": 57, "note": "5/5 全绿 522+6；无 sleep、无僵尸"}
  ],
  "frozen_command_exit_code": 0,
  "scope_check": {
    "changed_files": [
      "crates/biliup-relay/src/app_state.rs",
      "crates/biliup-relay/src/compat/webui.rs",
      "crates/biliup-relay/src/lib.rs",
      "crates/biliup-relay/src/plugins/ffmpeg.rs",
      "crates/biliup-relay/src/runtime.rs",
      "crates/biliup-relay/src/ui_events.rs",
      "crates/biliup-relay/tests/phase1_lifecycle.rs"
    ],
    "out_of_scope_files": [],
    "cargo_lock_toml_untouched": true,
    "git_status_porcelain": "empty",
    "diff_stat_cumulative": "7 files changed, 986 insertions(+), 61 deletions(-)",
    "diff_stat_r2": "6 files changed, 293 insertions(+), 85 deletions(-)"
  },
  "redlines": {
    "textwrap_or_winapi_or_ignore": "0 hits",
    "crate_level_allow_in_lib_rs": false,
    "network_calls_in_tests": 0,
    "zombie_processes": 0,
    "default_key_dir_delta": 1,
    "default_key_dir_note": "验收链中 relay_foundation 的 key_file=None + set_current_dir(临时目录) 每次新增 1 个；BASE 既有，本卡零改动"
  },
  "unverified": [
    "真实 run_bilistream 联网转播与真实推流",
    "监控线程在置位 cleaned 前 panic 时，cleanup_pending 会永久为 true（极端路径，未加 catch_unwind）",
    "非 Linux 目标编译（仅 Linux 验证，linux-only 测试项已全部加平台门）"
  ],
  "decisions": [
    "停机占位与 take 同锁完成，而不是在 timeout 之后补置：彻底消灭等待窗口",
    "线程终态选择「先 cleaned 后 pending」+ 停机侧复查 cleaned，代替 RAII guard；任意交错收敛且不改 Monitor 生命周期",
    "stop 拆出带代次的内部实现，shutdown 才能按代兜底且不无条件抹除其它代",
    "引擎单例测试共用进程级 std 锁，代价是 ffmpeg 与 relay 生命周期测试串行（各测试本身已串行）"
  ]
}
```

已归档：`/home/<user>/.lody/repos/github---yayoinoyume---biliup/docs/work/P2-01/report-r2.md`、`/home/<user>/.lody/repos/github---yayoinoyume---biliup/.work/runs/P2-01.builder.2.json`。

## 需要你决定

1. **`FFMPEG_TEST_GUARD` 属测试设施改动**（`#[cfg(test)] pub(crate)`，白名单内）：它把 relay 生命周期测试与 ffmpeg 测试串行化，是让 5 次复测稳定的关键；若你希望零新增测试全局符号，我改为把监控测试迁到独立 integration test 文件（代价是失去对私有 `inner` 的代际断言）。
2. **监控线程 panic 路径**未兜底（占位会永真）。是否加 `catch_unwind` 兜底复位，请明确，我没擅自扩行为。
3. **默认密钥目录**本轮仍 +1（52→53），原因同 r1（cli 测试固有，BASE 已有），是否要清或改在验收时设 `BILISTREAM_KEY_FILE`。

风险：真实联网转播/推流未验证；非 Linux 目标未编译。跳过的是 `run_bilistream` 联网路径与 Windows 构建。