# ACC-02-r2 建造者任务书：修真实路径 P2

- 任务号：ACC-02-r2
- 仓库：`yayoinoyume/biliup`
- 基准：`8f944a7523f2de9c9b954ca6d6b3d8a2bdc71e11`（ACC-02 已 PASS）
- 分支：`task/acc/ACC-02-r2`
- 执行机：<TEST_HOST>（`export PATH="$HOME/.cargo/bin:$PATH"`）
- 依据：`docs/work/ACC-02/review-r1.md` 的 P2-1/P2-2/P2-3/P2-6/P2-10/P2-11

## 1. 目标

只修审查指出的真实迁移/刷新路径问题，不扩大范围：

1. **P2-1** `src/store.rs`：`migrate_plaintext` 读文件失败或超过 8MiB 时，改为跳过该文件并继续，不中断整轮。
2. **P2-2** `src/store.rs`：`dest` 已存在但源明文仍在原地时，不能静默跳过；把源明文移到备份目录（或返回明确错误并保留可恢复状态），确保明文不会“永久残留且无提示”。
3. **P2-3** `src/store.rs`：密钥文件不存在、但 `accounts/` 下已有 `*.json.enc` 时，返回明确错误（如 `MissingKey`，文案“密钥文件缺失，请恢复 accounts.key”），**不得静默生成新密钥**；只有全新空库才生成。同步修改 `tests/store.rs` 里把旧行为固化的断言。
4. **P2-6** `src/store.rs`：临时文件名加随机后缀，用 `create_new(true)` 防跟随符号链接；写入失败清理临时文件。补一个“同 mid 连续保存两次”的测试。
5. **P2-11** `Cargo.toml`：删除未使用的 `serde` 依赖行。
6. **P2-10** 可选但建议：补测试——子目录 `data/accounts/*.json` 不被迁移；`token_info.mid` 为字符串时跳过；`open(None)` 的用例先断言环境变量未设置，或用显式 key 路径避免环境敏感。

## 2. 证据

- 审查报告：`docs/work/ACC-02/review-r1.md`（P2-1 到 P2-11，含文件:行号与最小修法）。
- 现状：`migrate_plaintext` 的 `read_limited(&path)?` 会中断整轮；`dest.try_exists()` 直接 continue；`load_key` 缺文件即生成新钥；tmp 固定 `{name}.tmp` 且 `create(true).truncate(true)`。

## 3. 做什么

按上面 1-6 修；新增/修改的测试必须断言修复后的行为，不得删除原测试或改弱断言（P2-3 的旧断言按新行为改写是允许的，但要在报告里说明）。

## 4. 不许碰（白名单）

```
Cargo.lock
crates/biliup-accounts/Cargo.toml
crates/biliup-accounts/src/store.rs
crates/biliup-accounts/src/lib.rs
crates/biliup-accounts/tests/store.rs
crates/biliup-accounts/tests/migrate.rs
crates/biliup-accounts/tests/key_env.rs
```

严禁改 `crypto.rs` 的格式/AAD、`crates/biliup/**`、`crates/biliup-cli/**`、`crates/biliup-relay/**`、`app/**`、`docs/**`；不读真实凭据。

## 5. 约束

- 零新增第三方包；不删任何用户文件；测试全部合成 JSON。
- 冻结验收命令（与 ACC-02 相同，160 字节，SHA256=`f0c74e73ee64c582e96a97c2f7dbed8be8650829859d02ee885bd3cf28537b73`）：
```
cargo test --locked -p biliup-accounts && cargo check --locked -p biliup-accounts --all-targets && test "$(rg -c '^name = "biliup-accounts"$' Cargo.lock)" = "1"
```
- 提交署名 noreply；`git status --porcelain` 为空；不 push master。

## 6. 验收标准

1. 冻结命令 exit=0；测试数 ≥ 8（原 6 + 新增至少 2），0 failed / 0 ignored。
2. 新增断言覆盖：读取失败跳过、dest 已存在且明文残留的处理、缺密钥且已有密文报错、同 mid 连续保存。
3. `git diff --name-only 8f944a7..HEAD` 全部命中白名单。
4. 报告含 HEAD/BASE/tree/diff 统计、完整测试输出、退出码、逐条 P2 对照。
