# P2-01 第 3 轮最小修补指令（经用户批准）

## 1. 背景与当前锚点
- 你在 `task/phase2/P2-01` 上的 r2 提交 `e3d9ff21954a78be1ded9f9e15c86a559a1e61a6` 已完成独立复审（`review-r2.md`）：r1 的 3 个 P1 主路径全部闭合，但复审揪出 **1 个新残余 P1（阻塞）**，已获用户批准做第 3 轮最小修补。
- **Git 锚点与铁律**：
  - 必须基于当前分支 `task/phase2/P2-01` 的 `HEAD = e3d9ff21954a78be1ded9f9e15c86a559a1e61a6` **新增 1 个干净提交**；
  - **严禁 `git commit --amend` / `rebase` / 改写历史**；严禁 `git push` / 合并 `master` / 打 tag；
  - **总基准提交 (BASE)** 仍为 `574db234c41f341301f4297125ebe18394bcc3de`；
  - **严格白名单**：仅允许改动 `crates/biliup-relay/src/**` 与 `crates/biliup-relay/tests/**`；严禁改动 `Cargo.lock`、任何 `Cargo.toml`、`crates/biliup-cli/**`、`app/**`、`tauri-app/**`。

## 2. 本轮精确修改清单（最小改动，不扩散范围）
1. **[必修 P1 - 阻塞项] 监控线程“运行时创建失败”早退分支终态写入顺序反了**
   - 位置：`crates/biliup-relay/src/lib.rs:237-243`
   - 问题：目前是先 `thread_pending.store(false, Ordering::SeqCst)` 再 `thread_cleaned.store(true, Ordering::SeqCst)`，与正常终态 `lib.rs:258-259`（先 `cleaned=true` 再 `pending=false`）顺序相反；极端并发交错下会让实例永久卡死在 `CleanupPending`。
   - 最小修法：调整为先 `thread_cleaned.store(true, Ordering::SeqCst)` 再 `thread_pending.store(false, Ordering::SeqCst)`；**抽成两处共用的小 helper**（例如 `mark_monitor_cleaned(cleaned: &AtomicBool, pending: &AtomicBool)`），保证正常终态与早退分支绝不再漂移。
2. **[必修高价值 P2-1] Niconico 门控对齐运行态**
   - 位置：`crates/biliup-relay/src/compat/webui.rs:431`
   - 问题：目前仅判 `niconico_configured`，与 `runtime.rs:1723` 的 `enable_monitor && niconico_configured` 不一致，会导致 `enable_monitor=false` 且已配置时状态卡片抖动。
   - 最小修法：改为 `if cfg.niconico.enable_monitor && crate::plugins::niconico_configured(&cfg.niconico)`，并在单测里补一条 `enable_monitor=false` 且已配置时为 `None` 的回归断言。
3. **[必修高价值 P2-4] 消除 `AlreadyRunning` 测试断言竞态**
   - 位置：`crates/biliup-relay/src/lib.rs:624-630`
   - 问题：第一次 `spawn(|| async {})` 可能先于第二次 `spawn` 跑完，偶发误报。
   - 最小修法：改用同文件已有的 `gated_monitor()`，等待 `monitor_started` 后再断言第二次返回 `AlreadyRunning`。
4. **[顺手确认 P2-2] `app_state.rs:168` 的 `ui_events::publish(kind)` 双发**
   - 核对是否无任何测试或规格 3.4 要求在此处双发；若无依赖则直接删掉该行，使 `ui_events` 严格作为独立单一总线（若保留则说明理由并写清注释；优先删除保持干净）。
5. **明确不做**：不碰 panic `catch_unwind`（P2-3/P2-7）、不引入并发 API 单飞锁（P2-5，留给 P2-03）、不改现有 `FFMPEG_TEST_GUARD` 测试结构，严禁新增 `#[ignore]` 或 crate 级 `#![allow(...)]`。

## 3. 防爆盘与资源治理硬纪律（用户最新要求，务必遵守）
- **禁用增量缓存膨胀**：所有 `cargo` 编译/测试命令一律显式加 `CARGO_INCREMENTAL=0`（不新增 `target/debug/incremental/` 垃圾）；
- **复用现有构建目录**：**不要删除**当前 worktree 已有的 `target/debug/build/`（本轮复用以节省时间，待放行后由编排者归档统一回收）；
- **命令超时与无垃圾残留**：每条 shell 命令设合理超时；不在仓库内残留临时文件；如在 `/tmp` 建临时文件结束后立即删除；
- **默认密钥目录检查**：测试前后记录 `ls -1 ~/.config/bilistream/keys 2>/dev/null | wc -l`，确认本轮测试新增为 0（若发现新写测试会碰默认密钥目录，务必为该测试隔离临时密钥路径；严禁误删非本次产生的旧文件）。

## 4. 冻结验收命令（SHA256 = `5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79`）与自测要求
1. 跑完冻结验收命令并确认退出码 `0`（命令主体一字不改，仅前置环境变量 `export PATH="$HOME/.cargo/bin:$PATH" CARGO_INCREMENTAL=0`）：
```bash
export PATH="$HOME/.cargo/bin:$PATH" CARGO_INCREMENTAL=0
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```
2. 单独确认 `CARGO_INCREMENTAL=0 cargo check --locked -p biliup-relay --all-targets` 必须 **0 error、0 warning**（如无变化可先 `touch crates/biliup-relay/src/lib.rs` 再 check 确认真实 0 warning）；
3. 提交之后，连续执行 **5 次** `CARGO_INCREMENTAL=0 cargo test --locked -p biliup-relay`，必须 **5/5 全绿**（0 failed / 0 ignored）；
4. 复测后核验：
   - `git status --porcelain` 为空；
   - `git diff --stat 574db234c41f341301f4297125ebe18394bcc3de..HEAD` 全部路径在白名单内；
   - `git diff --check 574db234c41f341301f4297125ebe18394bcc3de..HEAD` 退出码 0；
   - 无残留 `sleep` 进程、无僵尸/孤儿进程；
   - 不自判 PASS，等待独立复审与独立放行。

## 5. 交付输出要求
在最终回复中输出完整结构化交付报告（供编排者归档到 `docs/work/P2-01/report-r3.md`），必须包含：
- 新提交 SHA、父提交 SHA（必须等于 `e3d9ff21954a78be1ded9f9e15c86a559a1e61a6`）、基准 SHA（`574db234c41f341301f4297125ebe18394bcc3de`）、总 diff 指纹（`git diff 574db234c41f341301f4297125ebe18394bcc3de..HEAD | sha256sum`）与文件清单；
- 逐条对应本轮 4 项修改的精确 `path:line` 与代码说明；
- 冻结验收命令、`cargo check`、5 次复测的真实通过数/耗时/退出码；
- 资源治理核查结果（`CARGO_INCREMENTAL=0`、`~/.config/bilistream/keys/` 前后计数、进程检查、`git status`）。
