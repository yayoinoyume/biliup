## 放行结论：**FAIL** — 冻结验收命令在按指令原样执行时退出码 `101`，且可复现地非确定性失败（17 次执行中 2 次失败）

```
{"task":"P1-03","verdict":"FAIL","sha":"b070dd0a675d3b73cecd91c499e0ff7c068ab8db","base_sha":"24e48cf5a5473955365780d16c450e13d79b980a","diff_fingerprint":"3adf7cc65a670489aa1e325e262f8c150f717c09913bd43a28eb85fd40c1de9f","frozen_cmd_sha256":"5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79","exit_code":101,"biliup_relay_passed":406,"biliup_relay_failed":1,"biliup_relay_ignored":0,"relay_foundation_passed":1,"serve_on_listener_passed":1,"permissions_passed":12,"libsqlite3_sys_count":1,"forbidden_tls_count":0,"biliup_relay_warnings":0,"whitelist_ok":true,"worktree_clean":true,"duration_sec":39,"timestamp":"2026-11-24T02:16:06Z"}
```

---

# P1-03 独立放行验收报告

## 0. 环境与绑定

| 项 | 值 |
|---|---|
| 机器 | `LAPTOP-PP66IJ89-WSL2`，Ubuntu 26.04 LTS，x86_64 |
| 工具链 | rustc/cargo `1.100.0`（`$HOME/.cargo/bin`）、rustup `1.29.3`、rg `15.2.0`、sqlite3 `3.46.1`、node `v26.13.1` / npm `12.2.2` |
| worktree | `/home/<user>/.lody/repos/github---yayoinoyume---biliup/worktrees/<SESSION_ID>` |
| 验证方式 | `timeout 30 git checkout --detach b070dd0a675d3b73cecd91c499e0ff7c068ab8db` → `HEAD is now at b070dd0` |
| 分支命名 | 按平台要求执行 `git branch -m session/69d733d8 verify/p1-03-release`，成功；验证在**分离 HEAD**上完成，`verify/p1-03-release` 仍指向 `98370ec` |

### 前置构建产物（缺失，已补齐）
```text
$ ls -d out resources/editor/export-runtime.js
ls: cannot access 'out': No such file or directory
ls: cannot access 'resources/editor/export-runtime.js': No such file or directory
$ timeout 300 npm ci   → npm_ci_exit=0 duration=12s （added 609 packages）
$ timeout 300 npm run build → npm_build_exit=0 duration=20s
$ ls -d out ; ls -l resources/editor/export-runtime.js
out
-rw-r--r-- 1 yayoi yayoi 1211783 Nov 24 10:15 resources/editor/export-runtime.js
```
两者均被 `.gitignore` 忽略（`.gitignore:46:out`、`.gitignore:63:/resources/editor/export-runtime.js`）。

## 1. 冻结命令逐字节校验（通过）

```text
$ wc -c .work/frozen_cmd.txt      → 388（含 1 个尾换行，1 行）
$ tr -d '\n' < .work/frozen_cmd.txt | sha256sum
5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79  -
```
与派发值 `5e10d3ba...d0558a79` **完全一致**。

> 注：首次用 `printf '%s' "<JSON 转义串>"` 计算得 `952b55d6…` 是**我方转义错误**（`"` 被转成 `\"`），非命令漂移；改用 heredoc 精确落盘后一致。

原样执行方式（未改动命令任何字节，`timeout` 包在外层）：
```bash
export PATH="$HOME/.cargo/bin:$PATH"
timeout 2400 bash -c "$(cat .work/frozen_cmd.txt)"
```

## 2. Git 绑定与白名单（全部通过）

```text
$ git rev-parse HEAD
b070dd0a675d3b73cecd91c499e0ff7c068ab8db          ✓

$ git merge-base 24e48cf5... b070dd0a...
24e48cf5a5473955365780d16c450e13d79b980a          ✓ MERGEBASE_OK=true

$ git diff 24e48cf5..b070dd0a | sha256sum
actual   =3adf7cc65a670489aa1e325e262f8c150f717c09913bd43a28eb85fd40c1de9f
expected =3adf7cc65a670489aa1e325e262f8c150f717c09913bd43a28eb85fd40c1de9f   ✓ FINGERPRINT_OK=true
```
收尾复核：`final_fingerprint=3adf7cc6…` 一致（测试未改动任何受控文件）。

