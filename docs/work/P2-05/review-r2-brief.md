# P2-05 独立只读审查任务书（r2：放行 FAIL 修复 + r1 P2 清债复审）

你是独立只读审查者（**严禁**修改任何仓库文件，**严禁**提交/推送，**严禁**运行重型 `cargo test/build` 编译以免占用磁盘与时间；最终回复正文直接输出完整审查报告，第一行必须是 `VERDICT: NO_BLOCK` 或 `VERDICT: BLOCK`，由编排者归档至 `docs/work/P2-05/review-r2.md`）。

## 0. 审前/审后双锚点与合规硬核验（必做，统一用 myers 口径）
1. 进入仓库后先 `git fetch origin`（如需）并 `git checkout --detach 2a23793f3ea6d7121e8c6f007addc471f810fa3f`；审查开始与结束前各核验一次以下全部指纹，必须严格一致：
   - `HEAD == 2a23793f3ea6d7121e8c6f007addc471f810fa3f`
   - `HEAD^1 == 3121b7d802684cc0832c4be33f44759079d6231a`（r1 已审提交原样保留，线性推进，无 amend/rebase/force）
   - `HEAD^1^1 == 3a8191c37e13a8b881b4e950eb9d7cafa2bf228f`（直连 P2-04 PASS 基准）
   - `git rev-parse HEAD^{tree} == 8db1221dbab880bf303294c3f0ede82cd3626c1b`
   - 全量 diff 指纹：`git -c diff.algorithm=myers diff 3a8191c37e13a8b881b4e950eb9d7cafa2bf228f..2a23793f3ea6d7121e8c6f007addc471f810fa3f | sha256sum == b9a343950cc57eb784ac30ccebd196b22fed8309d44fd35eb610667127fb20f0`
   - 增量 diff 指纹：`git -c diff.algorithm=myers diff 3121b7d802684cc0832c4be33f44759079d6231a..2a23793f3ea6d7121e8c6f007addc471f810fa3f | sha256sum == c55f60027b7cd4575239817f8c3006a11ac4d731bd74fed8fb025bf1d3668993`
   - `git status --porcelain` 为空；`git diff --check 3a8191c37e13a8b881b4e950eb9d7cafa2bf228f..2a23793f3ea6d7121e8c6f007addc471f810fa3f` 退出码 0
2. 白名单与零依赖红线核验：
   - `git diff --name-only 3a8191c37e13a8b881b4e950eb9d7cafa2bf228f..2a23793f3ea6d7121e8c6f007addc471f810fa3f` 全部落入 8 条白名单：`crates/biliup-relay/src/**`、`crates/biliup-cli/src/lib.rs`、`crates/biliup-cli/src/server/app.rs`、`crates/biliup-cli/src/server/router.rs`、`crates/biliup-cli/src/server/api/relay.rs`、`crates/biliup-cli/src/server/infrastructure/permissions.rs`、`crates/biliup-cli/src/server/infrastructure/service_register.rs`、`crates/biliup-cli/tests/relay_foundation.rs`。
   - 增量 `git diff --name-only 3121b7d802684cc0832c4be33f44759079d6231a..2a23793f3ea6d7121e8c6f007addc471f810fa3f` 仅含 6 文件（`api/relay.rs`、`server/app.rs`、`tests/relay_foundation.rs`、`biliup-relay/src/lib.rs`、`plugins/niconico_session.rs`、`plugins/youtube_websub.rs`）。
   - 零改动 `Cargo.toml`、`crates/*/Cargo.toml`、`Cargo.lock`、`app/**`、`tauri-app/**`、`fleet*.rs`。
