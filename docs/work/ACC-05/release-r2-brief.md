# ACC-05-r2 放行任务书

- 目标提交：4529a28b37bc569e12300c02a702cbd8ac67c630
- BASE：0ea71d162a1e923b9d5f06eae08a0645154d7570
- tree：c848558768b5835cd45b3cb853e7eaf65f79df85
- diff SHA256：bf8e069b6011b4f75d78cfdbf1ca0f589287e28ef0bf0922124ff1db3a46fcaf
- r2 改动 9 文件；累计 vs a710328 为 14 文件（批准白名单）。
- 审查：NO_BLOCK（P0=0/P1=0/P2=8，仅供参考）
- 职责：干净 detached HEAD 原样跑冻结命令，输出 PASS/FAIL/INCONCLUSIVE；不改代码、不修 P2。

## 环境

<TEST_HOST>；export PATH="$HOME/.cargo/bin:$PATH"；CARGO_TARGET_DIR=/data/biliup-acc04/target（根分区约 2.5G，/data 约 9G）。
git fetch origin && git checkout --detach 4529a28b37bc569e12300c02a702cbd8ac67c630。

## 冻结命令（325 字节，SHA256=8771618a7dec141adb75f3aa346688eb72adfdeb0acb2836830fc8d7df9097af）

npm run build && cargo test --locked -p biliup-accounts -p biliup-relay -p biliup-cli --lib && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test account_migration && cargo test --locked -p biliup-cli --test account_provider && cargo check --locked --workspace --all-targets

原样执行；外层 timeout 1800；完整原始输出必须保留并给出关键段。

## 已知 flake

sessions::detail_and_media_agree... 与 relay_read_endpoints_answer_412... 偶发，与本次 diff 无关。
处理：仅这两个用例失败时重跑一次完整命令；连续两次仍失败判 INCONCLUSIVE，不强行 PASS。

## 锚点

1. HEAD=4529a28…；tree=c848558…；diff(0ea71d1..HEAD)=bf8e069b…。
2. 累计改动 14 文件（a710328..HEAD）；r2 9 文件；全部在批准白名单。
3. 工作树空；git diff --check exit 0；署名 noreply。
4. Cargo.lock 仅 1 条 relay→biliup-accounts 依赖边；ring=1；native-tls|openssl-sys 无匹配。
5. 远端 origin/task/acc/ACC-05-r2=4529a28、origin/feat/relay-integration=a710328、origin/master=98370ec。
6. 测试：biliup-relay --lib 760 passed；biliup-cli --lib 1248 passed/11 ignored；relay_foundation 5；account_migration 3；account_provider 2；check workspace 通过。

## 判定

PASS 仅当冻结命令 exit=0、计数与锚点全一致。
输出 verdict JSONL：
{"task_id":"ACC-05","round":"r2","verdict":"PASS","sha":"4529a28…","base":"0ea71d1…","tree":"c848558…","diff_sha256":"bf8e069b…","fe_cmd_sha256":"8771618a…","exit":0,"tests":760,"at":"<ISO>"}
报告含环境、完整原始输出、退出码、耗时、锚点表、flake 记录。