# INV-P1-B 证据包：biliup 侧 B 站账号桥接与 Phase 1 依赖对齐

- 调查会话：`<SESSION_ID>`（operationId: `INV-P1-B-investigator-r1`）
- 执行机器：`LAPTOP-PP66IJ89-WSL2`
- 完成时间：`2026-11-23T14:58:00.590Z`

---

## 证据包 INV-P1-B

**结论**：`biliup` 侧已有完整的 B 站多账号凭据基础设施，它由 `configuration` 表中 `bilibili-cookies` 记录的多行凭据文件路径、`LoginInfo`/`TokenInfo` 结构，以及 `login_by_cookies` 的读取与刷新机制组成；但 `cookie_info` 只是一个未被类型化的 `serde_json::Value`，因此要取 `SESSDATA`、`bili_jct`、`DedeUserID`、`DedeUserID__ckMd5`，只能遍历 `cookie_info["cookies"]`。`P0-01` 提交的 `biliup-relay` 只有生命周期、SQLite 探活和 `/v1/relay/health` 三部分，其中没有任何账号或 HTTP 客户端代码。锁文件中，`Cargo.lock` 里 39 个待核对 crate 中有 36 个已存在（其中部分为间接依赖），`textwrap`、`zip`、`open` 三个完全缺失；整个锁文件不含 `openssl`、`openssl-sys`、`native-tls`、`hyper-tls`。WSL2 构建机上 `ffmpeg`、`ffprobe`、`yt-dlp`、`streamlink`、`deno` 全部缺失，`bilistream` 远端可达。

---

## 1. biliup 现有 B 站账号与凭据源码结构

### 1.1 结构定义（`crates/biliup`）

- `crates/biliup/src/uploader/credential.rs:263-271` — `pub struct LoginInfo { pub cookie_info: serde_json::Value, pub sso: Vec<String>, pub token_info: TokenInfo, pub platform: Option<String> }`
- `crates/biliup/src/uploader/credential.rs:274-279` — `pub struct TokenInfo { pub access_token: String, expires_in: u32, pub mid: u64, refresh_token: String }`（`expires_in`、`refresh_token` 是**私有字段**）
- `crates/biliup/src/uploader/credential.rs:281-287` — `pub struct OAuthInfo { pub mid: u64, pub access_token: String, pub expires_in: u32, pub refresh: bool }`
- **不存在** `CookieInfo` 或 `Token` 结构体；`cookie_info` 原样保留 B 站 `{"cookies":[{"name","value"},...]}` 的 JSON。
- 序列化字段名即结构体字段名（无 `rename`），文件是 `serde_json::to_writer_pretty` 的结果：`credential.rs:181-199`。

### 1.2 读写与刷新方法

| 功能 | 签名 | 位置 |
|---|---|---|
| 只读打开凭据 | `pub fn bilibili_from_cookies(file: impl AsRef<Path>, proxy: Option<&str>) -> Result<BiliBili>` | `credential.rs:60` |
| 由已解析信息建客户端 | `pub fn bilibili_from_info(login_info: LoginInfo, proxy: Option<&str>) -> Result<BiliBili>` | `credential.rs:224` |
| **读取 + 校验 + 必要时刷新并写回** | `pub async fn login_by_cookies(file, proxy) -> Result<BiliBili>` | `credential.rs:234-253` |
| 校验 token | `pub async fn validate_tokens(&self, login_info: &LoginInfo) -> Result<bool>` | `credential.rs:517` |
| 刷新 token | `pub async fn renew_tokens(&self, login_info: LoginInfo) -> Result<LoginInfo>`（POST `passport-login/oauth2/refresh_token`） | `credential.rs:568-592` |
| 原子写文件（0600） | `pub async fn save_login_info(path, &LoginInfo) -> Result<()>` | `credential.rs:207-212` |
| 按文件刷新 | `pub async fn renew_login_info_file(path, proxy) -> Result<()>` | `credential.rs:215-222` |
| 路径规范化 | `pub fn normalize_credential_path(path) -> io::Result<PathBuf>` | `credential.rs:99` |
| 文件级互斥锁 | `pub async fn lock_credential_file(path) -> io::Result<OwnedMutexGuard<()>>` | `credential.rs:147` |
| 客户端封装 | `pub struct Credential(StatefulClient)` | `credential.rs:505` |

写文件用 `.{file}.biliup-write-{pid}-{rand}` 临时文件 + `rename`，Unix 下 `mode(0o600)`：`credential.rs:170-202`。

### 1.3 Cookie 解析（关键：无类型化读取入口）

