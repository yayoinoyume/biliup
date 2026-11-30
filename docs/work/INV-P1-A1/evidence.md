# INV-P1-A1 证据包：bilistream 底层基建 + rusqlite 0.32 + Edition 2024 + 路径收口

- 目标仓库：`yayoinoyume/bilistream` @ `9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`
- 调查方式：只读 `rg` / `sed` / `wc` / `git`，未执行 cargo 构建，未修改目标仓库任何文件
- 全部 `path:line` 均以 bilistream 仓库根为基准

---

## 1. 结论（一句话）

底层六个模块（存储/配置/进程态/事件/日志/依赖引导）合计 **6,188 行、63 个测试（4 个 tokio 测试）**；它们**不是独立层**——storage 反向依赖 `config` 与 `plugins`，config 依赖 `plugins` 与 `webui`，app_state 依赖 `cluster` 与 `webui`；rusqlite 调用点全部为 0.32 已有的老 API（`query_row/execute/prepare/pragma_update/busy_timeout/transaction_with_behavior`），**未见 `backup`/`hooks` API 调用**，唯一与 `fallible_uint` 相关的是 `u64` 的 revision/updated_at 读写；Edition 2024 敏感项（`set_var`/`remove_var`/`static mut`/`gen`/`unsafe fn`）在扫描目录内 **0 命中**；数据目录由 `paths::global_paths()`（`BILISTREAM_DATA_DIR` 或 exe 同级 `data/`）+ **独立 key file** 共同决定，收口到单一 `RelayInitConfig.data_dir` 需要同时解决 key 路径与"key 不得在 data 内"的硬校验。

---

## 2. 相关文件（`path:line`）

### 2.1 行数与测试数（实测）

| 文件 | 行数 | `#[test]` | 其中 `#[tokio::test]` |
|---|---:|---:|---:|
| `src/storage/crypto.rs` | 100 | 0 | 0 |
| `src/storage/documents.rs` | 111 | 0 | 0 |
| `src/storage/mod.rs` | 659 | 0 | 0 |
| `src/storage/paths.rs` | 219 | 0 | 0 |
| `src/storage/tests.rs` | 563 | 18 | 0 |
| **storage 小计** | **1652** | **18** | **0** |
| `src/config.rs` | 1968 | 25 | 4 |
| `src/app_state.rs` | 240 | 3 | 0 |
| `src/events/event.rs` | 426 | 0 | 0 |
| `src/events/mod.rs` | 209 | 0 | 0 |
| `src/events/tests.rs` | 158 | 5 | 0 |
| **events 小计** | **793** | **5** | **0** |
| `src/logging.rs` | 908 | 10 | 0 |
| `src/logging/test_capture.rs` | 68 | 0 | 0 |
| `src/deps.rs` | 426 | 1 | 0 |
| `src/test_support.rs` | 133 | 1 | 0 |
| **总计** | **6188** | **63** | **4** |

关键位置：
- `src/storage/mod.rs:658-659` — `#[cfg(test)] pub(crate) mod tests;`（storage 的测试全在 `tests.rs`）
- `src/config.rs:1399`、`src/config.rs:1143` — `#[cfg(test)]` 测试模块入口
- `src/logging/test_capture.rs:1-13` — 只提供 `CapturedLogs` writer，本身无测试

> 计数口径：正则 `^\s*#\[(tokio::)?test\]`。与任务书"约 5,000 行"的差异是实测 6,188 行（config.rs 单文件 1,968 行是主因）。

### 2.2 对 `crate::(plugins|runtime|webui|cluster|history|notify|tray|updater)` 的全部引用（去重）

