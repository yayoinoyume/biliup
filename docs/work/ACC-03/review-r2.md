# ACC-03-r2 复审报告

VERDICT: NO_BLOCK（P0=0、P1=0、P2=7）

- P2-1（口径）：`biliup-accounts` 的 `Cipher::open` 返回 `Zeroizing`、`CIPHERTEXT_PREFIX`/`Zeroizing` re-export 与任务书“公开签名零改动”字面冲突。编排者裁定：任务书那句指 `biliup` 侧 `save_login_info/renew/login_by_cookies` 签名不变；`biliup-accounts` 的新 API 是本任务明确要求，允许。
- P2-2 `is_encrypted_target` 读错误当明文（fail-open），可能把密文降级成明文；需修。
- P2-3 父目录 fsync 失败让已成功的写入返回 Err；空 parent 需跳过。
- P2-4 写回序列化明文未 Zeroizing。
- P2-5 “无 tmp”断言弱。
- P2-6 新测试依赖环境变量。
- P2-7 放行者需对 249（--lib）vs 250（全量）口径。

其余：HEAD/tree/diff 无漂移、5 文件白名单、锁文件未变、加密格式未动、249+5 与 12 测试计数自洽。
