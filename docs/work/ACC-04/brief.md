# ACC-04 建造者任务书：biliup-cli 单机账号迁移与加密登录

- 任务号：ACC-04
- 仓库：`yayoinoyume/biliup`
- 基准：`924b4ef87bd5f0b53892b21e949ec4bd9877f34f`（`feat/relay-integration`，已含 ACC-02/03）
- 分支：`task/acc/ACC-04`
- 执行机：<TEST_HOST>（`export PATH="$HOME/.cargo/bin:$PATH"`）
- 依据：`docs/work/ACC-04/inv-brief.md` 的证据、ADR `docs/adr/0001-unified-bili-accounts.md`

## 1. 目标（只做单机链路）

1. `biliup-cli` 依赖 `biliup-accounts`。
2. 启动时把 `data/*.json` 旧明文账号迁移为 `data/accounts/{mid}.json.enc`，**事务内**同步更新 `configuration.value` 与 `uploadstreamers.user_cookie`；旧明文移到 `data/.backups/accounts-migration-<ts>/`；失败只 warn，不阻断启动。
3. 扫码登录保存到 `data/accounts/{mid}.json.enc`。
4. 账号注册 `register_bilibili_cookie` 支持加密文件校验。
5. `credential.rs` 暴露 `pub fn load_login_info(path)`，供 CLI 的绕过点使用；投稿/同步读取继续走透明解密。
6. Fleet/HA 不做加密同步；遇到密文必须明确 warn/报错，禁止静默丢账号。前端不改（迁移同步更新路径后，现有等值匹配仍成立）。

## 2. 证据（调查员）

- 启动顺序：`lib.rs:110-221`；`register_bilibili_cookie` 在 `lib.rs:153` 用 `?` 阻断；`relay.start` 是唯一 warn 降级。
- `ConnectionPool` 事务入口：`repositories.rs:410`。
- 登录保存：`endpoints.rs:1118` `data/{mid}.json`；前端 `QRcode.tsx` → `UserList.tsx` → `POST /v1/users`。
- 账号表：`repositories.rs:273-307`；`configuration.value` 精确匹配；`uploadstreamers.user_cookie` 同路径。
- 绕过点：`fleet/accounts.rs:64-68`、`fleet/ha/member.rs:155-160/734/1078/1096`、`repositories.rs:466` 删除备份。
- `AccountStore::migrate_plaintext` 已实现但 CLI 未依赖；`path_for(mid)=data/accounts/{mid}.json.enc`。
- 前端 `upload-manager/page.tsx:231` 用 `user.value === item.user_cookie` 等值匹配。

## 3. 做什么

### 3.1 依赖与公开读取
- `crates/biliup-cli/Cargo.toml` 加 `biliup-accounts`。
- `credential.rs`：把现有私有 `read_login_info` 提升为 `pub fn load_login_info(path: &Path) -> Result<LoginInfo>`（内部仍走 magic/解密/JSON），其他调用不改语义。

### 3.2 启动迁移
- 新增 `pub(crate) async fn migrate_plaintext_accounts(pool: &ConnectionPool, data_dir: &Path, backup_root: &Path) -> Result<...>`（放在 `repositories.rs` 或新模块）。
- 流程：`AccountStore::open(data_dir, key_path)` → `migrate_plaintext(backup_root)` → 对每个 `{mid, source, dest}` 在**同一事务**内：
  ```sql
  UPDATE configuration SET value = ?dest WHERE key='bilibili-cookies' AND value = ?source;
  UPDATE uploadstreamers SET user_cookie = ?dest WHERE user_cookie = ?source;
  ```
  同时兼容绝对/相对路径：用 `normalize_credential_path` 规范化后比较，两条都尝试。
- 密钥路径：默认 `data/accounts.key`；支持 `BILIUP_ACCOUNT_KEY_FILE`；启动时设置该环境变量为绝对路径，供 `credential.rs` 的 `Cipher::from_env` 使用。
- 在 `lib.rs` 的 `register_bilibili_cookie` **之前**调用；失败只 `tracing::warn!`，不 `?`。
- 迁移只扫 `data/` 顶层 `*.json`；不处理 cwd 根 `cookies.json`（在报告/注释说明）。

