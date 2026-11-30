# ACC-04 审查任务书

- 审查对象：482beee0350a1cc8797d066b207abf7ee593b518
- BASE：924b4ef87bd5f0b53892b21e949ec4bd9877f34f
- tree：4ff1661e3511bd9a0fba31951981f2862f30113c
- diff SHA256：e75c92ac970932d984e8422c9f731a258a05acd9e9943bf237f88f65d3335180
- 白名单（9 文件）：Cargo.lock、crates/biliup-cli/Cargo.toml、crates/biliup-cli/src/lib.rs、crates/biliup-cli/src/server/api/endpoints.rs、crates/biliup-cli/src/server/infrastructure/repositories.rs、crates/biliup-cli/src/server/fleet/accounts.rs、crates/biliup-cli/src/server/fleet/ha/member.rs、crates/biliup/src/uploader/credential.rs、crates/biliup-cli/tests/account_migration.rs。
- 目标：只读审查；输出 BLOCK/NO_BLOCK。不判 PASS、不改代码、不跑最终验收。

## 重点

1. 迁移函数：是否在 register_bilibili_cookie 前调用、失败只 warn；是否同一事务更新 configuration 与 uploadstreamers.user_cookie；是否只扫 data/ 顶层；是否只移动不删；幂等；非账号 JSON 不动。
2. UPDATE OR REPLACE：唯一索引冲突时合并同文件登记，是否会误删其他行/覆盖不相关账号；是否有测试。
3. 路径规范化：绝对/相对两种写法是否都能匹配；两张表写入是否同一字符串（前端等值匹配）。
4. 登录保存：data/accounts/{mid}.json.enc、0700、密文、返回路径；前端调用链是否仍成立。
5. 注册校验：load_login_info 是否支持密文；错误是否不泄露。
6. Fleet/HA：遇密文是否明确 warn（去重）、不静默、不把密文当 content 发；未做加密同步是否明确。
7. 测试真实性：account_migration 2 个用例是否真断言两张表/备份/magic/幂等；新增 e2e 用例是否真落盘；1245 passed/11 ignored 是否全量口径。
8. 白名单 9 文件；锁文件只新增 1 条依赖边；工作树空；署名 noreply。
9. 环境：target 指向 /data、字体下载均未提交；是否影响仓库/测试可复现。
10. 风险：pub 暴露、OR REPLACE 语义、真实迁移未跑、相对路径未覆盖、CLI 直连密文需手工 key。判断是否 P0/P1/P2。

## 输出

VERDICT + P0/P1/P2 + 文件:行号 + 最小修法；明确白名单、锁文件、测试计数是否一致。
