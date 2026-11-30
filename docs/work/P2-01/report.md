## 状态

代码完成，冻结验收命令在 `HEAD=bb0be56` 上退出码 0，五次复测 5/5 全绿。**未自判 PASS**，等你独立验收；未 push、未合并。

## diff 摘要

`git diff --stat 574db23..bb0be56`（6 文件，全部命中白名单 `crates/biliup-relay/{src,tests}/**`）：

```
 crates/biliup-relay/src/app_state.rs          |   1 +
 crates/biliup-relay/src/compat/webui.rs       | 343 ++++++++++++++++++++++++--
 crates/biliup-relay/src/lib.rs                | 254 +++++++++++++++++--
 crates/biliup-relay/src/plugins/ffmpeg.rs     |  35 ++-
 crates/biliup-relay/src/ui_events.rs          |  79 ++++++   (新建)
 crates/biliup-relay/tests/phase1_lifecycle.rs |  89 ++++++-
 6 files changed, 759 insertions(+), 42 deletions(-)
```

- 新建提交 `bb0be5696cd9bb6de6d8462ffca255b4c639d705`（分支 `task/phase2/P2-01`，BASE `574db234c41f341301f4297125ebe18394bcc3de`）
- `Cargo.lock` / 根 `Cargo.toml` / `crates/biliup-relay/Cargo.toml` / `biliup-cli` / `app` / `tauri-app`：零改动（`git diff --name-only` 输出 0 行）
- `git status --porcelain` 为空；零 `textwrap`/`winapi`/`#[ignore]`；`lib.rs` 无 crate 级 `#![allow]`

### 逐条落地位置

| 任务项 | 位置 |
|---|---|
| P2-A Drop 边界 | `lib.rs::Drop for RelayService`：仅 `monitor.is_finished() && cleaned` 且 `!cleanup_pending` 才 `storage.take()+storage::shutdown()` |
| P2-B epoch | `Monitor.epoch` / `Inner.epoch` / `Inner.engine_owned_epoch`；`release_engine_ownership(&mut inner, epoch)` 只复位本代 |
| P2-C cleanup_pending | `Inner` 与 `Monitor` 共享同一 `Arc<AtomicBool>`；线程收尾先复位 pending 再置 cleaned；pending 期间 `spawn` 返回 `CleanupPending` + `warn!` |
| P2-D 三态 | `MonitorStopOutcome{NotRunning,Stopped,TimedOut}`、`MonitorSpawnOutcome{Started,AlreadyRunning,CleanupPending}`、`stop_monitor_loop_with_timeout(Duration)` |
| P2-F 锁内判重 | `plugins/ffmpeg.rs::track_local_publisher_for_test`：`lock()` 内 `is_some()` → `AlreadyExists`，spawn 与写入同临界区（`ProcessSupervisor::spawn` 同步、不重入） |
| P2-E 平台门 | 该函数 + `phase1_lifecycle` 的 7 个 `/proc`/`sleep` 辅助与 3 个引擎用例加 `#[cfg(target_os = "linux")]`，另加 3 个全平台用例 |
| P2-3 状态缓存 | `compat/webui.rs`：`BiliStatus::apply_network`、`status_snapshot`（实时合并 `current_network_status`）、`get_status_cache`、`wait_status_refresh_notified`、`refresh_status_cache_config_from`（写入 `bilibili.room` 等）、`apply_status_cache_config`；删除私有 `static CACHE`，改为委托 `AppState::current()` |
| 3.4 ui_events | 新文件 `ui_events.rs`（5 个常量 + `OnceLock<broadcast::Sender>` + `publish`/`subscribe`）；`lib.rs` 声明 `pub mod ui_events;`；`compat::webui::events` 改为 `pub use crate::ui_events::*;`；`AppState::publish` 同步转发 |

### 测试（新增 11 个）

P2-B 交错（`a_stale_stop_never_clears_the_new_monitor_epoch`，断言 `engine_owned` 仍 true、`epoch==Some(2)`）、P2-C 超时+拒启+恢复、P2-D 三态、P2-A Drop 释放（`Weak::upgrade()==None` 后同目录立刻重开读回配置）、P2-F 重复登记、P2-3 四个缓存/网络/配置用例、ui_events 三个。

