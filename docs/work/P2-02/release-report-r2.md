# 独立放行报告：P2-02（r2）

- **放行者会话**：`<SESSION_ID>`（`operationId: P2-02-releaser-r2`，机器 `LAPTOP-PP66IJ89-WSL2`）
- **完成时间**：2026-11-24T14:25:51.309Z
- **裁定**：`VERDICT: PASS`

---

## 独立放行报告：P2-02（r2 / 提交 `6e0b2203`）

**裁定：PASS**。受验提交 `6e0b22037f43591b5efadb1120ae048801ef7a63`（父 `90ac4b6ab2f6e4cf9b4ac9b70d78badb5b7cacd8`，基准 `d281319de5ac010b6586d3fa18a660d642f3e1ab`），全部门槛命中，冻结命令原样执行 exit=0。

---

### 一、环境与准备

| 项目 | 值 |
|---|---|
| 机器 | WSL2 Ubuntu Linux x86_64，32 vCPU，46GB RAM，`/dev/sdc` 1007G |
| 工具链 | cargo 1.100.0、rustc 1.100.0、node v26.13.1、npm 12.2.2、ripgrep 15.2.0 |
| 变量 | `PATH=$HOME/.cargo/bin:$PATH`、`CARGO_INCREMENTAL=0`、`BILISTREAM_KEY_FILE=/tmp/p202-releaser-r2-keys-EPcCt8/test.key`（结束已删） |
| 检出 | 隔离 worktree 内 `git checkout --detach 6e0b22037f43591b5efadb1120ae048801ef7a63`；会话分支 `session/9f78e404` → `verify/p2-02-r2-6e0b220` |
| 前端产物 | `out/` 与 `resources/editor/export-runtime.js` 缺失，按任务书 `timeout 300 npm ci`（12s，exit=0）+ `timeout 300 npm run build`（19s，exit=0）补齐；均 `.gitignore`，`git status --porcelain` 仍为空 |
| 预热 | `cargo test -p biliup-relay --no-run`（29s）、`cargo check --locked --workspace --all-targets`（65s）——仅填充缓存，不替代冻结命令 |

### 二、冻结命令与校验

命令原文（387 字节，无尾换行），SHA256 自算：

```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```

- `wc -c` = **387** ✓
- `sha256sum` = `5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79` ✓（与派发 `verify_hash` 逐字一致）
- 外层 `timeout 600` 原样执行：**exit=0，237s**

### 三、冻结命令实跑摘要

| 套件 | 结果 |
|---|---|
| `biliup-relay` lib | **651 passed / 0 failed / 0 ignored**（≥646 ✓） |
| `phase1_lifecycle` | 6 passed / 0 failed / 0 ignored |
| relay doc-tests | 0 passed / 0 failed |
| `relay_foundation` | 1 passed / 0 failed / 0 ignored |
| `serve_on_listener` | 1 passed / 0 failed / 0 ignored |
| `biliup-cli --lib permissions` | 12 passed / 0 failed / 0 ignored（1240 filtered） |
| `cargo check --locked --workspace --all-targets` | **exit=0，0 error** |
| `libsqlite3-sys` | 计数 **1** ✓ |
| `native-tls` / `openssl-sys` | **不存在** ✓ |

workspace 检查共 8 条 warning，全部在本次 diff 之外：`crates/biliup-cli/src/server/api/{clips,editor,renders}.rs` 7× `unreachable call`、`crates/danmaku/Cargo.toml` 1× `unused dependency nom`。**biliup-relay 0 warning。**

`--list` 静态确认：657 条测试（651+6），无 `: test (ignored)` 条目 → 0 ignored 属实；r1 曾挂的两条测试均在列表内：
- `history::relay_tests::clear_refuses_an_open_relay_and_succeeds_after_it_ends`
- `runtime::tests::an_exempt_hold_releases_once_and_a_second_event_holds`

### 四、零警告检查（touch 后）

```
touch crates/biliup-relay/src/lib.rs && timeout 180 cargo check --locked -p biliup-relay --all-targets
```
- exit=0，14s，**0 error / 0 warning** ✓
- `touch` 仅改 mtime，检查后 `git status --porcelain` 空 ✓

### 五、连续 5 次全量并发复测（r1 失败处硬门槛）

命令（每次）：`timeout 180 cargo test --locked -p biliup-relay`（未加 `--test-threads=1`，真实默认并发）

| RUN | exit | 耗时 | relay lib | phase1_lifecycle | doc | failed / ignored |
|---|---|---|---|---|---|---|
| 1 | 0 | 13s | 651 passed（11.69s） | 6 passed | 0 | 0 / 0 |
| 2 | 0 | 13s | 651 passed（11.84s） | 6 passed | 0 | 0 / 0 |
| 3 | 0 | 13s | 651 passed（11.60s） | 6 passed | 0 | 0 / 0 |
| 4 | 0 | 12s | 651 passed（11.70s） | 6 passed | 0 | 0 / 0 |
| 5 | 0 | 12s | 651 passed（11.55s） | 6 passed | 0 | 0 / 0 |

