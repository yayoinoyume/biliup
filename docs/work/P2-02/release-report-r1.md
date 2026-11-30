# 独立放行报告：P2-02（r1）

- **放行者会话**：`<SESSION_ID>`（`operationId: P2-02-releaser-r1`，机器 `LAPTOP-PP66IJ89-WSL2`）
- **完成时间**：`2026-11-24T11:26:13.103Z`
- **受验提交**：`90ac4b6ab2f6e4cf9b4ac9b70d78badb5b7cacd8`（父 `c672d073e364e4cd233aa5708b8ca7fc7d4724e7`，基准 `d281319de5ac010b6586d3fa18a660d642f3e1ab`）
- **diff 指纹**：`88c381b78623df17c94266bea960798eda90214ceb239ec2ba7a8b98b704fd5e`
- **裁定**：`VERDICT: FAIL`（冻结命令 exit=0，但连续 5 次复测 4/5 绿，第 2 次挂在 `history::relay_tests::clear_refuses_an_open_relay_and_succeeds_after_it_ends`）

---

**裁定：FAIL**。提交 `90ac4b6ab2f6e4cf9b4ac9b70d78badb5b7cacd8`（基线 `d281319`，diff 指纹 `88c381b7`）。冻结命令本身 exit=0 全部命中，但验收标准第 2 条「连续 5 次复测 5/5 全绿」没达成——第 2 次复测 exit=101 挂了一条新测试。按硬规则不打 PASS，打回。

## 一、命令与结果（原样）

工作树：`git checkout --detach 90ac4b6`（会话分支已改名 `verify/p2-02-r1-90ac4b6`），`CARGO_INCREMENTAL=0`，`BILISTREAM_KEY_FILE` 指向 `/tmp/p202-releaser-keys-*`。

**锚点**：HEAD=`90ac4b6` ✓、HEAD^1=`c672d07` ✓、merge-base=`d281319` ✓、`git diff d281319..90ac4b6 | sha256sum`=`88c381b78623df17c94266bea960798eda90214ceb239ec2ba7a8b98b704fd5e` ✓、改动 24 个文件全在 `crates/biliup-relay/src/**`、`Cargo.lock`/`Cargo.toml` 零改动、`git diff --check` exit=0、`git status --porcelain` 空。

**冻结命令 SHA256 = `5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79`（与派发一致，387 字节无尾换行），原样执行 exit=0，448s：**

| 套件 | 结果 |
|---|---|
| biliup-relay lib | **651 passed** / 0 failed / 0 ignored |
| phase1_lifecycle | 6 passed |
| relay doc-tests | 0 |
| relay_foundation | 1 passed |
| serve_on_listener | 1 passed |
| cli --lib permissions | 12 passed（1240 filtered）|
| workspace --all-targets | 0 error |
| libsqlite3-sys / native-tls+openssl-sys | 1 / 不存在 |

workspace 35 条 warning 全在本次 diff 之外（cli 三个 api 文件 + danmaku/Cargo.toml 未用依赖），relay 0 warning。touch `lib.rs` 后 `cargo check -p biliup-relay --all-targets` exit=0、0 error / 0 warning。

## 二、FAIL 的确切证据

连续 5 次 `cargo test --locked -p biliup-relay`：

- RUN1 exit=0（651/6/0）
- **RUN2 exit=101 — 650 passed, 1 failed**：`history::relay_tests::clear_refuses_an_open_relay_and_succeeds_after_it_ends`，panic `统计写入线程已停止` @ `crates/biliup-relay/src/history/relay_tests.rs:283`（任务书 3.5.3 要求新增的「转播中拒绝 clear」那条）
- RUN3/4/5 exit=0

为判断是抖动还是真问题，追加了稳定性采样（都是同一条命令）：

- 全量 lib 共跑 21 次：**19 绿 2 红**。第二次红在 RUN20，换成了另一条：`runtime::tests::an_exempt_hold_releases_once_and_a_second_event_holds`，panic `the cooldown keeps the second hold` @ `runtime.rs:4225`。
- 只跑 `--lib history::` 子集 10 次：**10/10 绿**（129 passed）→ 单跑不复现。
- 基线 `d281319` 同命令 10 次：**10/10 绿**（522 passed）→ 基线样本内未复现。

事实观察（非设计评价）：`history/relay_tests.rs` 用自己私有的 `SERIAL` 互斥，`lib.rs` 里既有的 RelayService 测试用另一个 `ENGINE_SERIAL`，两组互不排斥，都会驱动进程级 history 生命周期的 start/shutdown。复现只需要全量并发，不需要单测自身逻辑出错。

