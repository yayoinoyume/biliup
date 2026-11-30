VERDICT: NO_BLOCK

---

## 0. 基线与漂移指纹（开审 / 收尾各一次，一致）

| 项目 | 实测 |
|---|---|
| HEAD（detached） | `b070dd0a675d3b73cecd91c499e0ff7c068ab8db` |
| `git merge-base 24e48c… b070dd0…` | `24e48cf5a5473955365780d16c450e13d79b980a` ✅ |
| `git merge-base 6a0a66… b070dd0…` | `6a0a665f418b50963ddf327b8f97ae3af8f6eea6` ✅（严格增量，未重写历史） |
| r1→r2 改动文件 | 4 个，`+14 −23` ✅ |
| 指纹 `sha256(git diff 24e48c..b070dd0)` | `3adf7cc65a670489aa1e325e262f8c150f717c09913bd43a28eb85fd40c1de9f` |
| 收尾重算 | 同一值 ✅ → 无漂移，**不触发 `review_voided(drift)`** |
| `git status --porcelain` | 空；无 `.work/` 残留 ✅ |
| 白名单 | 31 文件 = 29 个 `crates/biliup-relay/src/**` + `cargo.toml`(relay) + 根 `Cargo.lock`，全部命中第 4 节 ✅ |

说明：本人全程只读（`git` / `rg` / `sed` / `read`），**未编译、未跑任何测试或冻结验收命令**（放行者职责）。

---

## 1. 规格轴（是否满足任务书目标/验收）

| 项 | 结论 | 证据 |
|---|---|---|
| 17 个 C 组文件迁入、`plugins/mod.rs` 声明 | ✅ | `plugins/mod.rs` 17 个 `pub mod`/`pub(crate) mod` 全在；`mod.rs:3` 注明 C 组 |
| 196 个原生测试保留、无 `#[ignore]` | ✅ | 逐文件计数：1+0+19+20+3+2+8+12+28+3+8+23+6+15+10+23+15 = **196**，与 INV-P1-A2 逐项吻合；`rg '#\[ignore' crates/biliup-relay` 无命中 |
| 旧占位桩彻底删除 | ✅ | `git diff --name-status` 仅两条 `D`：`compat/sources.rs`、`compat/youtube_cookies.rs`；`rg 'compat::sources\|compat::youtube_cookies'` 无残留 |
| B 组接入真实实现 | ✅ | `plugins/danmaku.rs:5-6` 用 `plugins::twitch`/`plugins::youtube`；`plugins/bilibili.rs:1528,1555` 用 `plugins::niconico` |
| `youtube_hours.rs` 去除 `current_exe()` | ✅ | 全 crate `current_exe` 仅剩 `plugins/subprocess.rs:29,164`（本任务未改该文件）；`youtube_hours.rs:124` 为 `storage::read_document`，`youtube_hours.rs:9` 注释已同步为 storage 文档 |
| 薄适配层 | ✅ | `plugins/ffmpeg.rs:8-12` `PipedIngest` 形状正确；`compat/cluster.rs` 角色/载荷/`with_yt_index_role`/`cluster_monitored_channels`/`may_subscribe_websub` 齐；`compat/webui.rs` `wake`/`any_leased=false`/`listen_bind=127.0.0.1` 齐，均带阶段注释 |
| 依赖红线 | ✅ | `rg -c '^name = "libsqlite3-sys"$' Cargo.lock` = **1**；`native-tls|openssl-sys` = **0**；`Cargo.lock` 本轮 diff 仅向 `biliup-relay` 增 `hmac`、`sha1 0.10.7`、`tower`，**无新增 `[[package]]`**；`Cargo.toml` 无 target 专用依赖、无 `winapi` |
| r2 改动范围 | ✅ | r2 未碰 `Cargo.lock`/`Cargo.toml`（`git diff --name-only 6a0a66..b070dd0 -- Cargo.lock crates/biliup-relay/Cargo.toml` 空） |

**P1-1 复核（最高优先级）：已闭合，证据链完整**

