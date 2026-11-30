## VERDICT: PASS

```json
{"task_id":"P1-02","verdict":"PASS","sha":"24e48cf5a5473955365780d16c450e13d79b980a","base_sha":"6e7276aa4e7ff955df39b862d7b456d43995a2aa","diff_fingerprint":"2bfadf722c3faf9e9d5ea662575837aca2d52ddc8a959b9285001441b946a9b3","cmd_sha256":"5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79","exit_code":0,"elapsed_secs":394.6,"tests_summary":"relay 211 passed/0 failed/0 ignored; relay_foundation 1 passed; serve_on_listener 1 passed; permissions 12 passed; cargo check --workspace --all-targets 0 error","whitelist_ok":true,"worktree_clean":true,"env":"LAPTOP-PP66IJ89 WSL2 Linux 6.18.58.1-microsoft-standard-WSL2 x86_64; rustc/cargo 1.100.0 ($HOME/.cargo/bin); node v26.13.1; npm 12.2.2; rg 15.2.0; cmake 4.2.3; worktree /home/<user>/.lody/repos/github---yayoinoyume---biliup/worktrees/<SESSION_ID> @ detached 24e48cf; out/ + resources/editor/export-runtime.js 由 npm ci + npm run build 重建（gitignore）","timestamp":"2026-11-24T01:08:41Z","notes":"serve_on_listener（白名单外、已知 P2-3）仍向真实 $HOME/.config/bilistream/keys 落 1 个密钥文件；单独复跑 relay_foundation 前后 keys 目录不变，属非阻断观测"}
```

---

## 一、检出与完整性核验（全部通过）

| 检查项 | 期望 | 实测 | 结论 |
|---|---|---|---|
| `git rev-parse HEAD` | `24e48cf5…980a` | `24e48cf5a5473955365780d16c450e13d79b980a` | ✅ |
| `git merge-base base..HEAD` | `6e7276aa…a2aa` | `6e7276aa4e7ff955df39b862d7b456d43995a2aa` | ✅ |
| `git status --porcelain`（检出后 / 验收后 / 归属实验后） | 空 | 0 行（3 次均空） | ✅ |
| `git diff base..sha | sha256sum` | `2bfadf72…a9b3` | `2bfadf722c3faf9e9d5ea662575837aca2d52ddc8a959b9285001441b946a9b3`（验收后复算同值，未漂移） | ✅ |
| 冻结命令文本 SHA256（无末尾换行） | `5e10d3ba…8a79` | `5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79` | ✅ |
| 白名单命中 | 仅 5 类路径 | 29 个文件全部落于 `Cargo.lock`、`crates/biliup-relay/Cargo.toml`、`crates/biliup-relay/src/**`、`crates/biliup-relay/tests/**`（本次改动未触 `tests/`）、`crates/biliup-cli/tests/relay_foundation.rs` | ✅ |

`git diff --stat`：29 files changed, 8927 insertions(+), 67 deletions(-)。
`task/phase1/P1-02` 分支指针 = `24e48cf…980a`（与本 PASS 绑定 SHA 一致）。

## 二、环境与前置

```
rustc 1.100.0 (0ef1bc386 2026-11-09)
cargo 1.100.0 (3acc79c0c 2026-11-05)
node v26.13.1 / npm 12.2.2 / ripgrep 15.2.0 / cmake 4.2.3
Linux LAPTOP-PP66IJ89 6.18.58.1-microsoft-standard-WSL2 x86_64 GNU/Linux
```
`out/` 与 `resources/editor/export-runtime.js` 初始均缺失 → 按任务书执行 `timeout 300 npm ci`（exit 0，609 packages）+ `timeout 300 npm run build`（exit 0，Next.js 16.3.5 编译成功）；构建后 `git status --porcelain` 仍为 0 行、diff 指纹未变。

## 三、冻结命令原样执行（`NO_COLOR=1`，`timeout 1800`）

命令（与冻结文本逐字节一致）：
```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```
`START 2026-11-24T01:02:06Z` → `END 2026-11-24T01:08:41Z`，`WALL=394.60`，**`FINAL_EXIT=0`**。

各段实测原始汇总（逐条串行，未并行）：

