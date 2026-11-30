**VERDICT: NO_BLOCK**

P1-1（r1 唯一阻断项）已闭合，无新增 P0/P1。以下是完整审查报告。

---

# P1-02 第 2 轮独立审查（review-r2）

## 0. 流程自检与指纹

| 项 | 结果 |
|---|---|
| 分支改名 | `session/6393a7f0` → `review/p1-02-r2`（系统要求） |
| 工作区准备 | `git checkout --detach 24e48cf5…` ✓ |
| `HEAD` | `24e48cf5a5473955365780d16c450e13d79b980a` ✓ |
| `merge-base(base, HEAD)` | `6e7276aa4e7ff955df39b862d7b456d43995a2aa` ✓ |
| diff 指纹（开始） | `2bfadf722c3faf9e9d5ea662575837aca2d52ddc8a959b9285001441b946a9b3` |
| diff 指纹（收尾） | `2bfadf722c3faf9e9d5ea662575837aca2d52ddc8a959b9285001441b946a9b3` ✓ 未漂移 |
| `git status --porcelain` | 空（开始/结束都空）✓ |
| 整体改动文件 | 29 个，`git diff --name-only base..HEAD` **100% 命中第 4 节白名单** ✓ |
| 未触碰白名单外文件 | `crates/biliup-cli/src/lib.rs`、`crates/biliup-cli/tests/serve_on_listener.rs` 均无改动 ✓ |
| 增量改动（prev..HEAD） | 6 文件，全在白名单内 ✓ |
| `#[ignore]`（`biliup-relay` 全 crate） | 0 ✓ |
| 测试属性静态计数 | **211**（`rg -o '#\[(tokio::)?test\]'` 合计；含 P1-01 119 + B 组 86 + 新增 6）✓ |
| 依赖红线 | `libsqlite3-sys` = 1；`native-tls` / `openssl-sys` = 0；`winapi` 为基线已有、本次未新增 ✓ |
| `tokio-tungstenite` | `default-features = false, features = ["connect","handshake","rustls-tls-webpki-roots"]` ✓ |
| 验收命令 | **我一条没跑**（角色分工）；建造者日志被折叠（含"（含新测试）"等总结文字），**不采信** |

## 1. 规格轴

### P1-1 修复判定：已闭合

`storage/mod.rs:631-651` `normalize_for_check` 替换了旧的 `canonical_for_check`，`validate_key_location` 不再有"任一侧为 `None` 就跳过"的分支（`storage/mod.rs:654-658`）。

**逐条边界核查（含你点名的四类）**

1. **多级不存在软链** `outside/link/notyet/master.key`（`link -> data`）：
   `ancestors()` 从全路径向上，`…/link/notyet/master.key`、`…/link/notyet` 均不存在；`…/link` 处 `symlink_metadata()` 成功（软链本身，不跟随）→ `canonicalize()` = `data` → `tail = notyet/master.key` 逐组件 push → `data/notyet/master.key`，`starts_with(data)` → 拒绝。✓
2. **不存在父目录 + `..` 折叠** `nope/../data/master.key`（`nope` 不存在）：
   `symlink_metadata("…/nope/..")` 在 Unix 上必然 ENOENT（内核要先解析 `nope`），所以最近存在祖先会退到 `nope` 的父目录，`tail` 含 `nope/../data/master.key`，`push nope → pop → push data → push master.key` 后落进 `data` → 拒绝。✓
3. **`ancestors()` 会不会把未折叠的 `..` 带进存在性检查而漏判**：
   不会。`ancestors()` 是纯字符串组件遍历，但每一步都做真实 `symlink_metadata`。任何含未解析 `..` 的候选路径，其解析要求 `..` 之前的分量真实存在；不存在就失败并继续上退。因此**选中的最近存在祖先一定是内核可解析的真实路径**，`canonicalize()` 结果可信；`tail` 里的所有前缀路径必然不存在（否则会被 ancestors 更早选中），所以尾部按词法折叠与真实语义**等价**（不存在的目录里没有软链）。这条论证同时适用于"`absolute` 是否折叠 `..`"两种情形，因此修复不依赖该细节。✓
4. **`data_dir` 与 `key_file` 均不存在**：
   `init("/w/newdata", "/w/newkeys/master.key")` → 两侧 normalize 得 `/w/newdata`、`/w/newkeys/master.key`，不重叠 → 放行，随后建目录写库（正常首次运行路径）。若 key 在 data 之下（`/w/newdata/master.key`）→ 拒绝。✓
5. **两个新单测真实性**：`storage/tests.rs:643-658` 真实建软链 + 不存在子目录；`:660-673` 真实构造 `nope/../data/master.key`。两者断言的都不是"任意 Err"，而是精确错误文案 `密钥文件必须在数据库目录之外`，且失败路径在 `Store::open` 第一行（`storage/mod.rs:275`），不会被其他错误误通过。✓
6. **`link/..` 情形**（你重点追问的）：见 §3 P2-1。结论是**主路径无漏放**，仅 `Store::open` 直调时有理论边界。

### 其余 6 项硬门槛（本轮未回归，沿用 r1 结论 + 复检）

