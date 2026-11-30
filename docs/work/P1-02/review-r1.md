**VERDICT: BLOCK**

P1 有 1 条（密钥路径校验在“父目录尚不存在”时静默跳过，属于 P1-01 硬门槛 #3 的残留缺口）。其余为 P2。验收命令我一条没跑（角色分工），下面的计数全部来自静态统计。

---

## 1. 流程自检

| 项 | 结果 |
|---|---|
| 分支改名 | `session/bdbc9525` → `review/p1-02`（系统要求） |
| `HEAD` | `ab6ca43660d6f656fcfb38c983e737e1aaa2b78e` ✓ |
| `merge-base(base, HEAD)` | `6e7276aa4e7ff955df39b862d7b456d43995a2aa` ✓ |
| `task/phase1/P1-01` | 仍指向 `6e7276aa…`（未被挪动）✓ |
| 改动文件 | 29 个，`git diff --name-only` 100% 命中第 4 节白名单 ✓ |
| diff 指纹（开始） | `5185e41425f08982e579de1ee53127d6f97ecaf33bb289a4850f82baa14eb127` |
| diff 指纹（收尾） | `5185e41425f08982e579de1ee53127d6f97ecaf33bb289a4850f82baa14eb127` ✓ 未漂移 |
| `git status --porcelain` | 空（审查前后都空）✓ |
| `#[ignore]`（全 crate） | 0 ✓ |
| 测试属性计数 | crate 合计 209；B 组 16+16+12+42=86 ✓ |

---

## 2. 规格轴（逐条）

**6 项硬门槛**

| # | 要求 | 结果 |
|---|---|---|
| 1 | `RwLock<Option<..>>` + `shutdown()` 可重启 | 达成。`storage/mod.rs:624-626,658-696,732-737`；`lib.rs:123-136` 调用；`storage/tests.rs:566`、`lib.rs` 的 `start→shutdown×2→start` 单测都在。 |
| 2 | 测试不再污染真实 `$HOME` | 书面达成。`lib.rs:180` 显式 `key_file`；`relay_foundation.rs:111` 用 `BILISTREAM_KEY_FILE`（`storage/paths.rs:14-16` 确实读它），`:110/:142-146` HOME 快照断言有效。**但有漏网之鱼，见 P2-6。** |
| 3 | 防软链绕过 | **未达标，P1-1。** |
| 4 | 旧 `bilistream.db` 迁移测试 | 达成。`storage/tests.rs:607` 真实构造旧库+`-wal`，断言旧文件消失/新库出现/内容可读；`import_legacy_database` 确实改名 `-wal`/`-shm`。 |
| 5 | `StandaloneEncrypted` 真路径 | 达成。`credential_bridge.rs:289-304` 走 `storage::init` → 写 `cookies.json` → `load_credentials(StandaloneEncrypted)`（→ `storage::global()`，`credential_bridge.rs:145`）。 |
| 6 | 墙钟抗抖动 | 达成。`events/event.rs` 无改动语义；`events/tests.rs:155-156` 500ms / 20µs（`samples` 单位是 ns），`bus.dropped()` 与 `BroadcastEnded` 投递断言全部保留。 |

**B 组迁入**：4 文件行数 2012 / 2135 / 972 / 2936，与原 2012 / 2134 / 971 / 2936 差值为各文件顶部加的 1 行 `#![allow(…)]`，无截断迹象；`compat/bilibili.rs`（原 8 行、0 测试）已删且 `compat/mod.rs` 同步；`config.rs:1-3` 已切到 `crate::plugins::bilibili`，`danmaku` 路径为 `crate::plugins::danmaku::warning` ✓；测试均为本地 mock 或 `127.0.0.1` 临时 axum，无真实外网（`bilibili.rs:1715-1744`）。

**薄适配层**：`compat/{history,notify,webui,cluster,sources}.rs` 均有中文阶段注释；`sources.rs` 网络函数返回 `Err`/`None` 不发请求；`enrich` 在真实路径被使用（`bilibili.rs:576,759`）。偏差一条见 P2-3。

**洁净度**：crate 级 `#![allow(dead_code)]` 已移除（`lib.rs:1` 起无 inner attr）✓；`RelayBiliCredentials` 的 `Serialize` 已删且全仓无调用方 ✓；`Cargo.lock` 无 `+[[package]]`，`libsqlite3-sys`=1、`native-tls`/`openssl-sys`=0、无新增禁止 crate（`winapi` 为基线已有，本次未引入）。

