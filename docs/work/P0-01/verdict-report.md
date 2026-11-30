# P0-01 放行者独立验收实测报告

- 验收会话：`<SESSION_ID>`（operationId: `P0-01-verifier-r1`）
- 验收机器：`LAPTOP-PP66IJ89-WSL2`（`<SESSION_ID>`）
- 完成时间：`2026-11-23T14:26:20.551Z`
- 验收对象：`yayoinoyume/biliup` `98370ec7cdfbc12003f945f3d529b3e173b1f9e2..271851c4cc81fd7ae85c3b9136a0bb3c21281417`

---

## 结论：**PASS**（提交 `271851c4cc81fd7ae85c3b9136a0bb3c21281417`）

```json
{"task":"P0-01","verdict":"PASS","sha":"271851c4cc81fd7ae85c3b9136a0bb3c21281417","base_sha":"98370ec7cdfbc12003f945f3d529b3e173b1f9e2","verify_hash":"5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79","host":"LAPTOP-PP66IJ89-WSL2","timestamp":"2026-11-23T22:25:05+08:00","command_exit_code":0,"whitelist_ok":true,"worktree_clean":true,"diff_fingerprint":"7021ba57881e18bbc8b036df32ac9973db786acbc6157f26c3c226fb4cb05aec","expected_matched":true,"command_elapsed_seconds":365,"environment":"WSL2 Ubuntu, rustc/cargo 1.100.0, node v26.13.1, npm 12.2.2, rg 15.2.0; 前端产物由 npm ci(12.16s,exit 0)+npm run build(28.31s,exit 0) 生成，构建后工作树仍干净","summary":"detached HEAD 精确等于待验收 SHA 且 HEAD^=base；15 个改动文件 100% 落在白名单内；冻结命令逐字执行退出码 0：relay 单测 4/4、relay_foundation 1/1、serve_on_listener 1/1、permissions 过滤后 lib 单测 12/12、cargo check --workspace --all-targets 完成、libsqlite3-sys=1、无 native-tls/openssl-sys；diff 指纹与审查者一致无漂移"}
```

**命令执行方式披露**：冻结命令第 3 行以**逐字节原样**写入 `.work/verify/run.sh`（该行 `sed -n 3p | tr -d '\n' | sha256sum` = `5e10d3ba…58a79`，与 `verify_hash` 完全一致），脚本仅额外加了 `export PATH="$HOME/.cargo/bin:$PATH"`（环境前置，不改命令）。执行后 `.work/` 已删除，`git status --porcelain` 为 0 行。

分支处理：会话原分支 `session/3dac1ba1` → 重命名为 `verify/P0-01-271851c`，随后 `git checkout --detach 271851c4…`（当前 `HEAD` 为 detached，`git rev-parse --abbrev-ref HEAD` = `HEAD`）。

---

### 1. 环境版本
```
rustc 1.100.0 (0ef1bc386 2026-11-09)
cargo 1.100.0 (3acc79c0c 2026-11-05)
node v26.13.1   npm 12.2.2   ripgrep 15.2.0   git 2.53.0
host: LAPTOP-PP66IJ89 / 6.18.58.1-microsoft-standard-WSL2 (x86_64)
worktree: /home/<user>/.lody/repos/github---yayoinoyume---biliup/worktrees/<SESSION_ID>
```

### 2. SHA、白名单、干净度（独立实测）
```
HEAD   = 271851c4cc81fd7ae85c3b9136a0bb3c21281417
HEAD^  = 98370ec7cdfbc12003f945f3d529b3e173b1f9e2   ✓ base_sha
检出前 status --porcelain：0 行（当时 HEAD=98370ec，即 base）
检出后 status --porcelain：0 行
diff 指纹 sha256 = 7021ba57881e18bbc8b036df32ac9973db786acbc6157f26c3c226fb4cb05aec（与审查者一致，无漂移）
15 files changed, 472 insertions(+), 3 deletions(-)
```
`git diff --name-only 98370ec..271851c` 全部命中白名单（逐条核对，100%）：
```
Cargo.toml / Cargo.lock
crates/biliup-relay/Cargo.toml, crates/biliup-relay/src/lib.rs
crates/biliup-cli/Cargo.toml
crates/biliup-cli/src/main.rs, crates/biliup-cli/src/lib.rs
crates/biliup-cli/src/server/api/mod.rs, crates/biliup-cli/src/server/api/relay.rs
crates/biliup-cli/src/server/router.rs
crates/biliup-cli/src/server/infrastructure/service_register.rs
crates/biliup-cli/src/server/infrastructure/permissions.rs
crates/biliup-cli/src/server/services/streamers.rs
crates/biliup-cli/tests/relay_foundation.rs
app/lib/use-me.ts
```
未改动但白名单内的 `crates/biliup-cli/src/server/app.rs`：无改动（不影响）。

