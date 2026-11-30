# P2-01 独立放行验收任务书（r1，基于 r3 NO_BLOCK 提交）

## 1. 角色边界与硬纪律
- 你是独立**放行者**，只读仓库源码并运行冻结验收命令与独立复测，**严禁修改任何仓库源码或提交**，**严禁 `git push` / 合并 / 打 tag**，**严禁触网跑真实推流/转播**。
- 仅基于你亲手执行的真实命令退出码与原始输出做出唯一独立裁定（`PASS` / `FAIL` / `VOID`），不得轻信建造者自测声称。
- 每条命令必须设置明确超时（`timeout`），避免卡死。

## 2. 锁定验收锚点（逐项自跑校验）
请在本隔离 worktree 中切换到待放行提交（共享 `bare.git` 中已存在）：
```bash
git checkout --detach d281319de5ac010b6586d3fa18a660d642f3e1ab
```
待核验锚点：
- **待放行提交 (HEAD)**：`d281319de5ac010b6586d3fa18a660d642f3e1ab`
- **期望父提交 (r2)**：`e3d9ff21954a78be1ded9f9e15c86a559a1e61a6`
- **总基准提交 (BASE)**：`574db234c41f341301f4297125ebe18394bcc3de`
- **期望总 diff 指纹**：`747d0ac447eb28469cbcb0b8b9ab33197e9f3f6f95925e303a59ff0c3acf9cad`（`git diff 574db234c41f341301f4297125ebe18394bcc3de..d281319de5ac010b6586d3fa18a660d642f3e1ab | sha256sum`）
- **严格白名单**：仅允许 `crates/biliup-relay/src/**` 与 `crates/biliup-relay/tests/**`；`Cargo.lock`、任何 `Cargo.toml`、`crates/biliup-cli/**`、`app/**`、`tauri-app/**` 必须零改动；`git diff --check BASE..HEAD` 退出码 0；放行前后 `git status --porcelain` 为空且 diff 指纹一致。

## 3. 冻结验收命令（SHA256 = `5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79`，不含末尾换行）
请先核验以下精确命令字符串的 SHA256（`printf '%s' '...' | sha256sum`）必须等于 `5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79`：
```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```

### 环境与防爆盘前置约束（用户硬要求，务必严格遵守）
1. **前置环境变量**：
   ```bash
   export PATH="$HOME/.cargo/bin:$PATH"
   export CARGO_INCREMENTAL=0
   export TMP_KEY_DIR="/tmp/p201-releaser-keys-$$"
   mkdir -p "$TMP_KEY_DIR"
   export BILISTREAM_KEY_FILE="$TMP_KEY_DIR/master.key"
   ```
   - 核验并记录跑前与跑后 `ls -1 ~/.config/bilistream/keys 2>/dev/null | wc -l`，确认新增 delta = 0；
2. **前端 gitignore 产物补齐**：
   - 检查本隔离 worktree 是否存在 `out/` 与 `resources/editor/export-runtime.js`（`biliup-cli` 内嵌资产所需）；若缺失，先执行 `npm ci && npm run build` 补齐（注意设置超时，并确认补齐后 `git status --porcelain` 仍为空）。
3. **执行以下 4 项必跑验收**：
   - **项 A**：完整运行上述冻结验收命令（退出码必须为 0，记录耗时、各 test suite 的 passed/failed/ignored、`libsqlite3-sys` 计数与 `native-tls/openssl-sys` 检查）；
   - **项 B**：执行 `touch crates/biliup-relay/src/lib.rs && CARGO_INCREMENTAL=0 cargo check --locked -p biliup-relay --all-targets`，确认 **0 error、0 warning**；
   - **项 C**：连续运行 **5 次** `CARGO_INCREMENTAL=0 cargo test --locked -p biliup-relay`，确认 **5/5 全绿**（0 failed / 0 ignored，记录每次耗时与通过数）；
   - **项 D**：复测后核验 `pgrep -x sleep` 无输出、无僵尸/孤儿进程，确认 `git status --porcelain` 为空、审后 diff 指纹与审前一致。
4. **收尾清理构建垃圾（用户防爆盘硬要求）**：
   - 所有验证全部完成并采集完证据后，删除本隔离 worktree 内本次生成的构建垃圾：
     ```bash
     rm -rf "$TMP_KEY_DIR" target node_modules .next out resources/editor/export-runtime.js
     ```
     （**严禁**触碰 `.git`、任何源码、`~/.cargo`、`~/.rustup` 或其他 worktree！）
   - 清理后再次确认 `git status --porcelain` 为空并在报告中注明已清理完毕。

## 4. 交付输出要求
请在最终回复中给出：
1. **单行 JSON 裁定**（放在最前，方便编排者直接归档为 `docs/work/P2-01/verdict.jsonl`），包含字段：
   `{"task_id":"P2-01","round":"r1","verdict":"PASS|FAIL|VOID","sha":"d281319de5ac010b6586d3fa18a660d642f3e1ab","base_sha":"574db234c41f341301f4297125ebe18394bcc3de","diff_fingerprint":"747d0ac447eb28469cbcb0b8b9ab33197e9f3f6f95925e303a59ff0c3acf9cad","frozen_cmd_sha256":"5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79","exit_code":0,"summary":"...","timestamp":"<ISO>"}`
2. 完整简洁的实测记录（各项命令退出码、通过数、耗时、资源与垃圾清理核查、未覆盖范围与风险）。