---

## 3. 标准轴

### P1-1（阻断）密钥路径校验在父目录尚不存在时静默跳过，仍可把密钥写进 data 目录

因果链：
- `storage/mod.rs:631-637` `canonical_for_check`：目标不存在时只 canonicalize **最后一层父目录**；父目录本身不存在就直接返回 `None`。
- `storage/mod.rs:646-650` `if let (Some(data), Some(key)) = …`：任一侧为 `None` 就**整段跳过**，不报错。
- `storage/mod.rs:277`（`Store::open`）/ `storage/mod.rs:664`（`init`）都在**创建密钥目录之前**校验。
- `storage/paths.rs:99-113` `load_key` 首次运行分支：`private_dir(parent)` 递归建目录（跟随符号链接），随后 `write_private` 落盘。

后果两条：
1. 软链变体：`/w/out/link -> /w/data`，`key_file=/w/out/link/notyet/master.key`。校验时 `/w/out/link/notyet` 不存在 → `None` → 放行；`load_key` 建出 `/w/data/notyet` 并写 `master.key`，密钥落在 data 目录内。
2. 无需软链的 `..` 变体：`key_file=/w/nope/../data/master.key`（`/w/nope` 不存在）。词法比较是分量逐个比对（`nope` vs `data`）→ 不命中；规范路径比较因父目录不存在 → 跳过；`create_dir_all` 最终写到 `/w/data/master.key`。

为什么算 P1 而不是 P2：**首次运行（密钥与 `keys/` 都不存在）正是写密钥的那一次**，此时真实路径校验整段不执行，只剩词法比较。默认密钥路径同样受影响（`$XDG_CONFIG_HOME`/`$HOME/.config/bilistream` 若为软链）。这与 P1-01 硬门槛“软链不得把密钥带进 data 目录”的目标直接相悖，且是**失败即放行**的设计。

现有测试只覆盖“父目录已存在”的软链（`storage/tests.rs:589-604`），所以绿灯不代表这条已闭合。

最小修法（8 行内，不改签名）：
```rust
fn canonical_for_check(path: &Path) -> Option<PathBuf> {
    let mut existing = coalesce(path);          // 先词法折叠 "." 与 ".."
    let mut rest = Vec::new();
    while !existing.exists() {
        rest.push(existing.file_name()?.to_owned());
        existing = existing.parent()?;
    }
    let mut out = existing.canonicalize().ok()?;
    for part in rest.iter().rev() { out.push(part); }
    Some(out)
}
```
再加一个单测：`outside/link/notyet/master.key`（`link -> data`，`notyet` 不存在）必须被拒。若嫌 `coalesce` 麻烦，退一步：把 `private_dir(parent)` 之后拿到的真实父目录再和 canonical `data_dir` 比一次，拒绝即删目录并报错。

### P2（不阻塞，但建议同批修）