| 目标符号 | 引用点 |
|---|---|
| `plugins::bilibili`（模块级 `use`） | `src/config.rs:1` |
| `plugins::youtube_cookies::validate_netscape` | `src/storage/documents.rs:70` |
| `plugins::youtube_cookies::cleanup_stale` | `src/storage/mod.rs:348` |
| `plugins::warning_exempt::ExemptCooldown` | `src/storage/documents.rs:105` |
| `plugins::warning_exempt::ExemptChannel` | `src/config.rs:207` |
| `plugins::warning_exempt::ReasonId` | `src/config.rs:880` |
| `plugins::set_config_updated` | `src/config.rs:1052`, `src/config.rs:1293` |
| `plugins::priority::clear_prefetched_playable_stream` | `src/config.rs:1099` |
| `plugins::subprocess::configure_no_window` | `src/storage/paths.rs:76`（`#[cfg(windows)]` 块内） |
| `webui::parse_bind` | `src/config.rs:469` |
| `webui::public::remap_after_areas_change` | `src/config.rs:1053` |
| `webui::events::publish` / `webui::events::CONFIG` | `src/config.rs:1100` |
| `webui::events::STATUS` | `src/app_state.rs:135`, `src/app_state.rs:148` |
| `webui::stream_list::wake` | `src/config.rs:1101`, `src/config.rs:1295` |
| `webui::state::request_status_refresh` | `src/config.rs:1102`, `src/config.rs:1294` |
| `webui::state::StatusData` | `src/app_state.rs:8` |
| `webui::state::BiliStatus` | `src/app_state.rs:190`（测试内） |
| `webui::assets::missing_asset_count` | `src/deps.rs:62` |
| `webui::assets::install_missing_assets` | `src/deps.rs:108` |
| `cluster::ClusterState` | `src/app_state.rs:7`（字段类型 `src/app_state.rs:32`） |
| `cluster::membership::Membership` | `src/storage/tests.rs:164`（仅测试） |
| `runtime` / `history` / `notify` / `tray` / `updater` | **0 命中** |

`crate::` 引用统计（同批文件，按模块计次）：`storage` 16、`webui` 15、`plugins` 10、`config` 7、`test_support` 4、`cluster` 2。

注：
- `src/app_state.rs:19` 的 `crate::webui::state::update_status_cache` 出现在文档注释中，非代码引用（该 shim 在 `src/lib.rs:23-26` 重导出）。
- `src/test_support.rs:10-13` 依赖 `crate::config` 的 10 个类型，是"加字段就编译失败"的集中夹具。

---

## 3. 复现步骤（可照抄，均带 timeout）

```bash
cd /home/<user>/.lody/repos/github---yayoinoyume---bilistream/worktrees/<SESSION_ID>
git rev-parse HEAD                      # 9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287

# 行数
timeout 30 wc -l src/storage/*.rs src/config.rs src/app_state.rs src/events/*.rs \
  src/logging.rs src/logging/test_capture.rs src/deps.rs src/test_support.rs

# 测试数
timeout 30 rg -c '^\s*#\[(tokio::)?test\]' src/storage/tests.rs src/config.rs src/app_state.rs \
  src/events/tests.rs src/logging.rs src/deps.rs src/test_support.rs

# 跨模块引用
timeout 30 rg -n 'crate::(plugins|runtime|webui|cluster|history|notify|tray|updater)\b' \
  src/storage/*.rs src/config.rs src/app_state.rs src/events/*.rs src/logging.rs \
  src/logging/test_capture.rs src/deps.rs src/test_support.rs

# rusqlite
timeout 30 rg -n 'rusqlite' src/storage/*.rs
timeout 30 rg -n '\.(execute_batch|execute|prepare|query_row|query_map|pragma_update|busy_timeout|transaction_with_behavior|open)\(' src/storage/*.rs

# Edition 2024 敏感项
timeout 30 rg -n 'std::env::(set_var|remove_var)|\b(set_var|remove_var)\(|static mut|\bgen\b|unsafe fn' \
  src/storage src/config.rs src/app_state.rs src/events src/logging.rs src/logging src/deps.rs src/plugins src/runtime.rs

# 路径构造点
timeout 30 rg -n 'current_exe|\.wbi_cache|cookies\.json|cookies\.txt|bilistream\.db|history\.sqlite|"runtime"|data_dir|exe_dir' \
  src/storage src/config.rs src/app_state.rs src/events src/logging.rs src/deps.rs
```

