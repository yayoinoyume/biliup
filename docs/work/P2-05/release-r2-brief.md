# P2-05 独立放行验收任务书（r2：WSL2 隔离复跑 + 413/RST 稳定性压力复测）

你是独立放行者（运行于 WSL2 隔离工作树，**严禁**修改任何代码、**严禁**提交/推送/合并/删除分支）。
`P2-05` r2 提交 `2a23793f3ea6d7121e8c6f007addc471f810fa3f` 已通过独立只读审查 `VERDICT: NO_BLOCK`（P0=0 / P1=0 / P2=10）。请基于干净 detached HEAD 独立执行全部门禁与专项复测，最终回复第一行必须精确输出 `VERDICT: PASS` 或 `VERDICT: FAIL`，紧跟单行 JSON verdict（由编排者归档至 `docs/work/P2-05/verdict.jsonl`）以及完整放行报告正文（归档至 `docs/work/P2-05/release-r2.md`）。

## 0. 环境准备与验前/验后双锚点核验
1. 环境：命令前务必 `export PATH="$HOME/.cargo/bin:$PATH"`，所有命令必须设严格超时。若仓库内缺少前端构建产物 `out/` 或 `resources/editor/export-runtime.js`，先运行 `timeout 300 bash -lc 'npm ci && npm run build'`（只读构建，不得提交）。
2. 隔离检出：执行 `timeout 45 git fetch origin && git checkout --detach 2a23793f3ea6d7121e8c6f007addc471f810fa3f`。
3. **验前与验后**各核验一次以下全部锚点（统一使用 `git -c diff.algorithm=myers diff`），任意一项漂移直接判 `FAIL`：
   - `HEAD == 2a23793f3ea6d7121e8c6f007addc471f810fa3f`
   - `HEAD^1 == 3121b7d802684cc0832c4be33f44759079d6231a`
   - `HEAD^1^1 == 3a8191c37e13a8b881b4e950eb9d7cafa2bf228f`
   - `git rev-parse HEAD^{tree} == 8db1221dbab880bf303294c3f0ede82cd3626c1b`
   - 全量 diff 指纹：`git -c diff.algorithm=myers diff 3a8191c37e13a8b881b4e950eb9d7cafa2bf228f..2a23793f3ea6d7121e8c6f007addc471f810fa3f | sha256sum == b9a343950cc57eb784ac30ccebd196b22fed8309d44fd35eb610667127fb20f0`
   - 增量 diff 指纹：`git -c diff.algorithm=myers diff 3121b7d802684cc0832c4be33f44759079d6231a..2a23793f3ea6d7121e8c6f007addc471f810fa3f | sha256sum == c55f60027b7cd4575239817f8c3006a11ac4d731bd74fed8fb025bf1d3668993`
   - 全量白名单（18 文件全部落入 8 条白名单，零改动 `Cargo.toml` / `crates/*/Cargo.toml` / `Cargo.lock` / `app/**` / `tauri-app/**` / `fleet*.rs`）；
   - Git 署名：`git log -1 --format=fuller 2a23793f3ea6d7121e8c6f007addc471f810fa3f` 的 Author 与 Committer 均为 `111715843+yayoinoyume@users.noreply.github.com`；
   - `git diff --check 3a8191c37e13a8b881b4e950eb9d7cafa2bf228f..2a23793f3ea6d7121e8c6f007addc471f810fa3f` 退出码 0；
   - `git ls-remote --heads origin feat/relay-integration task/phase2/P2-04 task/phase2/P2-05 master` 四分支精确匹配（`master=98370ec7cdfbc12003f945f3d529b3e173b1f9e2`、`feat/relay-integration=3a8191c37e13a8b881b4e950eb9d7cafa2bf228f`、`task/phase2/P2-04=3a8191c37e13a8b881b4e950eb9d7cafa2bf228f`、`task/phase2/P2-05=2a23793f3ea6d7121e8c6f007addc471f810fa3f`）。

## 1. 卫生基线（验前/验后对比 delta 必须为 0）
- 验前记录 `~/.config/bilistream/keys`（若存在）文件清单与数量、`/tmp/bilistream-*` 数量、以及现有测试相关进程。
- 验后核对：无新增残留密钥文件（delta == 0）、无新增 `/tmp/bilistream-*`（delta == 0）、无残留 `sleep`/僵尸/孤儿进程。