3. Git 署名核验：`git log -1 --format=fuller 2a23793f3ea6d7121e8c6f007addc471f810fa3f` 的 Author 与 Committer 邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`。
4. 远端分支核验（`git ls-remote --heads origin feat/relay-integration task/phase2/P2-04 task/phase2/P2-05 master`）：
   - `master == 98370ec7cdfbc12003f945f3d529b3e173b1f9e2`
   - `feat/relay-integration == 3a8191c37e13a8b881b4e950eb9d7cafa2bf228f`
   - `task/phase2/P2-04 == 3a8191c37e13a8b881b4e950eb9d7cafa2bf228f`
   - `task/phase2/P2-05 == 2a23793f3ea6d7121e8c6f007addc471f810fa3f`

## 1. 本轮背景
- `P2-05` r1（`3121b7d802684cc0832c4be33f44759079d6231a`）已获独立只读审查 `NO_BLOCK`（P0=0/P1=0/P2=10），但在 WSL2 独立放行验收中于 `relay_foundation` 触发 `FAIL`：向 `/v1/relay/config` 发 3MiB 超限 body 时遇 HTTP/1.1 服务端回 413 关连接引发的 TCP RST 竞态（14 次跑挂 2 次）。
- 原建造者基于 `3121b7d802684cc0832c4be33f44759079d6231a` 新增线性提交 `2a23793f3ea6d7121e8c6f007addc471f810fa3f`（6 文件 +205/-60），修复 413/RST 竞态并一并清掉 r1 审查指出的多项低风险 P2。本轮请重点精审 r2 增量 diff（`3121b7d802684cc0832c4be33f44759079d6231a..2a23793f3ea6d7121e8c6f007addc471f810fa3f`）及其与周边上下文的交互，确认无新 P0/P1、无回归、无假测试放行。

## 2. 六大专项审查清单（每项必须给出文件:行号代码实证与明确结论）

### 专项 1：413/RST 竞态根治与测试真实性（最高优先级）
- 逐行审查 `crates/biliup-cli/tests/relay_foundation.rs` 中的 `oversized_status` 及全部调用点（restore 3MiB、config 2MiB+1、WebSub 256KiB+1）：
  1. **防作弊底线**：是否严格解析真实 HTTP 状态行（如 `HTTP/1.1 413`）？是否绝无把 `ConnectionReset`/`BrokenPipe`/空读/超时/网络错误当成 `413` 放过的逻辑？
  2. **全双工读写 + 写半放行同步**：写任务与读侧并发配合、写完等放行信号再 drop 写半的设计是否存在死锁、任务泄漏、卡死或超时边界遗漏？
  3. **3 次有限重试评估**：重试仅用于 0 字节连接级事故还是会掩盖服务端真实回归？
  4. **超限体量调整评估**：`/v1/relay/config` 改用 `2MiB + 1`（原 3MiB）、WebSub 改用 `256KiB + 1`（原 300KiB）、`/v1/relay/storage/restore` 仍为 3MiB（断言 `!= 413`）。请独立判断：这组体量是否足以严谨证明全局 2MiB 限流、WebSub 256KiB 限流与 restore 局部 48MiB 放开三大契约，且从机制上合理消除了内核未读缓冲区 RST 丢响应？

### 专项 2：SSE 撤销断流收口（r1 P2-1 / P2-2 / P2-3）
- 审查 `crates/biliup-cli/src/server/api/relay.rs` 相关改动：
  1. `--auth` 关闭（`!caller.subject.auth_enabled`）时直接返回 `host`，不再无意义轮询；
  2. 未显式设置 `BILISTREAM_SSE_RECHECK_MS` 时不再并联 30s 轮询（消除双倍查库），是否仍完整保留宿主 `caller.revoked()` 撤销断流能力？
  3. `sse_recheck_override()` 仅在显式设置且处于 `100..=30_000`ms 时启用：逐一核查边界值（空串、非数字、`0`、`99`、`100`、`30000`、`30001`、溢出值）与文档注释是否自洽、安全？

### 专项 3：Axum 0.8 路由 merge 与中间件顺序（r1 P2-5）
- 审查 `crates/biliup-cli/src/server/app.rs` 将 relay 路由 `merge` 移到 `fleet.guard` 之后、`with_optional_auth` 之前的改动：
  1. 按 Axum 0.8 layer 包裹顺序，精准确认哪些中间件作用于 `/v1/relay/*`、哪些不作用于 `/v1/relay/*`；
  2. 确认 relay 路由确实绕过 `fleet.guard`、且仍严格经过认证/鉴权中间件（以及 CORS/Body limit 等必需外层），不破坏主站任何既有路由或安全边界！

### 专项 4：面板端口登记与 `#![allow(dead_code)]` 移除（r1 P2-8）
- 审查 `crates/biliup-cli/src/server/app.rs` 调用 `set_webui_port` 及 `crates/biliup-relay/src/plugins/{niconico_session,youtube_websub}.rs` 移除文件级 `allow(dead_code)` 的改动：
  1. `app.rs` 传入的端口值是什么？若主服务绑定 `:0`（如集成测试或动态端口）或配置为域名/IPv6/带端口地址，解析与传递给 `set_webui_port` 是否安全无 panic、不会误传 `0` 破坏 WebSub 避让逻辑？
  2. 移除 `#![allow(dead_code)]` 后，是否有被误删或变成悬空未用的代码逻辑？

### 专项 5：Worker 单例守卫与 `shutdown()` 锁外停机（r1 P2-6 / P2-7）
- 审查 `crates/biliup-relay/src/plugins/niconico_session.rs` 与 `crates/biliup-relay/src/lib.rs`：
  1. `niconico_session` 单例守卫（`STARTED`）+ `Drop` 复位 + `Option` 返回：在正常停机、重复启动、早退、或 worker 内部 panic 时，守卫复位是否可靠，会不会导致同进程 `start -> shutdown -> start` 永久无法重启该 worker？
  2. `shutdown()` 先在锁内 `workers.take()`、释放锁后再调用 `stop()`：检查 `self.inner` 锁持有边界、状态标志位更新顺序，是否存在与并发 `start()` / `status()` / `shutdown()` 的竞态或锁顺序反转风险？

### 专项 6：集成测试健壮性与零外网隔离（r1 P2-9 / P2-10）
- 审查 `crates/biliup-cli/tests/relay_foundation.rs` 的 `EnvVarGuard`、`seed_min_config()`、只读端点 2xx 断言、`!= 404/405` 断言、上游真实未挂载 404 路径（`/v1/relay/cluster/v1/history/clean`、`/v1/relay/update/check`）：
  1. 多测试并发执行时（未加 `--test-threads=1`），`EnvVarGuard` 修改进程全局环境变量 `BILISTREAM_SSE_RECHECK_MS` / key 路径环境变量，是否会导致同进程其它测试互串或 flaky？
  2. `seed_min_config()` 是否真的零外网调用？其写入的配置字段与 `GET /v1/relay/config`（`RelayView` 脱敏）/ `POST /v1/relay/config`（`RelayConfig` 仅 Admin）及 `/history/status` 是否自洽？

## 3. 输出要求
- 首行必须精确输出 `VERDICT: NO_BLOCK` 或 `VERDICT: BLOCK`。
- 紧跟双锚点与合规核验表（审前/审后全字段）、六大专项逐项实证结论、P0/P1/P2 分级问题清单（若有 P0/P1 必须给精确文件:行号、复现/触发链路与最小修复方案）。
- 若发现任何需要放行者重点复核的运行时风险（例如并行测试环境变量竞争），请单独列在“给放行者的复核提示”中。
