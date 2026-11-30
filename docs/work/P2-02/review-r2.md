# 独立审查报告：P2-02（r2）

- **审查者会话**：`<SESSION_ID>`（`operationId: P2-02-reviewer-r2`，机器 `LAPTOP-PP66IJ89-WSL2`）
- **完成时间**：`2026-11-24T10:54:40.190Z`
- **受审提交**：`90ac4b6ab2f6e4cf9b4ac9b70d78badb5b7cacd8`（父 `c672d073e364e4cd233aa5708b8ca7fc7d4724e7`，基准 `d281319de5ac010b6586d3fa18a660d642f3e1ab`）
- **diff 指纹**：`88c381b78623df17c94266bea960798eda90214ceb239ec2ba7a8b98b704fd5e`
- **裁决**：`VERDICT: NO_BLOCK`（P0=0 / P1=0 / P2=7）

---

## 结论

**NO_BLOCK**。P0 = 0，P1 = 0，P2 = 7 条（均不阻塞）。r2 对 P1-1 的闭合成立：第二次 `start` 确实补发了 `ProcessStarted`，随机 `boot_id` 与上游 `writer.rs` 的 `eid/UNIQUE` 约束相容。

## 受审一致性（审前/审后）

| 项目 | 结果 |
|---|---|
| HEAD | `90ac4b6ab2f6e4cf9b4ac9b70d78badb5b7cacd8` |
| HEAD^1 / BASE | `c672d073e364e4cd233aa5708b8ca7fc7d4724e7` / `d281319de5ac010b6586d3fa18a660d642f3e1ab` |
| merge-base | `d281319de5ac010b6586d3fa18a660d642f3e1ab` |
| diff 指纹（审前/审后） | `88c381b78623df17c94266bea960798eda90214ceb239ec2ba7a8b98b704fd5e` / 同值 |
| `git status --porcelain` | 空 |
| `git diff --check` | exit 0 |
| 规模 | 24 files, +11650/-499；r2 增量 6 files, +288/-65 |

未触发 `review_voided(drift)`。范围 24 文件全部落在 `crates/biliup-relay/src/**` 白名单；`Cargo.lock` / `Cargo.toml` 0 改动（`rusqlite` 的 `hooks` 特性在 BASE 已存在）；源码无新增 `#[ignore]`、无 crate 级 `#![allow]`、无 `todo!/dbg!/println!` 新增。

## 规格轴

- **P1-1 已闭合**：`lib.rs:178-185` 在 `events::seal()` 返回 `false` 时补发 `ProcessStarted`；首次 `seal()` 返回 `true`，不会重复。补发点在 `history::start().await` 之后，writer 已安装、receiver 已由写线程持有。
- **随机 `boot_id` 方案成立**：`sessions.eid UNIQUE`（`schema.rs:36,44`）+ writer 的 `node:boot:counter`（`writer.rs:96`）决定复用 `boot_id` 会导致第二批事务回滚；每次 start 随机新 id、`crash_sweep` 只关闭“其他 boot”的未结束行（`writer.rs:869-877`），语义正确。
- **多 boot 查询无歧义**：`max(last_seen_at)/min(started_at) FROM boots`（`query.rs:1863,2217`）只看汇总，不 JOIN 单一 boot；会话归属按 `node+boot_id+seq` 查找，不跨行串。
- **测试覆盖**：`relay_tests.rs` 5 个用例真实走 `RelayService::start → 总线 → writer → SQLite`；`two_data_directories...` 新增 `assert_boot_rows` 正是 r1 P1-1 的回归断言；同目录重启用例额外验证 `last_seen` 推进。
- **未做多/做偏**：r2 只改 lifecycle、测试夹具清理与断言，没有偷渡 P2-03/Phase 5 代码；延后的 17+3 项测试名在 history/tests 中确认不存在。静态计数：迁移原生测试 90+13+10+5+5+1 = 124，relay 联动 5 个，与任务书口径一致。

## 标准轴（P2）

**P2-1（并发窗口，最值得修）** `history/mod.rs:835-848`
`SessionStarted` 在 `:835` 已入队，`ACTIVE_GUARDS.fetch_add` 却在 `:848`。若 `clear` 恰在两者之间被 writer 处理，`relay_in_progress()`（`:619`）读到两半均为 0，`clear_rows`（`:632/:636`）先 flush 提交该会话、再全表删除，随后 guard 才发布 seq——该场次的统计行已被删掉。
最小修法：把 `fetch_add` 移到 `emit(SessionStarted)` 之前；最好用一个小 RAII 计数守卫包住整个构造过程，顺带覆盖 `:857` 的 `tokio::spawn` panic 泄漏（在非 runtime 上下文调用时计数会永久 +1，直到下一次 shutdown 才复位）。

**P2-2（Drop flush 静默失败）** `history/mod.rs:491-493`
`Ok(_) => break` 吞掉了 `flush_queued` 返回的 `false`（写失败或 dropped>0），Drop 路径只对“超时”告警。
最小修法：`Ok(ok) => { if !ok { tracing::warn!(...); } break; }`。

**P2-3（ORPHANED 单向不可复位）** `history/mod.rs:121,260,468,516`
正常停机/重启不会误置；但任一次 join 超过 5s/2s 就永久置位，后续 `start` 在 `:260` 直接返回，Relay 仍报 ready，统计静默停摆；同一测试二进制里还会串到后续用例。
最小修法：写线程真正退出并 park 完 rx 后清掉 `ORPHANED`，或记录 orphan 线程代次并在其结束后清除；至少把该状态反映到 health/status。

