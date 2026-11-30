# ACC-03-r2 建造者任务书：修加密降级 P2

- 任务号：ACC-03-r2
- 基准：`79cc36e696cff7b1e7ccf2ab46afadba4b39274c`（ACC-03 r1）
- 分支：`task/acc/ACC-03-r2`
- 执行机：<TEST_HOST>（`export PATH="$HOME/.cargo/bin:$PATH"`）

## 1. 目标

修 4 条与加密语义相关的 P2，重点是 **P2-1：密文不得静默降级成明文**。

1. **P2-1**：`write_login_info_unlocked` 的加密判断从“只看 .enc 后缀”改为“后缀是 enc **或** 现有目标文件开头是 `BUPACC1`”。这样密文即使被改名/拷贝成普通 `.json`，刷新写回仍保持加密。新增测试：把密文文件改名成 `x.json`，调用 `save_login_info` 写回，断言文件头仍是 `BUPACC1`。
2. **P2-2**：解密后的明文用 `zeroize::Zeroizing` 包裹（`Cipher::open` 返回 `Zeroizing<Vec<u8>>` 或在 `read_login_info` 内包裹），到期自动清零；不要给 `biliup` 新增直接依赖，可通过 `biliup-accounts` 的类型别名/re-export。
3. **P2-4**：`is_ciphertext` 认 `BUPACC` 前缀（含未来版本），未知版本在 `open` 报“密钥不匹配或加密数据已损坏”，不要落到 JSON 语法错。
4. **P2-5**：rename 成功后对父目录 `sync_all`（unix），与 `biliup-accounts` 的 `sync_parent` 一致。

**不修 P2-3**（repositories.rs 在 ACC-04 处理）。

## 2. 证据

- 审查报告：`docs/work/ACC-03/review-r1.md`（P2-1/2/4/5 含文件:行号）。
- 现状：`credential.rs` 写盘按 `is_encrypted_path`；`Cipher::open` 返回 `Vec<u8>`；`is_ciphertext` 只比 7 字节；`write_bytes_unlocked` 未 fsync 父目录。

## 3. 做什么

按上面 1-4 修；新增/修改测试必须真实落盘，不删除既有测试、不改弱断言。加密格式、AAD、magic、密钥派生不变。

## 4. 白名单

```
Cargo.lock
crates/biliup-accounts/src/crypto.rs
crates/biliup-accounts/src/lib.rs
crates/biliup-accounts/src/store.rs
crates/biliup-accounts/tests/store.rs
crates/biliup-accounts/tests/key_env.rs
crates/biliup/src/uploader/credential.rs
```

严禁改 `crates/biliup/Cargo.toml`（不新增依赖）、`crates/biliup-cli/**`、`crates/biliup-relay/**`、`app/**`、`docs/**`；不读真实凭据。

## 5. 约束

- 零新增第三方包；`Cargo.lock` 不应变化（zeroize 已是依赖）。
- 冻结命令（96 字节，SHA256=`e79963904f2b5badd045c8a9b34fb97a16a876376b71a5bcfc7a5f1c6ad44274`）：
```
cargo test --locked -p biliup-accounts -p biliup && cargo check --locked -p biliup --all-targets
```
- 提交署名 noreply；`git status --porcelain` 为空。

## 6. 验收标准

1. 冻结命令 exit=0；既有 10 + 新增测试全绿、0 ignored（基线 5 ignored 除外）。
2. 新增测试覆盖：密文改名后写回仍加密；`BUPACC2` 被识别为密文并报损坏；解密明文使用 Zeroizing；父目录 fsync（可用代码静态+测试）。
3. `git diff --name-only 79cc36e..HEAD` 全部命中白名单。
4. 报告含 HEAD/BASE/tree/diff、完整测试输出、退出码、逐条 P2 对照。