1. **`init` 先释放后打开，失败即掏空全局句柄**。`storage/mod.rs:683-688` 先 `GLOBAL.take()` 再 `Store::open`；若新路径打开失败（密钥缺失、锁冲突），正在跑的服务后续 `global()` 会走 `REGISTERED` 旧路径重开，被存活 `Arc` 的 `instance.lock` 挡住 → 全线 `WouldBlock`。修法：先 `Store::open` 成功后再替换 `GLOBAL`，失败则回填旧句柄。
2. **未启动的服务也能清空别人的全局存储**。`lib.rs:123-136`：`shutdown()` 只在 `storage.is_none() && state==STOPPED` 时提前返回；一个从未 `start` 过的实例（state=`disabled`）调用 `shutdown()` 会执行 `storage::shutdown()`，把同进程另一实例的 GLOBAL 清掉。修法：`if inner.storage.take().is_none() { … 只改状态; return; }` 后再调用 `storage::shutdown()`。
3. **`canonical_channel_id` 是复制不是复用**（规格轴偏差）。`danmaku/warning.rs:39-45` 与 `plugins/channel_id.rs:3-9` 逐行重复；任务书要求“直接复用/再导出”。当前行为一致，但两份副本会漂移。修法：`pub(crate) use crate::plugins::channel_id::canonical_channel_id;`。
4. **`#![allow(dead_code)]` 铺得比要求宽**。除未接线的 `compat/*`、`danmaku*`、`bilibili` 外，还加到了已接线的 `config.rs:1`、`logging.rs:1`、`events/event.rs:1`、`app_state.rs:1`、`plugins/source_status.rs:1`、`plugins/stream_item.rs:1`。任务书只允许“在未接消费模块局部标注”。修法：这 6 个文件去掉 blanket allow，真需要的项单独 `#[allow(dead_code)]`。
5. **`compat/history.rs:265` `Writer::new` 用 `.expect("创建统计测试表")`**，不是 `#[cfg(test)]` 门控，将来被非测试代码复用会 panic。修法：返回 `rusqlite::Result<Self>` 或加 `#[cfg(test)]`。
6. **`serve_on_listener` 仍向真实 `$HOME` 写密钥**（建造者已披露，白名单外）。冻结命令每条都会跑它，`serve_on` 用 `key_file: None` → 每次验收在 `~/.config/bilistream/keys/` 留一个孤儿 key。这是硬门槛 #2 的漏网之鱼，但修点（`crates/biliup-cli/src/lib.rs` 或该测试）不在白名单，需另开任务；本条不阻断，只要求放行者知情。
7. **`relay_foundation.rs:111` 的 `unsafe { set_var }` 不回滚**，且 `home_key_files()` 在 `HOME` 未设时返回空表 → 断言静默通过。修法：测试末尾 `remove_var`；断言同时覆盖 `XDG_CONFIG_HOME`。

---

## 4. 打假 3 问

1. **写死常量/样例顶替真实数据？** 没有在核心路径上发现。`enrich` 的解析是真实现（`bilibili.rs:1715-1770` 用真 HTTP + 真退避），`webui` 状态缓存是真内存状态；`cluster`/`sources`/`history` 的常量与空实现全部是任务书指定的桩，且带阶段注释。
2. **按钮/操作只在内存改假状态？** 本任务无 UI。落盘路径真实：`storage/tests.rs:607` 的迁移测试真的改写了文件系统，`credential_bridge` 测试真的走了 `storage::init` → 加密库读回。
3. **“已实现/已测试”的 `path:line` 在核心路径上？** 核实通过：`compat/history::enrich` 的 `FETCH_TIMEOUT` 在 `bilibili.rs:759` 的生产请求上；`fetch_with_retry_guarded`/`parse_room_live_key`/`redact_room_info` 目前只被 `bilibili.rs:1744-1770` 的测试使用（消费者是 Phase 2 的 history），属预期死代码，不是假实现。

---

## 5. 条件模式

- **决策一致性**：未触发。本次只改 crate 内部模块布局与一个公共派生（`RelayBiliCredentials` 去 `Serialize`，全仓无调用方），没有偏离已定决策。
- **证据真实性**：部分触发。建造者称 `enrich` “与源仓库逐字节等价”，源仓库 `bilistream@9fcf7cf` 不在本 worktree，我无法核对 → 该项**不采信也不反对**，只按功能等价处理（测试覆盖了重试、错误类脱敏、六字段白名单）。另：建造者给的冻结输出是折叠过的（明示省略 300 余行 `Checking/Compiling`），不是纯原始日志，我无法独立复核计数；但其 SHA 绑定（`base`/`HEAD`/`merge-base`/指纹）自洽，相关阻断结论不依赖这份日志。

---

## 6. 结论

**BLOCK**，唯一阻断项是 **P1-1**（`storage/mod.rs:631-650` 在校验目标父目录不存在时整段跳过，首次运行等于没有真实路径校验，密钥仍可落进 data 目录）。修法是 8 行内的“最近存在祖先 + 词法折叠”，外加一个 `outside/link/notyet/master.key` 拒绝单测。P2-1~P2-7 建议同批修，但不作为放行条件。

跳过/未核验：没跑任何验收命令，209/86 等计数来自静态属性统计；`enrich` 的“逐字节等价”无法对源仓库核实；Windows 路径大小写与分隔符边界未评估。风险提醒：即使 P1-1 修好，`serve_on_listener` 仍会在每次验收向真实 `$HOME` 写一个密钥文件。
