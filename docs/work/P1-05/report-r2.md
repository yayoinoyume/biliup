## P1-05 返工 r1 交付报告（Builder · 建造者）

> 执行机 `LAPTOP-PP66IJ89-WSL2`。请编排者归档至 `docs/work/P1-05/report-r2.md`，`run.json` 见文末。

**结论：P1-1 / P1-2 / P2-1 / P2-2 / P2-4 / P2-6 全部闭合。新提交 `574db234`，冻结验收退出码 0，5/5 全绿，0 warning，无孤儿进程/僵尸进程，工作树干净。**

---

## 1. 提交与范围

```
分支：task/phase1/P1-05（未 rewrite/rebase，上一轮 5a3f466 保留在历史里）
新提交：574db234c41f341301f4297125ebe18394bcc3de
基准：  f694b99dfd1f4153fa1e8d034bcd34d95def3e39

git status --porcelain = 空
git merge-base f694b99 HEAD = f694b99   ✅
Cargo.lock / Cargo.toml / biliup-cli / app / tauri-app 改动 = 无   ✅
```

本轮改动（`git diff --stat 5a3f466..HEAD`）：

```
 crates/biliup-relay/src/compat/mod.rs         |   2 +-
 crates/biliup-relay/src/compat/webui.rs       |   2 +-
 crates/biliup-relay/src/lib.rs                | 144 ++++++++++++---
 crates/biliup-relay/src/plugins/ffmpeg.rs     |  27 +++
 crates/biliup-relay/src/runtime.rs            |  31 ++++
 crates/biliup-relay/tests/phase1_lifecycle.rs | 251 ++++++++++++++++++++++----
 6 files changed, 400 insertions(+), 57 deletions(-)
```

累计 vs 基准：12 文件 / +6518 −21，全部命中白名单 `crates/biliup-relay/src/**` + `crates/biliup-relay/tests/**`。

---

## 2. 逐条闭合说明

### P1-1 停机所有权丢失 + 无 Drop 兜底 —— 已闭合

| 要求 | 实现位置 | 说明 |
|---|---|---|
| ① 监控线程 `select!` 退出后在同一 runtime 内按序停引擎并原子回写 | `lib.rs:196-224` | `local.block_on` 内：`select!{ stopped.changed() / monitor() }` 三个退出原因统一走 `plugins::stop_danmaku().await` → `runtime::graceful_shutdown().await`，之后 `thread_cleaned.store(true)`（`Arc<AtomicBool>`，`SeqCst`） |
| ② `Inner.engine_owned` 标志 | `lib.rs:107,118,226,248,266` | `spawn_*` 置 `true`；只有 `cleaned == true`（弹幕与推流都停完）才复位 `false`；`shutdown()` 发现仍为 `true` 就补跑同一顺序 |
| ② 先 `stop_monitor_loop()` 再 `shutdown()` 不丢清理 | `lib.rs:260-269` | 线程已自清理 → `engine_owned=false` → shutdown 直接释放存储（不重复停机）；线程超时/异常未清理 → `engine_owned` 保持 `true` → shutdown 按 `stop_danmaku → graceful_shutdown` 补跑 |
| ② 纯存储测试不被误杀 | 同上 | `start_opens_the_encrypted_store_and_shutdown_is_idempotent` 从不 spawn 监控 → `engine_owned==false` → 不触碰进程级 ffmpeg/danmaku fixture（上一轮 16~20 个随机失败的根因） |
| ③ `Monitor: Drop` 兜底 | `lib.rs:93-98` | `Drop` 只做 `let _ = self.stop.send(true);`，直接 drop `RelayService` 时线程立即跳出 `select!` 并在线程内完成两个停机调用 |
| 附带 | `lib.rs:281-293` | `RelayService: Drop`：`engine_owned` 仍为真时**不动**全局存储（线程可能正在收尾），否则释放自己的 store 句柄 |

### P1-2 集成测试空验证 —— 已闭合