- `crates/biliup/src/uploader/credential.rs:1031-1058` — `fn set_cookie(&self, cookie_info: &serde_json::Value)`：取 `cookie_info["cookies"]` **数组**，逐项读 `name`（非空字符串）、`value`（字符串），`Cookie::build((name, value)).domain("bilibili.com")` 插入 `cookie_store`；非数组/无 name/非字符串 value 均返回错误。
- `credential.rs:1060-1068` — `fn get_cookie(&self, name: &str) -> Result<String>`：按名遍历 `cookie_store.iter_any()`，找不到报 `"{name} not exist"`。**两个方法都是私有**。
- 现有解析先例（只解析 SESSDATA 存在性与 DedeUserID）：`crates/danmaku/src/protocols/bilibili.rs:153-179`，按 `';'` 切分、`split_once('=')`，`DedeUserID` 必须能解析为 >0 的 u64，冲突或非法直接报错（错误信息中值被抹掉）。

### 1.4 五字段的精确映射

| 转播需要 | 精确来源 | 可读性 |
|---|---|---|
| `SESSDATA` | `LoginInfo.cookie_info["cookies"][i].value`，其中 `name=="SESSDATA"` | `cookie_info` 是 `pub`，但需自行遍历 JSON |
| `bili_jct` | 同上，`name=="bili_jct"` | 同上 |
| `DedeUserID` | 同上，`name=="DedeUserID"` | 同上（`token_info.mid` 亦可作为账号 ID 的等价来源，见 `credential.rs:277`） |
| `DedeUserID__ckMd5` | 同上，`name=="DedeUserID__ckMd5"` | 同上；仓库内无任何代码专门读它 |
| `access_token` | `LoginInfo.token_info.access_token` | `pub` 字段（`credential.rs:275`） |
| `refresh_token` | `LoginInfo.token_info.refresh_token` | **私有字段**（`credential.rs:278`），跨 crate 无法直接读 |

### 1.5 多账号登记（`crates/biliup-cli` 数据库）

- `crates/biliup-cli/migrations/1_initial.sql:75-82` — `create table configuration (id INTEGER primary key, key VARCHAR not null, value TEXT not null)`，**无唯一键**。
- `crates/biliup-cli/migrations/3_secure_configuration_identities.sql:12-19` — 先按 `value` 去重 `bilibili-cookies` 行；`:21-23` — `CREATE UNIQUE INDEX uq_configuration_bilibili_cookie ON configuration (key, value) WHERE key = 'bilibili-cookies'`。
- `crates/biliup-cli/src/server/infrastructure/models.rs:67-76` — `Configuration { id, key, value }`，`#[ormlite(table = "configuration")]`。
- `crates/biliup-cli/src/server/infrastructure/models/upload_streamer.rs:45` — `pub user_cookie: Option<String>`（**存的是凭据文件路径**，不是内容）；`:82` 插入结构同名字段。
- `crates/biliup-cli/src/server/infrastructure/repositories.rs:273-322` — `register_bilibili_cookie(pool, cookie_file)`：规范化路径 → 加文件锁 → 必须存在且能反序列化为 `LoginInfo`（`:294-295`，否则 `"无效的 B 站凭据文件"`）→ `INSERT ... ON CONFLICT DO NOTHING`（`:299-310`）→ 已存在则按 `(key,value)` 查回。
- `crates/biliup-cli/src/server/infrastructure/repositories.rs:379-492` — `delete_bilibili_cookie(pool, id)`：统计 `configuration` 与 `uploadstreamers.user_cookie` 的剩余引用（`:432-459`，**未设置 `user_cookie` 的模板被当作引用 `cookies.json`**，`:449-456`），无引用时把文件 `rename` 到隔离名并备份后才删行（`:461-498`）。
- 查询服务：`crates/biliup-cli/src/server/api/endpoints.rs:597-618` `get_users_endpoint` 返回 `{"id","name","value","platform"}`；`platform` 实际填的是 `cookies.key`（恒为 `bilibili-cookies`）；无 `Field::TemplateAccount` 权限时 `name` 变 `账号 #<id>`、`value` 变 `account:<id>`（`:609-615`）。
- 新增账号：`endpoints.rs:620-641`，`AddBilibiliUser { value: PathBuf }`，`deny_unknown_fields`（测试 `:648-660` 证明不接受客户端自带 key）。
- 选择器解析：`endpoints.rs:403-423`（路径 ↔ `account:<id>`/`account:current`），`:451-505`（服务端把 `account:<id>` 换回路径，拒绝未登记账号）。
- 本机多账号枚举：`crates/biliup-cli/src/server/fleet/accounts.rs:12-28` `LocalAccount { mid, uname, path }`；`:31-46` `parse_credential` 只从 `/token_info/mid`、`/uname`、`/token_info/uname`、`/name` 取，mid 为 0 视为无效；`:49-76` `scan` 按 `ORDER BY id` 读所有 `bilibili-cookies` 行，读文件、按 mid 去重、**不联网**。
- 只读某账号远程信息（会触发刷新）：`crates/biliup-cli/src/server/api/bilibili_endpoints.rs:58-75`，`get_registered_cookie`（`:46-55`）后调 `login_by_cookies(&cookie.value, None)`。

