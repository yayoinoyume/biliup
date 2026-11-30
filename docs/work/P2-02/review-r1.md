# 独立审查报告：P2-02（r1）

- **审查者会话**：`<SESSION_ID>`（`operationId: P2-02-reviewer-r1`，机器 `LAPTOP-PP66IJ89-WSL2`）
- **完成时间**：`2026-11-24T10:18:06.225Z`
- **受审提交**：`c672d073e364e4cd233aa5708b8ca7fc7d4724e7`（父 `0defd83a334ed44ca3c5c87f8e021eee058b34d6`，基准 `d281319de5ac010b6586d3fa18a660d642f3e1ab`）
- **裁决**：`VERDICT: BLOCK`（P0=0 / P1=1 / P2=10）

---

**结论：BLOCK**（1 条 P1，9 条 P2）。代码质量整体很高，白名单、依赖、测试迁入、生命周期主线都成立；P1 是“第二次启停缺少进程启动事实”的真实数据缺口。

## 0. 审查纪律记录

- 会话分支按平台要求改名为 `review/p2-02-r1`（未动任何任务分支），随后 `git checkout --detach c672d073…`。
- `HEAD` = `c672d073e364e4cd233aa5708b8ca7fc7d4724e7`；`HEAD^1` = `0defd83a334ed44ca3c5c87f8e021eee058b34d6`；`merge-base BASE HEAD` = `d281319…` ✓
- `git diff BASE..HEAD | sha256sum` 审前/审后均为 `0d1e624950585abb18b6bbf4caf2495e18d69a8fc708966b0f247697d90f25e0`，与建造者一致，无漂移 ✓
- `git status --porcelain` 0 行；`git diff --check BASE..HEAD` exit=0 ✓
- 23 个文件全部命中白名单；`Cargo.lock` / 根 `Cargo.toml` / `crates/biliup-relay/Cargo.toml` 零改动 ✓
- 无新增 `#[ignore]`（唯一 `+#[ignore]` 出现在 `fixtures/README.md` 文档正文）；无 crate 级 `#![allow]` 新增；无 `winapi`/`windows-sys`/`textwrap`/`todo!`/`dbg!`；测试文件无 `unsafe` ✓
- 静态测试计数：全 crate 650 个 `#[test]`/`#[tokio::test]`（522 原有 + 124 迁入 + 4 新增），与报告一致；**实际绿色未核**（审查纪律不跑 cargo）。

---

## 1. 规格轴（是否做到任务书要求）

**做对的部分**
- `compat/history.rs` 已删除（439 行），全仓库 `compat::history` 零残留；`lib.rs` 改为 `pub mod history;`。
- `history` 对 `webui` 零引用；HISTORY 通知直连 `crate::ui_events::publish(crate::ui_events::HISTORY)`（`history/mod.rs:671`），新增测试真实订阅收到。
- 启动顺序正确：`lib.rs:177-178` 先 `history::start().await` 再 `events::seal()`；停机顺序正确：`lib.rs:355` 先 `history::shutdown`，再释放 storage（`lib.rs:366` 附近）。
- 124 个原生测试数量逐文件对得上（tests 90 / completion 13 / live_book 10 / bili 5 / enrich 5 / capture 1），0 `#[ignore]`；17+3 项延后清单在代码里确实不存在（未偷渡、未写 ignore）。
- 4 个联动测试是真测试：都断言了库里的实际行数、`live_key`、`runs.ended_at == 传入 at`、`/proc/self/task` 无 `history-writer`、跨目录 seq 交叉为 1/0、`clear` 真删行。
- schema v8 基线、v6 夹具升级闸门、损坏库 `.corrupt` 保留 WAL、`auto_vacuum`/`quick_check` 均为真实实现；`fixtures` 先复制到临时目录再打开，不污染被跟踪文件。

**做的不足**
- **P1-1**：第二次 `start` 不产生 `ProcessStarted`，新库 `boots` 无行（详见下）。
- **P2-7**：`capture` 的 gitignore 测试被弱化（git 命令失败时整段断言静默跳过），报告称“未降级”，与代码不符。
- **P2-9**：报告称 4 处（另有模块级 1 处）`#[allow(dead_code)]`，实际 6 处（`mod.rs:12/40/76`、`schema.rs:366`、`live_book.rs:431/507`）；都有注释、理由成立，仅报告数字不准。

---

## 2. 标准轴（缺陷、边界、并发）

生命周期主线没有死锁：`HANDLE`/`EVENT_RX`/`START_LOCK` 之间无嵌套持锁 await；`shutdown` 全程不持 `inner` 锁等待；`Drop` 与 `shutdown` 都先关 history 再关 storage；`sampler`/`summary_sync` 被 abort 且 await；writer 线程用 `Shutdown` + `stopping` 双保险（≤1s 退出）。`live_book` 的 `unwrap`（`live_book.rs:306-310`）由 `owns_claim` 前置判定保护；`writer.rs:599` 的 `previous.unwrap()` 由 `same` 蕴含 `is_some`。以上未发现问题。

