# ACC-05 审查任务书

- 审查对象：0ea71d162a1e923b9d5f06eae08a0645154d7570
- BASE：a71032861cdf0be132187b3d02497890a5e60b9c
- tree：db1ec065b377ef2aea70f7c0604133598652c745
- diff SHA256：d445cd695da5efeb225cce5d18d4c44b0cb8f7d53a0f225c234fcec4adfc750a
- 白名单：14 文件（原 10 + 编排者批准的 5 个，见 docs/work/ACC-05/brief.md 末尾更正）。
- 目标：只读审查；输出 BLOCK/NO_BLOCK。不判 PASS、不改代码、不跑最终验收。

## 重点

1. AccountProvider trait 与 resolve：返回 LoginInfo 形状 JSON，不打印/落盘；list 的 name 暂 None 是否可接受。
2. BiliLive.account_id：serde(default)、旧 config 无字段可读、Debug 只出 id；config_json_with_defaults 补 null。
3. load_credentials：account_id 有值且 provider 命中即用；provider 缺失/账号不存在/文档残缺回退 cookies.json；回退是否 warn、是否泄露。
4. provider 槽位 RwLock<Option>：可重置、并行测试隔离；是否与 spec 的 OnceLock 冲突（编排者已批准 RwLock）。
5. config API：account_id 顶层、GET 不返回凭据、POST 接受/清空、未进 secret_revision；未进 config_form_values 的字段仍 400。
6. SqliteAccountProvider：configuration 查询、load_login_info、坏文件/错密钥 warn 跳过；启动顺序迁移→登记→provider→relay.start；登录/登记后刷新。
7. 测试真实性：relay 4 + webui 2 + cli 2 是否真断言；1248/757/5/3/2 计数；既有 flakes 是否与 diff 无关。
8. 白名单 14 文件；锁文件是否只新增必要依赖；工作树空；署名 noreply。
9. 风险：真实扫码/外呼未跑；已配置态全字段快照未比；name 暂 None；/data 空间与字体环境未提交。判断 P0/P1/P2。

## 输出

VERDICT + P0/P1/P2 + 文件:行号 + 最小修法；明确白名单、锁文件、测试计数是否一致。