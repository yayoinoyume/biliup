VERDICT: FAIL

```jsonl
{"task_id":"P2-05","round":"r1","verdict":"FAIL","sha":"3121b7d802684cc0832c4be33f44759079d6231a","head":"3121b7d802684cc0832c4be33f44759079d6231a","base":"3a8191c37e13a8b881b4e950eb9d7cafa2bf228f","tree":"6c993c958f1b861894a3648b0839d0ea05e4a9eb","diff_sha256":"426a41ee05694b7f4b27cb5f2eab0883230f254f5cc0caa6088e6c13e4265983","diff_fingerprint":"426a41ee05694b7f4b27cb5f2eab0883230f254f5cc0caa6088e6c13e4265983","frozen_cmd_sha256":"662e3c8eca40c520597ed5226cc0c3898527fd8fcc60ab22cb290e93a23a9685","verify_hash":"662e3c8eca40c520597ed5226cc0c3898527fd8fcc60ab22cb290e93a23a9685","command":"cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo test --locked -p biliup-cli --lib access && cargo check --locked --workspace --all-targets && test \"$(rg -c '^name = \"libsqlite3-sys\"$' Cargo.lock)\" = \"1\" && ! rg -q '^name = \"(native-tls|openssl-sys)\"$' Cargo.lock","exit_code":101,"duration_sec":334.7,"expected_matched":false,"counts":{"relay_lib_passed":746,"relay_lib_failed":0,"relay_lib_ignored":0,"phase1_lifecycle":"6/6 passed","relay_foundation_passed":3,"relay_foundation_failed":1,"frozen_chain_stopped_at":"relay_foundation","supplementary_after_chain_break":{"serve_on_listener":"1 passed / 0 failed / 0 ignored, exit 0","permissions_lib":"13 passed / 0 failed / 0 ignored, exit 0","access_lib":"7 passed / 0 failed / 0 ignored, exit 0","cargo_check_workspace_all_targets":"exit 0, 0 error, 11 warning（全为既有：clips.rs/editor.rs/renders.rs unreachable call x7 + danmaku manifest；改动文件 0 warning）","libsqlite3_sys_count":1,"native_tls_and_openssl_sys_count":0}},"failed_test":"relay_routes_enforce_the_three_role_matrix_and_the_restore_body_limit","failure":"reqwest ConnectionReset (os error 104)，crates/biliup-cli/tests/relay_foundation.rs:92 expect(\"发送大请求\")，超大 body POST 到 http://127.0.0.1:<port>/v1/relay/config","repeat_relay":"5/5 全绿（746 passed + phase1_lifecycle 6/6，41s/14s/14s/14s/13s）","repeat_foundation":"2/3 全绿（found1 4 passed 108s；found2 FAILED 3 passed/1 failed 4s，同一测试；found3 4 passed 4s）","single_test_repeat":"同一测试单独跑 10 次 9 过 1 挂（同一 ConnectionReset）；加冻结那次，14 次运行出现 2 次失败","relay_warnings":"0 error / 0 warning（touch lib.rs 后 cargo check -p biliup-relay --all-targets，19.2s）","hygiene_delta":{"keys_before":53,"keys_after":53,"keys_delta":0,"tmp_bilistream_before":2176,"tmp_bilistream_after":2176,"tmp_delta":0,"residual_test_procs":0,"zombies":0,"sleeps":0},"disk":{"df_before":"51G used / 906G avail","df_after_builds":"65G used / 892G avail","df_after_target_removal":"52G used / 904G avail","target_removed":"13G"},"environment":"WSL2 Ubuntu-26.04, 32 vCPU, 46Gi RAM, cargo 1.386→1.100.0, rustc 1.100.0, node v26.13.1, npm 12.2.2, rg 15.2.0, 隔离 BILISTREAM_KEY_FILE(mktemp), CARGO_INCREMENTAL=0, worktree 4f788511 (detached 3121b7d, clean)","checked_at":"2026-11-25T02:07:36Z"}
```

**结论：FAIL — 冻结命令在 `relay_foundation` 失败（exit 101，3 passed / 1 failed），未达 `>= 4 passed`。绑定提交 `3121b7d802684cc0832c4be33f44759079d6231a`。**

## 1. 双锚点与合规（验前 / 验后完全一致）

| # | 项 | 期望 | 实测（验前/验后） | 判定 |
|---|---|---|---|---|
| 1 | HEAD | 3121b7d8…231a | 3121b7d8…231a / 同 | ✅ |
| 2 | HEAD^1 | 3a8191c3…228f | 3a8191c3…228f / 同 | ✅ |
| 3 | HEAD^{tree} | 6c993c95…a9eb | 6c993c95…a9eb / 同 | ✅ |
| 4 | diff(myers) sha256 | 426a41ee…5983 | 426a41ee…5983 / 同 | ✅ |
| 5 | status --porcelain | 空 | 空 / 空（build、测试、清理后仍空） | ✅ |
| 6 | diff --check | exit 0 | 0 / 0 | ✅ |
| 7 | 白名单 | 18 文件、零 Cargo/app/fleet 改动 | 18 文件，全部落入 8 条白名单目录；禁用路径匹配 0 条 | ✅ |
| 8 | 邮箱 | 作者/提交者均为 noreply | 均为 `111715843+yayoinoyume@users.noreply.github.com` | ✅ |
| 8b | 远端分支 | 4 条分支命中 | feat/relay-integration=3a8191c；P2-04=3a8191c；P2-05=3121b7d；master=98370ec | ✅ |

