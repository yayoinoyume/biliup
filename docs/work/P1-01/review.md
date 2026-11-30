VERDICT: NO_BLOCK

审查对象：`6e7276aa4e7ff955df39b862d7b456d43995a2aa`（base `271851c4cc81fd7ae85c3b9136a0bb3c21281417`）
审查方式：只读代码审查；**未执行验收命令**（放行者职责），本结论不代表 PASS。

## 0. 流程自检

| 项 | 结果 |
|---|---|
| `git rev-parse HEAD` | `6e7276aa4e7ff955df39b862d7b456d43995a2aa` ✅ |
| `git merge-base base sha` | `271851c4cc81fd7ae85c3b9136a0bb3c21281417` ✅ |
| `git diff --name-only base..sha` | 35 个文件，**全部命中白名单**（无 `biliup-cli/src/**`、`app/**`、根 `Cargo.toml`）✅ |
| diff 指纹（开始） | `10639cb76b7a1ba452cedadfe83b9821e29bbb44a1f4337e54b40c0924578b4f` |
| diff 指纹（收尾） | 同上，未漂移 ✅ |
| `git status --porcelain` | 空 ✅（未写入任何文件；未 commit/push） |

说明：本会话 worktree 原分支 `session/154914ec` 已按系统要求改名为 `review/P1-01`，随后 `checkout --detach` 到待审 SHA。

## 1. 规格轴（是否满足任务书）

逐条核对，均有 `path:line` 证据：

| 任务书要求 | 结论 | 证据 |
|---|---|---|
| 依赖最小化，禁 `native-tls`/`openssl-sys`/第二个 `libsqlite3-sys`/`zip` 等 | ✅ | `rg -c libsqlite3-sys Cargo.lock` = `1`；`rg '^name = "(native-tls|openssl-sys)"$'` = 0；`Cargo.lock` 只增依赖边、**无新包无版本漂移**；`crates/biliup-relay/Cargo.toml` 无 `zip/open/textwrap/ksni/trayicon/winapi` |
| 主库统一 `relay.db` | ✅ | `storage/mod.rs:21` `DB_FILE="relay.db"`，`lib.rs:24` 再导出；CLI 断言已改 `relay_foundation.rs:98` |
| 旧库/备份格式兼容 | ✅（比代码未经测试，见 P2-1） | `crypto.rs:8-9` `BSTRSEC1/BSTRBAK1` 未动；`storage/mod.rs:109-111` 加密上下文 `bilistream/v1/...` 未动；`mod.rs:293-299` 旧 `bilistream.db`（含 `-wal/-shm`）原地改名 |
| 移除 `current_exe()`/`global_paths()` 路径依赖 | ✅（略有残留，已判定可接受） | storage/config/wbi 全无；`plugins/subprocess.rs:29` 仅 Windows 定位随包可执行文件，`:164` 是测试子进程夹具，不是数据路径 |
| `key` 不得在 `data_dir` 内，双处校验 | ✅ | `storage/mod.rs:277`（`Store::open`）+ `storage/mod.rs:634-638`（`init`）；`Path::starts_with` 按组件比较，`data/relay` vs `data/relay2` 不会误判 |
| `u64/i64` 显式转换 | ✅ | `storage/mod.rs:143-144,236-238`；storage 内无 `as i64/as u64` 裸转换（rg 为空） |
| 18 storage / 25 config / 3 app_state / 5 events / 10 logging / 1 test_support 测 | ✅ | 逐文件计数一致 |
| A 组 9 插件 + `channel_id`，44 测，反向边解除 | ✅ | 9 文件齐；`warning_exempt.rs:111,126` 改调 `super::channel_id::canonical_channel_id`；A 组测试合计 44；**全 crate 无 `#[ignore]`** |
| wbi 缓存收口 `<data_dir>/.wbi_cache` | ✅ | `plugins/wbi.rs:19-21,82,133-135`，并有专测 `wbi.rs:211` |
| 薄适配边界、校验真实有效 | ✅ | `compat/youtube_cookies.rs:21-70` 逐字段解析 Netscape 7 列 + 去重；`compat/webui.rs:8-22` 真 IP 解析；`compat/bilibili.rs:8-10` 明示不做网络调用 |
| `credential_bridge` 脱敏与合成数据 | ✅ | 错误只点名缺字段（`credential_bridge.rs:106`），`Debug` 全 `[redacted]`（`:43-58`）；测试常量均为 `synthetic-*` |
| `RelayService::start` 真初始化存储、health=ready、shutdown 幂等 | ✅（有一处结构缺陷，见 P2-2） | `lib.rs:105` `storage::init`；`:125-134` 幂等 |
| 测试总数 ≥110 / 0 failed / 0 ignored | 静态计数 119，`#[ignore]` 0 | 见上；**实际通过与否以放行者运行为准** |

## 2. 标准轴（项目规范与缺陷）

### P0
无。

### P1
无。（不因“差不多”放过：以下两条曾接近 P1，判定为不阻断，理由写在条目里。）