实测耗时：每条 `rg`/`wc` 均 < 1s（仓库约 6k 行目标文件 + 插件目录），无超时。

---

## 4. 数据流 / 调用链

### 4.1 存储初始化（进程单例）

```
storage::global()                         src/storage/mod.rs:604-625
  └─ GLOBAL OnceLock<Arc<Store>>          src/storage/mod.rs:601
  └─ paths::global_paths()                src/storage/paths.rs:20-48
       ├─ data = [BILISTREAM_DATA_DIR] 或 executable_dir()/data   paths.rs:21-24
       └─ key  = [BILISTREAM_KEY_FILE] 或 XDG_CONFIG_HOME/.config / LOCALAPPDATA
                                          paths.rs:26-41
       └─ 硬校验：key.starts_with(data) → InvalidInput   paths.rs:42-47
  └─ Store::open(data, key)               src/storage/mod.rs:256-367
       ├─ paths::private_dir(data)        0700 / 符号链接拒绝   paths.rs:51-89
       ├─ instance.lock + try_lock        单实例      mod.rs:261-273
       ├─ Connection::open(data/bilistream.db)         mod.rs:274-280
       ├─ busy_timeout(5s) + PRAGMA WAL/synchronous=FULL/foreign_keys=ON/temp_store=MEMORY
                                          mod.rs:281-284
       ├─ PRAGMA user_version 版本闸门（SUPPORTED_SCHEMA_VERSION=3） mod.rs:22,285-296
       ├─ meta:id / meta:key_check（AES-256-GCM 校验串）  mod.rs:297-330
       ├─ load_rows() → 全表解密进内存缓存      mod.rs:144-164,345
       ├─ runtime/ 目录 + youtube_cookies::cleanup_stale  mod.rs:346-348
       └─ 独立写线程 mpsc::sync_channel(32)     mod.rs:349-358
```

### 4.2 事务写入

```
Store::write → transaction(closure)                 mod.rs:451-461
  └─ BEGIN IMMEDIATE (transaction_with_behavior)     mod.rs:421
  └─ Transaction::write_at                           mod.rs:207-235
       ├─ 名称校验（≤128 且不含 / \ \0）             mod.rs:208-210
       ├─ user_version 升级（require_schema 2/3）     mod.rs:176-197
       ├─ UPDATE meta ... RETURNING CAST(...) → u64   mod.rs:218
       ├─ sensitive(name) ? crypto::seal(AES-256-GCM) : 明文   mod.rs:96-109,219-224
       └─ INSERT ... ON CONFLICT DO UPDATE + params!  mod.rs:225
```

### 4.3 配置读取（`config.json` 实际不再走文件）

```
config::load_config()                              config.rs:984-1006
  ├─ config_source_keys() → storage::global().revision(file_name)
  │    CONFIG_PATH/COOKIES_PATH/CHANNELS_PATH 只贡献 file_name    config.rs:54-66,14-17
  ├─ read_config(&CONFIG_PATH,&COOKIES_PATH)        config.rs:993,1008-1015
  │    └─ storage::global()?.read_many(["config.json","cookies.json"])
  └─ cached_config / store_cached_config            config.rs:68-97
保存：save_config → save_config_with_transaction → plugins::set_config_updated
      → webui::events::publish / stream_list::wake / state::request_status_refresh
                                                    config.rs:1030-1057,1052-1053,1099-1102
```

> 注意：`load_credentials<P>(_path: P)` 已忽略路径参数，直接 `crate::storage::read_document("cookies.json")`（`config.rs:977-981`）。因此 `lazy_static` 的 exe 同级路径当前**只剩"文件名/缓存键"作用**，但 `executable_path()` 仍会在首次访问时调用 `current_exe()`（`config.rs:101-103`）。

### 4.4 事件总线（无外部模块依赖）

```
events::register/seal/emit/emit_at                src/events/mod.rs:108,116,143,154
  └─ Bus { pending, sealed, ready: tokio::sync::Notify }  mod.rs:22-28
消费者通过 tokio::sync::mpsc 接收（mod.rs:11,16）；events 对 plugins/webui/... 引用为 0。
```

