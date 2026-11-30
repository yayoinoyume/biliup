# ACC-04-r2 放行任务书

- 目标提交：a71032861cdf0be132187b3d02497890a5e60b9c
- BASE：482beee0350a1cc8797d066b207abf7ee593b518
- tree：3688491b25ac5e77e1d866409cbc261e8ca55ab6
- diff SHA256：b7ef053d7bfb61cf3bfda41aac0a2157d01a39473f17952775c512c0a07a2b09
- 审查：NO_BLOCK（P0=0/P1=0/P2=7，仅供参考）
- 职责：干净 detached HEAD 原样跑冻结命令，输出 PASS/FAIL/INCONCLUSIVE；不改代码、不修 P2。

## 环境

<TEST_HOST>；export PATH="$HOME/.cargo/bin:$PATH"。
根分区只剩约 2.6G；构建前设置 CARGO_TARGET_DIR=/data/biliup-acc04/target（若该目录存在），避免塞满根分区。
git fetch origin && git checkout --detach a71032861cdf0be132187b3d02497890a5e60b9c。

## 冻结命令（229 字节，SHA256=2348c8eeab618af21c29854c501553d2899d13da39ba9eccee46e84be42f47f6）

npm run build && cargo test --locked -p biliup-cli --lib && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test account_migration && cargo check --locked --workspace --all-targets

必须原样执行；外层可加 timeout 1800。

## 已知 flaky（不是放水理由）

relay_foundation 的 relay_read_endpoints_answer_412_before_the_wizard_ran 约一半概率失败，原因是 biliup-relay 进程级 status 缓存 + 测试串行不保序；r1/基准同样存在，diff 未碰 relay。
处理：若仅该用例失败，重跑一次完整冻结命令；连续两次仍失败，判 INCONCLUSIVE 并在报告写明，不要强行 PASS。

## 锚点

1. HEAD=a710328…；tree=3688491…；diff(482beee0..HEAD)=b7ef053d…。
2. 改动文件恰好 6 个：crates/biliup-cli/src/lib.rs、crates/biliup-cli/src/server/infrastructure/repositories.rs、crates/biliup-cli/src/server/fleet/accounts.rs、crates/biliup-cli/src/server/fleet/ha/member.rs、crates/biliup/src/uploader/credential.rs、crates/biliup-cli/tests/account_migration.rs。
3. 工作树空；git diff --check exit 0；署名 noreply。
4. Cargo.lock 与 BASE 相同；ring=1；native-tls|openssl-sys 无匹配。
5. 远端 origin/task/acc/ACC-04-r2=a710328、origin/feat/relay-integration=924b4ef、origin/master=98370ec。
6. 测试：biliup-cli --lib 1248 passed / 11 ignored；relay_foundation 5；account_migration 3；check workspace 通过。

## 判定

PASS 仅当冻结命令 exit=0、计数与锚点全一致。
输出 verdict JSONL：
{"task_id":"ACC-04","round":"r2","verdict":"PASS","sha":"a710328…","base":"482beee0…","tree":"3688491…","diff_sha256":"b7ef053d…","fe_cmd_sha256":"2348c8ee…","exit":0,"tests":1248,"at":"<ISO>"}
报告含环境、完整原始输出、退出码、耗时、锚点表、flaky 记录。