### P2（不阻断，按建议顺序）

1. **旧 `bilistream.db` 迁移完全无测试**。`storage/mod.rs:293-299` 是真实路径上的破坏性改名，storage 18 测里无一覆盖；`-wal/-shm` 改名、已存在 `relay.db` 时静默忽略旧库，都无断言。
   最小修法：加 1 个测试——先建含 `documents` 的 `bilistream.db`（+`-wal`），`Store::open` 后断言 `relay.db` 存在、旧文件消失、文档可读。

2. **同进程 `start → shutdown → start` 永久失败，且 `shutdown` 不真正释放存储**。`lib.rs:105`→`storage/mod.rs:640-642`（`REGISTERED` 是 `OnceLock`，第二次 `set` 必失败）→`lib.rs:100-105` 返回 `RelayError::Storage`；同时 `storage/mod.rs:626` 的 `GLOBAL` 永久持有 `Arc<Store>`，`shutdown` 只把 `Inner.storage` 置空（`lib.rs:130`），worker 线程、SQLite 连接、`instance.lock` 文件锁都不释放。
   不判 P1 的理由：当前仓库无任何“重启”调用方（`biliup-cli` 每进程 start 一次，`streamers.rs:217` 的实例从不 start），失败是显式报错而非静默错误。
   最小修法：`GLOBAL` 改 `RwLock<Option<Arc<Store>>>`，加 `storage::shutdown()` 取出并清空 + 清 `REGISTERED`，由 `RelayService::shutdown` 调用；**列为 P1-02 接入 WebUI 前的硬门槛**。

3. **`relay_foundation` 第二个 `--auth` 用例实际跑在 storage disabled 上**。`relay_foundation.rs:90/111` 在同一测试进程内起两个服务，第二个必然撞 `REGISTERED`（`storage/mod.rs:641`），CLI 只 `warn` 继续（`biliup-cli/src/lib.rs:201-207`），用例只断言 401 因此仍过——它无法发现“auth 模式下存储起不来”的回归。
   最小修法：把两个用例拆到不同测试二进制（或 `--auth` 用例断言 health 状态并显式接受 disabled），并在报告里注明单进程单实例限制。

4. **默认 key 路径把测试产物写进真实 `~/.config`**。`storage/paths.rs:14-33` 依据 `XDG/HOME` 派生；`lib.rs:199-206` 与 `relay_foundation.rs:90` 都用 `key_file: None`，于是每次 `cargo test` 往 `$HOME/.config/bilistream/keys/` 落一个孤儿 key，并依赖 HOME 可写（只读 HOME 的 CI 会失败）。
   最小修法：测试显式传 `key_file: Some(tempdir/.../master.key)` 或临时设 `BILISTREAM_KEY_FILE`。

5. **`key` 位置校验是纯词法比较，符号链接可绕过**。`storage/mod.rs:277` 与 `:637` 都用 `std::path::absolute`（不解析软链）；`key_file: Some(data_dir 内某软链指向外部/或外部软链指向内部)` 能通过校验。默认路径不受影响，故非阻断。
   最小修法：对已存在的父目录做一次 `fs::canonicalize` 后再比较；或至少对 `key_file` 父目录做。

6. **`events/tests.rs:155-156` 是墙钟断言**（10 万次 emit < 50 ms、中位数 < 1 µs）。debug + 并行测试下余量不大，是唯一有波动风险的用例（原版 `#[ignore]` 很可能就是这个原因；任务要求 0 ignored，故非建造者过错）。
   最小修法：把阈值放宽到 10 倍（或改成只断言 dropped 计数与不阻塞语义）。

7. **`#![allow(dead_code)]` 覆盖整个 crate**（`lib.rs:1`），已掩盖真实死路径：`config.rs:1287 write_file_atomic` 生产代码零调用，只有它自己的测试在用。
   最小修法：把 allow 收到确实无消费者的模块/条目上，删掉 `write_file_atomic` 或标注 Phase 2 用途。

8. **`documents.rs:3-5` 注释与实现不符**：注释称“畸形记录写入前就拒绝”，但 `documents::validate` 只在 `restore_backup` 调用（`storage/mod.rs:504`），`Transaction::write` 不校验；`validate_netscape`（`documents.rs:70`）因此在正常写入路径上从未执行。
   最小修法：`Transaction::write` 增加 `documents::validate(name,&value)`，或改注释为“仅备份恢复校验”。

9. **`credential_bridge` 的 `StandaloneEncrypted` 枚举分支无测试**：`credential_bridge.rs:145` 是唯一走 `storage::global()` 的路径，测试只覆盖了 `read_standalone_credentials(&store)` 与 `BiliupCookieFile`（`credential_bridge.rs:265-283`）。因此建造者报告里“与 `StandaloneEncrypted` 切换读取验证”属于**表述偏大**。
   最小修法：补一条用例：用 `isolated_store` + `storage::init`/注入句柄走 `load_credentials(&StandaloneEncrypted)`，或改报告措辞。

