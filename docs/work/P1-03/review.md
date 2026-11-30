VERDICT: BLOCK

## 0. 审查元数据（SHA 绑定与漂移核对）

| 项 | 值 |
|---|---|
| 主机 | `LAPTOP-PP66IJ89`（WSL2，即 `LAPTOP-PP66IJ89-WSL2`） |
| 隔离 worktree | `/home/<user>/.lody/repos/github---yayoinoyume---biliup/worktrees/<SESSION_ID>` |
| 审查对象 | `git checkout --detach 6a0a665f418b50963ddf327b8f97ae3af8f6eea6`（HEAD 已确认） |
| 基准 | `24e48cf5a5473955365780d16c450e13d79b980a` |
| `git merge-base` | `24e48cf5a5473955365780d16c450e13d79b980a` ✅ 等于基准 |
| diff 指纹（开审） | `6cb4d9264e6619f5b206dad9aa209b27a3260baaa7b1c61c371e7df6c14c8d37` |
| diff 指纹（收尾） | `6cb4d9264e6619f5b206dad9aa209b27a3260baaa7b1c61c371e7df6c14c8d37` ✅ 一致，未触发 `review_voided(drift)` |
| `git status --porcelain` | 空 ✅ |

我**没有**运行冻结验收命令（`cargo test/check`），这是放行者的职责；只做只读检查与对照。我**没有**修改目标仓库任何文件、没有 commit/push。
`/tmp` 下的临时浅克隆（`bilistream@9fcf7cf6`）与 rustc 复现目录已删除。

---

## 1. 规格轴（是否满足任务书目标与验收标准）

1. **白名单合规 ✅**：`git diff --name-status 24e48cf..6a0a665` 共 31 个路径，全部落在 `Cargo.lock` / `crates/biliup-relay/Cargo.toml` / `crates/biliup-relay/src/**` 内。无 `crates/biliup-cli/**`、`app/**`、根 `Cargo.toml` 改动，无 `.work/` 残留（`git status` 为空）。
2. **规模一致 ✅**：`31 files changed, 14113 insertions(+), 228 deletions(-)`，与建造者报告一致。
3. **测试数量 ✅**：17 个迁入文件 `#[test]/#[tokio::test]` 实测合计 **196**，源仓库同文件合计 **196**，逐文件数量完全一致（1/0/19/20/3/2/8/12/28/3/8/23/6/15/10/23/15）。全 `biliup-relay` 无 `#[ignore]`。
4. **语义保真度 ✅（强证据）**：对 `bilistream@9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287` 做逐文件 `diff -u`，17 个文件里 15 个**只多一行 `#![allow(dead_code)]`**；`youtube_hours.rs`（23 行）与 `youtube_websub.rs`（3 行）的差异全部是任务书要求的适配（见下）。**没有静默删逻辑、改断言、弱化错误处理**。
   - `youtube_hours.rs`：`current_exe()` + `Option<PathBuf>` → 纯布尔 `persistent = !cfg!(test)`；`State.path` → `State.persistent`，保存分支改为 `if !state.persistent { return None; }`。6 个测试原样保留。
   - `youtube_websub.rs`：`use hmac::{Hmac, KeyInit, Mac}` → `use hmac::{Hmac, Mac}`（`hmac 0.12` 的 `Mac` 已带 `new_from_slice`）。
5. **C→D 边界 ✅**：`plugins/niconico.rs:11` 仍为 `use super::ffmpeg::PipedIngest;`，由新增 `plugins/ffmpeg.rs`（12 行、`program`/`args` 两字段、阶段替换注释）承接，未越界实现 ffmpeg 管道。
6. **B 组接线 ✅**：`danmaku.rs:5-6`（YT/TW 状态）、`danmaku.rs:1345`（`niconico_channel_identity`）、`bilibili.rs:1528,1555`（Niconico 封面 + UA）、`storage/documents.rs:70`（Netscape 校验）、`storage/mod.rs:371`（`cleanup_stale`）全部指向 `plugins::*` 真实实现。`compat::sources|compat::youtube_cookies` 全文零残留引用。
7. **依赖/锁文件 ✅**：`Cargo.lock` 只新增 3 行依赖项（`hmac`、`sha1 0.10.7`、`tower`），**无新增 `[[package]]`**；`libsqlite3-sys`=1、`native-tls`=0、`openssl-sys`=0；`axum` 移到 `[dependencies]`（生产代码确实用 axum 起 WebSub 回调），`tower` 只在 `[dev-dependencies]`（`youtube_websub.rs:853` 位于 `mod tests` 内）。
8. **做多/做少**：未发现越界实现。**唯一超出任务书“不许碰”清单的是引入了任务书明文禁止的 `winapi` 依赖引用**（见 P1-1）。

