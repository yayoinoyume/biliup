## P1-05 独立放行报告（r2 复审）

**结论：PASS　绑定提交：`574db234c41f341301f4297125ebe18394bcc3de`**

- 隔离 worktree：`/home/<user>/.lody/repos/github---yayoinoyume---biliup/worktrees/<SESSION_ID>`（会话分支重命名为 `verify/p1-05`，验前已 `git checkout --detach 574db23`）
- 基准：`f694b99dfd1f4153fa1e8d034bcd34d95def3e39`

### 1. 环境
| 项 | 值 |
|---|---|
| 机器 | LAPTOP-PP66IJ89-WSL2，`Linux 6.18.58.1-microsoft-standard-WSL2 x86_64` |
| rustc / cargo | 1.100.0 (0ef1bc386 2026-11-09) / 1.100.0 (3acc79c0c 2026-11-05) |
| node / npm | v26.13.1 / 12.2.2 |
| rg | ripgrep 15.2.0 |

前端产物构建（验前补齐，均在 `.gitignore` 内）：`npm ci` exit=0（11s，附 4 个 install-scripts 被拦警告，不影响构建）、`npm run build` exit=0（18s）；生成 `out/`（18M）与 `resources/editor/export-runtime.js`（1211783 B）。

### 2. 绑定与指纹（验前 / 验后两次一致）
```
git rev-parse HEAD                                            = 574db234c41f341301f4297125ebe18394bcc3de
git merge-base f694b99... HEAD                                = f694b99dfd1f4153fa1e8d034bcd34d95def3e39
git diff f694b99...574db23 | sha256sum (验前)                 = 40e2e2568b4998ff060b0503ae3fc590bd9135a0799805267ecd5bd8a8c86b86
git diff f694b99...574db23 | sha256sum (验后，验收跑完再算)   = 40e2e2568b4998ff060b0503ae3fc590bd9135a0799805267ecd5bd8a8c86b86
冻结命令原文（387 字节，无尾换行）sha256                     = 5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79
```
指纹与期望值一致，`verify_hash` 未变。

### 3. 白名单与依赖红线（全部通过）
`git diff --stat f694b99..574db23` → **12 files changed, 6518 insertions(+), 21 deletions(-)**
```
compat/cluster.rs 122 … compat/history.rs +117 … compat/mod.rs +1 -3 … compat/notify.rs +30 -2
compat/priority.rs -4（已彻底删除） … compat/webui.rs +149 -2 … config.rs +1 -1 … lib.rs +170 -4
plugins/ffmpeg.rs +27 … runtime.rs +5601 … storage/mod.rs +2 … tests/phase1_lifecycle.rs +303
```
- 白名单：`crates/biliup-relay/src/**`、`crates/biliup-relay/tests/**` → **100% 命中**（越界比对输出 `ALL_IN_WHITELIST`）
- 禁改路径：`Cargo.lock`、根 `Cargo.toml`、`crates/biliup-relay/Cargo.toml`、`crates/biliup-cli/**`、`app/**`、`tauri-app/**` → `NONE_TOUCHED`
- `compat/priority.rs`：工作树中不存在（`ls` 无此文件，diff 中为纯删除 `0 4`）
- `rg 'textwrap'` / `winapi|windows[-_]sys` / `#\[ignore\]` 于 `crates/biliup-relay` → 均 **NONE**
- `runtime.rs` 中 `current_exe|global_paths` → **NONE**
- `lib.rs` 中 `^#!\[`（crate 级 allow）→ **NONE**

### 4. 冻结验收命令（原样执行，串行）
```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```
**退出码 0，总耗时 334 s**（`FROZEN_EXIT=0 FROZEN_DURATION=334s`），关键输出：
```
Running unittests src/lib.rs (biliup_relay)
test result: ok. 509 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 10.57s
Running tests/phase1_lifecycle.rs
test result: ok. 3 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.36s
Doc-tests biliup_relay
test result: ok. 0 passed; 0 failed; 0 ignored; ... finished in 0.00s
Running tests/relay_foundation.rs
test result: ok. 1 passed; 0 failed; 0 ignored; ... finished in 0.32s
Running tests/serve_on_listener.rs
test result: ok. 1 passed; 0 failed; 0 ignored; ... finished in 0.19s
Running unittests src/lib.rs (biliup_cli)
test result: ok. 12 passed; 0 failed; 0 ignored; 0 measured; 1240 filtered out; finished in 1.40s
Finished `dev` profile [unoptimized + debuginfo] target(s) in 1m 04s   ← cargo check --workspace --all-targets
```
- relay 合计 **512 passed / 0 failed / 0 ignored**（509 lib + 3 integration），满足 ≥507
- `cargo check --locked --workspace --all-targets`：**0 error**；告警全部来自白名单外历史代码（`biliup-cli` lib 7 条 unreachable call、`danmaku` manifest 1 条 unused dependency），无 relay 告警
- 尾部断言：`libsqlite3-sys`=1、`native-tls|openssl-sys`=ABSENT（命令通过）

### 5. `biliup-relay` 自身 0 warning（真实重编译证据）
`touch crates/biliup-relay/src/lib.rs`（仅 mtime，内容不变，`git status` 仍为空）后重跑：
```
$ cargo check --locked -p biliup-relay --all-targets
    Checking biliup-relay v1.3.5 (.../6260a8ce-.../crates/biliup-relay)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 1.40s
CHECK_EXIT=0 DURATION=2s  lines=2  warning_lines=0  error_lines=0
```

### 6. 连续 5 次稳定性复测（`cargo test --locked -p biliup-relay`）
| 轮次 | exit | 耗时 | lib | integration | doc |
|---|---|---|---|---|---|
| 1 | 0 | 14s | 509 passed | 3 passed | 0 |
| 2 | 0 | 11s | 509 passed | 3 passed | 0 |
| 3 | 0 | 11s | 509 passed | 3 passed | 0 |
| 4 | 0 | 12s | 509 passed | 3 passed | 0 |
| 5 | 0 | 11s | 509 passed | 3 passed | 0 |

每轮均 `0 failed; 0 ignored`，**5/5 全绿**，总耗时 59 s。

### 7. 残留资源检查（复测结束后）
```
pgrep -x -a sleep           → NO sleep process
ps | grep ' sleep 1000$'    → NONE
ps -eo stat,pid,ppid,comm | awk '$1 ~ /^Z/' → 空（无僵尸）
PPID=1 且 cmd 匹配 biliup_relay/phase1_lifecycle → 空（无孤儿）
```

### 8. 验后洁净复核
```
git rev-parse HEAD                 = 574db234c41f341301f4297125ebe18394bcc3de  （未漂移）
git diff ... | sha256sum           = 40e2e2568b4998ff060b0503ae3fc590bd9135a0799805267ecd5bd8a8c86b86  （未漂移，同验前）
git status --porcelain             = 空
```
未在仓库内写入任何 `docs/` 或未 gitignore 文件；未改代码、未提交、未 push。

---

**未核 / 风险**：未验证真实 run_bilistream 联网转播与 10 s 监控停机超时分支（任务书冻结命令未覆盖，且禁触网）；`npm ci` 拦截了 esbuild 等 postinstall 脚本但 `npm run build` 仍成功，仅影响前端产物构建路径，不在验收范围。
