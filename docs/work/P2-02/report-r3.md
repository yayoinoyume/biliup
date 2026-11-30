# 建造者交付报告：P2-02（r3-recover）

- **建造者会话**：`<SESSION_ID>`（`operationId: P2-02-builder-r3-recover`，机器 `LAPTOP-PP66IJ89-WSL2`）
- **归档时间**：2026-11-24T13:53:47.213Z
- **回复 ID**：`assistant:<SESSION_ID>`

---

## P2-02 r3 交付（未自判 PASS，等独立复审/放行）

### 一、提交

| 项 | 值 |
|---|---|
| 分支 | `task/phase2/P2-02` |
| **HEAD** | `6e0b22037f43591b5efadb1120ae048801ef7a63` |
| **HEAD^1** | `90ac4b6ab2f6e4cf9b4ac9b70d78badb5b7cacd8` ✓（单一新提交，未改 90ac4b6 及更早历史，未 push） |
| merge-base | `d281319de5ac010b6586d3fa18a660d642f3e1ab` ✓ |
| 总 diff 指纹 | `95fe745990d639421732b67f045570084db8afd98e78cfb20ff335855dd5d890`（28 files, +11713/−522） |
| **r2→r3 增量指纹** | `ab68577b9d93f75d348f117bfa9500b9a05089b54983177e994bfc75992ab952`（7 files, +98/−58） |

r3 改动文件（全部白名单内）：`history/mod.rs`、`history/relay_tests.rs`、`lib.rs`、`storage/mod.rs`、`storage/tests.rs`、`credential_bridge.rs`、`runtime.rs`。`Cargo.lock`/`Cargo.toml` 零改动。

### 二、两处 FAIL 的根因（同一条时间线，已实测复现）

**直接根因**：`RelayService::drop` 无条件调用 `history::shutdown_blocking`，而 history 是**进程级句柄**——任何 `RelayService`（**包括从未 `start` 过的实例**，例如 `a_fresh_service_reports_disabled_without_touching_disk`）被 drop 时都会取走并停掉**别人**装上的写入线程。插桩日志实测：另一个测试的 Drop 正好落在 `clear_refuses` 的「start install → clear」之间，写入线程被 shutdown-control 带走；随后 `session_guard` 拿到的 receiver 已被取走，封口后重注册只得到关闭队列 → `recording_enabled()` 为 false。

**放大因素**：测试侧原有三把互不覆盖的锁（`ENGINE_SERIAL`、relay_tests 私有 `SERIAL`、`TEST_STORE_LOCK`），让人误以为已经串行。

**冷却用例**：`an_exempt_hold...` 把冷却文档写进进程级存储，被换库/关库的用例打穿，第二次 skip 读不到冷却又释放一次 → `the cooldown keeps the second hold` 失败。

### 三、修法（无生产语义变更）

1. `storage::lock_test_global()` 成为**全 crate 唯一**测试串行锁；同一线程重入**直接 panic**（把潜在死锁变成可读失败）。lib.rs 4 个 RelayService 用例、history 5 个 relay 用例、storage/credential_bridge、runtime 冷却用例全部改用；删除 `ENGINE_SERIAL` 与私有 `SERIAL`。
2. `history::start() -> bool` 报告所有权；`RelayService` 记 `history_owned`，`shutdown`/`Drop` **只停自己装上的引擎**。
3. `history::shutdown` 与 `start` 共用 `START_LOCK`，停机不再插进「句柄已装、线程句柄未装」的窗口。

### 四、验收实跑

| 项 | 结果 |
|---|---|
| 冻结命令（原样，外层 `timeout 600`） | **exit=0，247s**；651+6、relay_foundation 1、serve_on_listener 1、permissions 12、workspace `--all-targets` 0 error、`libsqlite3-sys`=1、无 native-tls/openssl-sys |
| `touch lib.rs && timeout 180 cargo check --all-targets` | exit=0，**warning/error 行数 0** |
| 8 次连续全量复测 | **8/8 exit=0**：31s / 13 / 14 / 13 / 13 / 13 / 13 / 13s，每次 651 passed + 6 passed，**0 failed / 0 ignored** |
| 额外压力 | 16 次串行 16/16 绿；8 进程并行 24 次 23 绿（唯一失败是 `plugins::youtube_websub` 端口测试，该文件相对 BASE 零改动，属并行抢端口既有抖动） |
| 卫生 | keys 53→53、`/tmp/bilistream-history-*` 2140→2140（**delta 0**）、无 `sleep`/僵尸/测试进程、`git status` 空、`git diff --check BASE..HEAD` exit=0、`Cargo.lock`/`Cargo.toml` 0 行 |

### 五、上轮超时根因

上一轮为定位 flake 用了「逐次插桩 + 20 次全量复测」取证（单次 ~12s、多轮串联），超过 40 分钟被取消。本轮改为确定性路线：先统一锁 + 所有权修复，再做 8 次验收（约 4 分钟跑完）。

### 六、仍存在的已知边界

`plugins::youtube_websub::listener_retries_after_bind_failure_and_finished_task` 在 **8 进程并行**压测下会偶发（抢临时端口），该文件相对 BASE 零改动、与本卡无关，未在本轮修改；顺序跑 8 次未出现。

报告：`docs/work/P2-02/report-r3.md`；运行记录：`.work/runs/P2-02.builder.3.json`。

---

跳过/未核：真实 B 站联网路径、非 Linux 目标、websub 并行抖动。风险：`history` 仍是进程级单例，若将来有第二个 `RelayService` 实例并存，只有「装上引擎」的那个负责停机（这是有意语义，已在注释说明）。
