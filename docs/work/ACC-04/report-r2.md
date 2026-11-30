# ACC-04-r2 建造者报告

- 分支：task/acc/ACC-04-r2
- BASE：482beee0350a1cc8797d066b207abf7ee593b518
- HEAD：a71032861cdf0be132187b3d02497890a5e60b9c
- tree：3688491b25ac5e77e1d866409cbc261e8ca55ab6
- diff SHA256：b7ef053d7bfb61cf3bfda41aac0a2157d01a39473f17952775c512c0a07a2b09
- 改动：6 文件，全白名单

## 修复

- P1-1：Fleet/HA 先 tokio::fs::read 字节，判 is_ciphertext，再 UTF-8；测试用真实二进制密文。
- P1-2：逐账号 save -> 单事务 repoint -> commit 成功后才 rename 明文进备份；失败保留明文可重试；补部分失败测试（migrated=1 failed=1，收敛后 migrated=1 repointed=2）。
- P2-1：server_root 参数 + 相对登记 + OR REPLACE 测试。
- P2-2：迁移显式 key_path，不碰 env；仅 lib.rs 启动期设一次。
- P2-3：注册错误四类文案（密钥缺失/权限/解不开/无效），不含秘密。
- P2-4：pub 加 #[doc(hidden)]。

## 测试

冻结命令 exit=0，763s：biliup-cli --lib 1248 passed（r1 1245 +3）；relay_foundation 当次通过；account_migration 新增部分失败/相对路径用例；workspace check 通过。

## 既有 flake

relay_foundation 的 relay_read_endpoints_answer_412_before_the_wizard_ran 约一半概率失败，r1/基准同样存在；原因是 biliup-relay 的进程级 status 缓存，SERIAL 只保证串行不保证顺序。与本 diff 无关，根治需改 biliup-relay（白名单外）。

## 未验证

真实扫码/迁移/外呼；server_root=None 分支；CLI 直连密文；Fleet/HA UI。
