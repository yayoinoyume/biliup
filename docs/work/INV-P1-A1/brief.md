# 任务书：INV-P1-A1（bilistream 底层基建 + rusqlite 0.32 + Edition 2024 + 路径收口取证）

- 主项目根绝对路径（Omarchy）：`/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>`
- 任务号：`INV-P1-A1`（原 `INV-P1-A` 因范围过大超时取消，已拆分为 `INV-P1-A1` 与 `INV-P1-A2`）
- 目标仓库：`yayoinoyume/bilistream`（基准 SHA：`9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`，分支 `main`）
- 允许路径（只读调查，禁止修改仓库内任何文件）：仅可在主项目根写入 `docs/work/INV-P1-A1/evidence.md`
- 产物落点：`/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INV-P1-A1/evidence.md`

## 1. 目标
聚焦取证 `bilistream` 底层基建模块（约 5,000 行）以及核心模块跨全仓的 3 项硬兼容检查（`rusqlite 0.32`、Edition 2024、路径硬编码），为 Phase 1 首批叶子任务书（P1-01 底层存储与配置迁入）提供精确代码实证。

## 2. 证据（已知起点）
- 目标仓库：`yayoinoyume/bilistream` @ `9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`
- 目标宿主环境（来自 `INV-P1-B`）：`biliup` 为 Rust Edition 2024，`rusqlite = 0.32.1`（无 `fallible_uint` feature，与 `sqlx-sqlite 0.8.6` 共享单一 `libsqlite3-sys 0.30.1`），禁止 `native-tls` / `openssl-sys`。

## 3. 做什么（聚焦高效，优先用 `rg` 精确扫描，勿通读无关插件代码；全部结论带 `文件:行号`）
1. **底层基建模块清点与外部引用**：盘点 `src/storage/*`、`src/config.rs`、`src/app_state.rs`、`src/events/*`、`src/logging.rs`、`src/logging/test_capture.rs`、`src/deps.rs`、`src/test_support.rs` 的精确行数、`#[test]` / `#[tokio::test]` 数量、以及这些文件对 `crate::(plugins|runtime|webui|cluster|history|notify|tray|updater)` 的全部引用点（去重列出符号与精确行号）。
2. **`rusqlite 0.40.1 -> 0.32.1` 兼容核查**：用 `rg` 找出 `src/storage/*`（及核心非 history/cluster 文件）全部 `rusqlite` 导入与 API 调用点，重点核查是否使用了 `fallible_uint`、`0.33+` 新增方法、`backup`、`hooks`、`Params`/错误变体等，给出精确行号与写法。
3. **Rust Edition 2024 扫描（覆盖核心目录 `src/storage` `src/config.rs` `src/app_state.rs` `src/events` `src/logging*` `src/deps.rs` `src/plugins` `src/runtime.rs`）**：用 `rg` 一次性扫描 `set_var`、`remove_var`、`static mut`、`\bgen\b`、`unsafe fn` 命中位置，按文件汇总行号与条数。
4. **路径硬编码与数据目录收口清单**：用 `rg` 扫描核心目录全部 `current_exe`、`.wbi_cache`、`cookies.json`、`cookies.txt`、`bilistream.db`、`history.sqlite`、`runtime/` 等路径构造点，列出所有需改为从 `RelayInitConfig.data_dir` 注入的精确函数与行号。
5. **底层模块所需最小 Cargo 依赖**：列出仅编译 `storage + config + app_state + events + logging + deps` 所需的第三方 crate 清单（对照 `bilistream/Cargo.toml`，标出 Unix/Windows 平台依赖）。

## 4. 不许碰
- 严禁修改、新增、删除 `bilistream` 仓库内任何文件；严禁读取真实 cookie/凭据文件。

## 5. 约束
- 所有命令带 `timeout`；聚焦产出，务必在 10–12 分钟内落盘 `evidence.md`，不展开无关细节；未知项标 `UNKNOWN`。

## 6. 验收标准（冻结）
```bash
test -s "/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INV-P1-A1/evidence.md" && test "$(git rev-parse HEAD)" = "9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287" && test -z "$(git status --porcelain)"
```
