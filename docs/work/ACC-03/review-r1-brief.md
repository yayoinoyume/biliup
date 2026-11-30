# ACC-03 审查任务书

- 审查对象：`79cc36e696cff7b1e7ccf2ab46afadba4b39274c`（`task/acc/ACC-03`）
- BASE：`f1655d055e4135a9708fd7c37f86b7cbe154256a`
- tree：`417071b34b08b89a7f227ed535126aa68c426b0a`
- diff SHA256：`0f345d96dd36e5904bae55a9577a487822e88f1ffadb589422b66df8ec0f0528`
- 白名单（6 文件）：`Cargo.lock`、`crates/biliup-accounts/src/{crypto.rs,lib.rs,store.rs}`、`crates/biliup/Cargo.toml`、`crates/biliup/src/uploader/credential.rs`。
- 目标：只读审查；输出 `VERDICT: BLOCK` 或 `NO_BLOCK`。不判 PASS、不改代码、不跑最终验收。

## 重点

1. `Cipher` 公开 API：`from_env` 未设变量返回 None；`from_key_file` 缺失/符号链接/权限过宽/超长是否拒绝；`seal/open` 是否保持 `BUPACC1` + nonce + AES-256-GCM + AAD 不变。
2. `credential.rs`：
   - 读取按 magic 判断，明文/密文都能读；无 key 时报“密钥未配置”，错误 key/篡改报“密钥不匹配…”，不泄露明文、不 panic。
   - 写入按 `.enc` 后缀加密；序列化字节是否与原 `to_writer_pretty` 等价；临时文件 0600 + fsync + rename 是否保留。
   - `bilibili_from_cookies`、`login_by_cookies`、`renew_login_info_file` 是否全部走新读取；公开签名是否零改动。
3. 测试真实性：新增 4 个测试是否真落盘、断言 `BUPACC1` 前缀、0600、密文不含 token、错误 key/篡改、无 key 不留下半成品；5 个 ignored 是否是基线已有。
4. `Cargo.lock`：只新增 `biliup` → `biliup-accounts` 一条边；包总数不变；`ring`=1、`native-tls`/`openssl-sys`=0。
5. 回归：`biliup-accounts` 10 个既有测试仍全绿；`AccountStore` 格式/权限未变；`stream-gears`/CLI 的公开签名兼容。
6. 风险：写回格式按后缀而非内容（明文误命名 `.enc` 会变密文）；`renew` 联网未测；`Cipher::from_key_file` 不自动生成 key（ACC-04 需用 `AccountStore::open` 生成）。判断是否可接受、是否有 P0/P1。

## 输出

`VERDICT: ...` + P0/P1/P2 + `文件:行号` + 最小修法；明确白名单、锁文件、测试计数是否与自述一致。