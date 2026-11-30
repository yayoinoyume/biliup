## 状态

r3 完成：新提交 `d281319de5ac010b6586d3fa18a660d642f3e1ab`（父 = `e3d9ff21…`，未 amend/rebase）。1 个残余 P1 + 3 项 P2 已闭合，冻结链 exit=0，五次复测 5/5 全绿，密钥目录 delta=0。**未自判 PASS**，等独立复审/放行。

---

# P2-01 建造者报告 r3

- 基准 BASE：`574db234c41f341301f4297125ebe18394bcc3de`
- 父提交（r2）：`e3d9ff21954a78be1ded9f9e15c86a559a1e61a6`
- **新提交（HEAD）：`d281319de5ac010b6586d3fa18a660d642f3e1ab`**
- 总 diff 指纹：`747d0ac447eb28469cbcb0b8b9ab33197e9f3f6f95925e303a59ff0c3acf9cad`
  （`git diff 574db234..HEAD | sha256sum`）
- r3 单独：`3 files changed, 29 insertions(+), 8 deletions(-)`，只动 `app_state.rs` / `compat/webui.rs` / `lib.rs`

`git diff --stat BASE..HEAD`：

```
 crates/biliup-relay/src/app_state.rs          |   3 +
 crates/biliup-relay/src/compat/webui.rs       | 362 ++++++++++++++++++++--
 crates/biliup-relay/src/lib.rs                | 423 ++++++++++++++++++++++++--
 crates/biliup-relay/src/plugins/ffmpeg.rs     |  49 ++-
 crates/biliup-relay/src/runtime.rs            |  30 +-
 crates/biliup-relay/src/ui_events.rs          | 103 +++++++
 crates/biliup-relay/tests/phase1_lifecycle.rs | 102 ++++++-
 7 files changed, 1009 insertions(+), 63 deletions(-)
```

白名单外零改动：`Cargo.lock`、任何 `Cargo.toml`、`crates/biliup-cli/**`、`app/**`、`tauri-app/**`。

## 1. 本轮 4 项修改（path:line）

### ① [P1 阻塞] 早退分支终态顺序 + 抽 helper

- `crates/biliup-relay/src/lib.rs:404` 新增唯一终态函数：

```rust
fn mark_monitor_cleaned(cleaned: &AtomicBool, pending: &AtomicBool) {
    cleaned.store(true, Ordering::SeqCst);
    pending.store(false, Ordering::SeqCst);
}
```

- `lib.rs:241`（运行时创建失败早退）与 `lib.rs:255`（正常结束）都改为 `mark_monitor_cleaned(&thread_cleaned, &thread_pending)`；原来两处各自手写的 `store`（早退为 pending→cleaned 反序）已不存在，顺序不可能再漂移。

### ② [P2-1] Niconico 门控对齐运行态

- `crates/biliup-relay/src/compat/webui.rs:431`：`if cfg.niconico.enable_monitor && crate::plugins::niconico_configured(&cfg.niconico)`，与 `runtime.rs:1723` 一致。
- 单测 `apply_status_cache_config_writes_room_and_platform_switches`（`webui.rs:597`）新增回归断言：已配置 `channel_id` 但 `enable_monitor = false` → `status.niconico.is_none()`。

### ③ [P2-4] AlreadyRunning 断言去竞态

- `lib.rs:624-641`：第一次 `spawn` 改用同文件既有 `gated_monitor()`，先 `monitor_started.await` 确认任务已进入监控分支（mpsc 门控阻塞），再断言第二次 `spawn` → `AlreadyRunning`；随后 `release.send(()).expect(...)` 放行并断言 `Stopped`。不再依赖「第一个任务还没跑完」的时序。

### ④ [P2-2 确认] `app_state.rs` 双发 → **保留** + 注释

