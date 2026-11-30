# ACC-04-r2 打回修复任务书

- 基准：482beee0350a1cc8797d066b207abf7ee593b518（ACC-04 r1）
- 分支：task/acc/ACC-04-r2
- 审查结论：BLOCK，P0=0、P1=2、P2=6；报告见 docs/work/ACC-04/review-r1.md（本机归档，worktree 不可见）

## 必须修

1. P1-1 Fleet/HA：两处都改为先 tokio::fs::read 读字节 → biliup_accounts::is_ciphertext 判断 → 命中 warn（去重）并 continue → 否则 String::from_utf8 再解析。测试必须用真实二进制密文（BUPACC1 + 12B nonce + 随机二进制），断言 warn/跳过可达，不能用 ASCII 假密文。
2. P1-2 迁移顺序：不要先把文件全部移走再开事务。改为逐文件：
   - AccountStore::save(mid, value) 写密文；
   - 单事务 repoint 该 mid 的 configuration 与 uploadstreamers.user_cookie；
   - commit 成功后，再把该明文 rename 到备份目录。
   任一步失败保留明文，下次可重试。补部分失败测试：双账号，第二个失败，断言第一个账号两张表已指向密文、DB 无失效路径、第二个明文仍在。
3. P2-1 补测试：同一文件绝对+相对两种登记，迁移后 configuration 只剩 1 行、模板全部同一字符串；相对路径登记也能 repoint。
4. P2-2 迁移函数接受显式 key 路径参数（AccountStore::open 已支持），不依赖全局 env；测试串行/加锁。
5. P2-3 注册失败对 MissingKey/权限错误返回可区分且不泄露秘密的用户消息。
6. P2-4 接受 pub 但加 #[doc(hidden)] 或变更说明；不要删外部测试目标。
7. P2-5 文档留到后续任务，不在本白名单。
8. P2-6 放行者复跑并给原始日志；建造者报告给完整输出。

## 白名单（同 r1 9 文件）

Cargo.lock
crates/biliup-cli/Cargo.toml
crates/biliup-cli/src/lib.rs
crates/biliup-cli/src/server/api/endpoints.rs
crates/biliup-cli/src/server/infrastructure/repositories.rs
crates/biliup-cli/src/server/fleet/accounts.rs
crates/biliup-cli/src/server/fleet/ha/member.rs
crates/biliup/src/uploader/credential.rs
crates/biliup-cli/tests/account_migration.rs

严禁改 app/、tauri-app/、crates/biliup-relay/、docs/、crates/biliup-accounts/。

## 约束

- 零新增第三方包；迁移仍只移动不删；失败不阻断启动。
- 先 npm ci && npm run build（rust-embed 需要 out/）。
- 冻结命令（同 r1，229 字节，SHA256=2348c8eeab618af21c29854c501553d2899d13da39ba9eccee46e84be42f47f6）：
npm run build && cargo test --locked -p biliup-cli --lib && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test account_migration && cargo check --locked --workspace --all-targets
- 提交署名 noreply；git status 为空；不碰 master。

## 验收

1. 冻结命令 exit=0；新增 P1-1/P1-2 测试全绿；relay_foundation 不回归。
2. 9 文件白名单；锁文件只 1 条依赖边。
3. 报告含 HEAD/BASE/tree/diff、完整输出、退出码、逐条 P1/P2 对照。