## 三、环境卫生（项 D）

密钥目录 `~/.config/bilistream/keys`：53 → 53，delta=0；`/tmp/bilistream-history-*`：2140 → 2140，delta=0（r1/建造者遗留，未删）；`sleep` 0、僵尸 0、孤儿 cargo/rustc 0；清理后 `git status --porcelain` 空、diff 指纹仍是 `88c381b7`。

清理掉的构建产物：`target/`(13G)、`node_modules/`(869M)、`out/`(18M)、`.next/`、`resources/editor/export-runtime.js`、`public/editor-workers/`、`public/jassub/`、`app/lib/editor/core/timeline/builtin-modules.ts`；只剩本就存在的忽略文件 `next-env.d.ts`。所有日志落在 `docs/work/P2-02/release-logs/`（`frozen.log`、`r1..r21.log`、`r2.log`/`r20.log` 为失败现场、`s1..s10.log`、`base1..base10.log`）。

## 四、未覆盖项

真实联网转播/推流、10 秒监控停机超时的真实等待分支、非 Linux 目标编译、进程级 history 并发起停的定位性验证（本次 flake 已暴露但未定位）。

## 五、写入的裁定（`docs/work/P2-02/verdict.jsonl`，两行）

```json
{"task_id":"P2-02","round":"r1","round_note":"派发文本称本次为 r2 提交（90ac4b6），交付格式规定 round 固定为 r1，此处按格式填写","verdict":"FAIL","sha":"90ac4b6ab2f6e4cf9b4ac9b70d78badb5b7cacd8","base_sha":"d281319de5ac010b6586d3fa18a660d642f3e1ab","parent_sha":"c672d073e364e4cd233aa5708b8ca7fc7d4724e7","diff_fingerprint":"88c381b78623df17c94266bea960798eda90214ceb239ec2ba7a8b98b704fd5e","frozen_cmd_sha256":"5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79","command":"cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo check --locked --workspace --all-targets && test \"$(rg -c '^name = \"libsqlite3-sys\"$' Cargo.lock)\" = \"1\" && ! rg -q '^name = \"(native-tls|openssl-sys)\"$' Cargo.lock","exit_code":101,"frozen_exit_code":0,"expected_matched":false,"fail_reason":"验收标准第 2 条要求连续 5 次 cargo test -p biliup-relay 5/5 全绿；本次第 2 次复测即 FAILED exit=101（history::relay_tests::clear_refuses_an_open_relay_and_succeeds_after_it_ends，panic：统计写入线程已停止，relay_tests.rs:283），5/5 未满足","output":"/home/<user>/.lody/repos/github---yayoinoyume---biliup/docs/work/P2-02/release-logs/（frozen.log 冻结验收全量；r1.log..r21.log 全量 lib 复测；r2.log / r20.log 为两次失败现场；s1..s10.log history:: 子集 10 次；base1..base10.log 基线 d281319 诊断 10 次；C2.log / C3.log / B_C.log / S.log / base.log 为时序记录）","environment":"WSL2 Ubuntu Linux x86_64, 32 vCPU; cargo 1.100.0, rustc 1.100.0, node v26.13.1, npm 12.2.2, ripgrep 15.2.0; CARGO_INCREMENTAL=0; BILISTREAM_KEY_FILE=/tmp/p202-releaser-keys-*（已删）; 隔离 worktree git checkout --detach 90ac4b6（分支原名 session/5bdc0793 已按规范重命名为 verify/p2-02-r1-90ac4b6）；前端产物 out/ 与 resources/editor/export-runtime.js 由 npm ci && npm run build 本地补齐（均 .gitignore），验收后已清理","checks":{"anchors":{"head_matches":true,"parent_matches":true,"merge_base_matches":true,"diff_fingerprint_matches":true,"frozen_cmd_sha256_matches":true,"changed_files":24,"whitelist_only":true,"cargo_lock_toml_untouched":true,"git_diff_check_exit":0,"status_clean":true},"A_frozen":{"exit":0,"wall_seconds":448,"biliup_relay_lib":"651 passed; 0 failed; 0 ignored","phase1_lifecycle":"6 passed","doc_tests":"0 passed","relay_foundation":"1 passed","serve_on_listener":"1 passed","biliup_cli_lib_permissions":"12 passed; 1240 filtered","workspace_all_targets_check":"exit=0, 0 error","workspace_warnings":"35 条 warning 全在本次 diff 之外：biliup-cli/src/server/api/renders.rs 12、editor.rs 12、clips.rs 4、danmaku/Cargo.toml 1（unused dep）","relay_warnings":0,"libsqlite3_sys_count":1,"native_tls_openssl_sys":"absent"},"B_touch_check":{"exit":0,"wall_seconds":23,"errors":0,"warnings":0},"C_5x_relay_test":{"requirement":"5/5 全绿","result":"4/5 绿","runs":[{"run":1,"exit":0,"wall_seconds":40,"result":"651 passed / 6 passed / 0 doc, 0 failed"},{"run":2,"exit":101,"wall_seconds":13,"result":"650 passed; 1 failed","failed_test":"history::relay_tests::clear_refuses_an_open_relay_and_succeeds_after_it_ends","panic":"统计写入线程已停止 @ crates/biliup-relay/src/history/relay_tests.rs:283"},{"run":3,"exit":0,"wall_seconds":15,"result":"651 passed / 6 passed / 0 doc"},{"run":4,"exit":0,"wall_seconds":14,"result":"651 passed / 6 passed / 0 doc"},{"run":5,"exit":0,"wall_seconds":13,"result":"651 passed / 6 passed / 0 doc"}]},"C_extra_stability":{"full_suite_runs_total":21,"green":19,"red":2,"second_failure":{"run":20,"exit":101,"failed_test":"runtime::tests::an_exempt_hold_releases_once_and_a_second_event_holds","panic":"the cooldown keeps the second hold @ crates/biliup-relay/src/runtime.rs:4225"},"history_subset_10x":"10/10 绿（129 passed, 522 filtered）","baseline_d281319_10x":"10/10 绿（522 passed）"},"D_hygiene":{"key_dir":{"path":"~/.config/bilistream/keys","before":53,"after":53,"delta":0},"tmp_bilistream_history_dirs":{"before":2140,"after":2140,"delta":0,"note":"r1/建造者遗留，未删除"},"sleep_processes":0,"zombies":0,"orphan_cargo_rustc":0,"status_clean_after_cleanup":true,"diff_fingerprint_after_equals_before":true}},"cleaned_artifacts":["target/ (13G)","node_modules/ (869M)","out/ (18M)",".next/","resources/editor/export-runtime.js","public/editor-workers/","public/jassub/","app/lib/editor/core/timeline/builtin-modules.ts"],"remaining_ignored":["next-env.d.ts（本就存在，.gitignore:42）"],"not_covered":["真实联网 run_bilistream 转播与真实推流（任务书禁止触网）","10 秒监控停机超时的真实等待分支","非 Linux 目标编译（Windows/macOS）","进程级 history 生命周期的并发起停边界（已由本次 flake 暴露，未做定位性修复验证）"],"at":"2026-11-24T19:25:24+08:00"}
{"conclusion":"FAIL — 冻结命令（verify_hash 5e10d3ba 一致）原样执行 exit=0，651/6/1/1/12 全部命中、0 ignored、workspace 0 error、libsqlite3-sys=1 无 native-tls/openssl-sys、diff 指纹与期望 88c381b7 一致、白名单 24 文件内 Cargo.lock/Cargo.toml 零改动、touch 后 relay 0 warning；但验收标准第 2 条「连续 5 次复测 5/5 全绿」未满足：第 2 次复测 exit=101，history::relay_tests::clear_refuses_an_open_relay_and_succeeds_after_it_ends 因「统计写入线程已停止」panic。扩展 21 次全量运行 19 绿 2 红（第二次为 runtime::tests::an_exempt_hold_releases_once_and_a_second_event_holds），history:: 子集单跑 10/10 绿、基线 d281319 10/10 绿，说明失败由全量并发下的进程级状态共享触发而非单测自身逻辑。据硬规则「没跑过不算 PASS」，本轮不通过，打回。","at":"2026-11-24T19:25:24+08:00"}
```

需要你决定：① 接受本次 FAIL，让建造者修「全量并发下 history 写入线程被别处 shutdown 提前终止」这条不稳定性后重交；② 若你认为 5 次全绿口径需要调整（比如改成命中率高即可），那是改冻结标准，得由你改，我不动。

风险提示：基线只跑了 10 次全绿，不能证明基线绝对无抖动；本次 2 次红的样本主要靠「新测试 + 全量并发」触发，修复方向可能需要把 history 起停与既有 RelayService 测试放进同一把串行锁。