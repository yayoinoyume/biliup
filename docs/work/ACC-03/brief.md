# ACC-03 建造者任务书：biliup 凭据加密读写层

- 任务号：ACC-03
- 仓库：`yayoinoyume/biliup`
- 基准：`f1655d055e4135a9708fd7c37f86b7cbe154256a`（`feat/relay-integration`，已含 ACC-02）
- 分支：`task/acc/ACC-03`
- 执行机：<TEST_HOST>（`export PATH="$HOME/.cargo/bin:$PATH"`）
- 依据：`docs/work/ACC-03/inv-brief.md` 的证据与 ADR `docs/adr/0001-unified-bili-accounts.md`

## 1. 目标

让 `crates/biliup` 的凭据读写支持加密文件，同时保持旧明文完全兼容。本任务**不接 CLI、不改 biliup-cli、不改前端**，只做底层读写层；下一步 ACC-04 才接登录/迁移。

## 2. 证据

- 凭据读写集中在 `crates/biliup/src/uploader/credential.rs`：`read`、`write_login_info_unlocked`、`save_login_info`、`renew_login_info_file`、`login_by_cookies`、`bilibili_from_cookies`（调查员 A 节）。
- 现有加密库 `crates/biliup-accounts` 的 `crypto.rs` 有 `Key/seal/open/is_ciphertext`，但 `Key` 与 `seal/open` 是私有；`AccountStore` 只按 `accounts/{mid}.json.enc` 布局工作。
- `crates/biliup` 目前不依赖 `biliup-accounts`；加上不会循环（`biliup-accounts` 只依赖 ring/getrandom/zeroize/serde_json/thiserror）。

## 3. 做什么

### 3.1 `crates/biliup-accounts` 增加公开的 `Cipher`
- `pub struct Cipher`（内部持有 32 字节 Key），提供：
  - `pub fn from_key_file(path: &Path) -> io::Result<Self>`
  - `pub fn from_env() -> io::Result<Option<Self>>`：读 `BILIUP_ACCOUNT_KEY_FILE`；未设置返回 `Ok(None)`
  - `pub fn seal(&self, plaintext: &[u8]) -> io::Result<Vec<u8>>`
  - `pub fn open(&self, ciphertext: &[u8]) -> io::Result<Vec<u8>>`
  - `pub fn is_ciphertext(bytes: &[u8]) -> bool`（模块级函数，检查 `BUPACC1`）
- `AccountStore` 内部改为复用 `Cipher`，行为与现有 10 个测试完全一致（格式/AAD/权限不变）。
- 不新增依赖。

### 3.2 `crates/biliup` 加密感知读写
- `Cargo.toml` 增加 `biliup-accounts = { path = "../biliup-accounts" }`。
- `credential.rs`：
  - 新增内部 `read_login_info(path) -> Result<LoginInfo>`：读字节；`is_ciphertext` 为真时用 `Cipher::from_env()`（必须有值，否则明确报“密钥未配置”）解密；否则按 JSON 解析。
  - `write_login_info_unlocked` 改为接受已序列化字节（或新增 `write_bytes_unlocked`），保持临时文件 0600 + sync + rename；`save_login_info` 在目标路径扩展名为 `enc` 时用 `Cipher::from_env()` 加密，否则明文。
  - `renew_login_info_file`：用 `read_login_info` 读，写回时按路径后缀决定加密/明文（保持原格式）。
  - `login_by_cookies`、`bilibili_from_cookies`、`biliup login` 的底层读取全部走 `read_login_info`。
  - 不改变公开函数签名（避免破坏 CLI/stream-gears）；必要时只新增内部函数。
- 错误文案不包含 cookie/token 值；解密失败给“密钥不匹配或凭据已损坏”，不要吞成 NotFound。

### 3.3 测试（合成 LoginInfo，不碰真实凭据）
- 明文 round-trip 不变。
- `.json.enc`：设置 `BILIUP_ACCOUNT_KEY_FILE` 到临时 key，`save_login_info` 后文件以 `BUPACC1` 开头；`read_login_info` 读回相等。
- 错误 key / 篡改密文：报错且不 panic。
- `renew_login_info_file` 的格式保持（可用不联网的替身或只测读写辅助函数；若必须联网，写测试钩子/跳过并在报告说明）。
- 旧明文文件读取不受影响。

## 4. 不许碰（白名单）

```
Cargo.lock
crates/biliup-accounts/Cargo.toml
crates/biliup-accounts/src/lib.rs
crates/biliup-accounts/src/crypto.rs
crates/biliup-accounts/src/store.rs
crates/biliup-accounts/tests/store.rs
crates/biliup-accounts/tests/migrate.rs
crates/biliup-accounts/tests/key_env.rs
crates/biliup/Cargo.toml
crates/biliup/src/uploader/credential.rs
```

严禁改 `crates/biliup-cli/**`、`crates/biliup-relay/**`、`app/**`、`tauri-app/**`、`docs/**`；不读真实 `data/*.json`；不提交 docs。

## 5. 约束

- 零新增第三方包；`Cargo.lock` 只新增 `biliup` → `biliup-accounts` 依赖边，无新包/版本漂移。
- 不改加密格式、AAD、magic、密钥派生；`AccountStore` 现有 10 个测试必须继续全绿。
- 所有命令加 `timeout`；提交署名 noreply；`git status --porcelain` 为空。
- 冻结验收命令（无尾换行，SHA256 在派发时给出）：
```
cargo test --locked -p biliup-accounts -p biliup && cargo check --locked -p biliup --all-targets
```

## 6. 验收标准

1. 冻结命令 exit=0；`biliup-accounts` 10 个测试 + `biliup` 新增测试全绿、0 ignored。
2. `git diff --name-only f1655d0..HEAD` 全部命中白名单。
3. `Cargo.lock` 无第三方新包；`ring`=1、`native-tls`/`openssl-sys`=0。
4. 加密读写的 4 类测试真实落盘，错误路径不泄露明文。
5. 报告含 HEAD/BASE/tree/diff、完整测试输出、退出码、逐条说明。