| 要求 | 实现 |
|---|---|
| 受控监控任务挂载入口 | `lib.rs:180` `#[doc(hidden)] pub fn spawn_monitor_loop_with<F, Fut>`；`spawn_monitor_loop` (`:169`) 就是它的薄封装 → **同一套**线程 / watch 停止通道 / `engine_owned` / 退出清理，没有第二套分叉实现 |
| 可观测的真实本地引擎 | `plugins/ffmpeg.rs:915` `#[doc(hidden)] pub async fn track_local_publisher_for_test() -> io::Result<u32>`：`sleep 1000` + `kill_on_drop` 真实子进程登记进 `FFMPEG_SUPERVISOR`，`is_ffmpeg_running()==true`、`current_network_status().ffmpeg_running==true`，`stop_ffmpeg()` 走正常路径 kill+回收；零连接、零 reader 任务 |
| 弹幕侧 | 不伪造，用真实协议：`set_danmaku_stop_signal(false)` + `set_danmaku_running(true)` 的本地替身，只有在 `stop_danmaku()` 发出停止信号后才清 `running`（测试断言 `should_stop_danmaku()==true` 且 `is_danmaku_running()==false`，二者组合只有真实停机路径能满足） |
| 路径 1 正常 shutdown | `tests/phase1_lifecycle.rs:209`：引擎真实起来（`ffmpeg_running==true`、弹幕在跑、PID 已登记）→ `shutdown()` → 子进程 `/proc/<pid>` 消失（或僵尸）→ 弹幕停 → 推流停 → `local_publisher_running()==false` → `state=stopped`、`storage_ready=false` → 重启读回 `interval=60` |
| 路径 2 先 stop 再 shutdown | `:255`：同上起引擎 → `stop_monitor_loop()` 返回 `true` → 引擎已停（同一套断言）→ 再 `shutdown()` → 存储干净释放 → 重启读回 |
| 路径 3 直接 drop | `:278`：起引擎 → `drop(relay)`（不调 shutdown）→ 线程在限时内收到停止信号并自行完成两处停机、子进程退出 → 测试自行 `storage::shutdown()` → 同一 `data_dir` 重新打开并读回配置 |
| 零外网/零凭据/零残留 | 三条测试共用 `tempfile::TempDir`；`static SERIAL: tokio::sync::Mutex` 串行化（共享进程级 ffmpeg/danmaku 标志） |

### P2-1 提前退出的监控句柄可重启 —— 已闭合
`lib.rs:85-91` `Monitor::is_finished()`（`cleaned` 已置位或 `task.is_finished()`）；`spawn_monitor_loop_with` (`:182-190`) 若发现旧句柄已结束先 `monitor = None` 再新建，否则才按"已在运行"返回。

### P2-2 停机等待有上限 —— 已闭合
`lib.rs:39` `MONITOR_STOP_TIMEOUT = 10s`；`stop_monitor_loop` (`:238-246`) 用 `tokio::time::timeout` 等线程，三条分支都处理：正常完成 / `JoinError`（`tracing::error!`）/ 超时（`tracing::error!` 并交给 `shutdown` 兜底），不再可能永久挂起。

### P2-4 折行边界单测 —— 已闭合
`runtime.rs:82` 新增 `#[cfg(test)] mod wrap_tests`（3 个测试）：

| 测试 | 覆盖 |
|---|---|
| `zero_and_one_column_widths_still_terminate_without_dropping_text` | 空串 + `max_width=0`、1；宽 2 的 CJK / emoji 在 1 列宽下独占一行且不丢字、不死循环 |
| `wrapping_counts_display_width_per_character` | 4 列宽 CJK 每行两字；ASCII 不折；2 列宽 CJK 每行一字 |
| `newlines_split_lines_and_tabs_stay_in_place` | `\n` 切行、行尾换行不产生空行、连续换行产出空结果、`\t` 保留原样参与同一行 |

函数注释 (`runtime.rs:49-52`) 同步写明语义：宽度按 Unicode 显示宽度累加、换行切行、其余控制字符原样、单字符宽于可用宽度时独占一行而不截断，宽度下限 1 故不会死循环。