问题集中在“异常/超时/竞态分支”（P2-1～P2-6、P2-8、P2-10，见下）。

---

## 3. 问题清单

### P1-1 第二次启停没有 `ProcessStarted`：`boots` 无行，会话 boot_id 悬空，`last_seen_at`/`oldest_at` 错（阻塞）

**触发条件**：同进程 `RelayService::start → shutdown → start`（本卡新增测试和真实“重启转播”路径都会走）。换新目录、回同目录两种情况都中招。

**因果链（我自己读出来的）**
1. `lib.rs:178` 每次 start 都调 `events::seal()`。
2. `events/mod.rs:68-87` `seal_with_initial` 只在 `sealed` 为空时发 `ProcessStarted`；第二次调用不进入分支，什么都不发。
3. `history/mod.rs:317` 每次 start 用 `boot_id()` 生成新的随机 boot_id（`mod.rs:216`，无缓存）；第二次生命周期的会话因此带一个全新 boot_id。
4. `writer.rs:198-205` 只有收到 `ProcessStarted` 才 `INSERT OR REPLACE INTO boots` 并跑 `crash_sweep`。
5. `writer.rs:775-781` `bump_boot` 只有 `UPDATE boots`，不会插行。
6. 结果：`sessions.boot_id` 在 `boots` 查不到；`query.rs:1863` 的 `SELECT max(last_seen_at), min(started_at) FROM boots` 在新目录返回 NULL（node `last_seen_at=None`），在同目录返回上一次生命周期的旧值（“最后在线时间”冻结在第一次停机时刻）。

证据（源码定位，不用跑测试）：
```
$ rg -n 'INSERT.*boots|fn bump_boot|ProcessStarted' crates/biliup-relay/src/history/writer.rs
writer.rs:198: EventKind::ProcessStarted { version } => {   # 唯一插入点
writer.rs:775: fn bump_boot(&self, at: i64) -> ... {        # 只有 UPDATE
$ sed -n '68,79p' crates/biliup-relay/src/events/mod.rs
if self.sealed.get().is_none() { ... if let Some(event) = initial { self.emit_at(...) } }
```
新增的 `two_data_directories_in_one_process_stay_independent` 只断言 `sessions` 行数，不断言 `boots`，所以这个缺口是“测试没覆盖”而不是“测试通过”。

**最小修法**
- `events::seal()` 返回 `bool`（表示本次是否真的发出了 `ProcessStarted`），`lib.rs:177-178` 在返回 false 时补发一次 `EventKind::ProcessStarted { version: env!("CARGO_PKG_VERSION") }`；或让 `history::start()` 在 writer 装好后补发（必须晚于 seal）。
- 建议把 `boot_id` 改成进程级 `OnceLock<i64>`：`boots` 语义是“进程启动”，同进程重启不应产生一次性 boot 身份；这样 `bump_boot` 能持续刷新 `last_seen_at`。
- 给跨目录测试加两条断言：该 seq 的 `sessions.boot_id` 在 `boots` 里有行；`SELECT max(last_seen_at) FROM boots` 非 NULL。

### P2-1 `shutdown` 的 flush 失败/超时被完全吞掉
`history/mod.rs:388-391` `let _ = request_flush(...)`。触发：flush 超 2s 或写线程已停。现在不留任何日志，最后一批事件静默丢失。修法：`if !request_flush(...) { tracing::warn!(...) }`。

### P2-2 写线程 spawn 失败或 panic 后 receiver 丢失，sealed 进程里统计静默失效
`history/mod.rs:319-330`（打开库失败时把 rx 还回 park，没问题；但 `spawn` 失败路径 `mod.rs:337-341` 和 `catch_unwind` 的 `Err` 路径 `mod.rs:363-370` 会丢掉 rx）。之后 `EVENT_RX` 为空，再次 `event_receiver()` 会向已封口的 bus `register`，只拿到关闭队列，新 writer 立刻 `Ok(None) => break`（`mod.rs:610-613`），而 `recording_enabled()` 仍为 true → 看起来在统计、其实一行不写。修法：`event_receiver()` 检测“EVENT_RX 为空且 `events::is_sealed()`”，置 error/`ACTIVE=false` 并明确告警；panic 路径尽量把 rx 包在可回收结构里再 park。

### P2-3 writer join 超时后 `drop(thread)`，旧线程仍持库和 receiver
`history/mod.rs:405-414`。触发：writer 5s 未退出。后果：`reset_runtime_state` 在旧线程仍运行时清共享态；下一次 start 可能和旧 writer 并发写同一个 `history.sqlite`（或旧库继续写、新库没数据）。修法：像监控循环的 `cleanup_pending` 一样加“writer 未退出”占位，占位期间拒绝/等待下一次 start。