### 4.5 依赖引导

```
deps::check/install/...  current_exe_dir()        src/deps.rs:54,105,128,363,374-376
  ├─ webui::assets::missing_asset_count/install_missing_assets   deps.rs:62,108
  ├─ initialize_user_data(exe_dir).await           deps.rs:111
  ├─ 下载：reqwest::get                            deps.rs:218,318,330
  ├─ 解压：zip::ZipArchive / ZipWriter（Windows 分支）  deps.rs:341,398-406,418
  └─ storage::global() 经 spawn_blocking           deps.rs:118
```

---

## 5. rusqlite 0.40.1 → 0.32.1 兼容核查

### 5.1 声明与解析版本

- `Cargo.toml:88` — `rusqlite = { version = "0.40.1", features = ["bundled", "backup", "fallible_uint", "hooks"] }`
- `Cargo.lock:3412-3413` — 实际解析 **0.40.2**（不是 0.40.1）
- 宿主侧（引用 `docs/work/INV-P1-B/evidence.md:90,162,180`）：`rusqlite 0.32.1 {bundled,backup,hooks}`，与 `sqlx-sqlite 0.8.6` 共用 `libsqlite3-sys 0.30.1`

### 5.2 全部 rusqlite 导入与调用点（storage 及核心非 history/cluster）

| 位置 | 写法 | 0.32 是否存在 |
|---|---|---|
| `src/storage/mod.rs:9` | `use rusqlite::{params, Connection, OptionalExtension};` | 是 |
| `src/storage/mod.rs:81-84` | `fn sql_error(error: rusqlite::Error)`（仅 Display，不匹配变体） | 是 |
| `src/storage/mod.rs:167` | `sql: rusqlite::Transaction<'a>` | 是 |
| `src/storage/mod.rs:117-124` | `query_row(...,[name],\|r\| Ok((r.get(0)?, r.get(1)?, r.get(2)?, r.get(3)?))).optional()`，元组 `(Vec<u8>, bool, u64, u64)` | 是 |
| `src/storage/mod.rs:149-156` | `prepare(...)` + `query_map([], ...)` | 是 |
| `src/storage/mod.rs:186-196` | `query_row("PRAGMA user_version")` + `pragma_update(None,"user_version",minimum)` | 是 |
| `src/storage/mod.rs:218` | `query_row("UPDATE meta ... RETURNING CAST(value AS INTEGER)")` → `u64` | SQL 层（见风险 R3） |
| `src/storage/mod.rs:225` | `execute(INSERT ... ON CONFLICT ..., params![name,payload,encrypted,revision,updated_at])`（`revision/updated_at: u64`） | 是（语义见 R4） |
| `src/storage/mod.rs:280` | `Connection::open(&db_path)` | 是 |
| `src/storage/mod.rs:282` | `busy_timeout(Duration::from_secs(5))` | 是 |
| `src/storage/mod.rs:284,291,294,357` | `execute_batch(...)`（PRAGMA / DDL / wal_checkpoint） | 是 |
| `src/storage/mod.rs:286,297-300,309-313` | `query_row + optional`（`u32`/`String`） | 是 |
| `src/storage/mod.rs:306,325-329,335-343` | `execute` + `[&id]` / `[String]` / `params![]` | 是 |
| `src/storage/mod.rs:421` | `transaction_with_behavior(rusqlite::TransactionBehavior::Immediate)` | 是 |
| `src/storage/tests.rs:5-8,55,59,76-78` | `Connection::open`/`query_row`/`execute_batch`/`transaction` | 是 |
| `src/notify/worker_tests.rs:372` | `rusqlite::Connection::open(temp.0.join("data/bilistream.db"))`（测试） | 是 |
| `src/webui/api/storage.rs:42` | `rusqlite::version()` | 是 |
| `tests/history_lifecycle.rs:8` | `use rusqlite::{params, Connection, OpenFlags};`（集成测试，属 history 范围） | 是 |

