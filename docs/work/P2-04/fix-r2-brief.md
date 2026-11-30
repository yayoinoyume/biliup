# P2-04 建造者修复单（r2：闭合 r1 审查唯一 P1-1 + 同步读/测试清理卫生项）

独立只读审查者（`P2-04-reviewer-r1`）对你的 r1 提交 `453c816c144715a91cee3f88522ffd715ce41ffd` 给出了 **`VERDICT: BLOCK`**（P0=0 / **P1=1** / P2=10）。除 1 处 P1-1 阻塞项外，其余 8 个模块主体规格与测试真实性均已过关。

## 1. Git 与白名单铁律（严禁破坏 r1 历史）
- **基于 `453c816c144715a91cee3f88522ffd715ce41ffd` 新增第 2 个 commit**：严禁 `git commit --amend`、严禁 `git reset`、严禁 `git push --force`。提交后必须满足：`HEAD^1 == 453c816c144715a91cee3f88522ffd715ce41ffd`、`BASE == cda17eaf9103a9e4b2d9f87b8c1ff03b93126079`。
- **严禁改动 `feat/relay-integration` 与 `master`**。
- **提交署名提前锁定**：提交前显式设置 `GIT_AUTHOR_EMAIL="111715843+yayoinoyume@users.noreply.github.com"` 与 `GIT_COMMITTER_EMAIL="111715843+yayoinoyume@users.noreply.github.com"`，一次成型，避免事后重写。
- **严格白名单**：全部改动仅限 `crates/biliup-relay/src/**`；`Cargo.toml`、`crates/biliup-relay/Cargo.toml`、`Cargo.lock`、`crates/biliup-cli/**`、`app/**`、`crates/biliup-relay/src/webui/state.rs` 保持 0 改动。
- **命令超时**：所有命令设严格 `timeout`。

## 2. 必改项（唯一阻塞项 P1-1）
### P1-1：`compat/cluster.rs:351-352` 弹幕指令开关运行时副作用被空桩吞掉
- **问题**：`crates/biliup-relay/src/compat/cluster.rs:351-352` 注释写着“单机直接改本地开关”，但函数体却是空实现 `pub async fn apply_danmaku_command_runtime_state(_enabled: bool) {}`。调用方 `webui/api/config.rs:928-929` 是保存 `enable_danmaku_command` 后唯一即时生效点，导致关闭/开启弹幕指令后门闸和客户端不会立即生效（要等下一轮 `run_bilistream` 周期）。
- **最小修法**：补全真实单机逻辑（与 `runtime.rs:1494-1503` 及上游 `cluster/sync.rs:203-212` 一致）：
```rust
pub async fn apply_danmaku_command_runtime_state(enabled: bool) {
    crate::plugins::enable_danmaku_commands(enabled);
    if enabled {
        if !crate::plugins::is_danmaku_running() {
            crate::plugins::run_danmaku();
        }
    } else if crate::plugins::is_danmaku_running() {
        crate::plugins::stop_danmaku().await;
    }
}
```
- **防踩坑与离线测试硬要求**：
  1. 修改前先完整读取 `crates/biliup-relay/src/plugins/danmaku.rs` 中 `enable_danmaku_commands`、`is_danmaku_commands_enabled`、`is_danmaku_running`、`run_danmaku`、`stop_danmaku` 的实现，以及 `webui/api/config.rs` 现有单测中所有涉及 `enable_danmaku_command` 的用例；
  2. 确认调用 `apply_danmaku_command_runtime_state(true/false)` 时，如果测试里开启了弹幕指令，测完后必须调用 `apply_danmaku_command_runtime_state(false)` / `stop_danmaku().await`（用 `Drop` 或显式清理）确保**绝不残留后台 tokio task、绝不向真实外网发请求**，也不污染其他并发测试（涉及全局状态则持有 `storage::lock_test_global()`）；
  3. 新增至少 1 条确定性离线单测（先 RED 验证旧空桩下门闸未翻转、再 GREEN 验证修后 `apply_danmaku_command_runtime_state` 立即翻转 `is_danmaku_commands_enabled()` 状态并在关闭路径安全收尾）。