### 3.3 登录保存
- `endpoints.rs login_by_qrcode`：保存路径改为 `data/accounts/{mid}.json.enc`（用 `AccountStore::path_for` 或绝对路径），返回该路径；`save_login_info` 按 `.enc` 后缀加密。
- 确保 `data/accounts` 目录存在（0700）。
- `POST /v1/users` 仍由前端调用，保存返回的加密路径。

### 3.4 注册与读取
- `register_bilibili_cookie`：用 `credential::load_login_info` 校验（支持密文）；`configuration.value` 存规范化绝对路径。
- `fleet/accounts.rs`：遇密文明确 `warn!`（含路径），不静默 skip；不实现加密同步。
- `fleet/ha/member.rs`：若改动最小，遇密文明确报错/跳过并 warn；不实现加密同步。至少不能把密文字节当明文 `content` 静默发/静默丢。
- 删除账号 `repositories.rs:466` 的备份逻辑保持原样（备份字节），加密文件也按字节备份。

### 3.5 测试
- 新增 `crates/biliup-cli/tests/account_migration.rs`（或等价）：临时 `work_dir` + `data/data.sqlite3` + 合成 `data/{mid}.json` + `downloaders`/模板行；调用迁移函数，断言：
  - `data/accounts/{mid}.json.enc` 存在且 `BUPACC1`；
  - 旧明文移入备份；
  - `configuration.value` 与 `uploadstreamers.user_cookie` 都更新为 dest；
  - 第二次运行幂等；
  - 无网络、无真实凭据。
- 注册口用加密文件：`repositories.rs` 现有测试加一条 `.enc` 用例。
- 登录保存路径：测试 `login_by_qrcode` 的辅助函数或 `AccountStore::path_for`；不要 mock 真实 B 站网络。
- 不删除/不弱化现有测试；`relay_foundation.rs` 必须继续通过。

## 4. 不许碰（白名单）

```
Cargo.lock
crates/biliup-cli/Cargo.toml
crates/biliup-cli/src/lib.rs
crates/biliup-cli/src/server/api/endpoints.rs
crates/biliup-cli/src/server/infrastructure/repositories.rs
crates/biliup-cli/src/server/fleet/accounts.rs
crates/biliup-cli/src/server/fleet/ha/member.rs
crates/biliup/src/uploader/credential.rs
crates/biliup-cli/tests/account_migration.rs
crates/biliup-cli/tests/relay_foundation.rs
```

严禁改 `app/**`、`tauri-app/**`、`crates/biliup-relay/**`、`docs/**`、`crates/biliup-accounts/**`（已 PASS，不改）；不读真实凭据；不碰 master。

## 5. 约束

- 零新增第三方包（`biliup-accounts` 是 workspace 内依赖）。
- 迁移必须事务化；旧明文只移动、不删除；失败不阻断启动。
- 所有命令加 `timeout`；提交署名 noreply；`git status --porcelain` 为空。
- **必须先** `npm ci && npm run build`（`rust-embed` 需要 `out/`），再跑：
```
npm run build && cargo test --locked -p biliup-cli --lib && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test account_migration && cargo check --locked --workspace --all-targets
```
（冻结命令 SHA 在派发时给出。）

## 6. 验收标准

1. 冻结命令 exit=0；新增迁移测试全绿；`relay_foundation` 不回归；`cargo check --workspace --all-targets` 通过。
2. `git diff --name-only 924b4ef..HEAD` 全部命中白名单。
3. 迁移测试真实断言两张表更新、旧文件进备份、密文 magic、幂等。
4. 登录保存路径为 `.enc`；注册口能校验密文；Fleet/HA 遇密文不再静默。
5. 报告含 HEAD/BASE/tree/diff、完整测试输出、退出码、逐条说明与未做项。