### 1.6 Cookie 文件默认路径

- CLI：`crates/biliup-cli/src/cli.rs:33-35` `#[arg(short, long, default_value = "cookies.json")] pub user_cookie: <该行类型在工具输出中被脱敏>`（同字段由 `crates/biliup-cli/src/lib.rs:61` 声明为 `PathBuf`，`cli.rs:417` 用 `Path::new` 断言）。
- 无 `--user-cookie` 时：`crates/biliup-cli/src/lib.rs:44-31` → `lib.rs:50` `PathBuf::from("cookies.json")`（相对当前工作目录）。
- Web 扫码登录：`crates/biliup-cli/src/server/api/endpoints.rs:1116-1125` — `let mid = info.token_info.mid; let filename = format!("data/{}.json", mid); save_login_info(...)`。
- UI 账号池默认写入位置由此为**两类**：`cookies.json`（CLI 传入/默认）与 `data/<mid>.json`（Web 扫码）。

### 1.7 数据库实际位置

- `crates/biliup-cli/src/lib.rs:120` — `ConnectionManager::new_pool("data/data.sqlite3")`（相对 cwd）。

---

## 2. `P0-01` 现有 `biliup-relay` 与宿主接入现状

### 2.1 crate 现状

- `crates/biliup-relay/Cargo.toml:1-20` — 依赖仅 `rustls 0.23 {default-features=false, features=["ring","std","tls12"]}`、`rusqlite 0.32.1 {bundled,backup,hooks}`、`serde`、`thiserror`；dev：`reqwest`(workspace)、`tempfile`、`tokio{macros,rt-multi-thread}`。**无 axum、无账号模块、无 HTTP 客户端（dev 除外）**。
- `crates/biliup-relay/src/lib.rs:6-7` — `DB_FILE = "relay.sqlite3"`、`SQLITE_DRIVER = "rusqlite/bundled"`。
- `lib.rs:15-20` — `pub struct RelayInitConfig { data_dir: PathBuf, key_file: Option<PathBuf>, ffmpeg_path: Option<PathBuf> }`。
- `lib.rs:22-32` — `Default` 为 `data_dir = "data/relay"`，`key_file/ffmpeg_path = None`。
- `lib.rs:34-41` — `pub struct RelayHealthSnapshot { enabled: bool, state: String, data_dir: String, sqlite_driver: &'static str, storage_ready: bool }`（`Serialize`）。
- `lib.rs:42-50` — `RelayError { DataDir, Storage(#[from] rusqlite::Error), ProbeMismatch }`。
- `lib.rs:96-118` — `pub async fn start(&self, cfg: RelayInitConfig) -> Result<(), RelayError>`：`create_dir_all` → `Connection::open(data_dir/relay.sqlite3)` → 建/写/读 `relay_probe` 表 → 置 `ready`。**`cfg.key_file`、`cfg.ffmpeg_path` 在此函数内从未被读取**（截至本提交为未使用字段）。
- `lib.rs:120-129` — `pub fn health(&self) -> RelayHealthSnapshot`。
- `lib.rs:130-141` — `pub async fn shutdown(&self)`，幂等。
- `lib.rs:132-134` — `pub fn install_crypto_provider()` = `let _ = rustls::crypto::ring::default_provider().install_default();`（**返回值被丢弃**）。
- `lib.rs:144-146` — `fn lock(...)` 对 poison 做 `into_inner()` 恢复。

### 2.2 宿主接入