| # | 要求 | 复检 |
|---|---|---|
| 1 | 同进程可释放/可重启 | `storage/mod.rs:736-741` `shutdown()`；`lib.rs:123-136`；`lib.rs:182-250` 单测覆盖 `start → start(幂等) → shutdown×2 → start(重启) → shutdown` ✓ |
| 2 | 测试不污染真实 `$HOME` | `lib.rs:180` 显式 key_file；`relay_foundation.rs:111` + Drop guard ✓（白名单外的 `serve_on_listener` 见 P2-3） |
| 3 | 防软链绕过 | 已闭合（上节）✓ |
| 4 | 旧 `bilistream.db` 迁移测试 | `storage/tests.rs:607` 起，真实建库 + `-wal` + 断言改名/内容可读 ✓ |
| 5 | `StandaloneEncrypted` 真路径 | `credential_bridge.rs:289-304` ✓ |
| 6 | 墙钟抗抖动 | `events/tests.rs:155-156` 500ms / 20µs，丢弃计数与 `BroadcastEnded` 断言保留 ✓ |

### B 组迁入与薄适配层

4 文件行数 2012 / 2135 / 972 / 2936（较源仓库各 +1 行 `#![allow(dead_code)]`），86 个原生测试原样保留、0 删除、0 `#[ignore]` ✓。`compat/bilibili.rs` 已删除并在 `compat/mod.rs` 同步 ✓；`config.rs:3` 已切 `crate::plugins::bilibili` ✓。`compat/{history,notify,webui,cluster,sources}.rs` 均有中文阶段注释；`sources` 网络函数返回 `Err`/`None` 不发外网 ✓。

### 洁净度

`lib.rs` 无 crate 级 `#![allow(dead_code)]` ✓；`RelayBiliCredentials` 的 `Serialize` 已删且无调用方 ✓；`Cargo.toml`/`Cargo.lock` 新增项与任务书一致，无 `zip/open/textwrap/ksni/trayicon` ✓。

## 2. 标准轴（增量逐文件）

- **P2-1 `init` 顺序修复**：`storage/mod.rs:688-700` `Store::open` → 写 `REGISTERED` → `GLOBAL.replace` → `drop(previous)`。失败时旧 `GLOBAL`/旧句柄保留 ✓。你问的"同一物理目录不同写法是否自锁"：**不是自锁**。`instance.lock` 用 `try_lock`（`storage/mod.rs:283-286`），非阻塞，返回 `WouldBlock("此数据目录已有程序在运行")`，旧句柄不受影响。同路径复用分支（`storage/mod.rs:677-686`）在字节相等时直接返回现有 `Arc`，不碰锁 ✓。
- **P2-2 `lib.rs:123-136`**：`held = inner.storage.take().is_some()`，未 `start` 过的实例只改状态、不调 `storage::shutdown()` ✓。Drop 顺序正确（本实例 Arc 先释放，再释放 GLOBAL，计数归零后 `Store::drop` join worker + 释放实例锁）✓。
- **P2-3 `warning.rs:12`**：`pub(crate) use crate::plugins::channel_id::canonical_channel_id;`，`danmaku.rs:624,1017` 经该路径调用，`warning.rs:27` 内部也用 → 无 unused import，行为字节级一致 ✓。
- **P2-5 `compat/history.rs:219,232`**：`schema` / `writer` 均 `#[cfg(test)]`；全仓唯一引用是 `danmaku_client.rs:1828-1829`，位于 `#[cfg(test)] mod tests`（`:1677-1678`）内 → 非 test 构建无外部引用断裂 ✓。`Writer::new` 的 `expect` 也随之只存在于测试构建 ✓。
- **P2-7 `relay_foundation.rs:85-118`**：`KeyFileEnv` 保存原值、`Drop` 恢复（无原值则 `remove_var`）✓；`key_dirs()` 同时覆盖 `XDG_CONFIG_HOME/bilistream/keys` 与 `$HOME/.config/bilistream/keys`，去重后 `home_key_files()` 返回全路径并排序，前后比较有效 ✓。

## 3. 问题清单

### P0
无。

### P1
无。

### P2（不阻塞交付）

**P2-1 `Store::open` 直调时"校验路径 ≠ 写入路径"**
`storage/mod.rs:275` 校验走 `normalize_for_check`（内部 `std::path::absolute`），`storage/mod.rs:311` 写入走调用方传入的**原始** `&key_file`。若 `absolute` 会词法折叠 `..`（官方 rustdoc 示例：`path::absolute(r"C:\foo//test\..\./bar.rs") == C:\foo\bar.rs`，绝对路径也折叠；POSIX 段说明"resolved using POSIX semantics, except that it stops short of resolving symlinks"），则存在如下因果链：

```
data_dir = /w/deep/nested
key_file = /w/link/../master.key        # /w/link -> /w/deep/nested/sub，且 sub 存在
validate: absolute(key) = /w/master.key → 与 /w/deep/nested 不重叠 → 放行
load_key: parent = /w/link/..           # 内核解析 = /w/deep/nested → 建目录
          write_private → /w/deep/nested/master.key   # 落在 data_dir 内
```

