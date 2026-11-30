# 任务书：INV-P1-A2（bilistream 插件层与运行时引擎耦合边界取证）

- 主项目根绝对路径（Omarchy）：`/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>`
- 任务号：`INV-P1-A2`（原 `INV-P1-A` 拆分后的插件与运行时专查任务）
- 目标仓库：`yayoinoyume/bilistream`（基准 SHA：`9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`，分支 `main`）
- 允许路径（只读调查，禁止修改仓库内任何文件）：仅可在主项目根写入 `docs/work/INV-P1-A2/evidence.md`
- 产物落点：`/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INV-P1-A2/evidence.md`

## 1. 目标
聚焦用脚本化 `rg` 摸清 `src/plugins/*`（全部 30 文件）与 `src/runtime.rs` 的模块依赖拓扑、对非 Phase 1 模块（`history`/`webui`/`cluster`/`notify`/`tray`/`updater`）的完整外部符号调用清单，以及测试数量分布，供编排者精确拆分 Phase 1 后续叶子任务书（B 站控制 / 平台发现与拉流 / FFmpeg / 弹幕与违规 / Runtime 总控）。

## 2. 证据（已知起点）
- 目标仓库：`yayoinoyume/bilistream` @ `9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`
- 已知 `plugins/bilibili.rs`、`plugins/danmaku_client.rs`、`runtime.rs` 等引用了 `crate::history`、`crate::webui::state`、`crate::cluster`、`crate::notify`。

## 3. 做什么（优先用 `rg` 与简洁统计命令，切勿逐行通读 3.7 万行代码；每条结论带 `文件:行号` 或准确计数）
1. **`src/plugins/*` + `src/runtime.rs` 分文件指标表**：一次性统计每个文件的行数、`#[test]` / `#[tokio::test]` 数量，以及引用的同级 `crate::plugins::*` 模块列表（按 5 个子域分组：A. 通用与基础 `http/subprocess/wbi/stream_item/source_status/banned_keywords/violation_notice/mask_pairing/warning_exempt`；B. B 站控制与弹幕 `bilibili/danmaku/danmaku_client/danmaku/warning`；C. 平台发现与拉流 `youtube*/holodex*/twitch*/niconico*/riot`；D. 推流与调度策略 `ffmpeg/priority`；E. 总控 `runtime.rs`）。
2. **对非 Phase 1 模块的完整外部符号清单（核心产出）**：用 `rg` 提取 `src/plugins/*` 与 `src/runtime.rs` 中所有命中 `crate::(history|webui|cluster|notify|tray|updater)::[A-Za-z0-9_:]*` 的唯一路径，按目标模块分组列出：
   - 精确符号路径、调用文件与首次/代表性行号、总调用次数；
   - 区分「主代码调用」vs「仅 `#[cfg(test)]` 调用」；
   - 读原定义处 1–5 行，附上关键函数/常量/结构体签名（特别关注 `history`、`webui::state`、`cluster`、`notify` 的核心边界函数，以便编排者决定哪些在 Phase 1 做薄 port/shim，哪些在 Phase 1 直接接入）。
3. **关键全局状态与进程生命周期钩子**：列出 `src/plugins/*` 与 `src/runtime.rs` 中的 `OnceLock` / `lazy_static` 全局对象，以及启动与优雅停机（停止监控、停弹幕、杀 FFmpeg 进程组）的精确入口函数和行号。
4. **插件层与运行时新增的 Cargo 依赖**：对照 `bilistream/Cargo.toml`，补充列出 `plugins/*` 与 `runtime.rs` 额外用到的第三方 crate（如 `tokio-tungstenite`、`flate2`、`brotli`、`byteorder`、`qrcode`、`md-5`、`reqwest-middleware`、`reqwest-retry` 等）及对应引入文件。

## 4. 不许碰
- 严禁修改、新增、删除 `bilistream` 仓库内任何文件；严禁读取真实 cookie/凭据文件。

## 5. 约束
- 所有命令带 `timeout`；以 `rg` / 脚本聚合为主，务必在 10–12 分钟内产出结构清晰、可直接查表的 `evidence.md`；未知项标 `UNKNOWN`。

## 6. 验收标准（冻结）
```bash
test -s "/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INV-P1-A2/evidence.md" && test "$(git rev-parse HEAD)" = "9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287" && test -z "$(git status --porcelain)"
```
