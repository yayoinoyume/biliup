# ACC-05 建造者任务书：relay 转播配置选账号

- 任务号：ACC-05
- 基准：a71032861cdf0be132187b3d02497890a5e60b9c（feat/relay-integration）
- 分支：task/acc/ACC-05
- 执行机：<TEST_HOST>（export PATH="$HOME/.cargo/bin:$PATH"；CARGO_TARGET_DIR=/data/biliup-acc04/target）
- 依据：docs/work/ACC-05/inv-brief.md、ADR docs/adr/0001-unified-bili-accounts.md

## 1. 目标

让 relay 的转播配置可以选账号中心里的某个账号；不选时继续用 relay 自己的 cookies.json。本任务只做后端与 API，不改前端（ACC-06）。

## 2. 证据

- BiliLive：config.rs:585-593，credentials 标 #[serde(skip)]；load_credentials:971-974 只读 relay 的 cookies.json。
- 消费点 10+：plugins/bilibili.rs:451-1012、history/bili.rs:189/367，全部读 cfg.bililive.credentials；换源只需在 load_credentials 填充，消费点不用改。
- RelayInitConfig：lib.rs:62-67；RelayService::start:235-275；宿主注入 lib.rs:230-243。
- 启动顺序：迁移/登记（biliup-cli lib.rs:154-183）在 relay.start:230 之前。
- config_form_values：config.rs:366-406；新字段不加入，前端 expected 保存会 400。
- 旧 config 反序列化：BiliLive 无 serde(default)，新字段必须加 default，否则旧 config 读取失败。
- secret_revision 只绑 config.json revision（config.rs:1129-1136），换账号不触发 409，可接受。
- credential_bridge 的 BiliupCookieFile 零调用点，可复用为 provider 解析。

## 3. 做什么

### 3.1 biliup-accounts：Provider trait
新增（不改变现有加密/迁移行为）：
pub struct AccountMeta { pub id: i64, pub mid: u64, pub name: Option<String> }
pub trait AccountProvider: Send + Sync {
    fn list(&self) -> Vec<AccountMeta>;
    fn resolve(&self, id: i64) -> Option<serde_json::Value>;
}
resolve 返回 LoginInfo 形状的 JSON（cookie_info.cookies + token_info 可选）；不打印、不落盘。

### 3.2 biliup-relay：配置与解析
- BiliLive 增加 #[serde(default)] pub account_id: Option<i64>。
- RelayInitConfig 增加 account_provider: Option<Arc<dyn AccountProvider>>；RelayService::start 把它放进进程级 OnceLock（退出/重启可重置）。
- load_credentials 改为：若 account_id 有值且 provider.resolve 返回文档，用 credential_bridge 的 credentials_from_document 解析；否则回退现有 cookies.json。
- config_form_values 增加 account_id（读写都接受；不加入 secret_revision 语义）。
- config_json_with_defaults 补 account_id 默认 null。
- 不改 plugins/bilibili.rs 的消费点（它们仍读 cfg.bililive.credentials）。

### 3.3 biliup-cli：实现并注入 provider
- 新增 SqliteAccountProvider（可在 lib.rs 或新模块）：启动时查询 configuration 表 key='bilibili-cookies' 的所有行，按 id 读 load_login_info 得到 JSON，填 HashMap<i64, Value>；在 relay.start 前构造并注入。
- 登录成功（endpoints login_by_qrcode）与启动迁移后，刷新 provider 缓存（或提供 pub(crate) reload）。
- 迁移/登记顺序不变：先迁移、再登记、再构造 provider、再 relay.start。
- 若某个账号解密失败，warn 并跳过，不阻断 relay。

### 3.4 API 行为
- GET /v1/relay/config 返回 account_id（以及现有掩码字段）；不返回凭据。
- POST/PUT 保存时接受 account_id；不在 config_form_values 的字段仍按现有 400 规则。
- 账号列表继续用现有 /v1/users（前端 ACC-06 用）。

### 3.5 测试
- biliup-accounts：AccountMeta/trait 编译期测试（mock provider）。
- biliup-relay：mock provider + account_id 解析成功；provider 缺失/账号不存在时回退 cookies.json；旧 config 无 account_id 能反序列化；config_form_values 接受 account_id；不返回凭据。
- biliup-cli：SqliteAccountProvider 用临时 sqlite + 合成 LoginInfo，list/resolve 正确；解密失败跳过。
- 不删除/不弱化现有测试。

## 4. 白名单

Cargo.lock
crates/biliup-accounts/src/lib.rs
crates/biliup-relay/Cargo.toml
crates/biliup-relay/src/lib.rs
crates/biliup-relay/src/config.rs
crates/biliup-relay/src/credential_bridge.rs
crates/biliup-cli/Cargo.toml
crates/biliup-cli/src/lib.rs
crates/biliup-cli/src/server/api/endpoints.rs
crates/biliup-cli/src/server/fleet/accounts.rs
crates/biliup-cli/tests/account_provider.rs

严禁改 app/**、tauri-app/**、docs/**、crates/biliup/src/uploader/credential.rs（ACC-04 已定）、crates/biliup-relay/src/plugins/bilibili.rs（消费点不动）；不读真实凭据；不碰 master。

## 5. 约束

- 零新增第三方包；biliup-accounts 已在 workspace。
- 新字段必须 serde(default)；旧 config 必须能读。
- 不打印任何 cookie/token；错误不含秘密。
- 先 npm ci && npm run build（rust-embed 需要 out/）。
- 冻结命令（无尾换行，SHA 在派发时给出）：
npm run build && cargo test --locked -p biliup-accounts -p biliup-relay -p biliup-cli --lib && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test account_migration && cargo test --locked -p biliup-cli --test account_provider && cargo check --locked --workspace --all-targets
- 提交署名 noreply；git status 为空；不碰 master。

## 6. 验收

1. 冻结命令 exit=0；新增 provider/配置/回退测试全绿；relay_foundation/account_migration 不回归。
2. git diff --name-only a710328..HEAD 全部命中白名单。
3. 旧 config 无 account_id 可读；新字段保存后能读回；不返回凭据。
4. 报告含 HEAD/BASE/tree/diff、完整测试输出、退出码、逐条说明与未做项。
## 白名单更正（2026-11-26T04:20Z，编排者批准）

建造者报告实际改动 14 文件。以下 5 个原白名单遗漏，经核对为必需，批准纳入：

- crates/biliup-relay/src/webui/api/config.rs（config_form_values / GET/POST 实际位置；任务书证据误写为 config.rs）
- crates/biliup-relay/src/webui/api/setup.rs（新增字段后结构体字面量补 None，1 行）
- crates/biliup-relay/src/test_support.rs（同上，1 行）
- crates/biliup-relay/src/history/relay_tests.rs（同上，1 行）
- crates/biliup-relay/tests/phase1_lifecycle.rs（同上，1 行）

其余裁决：provider 槽位用 RwLock<Option>（可重置）批准；account_id 顶层扁平字段批准；Option<Option<i64>> 清空语义批准；AccountMeta.name 暂为 None 接受。