### 5.3 `backup` / `hooks` / `Params` / 错误变体

- **`backup` feature：无 API 使用点**。全仓 `rg 'rusqlite::backup|Connection::backup|\.backup\('` 只命中 `src/webui/server.rs:315` 的 CSP 字符串 `blob:`，与 rusqlite 无关。备份由自有 `crypto::export/restore` + JSON 序列化实现（`src/storage/crypto.rs:85-100`、`src/storage/mod.rs:470-518`）。
- **`hooks` feature：无 API 使用点**。无 `set_update_hook/set_preupdate_hook/set_authorizer`。
- **`fallible_uint`：仅隐式涉及 `u64`**。读：`mod.rs:117-121`（`revision`/`updated_at: u64`）、`mod.rs:218`（`RETURNING CAST(...)` → `u64`）；写：`mod.rs:225` `params!` 绑定 `revision: u64`。无任何 `u64` 超过 `i64::MAX` 的业务路径（revision 自增计数、更新时间戳）。
- **`Params` 形态**：`[]`、`[name]`、`[&id]`、`[String]`、`[&str;1]`、`params![]` —— 均为 0.32 已支持的空/tuple/宏形式。
- **错误变体**：storage 内只用 `rusqlite::Error` 的 Display（`mod.rs:81-84`）；**没有** `ErrorCode` 匹配。全仓 `ErrorCode` 匹配只在 out-of-scope 的 `src/webui/api/history.rs:235,461`（`OperationInterrupted`）。
- **0.33+ 新增方法**：未发现。所用 `pragma_update`/`busy_timeout`/`transaction_with_behavior`/`optional`/`query_map` 都是长期存在的 API。

---

## 6. Rust Edition 2024 扫描

范围：`src/storage`、`src/config.rs`、`src/app_state.rs`、`src/events`、`src/logging.rs`、`src/logging`、`src/deps.rs`、`src/plugins`、`src/runtime.rs`。

| 模式 | 命中数 | 位置 |
|---|---:|---|
| `std::env::set_var` / `set_var(` | 0 | — |
| `std::env::remove_var` / `remove_var(` | 0 | — |
| `static mut` | 0 | — |
| `\bgen\b` | 0 | — |
| `unsafe fn` | 0 | — |
| `#[unsafe(...)]` / `#[no_mangle]` / `#[export_name]` / `#[link_section]` | 0 | — |
| `unsafe extern` / `extern "` 块 | 0 | — |

相关事实：
- 现有 `unsafe` 都是 **block**，不是 fn：`src/storage/paths.rs:141`（`unsafe { libc::geteuid() }`，Unix）、`src/storage/paths.rs:179-208`（winapi DPAPI）。E2024 不禁止 unsafe block。
- 环境变量只读不写：`paths.rs:21,26,30,32,34,74`、`config.rs:495-496`（`std::env::var`/`var_os`，E2024 未改其安全性）。
- `Cargo.toml:8` 为 `edition = "2021"`；宿主 `biliup/crates/*/Cargo.toml:4` 全部 `edition = "2024"`（本 worktree 实测 5 个 crate）。

---

## 7. 路径硬编码与数据目录收口清单

以下每一条都是"改从 `RelayInitConfig.data_dir` 注入"必须处理的构造点（仅列事实，不含方案）。

### 7.1 直接读 `current_exe()`

| 函数 | 位置 | 用途 |
|---|---|---|
| `paths::executable_dir()` | `src/storage/paths.rs:12-17` | 数据目录 fallback：`exe_dir/data`（`paths.rs:23`） |
| `config::executable_path()` | `src/config.rs:101-103` | 生成 `CONFIG_PATH/COOKIES_PATH/CHANNELS_PATH` 的基名（`config.rs:14-17`） |
| `deps::current_exe_dir()` | `src/deps.rs:374-376`（调用 `54,105,128,133,143,146,363,367`） | yt-dlp/ffmpeg/webui-dist 定位 |
| `webui::api::setup::current_exe_dir()` | `src/webui/api/setup.rs:723,737,767` | 重启脚本（out of core） |
| `executable_path()`（wbi） | `src/plugins/wbi.rs:25-27,22` | `.wbi_cache` 目录 |

