## VERDICT: FAIL

```jsonl
{"task_id":"P2-05","round":"r2","verdict":"FAIL","sha":"2a23793f3ea6d7121e8c6f007addc471f810fa3f","head":"2a23793f3ea6d7121e8c6f007addc471f810fa3f","base":"3a8191c37e13a8b881b4e950eb9d7cafa2bf228f","prev_sha":"3121b7d802684cc0832c4be33f44759079d6231a","tree":"8db1221dbab880bf303294c3f0ede82cd3626c1b","diff_sha256":"b9a343950cc57eb784ac30ccebd196b22fed8309d44fd35eb610667127fb20f0","inc_diff_sha256":"c55f60027b7cd4575239817f8c3006a11ac4d731bd74fed8fb025bf1d3668993","frozen_cmd_sha256":"662e3c8eca40c520597ed5226cc0c3898527fd8fcc60ab22cb290e93a23a9685","command":"cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo test --locked -p biliup-cli --lib access && cargo check --locked --workspace --all-targets && test \"$(rg -c '^name = \"libsqlite3-sys\"$' Cargo.lock)\" = \"1\" && ! rg -q '^name = \"(native-tls|openssl-sys)\"$' Cargo.lock","exit_code":0,"duration_sec":371,"expected_matched":true,"counts":{"biliup_relay_lib":"746 passed/0 failed/0 ignored","biliup_relay_phase1_lifecycle":"6/0/0","biliup_relay_doctests":"0/0/0","relay_foundation":"4/0/0","serve_on_listener":"1/0/0","permissions":"13/0/0 (1240 filtered)","access":"7/0/0 (1246 filtered)","workspace_all_targets_errors":0,"libsqlite3_sys":1,"native_tls_or_openssl_sys":0},"stress_20x":{"pass":20,"fail":0,"iter_sec_min":1.37,"iter_sec_max":2.66},"relay_foundation_5x":{"pass":5,"fail":0,"each":"4/0/0","run_sec":[4,4,3,4,4]},"biliup_relay_5x":{"pass":5,"fail":0,"each":"746+6, 0 failed/0 ignored","run_sec":[13,13,13,14,13]},"relay_warnings":{"errors":0,"warnings":0,"method":"touch crates/biliup-relay/src/lib.rs; cargo check --locked -p biliup-relay --all-targets (15.5s, Finished ok); git checkout 复原，blob 哈希与 HEAD 一致"},"hygiene_delta":{"keys_before":53,"keys_after_frozen_run":54,"keys_after_attribution_run":55,"delta":2,"tmp_bilistream_delta":0,"residual_processes":0,"zombies":0,"tracked_status":"clean"},"disk_cleaned":{"target_removed":"23G","df_after":"1007G total / 54G used / 903G avail"},"failed_gates":["§1 卫生：~/.config/bilistream/keys 新增 2 个 .key（delta≠0）"],"unverified_boundaries":["真实联网转播/推流","10s 停机超时真实等待分支","非 Linux 目标编译","8 条白名单原文未随派发给出（仅核显式排除项）","serve_on_listener 的 $HOME 密钥写入未修（白名单外）"],"at":"2026-11-25T04:06:07Z"}
```

结论：代码门禁全绿（冻结命令 exit 0 / 371s，20/20、5/5、5/5 复测全过，relay 0 error 0 warning，验前验后锚点逐项一致），**唯一未达标的是 §1 卫生 delta=+2**——新增密钥来自**本提交未修改**的 `crates/biliup-cli/tests/serve_on_listener.rs`（相对 base 0 行 diff，未隔离 `BILISTREAM_KEY_FILE`/`HOME`），每次运行向真实 `~/.config/bilistream/keys` 落 1 个 32B key；按冻结口径判 FAIL，不放宽。

## 报告（归档用；主项目根为 bare.git 无工作树、`docs/work/P2-05` 不存在，未强写 verdict.jsonl）

**环境**：WSL2（6.18.58.1-microsoft-standard-WSL2，32 核 / 46G）；cargo/rustc 1.100.0；node v26.13.1 / npm 12.2.2；隔离 worktree `/home/<user>/.lody/repos/github---yayoinoyume---biliup/worktrees/f602d917-...`，detached HEAD，`git status --porcelain` 全程为空。缺少 `out/`、`resources/editor/export-runtime.js`，按 §0.1 先跑 `timeout 300 bash -lc 'npm ci && npm run build'`（30.8s，成功，产物均被 `.gitignore` 覆盖）。分支已按系统要求 `session/f602d917 → p2-05-r2-verify`。

### 验前 / 验后双锚点（`git -c diff.algorithm=myers`）

| 锚点 | 期望 | 验前 | 验后 |
|---|---|---|---|
| HEAD | 2a23793f…f810fa3f | ✅ | ✅ |
| HEAD^1 | 3121b7d8…9d6231a | ✅ | ✅ |
| HEAD^1^1 | 3a8191c3…bf228f | ✅ | ✅ |
| tree | 8db1221d…3626c1b | ✅ | ✅ |
| 全量 diff | b9a34395…fb20f0 | ✅ | ✅ |
| 增量 diff | c55f6002…3668993 | ✅ | ✅ |
| `diff --check` | exit 0 | ✅ | ✅ |
| Author/Committer | 111715843+yayoinoyume@users.noreply.github.com | ✅ | ✅ |
| ls-remote 4 分支 | master 98370ec7 / relay 3a8191c3 / P2-04 3a8191c3 / P2-05 2a23793f | ✅ | ✅ |
| 白名单 | 18 文件；`Cargo.toml`/`crates/*/Cargo.toml`/`Cargo.lock`/`app`/`tauri-app`/`fleet*.rs` 改动数全 0 | ✅ | ✅ |