**5/5 全绿**，无 `FAILED` / `panicked at`。r1 两条曾挂测试 5/5 稳定通过（全量 651 passed 覆盖，且无失败段）。

### 六、锚点与白名单（验前 / 验后双核，无漂移）

| 项目 | 期望 | 验前 | 验后 |
|---|---|---|---|
| `HEAD` | `6e0b2203…` | ✓ | ✓ |
| `HEAD^1` | `90ac4b6a…` | ✓ | ✓ |
| `merge-base BASE HEAD` | `d281319d…` | ✓ | ✓ |
| 全量 diff sha256 | `95fe745990d639421732b67f045570084db8afd98e78cfb20ff335855dd5d890` | ✓ | ✓ |
| r2→r3 增量 sha256 | `ab68577b9d93f75d348f117bfa9500b9a05089b54983177e994bfc75992ab952` | ✓ | ✓ |
| `git diff --check BASE..HEAD` | exit 0 | ✓ | ✓ |
| 改动文件 | 28 个全在 `crates/biliup-relay/src/**` | ✓ | — |
| `Cargo.lock` / `Cargo.toml` | 零改动 | ✓ | ✓ |
| `git status --porcelain` | 空 | ✓ | ✓ |

已 PASS 指纹复用判定：r1 FAIL 的 `88c381b7` ≠ 本提交 `95fe7459`，按规则**重跑**，未复用。

### 七、卫生与清盘

| 项目 | 前 | 后 | delta |
|---|---|---|---|
| `~/.config/bilistream/keys` | 53 | 53 | **0** ✓ |
| `/tmp/bilistream-history-*` | 2140 | 2140 | **0** ✓（r1/建造者遗留，未删） |

- 残留进程：`sleep` 0、`cargo` 0、`rustc` 0、僵尸 0、测试二进制 0 ✓
- `KEY_TMP` 已删 ✓
- 清理产物（全部 `.gitignore`）：`target/` 13G、`node_modules/` 869M、`out/` 18M、`.next/` 172M、`public/editor-workers/`、`public/jassub/`、`resources/editor/export-runtime.js`、`app/lib/editor/core/timeline/builtin-modules.ts`；释放约 **14GB**（可用 913.5G → 927.3G）
- 清盘后仅剩本就存在的忽略文件 `next-env.d.ts`；`git status --porcelain` 为空；worktree 28M

### 八、未核边界（诚实标注）

1. 真实联网 `run_bilistream` 转播与真实推流——任务书禁触网，未跑。
2. 10 秒监控停机超时的真实等待分支——冻结验收未覆盖。
3. 非 Linux 目标（Windows/macOS）编译——未交叉编译验证。
4. 长期 flake 概率——本次共 6 次全量运行（冻结 1 + 复测 5）全绿，不给统计保证。

### 九、写入的裁定

`/home/<user>/.lody/repos/github---yayoinoyume---biliup/docs/work/P2-02/verdict.jsonl` 追加 2 行（现 4 行，全部 JSON 合法）；日志 `/home/<user>/.lody/repos/github---yayoinoyume---biliup/docs/work/P2-02/release-logs-r2/`（15 文件，520K：`frozen.log`、`repeat-summary.txt` + `repeat-run-1..5.log`、`touch-check.log`、`test-list.log`、`warmup-*.log`、`npm-*.log`、`frozen-cmd.txt`、`env.txt`）。未写 `docs/ledger.md`，未写叶子 done。

```json
{"task_id":"P2-02","round":"r2","verdict":"PASS","sha":"6e0b22037f43591b5efadb1120ae048801ef7a63","parent_sha":"90ac4b6ab2f6e4cf9b4ac9b70d78badb5b7cacd8","base_sha":"d281319de5ac010b6586d3fa18a660d642f3e1ab","diff_fingerprint":"95fe745990d639421732b67f045570084db8afd98e78cfb20ff335855dd5d890","incr_diff_fingerprint":"ab68577b9d93f75d348f117bfa9500b9a05089b54983177e994bfc75992ab952","frozen_command_sha256":"5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79","exit_code":0,"relay_passed":651,"relay_failed":0,"relay_ignored":0,"repeat_runs":{"total":5,"green":5,"mode":"default concurrent","wall_seconds":[13,13,13,12,12],"relay_passed_each":651,"relay_failed_each":0,"relay_ignored_each":0},"warnings":{"biliup_relay":0,"touch_after_errors":0,"touch_after_warnings":0,"workspace_non_relay":8,"workspace_detail":"7x unreachable call in crates/biliup-cli/src/server/api/{clips,editor,renders}.rs + 1x unused dependency nom in crates/danmaku/Cargo.toml, all outside this diff"},"timestamp":"2026-11-24T22:28:00+08:00"}
```

VERDICT: PASS

未核项见第八节（禁触网的真实转播/推流、10s 停机超时等待分支、非 Linux 编译、长期 flake 概率）；风险：workspace 存在 8 条非 relay 的历史 warning（在本次 diff 之外，不影响本卡门槛）。
