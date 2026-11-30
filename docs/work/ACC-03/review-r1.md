# ACC-03 审查报告（r1）

VERDICT: NO_BLOCK（P0=0、P1=0、P2=5）

关键 P2：
- P2-1 密文文件若不叫 *.enc（改名/拷贝），renew/login_by_cookies 刷新后会写回明文——加密被静默降级。
- P2-2 解密后的明文未 zeroize。
- P2-3 服务端注册口 repositories.rs:294 仍直接 from_reader，.enc 文件会报“无效凭据”（白名单外，留 ACC-04）。
- P2-4 is_ciphertext 只认 BUPACC1，未来 BUPACC2 会被当明文解析。
- P2-5 rename 后未 fsync 父目录（基线遗留）。

其余：白名单 6 文件、锁文件 1 条边/包数 756、Cipher API、凭据透明读写、4 个新测试真实落盘、5 个 ignored 为基线已有，全部核对通过。
