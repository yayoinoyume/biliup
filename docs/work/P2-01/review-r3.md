**VERDICT: NO_BLOCK** —— 审查完成，P0=0 / P1=0 / P2=7；审前审后 diff 指纹一致（`747d0ac4…`），worktree `git status` 为空。正文已写主项目 `docs/work/P2-01/review-r3.md`（未覆盖 r2 的 `review.md`）。完整正文如下：

---

# P2-01 r3 独立审查（审查者 / 只读，本轮不跑任何 cargo）

## 0. 受审版本与指纹（自跑）

| 项 | 值 |
|---|---|
| HEAD（r3） | `d281319de5ac010b6586d3fa18a660d642f3e1ab` |
| `git rev-parse HEAD^1` | `e3d9ff21954a78be1ded9f9e15c86a559a1e61a6`（= r2，未 amend/rebase） |
| BASE | `574db234c41f341301f4297125ebe18394bcc3de` |
| 审前 `git diff BASE..HEAD \| sha256sum` | `747d0ac447eb28469cbcb0b8b9ab33197e9f3f6f95925e303a59ff0c3acf9cad` |
| 审后同命令 | `747d0ac4…`（一致，且等于任务书期望值） |
| 审前 / 审后 `git status --porcelain` | 空 / 空（worktree 零产物） |
| `git diff --check BASE..HEAD` | 自跑 exit=0 |
| 总 diff 规模 | 7 文件 +1009 / −63 |
| r3 增量 `e3d9ff21..d281319d` | 3 文件 +29 / −8（与建造者声明一致） |
| 分支 | 改名 `review/p2-01-r3` 后 `git checkout --detach d281319d` |

无漂移，`review_voided(drift)` 不适用；diff 与受审 SHA 一致，无 `sha_mismatch`。
**本轮材料没有建造者 verify 的原始命令行日志**，测试是否通过我不据此判定，由放行者自跑。

## 1. 白名单与红线（全部自跑）

| 检查项 | 结果 | 证据 |
|---|---|---|
| 仅 `crates/biliup-relay/src/**`、`tests/**` | 通过 | `git diff --name-only`：app_state.rs / compat/webui.rs / lib.rs / plugins/ffmpeg.rs / runtime.rs / ui_events.rs / tests/phase1_lifecycle.rs |
| `Cargo.lock`、任何 `Cargo.toml`、`biliup-cli`、`app`、`tauri-app` | 零改动 | 同上，无命中 |
| r3 增量新增 `#[ignore]` / crate 级 `#![allow(...)]` / `todo!` / `dbg!` / `println!` | 无 | diff 过滤无输出 |
| `unsafe` 新增 | 无 | 三处改动均为普通调用与注释 |

## 2. 规格轴

**① [P1] 早退分支终态顺序 —— 闭合。** `mark_monitor_cleaned`（`lib.rs:404-407`）先 `cleaned=true` 后 `pending=false`；两处调用都在真实路径：早退 `lib.rs:241`、正常终态 `lib.rs:255`。全文件已无第二处写 `cleaned`（`cleaned.store|pending.store` 仅 405/406）。

**② [P2-1] Niconico 门控 —— 闭合。** `compat/webui.rs:431` 与 `runtime.rs:1723` 逐字同构，`runtime.rs:2731` 同门；三处对齐。`niconico_configured`（`plugins/niconico.rs:188-190`）是纯函数。关闭监控走 `webui.rs:472` 清 `None`，与 YT/TW 一致。核心路径已核：`refresh_status_cache_config_from`（`webui.rs:300-306`）→ `apply_status_cache_config`。

**③ [P2-4] `AlreadyRunning` 竞态 —— 闭合。** `gated_monitor`（`lib.rs:581-596`）先 `started.send` 再阻塞在 `std::sync::mpsc::recv`，`select!` 求值 `monitor()` 时同步进入闭包 → 收到 `started` 后线程必卡在 `recv`，`task.is_finished()` 恒 false → 第二次 spawn 必得 `AlreadyRunning`，与调度速度无关。`monitor_started.await` 失败即 panic，不会挂死。锁序 `ENGINE_SERIAL → TEST_STORE_LOCK → FFMPEG_TEST_GUARD`（`lib.rs:614-621`）与既有用例同序，无新环。

**④ [P2-2 裁定项] `app_state.rs:168-170` 转发 —— 保留可接受，理由属实。** 全 crate `STATUS` 生产点只有 `app_state.rs:136/149`；`ui_events::publish` 调用点全 crate 仅 `app_state.rs:170`。删掉该行 `ui_events` 确实永远收不到 `status`。副作用见 P2-10。

**做多/做少/做偏**：无。29 行全在四项之内；门控与运行态同构，终态抽成共用 helper 符合 r2 建议。

## 3. 标准轴

### 3.1 P1（r2 遗留）已闭合：终态顺序不再漏撤销占位

记号：`t1=cleaned=1`、`t2=pending=0`（`lib.rs:405-406`）；`s1=pending=1`（`lib.rs:290`，与 `take()` 同临界区）、`s4=读 cleaned`（`lib.rs:308`）、`s5=pending=0`（`lib.rs:313`）。`pending` 只有 `s1/s5/t2` 三个写者，`inner.cleanup_pending` 与 `Monitor.cleanup_pending` 同一 `Arc`。