### 7.2 数据目录与数据库文件

| 构造点 | 位置 | 说明 |
|---|---|---|
| `BILISTREAM_DATA_DIR` / exe 同级 `data` | `src/storage/paths.rs:21-24` | 唯一现存"可注入"入口 |
| key 文件：`BILISTREAM_KEY_FILE` 或 `XDG_CONFIG_HOME/.config`/`LOCALAPPDATA` + `bilistream/keys/{sha256(data)}.key` | `src/storage/paths.rs:26-41` | 与 data 目录**分离** |
| 硬校验：key 必须在 data 之外 | `src/storage/paths.rs:42-47`、`src/storage/mod.rs:257-259` | 单字段 `data_dir` 注入会触犯 |
| `instance.lock` | `src/storage/mod.rs:261-273` | 单实例互斥 |
| `bilistream.db` | `src/storage/mod.rs:274` | 文档库 |
| `runtime/` | `src/storage/mod.rs:346-348` | 运行期临时文件 + youtube cookie 清理 |
| `cache/` | `src/storage/mod.rs:627-634` | cover.jpg / pic_for_crop.jpg |
| `history.sqlite` | `src/history/mod.rs:208-211` | 复用 `store.data_dir()`（history 范围，非本任务核心） |
| `"data/bilistream.db"` 字面量 | `src/updater.rs:450-451,466-467,513`；`src/webui/api/stream_control.rs:1443` | 更新跳过/清理判断，相对路径 |
| 测试目录 | `src/storage/mod.rs:616-621` | `std::env::temp_dir()/bilistream-unit-store-{pid}`（仅 `cfg(test)`） |

### 7.3 文档 ID（不是文件路径，但决定数据形状）

- `src/storage/mod.rs:36-46` — `NAMES`：`config.json`、`cookies.json`、`channels.json`、`areas.json`、`cookies.txt`、`invalid_words.txt`、`youtube_quota.json`、`youtube_golive_hours.json`、`warning_exempt_cooldown.json`
- `src/storage/mod.rs:48-51` — `RETIRED_NAMES = ["niconico_cookies.txt"]`（只接受后丢弃）
- `src/storage/mod.rs:30-35` 注释明确：id 已绑定加密上下文与备份格式，**改名=数据迁移**
- 代码中不存在 `cookies.json` 真实文件读写：`config.rs:979,1009` 全部走 `storage::read_document`

### 7.4 `.wbi_cache`

- `src/plugins/wbi.rs:22` — `static WBI_CACHE_DIR: PathBuf = wbi_cache_dir(&executable_path())`
- `src/plugins/wbi.rs:35-39` — exe 父目录 `.wbi_cache`，取不到父目录时退 `temp_dir()/bilistream-wbi-cache`
- `src/plugins/wbi.rs:225` — 单测断言

---

## 8. 底层模块所需最小第三方 crate（对照 `Cargo.toml`）

按"这些文件实际 `use` 到的外部 crate"统计（含缩进 `use`）：

