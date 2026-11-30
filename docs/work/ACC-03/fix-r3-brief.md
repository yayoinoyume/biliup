# ACC-03-r3 建造者任务书：修 fail-open 与小项

- 任务号：ACC-03-r3
- 基准：`aa48d558d296e8f4350e009b1f8a7b30464c4c92`
- 分支：`task/acc/ACC-03-r3`
- 执行机：<TEST_HOST>

## 裁定

- P2-1：任务书“公开签名零改动”指 `biliup` 侧 `save_login_info/renew_login_info_file/login_by_cookies`；`biliup-accounts` 的 `Cipher::open` 返回 `Zeroizing` 及 re-export 是本任务明确要求，**允许**，不改回。

## 修

1. **P2-2（重点）** `is_encrypted_target` 改为 `io::Result<bool>`：`NotFound` → `Ok(false)`；其他读错误上抛，调用处 `?`。禁止读错误 fail-open 当明文。
2. **P2-3** 父目录 fsync 改为尽力而为：parent 为空跳过；`File::open(parent).and_then(sync_all)` 失败不把已完成的 rename 报成写失败。
3. **P2-4** 写回侧 `serde_json::to_vec_pretty` 的结果用 `Zeroizing` 包裹。
4. **P2-5** 改名写回测试的文件集合断言改为精确集合（照抄 store.rs 的写法）。
5. **P2-6** 新测试用显式 key 路径，不依赖 `BILIUP_ACCOUNT_KEY_FILE` 未设置。

## 白名单

```
crates/biliup-accounts/src/crypto.rs
crates/biliup-accounts/src/lib.rs
crates/biliup-accounts/tests/store.rs
crates/biliup/src/uploader/credential.rs
```

不放 `Cargo.lock`（不应变化）；严禁改 biliup-cli/relay/app/docs。

## 验收

冻结命令（96 字节，SHA256=`e79963904f2b5badd045c8a9b34fb97a16a876376b71a5bcfc7a5f1c6ad44274`）：
```
cargo test --locked -p biliup-accounts -p biliup && cargo check --locked -p biliup --all-targets
```
要求 exit=0；测试计数与 r2 一致或更多；新增断言覆盖 P2-2 的“读错误上抛”（可用目录/权限构造，若不可稳定构造则写单元级辅助并说明）。
报告含 HEAD/BASE/tree/diff、完整输出、退出码、逐条对照。