### 3. 前置前端构建
```
npm ci      → exit 0（12.16s，added 609 packages）
npm run build → exit 0（28.31s，Next.js 32 路由全部生成）
产出：out/ ✓  resources/editor/export-runtime.js ✓
构建后 git status --porcelain：0 行（out/、node_modules/、target/、export-runtime.js 均被 .gitignore 忽略）
```
提示（不阻塞）：`npm ci` 警告 4 个包 install script 被策略拦截（esbuild/@parcel/watcher/lfa-ponyfill/unrs-resolver），构建与验收未受影响。

### 4. 冻结验收命令 —— 退出码 **0**，耗时 **365s**
```
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```
**全部测试结果行（无省略）**
```
[cargo test -p biliup-relay]            Finished test profile in 14.78s
running 4 tests
test tests::a_fresh_service_reports_disabled_without_touching_disk ... ok
test tests::default_data_dir_is_the_relative_relay_directory ... ok
test tests::start_probes_sqlite_and_shutdown_is_idempotent ... ok
test tests::crypto_provider_can_be_installed_repeatedly ... ok
test result: ok. 4 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.02s
Doc-tests biliup_relay → test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out

[--test relay_foundation]               Finished in 2m 28s
running 1 test
test relay_health_is_ready_behind_optional_auth ... ok
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.30s

[--test serve_on_listener]              Finished in 3.53s
running 1 test
test serves_on_prebound_listener_until_host_shutdown ... ok
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.16s

[--lib permissions]                     Finished in 2m 06s
running 12 tests
test ...permissions::tests::ha_pairing_is_node_manage_and_manual_handling_is_upload_submit ... ok
test server::api::renders::tests::read_and_edit_routes_have_explicit_permissions ... ok
test ...permissions::tests::every_registered_route_is_classified ... ok
test ...permissions::tests::static_route_classifies_the_decoded_file_name ... ok
test ...permissions::tests::validating_douyu_credentials_requires_configuration_editing ... ok
test ...permissions::tests::names_match_the_frontend_contract ... ok
test ...permissions::tests::static_route_distinguishes_logs_from_recordings ... ok
test server::workbench::editor::tests::routes_preserve_workbench_permissions ... ok
test ...permissions::tests::roles_follow_the_approved_matrix ... ok
test server::infrastructure::policy::tests::permissions_list_matches_can ... ok
test server::fleet::node::tests::node_file_round_trips_with_owner_only_permissions ... ok
test server::api::renders::tests::global_render_list_enforces_permissions_and_validates_pagination ... ok
test result: ok. 12 passed; 0 failed; 0 ignored; 0 measured; 1240 filtered out; finished in 1.46s

[cargo check --locked --workspace --all-targets]  Finished dev profile in 1m 09s
[rg 拆雷门] libsqlite3-sys 计数 = 1；native-tls|openssl-sys 匹配数 = 0
ACCEPTANCE_EXIT=0
ACCEPTANCE_ELAPSED=365s
```
**expected 是否满足（不只看退出码）**：`relay_foundation.rs` 实际断言内容包括 200 / `"state":"ready"` / `"storage_ready":true` / `"enabled":true` / `"sqlite_driver":"rusqlite/bundled"` / `data/relay/relay.sqlite3` 落盘 / `--auth` 下 401 / 关闭后端口不可连 —— 与任务书第 5、6 节一致，且测试 PASS。
**INFO 日志补录**：本次原始输出含 **108 行 INFO**（建造者报告省略部分），已核验其包含 `routes initialized, listening on 127.0.0.1:<port>`、`fleet relay listening`、`Cleanup complete / exit download manager / RoomsHandle killed` 等优雅启停链路。

**告警清单（全部原始行，均不来自本次改动文件，非阻塞）**
```
28 × warning: unreachable call   （renders.rs 12、editor.rs 12、clips.rs 4 —— 三个文件均不在 diff 内）
 1 × warning: unused dependency `nom` (crates/danmaku/Cargo.toml —— 不在 diff 内)
汇总行：`biliup-cli` (lib) generated 7 warnings / (lib test) generated 7 warnings (7 duplicates) / `danmaku` (manifest) generated 1 warning
crates/biliup-relay 自身零告警
```
锁文件实测版本：`libsqlite3-sys 0.30.1`（唯一）、`rusqlite 0.32.1`、`sqlx-sqlite 0.8.6`、`ring 0.17.14`、`aws-lc-rs 1.17.1`，无 `native-tls`/`openssl-sys`。

### 5. 收尾
`.work/`（唯一临时产物）已删除；最终 `git status --porcelain` = 0 行，`HEAD` 仍为 `271851c4…`，diff 指纹仍 `7021ba57…`；无遗留 cargo/服务进程。

需要你（编排者）决定的只有一件事：把上面的 JSON 行归档进 `docs/work/P0-01/verdict.jsonl`（PASS 的 `done` 落盘由你执行）。

我跳过的：未在 base SHA 上复跑一次编译以证明这些告警是既有告警（依据是告警文件全部不在 diff 内）；未写入任何 `docs/` 文件。风险：`npm ci` 被拦截的 4 个 install script 在本机未造成影响，换机器重装依赖时若 esbuild 二进制缺失，需重新执行 `npm run build`。
