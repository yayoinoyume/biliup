# ACC-03-r3 放行任务书

- 目标提交：`924b4ef87bd5f0b53892b21e949ec4bd9877f34f`
- BASE：`aa48d558d296e8f4350e009b1f8a7b30464c4c92`
- tree：`2a3eae90fa0cb884519fd641a42996fff1982a08`
- diff SHA256：`baffde7a936ed020d6d5f6b600a5daaa20a50a6ca24b79150bc483be2464db4c`
- 审查：`NO_BLOCK`（P0=0/P1=0/P2=3，仅供参考）
- 职责：干净 detached HEAD 原样跑冻结命令，输出 PASS/FAIL/INCONCLUSIVE；不改代码、不修 P2。

## 环境

<TEST_HOST>；`export PATH="$HOME/.cargo/bin:$PATH"`；`git fetch origin && git checkout --detach 924b4ef87bd5f0b53892b21e949ec4bd9877f34f`。

## 冻结命令（96 字节，SHA256=`e79963904f2b5badd045c8a9b34fb97a16a876376b71a5bcfc7a5f1c6ad44274`）

```
cargo test --locked -p biliup-accounts -p biliup && cargo check --locked -p biliup --all-targets
```

## 锚点

1. HEAD=924b4ef…；tree=2a3eae9…；diff(aa48d55..HEAD)=baffde7a…。
2. 改动文件恰好 1 个：`crates/biliup/src/uploader/credential.rs`。
3. 工作树空；`git diff --check` exit 0；署名 noreply。
4. `Cargo.lock` 与 BASE 相同；`ring`=1；`native-tls|openssl-sys` 无匹配。
5. 远端 `origin/task/acc/ACC-03-r3=924b4ef`、`origin/feat/relay-integration=f1655d0`、`origin/master=98370ec`。
6. 测试：`biliup` lib 252 passed / 5 ignored（基线 5 个联网测试）；`biliup-accounts` 12（1+3+8）；`cargo check --all-targets` 通过。

## 判定

- PASS 仅当冻结命令 exit=0、上述计数与锚点全一致。
- 输出 verdict JSONL：
`{"task_id":"ACC-03","round":"r3","verdict":"PASS","sha":"924b4ef…","base":"aa48d55…","tree":"2a3eae9…","diff_sha256":"baffde7a…","fe_cmd_sha256":"e7996390…","exit":0,"tests":252,"at":"<ISO>"}`
- 报告含环境、原始输出、退出码、耗时、锚点表。