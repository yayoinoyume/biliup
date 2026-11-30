# ACC-02 审查任务书（r1）

- 任务号：ACC-02
- 审查对象：`task/acc/ACC-02` @ `8f944a7523f2de9c9b954ca6d6b3d8a2bdc71e11`
- BASE：`3feace0996f5a3b633aef435e86bfeec0147d1f9`
- tree：`e11e86b10c80f0b8b698a2e249f3a5b9f3be0345`
- diff 全文 SHA256：`67d082b3b46b4cef8aa41b3e43ed39c58f59d071c8fc70aa30c451f179e1f740`
- 远端已核对：`origin/task/acc/ACC-02 = 8f944a7…`，`origin/feat/relay-integration = 3feace0…`，`origin/master = 98370ec…`。
- 目标：只读审查，输出 P0/P1/P2 与 `VERDICT: BLOCK` 或 `VERDICT: NO_BLOCK`。**你不判 PASS**，不改代码，不跑最终验收。

## 1. 改动白名单（9 文件）

```
Cargo.toml
Cargo.lock
crates/biliup-accounts/Cargo.toml
crates/biliup-accounts/src/lib.rs
crates/biliup-accounts/src/crypto.rs
crates/biliup-accounts/src/store.rs
crates/biliup-accounts/tests/store.rs
crates/biliup-accounts/tests/migrate.rs
crates/biliup-accounts/tests/key_env.rs
```

## 2. 建造者自测（非最终 verdict）

- 冻结命令正文 SHA256：`f0c74e73ee64c582e96a97c2f7dbed8be8650829859d02ee885bd3cf28537b73`（160 字节）。
- 建造者在 `8f944a7` 实测 exit=0；`biliup-accounts` 6 个测试全绿、0 ignored。
- 建造者自报：零新增第三方包；`Cargo.lock` 只新增 `biliup-accounts` 条目；`ring`=1、`native-tls`/`openssl-sys`=0。

## 3. 重点审查项

### A. 加密实现
- 格式：`BUPACC1` + 12 字节 nonce + AES-256-GCM 密文；AAD 是否固定为 `biliup-accounts/v1`；tag 校验是否覆盖。
- 密钥：32 字节、64 位 hex、0600、父目录 fsync；`BILIUP_ACCOUNT_KEY_FILE` 覆盖；默认 `data/accounts.key`；长度/权限校验。
- 原子写：临时文件 + fsync + rename；失败清理；密文文件 0600；不写明文。
- 错误路径：错误密钥、篡改、截断、错误 magic、空文件是否统一报错且不 panic、不泄露明文。

### B. 迁移
- 只扫描数据目录顶层 `*.json`，不递归；解析 `token_info.mid`（数字）。
- 已有 `accounts/{mid}.json.enc` 时跳过，不覆盖。
- 成功后原文件移动到 `backup_root/accounts-migration-<epoch>/`，**不删除**。
- 无 mid / 坏 JSON 的文件留在原位，不阻塞其他文件。
- 第二次运行幂等；备份目录不重复增长。
- 检查是否有路径穿越、符号链接、目标已存在等边界处理。

### C. 测试真实性
- 6 个测试是否真的断言了上述行为，还是空跑/只断言 `is_ok`。
- 是否用合成 JSON；是否触碰真实凭据或用户目录。
- 权限断言是否只在 Unix 生效；Windows 分支是否至少能编译（静态看）。

### D. 依赖与边界
- `Cargo.lock` 是否只新增 `biliup-accounts`，无第三方新包、无版本漂移；`ring`=1、`native-tls`/`openssl-sys`=0。
- 是否修改白名单外文件；是否改 `docs/`；提交署名是否 noreply。
- `git diff --check` 是否干净；工作树是否为空。

### E. 风险与 P2
- `save` 临时文件名固定 `{name}.tmp`，同一 mid 并发写会互踩；本任务单写者是否可接受、后续接入是否需要修。
- 密钥权限只校验 `mode & 0o077`，未校验属主；换用户读同一密钥文件不报错。
- Windows 未编译；迁移时间戳是 Unix 秒，不是 ISO。
- 其他你发现的边界。

## 4. 输出格式

- 结论行：`VERDICT: BLOCK` 或 `VERDICT: NO_BLOCK`
- 按 P0 / P1 / P2 分级，每条给 `文件:行号` + 证据 + 最小修法。
- 明确写出：白名单是否全过、锁文件是否只新增一个包、冻结命令是否实际跑过（建造者自测，不是你跑）。
- 不写实现方案，不改任何文件。