## 2. 冻结验收命令（逐字节严格匹配，先验 SHA256 再执行）
- **冻结命令原文（437 字节，无尾随换行）**：
```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo test --locked -p biliup-cli --lib access && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```
- **冻结命令 SHA256**：`662e3c8eca40c520597ed5226cc0c3898527fd8fcc60ab22cb290e93a23a9685`
- 执行前必须用 `printf "%s" "$CMD" | wc -c`（须为 `437`）与 `printf "%s" "$CMD" | sha256sum` 校验严格等于上述 SHA256，并在报告与 verdict JSON 中原样记录。
- 外层加 `timeout 600` 运行冻结命令，记录精确退出码、耗时、各测试套 passed/failed/ignored 计数、`libsqlite3-sys` 计数与 `native-tls`/`openssl-sys` 计数。任意一步非 0 即判 `VERDICT: FAIL`。

## 3. 必做专项复测（吸收 r1 FAIL 教训与 r2 独立审查复核提示）
1. **413/RST 稳定性压力复测（20/20 强门禁）**：
   - 连续运行 20 次 `cargo test --locked -p biliup-cli --test relay_foundation relay_routes_enforce_the_three_role_matrix_and_the_restore_body_limit -- --exact`（每次设 `timeout 60`，不加 `--test-threads=1`），必须 **20/20 全绿**；任意一次失败即判 `FAIL` 并保留完整失败栈。
2. **整文件并发集成复测（5/5 强门禁）**：
   - 连续运行 5 次 `cargo test --locked -p biliup-cli --test relay_foundation`（默认并发，每次 `timeout 120`），必须 **5/5 全绿**（每次 4 passed / 0 failed / 0 ignored）。
3. **转播库并发复测（5/5 强门禁）**：
   - 连续运行 5 次 `cargo test --locked -p biliup-relay`（默认并发，每次 `timeout 180`），必须 **5/5 全绿**（每次 lib 746 + phase1_lifecycle 6，0 failed / 0 ignored）。
4. **biliup-relay 0 warning 强核验**：
   - 在保持 git 干净的前提下（先 `touch crates/biliup-relay/src/lib.rs`，跑 `timeout 180 cargo check --locked -p biliup-relay --all-targets`，最后 `git checkout -- crates/biliup-relay/src/lib.rs` 复原），核实 `biliup-relay` 0 error / 0 warning（不计入主仓既有 crate warning，但主仓须 0 error）。
5. **审查提示额外观察项（记录事实，如实报告）**：
   - 记录 `relay_foundation` 输出中是否出现外网超时或明显耗时抖动；
   - 核对测试前后 `git status --porcelain`（除未跟踪前端产物 `out/`、`resources/editor/export-runtime.js` 若本机新建外，不得改动任何 tracked 文件）。

## 4. 验后清理（必须执行，释放 WSL2 磁盘空间）
- 全部测试与验后锚点/卫生检查完成后，执行 `rm -rf target`（仅清当前隔离 worktree 的 `target` 目录）释放 WSL2 磁盘空间，并汇报释放体积与剩余磁盘 `df -h .`。

## 5. 输出格式要求
- 第 1 行：`VERDICT: PASS` 或 `VERDICT: FAIL`。
- 紧接一段 `jsonl` 代码块，含单行结构化 verdict JSON（字段含 `task_id`="P2-05", `round`="r2", `verdict`, `sha`, `head`, `base`, `prev_sha`, `tree`, `diff_sha256`, `inc_diff_sha256`, `frozen_cmd_sha256`, `command`, `exit_code`, `duration_sec`, `expected_matched`, `counts`, `stress_20x`, `relay_foundation_5x`, `biliup_relay_5x`, `relay_warnings`, `hygiene_delta`, `disk_cleaned`, `unverified_boundaries`）。
- 其后附清晰简洁的中文验收报告（验前/验后双锚点表、冻结命令原始关键输出、20×/5×/5× 复测耗时表、0 warning、卫生 delta、磁盘清理与未覆盖边界）。