**P2-4（写线程早死后 handle 残留）** `history/mod.rs:361-364,658-662`
writer panic（`catch_unwind` 的 `Err`）或 writer runtime 构建失败时，线程已退出，但 `HANDLE` 仍 `Some`、`ACTIVE` 仍 `true`；下一次 `start` 在 `:262` 早退，事件静默丢弃，`clear` 超时。
最小修法：这两条错误路径也按 spawn 失败路径清理 handle（`ptr_eq`）并 `ACTIVE=false`；panic 路径无 rx 可归还，应标记 ORPHANED 或终端错误态。

**P2-5（补发契约放在 lib.rs）** `lib.rs:178-185`，`history/mod.rs:229-232`
“每次 start 必有 boots 行”现在由 `RelayService::start` 负责，而不是拥有 `boot_id` 的 history 模块。当前唯一调用方没问题，但未来任何直接调用 `history::start` 的路径都会漏 boot 行。
最小修法：在 `history::start` 内、writer 安装完成后判断 `events::is_sealed()`，已封口则自己补发 `ProcessStarted`，让引擎自持该不变量；`lib.rs` 只负责 `seal()`。

**P2-6（同目录测试未锁死 boot 行数）** `relay_tests.rs:330-345`
测试验证了 orphan=0 与 `last_seen` 推进，但没有断言 `boots` 恰好两行、两个 `boot_id` 不同；若未来改回复用 boot id，`INSERT OR REPLACE` 仍可能让部分断言通过（当前靠 `sessions.eid` 冲突兜底）。
最小修法：增加 `SELECT count(*), count(DISTINCT boot_id) FROM boots == 2`，并断言两条 session 的 `boot_id` 不等。

**P2-7（非 Linux 线程回收断言假绿）** `relay_tests.rs:113-115,187,202,211`
`#[cfg(not(target_os = "linux"))] fn writer_threads() -> usize { 0 }` 使非 Linux 上的“无残留写线程”断言恒真。
最小修法：返回 `Option<usize>`，非 Linux 显式跳过断言，或改用跨平台线程计数。

## 对任务点名的 7 条 P2 逐条复核

- **R-P2-1 flush 告警**：异步路径正确；仅告警文案把“写失败/丢弃”也说成“未在超时内完成”，不影响行为。
- **R-P2-2 spawn 失败/封口后注册**：handoff 锁 → HANDLE 锁无反向路径；失败归还 rx、清半装 handle，无泄漏。封口后 `register` 返回 closed，`event_receiver` 在 `:417` 识别并返回 `None`，不会假装运行。
- **R-P2-3 ORPHANED 围栏**：正常停机/重启不误置；问题是单向不可复位，见 P2-3。
- **R-P2-4 ACTIVE_GUARDS 泄漏**：正常 `finish`、早退、panic unwind 都有 `Drop` 减计数，`shutdown` 复位且减法防下溢；剩余风险是 P2-1 的发布时机与 `tokio::spawn` panic。
- **R-P2-5 Drop 有界 flush**：写线程独立于 runtime，`try_send` + `try_recv` 轮询有明确上界，无死锁；唯一缺口是 `Ok(false)` 不告警（P2-2）。
- **R-P2-6 TLS TempDir**：libtest 线程退出时析构会删除；`tempfile` 随机前缀无跨测试冲突；现有用例没有在子线程里调用 `tmp()`，不会提前删目录。
- **R-P2-7 gitignore 测试**：`git init`/`check-ignore` 改为 `expect` + 断言，真实执行且失败即红；代价是测试环境必须有 git（当前 WSL 满足）。

## 打假 3 问

1. **写死常量/样例顶替真实数据**：生产路径读真实 `config`/`storage`/`data_dir`；`fixtures` 仅在测试中 `include_bytes!` 后写入临时库；无假数据进入运行时。
2. **操作是否真落盘/真发信号**：`clear` 真实 `DELETE` 且测试回读为 0；`ProcessStarted/SessionStarted` 真实进入写线程并提交；`ui_events::publish(HISTORY)` 在 writer 提交后真实发出（`mod.rs:759`），测试订阅收到。
3. **“已实现/已测试”的 path 是否在核心路径**：5 个 relay 用例都在 `RelayService → bus → writer → sqlite` 主链；静态测试计数与任务书 124 项一致；builder 的 5× 全绿、≥646、0 warning 未在本会话独立复核（见下）。

## 条件模式

- **决策一致性：已触发**。检查了 `boot_id` 取舍、`eid` 唯一性、`crash_sweep` 和 `max/min` 查询；结论：与编排者批准的“随机 boot_id + 第二次 start 补发 ProcessStarted”一致，未发现多 boot 行歧义；唯一改进是补发契约放回 history（P2-5）。
- **证据真实性：已触发**。本轮输入未包含可核对的 builder verify 原始日志；我按只读纪律未运行 `cargo`，因此“5× 全绿 / ≥646 / 0 warning”只作为未核项，不据此判 BLOCK，也不当成已证实。

## 未核项

- 未运行 `cargo test/check` 与冻结验收（放行者职责）。
- builder 的 verify 原始输出未出现在本轮输入中，无法做 SHA 绑定核对；diff 侧已验证与 HEAD 同 SHA。
- 非 Linux 编译、真实联网转播/推流未覆盖；P2-7 的非 Linux 断言为假绿。
- 保留任务书既有的真实联网、10s 停机超时等未核边界，与本 r2 diff 无直接关系。

VERDICT: NO_BLOCK