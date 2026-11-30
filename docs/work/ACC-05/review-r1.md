# ACC-05 审查报告（r1）

VERDICT: BLOCK（P0=0、P1=2、P2=4）

## P1-1 账号变化不失效 relay 配置缓存；删除账号不回收凭据
- biliup-cli/src/lib.rs:632-636 的刷新只 provider.reload。
- relay config.rs:61-71 缓存键只有 config/channels 三个文档，provider 不在其中；config.rs:1020-1027 命中缓存直接返回旧 Config（含旧 credentials）。
- endpoints.rs:1079-1091 删除账号后完全不刷新。
- 后果：同 mid 重新扫码后 relay 继续用旧 SESSDATA；删除已选账号后凭据仍可用，直到重启/配置保存。
- 修法：relay 暴露 accounts_changed()（revision++ + invalidate_config_cache）；refresh_relay_accounts 调用它；删除成功后也刷新。

## P1-2 account_id 存 configuration 行号，SQLite 行号复用会静默换号
- configuration.id 是 INTEGER PRIMARY KEY 无 AUTOINCREMENT，删行后新行会复用 id（审查者内存库复现）。
- relay 按 id 取文档，没有 mid 校验；原 account_id=3 会绑到新账号。
- 修法：BiliLive 增加 account_mid: Option<u64>（serde default），保存时写入；加载时比对文档 mid，不一致 warn(id/mid，不含凭据)+回退。

## P2
- P2-1 Some(id) 但 provider 缺失/账号不存在时完全静默，应 warn（只记 id）。
- P2-2 provider 全局槽位测试隔离不完整，start 与 config 测试共用锁。
- P2-3 login_by_qrcode 的 refresh_relay_accounts 是空调用（登记在 POST /v1/users），删掉或改顺序。
- P2-4 测试计数与覆盖口径：diff 新增 7 个（relay 3 + webui 2 + cli 2），任务书写 relay 4；缺 update_config 真处理器/刷新/删除后重载测试；无 verify 原始日志。

白名单 14 文件数量一致；Cargo.lock 只新增 1 条 relay→biliup-accounts 依赖边；HEAD/tree/diff 无漂移。