- `rg 'winapi|windows_sys|windows-sys' crates/biliup-relay` → **无命中**。
- `windows_process_alive` 与 `use winapi::...` 已删除（r2 diff −21 行，`plugins/youtube_cookies.rs`）。
- `plugins/youtube_cookies.rs:200` `#[cfg(unix)] let alive = libc::kill(...)` 保持原样，`519-520` 测试未改；`:203-205` 新增 `shortcut:` 注释 + `#[cfg(windows)] let alive = false;`，与 base 的 `compat/youtube_cookies.rs:94-99` **逐字一致**（base 同为 `#[cfg(unix)]` + `#[cfg(windows)] let alive = false;`）→ 无行为回归、无未声明 crate。
- 全 crate `cfg(windows)`/`target_os = "windows"` 块逐一核对，全部只用 `std`：
  - `twitch.rs:462-464` → `std::os::windows::process::ExitStatusExt`
  - `subprocess.rs:21,24,43,52` → `std::os::windows::process::CommandExt`
  - `storage/paths.rs:52-70` → `std::fs` + 外部 `icacls`
  - `youtube_cookies.rs:204-205` → 字面 `false`
  - 非 test 代码里 `std::os::unix::*` / `libc::` 全部处于 `#[cfg(unix)]` 内（`paths.rs:43,76,120`、`logging.rs:569`）→ **lib 在 Windows 目标下无断链**（静态结论，未交叉编译）。

**P2-1/P2-2/P2-5 对应改动均在且准确**：`youtube_hours.rs:9`（storage 文档，与 `:17/:124/:179` 一致）；`storage/mod.rs:683-690`（`same_data`+`same_key` 对称）；`compat/cluster.rs:3`（本模块函数确实全部忽略 `cfg`，`_cfg` 形参）。

---

## 2. 标准轴（现有规范 / 缺陷）

### P2-1｜`storage/mod.rs:683-690` 新增 fallback 分支零测试覆盖

- 事实：全 crate `init()` 只在两处被调用；唯一“init 两次”的用例 `storage/tests.rs:567-584` 在中间执行了 `shutdown()`（`:575-576`），而 `shutdown()` 会清空 `REGISTERED`（`storage/mod.rs:750`）→ `676` 的复用分支（含本轮新增的 `_ =>` 两条回退臂）**在测试中从未执行**。
- 补充：`normalize_for_check` 失败条件极窄（`std::path::absolute` 失败，或最近存在祖先 `canonicalize` 失败，如 EACCES），因此 `685`/`689` 基本是近死分支。
- 最小修法：在 `storage/tests.rs` 加一个用例——`init(data,key)` 后**不 shutdown**，再 `init` 同一路径，断言 `Arc::ptr_eq` 为真（覆盖 `683-687` 的 `Ok` 复用分支）；回退臂可留注释说明刻意不可测。

### P2-2｜`storage/mod.rs:685,689` 字面回退仍会在“登记路径不可解析”时复用旧句柄

- 调用顺序正确：`validate_key_location(&data,&key)` 在 **`storage/mod.rs:672`**，早于 `INITIALIZING` 锁（`673`）与 `REGISTERED` 复用判断（`676`）→ 注入侧不可能绕过 `validate_key_location`，也**不破坏 P1-02 的“不同 key 拒绝复用”**（不同 key 字面不等 → `same_key=false` → 走 `Store::open` 重新开库）。
- 残留风险：仅当**已登记**路径解析失败且新旧字面完全相同时，返回绑定旧 key 的 `GLOBAL` 句柄（旧 key 文件在盘上被替换的场景）。此为 `24e48c` 的原始语义，非本轮回归。
- 最小修法（择一）：① 删掉 fallback，回到指令字面的 `normalize_for_check(...)?`；② 保留但在 `_ =>` 命中时打一行 `tracing::warn!`，让该罕见路径可观测。

### P2-3｜`plugins/youtube_cookies.rs:519-520` 测试用 `libc::kill` 无 `#[cfg(unix)]`