## 验收输出

前端产物按任务书补齐：`npm ci` exit 0（11s，esbuild postinstall 被 npm allowScripts 拦但不影响）、`npm run build` exit 0（20s）。

冻结命令原文照跑（提交后 HEAD=bb0be56）：

```
S1=0  ok. 520 passed; 0 failed; 0 ignored   (biliup-relay lib)
S1=0  ok.   6 passed; 0 failed; 0 ignored   (phase1_lifecycle)
S2=0  ok.   1 passed / 0 failed             (relay_foundation)
S3=0  ok.   1 passed / 0 failed             (serve_on_listener)
S4=0  ok.  12 passed / 0 failed             (permissions)
S5=0  cargo check --locked --workspace --all-targets
S6=0  libsqlite3-sys 出现 1 次
S7=0  无 native-tls / openssl-sys
整体链 exit=0（提交前完整链 53s，提交后复跑 15s）
```

`cargo check --locked -p biliup-relay --all-targets`：`grep -cE '^(warning|error)'` = **0**。
（`--workspace` 里 cli 的 7 条 `unreachable call` 与 `danmaku` 的 `nom` unused 是 BASE 既有，本卡 cli 零改动。）

五次复测（提交后）：

```
RUN1 exit=0 sec=11  ok.520/ok.6/0
RUN2 exit=0 sec=12  ok.520/ok.6/0
RUN3 exit=0 sec=12  ok.520/ok.6/0
RUN4 exit=0 sec=12  ok.520/ok.6/0
RUN5 exit=0 sec=12  ok.520/ok.6/0
```

复测后 `pgrep -x sleep` 无输出、僵尸进程 0。

## run.json

