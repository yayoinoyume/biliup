# 独立审查报告：P2-02（r3）

- **审查者会话**：`<SESSION_ID>`（`operationId: P2-02-reviewer-r3`，机器 `LAPTOP-PP66IJ89-WSL2`）
- **完成时间**：2026-11-24T14:07:32.569Z
- **受审提交**：`6e0b22037f43591b5efadb1120ae048801ef7a63`（父 `90ac4b6ab2f6e4cf9b4ac9b70d78badb5b7cacd8`，基准 `d281319de5ac010b6586d3fa18a660d642f3e1ab`）
- **裁定**：`VERDICT: NO_BLOCK`（P0=0 / P1=0 / P2=7）

---

## 审查报告：P2-02（r3 独立代码审查）

**结论先行：NO_BLOCK。P0 = 0，P1 = 0，P2 = 7。**

---

### 一、锚点与双指纹核验（审前 / 审后）

| 项目 | 期望 | 审前 | 审后 |
|---|---|---|---|
| `HEAD` | `6e0b22037f43591b5efadb1120ae048801ef7a63` | ✓ 同值 | ✓ 同值 |
| `HEAD^1` | `90ac4b6ab2f6e4cf9b4ac9b70d78badb5b7cacd8` | ✓ | ✓ |
| `merge-base BASE HEAD` | `d281319de5ac010b6586d3fa18a660d642f3e1ab` | ✓ | ✓ |
| 全量 diff sha256 | `95fe745990d639421732b67f045570084db8afd98e78cfb20ff335855dd5d890` | ✓ | ✓ |
| r2→r3 增量 sha256 | `ab68577b9d93f75d348f117bfa9500b9a05089b54983177e994bfc75992ab952` | ✓ | ✓ |
| `git diff --check BASE..HEAD` | exit 0 | ✓ | ✓ |
| `git status --porcelain` | 空 | ✓ | ✓ |
| 白名单 | 全部 `crates/biliup-relay/src/**` | 28 文件全命中 | 同 |
| `Cargo.lock` / `Cargo.toml` | 零改动 | 0 行 | 同 |

未触发 drift，未触发 `review_voided`。检出方式：`git checkout --detach 6e0b2203`；会话分支按平台要求由 `session/ae851f61` 改名为 `review/p2-02-r3`（detach 后不影响受审对象）。本轮未写任何文件。

---

### 二、规格轴

**达成项（逐条核对）**

- `history/**` 全量迁入：0 个 `#[ignore]`（唯一命中在 `fixtures/README.md` 的示例片段里，非代码）。测试静态计数 `90+13+10+5+5+1 = 124`，与任务书一致（`history/tests.rs:14-16,359` 用 `include_str!/include_bytes!` 定位夹具，不改已跟踪文件）。
- `compat/history.rs` 已删（`D`），`lib.rs:9` 为 `pub mod history;`；`compat/cluster.rs:86,91`、`compat/notify.rs:21` 提供单机桩。
- 延后的 15+2 项 cluster/api 测试名在 `history/**` 内 0 命中，未偷渡。
- 生命周期接线：`lib.rs:181` 在 `events::seal()`（`:183`）之前启动；`shutdown` 顺序为 停监控 → `history::shutdown`（`:373`）→ `storage::shutdown`（`:383`），符合 3.3。
- 4 个必增联动测试 + 1 个附加全部真实走 `RelayService → 总线 → 写线程 → SQLite` 并回读断言（`relay_tests.rs:114-354`），非假绿。
- **“start 返回 true 后早退是否需要回滚”**：`lib.rs:181` 到 `:196` 之间没有可失败的 `?` 分支，不存在早退窗口；`spawn` 失败路径（`history/mod.rs:370-393`）已按 `ptr_eq` 清半装句柄并把 receiver 还回。

**结论**：目标、范围、数量口径均达成，无做多、无做偏。

---

### 三、标准轴（P2，均不阻塞）

**P2-1 `shutdown_blocking` 未持 `START_LOCK`，r3 的注释与实际防线不一致**
`history/mod.rs:445-447` 只给 async `shutdown` 加了锁，`shutdown_blocking`（`:485`）没有。注释声称“停机不再插进 `start` 装句柄的窗口”，但 Drop 路径仍可插。
可达性：我按调用图核过——Drop 需 `&mut self`，且只有 `history_owned=true` 的实例才会停，handle 全局唯一，当前**不可达**，故不升 P1。
最小修法：`shutdown_blocking` 开头用 `START_LOCK.try_lock()`，拿不到就返回（把清理留给正在启动的调用者），并记一条 warn。

**P2-2 统计启动失败对调用方静默，Relay 仍报 READY**
`history/mod.rs:264-266`（handle 已存在）、`:121`（ORPHANED）、`:413-431`（封口后注册）三条 `return false` 中，`264` 无任何日志；`lib.rs:191-196` 无论 `history_owned` 真假都置 `ready=true`。结果是 health 显示可用、统计实际停摆。
最小修法：把 `history::shared().status` 的 `state/last_error` 并进 `RelayHealthSnapshot`，或在 `:264` 补一条带原因的 `tracing::error!`。