- 所在测试 `cancelled_query_reaps_child_before_removing_cookie_file`（`:491`）位于 `#[cfg(test)] mod tests`（`:293-294`），未被 `#[cfg(unix)]` 包裹 → Windows 目标下 `cargo test -p biliup-relay` 无法编译（`libc::kill`/`ESRCH` 在 msvc 不导出）。
- 影响面：仅 test profile。`release.yml:160` Windows 只跑 `cargo test -p biliup`（依赖库不以 `cfg(test)` 构建），故**不阻断 CI/release**，故记 P2 而非 P1。
- 最小修法：该 `#[tokio::test] fn` 上加 `#[cfg(unix)]`（或整 `mod tests` 加 `#[cfg(all(test, unix))]`）。

### P2-4｜`plugins/youtube_cookies.rs:205` Windows 分支令 `pid` 未使用 → Windows 目标 `unused_variables` 警告

- 无 `deny(warnings)`（全仓 `rg 'deny\(warnings\)|-D warnings|RUSTFLAGS'` 无命中），不阻断构建。
- 最小修法：`#[cfg(windows)] let alive = { let _ = pid; false };`。

---

## 3. 打假 3 问

1. **写死常量顶替真实数据？** 否。`any_leased()=false`、`listen_bind()=127.0.0.1`、`yt_index_role()=Standalone` 是任务书第 3 条**明文规定**的阶段桩，且函数体自带“待 Phase X 替换”注释；真实路径的 `cluster_monitored_channels` 走 `plugins::youtube::monitored_channels(cfg)`，不是常量。
2. **只改内存假状态？** 否。`youtube_hours` 持久化走 `storage::read_document/write_document`（`:124/:179`）；存储层仍是 SQLite 落盘（本任务未改该路径）。
3. **“已实现/已测试”的 `path:line` 在核心路径上？** 是。196 个测试逐个 `#[test]`/`#[tokio::test]` 核定在对应文件内；`cluster::*`/`webui::*` 的调用点均是真实业务函数（`youtube_data.rs:796,895`、`youtube_index.rs:474-544`、`youtube_websub.rs:680,737`、`niconico_live.rs:412-499`、`twitch_live.rs:280-336`）。

## 4. 条件模式

- **决策一致性**：触发。r2 相对源实现有一处**既定偏差**——Windows 进程存活检测由系统 API 改为恒 `false`（任务书第 4 条明文禁止 `winapi`，属被迫偏差，已带 `shortcut:` 注释，且与被删占位桩行为完全一致）→ 判定合规。另一处偏差：`same_key` 字面回退超出指令字面（P2-2，非阻塞）。
- **证据真实性**：触发。196 测、`+14 −23`、4 文件、`Cargo.lock` 增量、白名单 31 项均与声称一致，无虚构。

## 5. 本轮未验证（放行者必须自证）

- 冻结验收命令退出码、`cargo test -p biliup-relay` 实测 ≥395 passed / 0 failed / 0 ignored、`cargo check --workspace --all-targets` 0 warning —— 本人按宪章**未执行**，这几项无我的证据。
- 静态判断：r2 改动在 Linux 下类型成立（`PathBuf` 比较、`&PathBuf → &Path` 解引用），无新增 import/unused 警告；此为推断，非编译证据。

## 6. 收尾

- 第二次指纹 `3adf7cc65a670489aa1e325e262f8c150f717c09913bd43a28eb85fd40c1de9f` 与开审一致；`git status --porcelain` 空；未写任何文件（本报告按编排者要求在最终回复中给出）。
- 附注：按 harness 要求把本工作区原分支 `session/56229346` 更名为 `review/P1-03-r2` 后才 `checkout --detach`；仅本地 ref，未触碰对象库内容。

P0=0，P1=0 → `VERDICT: NO_BLOCK`。P2 四项不阻塞交付，其中 P2-1（复用/回退分支无测试）建议随下一次触碰 `storage/` 一并补齐。

跳过的部分：未交叉编译 Windows 目标、未跑测试，故“r2 diff 静态无编译错误”只是推断；风险是 P2-2 那条字面回退在“登记路径不可解析 + 同名 key 被替换”的极窄场景会复用旧句柄（非本轮引入）。