---

## 2. 标准轴（项目规范与缺陷）

### 2.1 存储安全边界（P1-02 成果是否被破坏）—— 未破坏 ✅

- `storage/mod.rs` 只改了 1 处比较逻辑（`678-686`）+ 1 处路径切换（`371`）；`normalize_for_check`（`633-652`）、`validate_key_location`（`655-662`）、软链/`..` 双重校验**一字未改**。
- 新比较是“规范化后相等才复用已开句柄”，等价路径（软链、`..`）不再误报实例锁冲突；复用分支**不打开任何新路径**，不构成 TOCTOU 提权面。
- `documents.rs:70` 的 `validate_netscape` 切换：我把被删的 `compat/youtube_cookies.rs` 与新的 `plugins/youtube_cookies.rs` 逐字 diff → `validate_netscape: IDENTICAL`（1 MiB 上限、`# Netscape HTTP Cookie File`/`# HTTP Cookie File` 首行、7 列、`#HttpOnly_`、重复记录检测全部一致），B 组 Cookie 校验语义**零变化**。

### 2.2 WebSub HMAC 校验 —— 未降级 ✅

`plugins/youtube_websub.rs:345-358`：`X-Hub-Signature` 取 `sha1=` 前缀 → `unhex`（偶数长度 + `u8::from_str_radix` 失败即 `None`）→ `Hmac::<Sha1>::new_from_slice(secret)` → `mac.update(body)` → `mac.verify_slice(&expected)`。**恒定时间比对，无 `==` 比较、无旁路**；签名缺失/格式非法一律 `false`。`secret()` 用 32 字节 `getrandom` 生成并 `hex`（`73-81`），不落盘、不进日志。

### 2.3 凭据/路径/注入 —— 未发现 ✅

- 无 `current_exe()`（全 crate 仅遗留 `plugins/subprocess.rs`，非本次改动）、无 `global_paths()`、无写 `$HOME`/CWD（测试期 `storage::fallback_paths` 走 `/tmp/relay-unit-store-<pid>`）。
- 日志：`youtube_websub.rs` 与 `youtube_cookies.rs` 的 `tracing::*` 调用均不带 cookie/secret/token 值。
- 无 `sh -c`；`Command::new(...)` 传 argv 数组，无 shell 拼接。
- 无明文 `http://` 外呼端点（仅 XML 命名空间与 URL 解析）。

### 2.4 缺陷：Windows 构建被打破（P1，见下）

---

## 3. 问题清单

### P1-1（BLOCK 依据）`winapi` 未声明就被 `use`，Windows 构建必失败

- **位置**：`crates/biliup-relay/src/plugins/youtube_cookies.rs:212-231`，关键行 `:215` `use winapi::um::{handleapi::CloseHandle, processthreadsapi::OpenProcess, synchapi::WaitForSingleObject, winbase::WAIT_OBJECT_0, winnt::SYNCHRONIZE};`（在 `#[cfg(windows)] fn windows_process_alive` 内）。
- **因果链**：
  1. `crates/biliup-relay/Cargo.toml` 全文（我已完整读取）**没有** `winapi`，也没有 `[target.'cfg(windows)'.dependencies]` 段；
  2. 根 `Cargo.toml:8` 把 `crates/biliup-relay` 列为 workspace 成员；
  3. `.github/workflows/release.yml:85-88` 目标 `x86_64-pc-windows-msvc`（`runs-on: windows-latest`），`:160` 执行 `cargo test --release --locked --target x86_64-pc-windows-msvc -p biliup`；`.github/workflows/desktop-publish.yml:21` 也在 `windows-latest` 构建；
  4. 该 target 下 `cfg(windows)` 为真 → 该函数被编译 → 外部 crate 未在清单内 → `error[E0433]`。我用 rustc 复现了同一条规则：
     ```
     error[E0433]: cannot find module or crate `winapi` in this scope
       --> lib2.rs:2:9
       2 |     use winapi::um::handleapi::CloseHandle;
         |         ^^^^^^ use of unresolved module or unlinked crate `winapi`
     ```
  5. 冻结验收是 Linux 单机，`#[cfg(windows)]` 被裁掉，**这条缺陷在冻结验收里永远不会暴露**。
