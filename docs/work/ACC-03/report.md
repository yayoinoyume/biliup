# ACC-03 建造者报告

- 分支：`task/acc/ACC-03`
- BASE：`f1655d055e4135a9708fd7c37f86b7cbe154256a`
- HEAD：`79cc36e696cff7b1e7ccf2ab46afadba4b39274c`
- tree：`417071b34b08b89a7f227ed535126aa68c426b0a`
- diff SHA256：`0f345d96dd36e5904bae55a9577a487822e88f1ffadb589422b66df8ec0f0528`
- 改动：6 文件 +309 / −49，全白名单
- 冻结命令：exit=0

## 改动

- `biliup-accounts`：新增公开 `Cipher`（from_key_file/from_env/seal/open）、`is_ciphertext`；`AccountStore` 改为复用；格式/AAD/magic/权限未动。
- `biliup`：加依赖；`credential.rs` 新增 `read_login_info`（magic 判断）、`configured_cipher`、`is_encrypted_path`；写入按 `.enc` 后缀加密；公开签名零改动。
- `Cargo.lock`：只新增 `biliup` → `biliup-accounts` 依赖边，包总数 756 不变。

## 测试

- `biliup` 247 passed / 5 ignored（基线已有的联网测试）；新增 4 个加密测试全绿。
- `biliup-accounts` 10 个既有测试全绿。
- 4 类用例：明文兼容、`.enc` round-trip、错误 key/篡改、无 key 报错。
