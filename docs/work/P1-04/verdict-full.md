**{"task":"P1-04","verdict":"PASS","sha":"f694b99dfd1f4153fa1e8d034bcd34d95def3e39","base_sha":"991efb133b7d3156e19910b0a1a03338bd8afeb3","diff_fingerprint":"868602a8cb5468c61511e40482a0ed4a7e0a3e5552148590152af94cfba854a5","frozen_cmd_sha256":"5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79","exit_code":0,"biliup_relay_passed":453,"biliup_relay_failed":0,"biliup_relay_ignored":0,"stress_runs":5,"stress_passed":5,"relay_foundation_passed":1,"serve_on_listener_passed":1,"permissions_passed":12,"libsqlite3_sys_count":1,"forbidden_tls_count":0,"biliup_relay_warnings":0,"whitelist_ok":true,"worktree_clean":true,"duration_sec":450,"timestamp":"2026-11-24T03:43:43Z"}**

# 放行报告 P1-04（D 组 FFmpeg 推流与优先级引擎迁入）

## 结论
**PASS**。在分离 HEAD（`f694b99…`）上，`git status --porcelain` 全程为空、diff 指纹与派发值逐字节一致，冻结验收命令（SHA256 = `5e10d3ba…`）原样串行执行 **exit 0**，各段计数全部达到验收标准，5 次并发稳定性复测 5/5 全绿。

## 1. Git 绑定与白名单
| 项 | 实测 | 期望 | 结果 |
|---|---|---|---|
| `git rev-parse HEAD` | `f694b99dfd1f4153fa1e8d034bcd34d95def3e39` | 同 | ✅ |
| `git merge-base 991efb1… f694b99…` | `991efb133b7d3156e19910b0a1a03338bd8afeb3` | 同 | ✅ |
| `git diff 991efb1..f694b99 \| sha256sum` | `868602a8cb5468c61511e40482a0ed4a7e0a3e5552148590152af94cfba854a5` | 同 | ✅ |
| `git status --porcelain`（跑前/跑后） | 空 | 空 | ✅ |
| `git diff --stat`（未暂存） | 空 | 空 | ✅ |
| `.work/` 残留 | 无（跑后已删） | 无 | ✅ |

改动清单（5 个文件，全部命中白名单 `crates/biliup-relay/src/**`）：
```
crates/biliup-relay/src/compat/webui.rs     |   69 +
crates/biliup-relay/src/lib.rs              |    4 +-
crates/biliup-relay/src/plugins/ffmpeg.rs   | 4753 +++++++++++++++++++-
crates/biliup-relay/src/plugins/mod.rs      |    4 +-
crates/biliup-relay/src/plugins/priority.rs |  617 +
 5 files changed, 5438 insertions(+), 9 deletions(-)
```
`git diff --name-only` 中 **无** `Cargo.lock` / `Cargo.toml`（`rg Cargo` 无命中）→ 零依赖改动成立。

## 2. 冻结验收命令（原文 + 校验）
写入文件（无尾换行）后逐字节校对：`wc -c = 387`，`sha256sum = 5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79`（与派发值相同），`od -c` 尾部确认无 `\n`。

```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```
执行方式：`export PATH="$HOME/.cargo/bin:$PATH"` 后 `timeout 1800 bash <冻结命令文件>`（命令内容零改动，仅整体加超时包装）。**退出码 0**，耗时 **343.4s**（2026-11-24T03:36:39Z → 03:42:22Z）。

### 实测计数（原样日志行）
```
test result: ok. 453 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 10.75s   # biliup-relay --lib
test result: ok. 0 passed; 0 failed; 0 ignored; ...                                                  # biliup-relay Doc-tests
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.38s        # relay_foundation
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.20s        # serve_on_listener
test result: ok. 12 passed; 0 failed; 0 ignored; 0 measured; 1240 filtered out; finished in 1.40s    # biliup-cli --lib permissions
```
- `cargo test -p biliup-relay`：**453 passed / 0 failed / 0 ignored**，= 407 + 37（ffmpeg）+ 9（priority），满足 ≥453。
- `cargo check --locked --workspace --all-targets`：**0 error**（exit 0）。
- `libsqlite3-sys` = **1**；`native-tls|openssl-sys` = **0**。