### P2-6 收敛公共 API —— 已闭合
- `compat/mod.rs:14` `pub(crate) mod webui;`（`cluster` 同 `pub(crate)`）
- `compat/webui.rs:29` `current_network_status` 回到 `pub(crate)`
- `lib.rs:30` 顶层导出改回 `pub(crate) use compat::webui::state::{...}`
- 只保留一个观察口：`lib.rs:303` `#[doc(hidden)] pub async fn local_publisher_running() -> bool`（内部真实读 `compat::webui::api::current_network_status().ffmpeg_running`），Phase 2 删 compat 层时的破坏面从"整套临时结构"缩到"1 个 doc-hidden bool 函数"

---

## 3. 实测：冻结验收命令（串行原样）

```
FROZEN_EXIT=0

cargo test --locked -p biliup-relay
  unittests src/lib.rs          : ok. 509 passed; 0 failed; 0 ignored (10.21s)
  tests/phase1_lifecycle.rs     : ok.   3 passed; 0 failed; 0 ignored (0.36s)
  doc-tests                     : ok.   0 passed; 0 failed; 0 ignored
cargo test --locked -p biliup-cli --test relay_foundation   : ok.  1 passed (0.32s)
cargo test --locked -p biliup-cli --test serve_on_listener  : ok.  1 passed (0.17s)
cargo test --locked -p biliup-cli --lib permissions         : ok. 12 passed (1240 filtered)
cargo check --locked --workspace --all-targets              : Finished（0 error）
test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = 1   : 通过（实测 1）
! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock     : 通过（0 命中）
```

计数：lib **509** = 453 + `runtime.rs` 53 + `wrap_tests` 3；加集成 **3** → 全包 **512**（原要求 ≥507）。

## 4. 5 次并发稳定性复测

```
RUN 1 exit=0 :: 509 passed / 0 failed / 0 ignored ; 3 passed ; 0 doc
RUN 2 exit=0 :: 509 passed / 0 failed / 0 ignored ; 3 passed ; 0 doc
RUN 3 exit=0 :: 509 passed / 0 failed / 0 ignored ; 3 passed ; 0 doc
RUN 4 exit=0 :: 509 passed / 0 failed / 0 ignored ; 3 passed ; 0 doc
RUN 5 exit=0 :: 509 passed / 0 failed / 0 ignored ; 3 passed ; 0 doc

复测后残留检查：sleep 进程 0 个、僵尸进程 0 个、临时目录 0 个、默认密钥目录 0 个新增
```

## 5. 洁净度

```
warnings: cargo check -p biliup-relay --all-targets = 0 行；-p biliup-relay（仅 lib）= 0 行
textwrap = 0    winapi|windows-sys|windows_sys = 0    #[ignore] = 0
runtime.rs current_exe/global_paths = 0     lib.rs crate 级 #![allow(...)] = 无
compat/priority.rs = 已删除                 git status --porcelain = 空
```

---

## 6. 实现取舍（请审查者知悉）

1. **`RelayService::Drop` 在 `engine_owned==true` 时不释放全局 store**：drop 里无法 await，释放存储会与仍在收尾的监控线程竞争。此时由宿主（或测试）在确认停机后调用 `biliup_relay::storage::shutdown()`——路径 3 就是这么做的，并验证了同一 `data_dir` 可重新打开。
2. **`track_local_publisher_for_test` 用 `sleep` 子进程**：这是让 `is_ffmpeg_running()` 真实为 true 的最小手段，`stop_ffmpeg()` 走完整正常路径（kill → 回收 → 清 supervisor），因此测的是真实停机链路而非假标志。
3. **弹幕侧没有等价子进程**（真实客户端需要连 B 站 WS，禁止触网），所以用真实的 `DANMAKU_RUNNING` / `DANMAKU_STOP_SIGNAL` 协议做替身；断言 `should_stop_danmaku()==true` 证明 `stop_danmaku()` 确实执行过，而不是“本来就没在跑”。
4. **`runtime.rs` 现在比源仓库多 31 行**（`wrap_display_width` 的三条边界单测 + 注释），其余仍逐字节一致。