## 3. 顺手清掉的高价值 P2 卫生项（机械改动，零契约变化）
1. **P2-1/2/3/4/5（消除 async worker 上的同步存储读）**：
   - `webui/api/config.rs:90-92`：`load_channels()`（被 `config_response:206` 与 `update_config:842` 在 async 上下文调用）移入 `tokio::task::spawn_blocking`；
   - `webui/api/manage.rs:73-74,159,194`：同步文档读移入 `tokio::task::spawn_blocking`（注意：不要修改 `mutate_document` 对外返回格式和 HTTP 状态码，保持上游契约）；
   - `webui/api/setup.rs:26-55`：`check_setup` 中的两次 `revision()` 并入同一 `spawn_blocking` 闭包；`setup.rs:274` 的 `storage::contains()` 移入 `spawn_blocking`；
   - `webui/api/` 下的 `storage` 模块（`pub mod storage;`）`:52-58`：`storage_status` 中 `revision("config.json")` 计算移入同一 `spawn_blocking` 闭包。
2. **P2-10（测试 RAII 清理守卫）**：
   - `webui/api/` 下 `storage` 模块的 3 个测试（原 `:213/262/300` 末尾显式调用 `storage::shutdown()`）改为使用 RAII `Drop` 守卫调用 `storage::shutdown()`，确保即便断言失败也不会让全局句柄指向已删临时目录。
3. **P2-9（测试名精准化）**：
   - `webui/api/crop.rs:466` 原测试名 `capture_frame_tool_times_out...` 实际测的是 `run_tool`，重命名为准确反映被测函数的名称（例如 `run_tool_times_out_and_reaps_child_process`）。

## 4. 明确不要动的内容（防止范围蔓延或引入回归）
- 不改 `crop.rs` 中 ffmpeg 参数顺序（P2-6，上游同源）；
- 不改 `manage.rs` 冲突 HTTP 状态码契约（P2-2 后半）；
- 不改 `compat/cluster.rs` 中 `fence_cluster_edit` 行为（P2-8）；
- 不补迁 `check_login_status` / `trigger_login`（留 `P2-05` 前处理）；
- 不碰 `biliup-cli`（restore 路由的 48MiB `DefaultBodyLimit` 留 `P2-05` 挂载时配）。

## 5. 冻结验收自测与推送（不自判 PASS）
环境变量：`export PATH="$HOME/.cargo/bin:$PATH"`、`export CARGO_INCREMENTAL=0`、隔离密钥 `KEY_TMP=$(mktemp -d /tmp/p204-builder-r2-keys-XXXXXX) && export BILISTREAM_KEY_FILE="$KEY_TMP/test.key"`（测完删除 `$KEY_TMP`）。
1. 原样执行冻结命令（命令文本 SHA256 == `5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79`，外层 `timeout 600`）：
```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```
2. 零警告复核：`touch crates/biliup-relay/src/lib.rs && timeout 180 cargo check --locked -p biliup-relay --all-targets`（0 error / 0 warning，之后 `git checkout -- crates/biliup-relay/src/lib.rs`）；
3. 连续 5 次默认并发复测：`timeout 180 cargo test --locked -p biliup-relay`（5/5 全绿，且测完核对无残留 `sleep`/后台/僵尸进程）；
4. 卫生核查：`~/.config/bilistream/keys` 与 `/tmp/bilistream-*` delta == 0；`git status --porcelain` 空；`git diff --check cda17eaf9103a9e4b2d9f87b8c1ff03b93126079..HEAD` exit=0；
5. 快进推送：`timeout 90 git push origin HEAD:refs/heads/task/phase2/P2-04`（禁 `--force`），并用 `git ls-remote --heads origin` 核对 `feat/relay-integration == cda17eaf9103a9e4b2d9f87b8c1ff03b93126079`、`task/phase2/P2-04 == HEAD`、`master` 未动。

## 6. 汇报要求
正文直接输出完整 r2 修复报告，必含：
- 新 `HEAD`、`HEAD^1`（== `453c816c144715a91cee3f88522ffd715ce41ffd`）、`tree`、全量 diff 指纹（`git diff cda17eaf9103a9e4b2d9f87b8c1ff03b93126079..HEAD | sha256sum`）与增量 diff 指纹（`git diff 453c816c144715a91cee3f88522ffd715ce41ffd..HEAD | sha256sum`）、r2 改动文件清单与行数统计、noreply 署名核对；
- P1-1（含 RED→GREEN 实测证据及 `run_danmaku()` 无联网/无泄漏核查结论）与 P2-1/2/3/4/5/9/10 逐项闭合清单；
- 冻结命令 / 0 warning / 5 次并发复测 / 卫生 delta / 远程推送实测输出。