# ADR 0001：统一 B 站账号中心

- 状态：已接受（用户 2026-11-25 批准：单用户、多账号、凭据加密只存一份）
- 基准：`feat/relay-integration` @ `3feace0996f5a3b633aef435e86bfeec0147d1f9`

## 决策

1. **账号索引继续用 biliup 主库的 `configuration` 表**：`key='bilibili-cookies'`，`id` 即账号 ID；`value` 存加密凭据文件路径。现有的 `account:<id>`、模板账号下拉、`uploadstreamers.user_cookie` 全部保持不变。
2. **凭据只存一份加密文件**：`data/accounts/{mid}.json.enc`，格式 `BUPACC1` + 12 字节 nonce + AES-256-GCM 密文，AAD=`biliup-accounts/v1`。
3. **密钥独立**：`data/accounts.key`（0600，64 位 hex），可用 `BILIUP_ACCOUNT_KEY_FILE` 覆盖；Docker 需持久化 `data/`。
4. **新 crate `biliup-accounts`** 只负责加密文件读写、密钥、明文迁移；不依赖 biliup/relay，不碰数据库。
5. **迁移不删明文**：旧 `data/*.json` 加密后移动到 `data/.backups/accounts-migration-<ts>/`；是否删除由用户确认。
6. **relay 通过 `AccountProvider` 读取账号**，配置里存 `account_id`；保留旧 `cookies.json` 作为 fallback。

## 理由

- 复用 biliup 已有的账号 ID、列表 API、模板选择器和脱敏逻辑，改动面最小。
- 不把账号中心塞进 relay 的单 worker、单实例文件锁存储，避免 biliup 请求期阻塞和初始化顺序问题。
- 加密算法与 relay 现有存储一致（ring AES-256-GCM），便于审查。

## 后果

- 换账号要在账号中心统一管理；转播/投稿/切片只存引用。
- 密钥丢失则凭据不可解，必须备份 `data/accounts.key`。
- 明文迁移后暂时保留在 `.backups`，确认后再删。
