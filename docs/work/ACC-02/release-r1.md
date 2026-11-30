# ACC-02 放行报告（r1）

- 判定：**PASS**
- SHA：`8f944a7523f2de9c9b954ca6d6b3d8a2bdc71e11`
- BASE：`3feace0996f5a3b633aef435e86bfeec0147d1f9`
- tree：`e11e86b10c80f0b8b698a2e249f3a5b9f3be0345`
- diff SHA256：`67d082b3b46b4cef8aa41b3e43ed39c58f59d071c8fc70aa30c451f179e1f740`
- 冻结命令 SHA256：`f0c74e73ee64c582e96a97c2f7dbed8be8650829859d02ee885bd3cf28537b73`（160 字节）
- 环境：<TEST_HOST> / Linux 7.2.11 / rustc 1.99.1 / cargo 1.99.1 / ripgrep 14.1.1
- 命令：`cargo test --locked -p biliup-accounts && cargo check --locked -p biliup-accounts --all-targets && test "$(rg -c '^name = "biliup-accounts"$' Cargo.lock)" = "1"`
- 结果：exit=0，9.4 秒；6 个测试全绿、0 failed / 0 ignored；`cargo check --all-targets` 通过。
- 锚点：HEAD/tree/diff 指纹/9 文件白名单/工作树空/署名/ring=1/native-tls=0/openssl-sys=0/远端三分支 全部一致。
- 放行者会话：`<SESSION_ID>`（已归档）。
- 说明：PASS 只绑定该 SHA 与冻结命令；任一变化需重跑。
