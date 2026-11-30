# P3-00 独立放行验收任务书（r1：WSL2 隔离验证 + 卫生 delta==0 硬门禁）

你是独立放行者（运行于 WSL2 隔离工作树，**严禁**修改任何代码、**严禁**提交/推送/合并/删除分支）。
`P3-00` 提交 `eec6c71fd97639a8e9c5e31dd41300d30771a633` 已通过独立只读审查 `VERDICT: NO_BLOCK`（P0=0 / P1=0 / P2=5）。请基于干净 detached HEAD 独立执行全部门禁，最终回复第 1 行必须精确输出 `VERDICT: PASS` 或 `VERDICT: FAIL`，紧跟单行 `jsonl` verdict 代码块（由编排者归档至 `docs/work/P3-00/verdict.jsonl`）与完整中文验收报告（归档至 `docs/work/P3-00/release-r1.md`）。

## 0. 环境准备与验前/验后双锚点核验
1. 环境：命令前务必 `export PATH="$HOME/.cargo/bin:$PATH"`，所有命令设严格超时。若缺少 `out/` 或 `resources/editor/export-runtime.js`，先跑 `timeout 300 bash -lc 'npm ci && npm run build'`（只读构建，不得提交）。
2. 隔离检出：`timeout 45 git fetch origin && git checkout --detach eec6c71fd97639a8e9c5e31dd41300d30771a633`。
3. **验前与验后**各核验一次以下全部锚点（统一使用 `git -c diff.algorithm=myers diff`），任意漂移即判 `FAIL`：
   - `HEAD == eec6c71fd97639a8e9c5e31dd41300d30771a633`
   - `HEAD^1 == 2a23793f3ea6d7121e8c6f007addc471f810fa3f`
   - `git rev-parse HEAD^{tree} == 0326b2dac5c60282dafd61c8379b9c92e0bb57ff`
   - `git -c diff.algorithm=myers diff 2a23793f3ea6d7121e8c6f007addc471f810fa3f..eec6c71fd97639a8e9c5e31dd41300d30771a633 | sha256sum == ef5002330f94a082c9e5139dc949c1d8a855090583ffed64b998b82b21cf47ca`
   - 精确 7 个白名单文件：`crates/biliup-cli/src/lib.rs`、`crates/biliup-cli/src/server/app.rs`、`crates/biliup-cli/src/server/api/relay.rs`、`crates/biliup-cli/tests/relay_foundation.rs`、`crates/biliup-cli/tests/serve_on_listener.rs`、`crates/biliup-relay/src/lib.rs`、`crates/biliup-relay/src/plugins/niconico_session.rs`；零改动 `Cargo.toml`/`Cargo.lock`/`app/**`/`tauri-app/**`/`fleet*.rs`；
   - Git 署名：Author 与 Committer 均为 `111715843+yayoinoyume@users.noreply.github.com`；
   - `git diff --check 2a23793f3ea6d7121e8c6f007addc471f810fa3f..eec6c71fd97639a8e9c5e31dd41300d30771a633` exit=0；`git status --porcelain` 为空；
   - `git ls-remote --heads origin master feat/relay-integration task/phase2/P2-05 task/phase3/P3-00` 四分支精确匹配（`master=98370ec7cdfbc12003f945f3d529b3e173b1f9e2`、`feat/relay-integration=2a23793f3ea6d7121e8c6f007addc471f810fa3f`、`task/phase2/P2-05=2a23793f3ea6d7121e8c6f007addc471f810fa3f`、`task/phase3/P3-00=eec6c71fd97639a8e9c5e31dd41300d30771a633`）。

## 1. 卫生硬门禁（本卡核心验证目标：delta 必须严格 == 0）
- 验前记录 `~/.config/bilistream/keys` 文件数量与清单、`/tmp/bilistream-*` 数量、现有测试进程。
- 验后（完成冻结命令及全部专项复测后）对比：**`~/.config/bilistream/keys` 新增数必须严格 == 0**、`/tmp/bilistream-*` delta == 0、无残留测试/僵尸/孤儿进程！

## 2. 冻结验收命令（437 字节，SHA256 `662e3c8eca40c520597ed5226cc0c3898527fd8fcc60ab22cb290e93a23a9685`）
```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo test --locked -p biliup-cli --lib access && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```
- 执行前校验 `wc -c == 437` 且 `sha256sum == 662e3c8eca40c520597ed5226cc0c3898527fd8fcc60ab22cb290e93a23a9685`；外层 `timeout 600` 运行，exit 必须为 0。

## 3. 必做专项复测
1. 连跑 5 次 `cargo test --locked -p biliup-cli --test serve_on_listener`（每次 `timeout 60`），确认 **5/5 全绿**且 `~/.config/bilistream/keys` 零新增；
2. 连跑 20 次 `cargo test --locked -p biliup-cli --test relay_foundation relay_routes_enforce_the_three_role_matrix_and_the_restore_body_limit -- --exact`（每次 `timeout 60`，不加 `--test-threads=1`），确认 **20/20 全绿**；
3. 连跑 5 次 `cargo test --locked -p biliup-cli --test relay_foundation`（默认并发，`timeout 120`），确认 **5/5 全绿**；
4. 连跑 5 次 `cargo test --locked -p biliup-relay`（默认并发，`timeout 180`），确认 **5/5 全绿**（748+6）；
5. `touch crates/biliup-relay/src/lib.rs && timeout 180 cargo check --locked -p biliup-relay --all-targets` 确认 **0 error / 0 warning**，完后 `git checkout -- crates/biliup-relay/src/lib.rs` 复原。

## 4. 验后清理（必须执行，释放 WSL2 磁盘）
- 验后全部核验完成后，执行 `rm -rf target` 释放本隔离 worktree 的构建目录，汇报释放体积与 `df -h .`。

## 5. 输出格式
- 第 1 行：`VERDICT: PASS` 或 `VERDICT: FAIL`。
- 紧跟 `jsonl` 单行 JSON verdict（含 `task_id`="P3-00", `round`="r1", `verdict`, `sha`, `head`, `base`, `tree`, `diff_sha256`, `frozen_cmd_sha256`, `command`, `exit_code`, `duration_sec`, `expected_matched`, `counts`, `stress_20x`, `serve_on_listener_5x`, `relay_foundation_5x`, `biliup_relay_5x`, `relay_warnings`, `hygiene_delta`, `disk_cleaned`, `unverified_boundaries`），随后附完整验收报告。