10. **公开枚举 `RelayError` 载荷变更**：`Storage` 由 `rusqlite::Error` 改为 `io::Error`，并删除 `ProbeMismatch`（`lib.rs` diff）。不在任务书“向后兼容”清单内，`biliup-cli` 只打日志故无影响，但需在阶段记录里知会。

11. **`serde_json` 的 `float_roundtrip` 是工作区级特性**（`crates/biliup-relay/Cargo.toml`）：Cargo 特性统一会让 `biliup`/`biliup-cli`/`stream-gears` 的浮点解析一并改变（更精确，非错误），但这是本 crate 清单对外部行为的影响，建议在交付记录里写明。

12. 小项：`Store::open` 的 `try_lock` 把 I/O 错误也映射成“已有程序在运行”（`storage/mod.rs:289-292`）；`read_biliup_cookie_file` 无大小上限（`credential_bridge.rs:180-186`）；`RelayBiliCredentials` 派生 `Serialize` 即明文可序列化（`credential_bridge.rs:27`，当前无调用方，建议收成 `Deserialize` 或删）；`wbi` 缓存三文件非原子写（`wbi.rs:133-135`）；`import_legacy_database` 在 `relay.db` 已存在时静默忽略旧库（`mod.rs:297`）。

## 3. 打假 3 问

1. **有没有用写死常量/样例数据顶替真实数据？** 未发现。`relay.db` 真实落盘并含 `documents` 表（`lib.rs:193-213`）；`config.json`/`cookies.json` 全走存储事务。`compat/*` 的空函数只服务未迁入模块且有中文替换时机注释；`plugins::set_config_updated` 是给 Phase 2 消费方的标志位，不是假状态。
2. **操作有没有真发请求/真落盘？** 无 UI；`save_config`/`mutate_document` 走 `store.transaction` + FULL sync（`config.rs:1040-1093,1231-1284`）；`wbi` 写 `<data_dir>/.wbi_cache`；`compat/bilibili::renew` 明确返回错误、不发网络请求。
3. **“已实现/已测试”的 `path:line` 是否在核心路径？** 大体成立，唯一偏差是第 9 条（`StandaloneEncrypted` 分支未测）。

## 4. 条件模式

- **决策一致性**：已触发并核对。数据模型改动（`relay.db`、上下文、`BSTRSEC1/BSTRBAK1`）与任务书/已定决策一致；三处显式取舍（`float_roundtrip`、两个 `#[ignore]` 转真跑、`http.rs` 裸 TCP 夹具）均落在任务书允许范围，未越权。Windows DPAPI 去除是由“禁 `winapi`”这一决策直接导致，非擅自偏离。
- **证据真实性**：已触发，**部分无法核实**——本机无法访问 `yayoinoyume/bilistream@9fcf7cf`，故“44 个原生测试一字未删”“`canonical_channel_id` 字节级一致”“原版 key 文件是否 DPAPI 保护”三条只能采信为“未验证”，**未作为放行依据**。其中 DPAPI 一条潜藏真实风险：若旧版 Windows key 文件是 DPAPI 包，本实现 `protect/unprotect` 为恒等函数（`storage/paths.rs:141-147`）会以“密钥长度无效”拒绝旧 key → 旧库打不开。**Windows 版本发布前必须裁决**，不阻断本任务（Linux 验收路径不受影响）。

## 5. 已核实亮点

- 加密层：AES-256-GCM + 上下文绑定 + 每次随机 nonce；备份 PBKDF2-SHA256 60 万轮；密钥 `0600` + 父目录 `0700` + `uid` 校验（`storage/paths.rs:39-135`），篡改/换记录有专测（`storage/tests.rs:407-414`）。
- 加密标记防互换：`read_row` 校验 `encrypted != sensitive(name)` 即报错（`storage/mod.rs:147-149`）。
- 迁移未破坏来源事实：`WebUI`/`cluster` 薄适配均在调用点可见，`warning_exempt` 本地冷却逻辑保留、仅集群旁路恒 false（`warning_exempt.rs:295-297`）。
- 日志脱敏覆盖 23 类真实泄漏样本（`logging.rs:731-776`），且 fail-closed 保留 HTTP/错误类别。
- 测试全部合成数据，无外网、无真实凭据；`http.rs` 裸 TCP 用例与原断言等价（chunked 无 `Content-Length` → `InvalidData`）。

**NO_BLOCK ≠ PASS**：放行者仍需在干净 worktree 原样执行冻结命令，并以 `119 passed / 0 ignored`、`relay_foundation` ready+401、`libsqlite3-sys=1`、`native-tls|openssl-sys=0` 的原始输出为准。

跳过项：未跑任何 `cargo test/check`（按职责留给放行者）；未对源仓库做逐行 diff（无法访问）；Windows 目标未编译验证（本机为 Linux）。风险：第 4 条（默认 key 写 `~/.config`）与第 6 条（墙钟断言）是两条最可能在别的机器上冒出来的不稳定源。