# ACC-04 只读调查：biliup-cli 登录/迁移/投稿接入点

- 任务号：ACC-04（调查）
- 基准：`feat/relay-integration` @ `924b4ef87bd5f0b53892b21e949ec4bd9877f34f`
- 只读：不写文件、不改代码、不读真实凭据；结论带 `文件:行号`；未知标 UNKNOWN。

## 必须回答

### A. 启动顺序与迁移钩子
1. `crates/biliup-cli/src/lib.rs` 的 `serve_on` 初始化顺序：data 目录如何确定、端口 bind、`register_bilibili_cookie`、`relay.start`、服务注册的先后。
2. 迁移旧 `data/*.json` 应插在哪一步之前/之后；失败时是否阻断启动；如何拿到 `ConnectionPool` 做事务。
3. `data/` 的实际路径（cwd、`--data`、Tauri、Docker）；默认 `cookies.json` 在 cwd 根的 3 处引用。

### B. 登录保存
4. `endpoints.rs login_by_qrcode` 的完整链路：保存路径、返回的 `filename`、前端 `QRcode.tsx`/`UserList.tsx` 如何调用 `POST /v1/users`。
5. 如果保存路径改成 `data/accounts/{mid}.json.enc`，哪些前端/后端逻辑依赖文件名或后缀？`configuration.value` 的精确匹配点。

### C. 账号注册与表
6. `repositories.rs register_bilibili_cookie` 的校验、加锁、upsert；`configuration` 表 `bilibili-cookies` 的唯一性/索引。
7. `GET/POST/DELETE /v1/users` 的实现与权限；删除时如何备份/删除文件。
8. `uploadstreamers.user_cookie` 的所有写入/读取/精确匹配点；迁移时必须同步更新哪些行/字段。

### D. 读取与绕过点
9. `login_by_cookies` 的所有调用方；哪些读点绕过 `credential.rs`（fleet/accounts、fleet/ha/member、repositories 删除备份）。
10. 这些绕过点在加密文件下会怎样失败；最小改法应调用哪个公开函数（`credential.rs` 当前 `read_login_info` 是私有）。

### E. 测试与门禁
11. `crates/biliup-cli` 中涉及凭据/账号/模板/迁移的测试文件与测试名；合成 `LoginInfo` fixture 在哪。
12. `cargo test -p biliup-cli` 的前置（`npm ci && npm run build`）、预计耗时、是否受 `relay_foundation.rs` 影响。
13. 启动迁移能否用 `#[tokio::test]` + 临时 data 目录 + 合成 JSON 做单测；如何避免真实网络/真实凭据。

## 输出
A-E 分节，每条 `文件:行号` + 一句话；结尾风险清单（≤10）。不提方案、不写任务拆分、不改文件。