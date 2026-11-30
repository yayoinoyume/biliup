# ACC-03 只读调查：biliup 登录/读取/迁移接入点

- 任务号：ACC-03（调查）
- 基准：`feat/relay-integration` @ `f1655d055e4135a9708fd7c37f86b7cbe154256a`
- 只读：不写文件、不改代码、不读真实凭据；所有结论带 `文件:行号`；未知标 UNKNOWN。

## 必须回答

### A. 凭据读写函数
1. `crates/biliup/src/uploader/credential.rs` 中 `LoginInfo`、`read_login_info`/等价读取函数、`write_login_info_unlocked`、`save_login_info`、`renew_login_info_file`、`lock_credential_file`、`normalize_credential_path` 的完整签名、可见性、调用点（全仓库）。
2. 哪些地方直接 `serde_json::from_reader::<LoginInfo>` 或 `fs::read` 凭据文件，绕过了统一读写函数？

### B. CLI/启动
3. `biliup-cli` 启动时 `--user-cookie`（默认 `cookies.json`）如何登记到 `configuration`（`lib.rs`、`entry.rs`、`repositories.rs register_bilibili_cookie`）；失败是否阻断启动。
4. `biliup login` / `biliup renew` CLI 的保存路径与 server 端是否共用同一函数。

### C. 投稿/同步读取
5. `login_by_cookies` 的所有调用方（上传、同步、fleet HA、切片发布、编辑器导出等），以及它们如何解析 `user_cookie` 路径。
6. `uploadstreamers.user_cookie` 的读取点是否都能接受“加密文件路径”（即只要求路径存在，不直接读 JSON）。

### D. 账号表
7. `configuration` 表 `key='bilibili-cookies'` 的所有读写点；`register_bilibili_cookie` 的校验（是否 `serde_json::from_reader::<LoginInfo>`）；ID 与路径的唯一性约束。
8. `GET /v1/users`、`POST /v1/users`、`DELETE /v1/users/{id}` 的实现与权限。

### E. 迁移钩子
9. `serve_on` / `lib.rs` 的初始化顺序：哪里适合在“服务开始监听前”扫描 `data/*.json` 并迁移？迁移后如何更新 `configuration.value`？失败降级策略。
10. `data/` 路径从哪里来（cwd？`--data`？Tauri？Docker？），迁移应使用哪个根。

### F. 测试
11. 涉及凭据的现有测试文件与测试名：`credential.rs`、`repositories.rs`、`endpoints.rs`、`upload.rs`、`fleet/accounts.rs`、`relay_foundation.rs`。
12. 哪些测试用合成 `LoginInfo`、哪些依赖真实文件；新增“加密保存/透明读取/迁移”测试应放哪里、用什么 fixture。
13. 全量门禁命令与预计耗时；是否必须 `npm ci && npm run build` 才能 `cargo check --workspace`。

### G. 风险
14. `crates/biliup` 依赖 `biliup-accounts` 是否产生循环依赖；`stream-gears` 是否复用 `credential.rs`。
15. 旧明文与新加密文件共存时，如何判断/兼容；哪些路径可能直接读文件导致解密失败。

输出：A-G 分节，每条 `文件:行号` + 一句话；结尾风险清单（≤10 条）。不提方案、不写任务拆分。