| 段 | 原始汇总行 | 退出 | 要求 |
|---|---|---|---|
| `biliup-relay` | `test result: ok. 211 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 10.25s` | 0 | ≥200 passed / 0 failed / 0 ignored ✅ |
| （doc-tests 同段） | `test result: ok. 0 passed; 0 failed; 0 ignored; …` | 0 | — |
| `relay_foundation` | `test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.31s` | 0 | 1 passed ✅ |
| `serve_on_listener` | `test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.19s` | 0 | 1 passed ✅ |
| `permissions` | `test result: ok. 12 passed; 0 failed; 0 ignored; 0 measured; 1240 filtered out; finished in 1.51s` | 0 | 12 passed ✅ |
| `cargo check --locked --workspace --all-targets` | `Finished dev profile [unoptimized + debuginfo] target(s) in 1m 24s` | 0 | 0 error ✅ |

B 组迁入测试实测分布：`plugins::bilibili` 16 + `plugins::danmaku` 28（其中 `danmaku::warning` 12）+ `plugins::danmaku_client` 42 = **86**，与 INV-P1-A2 盘点完全吻合；全仓 `crates/biliup-relay` 无 `#[ignore]`（`rg -c '#\[ignore'` 无匹配），`lib.rs` 顶部已无全 crate `#![allow(dead_code)]`。

`relay_foundation` 输出证据：两个实例（`127.0.0.1:36889` 与 `127.0.0.1:38323`）各自 `routes initialized` 并 `Deletion task cancelled on shutdown`，**全程无 `WARN` 级日志**（无单进程单例冲突告警）。

`cargo check` 仅 7 条既有 `unreachable_code` 警告（`crates/biliup-cli/src/server/api/*`，白名单外，非本任务引入），另有 `danmaku` crate 的 `unused dependency nom` 提示，均为非错误。

## 四、依赖红线实测

| 项 | 要求 | 实测 |
|---|---|---|
| `libsqlite3-sys` | = 1 | **1** ✅ |
| `native-tls` | = 0 | **0** ✅ |
| `openssl-sys` | = 0 | **0** ✅ |
| 禁引入 `zip`/`open`/`textwrap`/`ksni`/`trayicon` | 0 | **0/0/0/0/0** ✅（base 与 HEAD 同为 0） |
| `winapi` | 任务书点名严禁引入 | HEAD = 1，但 **base 同为 1**（`winapi 0.3.9` 既有传递依赖），非本任务新增 |

`Cargo.lock` 仅 `+12` 行、无新增包条目（只补 `biliup-relay` 依赖列表与 `tokio-tungstenite` 的 `webpki-roots` 依赖项）。`crates/biliup-relay/Cargo.toml` 中 `tokio-tungstenite` 为 `default-features = false, features = ["connect","handshake","rustls-tls-webpki-roots"]`，符合 rustls 红线。

## 五、观测项与风险（不阻断）

1. **`serve_on_listener`（白名单外）仍写真实 `$HOME`**：冻结命令跑完后 `$HOME/.config/bilistream/keys` 由 28 → 29 个文件，新增 `41c2510b….key`（mtime 09:04:56.99，该测试日志时间 09:04:56）。为做归属证明，单独复跑两组：`relay_foundation` 前后均为 29 个、目录 md5 相同（`6cfb644e…`，未写入）；`serve_on_listener` 前后 29 → 30（写入 `e19def6e….key`）。**结论：污染源是白名单外的 `serve_on_listener`（审查报告 P2-3 已知项），`relay_foundation` 已通过 `BILISTREAM_KEY_FILE` 完全隔离**，满足验收标准第 3 条。
2. 本次验收在真实 `$HOME/.config/bilistream/keys` 共产生 **2 个**孤儿密钥文件（1 个来自冻结命令、1 个来自归属实验）。
3. 未覆盖（不在冻结验收范围，故未判定）：`RelayBiliCredentials` 明文 `Serialize` 是否移除、`compat/*` 中文阶段标注、以及"依赖最小化"是否最优（本次新增 `anyhow/brotli/byteorder/flate2/futures-util/qrcode/reqwest-middleware/reqwest-retry/serde_urlencoded` 与 `reqwest` `multipart`，均在白名单文件内，非红线项）。
4. 验收过程全程只读，未改任何源码、测试、命令。