## 7. 未验证 / 风险

- `spawn_monitor_loop`（真实 `run_bilistream`）的运行时行为仍未测（会触网）；测的是它与 `spawn_monitor_loop_with` 共用的线程/停止/清理路径。
- `stop_monitor_loop` 的 10s 超时分支没有专门构造（需要故意让监控线程卡死），只做了代码路径与 `tracing::error!` 的存在性检查。
- 三条集成测试共用进程级全局标志，已用 `tokio::sync::Mutex` 串行；若将来有人加第 4 条测试忘了加锁会出现互扰。

---

## 8. run.json（请写入 `<root>/.work/runs/P1-05.builder.2.json`）

```json
{
  "task": "P1-05",
  "role": "builder",
  "n": 2,
  "round": "r2-fix-for-review-r1-BLOCK",
  "branch": "task/phase1/P1-05",
  "base": "f694b99dfd1f4153fa1e8d034bcd34d95def3e39",
  "previous_head": "5a3f4665f25b4b1a22587e4cbbe14e71ea0a73a3",
  "head": "574db234c41f341301f4297125ebe18394bcc3de",
  "started": "2026-11-24T04:30:00Z",
  "finished": "2026-11-24T05:20:00Z",
  "machine": "LAPTOP-PP66IJ89-WSL2",
  "closed_findings": {
    "P1-1": "监控线程退出即停引擎并回写 AtomicBool；Inner.engine_owned 闸门；shutdown 兜底补跑；Monitor/RelayService Drop",
    "P1-2": "spawn_monitor_loop_with/doc-hidden 登记本地子进程/集成测试扩到 3 条真实路径",
    "P2-1": "Monitor::is_finished + 旧句柄清理后允许重启",
    "P2-2": "stop_monitor_loop 10s timeout，超时 tracing::error! 并交 shutdown 兜底",
    "P2-4": "wrap_tests 3 个边界单测 + 语义注释",
    "P2-6": "compat::webui 收回 pub(crate)，仅保留 doc(hidden) local_publisher_running"
  },
  "commands": [
    { "cmd": "cargo test --locked -p biliup-relay", "exit": 0, "result": "509 lib + 3 integration + 0 doc，0 failed，0 ignored" },
    { "cmd": "cargo test --locked -p biliup-relay (5x)", "exit": [0,0,0,0,0], "result": "5/5 green" },
    { "cmd": "cargo test --locked -p biliup-cli --test relay_foundation", "exit": 0, "result": "1 passed" },
    { "cmd": "cargo test --locked -p biliup-cli --test serve_on_listener", "exit": 0, "result": "1 passed" },
    { "cmd": "cargo test --locked -p biliup-cli --lib permissions", "exit": 0, "result": "12 passed" },
    { "cmd": "cargo check --locked --workspace --all-targets", "exit": 0 },
    { "cmd": "cargo check --locked -p biliup-relay --all-targets", "exit": 0, "warnings": 0 },
    { "cmd": "冻结验收整串（单行）", "exit": 0 }
  ],
  "scope_check": {
    "changed_files": [
      "crates/biliup-relay/src/compat/mod.rs",
      "crates/biliup-relay/src/compat/webui.rs",
      "crates/biliup-relay/src/lib.rs",
      "crates/biliup-relay/src/plugins/ffmpeg.rs",
      "crates/biliup-relay/src/runtime.rs",
      "crates/biliup-relay/tests/phase1_lifecycle.rs"
    ],
    "whitelist_hits_only": true,
    "cargo_lock_or_toml_changed": false,
    "status_porcelain_empty": true,
    "work_dir_cleaned": true,
    "no_orphan_processes": true,
    "no_zombies": true
  },
  "self_verdict": "NOT_JUDGED"
}
```

**待你处理**：重跑独立审查 r2（受审提交 `574db234`）。

---
*跳过/未做：真实 `run_bilistream` 的运行时行为、超时分支的人为构造。风险：Drop 路径下存储由调用方收尾（已在报告中写明并在测试中覆盖）。*
