# ACC-02 放行任务书（r1）

- 任务号：ACC-02
- 目标提交：`8f944a7523f2de9c9b954ca6d6b3d8a2bdc71e11`
- BASE：`3feace0996f5a3b633aef435e86bfeec0147d1f9`
- tree：`e11e86b10c80f0b8b698a2e249f3a5b9f3be0345`
- diff SHA256：`67d082b3b46b4cef8aa41b3e43ed39c58f59d071c8fc70aa30c451f179e1f740`
- 审查结论：`NO_BLOCK`（P0=0、P1=0、P2=11；报告见 `docs/work/ACC-02/review-r1.md`，仅供参考，不替代你的判定）
- 你的职责：在干净 detached HEAD 上原样跑冻结命令，输出 PASS/FAIL/INCONCLUSIVE；不改代码、不修问题、不审业务语义。

## 环境

- <TEST_HOST>，先 `export PATH="$HOME/.cargo/bin:$PATH"`（rustc/cargo 1.99.1）。
- 新 worktree 中执行：`git fetch origin && git checkout --detach 8f944a7523f2de9c9b954ca6d6b3d8a2bdc71e11`。

## 冻结验收命令

正文 160 字节，SHA256=`f0c74e73ee64c582e96a97c2f7dbed8be8650829859d02ee885bd3cf28537b73`（无尾换行）：

```
cargo test --locked -p biliup-accounts && cargo check --locked -p biliup-accounts --all-targets && test "$(rg -c '^name = "biliup-accounts"$' Cargo.lock)" = "1"
```

必须原样执行（不要改写引号）；外层可加 `timeout 1800`。

## 验收前锚点（逐项记录）

1. `git rev-parse HEAD` = `8f944a7…`；`git rev-parse HEAD^{tree}` = `e11e86b…`。
2. `git diff 3feace0..HEAD | sha256sum` = `67d082b3…f740`。
3. `git diff --name-only 3feace0..HEAD` 恰好 9 个文件：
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
4. `git status --porcelain` 为空；`git diff --check` exit 0；作者/提交者为 `111715843+yayoinoyume@users.noreply.github.com`。
5. `rg -c '^name = "ring"$' Cargo.lock` = 1；`rg -c '^name = "(native-tls|openssl-sys)"$' Cargo.lock` 无匹配（exit 1 视为 0）。
6. 远端：`origin/task/acc/ACC-02 = 8f944a7`、`origin/feat/relay-integration = 3feace0`、`origin/master = 98370ec`。

## 判定与输出

- `VERDICT: PASS` 仅当冻结命令 exit=0、6 个测试全绿/0 ignored、上述锚点全部一致。
- 否则 `VERDICT: FAIL` 或 `INCONCLUSIVE`，附具体失败段与原始输出。
- 输出一行 JSONL：
`{"task_id":"ACC-02","round":"r1","verdict":"PASS|FAIL|INCONCLUSIVE","sha":"8f944a7…","base":"3feace0…","tree":"e11e86b…","diff_sha256":"67d082b3…","fe_cmd_sha256":"f0c74e73…","exit":0,"tests":6,"at":"<ISO>"}`
- 报告含：环境版本、每条命令原始输出、退出码、耗时、锚点表。
- 不改任何文件、不提交、不 push、不修 P2。