- **为什么算回归**：被删除的 `compat/youtube_cookies.rs` 在 Windows 上写的是 `let alive = false;`（可编译）；本次迁入把它换成了源码里需要 `winapi` 的实现，却没有（也不许）加依赖。
- **最小修法**：删掉 `windows_process_alive`，把 `:204` 改回基础行为并留一句说明：
  ```rust
  // shortcut: Windows 上无法用 std 判断子进程存活，退化为“总是清理”；Phase 5 若需要精确判断再引入 windows-sys。
  #[cfg(windows)]
  let alive = false;
  ```
  （等价于 P1-02 已验收行为，不新增依赖，不动 Linux 分支的 `libc::kill` 逻辑。）

### P2-1 `youtube_hours.rs` 文件头注释已失实
`crates/biliup-relay/src/plugins/youtube_hours.rs:5-6` 仍写 “The counts live in `youtube_golive_hours.json` next to the binary”，但 `current_exe()` 已删、落盘改为 `crate::storage` 文档（`:179`）。
**修法**：改成 “counts live in the `youtube_golive_hours.json` document (`crate::storage`)”。

### P2-2 `storage::init` 新增的比较会把“旧路径解析失败”升级成初始化失败
`crates/biliup-relay/src/storage/mod.rs:682-683` 用 `normalize_for_check(...)?`，任一侧（含**上次登记**的旧路径）解析失败都会让 `init` 直接返回 “密钥路径无法解析”，而旧实现只是比较字符串、能继续开新库。
**修法**：`match (normalize_for_check(&registered), normalize_for_check(&data))`，两侧都 `Ok` 才比较，任一 `Err` 退回原始路径比较。

### P2-3 WebSub 监听测试存在端口复用竞态
`crates/biliup-relay/src/plugins/youtube_websub.rs:1112` 先 `bind("127.0.0.1:0")` 取端口、`:1133` 再显式 `bind((127.0.0.1, port))`，中间窗口里端口可能被同机进程抢走。
**修法**：保留 `occupied` 的 `local_addr()` 断言后，把最后一次断言改为“能在重试预算内绑定成功”（`tokio::time::timeout` + 小重试），或直接用 `port = 0` 的断言替代。

### P2-4 `youtube_cookies` 测试不封闭：强依赖 `python3` + 墙钟等待
`crates/biliup-relay/src/plugins/youtube_cookies.rs:387`（`Command::new("python3")`）、`:485-545`（5–10 s `timeout` + `libc::kill(pid,0)` 断言 `ESRCH`）。缺 `python3` 的机器直接失败（不是 skip），高并发（本 crate 约 400 个测试同进程）下是最可能抖的 5 个用例。
**修法**：测试开头 `if Command::new("python3").arg("--version").output().is_err() { eprintln!("skip: 无 python3"); return; }`，其余保持不动。

### P2-5 薄适配层与 `test_support` 的隐含耦合
`crates/biliup-relay/src/compat/cluster.rs:126-129`（`cluster_monitored_channels` 只回配置频道）、`:131-134`（`may_subscribe_websub` 恒 `true`），而 `crate::test_support::config` 生成的是 `cluster.enabled = true` 的配置。阶段语义符合任务书（“单机返回 true”），但将来任何以 `cfg.cluster.enabled` 为条件的断言会静默走错分支。
**修法**：在 `compat/cluster.rs` 顶部注释补一句“本阶段忽略 `cfg.cluster.*`，恒按单机回答”，避免后续误用。

### P2-6 模块级 `#![allow(dead_code)]` 覆盖了已接线模块
17 个文件都加了 `#![allow(dead_code)]`（任务书允许），但 `youtube.rs` / `twitch.rs` / `niconico.rs` / `youtube_cookies.rs` 已经接入 `danmaku`/`bilibili`/`storage` 生产路径，模块级屏蔽会连带吃掉这些已接线代码的死代码告警。
**修法**：这四个文件改为对未接线项逐项 `#[allow(dead_code)]`（其余保持模块级）。

