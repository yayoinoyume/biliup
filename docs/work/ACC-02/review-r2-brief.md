# ACC-02-r2 审查任务书

- 审查对象：`f1655d055e4135a9708fd7c37f86b7cbe154256a`（`task/acc/ACC-02-r2`）
- BASE：`8f944a7523f2de9c9b954ca6d6b3d8a2bdc71e11`
- tree：`eeae7e7e6eded895bf7e25bc129e1a61d2150342`
- diff SHA256：`4cfa2bf9f3e14cb2b61120d4adb73dc9421a78cca00e339232ac88f53231acee`
- 上一轮：ACC-02 r1 `NO_BLOCK`，P0=0/P1=0/P2=11；本轮只修 P2-1/2/3/6/10/11。
- 目标：只读审查修复是否真实、是否引入回归；输出 `VERDICT: BLOCK` 或 `NO_BLOCK`。不判 PASS、不改代码、不跑最终验收。

## 白名单（7 文件）

```
Cargo.lock
crates/biliup-accounts/Cargo.toml
crates/biliup-accounts/src/lib.rs
crates/biliup-accounts/src/store.rs
crates/biliup-accounts/tests/key_env.rs
crates/biliup-accounts/tests/migrate.rs
crates/biliup-accounts/tests/store.rs
```

## 重点

1. P2-1：读失败/超大是否真的 continue，不吞掉其他文件；测试是否真构造 >8MiB 或不可读。
2. P2-2：dest 已存在且明文仍在时，是否移到备份、密文优先不变；是否可能覆盖备份同名文件。
3. P2-3：缺 key + 有密文才报 `MissingKey`；空库仍生成；旧测试改写是否变弱。
4. P2-6：tmp 随机后缀 + `create_new`；同 mid 两次保存后目录只剩 `.json.enc`；失败清理。
5. P2-10：子目录不迁移、字符串 mid 跳过、env 未设断言是否真实。
6. P2-11：删 serde 依赖后 `Cargo.lock` 只删一条边，无新包。
7. 回归：`crypto.rs` 未改（格式/AAD 不变）；白名单外零改动；工作树空；署名 noreply；`git diff --check` 干净。
8. 未处理的 P2-9、`MigratedAccount` 语义、`MissingKey` kind：是否可接受，是否有 P0/P1。

## 输出

`VERDICT: ...` + P0/P1/P2 + `文件:行号` + 最小修法；明确白名单、锁文件、测试计数（10）是否与自述一致。