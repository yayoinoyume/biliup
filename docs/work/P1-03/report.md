# P1-03 建造者交付报告（归档自 P1-03-builder-r1，session <SESSION_ID>）

- 归档时间：2026-11-24T01:40:48.034Z
- 执行机器：LAPTOP-PP66IJ89-WSL2 (`<SESSION_ID>`)
- operationId：`P1-03-builder-r1`

## 交付状态：完成（done，等待编排者判定 PASS）

### 1. 提交信息
| 项 | 值 |
|---|---|
| 分支 | `task/phase1/P1-03`（从 `session/094a01bb` 用 `git checkout -B` 直接切到 base 建立） |
| base SHA | `24e48cf5a5473955365780d16c450e13d79b980a` |
| 提交 SHA | `6a0a665f418b50963ddf327b8f97ae3af8f6eea6` |
| merge-base | `24e48cf5a5473955365780d16c450e13d79b980a`（= base ✔） |
| 工作树 | `git status --porcelain` 输出 0 行（干净，`.work/` 已彻底删除） |
| 规模 | 31 files changed, 14113 insertions(+), 228 deletions(-) |

### 2. `git diff --stat 24e48cf..HEAD` 原文
```
 Cargo.lock                                         |    3 +
 crates/biliup-relay/Cargo.toml                     |    5 +-
 crates/biliup-relay/src/compat/cluster.rs          |   78 +
 crates/biliup-relay/src/compat/mod.rs              |    7 +-
 crates/biliup-relay/src/compat/sources.rs          |  108 --
 crates/biliup-relay/src/compat/webui.rs            |   14 +
 crates/biliup-relay/src/compat/youtube_cookies.rs  |  105 --
 crates/biliup-relay/src/lib.rs                     |    3 +
 crates/biliup-relay/src/plugins/bilibili.rs        |    4 +-
 crates/biliup-relay/src/plugins/danmaku.rs         |    6 +-
 crates/biliup-relay/src/plugins/ffmpeg.rs          |   12 +
 crates/biliup-relay/src/plugins/holodex.rs         |  440 +
 crates/biliup-relay/src/plugins/holodex_account.rs |   90 +
 crates/biliup-relay/src/plugins/mod.rs             |   26 +-
 crates/biliup-relay/src/plugins/niconico.rs        | 1084 +
 crates/biliup-relay/src/plugins/niconico_live.rs   | 1212 +
 crates/biliup-relay/src/plugins/niconico_session.rs|  295 +
 crates/biliup-relay/src/plugins/riot.rs            |   84 +
 crates/biliup-relay/src/plugins/twitch.rs          |  708 +
 crates/biliup-relay/src/plugins/twitch_live.rs     |  739 +
 crates/biliup-relay/src/plugins/youtube.rs         | 1767 +
 crates/biliup-relay/src/plugins/youtube_channel.rs |  149 +
 crates/biliup-relay/src/plugins/youtube_cookies.rs |  557 +
 crates/biliup-relay/src/plugins/youtube_data.rs    | 1478 +
 .../src/plugins/youtube_discovery/mod.rs           | 1814 +
 .../src/plugins/youtube_discovery/rss.rs           | 1171 +
 crates/biliup-relay/src/plugins/youtube_hours.rs   |  298 +
 crates/biliup-relay/src/plugins/youtube_index.rs   |  906 +
 crates/biliup-relay/src/plugins/youtube_websub.rs  | 1169 +
 crates/biliup-relay/src/storage/documents.rs       |    2 +-
 crates/biliup-relay/src/storage/mod.rs             |    7 +-
```
白名单检查（逐文件标注）：31 个文件全部 `OK`，无越界。

### 3. 冻结验收：完整原始汇总与退出码
命令原样在已提交、`git status --porcelain` 为空的 `task/phase1/P1-03` 上串行执行（外层 `timeout 1800`），首次执行耗时 5m12s：

```
running 407 tests
test result: ok. 407 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 10.51s
   Doc-tests biliup_relay
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
running 1 test
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.30s
running 1 test
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.17s
running 12 tests
test result: ok. 12 passed; 0 failed; 0 ignored; 0 measured; 1240 filtered out; finished in 1.47s
FROZEN_EXIT=0
```
段序对应：`biliup-relay`(407) → `relay_foundation`(1) → `serve_on_listener`(1) → `permissions`(12) → `cargo check --locked --workspace --all-targets`（`Finished dev profile ... in 1m 18s`，0 error）→ `libsqlite3-sys`=1 → `native-tls|openssl-sys`=0。**最终退出码 0**。

