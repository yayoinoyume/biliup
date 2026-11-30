# ACC-02-r2 建造者报告

- 分支：`task/acc/ACC-02-r2`
- BASE：`8f944a7523f2de9c9b954ca6d6b3d8a2bdc71e11`
- HEAD：`f1655d055e4135a9708fd7c37f86b7cbe154256a`
- tree：`eeae7e7e6eded895bf7e25bc129e1a61d2150342`
- diff SHA256：`4cfa2bf9f3e14cb2b61120d4adb73dc9421a78cca00e339232ac88f53231acee`
- 改动：7 文件 +133 / −34，全部白名单
- 提交：`de71ff1`、`f1655d0`

## 修复对照

| 项 | 改法 | 测试 |
|---|---|---|
| P2-1 | 读文件失败/超大改为 continue，不中断整轮 | `skips_oversized_odd_and_nested_entries` |
| P2-2 | dest 已存在且明文仍在时，把明文移入备份目录 | 改写 `existing_ciphertext_wins_over_plaintext` |
| P2-3 | 缺 key 且已有密文 → `MissingKey`（NotFound），不生成新钥；空库才生成 | `missing_key_with_existing_ciphertext_is_rejected` |
| P2-6 | tmp 名加 16 位随机 hex + `create_new`；失败清理 | `saving_same_mid_twice_replaces_without_leftovers` |
| P2-11 | 删除未使用的 serde 依赖与锁边 | 冻结命令锁计数 |
| P2-10 | 补子目录不迁移、字符串 mid 跳过、env 未设断言 | 同上 |

## 测试

冻结命令 exit=0，160 字节正文 SHA256 `f0c74e73…b73` 一致。测试总数 10（key_env 1 + migrate 3 + store 6），0 failed / 0 ignored。

## 未处理 / 风险

- P2-9 备份目录同秒复用未改（P2，未在任务书 1-6 内）。
- P2-2 被搬走的明文不计入 `MigratedAccount` 返回值。
- `MissingKey` 映射 NotFound。
- 未跑全仓库/clippy；crate 尚无消费者。