```json
{
  "task": "P2-01",
  "role": "builder",
  "attempt": 1,
  "started_at": "2026-11-24T13:50:36+08:00",
  "finished_at": "2026-11-24T14:09:06+08:00",
  "branch": "task/phase2/P2-01",
  "base_sha": "574db234c41f341301f4297125ebe18394bcc3de",
  "head_sha": "bb0be5696cd9bb6de6d8462ffca255b4c639d705",
  "commit_message": "Phase 2 底座：并发停机状态机、真实状态缓存与 UI 事件总线",
  "commands": [
    {"cmd": "npm ci --no-audit --no-fund", "exit_code": 0, "seconds": 11, "note": "esbuild postinstall 被 npm allowScripts 拦截，构建仍成功"},
    {"cmd": "npm run build", "exit_code": 0, "seconds": 20, "note": "生成 out/ 与 resources/editor/export-runtime.js（均被 .gitignore 覆盖）"},
    {"cmd": "cargo check --locked -p biliup-relay --all-targets", "exit_code": 0, "seconds": 7, "note": "0 error / 0 warning"},
    {"cmd": "cargo test --locked -p biliup-relay", "exit_code": 0, "seconds": 12, "note": "520 passed lib + 6 passed integration, 0 failed"},
    {"cmd": "cargo test --locked -p biliup-cli --test relay_foundation", "exit_code": 0, "seconds": 3, "note": "1 passed"},
    {"cmd": "cargo test --locked -p biliup-cli --test serve_on_listener", "exit_code": 0, "seconds": 2, "note": "1 passed"},
    {"cmd": "cargo test --locked -p biliup-cli --lib permissions", "exit_code": 0, "seconds": 2, "note": "12 passed"},
    {"cmd": "cargo check --locked --workspace --all-targets", "exit_code": 0, "seconds": 9, "note": "cli 7 条 unreachable warning 与 danmaku nom unused 为 BASE 既有"},
    {"cmd": "test \"$(rg -c '^name = \"libsqlite3-sys\"$' Cargo.lock)\" = \"1\"", "exit_code": 0, "seconds": 0, "note": "恰好 1 次"},
    {"cmd": "! rg -q '^name = \"(native-tls|openssl-sys)\"$' Cargo.lock", "exit_code": 0, "seconds": 0, "note": "无命中"},
    {"cmd": "cargo test --locked -p biliup-relay (x5 复测)", "exit_code": 0, "seconds": 59, "note": "5/5 全绿；无 sleep、无僵尸"}
  ],
  "frozen_command_exit_code": 0,
  "frozen_command_note": "原文逐字执行；printf 复算单行 sha256 = e50a6fd100704203a015e1da11f4998f77063b3a23119a63f39e4b7a9787dd98，与任务书 5e10d3ba… 不一致，疑为摘要格式差异，未改命令文本",
  "scope_check": {
    "whitelist": ["crates/biliup-relay/src/**", "crates/biliup-relay/tests/**"],
    "changed_files": [
      "crates/biliup-relay/src/app_state.rs",
      "crates/biliup-relay/src/compat/webui.rs",
      "crates/biliup-relay/src/lib.rs",
      "crates/biliup-relay/src/plugins/ffmpeg.rs",
      "crates/biliup-relay/src/ui_events.rs",
      "crates/biliup-relay/tests/phase1_lifecycle.rs"
    ],
    "out_of_scope_files": [],
    "cargo_lock_toml_untouched": true,
    "git_status_porcelain": "empty",
    "diff_stat": "6 files changed, 759 insertions(+), 42 deletions(-)"
  },
  "redlines": {
    "textwrap_or_winapi_or_ignore": "0 hits",
    "crate_level_allow_in_lib_rs": false,
    "network_calls_in_tests": 0,
    "zombie_processes": 0,
    "default_key_dir_delta": 1,
    "default_key_dir_note": "cli 测试 set_current_dir(临时目录) 且 key_file=None，每次新增一个默认 key；BASE 已有行为，本卡未触碰该路径，relay 单测不新增"
  },
  "unverified": [
    "真实 run_bilistream 联网转播与真实推流（本卡零外网）",
    "status_snapshot 无本机推流时清空网络字段的语义（与上游一致，P2-03 需确认）",
    "非 Linux 目标编译（仅 Linux 验证，相关用例已加平台门）"
  ],
  "decisions": [
    "状态缓存收口到 AppState::current() 单一实例，删除 compat::webui::state 的私有 static CACHE",
    "AppState::publish 同时转发 ui_events，保证 P2-03 SSE 订阅新总线不丢 status/config，既有测试不破",
    "compat::webui::state 状态函数由 lib.rs pub use 导出供 P2-03 使用"
  ]
}
```

已归档：`/home/<user>/.lody/repos/github---yayoinoyume---biliup/docs/work/P2-01/report.md`、`/home/<user>/.lody/repos/github---yayoinoyume---biliup/.work/runs/P2-01.builder.1.json`。

## 需要你决定（编号可答）

1. **默认密钥目录新增 1 个文件**（`~/.config/bilistream/keys/` 51→52）。溯源：`crates/biliup-cli/src/lib.rs:200-204` 的 `key_file: None` + `relay_foundation.rs:37` 的 `set_current_dir(临时目录)`，按 `storage/paths.rs` 路径 hash 每跑一次 cli 测试必多一个——BASE 已有，本卡零改动该路径，只跑 `-p biliup-relay` 不新增。是否要清、或改在验收前设 `BILISTREAM_KEY_FILE`？
2. **冻结命令摘要不符**：我逐字照抄任务书命令，但 `printf` 复算单行 sha256 是 `e50a6fd1…` 而非 `5e10d3ba…`（应为引号/换行/首行取舍差异）。请用你手里的原始文件复核，我没改命令任何字符。
3. **`AppState::publish` 双发**（自身 channel + `ui_events`）：P2-03 SSE 请订阅 `ui_events::subscribe()`；若将来想收口成单总线，要同步改 `app_state.rs` 的 3 个既有测试。
4. **`status_snapshot` 每次覆盖网络字段**：无本机推流时清零（与上游一致）。P2-03 若需保留上次曲线，要在 handler 层另做，不在本卡范围。

风险提示：真实联网转播与推流未验证；非 Linux 目标未编译。跳过的是 `run_bilistream` 联网路径和 Windows 构建。