1. `t2 < s1` → `t1 < t2 < s1 < s4`，`s4` 必读 1 → 走 `s5` → 终态 0。
2. `s1 < t2` → 线程最后一次写落在 `s1` 之后 → 终态 0。
3. `s4` 读 0 → 全序上 `t1 > s4 > s1`，而 `t2 > t1` → `t2 > s4`，线程随后复位 → 终态 0。
4. 停机 future 中途被 drop（`s5` 不执行）：同 2/3，由 `t2` 收敛。

唯一残留 `pending=1` 的路径是线程 panic 跳过 `t1/t2`（P2-3，r2 已裁定 P2，本轮不升 P1）。**P0=0，P1=0。**

### 3.2 P2（不阻塞，共 7 条）

- **P2-3（承接 r2）panic 时占位永不撤销**：`stop_danmaku/graceful_shutdown` 或 `monitor()` panic 使 `lib.rs:255` 不执行 → `cleaned` 永假 → `lib.rs:308` 读 0 → `TimedOut` 保留 pending=1，并连带 `Drop`（`lib.rs:369-376`）跳过 `storage::shutdown()`。全 crate 无 `catch_unwind`。修法：`catch_unwind(AssertUnwindSafe(..))` 后无论如何执行 `mark_monitor_cleaned`，或用 Drop guard。
- **P2-5（承接 r2）`shutdown` 兜底与并发 spawn 的误杀窗口**：`lib.rs:324-355` 未改；`NotRunning` 用上一代 epoch 兜底，`graceful_shutdown` 的 await 期间新代可 spawn。
- **P2-6（承接 r2）Drop 在收尾中跳过 `storage::shutdown()` 后无人补**：`lib.rs:369-381`。
- **P2-7（承接 r2）`is_finished()` 把 `task.is_finished()` 当清理完成**：`lib.rs:107-111`，panic 时误判。
- **P2-8（新增）Niconico 回归断言单边**：`webui.rs:592-598` 只断言 `is_none()`；fixture `Niconico::default()`（`test_support.rs:81`）本身 `enable_monitor=false`、`channel_id` 空，三次 apply 全程 `niconico` 从未 `Some`（`grep niconico.is_some` 无命中）。把 `webui.rs:431` 整段改成“永不写卡片”，该断言仍绿。修法：先置 `enable_monitor=true` + channel_id，apply 后断言 `is_some()`，再翻 false 断言 `is_none()`。
- **P2-9（新增，措辞）**`mark_monitor_cleaned` 文档称“监控线程的唯一终态”，但 panic 路径不经过它（`lib.rs:400-403` vs `245-256`）。
- **P2-10（新增，副作用）**`AppState::publish` 转发让任意 `AppState::new()` 实例也写全局 `ui_events`，与 `distinct_app_states_do_not_share_event_bus`（`app_state.rs:222`）的隔离语义不完全一致；生产只有一个实例，影响低。

## 4. 打假 3 问

1. 写死常量顶替真实数据？无——门控读 `cfg.niconico` 真值，终态写真实 `Arc<AtomicBool>`，fixture 只在 `#[cfg(test)]`。
2. 只改内存假状态？r3 本身只动状态机与缓存字段，符合任务性质。
3. 声称的 `path:line` 是否在核心路径？是：`lib.rs:241/255`（唯一建线程处）、`webui.rs:431`（唯一写入口）、`app_state.rs:170`（STATUS 唯一生产链）。唯一名不副实的是 P2-8 的断言强度，不是实现落点。

## 5. 条件模式

- **决策一致性：触发。** 改公开枚举、停机返回语义、缓存归属、新增总线。核对：r3 只改实现不改接口；`ui_events` 仍是薄模块；`app_state` 双发按 r2 裁定落实（P2-10 只记副作用）。未发现偏离。
- **证据真实性：未触发。** r3 结论全部落在仓库内源码，无外部来源。上游 `bilistream@9fcf7cf` 字段等价性仍**未核**（禁触网）。

## 6. 未核项

1. 未跑任何 `cargo`（本轮硬纪律）：编译、单测、0 warning、冻结链、复测全部由放行者自跑；本轮无建造者原始日志。
2. 上游字段/serde 映射等价性未核（禁触网）。
3. 真实联网转播/真实推流未验证（禁触网）。
4. P2-3 为静态推理，未构造用例复现。

## 7. 结论

**VERDICT: NO_BLOCK** — P0=0，P1=0，P2=7（P2-3/5/6/7 承接 r2；P2-8/9/10 本轮新记）。r2 唯一阻塞 P1 已彻底闭合，两处调用点同序不可再漂移；P2-1 三处门控对齐；P2-4 竞态消除且锁序一致；P2-2 保留理由属实。

---

**需要你们处理的事项：**

1. 放行者：跑最终验收（编译、单测、0 warning、冻结链），我只做只读静态审查。
2. 编排者：`docs/work/P2-01/review-r3.md` 已写好；r2 的 `review.md` 我未覆盖（任务书说由你归档为 `review-r3.md`，故没有按角色默认路径改写 `review.md`）。
3. 人类决定：P2-3（panic 兜底）是否本轮补 `catch_unwind`，还是继续延后到 P2-03 接线前。
4. 建议顺手修（不阻塞）：P2-8 补齐 `is_some()` 正断言。

可能改变判断的：我没跑任何 cargo，测试真实性只有放行者的运行日志能证；P2-3 的 panic 路径我只做了静态推理，没复现。