| crate | Cargo.toml 行 | 使用位置 | 平台 |
|---|---|---|---|
| `rusqlite`（bundled） | 88 | `storage/mod.rs`、`storage/tests.rs` | 全平台 |
| `serde` | 45 | `storage/mod.rs:10`、`config.rs:4`、`events/event.rs` | 全平台 |
| `serde_json` | 46 | `storage/*`、`config.rs`、`documents.rs:8` | 全平台 |
| `base64` | 78 | `storage/mod.rs:314-327` | 全平台 |
| `ring`（AES-256-GCM / PBKDF2） | 86 | `storage/crypto.rs:1,30-64,75-81` | 全平台 |
| `zeroize` | 87 | `storage/crypto.rs:4,14` | 全平台 |
| `getrandom` | 85 | `storage/crypto.rs:20` | 全平台 |
| `sha2` | 51 | `storage/paths.rs:3,37`（`not(test)`） | 全平台 |
| `lazy_static` | 56 | `config.rs:3,13`、`deps.rs:12` | 全平台 |
| `tokio`（full） | 47 | `config.rs:1068,1266`、`app_state.rs:5`、`events/mod.rs:11`、`deps.rs:118` | 全平台 |
| `tracing` | 48 | `logging.rs:12-13`、`config.rs:1349`、`deps.rs:37` | 全平台 |
| `tracing-subscriber`（fmt+chrono） | 49 | `logging.rs:14-17` | 全平台 |
| `unicode-width` | 55 | `logging.rs:18` | 全平台 |
| `regex` | 22 | `logging.rs:6` | 全平台 |
| `chrono` | 21 | 经 `tracing-subscriber` 的 `ChronoLocal`（`logging.rs:15`） | 全平台 |
| `reqwest`（rustls-no-provider） | 28-37 | `deps.rs:218,318,330` | 全平台 |
| `zip` | 80 | `deps.rs:341,398-406,418` | 代码里 `#[cfg(target_os = "windows")]` 为主 |
| `libc` | 111（`cfg(unix)` 段） | `storage/paths.rs:141` | **Unix** |
| `winapi`（dpapi/winbase/wincrypt…） | 95-108（`cfg(windows)` 段） | `storage/paths.rs:167-208` | **Windows** |

内部不可分割依赖（决定"最小"不是六个文件）：
- `storage/documents.rs:36` → `crate::config::Config`
- `storage/mod.rs:348` → `crate::plugins::youtube_cookies`
- `storage/paths.rs:76` → `crate::plugins::subprocess`
- `config.rs:1,207,880,1052` → `crate::plugins::{bilibili, warning_exempt, set_config_updated}`
- `config.rs:469,1053,1100-1102` → `crate::webui::{parse_bind, public, events, stream_list, state}`
- `app_state.rs:7-8` → `crate::cluster::ClusterState`、`crate::webui::state::StatusData`
- `deps.rs:62,108,111` → `crate::webui::assets`

平台事实：`Cargo.toml` 中**没有** `native-tls` / `openssl-sys`；reqwest 走 `rustls-no-provider`（`Cargo.toml:28-37`），`lib.rs:31-40` 的 `install_crypto_provider()` 负责安装 `ring` provider。

---

## 9. 风险点（改动可能影响哪里）

- **R1 存储层反向依赖业务层**：`storage → config`（`documents.rs:36`）与 `storage → plugins`（`mod.rs:348`、`paths.rs:76`）使"先迁 storage"会连带 `plugins::youtube_cookies`/`subprocess`/`warning_exempt` 与 `Config` 全结构。`storage/tests.rs:164` 还依赖 `cluster::membership`。
- **R2 数据目录不是单字段**：`data_dir` 之外还有 key 文件（`paths.rs:26-41`），且硬校验 key 必须在 data 之外（`paths.rs:42-47`、`mod.rs:257-259`）。只注入 `data_dir` 会保留 `XDG_CONFIG_HOME/HOME` 读取与 `sha256(data)` 派生。
- **R3 `RETURNING` 依赖 SQLite ≥ 3.35**：`mod.rs:218` 用了 `UPDATE ... RETURNING`。宿主 `libsqlite3-sys 0.30.1`（bundled）的具体 SQLite 版本**未验证**（见 U2）；若低于 3.35，该语句在运行期报语法错误（不是编译错误）。
- **R4 `fallible_uint` 语义差**：bilistream 开启了该 feature（`Cargo.toml:88`），宿主无（`INV-P1-B:90`）。`u64` 参数在无 feature 时如何转换**未读源码验证**（U3）。当前 `revision/updated_at` 远小于 `i64::MAX`，实际影响面局限在理论溢出。
- **R5 单实例锁 + 密钥绑定**：`instance.lock`（`mod.rs:261-273`）与 `meta:key_check`（`mod.rs:308-330`）把"数据目录 + 密钥"绑成一对；换根目录会得到新 key（`paths.rs:37` 用 data 路径哈希命名）从而无法解旧库，旧库被判定"密钥不匹配"（`mod.rs:320`）。
- **R6 Edition 2024 的盲区**：可 grep 的危险项为 0，但 E2024 还有 tail-expression 临时值作用域、`impl Trait` 捕获规则、`match` ergonomics 变化，**无法用 rg 证明**（U4）。现有 `unsafe` block 保留（`paths.rs:141,179-208`），Windows 分支依赖 `winapi 0.3`。
- **R7 路径字面量散落**：`updater.rs:450-467` 与 `webui/api/stream_control.rs:1443` 仍用相对 `"data/bilistream.db"`；`webui/api/setup.rs:723` 另有一份 `current_exe_dir`。这些不在六个核心文件内，但会与 `data_dir` 注入产生不一致。
- **R8 配置缓存键依赖 store revision**：`config.rs:54-66` 通过 `storage::global()` 取 revision，若迁移后 store 尚未初始化即调用 `load_config()`，缓存键退化为 `None`（`config.rs:68-71` 直接不命中缓存，功能不受损但每次全量读）。

