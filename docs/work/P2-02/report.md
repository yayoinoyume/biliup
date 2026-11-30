# 建造者交付报告：P2-02（r1，归档自远端会话输出）

- **来源会话**：`<SESSION_ID>`（`operationId: P2-02-builder-r1`，机器 `LAPTOP-PP66IJ89-WSL2`）
- **完成时间**：`2026-11-24T09:36:23.688Z`
- **远端完整报告路径（WSL2）**：`/home/<user>/.lody/repos/github---yayoinoyume---biliup/docs/work/P2-02/report.md`
- **远端运行记录（WSL2）**：`/home/<user>/.lody/repos/github---yayoinoyume---biliup/.work/runs/P2-02.builder.1.json`

---

## 交付完成（未自判 PASS，等待放行审查）

### 一、提交与分支

| 项 | 值 |
|---|---|
| 分支 | `task/phase2/P2-02`（从 `session/29c22dcd` 切到 BASE，未 push / 未合并 / 未打 tag） |
| BASE | `d281319de5ac010b6586d3fa18a660d642f3e1ab` |
| HEAD | `c672d073e364e4cd233aa5708b8ca7fc7d4724e7` |
| HEAD^1 | `0defd83a334ed44ca3c5c87f8e021eee058b34d6`（本卡第一个提交） |
| merge-base BASE..HEAD | = BASE ✓ |
| 总 diff 指纹 | `0d1e624950585abb18b6bbf4caf2495e18d69a8fc708966b0f247697d90f25e0` |
| diff --stat | `23 files changed, 11415 insertions(+), 487 deletions(-)` |
| `Cargo.lock` | 0 行改动（`git diff --name-only BASE..HEAD -- Cargo.lock` = 0） |
| 越界文件 | 0（23 个全部命中白名单：`crates/biliup-relay/src/**`） |

### 二、改了什么（3 句话版）

1. **整段搬进来**：从 `bilistream@9fcf7cf6` 原样迁入 `src/history/**`（14 个 .rs + 5 个夹具），其中 `writer/query/capture/enrich/event/maintain` 六个文件与上游**逐字节一致**。
2. **把桩删了**：`compat/history.rs`（439 行）整个删除，`bilibili.rs`(14 处) 与 `danmaku_client.rs`(30 处) 全部改指真实 `crate::history`；`SessionGuard` 现在真的写 `live_key` 和 `run_exited_at`（闭合 P2-5）。
3. **生命周期重做**：`OnceLock<Handle>` → 可关闭可重启的 `Mutex<Option<Handle>>` + receiver 停靠复用；`shutdown` 先 flush → 停 sampler/summary_sync → 限时回收 `history-writer` 线程 → 复位 `OPEN_SEQ/OPEN_ROOM/live_book`；`RelayService::start` 在 `events::seal()` 前启动统计，`shutdown` 在 `storage::shutdown()` 前关库，`Drop` 同步兜底。`HISTORY` 通知直连 `crate::ui_events`，`history -> webui` 反向依赖消失。

### 三、测试口径

- **迁入 124 个（0 ignored）+ 新增 4 个**（90 + 13 + 10 + 5 + 5 + 1 + 4），实测 **650 lib + 6 集成 = 656**。
- 新增 4 个联动测试：落盘校验（行数/live_key/run_exited_at/线程归零）、同进程双目录独立、`HISTORY` 信号、`clear` 拒转播。
- **延后 17 + 3 项**已在报告里逐条列名：P2-03 15 个、P2-05 1 个、Phase 5 1 个，另有 `performance_tests.rs`(2 bench) 与 `export_browser_history_fixture` 未迁入；**没有新增任何 `#[ignore]`**。

### 四、命令与输出（最终提交上原样跑的冻结命令）

```
FROZEN_EXIT=0 ELAPSED=252s
650 passed; 0 failed; 0 ignored          # biliup-relay lib
6 passed;   0 failed; 0 ignored          # phase1_lifecycle
0 passed                                 # doc-tests
1 passed                                 # relay_foundation
1 passed                                 # serve_on_listener
12 passed (1240 filtered)                # permissions
Finished dev profile ... in 45.10s       # workspace --all-targets，0 error
libsqlite3-sys=1、native-tls/openssl-sys=0（命令末尾两条断言，exit=0）
```

- `touch lib.rs && cargo check -p biliup-relay --all-targets`：`WARN_ERROR_LINES=0`
- 5 次复测：`RUN1..RUN5 exit=0`，每次 650+6，0 failed / 0 ignored
- 卫生：密钥目录 53 → 53（delta 0）、`sleep 1000` 进程 0、僵尸 0、`.work` 已删、`git status --porcelain` 空

### 五、需要你知道的两个取舍

1. `RelayService::start()` 里新增了 `events::seal()`——不封口统计引擎只会计数不投递，等于空转；封口放在 `history::start()` 之后。
2. `query` 等 4 处仅由未来 REST 层消费的 API 加了**模块/item 级** `#[allow(dead_code)]`（不是 crate 级），原因写在注释里，P2-03 接线后应逐条删除。

---

跳过/未核：真实 B 站联网路径（禁网）、shutdown 超时分支的真实卡死验证、非 Linux 目标编译、`cargo fmt`（本机无 rustfmt）。风险：`summary_sync` 已派生的单次汇总任务靠 claim 自行取消，未做显式 JoinSet 回收。
