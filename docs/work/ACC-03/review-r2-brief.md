# ACC-03-r2 审查任务书

- 审查对象：`aa48d558d296e8f4350e009b1f8a7b30464c4c92`
- BASE：`79cc36e696cff7b1e7ccf2ab46afadba4b39274c`
- tree：`9cb84f5d243cf6eb2fbd62baa8df1eca9346db47`
- diff SHA256：`abbdd50e0e5cc1eb22d24b76372aa0fbc127c7d99d5fabf153d6ba7fd8dd6f1e`
- 白名单（5 文件）：`crates/biliup-accounts/src/{crypto.rs,lib.rs,store.rs}`、`crates/biliup-accounts/tests/store.rs`、`crates/biliup/src/uploader/credential.rs`。
- 目标：只读审查 r2 修复；输出 BLOCK/NO_BLOCK。不判 PASS、不改代码、不跑最终验收。

## 重点

1. P2-1：`is_encrypted_target` 是否“后缀 enc 或现存文件头 BUPACC”；密文改名成 `.json` 后 `save_login_info` 是否仍写密文；测试是否真断言文件头、无明文串、可读回、0600、无 tmp。
2. P2-2：`Cipher::open` 返回 `Zeroizing<Vec<u8>>`；`biliup` 是否未新增直接依赖；读入原始字节是否也包裹；是否有编译期类型证明测试。
3. P2-4：`is_ciphertext` 认 `BUPACC`；`BUPACC2` 是否报 Damaged 而不是 JSON 语法错；`BUPACC1` 正常解密。
4. P2-5：rename 后父目录 fsync 是否只在 unix、是否在成功替换后；是否可能对不存在父目录报错。
5. 回归：`biliup` 249 passed/5 ignored 是否基线；`biliup-accounts` 12 测试；加密格式/AAD/magic 未变；公开签名零改动。
6. 白名单 5 文件；`Cargo.lock` 无变化；工作树空；署名 noreply；`git diff --check` 干净。
7. 风险：写回侧序列化明文未 Zeroizing；`is_encrypted_target` 每写一次多读 6 字节；未来非 JSON 的 `BUPACC` 明文误判。判断是否可接受。

## 输出

`VERDICT: ...` + P0/P1/P2 + `文件:行号` + 最小修法；明确白名单、锁文件、测试计数是否一致。