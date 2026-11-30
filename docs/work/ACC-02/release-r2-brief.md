# ACC-02-r2 放行任务书

- 目标提交：`f1655d055e4135a9708fd7c37f86b7cbe154256a`
- BASE：`8f944a7523f2de9c9b954ca6d6b3d8a2bdc71e11`
- tree：`eeae7e7e6eded895bf7e25bc129e1a61d2150342`
- diff SHA256：`4cfa2bf9f3e14cb2b61120d4adb73dc9421a78cca00e339232ac88f53231acee`
- 审查结论：`NO_BLOCK`（P0=0/P1=0/P2=8，报告仅供参考）
- 职责：干净 detached HEAD 原样跑冻结命令，输出 PASS/FAIL/INCONCLUSIVE；不改代码、不修 P2。

## 环境

<TEST_HOST>；先 `export PATH="$HOME/.cargo/bin:$PATH"`；`git fetch origin && git checkout --detach f1655d055e4135a9708fd7c37f86b7cbe154256a`。

## 冻结命令（160 字节，SHA256=`f0c74e73ee64c582e96a97c2f7dbed8be8650829859d02ee885bd3cf28537b73`）

```
cargo test --locked -p biliup-accounts && cargo check --locked -p biliup-accounts --all-targets && test "$(rg -c '^name = "biliup-accounts"$' Cargo.lock)" = "1"
```

外层可加 `timeout 1800`；不要改写正文。

## 锚点

1. HEAD=f1655d0…；tree=eeae7e7e…；diff(8f944a7..HEAD)=4cfa2bf9…。
2. `git diff --name-only 8f944a7..HEAD` 恰好 7 文件：`Cargo.lock`、`crates/biliup-accounts/{Cargo.toml,src/lib.rs,src/store.rs,tests/key_env.rs,tests/migrate.rs,tests/store.rs}`。
3. 工作树空；`git diff --check` exit 0；署名 noreply。
4. `ring`=1；`native-tls|openssl-sys` 无匹配；`biliup-accounts` 锁条目=1。
5. 远端 `origin/task/acc/ACC-02-r2 = f1655d0`、`origin/feat/relay-integration = 3feace0`、`origin/master = 98370ec`。

## 判定

- PASS 仅当冻结命令 exit=0、10 个测试全绿/0 ignored、锚点全一致。
- 输出 verdict JSONL：
`{"task_id":"ACC-02","round":"r2","verdict":"PASS","sha":"f1655d0…","base":"8f944a7…","tree":"eeae7e7…","diff_sha256":"4cfa2bf9…","fe_cmd_sha256":"f0c74e73…","exit":0,"tests":10,"at":"<ISO>"}`
- 报告含环境、命令原始输出、退出码、耗时、锚点表。