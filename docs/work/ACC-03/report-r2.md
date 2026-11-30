# ACC-03-r2 建造者报告

- 分支：`task/acc/ACC-03-r2`
- BASE：`79cc36e696cff7b1e7ccf2ab46afadba4b39274c`
- HEAD：`aa48d558d296e8f4350e009b1f8a7b30464c4c92`
- tree：`9cb84f5d243cf6eb2fbd62baa8df1eca9346db47`
- diff SHA256：`abbdd50e0e5cc1eb22d24b76372aa0fbc127c7d99d5fabf153d6ba7fd8dd6f1e`
- 改动：5 文件，全白名单；Cargo.lock 无变化

## 修复

- P2-1：`is_encrypted_target` = `.enc` 后缀或现存文件头 `BUPACC`；密文改名后写回仍加密。
- P2-2：`Cipher::open` 返回 `Zeroizing<Vec<u8>>`；读入原始字节也包裹。
- P2-4：`is_ciphertext` 认 `BUPACC` 前缀；未知版本报 Damaged。
- P2-5：rename 后 fsync 父目录（unix）。

## 测试

冻结命令 exit=0：`biliup` 249 passed / 5 ignored（基线）；`biliup-accounts` key_env 1 + migrate 3 + store 8 = 12，全绿。新增测试覆盖改名密文写回、BUPACC2 报损坏、Zeroizing 类型。

## 未做

- P2-3 repositories.rs 留 ACC-04。
- 写回侧序列化明文未 Zeroizing。
- cargo fmt 基线差异未动。