- `crates/biliup-cli/src/server/infrastructure/service_register.rs:55` — `pub relay: Arc<biliup_relay::RelayService>`；`:121` 构造 `Arc::new(RelayService::new())`；`:147` `cleanup` 首行 `self.relay.shutdown().await`。
- `crates/biliup-cli/src/server/services/streamers.rs:217` — 测试里补 `relay: Arc::new(biliup_relay::RelayService::new())`。
- `crates/biliup-cli/src/lib.rs:110` — `serve_on` 第一行 `install_crypto_provider()`。
- `crates/biliup-cli/src/lib.rs:192-207` — 取 `config.ffmpeg_path` → `relay.start(RelayInitConfig { data_dir: PathBuf::from("data/relay"), key_file: None, ffmpeg_path })`；失败只 `tracing::warn!("转播底座启动失败，健康快照会停在 disabled")`，不阻断启动。
- `crates/biliup-cli/src/main.rs:4-8` — `#[tokio::main]` 后第一行 `biliup_relay::install_crypto_provider()`。
- `crates/biliup-cli/src/server/api/relay.rs:6-8` — `pub async fn health(State(services): State<ServiceRegister>) -> Json<RelayHealthSnapshot>`。
- `crates/biliup-cli/src/server/api/mod.rs:45` — `pub mod relay;`。
- `crates/biliup-cli/src/server/router.rs:372` — `.route("/v1/relay/health", get(crate::server::api::relay::health))`。
- 权限：`crates/biliup-cli/src/server/infrastructure/permissions.rs:120-127` 四个变体 `relay.view/control/config/cluster`；`:147-150` 加入 `ALL`；`:159-160` `"/v1/relay/health" if get => RelayView`；`:42-56` 角色表（Operator 含 view+control，Viewer 仅 view）；`:524-556` 测试断言 Admin 全有、`RelayConfig/Cluster` 仅 Admin、`RelayControl` Operator 可、`RelayView` Viewer 可。
- 前端契约：`app/lib/use-me.ts:26-29`（`Permission` 联合类型）、`:57-60`（中文标签）。
- 集成测试：`crates/biliup-cli/tests/relay_foundation.rs:10` `COOKIE_FILE`（该行字面值在工具输出中被脱敏为 `cookies.json`）、`:11` `HEALTH_PATH="/v1/relay/health"`、`:37` 测试内 `set_current_dir(work_dir)`、`:85-108` 两个用例（无鉴权 200 且断言 `data/relay/relay.sqlite3` 存在；`--auth` 下 401）。

### 2.3 与 Phase 1 可能重合的既有位置（按 P0-01 改动面统计）

P0-01 实际改动 15 个文件（`git show --stat 271851c`）：`Cargo.lock`、`Cargo.toml`、`app/lib/use-me.ts`、`biliup-cli/Cargo.toml`、`biliup-cli/src/{lib.rs,main.rs}`、`server/api/{mod.rs,relay.rs}`、`server/infrastructure/{permissions.rs,service_register.rs}`、`server/router.rs`、`server/services/streamers.rs`、`tests/relay_foundation.rs`、`crates/biliup-relay/{Cargo.toml,src/lib.rs}`。

其中**账号桥接必然再触碰**的位置（基于现有代码事实，非建议）：
1. `ServiceRegister`（`service_register.rs:55`）——任何新服务都要加字段，且 `streamers.rs:217` 的手工构造必须同步。
2. `permissions.rs:159-160` 的 `route → Permission` 映射与 `:524-556` 的穷举测试——新增 relay 路由必须在此登记，否则回落到默认策略。
3. `router.rs:372` —— `Router` 链式注册处。
4. `lib.rs:192-207` —— relay 启动参数与失败降级点。
5. `biliup-relay/Cargo.toml` —— 目前无 `reqwest`/`tokio` 正常依赖，加客户端即改依赖面与 `Cargo.lock`。
6. `app/lib/use-me.ts:26-29,57-60` —— 权限前端契约。
7. `tests/relay_foundation.rs` —— 首个端到端测试，任何启动顺序/目录变化都会命中。

---

## 3. `Cargo.lock` 依赖版本精准对照表（基于 `271851c4`）

锁文件解析方式：`python3 -c 'tomllib.load("Cargo.lock")'`，`version = 4`。

### 3.1 已有**直接声明**（可直接复用，无需新增 crate）

