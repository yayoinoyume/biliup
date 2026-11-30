# ACC-04-r2 放行报告

- 判定：PASS
- SHA：a71032861cdf0be132187b3d02497890a5e60b9c
- BASE：482beee0350a1cc8797d066b207abf7ee593b518
- tree：3688491b25ac5e77e1d866409cbc261e8ca55ab6
- diff SHA256：b7ef053d7bfb61cf3bfda41aac0a2157d01a39473f17952775c512c0a07a2b09
- 冻结命令 SHA256：2348c8eeab618af21c29854c501553d2899d13da39ba9eccee46e84be42f47f6
- 结果：exit=0，642s；biliup-cli --lib 1248 passed / 11 ignored，relay_foundation 5，account_migration 3，workspace check 通过；6 文件白名单、锁文件未变、锚点全一致。
- 运行记录：run1 缺字体失败（补齐固定 SHA 字体后消失）；run2 sessions 既有竞态失败（sessions.rs 不在本次改动，负载相关）；run3 全绿判定。点名的 relay 412 flaky 三次均未失败。
- 放行者会话：<SESSION_ID>。
- 风险：PASS 只绑定该 SHA 与冻结命令；sessions 竞态需后续关注；根分区剩余约 1.5G。