### P2-4 `clear` 与 `SessionGuard::start` 的竞态窗口
会话开始是 `emit(SessionStarted)` → `OPEN_SEQ.store(0)` → `OPEN_ROOM` → `OPEN_SEQ.store(seq)`（`history/mod.rs:756-760`），而 `clear` 只看 `OPEN_SEQ != 0`（`mod.rs:595`）。在 `store(0)` 与 `store(seq)` 之间调用 `clear` 会被放行，它先 flush（写下刚开的会话），再把该会话删掉；随后该会话的事件全部因 `session_row(seq)=None` 落不了库。修法：用一个“存活 guard 计数”而非 `OPEN_SEQ` 判 clear，或先置 seq 再 emit、并让 clear 同时检查 guard 计数。

### P2-5 `Drop` 路径不 flush
`history/mod.rs:418-440` `shutdown_blocking` 直接 `stopping` + `Shutdown`，不 flush。而 `phase1_lifecycle` 明确把 `drop(RelayService)` 当受支持停机路径。后果：最多丢当前批次/队列（约 1s 量级）的事件，且无日志。修法：阻塞式发 `Control::Flush` + 限时等 ack（`oneshot::blocking_recv`），或在文档里写明这是已知丢失窗口。

### P2-6 测试在 `/tmp` 留下大量目录
`history/tests.rs:25-37` 的 `tmp()` 和 `live_book.rs:867` 直接 `env::temp_dir().join(...)`，从不删除。本机已有约 1300 个 `bilistream-history-*`（建造者报告 §9.7 已自曝）。修法：换用已在依赖里的 `tempfile::TempDir`，或给 `tmp()` 包一层 Drop 清理。

### P2-7 gitignore 测试可空转
`history/tests.rs:1675-1696`：`if initialized { if let Ok(status) = status { assert!(...) } }`。`git init` 或 `git check-ignore` 执行失败时整段断言被跳过，测试仍然绿。修法：命令启动失败直接 panic/expect，只在明确的“无 git”平台才跳过。

### P2-8 首次启动没有 `config.json` 时，统计在本进程永不启用
`history/mod.rs:250-259` 只 park receiver 后 return；`lib.rs:177` 之后不会再调 `history::start`。用户随后保存配置也不会拉起写线程，必须重启服务。修法：配置首次落盘后重试 start，或在 `refresh_config` 发现“无 handle 且已 seal”时明确告警。

### P2-9（文档）报告数字与实际不符
`#[allow(dead_code)]` 实际 6 处（`mod.rs:12/40/76`、`schema.rs:366`、`live_book.rs:431/507`），报告写“4 处 + 模块级 1 处”。都有原因注释、位置合理，只需更正报告，避免 P2-03/P2-05/Phase 5 删漏。

### P2-10（说明）`history.enabled` 运行时切换不生效
`history/mod.rs:461-475` `refresh_config` 只更新 cfg/secret/capture，不改 `ACTIVE`、不启停 writer。改开关需要一次服务重启。建议在报告/文档里写清，或留给 P2-03 处理。

---

## 4. 打假 3 问

1. **真实路径有没有用常量/样例顶替真实数据？** 没有。`peer_live_books` 空 Vec 与 `is_recorder()=false` 是任务书授权的单机薄兼容，且有 Phase 5/4 注释；引擎本体无桩。
2. **操作有没有真的落盘/发请求？** `clear` 真删行并有测试验证；HISTORY 真广播并有测试订阅；`history::shutdown` 真 join 线程并有 `/proc` 断言。
3. **声称“已实现/已测试”的 path:line 是否在核心路径？** 4 个测试都在真实 `RelayService::start → 总线 → 单写线程 → 读库` 路径上；124 个迁入测试是真实引擎测试。唯一“声称未降级”但实际弱化的是 P2-7。

---

## 5. 条件模式触发

- **决策一致性：触发。** 关键决策是“总线封口只能一次 → receiver 停靠复用”，落地正确；但 **boot 事实的决策偏离了 `boots`=进程启动的语义**（P1-1），这是本轮唯一的阻塞点。
- **证据真实性：触发。** 报告声称 `writer.rs`/`query.rs`/`enrich.rs`/`capture.rs`/`event.rs` “与上游逐字节一致”——本机无网络、无只读缓存（`bare.git` 无上游对象），**上游保真度未核**；`#[allow(dead_code)]` 计数与报告不符（P2-9）；其余关键结论都能在本仓库源码/测试里对上。

---

## 6. 未核项（如实声明）

- 未跑任何 `cargo test` / `cargo check` / 验收命令（审查纪律），因此“650 passed / 0 warning”只有静态计数支撑，绿色状态由放行者复核。
- 上游 `bilistream@9fcf7cf…` 逐字节保真未核（无网/无缓存）。
- 真实 B 站联网路径（GetInfo/StopLiveData/WS 计数）未核；测试用 `history_account_ready` 的 sessdata 非空前置条件挡住了网络，这点代码上成立。
- 非 Linux 目标未核（`/proc/self/task` 断言在非 Linux 恒 0）。

---

**VERDICT: BLOCK**

（跳过项：`cargo` 编译/测试未跑，属于放行者职责；风险：若 P1-1 不修，P2-03 接线后“最后在线/最早数据”会在重启后显示旧值或 NULL。上游保真度只能由有网络/缓存的放行者补核。）