---

## 4. 条件模式（按需触发）

- **决策一致性：触发。** 交叉核对“compat 薄适配 = 源单机语义”这一既定决策，逐项对照源 `src/cluster/yt_index.rs:79-100,184-206`、`src/cluster/types.rs:362-386`、`src/webui/stream_list/mod.rs:378`、`src/webui/listen.rs:13,103`：
  - `YtIndexRole`（`Standalone`/`Owner`/`Peer(Arc<_>)` + `is_peer`）字段与 `Default` 一致 ✅
  - `YtIndexPayload{version, videos: BTreeMap<String, Option<YtVideo>>, discovered}` 与 `answers()`（剔除 `None`）逐字一致 ✅
  - `yt_index_role()`：源读静态（默认 `Standalone`）→ 目标恒 `Standalone`，单机等价 ✅
  - `with_yt_index_role`：同为 `tokio::task_local!` + `try_with`，`youtube_discovery.rs:1804` 的 `Peer` 用例可零改动通过 ✅
  - `cluster_monitored_channels`：源 = 配置频道 ∪ 集群节点 → 目标 = 配置频道（无集群时等价）✅
  - `may_subscribe_websub`：源在 `cluster.enabled=false` 时为 `true` → 目标恒 `true`（单机等价）✅
  - `any_leased()=false` / `listen_bind()=127.0.0.1`：与源 `DEFAULT_BIND=Ipv4Addr::LOCALHOST` 一致，调用方（`niconico_live.rs:434`、`twitch_live.rs:280`）语义方向正确 ✅
  - **结论：未偏离已定决策**，仅 P2-5 的注释提示缺失。
- **证据真实性：触发。** 关键结论“196 个测试原样迁入、无删减”我不采信报告，改为脚本化 diff 原始上游 `bilistream@9fcf7cf6` 逐文件核对（见 §1.4），并以 `rg -c` 双向量化 → 196 = 196。结论：**引用与原始来源一致**。

## 5. 打假三问

1. **写死常量/样例数据顶替真实数据？** 未发现。所有“假”都出现在 `compat/*` 且带阶段替换注释（`may_subscribe_websub→true`、`any_leased→false`、`listen_bind→127.0.0.1`、`yt_index_role→Standalone`、`PipedIngest` 数据形状），属任务书明示范围；`validate_netscape`/`cleanup_stale`/HMAC 均为真实实现。
2. **按钮/操作是否真的落盘？** 无 UI。数据面已确认：`youtube_hours` 测试期 `persistent=false` 不落盘、生产期走 `crate::storage::write_document`；`youtube_index` 的 `Store` 是内存索引（非 `storage::Store`），无“假状态”。
3. **声称“已实现/已测试”的 `path:line` 是否在核心路径？** 196 个测试真实存在且都在对应模块内。但需明确：**C 组 worker（`youtube_index`/`youtube_websub`/`youtube_discovery`/`twitch_live`/`niconico_live`）目前没有任何生产启动点**，只有模块间互引（`youtube_data.rs:799`、`youtube_discovery/mod.rs:702,821,842` 等）。这符合 Phase 1“只迁入”的范围，不构成缺陷，但不能读成“功能已上线”。

## 6. 未验证项与限制（可能影响你的决定）

- 我**未运行** `cargo test/check`：无法给出编译/警告/测试计数的第一手证据；`0 warning` 要求（含 `ambiguous_glob_reexports`）由放行者核对。我静态核对了 `plugins/mod.rs` 的 glob 再导出集合与源一致、未发现重名项，但这**不等于**编译证据。
- P1-1 无法在本机用 `--target x86_64-pc-windows-msvc` 实编复现（只装了 `x86_64-unknown-linux-gnu` std），证据是“清单 + 代码 + 官方 CI 目标 + rustc E0433 规则”的完整因果链。
- `crates/biliup-relay/tests/**` 本次无改动，未审。

**结论：BLOCK。** 唯一阻塞项是 P1-1（`winapi` 未声明导致 Windows 目标构建失败）。P2 不阻塞，但 P2-1、P2-2 建议同批修掉。