---

## 10. 没查到的东西（UNKNOWN）

- **U1 `RelayInitConfig` 的真实字段与类型**：本 worktree 的 `biliup` 在 `session/da969131` @ `98370ec`，`crates/` 下只有 `biliup、biliup-cli、danmaku、danmaku-factory、stream-gears`，**没有 `biliup-relay`**，全仓也无 `RelayInitConfig` 符号。仅能引用 `docs/work/INV-P1-B/evidence.md:90,331`（`data_dir` 为相对路径、依赖 cwd）。**UNKNOWN**。
- **U2 `libsqlite3-sys 0.30.1` bundled SQLite 的确切版本**：仓库内无 vendor，未构建，`RETURNING` 可用性未验证。**UNKNOWN**。
- **U3 rusqlite 0.32.1 关闭 `fallible_uint` 时 `u64` ToSql/FromSql 的确切行为**：未读宿主 crate 源码（工作区纪律限制）。**UNKNOWN**（推断：编译可通过，仅在 > i64::MAX 时语义不同）。
- **U4 Edition 2024 编译期破坏项**：未运行 `cargo build`/`cargo fix --edition`（禁止改变状态）；tail-temporary、impl-Trait-capture 等不可 grep 的规则未取证。**UNKNOWN**。
- **U5 六个模块在 Linux 上单独编译的最小 feature 集**：仅按 `use` 静态统计；`#[cfg(windows)]` 分支（`paths.rs:70-87,165-219`、`deps.rs` 的 zip 下载逻辑）在 Linux 是否被完全裁掉、`zip`/`winapi` 是否仍需进 `Cargo.toml`，未构建验证。**UNKNOWN**。
- **U6 `storage::global()` 之外的第二套数据根**：`webui/api/setup.rs` 等 out-of-core 文件是否有独立数据路径逻辑，本任务未展开（仅记录 `setup.rs:723` 一处 `current_exe_dir`）。**UNKNOWN**。
- **U7 任务书所述"约 5,000 行"的口径**：实测 6,188 行，差异来源已定位（`config.rs` 1,968 行）。任务书口径与实际不一致的原因**UNKNOWN**。

---

## 11. 验收自检

```bash
test -s "/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INV-P1-A1/evidence.md" \
  && test "$(git -C /home/<user>/.lody/repos/github---yayoinoyume---bilistream/worktrees/<SESSION_ID> rev-parse HEAD)" = "9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287" \
  && test -z "$(git -C /home/<user>/.lody/repos/github---yayoinoyume---bilistream/worktrees/<SESSION_ID> status --porcelain)"
```

- 目标仓库文件改动：**0**（只读；`git status --porcelain` 为空）
- 未读取任何真实 cookie/凭据文件；`cookies.json/cookies.txt` 仅作为文档 ID 与校验函数名出现
