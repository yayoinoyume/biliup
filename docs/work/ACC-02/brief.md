# ACC-02 建造者任务书：biliup-accounts 加密账号库

- 任务号：ACC-02
- 仓库：`yayoinoyume/biliup`
- 基准提交：`3feace0996f5a3b633aef435e86bfeec0147d1f9`（`feat/relay-integration`）
- 工作分支：`task/acc/ACC-02`（从基准切出；严禁动 master、严禁 force push）
- 设计依据：`docs/adr/0001-unified-bili-accounts.md`
- 执行机：LAPTOP-PP66IJ89-WSL2（Rust 1.100，PATH 需 `export PATH="$HOME/.cargo/bin:$PATH"`）

## 1. 目标

新建 `crates/biliup-accounts`，提供“加密凭据文件 + 密钥管理 + 明文迁移”的最小库。它只处理 `serde_json::Value`，不依赖 biliup/relay，不碰数据库。后续 biliup 与 relay 都通过它读写同一份加密凭据。

## 2. 证据

- 现有账号索引：`configuration` 表 `key='bilibili-cookies'`，`value` 是凭据文件路径；账号 ID 即 `configuration.id`（`repositories.rs:273 register_bilibili_cookie`）。
- 现有账号文件：`data/{mid}.json`，`LoginInfo { cookie_info, sso, token_info, platform }`，`token_info.mid` 是 mid（`credential.rs:263`）。
- relay 已有同算法实现：`ring` AES-256-GCM、12 字节 nonce、`getrandom`、`zeroize`（`storage/crypto.rs`）；密钥文件 0600、父目录 fsync（`storage/paths.rs`）。
- `Cargo.lock` 已有 `ring 0.17.14`、`getrandom 0.3`、`zeroize 1.8`、`sha2 0.10`、`tempfile 3`。

## 3. 做什么

1. 根 `Cargo.toml` 的 workspace members 增加 `crates/biliup-accounts`；`Cargo.lock` 只新增依赖边，不新增第三方包。
2. 新 crate（edition 2024）依赖：`ring = "0.17.14"`、`getrandom = "0.3"`、`zeroize = "1.8"`、`serde = { workspace = true }`、`serde_json = { workspace = true }`、`thiserror = { workspace = true }`；dev：`tempfile = "3"`。
3. 实现：
   - `AccountStore::open(data_dir, key_path: Option<&Path>)`：数据目录下的 `accounts/`（0700）；密钥默认 `data_dir/accounts.key`，或 `BILIUP_ACCOUNT_KEY_FILE` 覆盖；不存在则生成 32 字节随机 key，写 64 位 hex + 换行，0600，父目录 fsync；存在则校验长度/权限。
   - `save(mid: u64, value: &serde_json::Value) -> io::Result<PathBuf>`：写入 `{data}/accounts/{mid}.json.enc`，格式 `BUPACC1` + nonce(12) + AES-256-GCM 密文，AAD `biliup-accounts/v1`；临时文件 + fsync + 原子 rename；0600。
   - `load(mid) -> io::Result<serde_json::Value>`：校验 magic/长度/认证标签；错误统一为“密钥不匹配或加密数据已损坏”，不泄露明文。
   - `path_for(mid) -> PathBuf`。
   - `migrate_plaintext(backup_root: &Path) -> io::Result<Vec<MigratedAccount>>`：扫描 `data_dir` 顶层 `*.json`（不递归）；解析 `token_info.mid`；若 `accounts/{mid}.json.enc` 已存在则跳过；否则加密写入，再把原文件 rename 到 `backup_root/accounts-migration-<UTC时间戳>/`；只移动、不删除；返回 `{mid, source, dest}` 列表。
   - 所有错误用 `thiserror`，消息不包含 cookie/token 值。
4. 测试（合成 JSON，不碰真实凭据）：
   - round-trip：save/load 相等；密文不以 `{` 开头；文件权限 0600。
   - 错误密钥、篡改密文、截断文件、错误 magic 均返回错误且不 panic。
   - 迁移：临时目录放两个 `{mid}.json`（含 `token_info.mid`）+ 一个无 mid 文件；迁移后两份密文存在、原文件移入备份、无 mid 文件留在原位；第二次运行无新增、幂等。
   - 密钥环境变量覆盖与默认路径。
5. 验收命令（冻结）：
```
cargo test --locked -p biliup-accounts && cargo check --locked -p biliup-accounts --all-targets && test "$(rg -c '^name = "biliup-accounts"$' Cargo.lock)" = "1"
```
命令正文 SHA256 在任务书发出时固定；建造者报告中需给出实测退出码与完整输出。

## 4. 不许碰（严格白名单）

```
Cargo.toml
Cargo.lock
crates/biliup-accounts/Cargo.toml
crates/biliup-accounts/src/**
crates/biliup-accounts/tests/**
```

严禁修改 `crates/biliup/**`、`crates/biliup-cli/**`、`crates/biliup-relay/**`、`app/**`、`tauri-app/**`、`docs/**`；严禁读真实 `data/*.json` 或 cookie 文件；严禁 push master。

## 5. 约束

- 零新增第三方包：只能用 `Cargo.lock` 已有的 `ring/getrandom/zeroize/serde/serde_json/thiserror/tempfile`。
- 不删任何文件；迁移只移动到备份目录。
- 所有命令加 `timeout`；提交前 `git status --porcelain` 为空；提交署名 `111715843+yayoinoyume@users.noreply.github.com`。
- 不修改 `docs/`；报告写在最终回复里，由编排者归档。

## 6. 验收标准

1. 冻结命令 exit=0，`biliup-accounts` 测试全绿、0 ignored。
2. `git diff --name-only BASE..HEAD` 全部命中白名单。
3. `Cargo.lock` 中 `biliup-accounts` 出现 1 次，无 `native-tls`/`openssl-sys`，`ring` 仍只有 1 个版本。
4. 加密格式、密钥 0600、迁移备份与幂等测试都有实际断言。
5. 报告含 HEAD、BASE、tree、diff 统计、完整测试输出、退出码。

## 冻结命令哈希更正（2026-11-25T17:56Z）

- 任务书正文的冻结命令未改，仍为下面这一行。
- 正确 SHA256：`f0c74e73ee64c582e96a97c2f7dbed8be8650829859d02ee885bd3cf28537b73`（长度 160，无尾换行）。
- 初版记录的 `f20256bb…1e92` 是编排者计算时 shell 引号嵌套出错导致的错误值；以本条为准。