## 3. 并发稳定性复测（`cargo test --locked -p biliup-relay --lib` ×5，串行）
| run | exit | 耗时 | test result |
|---|---|---|---|
| 1 | 0 | 11s | 453 passed; 0 failed; 0 ignored |
| 2 | 0 | 10s | 453 passed; 0 failed; 0 ignored |
| 3 | 0 | 11s | 453 passed; 0 failed; 0 ignored |
| 4 | 0 | 10s | 453 passed; 0 failed; 0 ignored |
| 5 | 0 | 11s | 453 passed; 0 failed; 0 ignored |

5/5 全绿，每次 `test … ok` 行数 453、`FAILED` 行 0。

## 4. 静态洁净核验
`cargo clean -p biliup-relay && cargo check --locked -p biliup-relay --all-targets` → `Finished dev profile` exit 0，日志中 `^warning` 命中数 **0**（重新 `Checking biliup-relay v1.3.5` 后无告警）。

| 检查项 | 命令 | 命中 |
|---|---|---|
| `ffmpeg.rs`/`priority.rs` `current_exe` | `rg -c current_exe …` | 0 |
| `ffmpeg.rs` `global_paths` | `rg -c global_paths …` | 0 |
| 全 `crates/biliup-relay` `#[ignore` | `rg -c '#\[ignore' -g '*.rs'` | 0 |
| 全 `crates/biliup-relay` `winapi|windows_sys|windows-sys` | `rg -c` | 0 |
| `lib.rs` crate 级 `#![allow(dead_code)]` | `rg -n '^#!\[allow\(dead_code\)\]'` | 无（文件头只有 `pub mod …` / `pub(crate) use compat::{cluster, history, webui};`） |
| `#![allow(dead_code)]` 全 crate 级 | 无 | 门限满足 |
| `ffmpeg.rs` `#[cfg(windows)]`/`#[cfg(target_os="windows")]` 块 | `rg -c` | 2（仅 `std::process::Command`） |

收尾复核：`git status --porcelain` 为空，`git diff 991efb1..HEAD | sha256sum` 仍为 `868602a8…`，`HEAD^{tree}` = `6a5ceaad0e8249b39a2313f905c7b5de1a10d892`。

## 5. 环境
- 机器：`LAPTOP-PP66IJ89`（WSL2；派发名 `LAPTOP-PP66IJ89-WSL2`）
- 隔离 worktree：`/home/<user>/.lody/repos/github---yayoinoyume---biliup/worktrees/<SESSION_ID>`，`git checkout --detach f694b99…`（分支名已由 `session/13814627` 改为 `verify/P1-04-f694b99`，之后处于分离 HEAD）
- `rustc 1.100.0 (0ef1bc386 2026-11-09)` / `cargo 1.100.0 (3acc79c0d 2026-11-05)` / `node v26.13.1` / `npm 12.2.2`
- 前置产物：跑前缺 `out/` 与 `resources/editor/export-runtime.js`，执行 `timeout 300 npm ci`（11.2s，609 包）→ `timeout 300 npm run build`（19.8s）后二者生成；均为 gitignore 产物，未污染 `git status`
- 工作树状态：跑前/跑后 `git status --porcelain` 均为空；临时文件全部经 `.work/`，结束用 `find -delete` + `rmdir` 清理（未用 `rm -rf`）

## 6. 需要你知道的两点（不影响 PASS 判定）
1. `cargo check --locked --workspace --all-targets` 有 **8 条告警但 0 错误**，全部在白名单外且本 diff 未触及：`crates/biliup-cli`（`unreachable_code` 7 条，`src/server/api/clips.rs:677`、`editor.rs:369/504` 等）+ `crates/danmaku`（`unused dependency nom`）。验收标准对该段只要求零错误，`biliup-relay` 自身为 0 warning。
2. 放行记录未落盘到仓库内：该仓库（含 bare 与各 worktree）当前**不存在 `docs/` 目录**，且 `docs/` 未被 gitignore，写入会污染后续 `git status --porcelain` 判据。故按派发要求由编排者从本回复归档至 `docs/work/P1-04/verdict.jsonl` 与 `verdict-full.md`。

**PASS 绑定**：`f694b99dfd1f4153fa1e8d034bcd34d95def3e39` + `verify_hash 5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79` + `diff 868602a8cb5468c61511e40482a0ed4a7e0a3e5552148590152af94cfba854a5`。

未做：未在基准提交 `991efb1` 上复跑（既有 PASS 记录，非本次派发范围）。风险：`cargo clean -p biliup-relay` 报告 “Removed 0 files”（target 布局为 `target/debug/build/…`），但随后 `Checking biliup-relay` 为全新编译，0 warning 结论仍成立。
