# ACC-03-r3 审查任务书

- 审查对象：`924b4ef87bd5f0b53892b21e949ec4bd9877f34f`
- BASE：`aa48d558d296e8f4350e009b1f8a7b30464c4c92`
- tree：`2a3eae90fa0cb884519fd641a42996fff1982a08`
- diff SHA256：`baffde7a936ed020d6d5f6b600a5daaa20a50a6ca24b79150bc483be2464db4c`
- 改动：仅 `crates/biliup/src/uploader/credential.rs`
- 目标：只读审查；输出 BLOCK/NO_BLOCK。不判 PASS、不改代码、不跑最终验收。

## 重点

1. P2-2：`is_encrypted_target` 是否返回 `io::Result<bool>`；NotFound→Ok(false)、其他打开/读取错误是否上抛；调用处是否 `?`。
2. P2-3：父目录 fsync 是否空 parent 跳过、失败不报写失败；是否只在 unix。
3. P2-4：`serde_json::to_vec_pretty` 是否包 `Zeroizing`。
4. P2-5/P2-6：测试是否精确断言文件名集合、是否解耦环境变量。
5. 回归：只改 credential.rs，白名单；biliup 252 passed/5 ignored（+3），biliup-accounts 12；加密格式/AAD/magic 未动；公开签名未变。
6. 变异对照是否可信（建造者自述）：还原 fail-open/fsync/错误集合是否真的让新测试失败。
7. 风险：不可读目标写回会报错（预期）；P2-4 无运行时断言；fmt 基线差异。判断是否可接受、是否有 P0/P1。

## 输出

`VERDICT: ...` + P0/P1/P2 + `文件:行号` + 最小修法；明确白名单、测试计数、锁文件（应未变）是否一致。