| crate | lock 版本 | 声明位置与 features |
|---|---|---|
| reqwest | **0.13.4** | `Cargo.toml:44` `{version="0.13.4", features=["cookies","form","query"]}`；`crates/biliup/Cargo.toml:42` `+["charset","http2","brotli","gzip","json","stream"]`；`crates/biliup-cli/Cargo.toml:62` `+["json","multipart"]`；`crates/danmaku/Cargo.toml:15` `+["json"]`；`crates/stream-gears/Cargo.toml:19` 默认；`crates/biliup-relay/Cargo.toml:15`（dev） |
| reqwest-middleware | 0.5.2 | `crates/biliup/Cargo.toml:32` `{version="0.5", features=["json"]}` |
| reqwest-retry | 0.9.1 | `crates/biliup/Cargo.toml:33` `"0.9"` |
| rustls | 0.23.41 | `crates/biliup-relay/Cargo.toml:9` `{default-features=false, features=["ring","std","tls12"]}`；`crates/danmaku/Cargo.toml:55` `{default-features=false, features=["aws-lc-rs","std"]}` |
| ring | 0.17.14 | `crates/biliup-cli/Cargo.toml:104` |
| tokio | 1.52.3 | `Cargo.toml:25` workspace `{features=["macros","rt-multi-thread","process","signal","sync"]}`；各 crate 追加 features |
| tokio-tungstenite | 0.29.0 | `crates/biliup-cli/Cargo.toml:88` `"0.29"`（默认）；`crates/danmaku/Cargo.toml:54` `{default-features=false, features=["connect","rustls-tls-native-roots"]}` |
| axum | 0.8.9 | `crates/biliup-cli/Cargo.toml:59` `{version="0.8", features=["macros","ws"]}`；`crates/biliup/Cargo.toml:50` `"0.8"` |
| tower | 0.5.3 | `crates/biliup-cli/Cargo.toml:80` `"0.5.2"` |
| tower-http | 0.6.11 | `crates/biliup-cli/Cargo.toml:60` `{version="0.6.2", features=["fs","cors"]}` |
| serde | 1.0.228 | `Cargo.toml:15` `{version="1.0", features=["derive"]}` |
| serde_json | 1.0.150 | `Cargo.toml:16` `"1.0"` |
| serde_urlencoded | 0.7.1 | `Cargo.toml:23` `"0.7"`；`crates/biliup/Cargo.toml:14` |
| chrono | 0.4.45 | `Cargo.toml:37` `{version="0.4", features=["serde"]}` |
| regex | 1.13.0 | `Cargo.toml:40` `"1.11.1"`（解析到 1.13.0） |
| md-5 | 0.10.6 | `crates/biliup/Cargo.toml:20`、`crates/biliup-cli/Cargo.toml:68` |
| sha2 | 0.10.9 | `crates/biliup-cli/Cargo.toml:103` `"0.10"` |
| base64 | 0.22.1 | `crates/biliup/Cargo.toml:19`、`crates/biliup-cli/Cargo.toml:67`、`crates/danmaku/Cargo.toml:20`（均 `"0.22"`） |
| flate2 | 1.1.9 | `crates/danmaku/Cargo.toml:31` `"1.0"` |
| brotli | 7.0.0（另有 8.0.4） | `crates/danmaku/Cargo.toml:30` `"7"` |
| byteorder | 1.5.0 | `crates/danmaku/Cargo.toml:27` `"1.5"`、`crates/biliup/Cargo.toml:39` `"1.5.0"` |
| qrcode | 0.14.1 | `crates/biliup-cli/Cargo.toml:51` `"0.14"` |
| async-trait | 0.1.89 | `Cargo.toml:27` `"0.1.87"` |
| rusqlite | 0.32.1 | `crates/biliup-relay/Cargo.toml:10` `{features=["bundled","backup","hooks"]}` |
| libc | 0.2.186 | `crates/biliup-cli/Cargo.toml:89` `"0.2.174"`、`crates/danmaku-factory/Cargo.toml:18` |

### 3.2 仅存在于 lock（无直接声明，靠传递依赖带入）

| crate | lock 版本 | 说明 |
|---|---|---|
| futures-util | 0.3.32 | workspace 只声明了 `futures = "0.3.31"`（`Cargo.toml:26`），**无 `futures-util` 直声明** |
| sha1 | 0.10.7 + 0.11.0 | 0.10.7 来自 axum/tungstenite/sqlx-mysql；0.11.0 来自 iroh-relay |
| sha2 | 另有 0.11.0 | 来自 ed25519-dalek 3.0.0 / mesio-engine / rust-embed-utils |
| hmac | 0.12.1 | 来自 cookie 0.18.1 / hkdf / sqlx-mysql / sqlx-postgres |
| base64 | 另有 0.23.1 | 与 0.22.1 并存 |
| zeroize | 1.9.0 | 来自 aws-lc-rs / rustls / rsa 等 |
| getrandom | 0.2.17 + 0.3.4 + 0.4.3 | 三版本并存 |
| percent-encoding | 2.3.2 | 传递依赖 |
| unicode-width | 0.2.2 | 传递依赖 |
| lazy_static | 1.5.0 | 传递依赖 |
| anyhow | 1.0.103 | 传递依赖（项目自身用 `error-stack`） |
| libsqlite3-sys | 0.30.1 | 由 `rusqlite 0.32.1`（`Cargo.lock:5465` 段）与 `sqlx-sqlite 0.8.6` 共用，**锁内只有一个版本**（与 P0-01 提交信息一致） |

### 3.3 完全缺失（lock 中不存在，需新增）

| crate | 状态 |
|---|---|
| `textwrap` | **NO** |
| `zip` | **NO** |
| `open` | **NO** |

### 3.4 TLS provider / `native-tls` 冲突核查