- `crates/biliup-relay/src/app_state.rs:168-170` 加注释说明理由。
- 核对结论：`STATUS` 只由 `AppState::update_status_cache*` 内部 `self.publish` 生产；`CONFIG` 走 `compat::webui::events::publish`（已薄导出到 `ui_events`）。删掉这行转发会让 P2-03 订阅 `ui_events` 的 SSE **完全收不到 STATUS**——面板最需要的事件。保留是满足 3.4 SSE 契约的最小实现，已在报告中留档。

**明确未做**：无 `catch_unwind`、无并发单飞锁、未改 `FFMPEG_TEST_GUARD` 测试结构、无 `#[ignore]`、无 crate 级 `#![allow]`。

## 2. 验收（提交后，全部 `CARGO_INCREMENTAL=0`）

冻结命令主体一字未改（前置 `export PATH=… CARGO_INCREMENTAL=0`，另设 `BILISTREAM_KEY_FILE=/tmp/p201-r3-keys/master.key` 隔离密钥目录）：

```
S1=0  ok. 522 passed; 0 failed; 0 ignored   (biliup-relay lib)
S1=0  ok.   6 passed; 0 failed; 0 ignored   (phase1_lifecycle)
S2=0  ok.   1 passed / 0 failed             (relay_foundation)
S3=0  ok.   1 passed / 0 failed             (serve_on_listener)
S4=0  ok.  12 passed / 0 failed             (permissions)
S5=0  cargo check --locked --workspace --all-targets
S6=0  libsqlite3-sys 恰好 1 次
S7=0  无 native-tls / openssl-sys
冻结链整体 exit=0（233s，workspace 全量重编）
```

单独 check（先 `touch crates/biliup-relay/src/lib.rs` 再跑）：

```
CARGO_INCREMENTAL=0 cargo check --locked -p biliup-relay --all-targets | grep -cE '^(warning|error)'
0
```

git 核验：

```
git diff --check 574db234..HEAD   -> exit 0
git status --porcelain            -> 空
git diff --name-only 574db234..HEAD -> 7 文件，全部在白名单
```

五次复测（提交后）：

```
RUN1 exit=0 sec=26  ok. 522 / ok. 6 / 0   (首跑含全量重编)
RUN2 exit=0 sec=12  ok. 522 / ok. 6 / 0
RUN3 exit=0 sec=12  ok. 522 / ok. 6 / 0
RUN4 exit=0 sec=12  ok. 522 / ok. 6 / 0
RUN5 exit=0 sec=12  ok. 522 / ok. 6 / 0
```

## 3. 资源治理核查

| 项 | 结果 |
|---|---|
| `CARGO_INCREMENTAL=0` | 本轮所有 cargo 命令显式设置，无 `target/debug/incremental` 新增 |
| 复用构建目录 | `target/debug/build/` 未删除、未清理 |
| `~/.config/bilistream/keys/` | 冻结链前 **53** → 后 **53**；复测前 53 → 后 53（delta **0**） |
| 密钥隔离 | `BILISTREAM_KEY_FILE=/tmp/p201-r3-keys/master.key`，结束即 `rm` + `rmdir`，目录不存在 |
| 残留进程 | `pgrep -x sleep` 无输出；僵尸进程 0 |
| 仓库/临时残留 | `.work3/` 已删；`/tmp/p201-r3-*` 已清；`git status` 空 |

## 4. 产物

- `docs/work/P2-01/report-r3.md`
- `.work/runs/P2-01.builder.3.json`（attempt 3，含完整命令/退出码/治理数据）

## 需要你决定

1. **`app_state.rs` 双发按“保留 + 注释”处理**（审查允许的选项之一）。若你仍要求严格单一总线，需要同时把 STATUS 的发布从 AppState 内迁出、并改 `app_state.rs` 3 个既有测试——属扩大范围，需另开指令。
2. **panic 未兜底**（置位 `cleaned` 前 panic 会让 `cleanup_pending` 永真），按本轮边界未动。

风险：真实联网转播/推流未验证；非 Linux 目标未编译。跳过的是 `run_bilistream` 联网路径与 Windows 构建。
