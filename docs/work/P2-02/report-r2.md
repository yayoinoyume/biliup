# 建造者交付报告：P2-02（r2，归档自远端会话输出）

- **来源会话**：`<SESSION_ID>`（`operationId: P2-02-builder-r2`，机器 `LAPTOP-PP66IJ89-WSL2`）
- **完成时间**：`2026-11-24T10:40:28.788Z`
- **远端完整报告路径（WSL2）**：`/home/<user>/.lody/repos/github---yayoinoyume---biliup/docs/work/P2-02/report-r2.md`
- **远端运行记录（WSL2）**：`/home/<user>/.lody/repos/github---yayoinoyume---biliup/.work/runs/P2-02.builder.2.json`

---

## r2 交付完成（未自判 PASS，等放行审查）

### 关键技术说明（P1-1 的第 2 条建议）

审查建议将 `boot_id()` 改为进程级 `OnceLock`。实测发现同一目录重启会丢会话：新一次启动的 writer 计数器从 0 重来，而 `eid = node:boot:counter` 的 boot 段被复用 → 撞 `sessions.eid` UNIQUE → 整批事务回滚（第二次会话一行都没落盘）。

因此保留「每次启动一个随机 boot_id」（上游原语义，保持 `writer.rs` 逐字节保真），用「每次启动在非首次封口时补发 `ProcessStarted` 建立各自 `boots` 行」达成同一目标（每库 `boots` 覆盖自己的会话、同目录 `last_seen_at` 持续推进）。

### 一、提交

| 项 | 值 |
|---|---|
| HEAD | `90ac4b6ab2f6e4cf9b4ac9b70d78badb5b7cacd8` |
| HEAD^1 | `c672d073e364e4cd233aa5708b8ca7fc7d4724e7`（r1，未 amend/rebase） |
| merge-base BASE..HEAD | = `d281319de5ac010b6586d3fa18a660d642f3e1ab` ✓ |
| 总 diff 指纹 | `88c381b78623df17c94266bea960798eda90214ceb239ec2ba7a8b98b704fd5e` |
| 总 diff | 24 files, +11650/−499（`Cargo.lock`/`Cargo.toml` 零改动） |
| r1→r2 增量 | 6 files, +288/−65，全部在白名单 `crates/biliup-relay/src/**` |

### 二、P1/P2 闭合对照

| 编号 | 处理 | 位置 |
|---|---|---|
| **P1-1** | ✅ `events::seal() -> bool`；start 在「本次不是封口者」时补发 `ProcessStarted`；`boot_id` 保持每次启动随机 | `events/mod.rs:117-135`、`lib.rs:177-186`、`history/mod.rs:225-244` |
| P2-1 | ✅ flush 失败不再吞，打 warn | `history/mod.rs:443-449` |
| P2-2 | ✅ spawn 失败经 handoff 取回 receiver + 撤半装句柄；封口后注册 → error + 返回 None；catch_unwind 维持 status=error+warn | `history/mod.rs:325-395,407-430` |
| P2-3 | ✅ 加了 ≤20 行围栏：join 超时置 `ORPHANED`，start 拒绝开第二个写入线程 | `history/mod.rs:119-121,462-470,511-519` |
| P2-4 | ✅ `ACTIVE_GUARDS` + `relay_in_progress()`（guard 或 OPEN_SEQ 任一为真即拒 clear） | `history/mod.rs:120-122,617-621,846-850,916-931` |
| P2-5 | ✅ Drop 前有界阻塞 flush（5ms 轮询，超时 warn 后继续停机） | `history/mod.rs:483-503` |
| P2-6 | ✅ 测试目录改线程级 `TempDir`（TLS 析构自动删）；`live_book` 落盘测试同改；实测 `/tmp/bilistream-history-*` delta=0 | `tests.rs:25-42`、`live_book.rs:866-870` |
| P2-7 | ✅ git 失败改为 `expect` + 断言，不再静默跳过 | `tests.rs:1706-1727` |
| P2-9 | ✅ 6 处 `#[allow(dead_code)]` 全列：`mod.rs:12/40/76`、`schema.rs:366`、`live_book.rs:431/507` | — |
| P2-8 / P2-10 | ⏸ 按指示留给 P2-03 | — |

### 三、P1-1 正/反向证据

- 正向：双目录测试加 `orphan sessions = 0` + boots 汇总非 NULL；新增 `restarting_in_the_same_directory_advances_the_boot_row`。
- 反向（临时关掉补发，保留 `seal()`）：2 failed（无 boots 行 / Null）；还原后 5/5 全绿。

### 四、冻结命令与复测（最终提交上原样执行）

- `FROZEN_EXIT=0 ELAPSED=252s`
- `biliup-relay` lib: 651 passed / 0 failed / 0 ignored；`phase1_lifecycle`: 6 passed；`relay_foundation`: 1；`serve_on_listener`: 1；`permissions`: 12
- `cargo check --locked --workspace --all-targets`: 0 error (43.21s)
- `touch lib.rs && cargo check -p biliup-relay --all-targets`: 0 warning / 0 error
- 5 次复测：RUN1..RUN5 exit=0，每次 651+6，0 failed / 0 ignored
- 卫生：密钥目录 53→53 (delta=0)；`/tmp/bilistream-history-*` 2140→2140 (delta=0)；无残留进程；`git status --porcelain` 空；`git diff --check` 0；`Cargo.lock` 0 行。
