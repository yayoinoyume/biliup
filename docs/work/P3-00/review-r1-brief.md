# P3-00 独立只读审查任务书（r1：`serve_on_listener` 密钥隔离 + 6 项后端 P2 清债）

你是独立只读审查者（**严禁**修改任何仓库文件，**严禁**提交/推送，**严禁**运行重型 `cargo test/build` 编译；最终回复正文第一行必须是 `VERDICT: NO_BLOCK` 或 `VERDICT: BLOCK`，由编排者归档至 `docs/work/P3-00/review-r1.md`）。

## 0. 审前/审后双锚点与合规硬核验（统一用 myers 口径）
1. 进入仓库后执行 `git fetch origin && git checkout --detach eec6c71fd97639a8e9c5e31dd41300d30771a633`；审前与审后各核验一次以下全部指纹，必须严格一致：
   - `HEAD == eec6c71fd97639a8e9c5e31dd41300d30771a633`
   - `HEAD^1 == 2a23793f3ea6d7121e8c6f007addc471f810fa3f`（直连 P2-05 放行锚点，单提交）
   - `git rev-parse HEAD^{tree} == 0326b2dac5c60282dafd61c8379b9c92e0bb57ff`
   - `git -c diff.algorithm=myers diff 2a23793f3ea6d7121e8c6f007addc471f810fa3f..eec6c71fd97639a8e9c5e31dd41300d30771a633 | sha256sum == ef5002330f94a082c9e5139dc949c1d8a855090583ffed64b998b82b21cf47ca`
   - `git status --porcelain` 空；`git diff --check 2a23793f3ea6d7121e8c6f007addc471f810fa3f..eec6c71fd97639a8e9c5e31dd41300d30771a633` exit=0
2. 白名单与零依赖核验：
   - 仅含 7 文件：`crates/biliup-cli/src/lib.rs`、`crates/biliup-cli/src/server/app.rs`、`crates/biliup-cli/src/server/api/relay.rs`、`crates/biliup-cli/tests/relay_foundation.rs`、`crates/biliup-cli/tests/serve_on_listener.rs`、`crates/biliup-relay/src/lib.rs`、`crates/biliup-relay/src/plugins/niconico_session.rs`；
   - 零改动 `Cargo.toml`、`crates/*/Cargo.toml`、`Cargo.lock`、`app/**`、`tauri-app/**`、`fleet*.rs`。
3. Git 署名：Author 与 Committer 均为 `111715843+yayoinoyume@users.noreply.github.com`。
4. 远端分支核验：`master=98370ec7cdfbc12003f945f3d529b3e173b1f9e2`、`feat/relay-integration=2a23793f3ea6d7121e8c6f007addc471f810fa3f`、`task/phase2/P2-05=2a23793f3ea6d7121e8c6f007addc471f810fa3f`、`task/phase3/P3-00=eec6c71fd97639a8e9c5e31dd41300d30771a633`。

## 1. 7 项修复逐条精审清单（必给文件:行号代码实证）
1. **`serve_on_listener.rs` 密钥隔离**：核查临时密钥目录是否确实在 `work_dir`（即 `data_dir`）之外、Drop 守卫是否 panic 安全且还原环境变量、是否真正阻止向 `$HOME/.config/bilistream/keys` 写入、且断言是否真实有效（注意检查 `$HOME/.config/bilistream/keys` 不存在时断言不会 panic！）。
2. **`relay_foundation.rs` 断言加强与超时补齐**：
   - restore 3MiB 改为 `assert_eq!(restore, 400)` 是否真实稳定、确证请求确实到达 `restore_storage_backup` 处理器而非被前置拒绝；
   - `seed_min_areas()` 与只读 200 / 写端点排除 500（及对 `/v1/relay/stop` 的 `matches!(status, 200 | 500)` 如实处理）是否诚实严谨、无掩盖真实缺陷；
   - `oversized_status_once` 的 connect / 写头 / `writing.await` 超时（10s）与注释更新是否严谨无新死锁或资源泄漏。
3. **`api/relay.rs` SSE override 上限**：核查 `100..30_000` 边界与新增单测是否完整覆盖 `99/100/29999/30000/30001/空/非数字`，无回归。
4. **WebSub 端口提前登记 + 停机复位**：核查 `crates/biliup-cli/src/lib.rs` 在 `relay.start()` 前注册 `listener.local_addr()?.port()`、`app.rs` 去重、`biliup-relay/src/lib.rs` `shutdown()` 复位 `set_webui_port(0)` 与新增单测——检查是否有其他入口（如测试/其他调用方）漏登记，或在 `bind` `:0` 场景下 `local_addr()` 是否已是真实非零端口。
5. **`niconico_session.rs` 守卫加固**：核查 `Handle::try_current()` 与 `ArmedGuard` + `mem::forget` 在正常 spawn、无 runtime、panic、二次启动、Drop 复位五种路径是否零泄漏、零永久锁死。
6. **`biliup-relay/src/lib.rs` `shutdown()` / `start()` 的 `ready` 窗口**：核查同一临界区置 `ready=false`/`state=stopped` + `workers.take()`、锁外 `workers.stop()`，以及终局释放存储前复检 `inner.ready` 防止替并发新 `start()` 关存储——重点审视锁序、并发交叉场景下是否存在状态不一致或半初始化问题！
7. **代码风格与风险评估**：确认无遗留调试代码、无新的 `#[allow(...)]` 掩盖警告、以及建造者披露的两条白名单外后端观察（`/v1/relay/stop` 离线 500、`manage/*` 缺 `areas.json` 500）是否确实无需阻塞本卡。

## 2. 输出要求
- 首行必须精确输出 `VERDICT: NO_BLOCK` 或 `VERDICT: BLOCK`。
- 附审前/审后双锚点核验表、7 项修复逐条文件:行号实证结论、P0/P1/P2 分级问题清单及给放行者的复核提示。
