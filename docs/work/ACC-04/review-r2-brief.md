# ACC-04-r2 审查任务书

- 审查对象：a71032861cdf0be132187b3d02497890a5e60b9c
- BASE：482beee0350a1cc8797d066b207abf7ee593b518
- tree：3688491b25ac5e77e1d866409cbc261e8ca55ab6
- diff SHA256：b7ef053d7bfb61cf3bfda41aac0a2157d01a39473f17952775c512c0a07a2b09
- 白名单（6 文件）：crates/biliup-cli/src/lib.rs、crates/biliup-cli/src/server/infrastructure/repositories.rs、crates/biliup-cli/src/server/fleet/accounts.rs、crates/biliup-cli/src/server/fleet/ha/member.rs、crates/biliup/src/uploader/credential.rs、crates/biliup-cli/tests/account_migration.rs。
- 目标：只读审查；输出 BLOCK/NO_BLOCK。不判 PASS、不改代码、不跑最终验收。

## 重点

1. P1-1：Fleet/HA 是否先读字节再判 is_ciphertext 再 UTF-8；warn 是否可达、去重；测试是否用真实二进制密文（非 ASCII 假密文），断言账号不被静默丢。
2. P1-2：迁移是否逐文件 save -> 单事务 repoint -> commit 成功后才 rename；失败是否保留明文可重试；部分失败测试是否断言第一账号两表已指向密文、第二明文仍在、DB 无失效路径；收敛测试。
3. P2-1：server_root 参数、相对/绝对登记、UPDATE OR REPLACE 合并测试；configuration 只剩 1 行、模板同一字符串。
4. P2-2：迁移不读 env、显式 key_path；lib.rs 只设一次；测试串行/锁。
5. P2-3：四类错误文案可区分且不含秘密/路径/token。
6. P2-4：pub 的 #[doc(hidden)] 与说明。
7. 回归：6 文件白名单；锁文件未变；1248 passed 口径；既有 flaky relay_foundation 是否与本次 diff 无关（检查 diff 是否碰 relay）。
8. 风险：server_root=None 未测；CLI 直连密文；Fleet/HA 不同步；真实迁移未跑。判断是否 P0/P1/P2。

## 输出

VERDICT + P0/P1/P2 + 文件:行号 + 最小修法；明确白名单、锁文件、测试计数是否一致。