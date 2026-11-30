# ACC-04 建造者报告

- 分支：task/acc/ACC-04
- BASE：924b4ef87bd5f0b53892b21e949ec4bd9877f34f
- HEAD：482beee0350a1cc8797d066b207abf7ee593b518
- tree：4ff1661e3511bd9a0fba31951981f2862f30113c
- diff SHA256：e75c92ac970932d984e8422c9f731a258a05acd9e9943bf237f88f65d3335180
- 改动：9 文件 +480/-38，全白名单

## 改动

- biliup-cli 依赖 biliup-accounts。
- credential.rs 暴露 pub load_login_info。
- repositories.rs 新增 migrate_plaintext_accounts：迁移 data/*.json 到 data/accounts/{mid}.json.enc，同一事务更新 configuration 与 uploadstreamers.user_cookie；register_bilibili_cookie 支持密文校验。
- lib.rs 在登记前调用迁移，失败只 warn。
- endpoints.rs 扫码登录保存到 .enc。
- fleet/accounts.rs、ha/member.rs 遇密文 warn（去重）并跳过，不静默。
- 新增 tests/account_migration.rs。

## 测试

冻结命令 exit=0，861s：
- biliup-cli --lib：1245 passed / 11 ignored
- relay_foundation：5 passed
- account_migration：2 passed
- cargo check --workspace --all-targets：通过

## 裁决点

1. migrate_plaintext_accounts 为 pub（外部测试目标需要）。
2. UPDATE OR REPLACE 合并同文件绝对/相对两种登记。
3. 环境：根分区曾满，target 迁到 /data/biliup-acc04/target 并符号链接；按固定 SHA 下载字体。均未提交。

## 未验证

真实扫码/迁移/网络；相对路径登记；CLI 直连密文需手工 key；Fleet/HA UI 影响。