白名单：31 个改动文件全部命中 `Cargo.lock` / `crates/biliup-relay/Cargo.toml` / `crates/biliup-relay/src/**` → `WHITELIST_OK=true`（`crates/biliup-relay/tests/**` 无改动）。
占位桩已删除：`D crates/biliup-relay/src/compat/sources.rs`、`D crates/biliup-relay/src/compat/youtube_cookies.rs`。

```text
$ git diff --stat 24e48cf5..b070dd0a
 31 files changed, 14104 insertions(+), 228 deletions(-)
```
新增 17 个 C 组文件（`holodex`/`holodex_account`/`niconico`/`niconico_live`/`niconico_session`/`riot`/`twitch`/`twitch_live`/`youtube`/`youtube_channel`/`youtube_cookies`/`youtube_data`/`youtube_discovery/{mod,rss}`/`youtube_hours`/`youtube_index`/`youtube_websub`），另新增 `plugins/ffmpeg.rs`，补 `compat/cluster.rs`(+79)/`compat/webui.rs`(+14)。

## 3. 冻结命令执行结果（FAIL 判据）

### 第 1 次（按指令原样执行，绑定到 `sha`）

```text
FROZEN_EXIT=101
DURATION_SEC=39
START_UTC=2026-11-24T02:15:27Z

failures:

---- plugins::youtube_websub::tests::listener_retries_after_bind_failure_and_finished_task stdout ----

thread 'plugins::youtube_websub::tests::listener_retries_after_bind_failure_and_finished_task' (287536) panicked at crates/biliup-relay/src/plugins/youtube_websub.rs:1125:9:
assertion failed: worker.reconcile_listener(port).await
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace

failures:
    plugins::youtube_websub::tests::listener_retries_after_bind_failure_and_finished_task

test result: FAILED. 406 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 10.64s

error: test failed, to rerun pass `-p biliup-relay --lib`
```

失败点（源码，`b070dd0a` 版本）：
```rust
1113: let occupied = tokio::net::TcpListener::bind("127.0.0.1:0").await.unwrap();
1114: let port = occupied.local_addr().unwrap().port();
1118: drop(occupied);
1119: assert!(worker.reconcile_listener(port).await);   // 通过
1121: listener.task.abort();
1122-1124: while !listener.task.is_finished() { yield_now().await; }
1125: assert!(worker.reconcile_listener(port).await);   // ← 失败
```
`reconcile_listener()`（`youtube_websub.rs:670-717`）唯一失败分支是 `tokio::net::TcpListener::bind(addr)` 报错；`webui_port()` 恒为 `None`（`set_webui_port` 全仓库无调用者），故与 Web UI 端口无关。测试对「刚刚释放的临时端口」做**无重试的重新绑定**，无并发隔离。

### 复现率实测（同一冻结命令 / 同一 bundle，命令未改一字）

| # | 执行 | 次数 | 结果 |
|---|---|---|---|
| A | 完整冻结命令（原样） | 4 | 1 FAIL / 3 PASS |
| B | `cargo test --locked -p biliup-relay --lib` 整包 | 10 | 1 FAIL / 9 PASS |
| C | 同一测试 `--exact` 单独跑 | 20 | 20 PASS / 0 FAIL |
| D | 整包 `-- --test-threads=1`（串行化） | 3 | 3 PASS / 0 FAIL |

合计 bundle 级执行 **17 次，失败 2 次（≈11.8%）**，两次失败均为同一测试、同一断言。单独跑与串行跑全绿 ⇒ 该失败只在并行 bundle 内出现（临时端口被同进程并发 `bind("...:0")` 抢占，`crates/biliup-relay` 内共 5 处 `:0` 绑定），属**新增测试自身的并发假设缺陷**，非机器缺依赖、非编译器/磁盘问题。

### 3 次 PASS 的完整计数（第 3 次，`frozen_run_3.log`）

```text
$ cargo test --locked -p biliup-relay
test result: ok. 407 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 10.75s
   Doc-tests biliup_relay
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

$ cargo test --locked -p biliup-cli --test relay_foundation
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.32s

$ cargo test --locked -p biliup-cli --test serve_on_listener
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.18s

$ cargo test --locked -p biliup-cli --lib permissions
test result: ok. 12 passed; 0 failed; 0 ignored; 0 measured; 1240 filtered out; finished in 1.45s

$ cargo check --locked --workspace --all-targets
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.24s   （error 行数 = 0）

$ test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1"     → libsqlite3_sys_count=1
$ ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock          → forbidden_tls_count=0
```
`biliup-relay` 407 = P1-02 基线 211 + C 组 196，与任务书预期吻合（≥395 满足）。
`cargo check --workspace --all-targets` 的 `warning` 全部来自白名单外既有 crate（`biliup-cli` 7 条、`danmaku` manifest 1 条 `unused dependency nom`），无新增 error。

