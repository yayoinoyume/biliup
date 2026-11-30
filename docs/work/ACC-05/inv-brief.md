# ACC-05 只读调查：relay 转播配置选账号

- 任务号：ACC-05（调查）
- 基准：feat/relay-integration @ a71032861cdf0be132187b3d02497890a5e60b9c
- 只读：不写文件、不改代码、不读真实凭据；结论带 文件:行号；未知标 UNKNOWN。

## 必须回答

### A. relay 配置与凭据
1. crates/biliup-relay/src/config.rs 的 BiliLive 结构、credentials 字段（serde skip？）、load_credentials、save_config_inner、config_source_keys。
2. credentials 在 relay 内的所有消费点（plugins/bilibili.rs、runtime、settings）。
3. RelayInitConfig 字段、RelayService::start、serve_on 注入时机；relay 启动与 biliup-cli 账号迁移/登记的先后。
4. cookies.json 加密文档的写入/读取与 fallback。

### B. API 与前端
5. /v1/relay/config 的读/写字段清单（config_form_values）；account/credentials 相关字段是否已存在。
6. app/(app)/relay/settings 的 BiliAccountPanel 对应 API 与交互；有没有账号下拉。
7. 模板/转播设置保存时的 expected/secret_revision 语义，新增 account_id 会不会触发 400。

### C. 账号提供者
8. credential_bridge 的 RelayBiliAccountSource / BiliupCookieFile 现状；能否在 relay 内定义 AccountProvider trait 并由 biliup-cli 注入。
9. biliup-cli 侧如何实现 provider：configuration 表 + load_login_info；哪些函数可复用。
10. relay 是否可以直接读 data/data.sqlite3？初始化顺序/锁/循环依赖风险。

### D. 测试与门禁
11. relay 配置测试、relay_foundation、cargo test -p biliup-relay / -p biliup-cli 的相关测试名。
12. 前端 npm build 是否受影响（本任务可能不改前端）。
13. 新旧兼容：account_id 为空时 fallback 到 cookies.json；旧配置反序列化是否报错。

## 输出
A-D 分节，每条 文件:行号 + 一句话；结尾风险清单（≤10）。不提方案、不写任务拆分、不改文件。