- 全锁**不存在**：`openssl`、`openssl-sys`、`native-tls`、`hyper-tls`。
- `reqwest 0.13.4`（`Cargo.lock:5302-5305`）依赖列表含 `hyper-rustls`、`rustls`、`rustls-pki-types`、`rustls-platform-verifier`、`tokio-rustls`、`quinn`，**不含任何 openssl 系**。
- `reqwest 0.12.28`（`Cargo.lock:5262-5265`）仅由第三方 `mesio-engine 0.5.0` 拉入（`reqwest 0.12.28 -> webpki-roots 1.0.8`），项目自身五处声明全为 workspace 的 0.13.4。
- `tokio-tungstenite 0.29.0`（`Cargo.lock:6726-6739`）依赖 `rustls`、`rustls-native-certs`、`tokio-rustls`、`tungstenite`，**无 native-tls**。
- **TLS provider 现状（关键事实）**：`rustls 0.23.41`（`Cargo.lock:5551-5564`）同时依赖 `aws-lc-rs`（`:5556`）与 `ring`（`:5559`）。原因是 two 处声明并集：`biliup-relay/Cargo.toml:9` 开 `ring`，`danmaku/Cargo.toml:55` 开 `aws-lc-rs`。因此**两个 provider 都会编进二进制**。
- `biliup-relay/src/lib.rs:133` 用 `let _ =` 安装 ring 为进程默认 provider——若默认 provider 已被别人装上，失败被静默吞掉。
- `danmaku` 不依赖默认 provider：`crates/danmaku/src/client.rs:776-785` 用 `ClientConfig::builder_with_provider(aws_lc_rs::default_provider())` 显式指定。
- 平台校验链：`schannel 0.1.29`、`security-framework 3.7.0`、`rustls-platform-verifier 0.7.0` 在锁内。

---

## 4. WSL2 构建机外部工具与 `bilistream` 可达性

主机：`LAPTOP-PP66IJ89-WSL2`，命令均带 `timeout`，全程只读。

### 4.1 工具检查（`export PATH="$HOME/.cargo/bin:$PATH"`）

| 工具 | `command -v` | `--version` |
|---|---|---|
| ffmpeg | **MISSING** | - |
| ffprobe | **MISSING** | - |
| yt-dlp | **MISSING** | - |
| streamlink | **MISSING** | - |
| deno | **MISSING** | - |
| git | `/home/<user>/.lody/gh-session-bin/262518b206421b8f/git` | `git version 2.53.0` |
| rustc | `/home/<user>/.cargo/bin/rustc` | `rustc 1.100.0 (0ef1bc386 2026-11-09)` |
| cargo | `/home/<user>/.cargo/bin/cargo` | `cargo 1.100.0 (3acc79c0c 2026-11-05)` |
| node | `/home/<user>/.nvm/versions/node/v26.13.1/bin/node` | `v26.13.1` |
| npm | `/home/<user>/.nvm/versions/node/v26.13.1/bin/npm` | `12.2.2` |

补充事实：`biliup` 的 ffmpeg 查找顺序是「配置 `ffmpeg_path` → 宿主自带 → `PATH`」——`crates/biliup-cli/src/tools.rs:3-5`、`tools.rs:290-298`；缺失时提示文案 `tools.rs:378-379`。系统 `PATH` 无 ffmpeg 意味着走「配置了路径才可用」。

### 4.2 `bilistream` 可达性

- `ls /home/<user>/.lody/repos/` 共 16 个条目，**无 `bilistream`**；`find /home/<user>/.lody/repos -maxdepth 3 -iname "*bilistream*"` 无输出。
- `git ls-remote https://github.com/yayoinoyume/bilistream.git main`：
```
[Lody GitHub] {"source":"personal","stage":"selected","repo":"yayoinoyume/bilistream"}
9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287	refs/heads/main
exit=0
```
即远端可达，`main = 9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`；未克隆、未落盘。

---

## 复现步骤（全部只读，命令均带 `timeout`）

```bash
cd /home/<user>/.lody/repos/github---yayoinoyume---biliup/worktrees/<SESSION_ID>
timeout 30 git rev-parse HEAD          # 271851c4cc81fd7ae85c3b9136a0bb3c21281417
timeout 30 git status --porcelain      # 空

# 结构体
timeout 30 sed -n '260,290p' crates/biliup/src/uploader/credential.rs
timeout 30 sed -n '1029,1070p' crates/biliup/src/uploader/credential.rs

# 账号登记
timeout 30 sed -n '265,325p' crates/biliup-cli/src/server/infrastructure/repositories.rs
timeout 30 sed -n '45,80p'  crates/biliup-cli/src/server/fleet/accounts.rs
timeout 30 cat crates/biliup-cli/migrations/3_secure_configuration_identities.sql

# relay
timeout 30 sed -n '1,140p' crates/biliup-relay/src/lib.rs
timeout 30 sed -n '185,210p' crates/biliup-cli/src/lib.rs

# lock 表
export PATH="$HOME/.cargo/bin:$PATH"
timeout 60 python3 -c '
import tomllib;d=tomllib.load(open("Cargo.lock","rb"))
i={}
[i.setdefault(p["name"],[]).append(p["version"]) for p in d["package"]]
for n in ["reqwest","rustls","ring","tokio-tungstenite","textwrap","zip","open"]: print(n,i.get(n))'

# TLS
timeout 30 sed -n '5551,5564p' Cargo.lock
timeout 30 grep -c "openssl-sys\|native-tls\|hyper-tls" Cargo.lock   # 0

# 工具与远端
for c in ffmpeg ffprobe yt-dlp streamlink deno; do command -v $c || echo "$c MISSING"; done
timeout 60 git ls-remote https://github.com/yayoinoyume/bilistream.git main
```

