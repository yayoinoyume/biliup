# P2-01 r3 独立只读复审任务书

## 1. 角色边界与硬纪律
- 你是独立**审查者**，仅对 `P2-01` 第 3 轮提交执行 **100% 纯只读静态代码审查**。
- **严禁**修改任何仓库源码、**严禁**执行 `cargo` / `npm` 编译测试（不产生任何 `target/` 或 `node_modules/` 构建垃圾）、**严禁**联网拉取或 `git push`。
- 每条只读 shell 命令均设合理超时；结束后确认本工作区 `git status --porcelain` 为空、审前审后 diff 指纹一致。
- 最终必须在回复中给出明确裁定：`VERDICT: NO_BLOCK` 或 `VERDICT: BLOCK`，并在最终回复中输出完整审查正文（供编排者归档为 `docs/work/P2-01/review-r3.md`）。

## 2. 审查目标与锁定锚点
请先在本隔离 worktree 内切换到待审提交（该提交在共享 `bare.git` 中）：
```bash
git checkout --detach d281319de5ac010b6586d3fa18a660d642f3e1ab
```
待核验锚点：
- **待审提交 (HEAD)**：`d281319de5ac010b6586d3fa18a660d642f3e1ab`
- **期望父提交 (r2)**：`e3d9ff21954a78be1ded9f9e15c86a559a1e61a6`（验证未 amend/rebase）
- **总基准提交 (BASE)**：`574db234c41f341301f4297125ebe18394bcc3de`
- **期望总 diff 指纹**：`747d0ac447eb28469cbcb0b8b9ab33197e9f3f6f95925e303a59ff0c3acf9cad`（`git diff 574db234c41f341301f4297125ebe18394bcc3de..d281319de5ac010b6586d3fa18a660d642f3e1ab | sha256sum`）
- **严格路径白名单**：仅允许 `crates/biliup-relay/src/**` 与 `crates/biliup-relay/tests/**`；`Cargo.lock`、任何 `Cargo.toml`、`crates/biliup-cli/**`、`app/**`、`tauri-app/**` 必须零改动。

## 3. 背景摘要（承接 r2 复审）
- r2 复审（`e3d9ff21...`）已确认 r1 的 3 个 P1 主路径全部闭合，仅因 **1 个新残余 P1** 被 BLOCK：`crates/biliup-relay/src/lib.rs:237-243` 监控线程“运行时创建失败”早退分支写入顺序反了（先 `pending=false` 后 `cleaned=true`），极端并发下可导致永久 `CleanupPending`。
- r3 建造者仅改动 3 个文件（`+29 -8`），声称已闭合：
  1. **[P1 阻塞]** `lib.rs:404` 新增 `mark_monitor_cleaned(cleaned, pending)`（先 `cleaned.store(true, SeqCst)` 再 `pending.store(false, SeqCst)`），`lib.rs:241` 早退与 `lib.rs:255` 正常结束共用；
  2. **[P2-1]** `compat/webui.rs:431` Niconico 门控改为 `if cfg.niconico.enable_monitor && crate::plugins::niconico_configured(&cfg.niconico)`，与 `runtime.rs:1723` 对齐，并在 `webui.rs:597` 补回归断言；
  3. **[P2-4]** `lib.rs:624-641` `AlreadyRunning` 测试改用 `gated_monitor()` 等待 `monitor_started` 后再断言，并正确 release；
  4. **[P2-2 裁定项]** `app_state.rs:168-170` 保留 `crate::ui_events::publish(kind)` 转发并加注释，理由是 `STATUS` 事件只经由 `AppState::update_status_cache*` 内部 `self.publish` 生产，删掉会导致 P2-03 SSE 收不到 `STATUS`。

## 4. 本轮必核清单（请直接自读源码验证，不得轻信建造者报告）
1. **Git 与范围校验**：验证 `git rev-parse HEAD^1`、总 diff 指纹、`git diff --name-only BASE..HEAD` 白名单、`git diff --check BASE..HEAD`，并检查 r3 增量 diff（`git diff e3d9ff21..d281319d`）。
2. **P1 闭合性核验**：自读 `crates/biliup-relay/src/lib.rs` 监控线程全部退出路径与 `stop_monitor_loop_with_timeout`、`spawn_monitor_loop_with`、`Drop`，确认 `mark_monitor_cleaned` 的原子序与两处调用点是否彻底闭合该 P1（panic 路径已按 r2 裁定为延后 P2，不作本轮 P1）。
3. **P2-1 / P2-4 闭合性核验**：自读 `compat/webui.rs` 与 `runtime.rs:1723` 附近源码核对 Niconico 门控与新测试断言；自读 `lib.rs:624-641` 确认无竞态、无死锁、锁顺序与既有 `FFMPEG_TEST_GUARD` 规则一致。
4. **P2-2 转发核验**：自读 `app_state.rs:168-170` 及全 crate `STATUS` 生产点，核实建造者“删掉该行会导致 `ui_events` 收不到 STATUS”是否属实，并裁定“保留+注释”是否可接受（不阻塞）。
5. **红线与回归扫描**：确认 r3 增量 diff 无新增 `#[ignore]`、无 crate 级 `#![allow(...)]`、无硬编码假数据/空壳测试、未引入新 P0/P1。
6. **结论输出**：明确输出 `VERDICT: NO_BLOCK` 或 `VERDICT: BLOCK`、P0/P1/P2 计数及审前审后指纹一致性。
