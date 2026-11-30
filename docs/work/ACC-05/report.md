# ACC-05 建造者报告

- 分支：task/acc/ACC-05
- BASE：a71032861cdf0be132187b3d02497890a5e60b9c
- HEAD：0ea71d162a1e923b9d5f06eae08a0645154d7570
- tree：db1ec065b377ef2aea70f7c0604133598652c745
- diff SHA256：d445cd695da5efeb225cce5d18d4c44b0cb8f7d53a0f225c234fcec4adfc750a
- 改动：14 文件 +536/-5（5 个为白名单更正后批准）

## 实现

- biliup-accounts：AccountMeta + AccountProvider{list,resolve}。
- relay：BiliLive.account_id（serde default）、RelayInitConfig.account_provider、RwLock 槽位、load_credentials(account_id) provider 优先+fallback、config_json_with_defaults、config_form_values、GET/POST account_id（顶层、null 清空）。
- biliup-cli：SqliteAccountProvider（configuration + load_login_info，BTreeMap 快照）、启动顺序迁移→登记→构造→relay.start、登录/登记后刷新、坏文件 warn 跳过。
- 测试：relay 4、webui 2、cli 2 新增；现有不删不弱化。

## 测试

冻结命令 exit=0，790s：biliup-cli --lib 1248 passed/11 ignored；biliup-relay 757 passed；relay_foundation 5；account_migration 3；account_provider 2；workspace check 通过。

## 既有 flake

sessions::detail_and_media_agree... 与 relay_read_endpoints_answer_412... 单跑 3 次各 1 挂，与本次 diff 无关；同一二进制 2/3 通过。

## 未验证

真实扫码/外呼；已配置态全字段快照；前端（ACC-06）；/data 空间与字体为环境改动。