**P2-3 并发 `start` 会用 `false` 覆盖 `history_owned=true`，引擎无人回收**
`lib.rs:174` 的 `ready` 检查非原子；`lib.rs:194` 是直接赋值。两个并发 `start` 都能过检查，后写者若来自“未拿到所有权”的那次，会把 true 覆盖成 false，引擎从此没有停机者。
最小修法：改为 `inner.history_owned |= history_owned;`（幂等、单行）。

**P2-4 `RelayService::start` 在 `history::start().await` 处不可取消安全**
`lib.rs:181` await 成功装上引擎，但 `inner.history_owned` 要到 `:194` 才写。若该 future 在两者之间被 drop（timeout/select），引擎泄漏且后续 `start` 静默返回 false。
当前调用点（`biliup-cli/src/server/...`）没有超时包裹，故 P2。
最小修法：在 `:181` 之前先置 `inner.history_owned = true`，拿到 `false` 时回滚（配合 P2-3 的 `|=`）。

**P2-5 非 Linux 上“无残留写线程”断言恒真（继承 r2 P2-7，r3 未处理）**
`relay_tests.rs:109-112` 的 `#[cfg(not(target_os = "linux"))] fn writer_threads() -> usize { 0 }` 让 `:183、:197、:206` 三条断言在非 Linux 上必然通过。
最小修法：返回 `Option<usize>`，非 Linux 为 `None`，断言改 `if let Some(n) = ...`。

**P2-6 “全 crate 唯一串行锁”的覆盖声明不完整：会向进程总线发事件的测试未纳入**
`storage/mod.rs:630-672` 的注释说“任何会启动或停机它们的测试都必须先拿这把锁”，实际 13 个持锁点只覆盖 `storage::init/shutdown` 与 `RelayService/history` 起停。但 `events/mod.rs:163-181` 的 `emit_at` 在测试上下文中若无 `TEST_BUS/THREAD_BUS` 会落到**进程级 BUS**，被正在运行的 relay 写线程消费、写进另一个测试的库。当前 `history/tests.rs` 不碰总线、`completion_tests.rs` 用独立 `Bus::new()`、`live_book` 测试只调内部方法，所以本轮断言不受影响；但这条边界一旦被新断言按“整库计数”使用就会复现 flake。
最小修法：给会真实 `emit` 的测试统一套 `with_sync_test_bus`（已在 `events/mod.rs:196` 提供），或在注释里把“锁保护的范围”限定为“启动/停机”，不再声称覆盖总线。

**P2-7 `ORPHANED` 仍单向不可复位（继承 r2 P2-3，r3 未处理）**
`history/mod.rs:121,260-263`：任一次 join 超时后本进程永久拒绝启动，且 r3 把 `shutdown` 也纳入 `START_LOCK` 后，后续 `start` 只会更快地静默返回 false。
最小修法：写线程真正 park 完 rx 后清 `ORPHANED`，或记录 orphan 代次并在其结束后清除；至少把该状态暴露到 health（与 P2-2 合并做）。

---

### 四、条件模式

- **决策一致性：已触发**。核对 r3 是否偏离已定决策（“随机 boot_id + 第二次 start 补发 ProcessStarted”“统一测试串行锁”“生产的 shutdown 顺序”）：三处均一致；`history_owned` 是有意的新决策（建造者报告第六节已声明“只有装上引擎的实例停机”），未发现与之矛盾的实现。**结论：一致，无偏离。**
- **证据真实性：已触发**。输入中的冻结命令 / 5 次复测 / 0 warning 均为建造者日志，我按只读纪律未跑 `cargo`，因此这些**不作为已证实采纳**；本报告所有结论只基于 `git`、`read`、`rg` 的静态证据，并逐条给了 `path:line`。**结论：不把建造者自述当证据，也不据此判 BLOCK。**

**打假 3 问**：① 生产路径读真实 `config/storage/data_dir`，夹具只在测试内 `include_*`，无写死假数据；② `clear` 真 `DELETE` 并回读为 0、`ProcessStarted/SessionStarted` 真进写线程、`ui_events::publish(HISTORY)` 在提交后真发出（测试真订阅）；③ 5 条联动测试全部落在 `RelayService → bus → writer → sqlite` 主链，`path:line` 属实。

---

### 五、未检查 / 仅靠静态审查无法确认

1. 冻结验收命令、5 次连续复测、`touch` 后 0 warning、`>=646 / 0 ignored` 均未运行（放行者职责）。
2. 真实 flake 概率未做压力复测；我对 r1 两处失败只做了**可达性论证**（`resolve`：handle 唯一 + 只有持有者停机 + 两测试同锁），未用运行数据证明。
3. 非 Linux 目标编译、Windows/macOS 线程计数（见 P2-5）。
4. 真实联网 `run_bilistream` 转播、推流、10 秒监控停机超时等待分支。
5. `completion_tests.rs` 13 个断言与上游是否逐字等价，我只核了数量、`Bus::new()` 隔离与 `rusqlite` hooks 特性已存在于 BASE，未逐行 diff 上游原文。
6. `README.md`/docs 是否随本卡同步更新，未核（任务书未要求）。

---

VERDICT: NO_BLOCK