18 文件分布：`crates/biliup-cli/src/server/**` 5、`crates/biliup-cli/tests/relay_foundation.rs` 1、`crates/biliup-relay/src/**` 12。

### 冻结命令（原样，437B / SHA256 已双次复核 = 662e3c8e…9685）
```
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo test --locked -p biliup-cli --lib access && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```
`timeout 600` 外层，**exit 0，371s**（03:52:49Z→03:59:00Z，冷 target 首编）。关键输出：
```
biliup_relay lib        : ok. 746 passed; 0 failed; 0 ignored  (12.01s)
phase1_lifecycle        : ok.   6 passed; 0 failed; 0 ignored
relay_foundation        : ok.   4 passed; 0 failed; 0 ignored  (3.43s)
serve_on_listener       : ok.   1 passed; 0 failed; 0 ignored  (0.18s)
biliup_cli permissions  : ok.  13 passed; 0 failed; 0 ignored  (1240 filtered)
biliup_cli access       : ok.   7 passed; 0 failed; 0 ignored  (1246 filtered)
cargo check --workspace --all-targets : 0 error（Finished dev）
libsqlite3-sys 计数 = 1；native-tls / openssl-sys 计数 = 0
```
主仓既有 warning：`biliup-cli (lib/lib test)` 7 条 `unreachable call`、`danmaku (manifest)` 1 条 `unused dependency nom`（均为既有 crate，本轮计入但非 relay）。

### 专项复测耗时

| 复测 | 门禁 | 结果 | 耗时 |
|---|---|---|---|
| 单测 `relay_routes_enforce_…restore_body_limit -- --exact` ×20（各 `timeout 60`，不加 `--test-threads=1`） | 20/20 | **20/20 绿**，每次 `1 passed; 3 filtered`，测试内 1.66–1.77s | 单次 1.37–2.66s，总计 39.6s |
| `--test relay_foundation` 整文件 ×5（`timeout 120`） | 5/5 | **5/5 绿**，每次 4/0/0 | 3–4s |
| `-p biliup-relay` ×5（`timeout 180`） | 5/5 | **5/5 绿**，每次 746+6，0 failed/0 ignored | 13/13/13/14/13s |
| relay 0 warning | 0/0 | **0 error / 0 warning**（touch 后真实重编 `Checking biliup-relay`） | 15.5s |
| 外网超时/抖动观察 | 记录 | 20× 内无明显抖动（1.37–2.66s，含 2 次 2.5–2.7s 系统调度毛刺）；日志无 `timed out/DNS/429/502` 类外网错误 | — |

### 卫生 delta（唯一失败门禁）
- `~/.config/bilistream/keys`：53 → 54（冻结命令运行，11:55:51 与 `serve_on_listener` 阶段起始时刻同秒）→ 55（我为定位原因做的独立复跑，12:04:13）。新增文件：`dace941f…17ed5.key`、`5d134527…b7c7d8.key`（各 32B，未读取内容）。
- 归因证据：`crates/biliup-cli/tests/serve_on_listener.rs` 相对 base 0 行 diff，全文无 `BILISTREAM_KEY_FILE`/`XDG_CONFIG_HOME`/`HOME` 隔离；`crates/biliup-relay/src/storage/paths.rs:15-32` 在无 env 时按 `sha256(数据目录)` 派生 `$HOME/.config/bilistream/keys/<id>.key`，数据目录是随机 tempdir → 每次运行落 1 个新 key。反向证据：`relay_foundation.rs:423-426` 自带「测试不得向真实 $HOME keys 写入新密钥」断言，且通过（4/4 绿）。
- `/tmp/bilistream-*`：2176 → 2176（delta 0）；`cargo test`/relay 残留进程 0；僵尸 0；tracked 工作树 `git status --porcelain` 空。

### 清理
`rm -rf <本 worktree>/target`：释放 **23G**；清理 `.work/` 临时日志。`df -h .` 验后 1007G / 54G used / 903G avail（基线 52G，余量是 §0.1 前端产物 `node_modules`+`out`+`.next`≈1.1G，按要求未删）。

### 未覆盖边界
真实联网转播/推流、10s 停机超时的真实等待分支、非 Linux 目标编译三项未核；8 条白名单原文未随派发给出，只核了显式排除项与路径族；`serve_on_listener` 的 `$HOME` 密钥落盘属白名单外，本轮未修、未动 `$HOME`。

### 待裁决（3 项）
1. §1 卫生 delta=+2 是否按环境侧豁免：若豁免需改冻结口径，我不自行放宽 → 现判 FAIL。
2. 是否单开任务修 `serve_on_listener` 的 `$HOME` 密钥落盘（每跑一次就往真实配置目录写 1 个 key）。
3. 新增的两个 `.key` 是否删除（我未动 `$HOME`，文件名见上）。

顺带说明：因主项目根是 bare 仓库、`docs/work/P2-05/` 不存在，verdict.jsonl 未写入任何工作树，请按本会话归档。
