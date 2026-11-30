# ACC-05-r2 审查任务书

- 审查对象：4529a28b37bc569e12300c02a702cbd8ac67c630
- BASE：0ea71d162a1e923b9d5f06eae08a0645154d7570
- tree：c848558768b5835cd45b3cb853e7eaf65f79df85
- diff SHA256：bf8e069b6011b4f75d78cfdbf1ca0f589287e28ef0bf0922124ff1db3a46fcaf
- r2 改动 9 文件；累计 vs a710328 为 14 文件（批准后的白名单）。
- 目标：只读审查 r2；输出 BLOCK/NO_BLOCK。不判 PASS、不改代码、不跑最终验收。

## 重点

1. P1-1：accounts_changed() 是否在 CONFIG_PUBLICATION_LOCK 下 revision++/清缓存；cli refresh 后调用；删除账号成功后调用；测试是否真断言缓存失效并回退。
2. P1-2：account_mid serde(default)、保存时从 provider 文档写 mid、清空时清空；load 时比对 mid，不一致 warn（只记 id/mid，不含凭据）并回退；行号复用测试是否真模拟同 id 不同 mid。
3. P2-1：provider 缺失/账号不存在两条分支是否 warn。
4. P2-2：测试锁是否共用且无死锁；start 与 config/history 测试是否都加锁。
5. P2-3：login_by_qrcode 空刷新是否删除；登记/删除两处刷新是否保留。
6. P2-4：update_config 真处理器测试是否覆盖保存 account_id/account_mid、删除后回退、null 清空；760/1248/5/3/2 计数。
7. 裁决确认：account_mid 缺失保守回退；accounts_changed 不重启推流；account_mid 不进 UpdateConfigRequest。判断是否可接受。
8. 白名单累计 14 文件；Cargo.lock 只新增 1 条依赖边；工作树空；署名 noreply。
9. 风险：无 relay 进程保存时 account_mid=None 会永不生效（无测试）；换账号不重连推流；真实扫码/外呼未跑。
10. 既有 flake 本次未触发；审查者需确认与 diff 无关。

## 输出

VERDICT + P0/P1/P2 + 文件:行号 + 最小修法；明确白名单、锁文件、测试计数是否一致。