分支重命名：会话 worktree 分支 `session/4f788511` → `verify/p2-05-release-r1`（已在 detached HEAD 前完成）。

## 2. 冻结命令自检与原样执行

命令文本 437 字节、无尾随换行，SHA256 = `662e3c8eca40c520597ed5226cc0c3898527fd8fcc60ab22cb290e93a23a9685` ✅（与冻结值严格一致）。

原样执行（外层 `timeout 600`）：**exit=101，耗时 334.67 秒**。

| 段 | 结果 |
|---|---|
| `biliup-relay` lib | 746 passed / 0 failed / 0 ignored（≥744 ✅），15.57s |
| `biliup-relay` phase1_lifecycle | 6/6 passed ✅ |
| `biliup-cli --test relay_foundation` | **3 passed / 1 failed**（要求 ≥4 passed ❌），3.97s |
| 后续 4 段 | 因 `&&` 中断，**未在冻结命令内执行**（见第 3 节补充证据，不能替代冻结命令） |

失败原文（`crates/biliup-cli/tests/relay_foundation.rs:92`）：
```
---- relay_routes_enforce_the_three_role_matrix_and_the_restore_body_limit stdout ----
thread '…' panicked at crates/biliup-cli/tests/relay_foundation.rs:92:10:
发送大请求: reqwest::Error { kind: Request, url: "http://127.0.0.1:36795/v1/relay/config",
  source: hyper_util::client::legacy::Error(SendRequest, hyper::Error(Io,
  Os { code: 104, kind: ConnectionReset, message: "Connection reset by peer" })) }

test result: FAILED. 3 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 3.97s
error: test failed, to rerun pass `-p biliup-cli --test relay_foundation`
```

## 3. 失败可复现性（关键证据）

| 复测方式 | 结果 |
|---|---|
| 冻结命令整链 | 1 次，失败（exit 101） |
| 该测试单独跑 10 次（`--exact`） | 9 过 / **1 挂**（第 2 次，同一 ConnectionReset） |
| `relay_foundation` 整文件跑 3 次 | found1 4 passed(108s)、**found2 3 passed/1 failed(4s)**、found3 4 passed(4s) → 2/3 绿 |
| `biliup-relay` 整包跑 5 次（默认并发） | **5/5 全绿**，746 passed + phase1 6/6，41/14/14/14/13s |

→ 不是编译或依赖问题，是 `relay_foundation` 里超大 body 用例的**间歇性失败**（14 次运行中 2 次失败）：服务端在读到超额 body 时先断开连接，reqwest 侧在读到 413 前先收到 TCP RST。

## 4. 零警告

- `touch crates/biliup-relay/src/lib.rs` → `cargo check --locked -p biliup-relay --all-targets`：**0 error / 0 warning**（19.2s），随后已 `git checkout --` 还原。
- `cargo check --locked --workspace --all-targets`（补充执行）：exit 0、0 error、11 warning，全部为既有代码（clips/editor/renders 的 unreachable call ×7 + danmaku manifest），**本次 18 个改动文件 0 条 warning**。

## 5. 补充段（冻结链中断后单独跑，仅供归档，不作为放行依据）

`serve_on_listener` 1/0/0 exit 0；`--lib permissions` 13/0/0 exit 0；`--lib access` 7/0/0 exit 0；`cargo check --workspace --all-targets` exit 0；`libsqlite3-sys` 计数=1；`native-tls|openssl-sys` 计数=0。

## 6. 卫生与磁盘

- 隔离 key：`mktemp -d` 目录已删除，`/tmp/p205-*` 无残留。
- `~/.config/bilistream/keys`：53 → 53，delta 0；`/tmp/bilistream-*`：2176 → 2176，delta 0。
- 无残留测试进程、无僵尸、无 sleep。
- `rm -rf ./target`（仅本 worktree）：磁盘 65G→52G usage，target 释放 13G；`df` 收尾 52G used / 904G avail。
- 清理后 `git status --porcelain` 仍为空。

## 7. 未覆盖边界

- 真实联网转播/推流、非 Linux 目标编译、10 秒停机超时真实等待分支、Windows 侧构建：均未覆盖。
- 该间歇失败只在本次 32 vCPU 快速机器上观察；慢机上的发生率未知（未在其他机器复跑）。
- 冻结链后 4 段是补充执行，**不构成冻结命令的 PASS 证据**。

## 8. 归档

- `docs/work/P2-05/verdict.jsonl` 已写入主项目根 `/home/<user>/.lody/repos/github---yayoinoyume---biliup/docs/work/P2-05/verdict.jsonl`（单行合法 JSON，已用 python json.load 校验）。
- 本轮不写 `docs/ledger.md`、不写叶子 done、不改代码。

## 需要人裁决

1. **本轮判定 FAIL 是否按规矩落 ledger / 打回 P2-05 r2？** 我无放行权外的主观裁定，只有 FAIL 事实（冻结命令 exit 101）。
2. **这个间歇失败按缺陷修还是按 flaky 测试修，由你定**：同一用例 14 次挂 2 次，冻结命令只要命中一次即 FAIL。
3. **是否要换到慢速/受限机器复跑以量化发生率**（我未跨机器验证）。

跳过项：没有追查该文件名的显示异常（工具输出把 `crates/biliup-relay/src/webui/api/` 下某个文件名替换显示为 `*.at`，实盘存在且属白名单目录，不影响判定）；没有跑前端 lint/e2e，只按任务书跑了 `npm ci && npm run build`。风险：若你认定该失败只是抖动，请注意冻结命令本身要求 exit 0，本次是实测非零。
