# 任务书：INV-P1-A（bilistream 核心转播引擎迁入依赖与兼容性取证）

- 主项目根绝对路径（Omarchy）：`/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>`
- 任务号：`INV-P1-A`
- 目标仓库：`yayoinoyume/bilistream`（基准 SHA：`9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`，分支 `main`）
- 允许路径（只读调查，禁止修改仓库内任何文件）：仅可在主项目根写入证据产物 `docs/work/INV-P1-A/evidence.md`
- 产物落点：`/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INV-P1-A/evidence.md`（同时在最终回复中给出简明摘要）

## 1. 目标
为「将 `bilistream` 核心转播引擎迁入 `biliup` 的 `crates/biliup-relay`（Phase 1）」提供 100% 代码实证，摸清核心模块内部依赖、对非 Phase 1 模块的跨模块耦合、`rusqlite 0.40 -> 0.32` 差异、Rust Edition 2024 破坏点、路径硬编码点以及 Phase 1 所需 Cargo 依赖，避免拆分和实现阶段盲猜踩坑。

## 2. 证据（已知起点）
- 前期全仓调研证据：`/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INV-01/evidence.md`（已确认核心非 cluster/history/webui/notify 文件合计约 42,990 行、1,392 个 Rust 测试）。
- 已批准方案：`/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INTEGRATION-PLAN/proposal.md`（Phase 1 目标：迁入加密存储 `relay.db` 与备份导入/导出、B 站直播控制与账号桥接、YT/TW/NC 发现与拉流、FFmpeg 直推/HLS 缓存/裁剪/断流重连、弹幕指令与违规秒停播/豁免/优先频道/防撞车/LoL 检查）。
- Phase 0 已验证结论：`biliup` workspace 为 Rust Edition 2024 + `rusqlite 0.32.1`（共享唯一 `libsqlite3-sys 0.30.1`），禁止 `native-tls` / `openssl-sys`。

## 3. 做什么（只读取证，每条结论必带 `文件:行号`）
1. **核心模块清单与内部依赖拓扑（DAG）**：逐一盘点 `src/storage/*`、`src/config.rs`、`src/app_state.rs`、`src/events/*`、`src/logging.rs`、`src/deps.rs`、`src/test_support.rs`、`src/plugins/*`（全部 30 个文件）、`src/runtime.rs` 的精确行数、`#[test]` / `#[tokio::test]` 数量，以及它们彼此之间的 `crate::` 引用关系。
2. **对非 Phase 1 模块的完整跨模块引用清单**：用 `rg` 穷举上述核心模块中对 `crate::history`、`crate::webui`、`crate::cluster`、`crate::notify`、`crate::tray`、`crate::updater` 的全部引用点，按模块汇总出**精确符号清单（函数/结构体/常量签名 + 调用位置 + 是否仅在 `#[cfg(test)]`）**，标清哪些仅需薄接口/空实现（port/stub）即可编过且不影响核心逻辑，哪些在测试中直接构造了 `history::writer` 等真实对象。
3. **`rusqlite 0.40.1 -> 0.32.1` 兼容差异核查**：逐行核查 `src/storage/*`（及核心模块其他用到 `rusqlite` 的文件）调用的 `rusqlite` 类型、方法、错误类型和 feature（尤其 `fallible_uint`、`backup`、`hooks`、`Connection` API 等），列出在 `0.32.1` 下可能不兼容的精确行号与写法。
4. **Rust Edition 2024 迁移检查点**：用 `rg` 扫描核心模块中所有 `env::set_var` / `env::remove_var`、`static mut`、`gen` 标识符、`unsafe fn` 内部未包 `unsafe {}`、以及可能的临时值生命周期告警点，列出文件与精确行号统计。
5. **路径硬编码与全局状态收口清单**：穷举核心模块中全部 `current_exe()`、相对路径（`data/`、`.wbi_cache`、`runtime/`、`cookies` 等）与关键全局单例（`OnceLock` / `lazy_static`）的初始化与清理点，确认统一改为由 `RelayInitConfig.data_dir` 注入的精确改动面。
6. **Phase 1 最小 Cargo 依赖清单**：对照 `bilistream/Cargo.toml`，列出仅编译运行核心模块（不含 `tray`/`webui`/`updater`/`cluster`/`notify`）所需的 crate 及对应 feature，标出其中依赖平台特定 crate（如 Windows `winapi`、Unix `libc`）的点。

## 4. 不许碰
- 禁止修改、新增、删除 `yayoinoyume/bilistream` 仓库内任何文件。
- 禁止读取任何真实凭据、`.env`、cookies、密钥文件。
- 禁止提出主观产品方案替代建议（仅呈报客观代码事实与模块边界事实）。

## 5. 约束
- 所有终端命令必须带 `timeout`（如 `timeout 30 rg ...`）。
- 未知项一律标 `UNKNOWN`，严禁猜测编造行号。
- 开始与结束均执行 `git rev-parse HEAD` 与 `git status --porcelain` 证实版本一致且工作区干净。

## 6. 验收标准（冻结）
运行以下命令且全部退出码为 0：
```bash
test -s "/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INV-P1-A/evidence.md" && test "$(git rev-parse HEAD)" = "9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287" && test -z "$(git status --porcelain)"
```
且证据包完整包含第 3 节全部 6 大章节、全部结论均带 `文件:行号` 实证。
