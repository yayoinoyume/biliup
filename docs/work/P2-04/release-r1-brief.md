# P2-04 独立放行验收任务书（r1）

你是一名独立放行者（Releaser）。`P2-04`（WebUI 业务 API 第二批 8 模块 + `api/mod.rs` + `compat/cluster.rs` + 测试）已通过全新独立审查者 r2（`VERDICT: NO_BLOCK`，P0=0/P1=0/P2=6）。请你在 WSL2 隔离工作区中独立跑完冻结验收并做出最终 `PASS` 或 `FAIL` 裁定。

## 1. 铁律与只读边界
- **零改动、零推送**：先只读 `git checkout --detach 3a8191c37e13a8b881b4e950eb9d7cafa2bf228f` 后再验收；严禁修改任何仓库源码、严禁建提交、严禁 `git push` 或改动任何远端分支。
- **严禁污染真实密钥目录**：验收全程使用隔离临时密钥路径 `KEY_TMP=$(mktemp -d /tmp/p204-releaser-keys-XXXXXX) && export BILISTREAM_KEY_FILE="$KEY_TMP/test.key"`，验收结束后删除 `$KEY_TMP`。
- **所有命令必须设严格 `timeout`**，避免卡死。
- **盘空间保护**：全部验证通过/结束后，请清理本隔离工作区刚生成的 `target/` 目录（以及 `$KEY_TMP`）并汇报释放空间，避免给 WSL2 虚拟盘留十几 GB 构建产物。

## 2. 前后双锚点与白名单核验（跑命令前、后各验一次）
- `HEAD` == `3a8191c37e13a8b881b4e950eb9d7cafa2bf228f`
- `HEAD^1` == `453c816c144715a91cee3f88522ffd715ce41ffd`
- `HEAD~2`（`BASE`）== `cda17eaf9103a9e4b2d9f87b8c1ff03b93126079`
- `tree` == `f44e48d283b1edbc55e9267f15de685854790e34`
- 全量 diff 指纹：`git diff cda17eaf9103a9e4b2d9f87b8c1ff03b93126079..3a8191c37e13a8b881b4e950eb9d7cafa2bf228f | sha256sum` == `b236cdba3ddcab2edcd568a0ed71fbd26ffa863548ca30bd5703c34044df9703`
- 增量 diff 指纹：`git diff 453c816c144715a91cee3f88522ffd715ce41ffd..3a8191c37e13a8b881b4e950eb9d7cafa2bf228f | sha256sum` == `9f161b87804dbffcba42887836cd6bfad9d45e56985e8cd755fb95876f67a083`
- 全量白名单：11 文件全在 `crates/biliup-relay/src/**`；`Cargo.toml`、`crates/biliup-relay/Cargo.toml`、`Cargo.lock`、`crates/biliup-cli/**`、`app/**`、`crates/biliup-relay/src/webui/state.rs` 均为 **0 改动**。
- 署名核验：`git log --format="%H %ae %ce" cda17eaf9103a9e4b2d9f87b8c1ff03b93126079..3a8191c37e13a8b881b4e950eb9d7cafa2bf228f` 全部提交 author 与 committer 均为 `111715843+yayoinoyume@users.noreply.github.com`。
- 空白卫生：`git diff --check cda17eaf9103a9e4b2d9f87b8c1ff03b93126079..3a8191c37e13a8b881b4e950eb9d7cafa2bf228f` exit=0。
- 远端只读核验：`git ls-remote --heads origin` 核对 `feat/relay-integration == cda17eaf9103a9e4b2d9f87b8c1ff03b93126079`、`task/phase2/P2-04 == 3a8191c37e13a8b881b4e950eb9d7cafa2bf228f`、`master` 未被推动。

## 3. 冻结验收实测（不得删改任何子命令）
前置环境：
- `export PATH="$HOME/.cargo/bin:$PATH"`、`export CARGO_INCREMENTAL=0`
- 隔离密钥目录 `KEY_TMP=$(mktemp -d /tmp/p204-releaser-keys-XXXXXX) && export BILISTREAM_KEY_FILE="$KEY_TMP/test.key"`
- 验收前记录基线：`~/.config/bilistream/keys` 文件数、`/tmp/bilistream-*` 数量。
- 若当前工作区缺少 `out/` 或 `resources/editor/export-runtime.js`，先执行 `timeout 300 npm ci && timeout 300 npm run build`。

### 3.1 冻结命令 SHA256 自检 + 原样执行（外层 `timeout 600`）
先用 `printf "%s" "<CMD>" | sha256sum` 确认命令文本无尾随换行 SHA256 精确等于 `5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79` 后原样执行：
```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```
硬门槛：
- 整体退出码 `0`；
- `biliup-relay` lib 至少 `742 passed / 0 failed / 0 ignored`（且整合测试全过、总 `ignored == 0`）；
- `biliup-cli` 的 `relay_foundation`、`serve_on_listener`、`permissions` 全绿；
- `cargo check --locked --workspace --all-targets` 0 error；
- `libsqlite3-sys` 精确 `1` 份，`native-tls`/`openssl-sys` 精确 `0` 份。

### 3.2 零警告专项复核
- 执行 `touch crates/biliup-relay/src/lib.rs && timeout 180 cargo check --locked -p biliup-relay --all-targets`：必须 **0 error / 0 warning**；
- 立刻执行 `git checkout -- crates/biliup-relay/src/lib.rs` 恢复时间戳/状态。

### 3.3 连续 5 次默认并发复测（重点压测并发竞态）
- 连续执行 5 轮 `timeout 180 cargo test --locked -p biliup-relay`（保持默认多线程并发，严禁加 `--test-threads=1`）；
- 必须 **5/5 全绿**；如任何一轮出现偶发失败（特别是 r2 审查提醒过的 `danmaku` 与 `cluster` 并行窗口），立即如实判 `FAIL` 并贴出完整失败测试名与栈信息！

### 3.4 验后卫生与收尾
- 核对 `~/.config/bilistream/keys` delta == 0、`/tmp/bilistream-*` delta == 0；
- 核对无残留 `sleep`、僵尸进程、孤儿进程、残留 `bilistream-danmaku` 线程/进程；
- 验后复核 `HEAD`、全量/增量 diff 指纹与 `git status`（无任何源码改动）；
- 清理 `$KEY_TMP` 与本隔离工作区的 `target/` 目录（释放磁盘空间）。

## 4. 输出格式（正文直接输出完整放行报告，供编排者归档）
- 第一行必须明确给出：`VERDICT: PASS` 或 `VERDICT: FAIL`；
- 紧接着单独一行给出标准单行 JSON（不要换行，便于原样写入 `verdict.jsonl`），字段包括：`task_id`（`"P2-04"`）、`round`（`1`）、`verdict`（`"PASS"`/`"FAIL"`）、`sha`、`prev_sha`、`base_sha`、`tree`、`full_diff_sha256`、`incr_diff_sha256`、`frozen_cmd_sha256`、`exit_code`、`elapsed_seconds`、`relay_lib_passed`、`relay_failed`、`relay_ignored`、`cli_tests`、`relay_warnings`、`concurrent_retest`（如 `"5/5"`）、`keys_delta`、`tmp_delta`、`residual_procs`、`timestamp`；
- 随后列出完整锚点表、各条实测命令与关键输出、5 轮复测耗时、清理结果以及明确未覆盖边界（真实联网转播/推流/抓帧/扫码、开启方向弹幕实连、10s 停机超时真实等待、非 Linux 目标编译）。