为什么只是 P2：`init`/`global` 都先 `absolute` 并把同一变量传给 `Store::open`，主路径一致；全仓无外部 `Store::open` 调用方（`rg` 仅 `init`/`global`/测试）。
最小修法（3 行，不加抽象）：`Store::open` 开头 `let data_dir = std::path::absolute(&data_dir)?; let key_file = std::path::absolute(&key_file)?;`，让校验与写入共用同一规范化路径。
说明：此条依据官方 rustdoc，本机无 `rust-src`（`toolchains/stable-…/lib/rustlib/src` 不存在），我**未做本地运行实证**；若 `absolute` 实际不折叠 `..`，则本条不成立，但也不会产生漏放（校验改按真实内核语义走）。

**P2-2 `#![allow(dead_code)]` 仍铺在已接线模块**
`config.rs:1`、`logging.rs:1`、`events/event.rs:1`、`app_state.rs:1`、`plugins/source_status.rs:1`、`plugins/stream_item.rs:1`。任务书只允许"未接消费模块局部标注"，r1 的 P2-4 本轮未修。最小修法：这 6 个文件去掉 blanket allow，真需要的项单独 `#[allow(dead_code)]`。

**P2-3 `serve_on_listener` 仍向真实 `$HOME` 写 1 个 key**（r1 P2-6，白名单外，建造者已披露）。冻结命令每次都跑它，`serve_on` 用 `key_file: None` → `~/.config/bilistream/keys/` 每次多一个孤儿文件。本轮**不可能**在白名单内修。放行者需知情：这会让"硬门槛 #2"的验收观测出现噪声，但不影响功能与依赖红线。

**P2-4 Niconico 封面在生产路径上必然失败**
`plugins/bilibili.rs:1528`、`:1555` 是**真实生产调用点**（非测试），指向 `compat/sources.rs` 的返回 `Err` 桩。任务书允许（待 P1-03），但应记录：P1-03 前 Niconico 封面抓取一定失败，不是回归，也不是假实现。

**P2-5 `init` 对同一物理目录的两种拼写会返回误导性错误**
`REGISTERED` 按字节比较（`storage/mod.rs:681`）。`init("/w/link/data")` 与 `init("/w/data")`（同一物理目录）第二次会落进 `Store::open` → `try_lock` 失败 → `"此数据目录已有程序在运行"`。行为安全（不损坏、不死锁、旧句柄保留），只是错误文案会误导运维。最小修法：比对照改用 `normalize_for_check` 后的路径（1 行）。

### 触发条件模式

- **决策一致性**：未触发。无公共接口/数据模型偏离；`canonical_channel_id` 收敛为 A 组同一函数，符合已定决策。
- **证据真实性**：**部分触发**，结论如下：
  1. 建造者的 `211 passed / FROZEN_EXIT=0` 日志是折叠过的（含"（含新测试）"这类总结文字），不是纯原始输出 → **不采信**，计数由放行者实跑复核。我的 211 是静态属性计数，不是运行结果。
  2. r2 任务书写"`std::path::absolute` 本身不折叠 `..`"，与我查到的官方 rustdoc 示例**矛盾**。我按文档处理，并把该不确定性收敛成 P2-1（不阻断）。**这是需要放行者知道的一处口径差异。**

## 4. 打假 3 问

1. **写死常量/样例顶替真实数据？** 核心路径没有。`bilibili.rs:662` `bili_stop_live` 真 POST `api.live.bilibili.com/room/v1/Room/stopLive`；`:884` `send_danmaku` 真带重试发送；`danmaku_client.rs:993` 真 `connect_async`。`compat` 的常量/空实现全部是任务书指定的阶段桩，带中文替换阶段注释。
2. **操作只在内存改假状态？** 无 UI。落盘真实：迁移测试真改名文件系统、`credential_bridge` 测试真走加密库读回、`lib.rs` 单测真用 `rusqlite` 打开库断言行数。
3. **声称项 `path:line` 在核心路径上？** 在。`compat/history::enrich` 的 `FETCH_TIMEOUT` 用于 `bilibili.rs` 生产请求；`schema`/`writer` 只被 `#[cfg(test)]` 引用，是测试辅助而非假实现。

## 5. 结论

**NO_BLOCK。**

r1 的阻断项 P1-1 已按正确方向修复并有两个精确的单测兜底；P2-1/2/3/5/7 五项顺修全部落地且未引入新缺陷。剩余 P2 均不构成放行障碍。

跳过/未核验：
- 未跑任何验收命令（角色分工），211 为静态计数；
- 未做 `std::path::absolute` 的本机运行实证（无 `rust-src`，且不在 worktree 写产物），P2-1 依赖官方文档；
- B 组 8k 行业务逻辑（WebSocket 重连、弹幕去重）未逐行审，本轮只看增量与接线；
- Windows 路径大小写/分隔符边界未评估。

风险提醒：即使 P1-1 修好，每次验收 `serve_on_listener` 仍会向真实 `$HOME` 写 1 个密钥文件（P2-3，白名单外）；`crates/biliup-cli/src/lib.rs` 的修法需另开任务。
