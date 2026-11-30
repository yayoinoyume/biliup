# ACC-04 审查报告（r1）

VERDICT: BLOCK（P0=0、P1=2、P2=6）

## P1-1 Fleet/HA 密文警告永远不触发，账号静默消失
- biliup-accounts/src/crypto.rs:149-156：seal 输出是 BUPACC1 + 12 字节 nonce + 二进制 AEAD 密文。
- fleet/accounts.rs:81 先 read_to_string；真实密文非 UTF-8 → :82 continue；:85 is_ciphertext 不可达，warn 永不执行。
- ha/member.rs:160-170 同因。
- 现有测试 accounts.rs:147-148 用 ASCII 假密文，掩盖问题。
- 修法：先 tokio::fs::read 字节，判 is_ciphertext，再 String::from_utf8；测试用真实二进制密文。

## P1-2 迁移文件移动与 DB 事务不一致
- 先 migrate_plaintext 把明文 rename 到备份，再开事务更新两张表。
- 若 tx.commit 失败/进程崩溃，明文已不在 data/ 顶层；下次 plaintext_accounts 扫不到，configuration/uploadstreamers 永远指向不存在的旧路径。
- 修法：逐文件 save → 单事务 repoint 该 mid → rename 到备份；失败保留明文可重试；补部分失败测试。

## P2
- P2-1 UPDATE OR REPLACE 与相对路径无测试。
- P2-2 迁移函数用 unsafe set_var，测试并行无锁。
- P2-3 注册失败统一“无效凭据”，MissingKey/权限错误不可区分。
- P2-4 pub 暴露扩大。
- P2-5 文档缺 accounts.key 备份/新路径/Fleet/HA 限制。
- P2-6 无 verify 原始日志，1245/11 口径未核。

白名单 9/9、锁文件 1 条边、署名、工作树、迁移调用位置均正确；登录 .enc、注册密文、测试落盘均满足。