## 4. 补充静态与洁净核验（全部通过）

```text
$ cargo clean -p biliup-relay && cargo check --locked -p biliup-relay --all-targets
check_exit=0 dur=11s   warning_lines=0   error_lines=0        ✓ 0 warning

$ grep -c 'current_exe' crates/biliup-relay/src/plugins/youtube_hours.rs   → 0     ✓
   （全 crate 仅 crates/biliup-relay/src/plugins/subprocess.rs 有该符号 2 处，非本任务范围）
$ grep -rn '#\[ignore' crates/biliup-relay/ | wc -l                       → 0     ✓
$ grep -rniE 'winapi|windows_sys|windows-sys' crates/biliup-relay/ | wc -l → 0     ✓
```

`Cargo.lock` 仅 +3 行，全部复用既有版本，无禁止 crate：
```diff
+ "hmac",
+ "sha1 0.10.7",
+ "tower",
```
（`winapi`/`windows-sys` 出现在 `Cargo.lock` 中属既有传递依赖，未被本次 diff 增删；`crates/biliup-relay` 内零命中。）

## 5. 宿主机 `$HOME` 写入核验（**发现副作用，非本任务引入**）

`$HOME/.config/bilistream/keys/` 测试前 33 个文件 → 测试后 37 个，新增 4 个 `.key`。定位到污染源：

```text
before=36
$ cargo test --locked -p biliup-cli --test relay_foundation  → exit=0  new=0
$ cargo test --locked -p biliup-cli --test serve_on_listener → exit=0  new=1   ← 写入者
$ cargo test --locked -p biliup-cli --lib permissions        → exit=0  new=0
```
根因：`crates/biliup-relay/src/storage/paths.rs:14-29 default_key_file()` 在未设 `BILESTREAM_KEY_FILE` 时按 `XDG_CONFIG_HOME`/`$HOME/.config` + `sha256(data 路径)` 落到真实家目录；`serve_on_listener`（**白名单外、本次 diff 未触及**）以默认数据根启动真实 relay，因而每次跑都在宿主机留一个密钥文件。

- 归属：`paths.rs` 不在本次 31 个改动文件中，`serve_on_listener.rs` 也在白名单外 ⇒ **P1-02 及更早遗留的既有行为**，不构成 P1-03 FAIL 依据。
- 影响：4 个文件落在我方验证中；未删除（`$HOME` 超出本次可动范围）。如需清理，建议由编排者确认后删除本次新增的 4 个 `.key`。

## 6. 收尾状态

```text
$ rm -rf .work                                  → rm_exit=0（临时目录已清）
$ git rev-parse HEAD                            → b070dd0a675d3b73cecd91c499e0ff7c068ab8db
$ git status --porcelain                        → （空）
$ final_fingerprint                             → 3adf7cc65a670489aa1e325e262f8c150f717c09913bd43a28eb85fd40c1de9f
```
worktree 当前处于**分离 HEAD** `b070dd0a`；未 commit / 未 push / 未切换污染分支 / 未改动任何受控文件。

## 7. FAIL 判定理由（一行）

冻结命令在绑定 SHA 上首次原样执行退出码 `101`（`youtube_websub.rs:1125` 断言失败），且同一命令在 17 次执行中 2 次失败（≈11.8%）、单独/串行执行 23 次全绿 —— 该失败由 P1-03 新增测试 `listener_retries_after_bind_failure_and_finished_task` 对已释放临时端口做无重试重绑定、缺少与其他并发 `:0` 绑定测试的隔离所致，属于**该任务自身交付物（白名单内文件）的并发假设缺陷**，使放行门禁不可复现；按「端到端、可复现」放行要求与「不放宽命令、不解释需求」硬规则，判 `FAIL`。其余全部指标（407 passed / 0 warning / 白名单 / 指纹 / 依赖计数 / 静态检查）均达标，修复仅需在该测试内加重试或改用独占端口来源。

---

未做/未查：未跑 `cargo fmt`/`clippy`、未做代码质量评审（属审查者职责）；未尝试定位并删除宿主机 4 个 `.key`（`$HOME` 超出我的可动范围）。
风险：该 flake 若被忽略而强行落 done，后续任何 CI/发布门禁都会随机失败；`serve_on_listener` 的家目录密钥泄漏同样会让「干净机器」验证结果不可复现。