**无报错原文**：本次全部命令 `exit=0`；唯一「缺失」类输出是 `MISSING` 与 `ls: cannot access 'data'`。

---

## 数据流 / 调用链

**A. 服务启动与 relay 底座**
```
main.rs:4 #[tokio::main] → main.rs:6 biliup_relay::install_crypto_provider()
  → entry::run → lib.rs:100 serve_on
     → lib.rs:110 install_crypto_provider()（重复安装，幂等意图）
     → lib.rs:120 new_pool("data/data.sqlite3")
     → lib.rs:151 repositories::register_bilibili_cookie(pool, user_cookie)
     → lib.rs:159-165 Config::load / get_config
     → ServiceRegister::new(...) → service_register.rs:121 RelayService::new()
     → lib.rs:192-206 relay.start(RelayInitConfig{ data_dir:"data/relay", key_file:None, ffmpeg_path })
          → biliup-relay/lib.rs:96 create_dir_all → Connection::open(data/relay/relay.sqlite3)
          → CREATE/WRITE/READ relay_probe → 校验一致 → state=ready（不一致 → ProbeMismatch）
        失败 → lib.rs:205-207 tracing::warn，state 停在 disabled
```

**B. `/v1/relay/health` 请求链**
```
router.rs:372 route
  → permissions.rs:159-160 required_permission(GET,"/v1/relay/health") = RelayView
  → permissions.rs:42-56 Role::{Admin,Operator,Viewer}.has(RelayView)
     --auth 关闭时不拦截（tests/relay_foundation.rs:85-107 断言 200 vs 401）
  → api/relay.rs:6 handler
  → service_register.rs:55 services.relay → biliup-relay/lib.rs:120 health()
  → Json(RelayHealthSnapshot)
```

**C. 账号凭据链**
```
configuration(key='bilibili-cookies').value = 绝对路径
  写入：repositories.rs:273 register_bilibili_cookie（INSERT ON CONFLICT DO NOTHING）
        endpoints.rs:1118-1120 扫码 → data/<mid>.json → save_login_info
        lib.rs:50 / cli.rs:34 CLI 默认 cookies.json
  读取：serde_json → LoginInfo(credential.rs:263)
        ├ cookie_info(Value) → credential.rs:1031 set_cookie → cookie_store（domain=bilibili.com）
        ├ token_info.access_token(credential.rs:275)
        └ token_info.mid / refresh_token(私有, :277-278)
  刷新：credential.rs:234 login_by_cookies → :147 文件锁 → :517 validate_tokens
        → :568 renew_tokens → :207 save_login_info 写回原文件（副作用）
  使用：upload_streamers.user_cookie(模型 :45) 存路径；endpoints.rs:451-505 把 account:<id> 换回路径
  枚举：fleet/accounts.rs:49 scan（只读、不联网、按 mid 去重）
```

---

## 风险点

