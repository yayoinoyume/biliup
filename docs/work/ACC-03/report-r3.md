# ACC-03-r3 建造者报告

- 分支：`task/acc/ACC-03-r3`
- BASE：`aa48d558d296e8f4350e009b1f8a7b30464c4c92`
- HEAD：`924b4ef87bd5f0b53892b21e949ec4bd9877f34f`
- tree：`2a3eae90fa0cb884519fd641a42996fff1982a08`
- diff SHA256：`baffde7a936ed020d6d5f6b600a5daaa20a50a6ca24b79150bc483be2464db4c`
- 改动：仅 `crates/biliup/src/uploader/credential.rs`（+80/−20）

## 修复

- P2-2：`is_encrypted_target` 返回 `io::Result<bool>`；NotFound→false，其他错误上抛。
- P2-3：父目录 fsync 尽力而为，空 parent 跳过，失败不报写失败。
- P2-4：写回序列化明文用 `Zeroizing`。
- P2-5：文件集合精确断言。
- P2-6：测试解耦环境变量。
- 变异对照：还原 fail-open → 2 条新测试 FAILED；还原 fsync → 1 条 FAILED；改错期望集合 → FAILED。

## 测试

冻结命令 exit=0：biliup lib 252 passed / 5 ignored（+3）；biliup-accounts 12；0 warning。

## 未验证

- P2-4 无运行时断言（代码阅读确认）。
- 空 parent 分支未单测（生产调用都先 normalize）。
- rustfmt 3 处 r2 遗留差异未动（验收不含 fmt）。