附加判定：
```
libsqlite3-sys count = 1
native-tls/openssl-sys count = 0
current_exe in youtube_hours = 0
#[ignore] in crates/biliup-relay = 0
C 组原生测试数 = 196（逐文件计数，与源仓库 196 完全一致）
cargo check --locked -p biliup-relay --all-targets → 0 warning（强制重编译验证）
```

### 4. 设计取舍（decisions，供你复核）
1. **`crate::cluster` / `crate::webui` 路径不改**：`lib.rs` 加 `pub(crate) use compat::{cluster, webui};`（带中文阶段替换注释），17 个文件保持源仓库 import 原样，Phase 2/5 真实模块迁入时只改这一行。
2. **`plugins/ffmpeg.rs` 只放 `PipedIngest`**（任务书允许“或由 plugins/mod.rs 临时导出”）：`niconico.rs:10` 的 `use super::ffmpeg::PipedIngest;` 零改动，P1-04 整体替换。
3. **单机集群语义取源仓库 Standalone 分支**：`yt_index_role()` 恒 `Standalone`（`#[cfg(test)]` 用 `tokio::task_local!` 提供 `with_yt_index_role`），`cluster_monitored_channels` = `youtube::monitored_channels(cfg)`，`may_subscribe_websub` 恒 `true`（源逻辑在 cluster 关闭时即 true）。所有聚类角色测试零改动通过。
4. **`compat/webui.rs`**：`stream_list::any_leased()` 恒 `false`（单机无面板租约）、`listen::listen_bind()` 恒 `127.0.0.1`。
5. **依赖取 lock 现有版本**：`hmac 0.12.1` + `sha1 0.10.7`（非源仓库 0.13/0.11）。唯一源码适配：`youtube_websub.rs:25` 的 `use hmac::{Hmac, KeyInit, Mac};` → `use hmac::{Hmac, Mac};`（0.12 的 `Mac` 自带 `new_from_slice`，同时 import `KeyInit` 会二义）。
6. **`Cargo.toml`**：`axum` 由 dev-dependency 提升为 dependency；新增 `hmac`/`sha1`；dev-dependency 加 `tower 0.5`（websub 测试用 `tower::ServiceExt`，`util` feature 由 axum 传递开启）。`Cargo.lock` 只改 `biliup-relay` 依赖列表（+hmac/+sha1/+tower），**未新增任何包**，禁列 crate 全部为 0。
7. **`youtube_hours.rs`**：`path: Option<PathBuf>` → `persistent: bool`，删掉 `current_exe()` 与 `PathBuf` import，6 个原生测试一字未改。
8. **`storage/mod.rs`**：复用已注册库的比对改为 `normalize_for_check(registered)? == normalize_for_check(&data)?`（key 同理），软链/不同拼写不再误报实例锁冲突。
9. 每个迁入文件顶部按需加 `#![allow(dead_code)]`（该组尚未被 runtime 消费），未恢复 crate 级 allow。

### 5. 跳过项与风险
1. **`storage::init` 规范路径改动没加专门回归测试**（现有软链相关测试仍全绿）。风险低：改动前 `validate_key_location` 已对同一对路径调用过 `normalize_for_check`，不会新增失败点。
2. **环境前置**：跑 biliup-cli 前执行了 `npm ci`（11s）与 `npm run build`（19s）生成 `out/` 与 `resources/editor/export-runtime.js`（均 gitignored，工作树仍干净）。换机器/重开 worktree 需重做。
3. **既有警告未处理（白名单外）**：`biliup-cli` 7 条 `unreachable_code`、`danmaku` 清单的 `unused dependency nom`，均为本次改动前就存在的状态。
4. **未做**：未 push、未合并、未打 tag、未改 master/P1-01/P1-02；`docs/work/P1-03/report.md` 与 `.work/runs/*.json` 未落盘（Omarchy 根路径在本机不可达，按任务书要求整份报告回传给你归档）。

跳过项：没为新适配层单独补测试；风险：`plugins/ffmpeg.rs` 只是形状桩，真正的 ffmpeg 行为要到 P1-04 才可用。