1. **`cookie_info` 无类型**：无 `CookieInfo` 结构，五个字段中四个只能靠遍历 JSON 取；`refresh_token` 是 `TokenInfo` 私有字段（`credential.rs:278`），跨 crate 不可读；`get_cookie`（`:1060`）是私有方法。任何「从 biliup 账号取 cookie」的新代码必须自行解析 `cookie_info["cookies"]`，且没有现成 API 保证字段存在（`SESSDATA`/`bili_jct`/`DedeUserID__ckMd5` 缺失不会被 `LoginInfo` 反序列化拦住）。
2. **账号读取会改文件**：`login_by_cookies`（`credential.rs:234-253`）在 token 需要刷新时**会写回凭据文件**。任何「只读展示账号」的路径若走它，就不是只读。
3. **删账号会删文件**：`delete_bilibili_cookie`（`repositories.rs:461-498`）在无引用时把凭据文件 `rename` 隔离后删除；且「未设置 `user_cookie` 的模板」被当作引用 `cookies.json`（`:449-456`）—— 引用计数口径直接影响是否会误删。
4. **`relay` 一词三义**：`biliup_relay::RelayService`（新）、`PreviewTransport::Relay`（直播预览中转，`config.rs:13-19`、`:159-163`）、`server/fleet/relay.rs` 的 iroh relay（`fleet/relay.rs:1-4`，依赖 `iroh`/`iroh-relay`，`crates/biliup-cli/Cargo.toml:99-101`）。新路由/权限/配置键命名会与既有含义混淆。
5. **两个 TLS provider 同时编入**：`Cargo.lock:5556,5559` 显示 `rustls` 同时依赖 `aws-lc-rs` 与 `ring`；`install_crypto_provider` 用 `let _ =` 吞掉安装失败（`biliup-relay/lib.rs:133`）。若默认 provider 已被 aws-lc-rs 占位，ring 安装会静默失败，而调用方无法察觉（这是事实描述；谁先占位取决于运行期调用顺序，本任务未运行二进制验证）。
6. **`start` 的副作用与失败容忍**：`relay.start` 在 `serve_on` 内同步 `create_dir_all` + 同步 `rusqlite`（`biliup-relay/lib.rs:96-118`），失败只 warn（`lib.rs:205-207`），健康快照变 `disabled` 但服务照常；`data_dir` 是相对路径（`lib.rs:201`），依赖 cwd（测试里 `set_current_dir`，`tests/relay_foundation.rs:37`）。
7. **未使用字段**：`RelayInitConfig.key_file` / `ffmpeg_path` 在 `start` 中未被读取（`lib.rs:15-20` vs `:96-118`）—— 后续若接入加密与 ffmpeg，是该结构第一次真正生效。
8. **权限穷举测试**：`permissions.rs:524-556` 用固定列表断言角色矩阵，新增 `Permission` 变体或新路由未登记时会静默落到默认策略（`required_permission` 返回 `None` 的语义在 `:159` 之前的 match 结构里，需按新增路由重审）。
9. **依赖面变化**：`biliup-relay` 目前无 `tokio`/`reqwest` 正常依赖（`Cargo.toml:1-20`），加异步客户端会改动该 crate 依赖面与 `Cargo.lock`；`textwrap`/`zip`/`open` 为全新 crate（当前 lock 无），引入即新增下载。
10. **构建机上无 ffmpeg/ffprobe/streamlink/yt-dlp/deno**：任何依赖这些可执行文件的转播功能在本机无法端到端验证（`tools.rs:290-298` 的查找顺序可绕过，但需要配置真实路径）。

---

## 没查到的东西（UNKNOWN）

- `P0-01` 审查者提出的 **P2-1 ~ P2-9 清单原文**：本 worktree（`git status` 干净、detached `271851c4`）内的 `docs/` 是 Hugo 站点，无 `docs/work/`；在同机 4 个 biliup worktree 中 `find ... -type d -name work` 与 `grep -rl "P2-1\|P2-9"` 均无结果。**UNKNOWN**——因此第 2.3 节只列「P0-01 实际改动位置」，不做条号对应。
- 任何真实 cookie / token 文件的内容：按任务书禁止读取，**未读**。
- `crates/biliup-cli/src/server/fleet/relay.rs` 的完整行为：仅读文件头 12 行确认其为 iroh relay，未展开。
- 实际运行期哪个 TLS provider 先占位：未运行二进制，**UNKNOWN**（只有静态依赖证据）。
- `textwrap` / `zip` / `open` 的既定替代方案：仓库内无相关引用，**UNKNOWN**。
- 本机是否存在非 `PATH` 位置的 ffmpeg（如项目 `data/`、桌面端 bundle）：未做全盘搜索，**UNKNOWN**。
- `crates/biliup-cli/src/cli.rs:33-35` 的字段类型字面值、`crates/biliup-cli/tests/relay_foundation.rs:10` 的常量字面值、`repositories.rs:419` 的 SQL 字符串字面值：工具输出被脱敏为 `<SECRET_...>`，**未按记忆补全**。

---

## 验收

```
$ test "$(git rev-parse HEAD)" = "271851c4cc81fd7ae85c3b9136a0bb3c21281417" && test -z "$(git status --porcelain)"
acceptance_exit=0
```

- `git rev-parse HEAD` = `271851c4cc81fd7ae85c3b9136a0bb3c21281417`
- `git status --porcelain` 为空；仓库内未创建 `data/` 等任何文件。
- 全程未写文件、未安装、未连接外部服务器（仅 `git ls-remote` 只读探测）。
- 附带说明：按系统要求把会话分支 `session/39a5f4de` 重命名为 `inv-p1b-readonly` 后才执行 detach；当前处于 detached HEAD，该分支未受影响。

---

跳过未做：没有跑 `cargo build/check`（只读取证，且会生成 `target/` 与需要前端产物），所以「36 个 crate 在锁内」是静态结论，未编译验证。风险：`P2-1~P2-9` 原文缺失，第 2.3 节是位置清单而非条号映射。
