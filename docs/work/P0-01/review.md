# P0-01 独立只读审查报告

- 审查会话：`<SESSION_ID>`（operationId: `P0-01-reviewer-r1`）
- 审查机器：`LAPTOP-PP66IJ89-WSL2`（`<SESSION_ID>`）
- 完成时间：`2026-11-23T14:10:50.802Z`
- 审查对象：`yayoinoyume/biliup` `98370ec7cdfbc12003f945f3d529b3e173b1f9e2..271851c4cc81fd7ae85c3b9136a0bb3c21281417`

---

结论：**NO_BLOCK**  
（只读审查；未跑验收、未改任何文件；以下 P2 均不阻塞交付）

## 一、问题清单

### P0
无。

### P1
无。

### P2（不阻塞）

**P2-1 并发/幂等：`start` 的检查与提交不在同一临界区**  
- 证据：`crates/biliup-relay/src/lib.rs:90` 读 `ready` 后释放锁，`:102` 再取锁写 `ready/state/storage`；`shutdown` 在 `:121-129` 可插在中间，最终可能 `state=ready` 而调用方以为已停机。当前只有 `serve_on` 一次 `start`（`crates/biliup-cli/src/lib.rs:198`）和 `cleanup` 一次 `shutdown`（`service_register.rs:147`），无并发调用。  
- 最小修法：`start` 开头一次 `let mut inner = lock(&self.inner);`，在同一 guard 内做同步探活并写状态（中间没有 `.await`，可安全持锁）；或加 `starting` 状态拒绝并发。重复 `start` 换 `cfg` 被忽略的问题也一并由“持锁 + 明确语义”解决。

**P2-2 启动探活：async fn 内做阻塞 I/O，且没有 busy timeout**  
- 证据：`crates/biliup-relay/src/lib.rs:93-98` 在 async `start` 内调用 `std::fs::create_dir_all` 和 rusqlite 同步 IO；`Connection::open` 未设 `busy_timeout`，遇到别的连接写锁会直接 `SQLITE_BUSY`，本进程整个生命周期停在 disabled。启动只一次，影响小。  
- 最小修法：把探活包进 `tokio::task::spawn_blocking`（`Connection` 是 `Send`，可返回后在主任务写入 `Inner`）；并在 open 后加 `connection.busy_timeout(Duration::from_secs(5))` 或一次重试。

**P2-3 健康语义：`storage_ready` 只是“启动探活成功过一次”**  
- 证据：`crates/biliup-relay/src/lib.rs:117` 用 `inner.storage.is_some()`；DB 文件被删或磁盘故障后仍为 true。任务书的定义就是“做一次最小探活并标记”，所以不算偏离。  
- 最小修法（Phase 1）：加 `last_error: Option<String>`，或后台轻量 `SELECT 1` 更新快照；不要把当前标记当成实时健康检查。

**P2-4 `relay.start` 失败只 warn：自洽，但是产品取舍**  
- 证据：`crates/biliup-cli/src/lib.rs:198-208` 失败只 `warn`；失败时 `Inner` 未被改（`:102` 之前返回），`health` 返回 `enabled=false/state=disabled/storage_ready=false`（`crates/biliup-relay/src/lib.rs:110-119`），不会误报 ready。  
- 最小修法：Phase 1 若转播是核心功能，改为 fail-fast，或把错误放进 health 快照；当前保持 warn 不阻塞。

**P2-5 测试：集成测试切换进程 cwd**  
- 证据：`crates/biliup-cli/tests/relay_foundation.rs:37` 调 `std::env::set_current_dir`；当前该测试二进制只有 1 个测试，安全；以后加第二个相对路径测试会互相干扰。  
- 最小修法：保持“一个测试二进制只放一个 cwd 测试”的约定并写注释，或引入 serial 锁；不要为此改 `serve_on` 签名（任务书要求真实 `serve_on`）。

**P2-6 测试：断言偏弱，缺权限映射的直接单测**  
- 证据：`crates/biliup-cli/tests/relay_foundation.rs:93-96` 用 `body.contains(...)` 而不是解析 JSON；`permissions.rs:162` 的 `/v1/relay/health → RelayView` 没有被直接断言（`every_registered_route_is_classified` 只要求“任一方法已登记”）。测试不是假的，只是弱。  
- 最小修法：`serde_json::from_str::<serde_json::Value>(&body)` 后断言字段；加一条 `assert_eq!(required_permission(&Method::GET, "/v1/relay/health", "/v1/relay/health"), Some(Permission::RelayView))`。

**P2-7 TLS 测试：只证明“能 build client”**  
- 证据：`crates/biliup-relay/src/lib.rs:151-159` 连续安装 3 次后 `reqwest::Client::builder().build()`；若未来某依赖先装了别的 provider，`install_default` 返回 Err 被忽略，测试仍可能过。  
- 最小修法：加 `assert!(rustls::crypto::CryptoProvider::get_default().is_some())`，或做一次本地 TLS 握手；当前任务书只要求 client build，不阻塞。

**P2-8 验收环境：`cargo check` 依赖 gitignore 的前端产物**  
- 证据：`crates/biliup-cli/src/server/api/spa.rs:10` 的 `#[folder = "../../out/"]`；`crates/biliup-cli/src/server/workbench/editor/export/browser.rs:181` 的 `include_str!` 指向 `resources/editor/export-runtime.js`；`.gitignore:46,63` 忽略二者。我的 worktree 里两者都不存在。  
- 最小修法（流程）：放行者在建造者 worktree 跑（已有 `npm run build` 产物），或换 worktree/机器时先 `npm ci && npm run build`；彻底修需另开任务把前端构建纳入验收，不在本白名单。

**P2-9 交付/流程：自测日志不是完整原始输出，且命令未见 timeout**  
- 证据：建造者报告明说“省略的 108 行是 INFO 日志”；任务书第 6 节要求完整原始输出；报告中的命令行也没有 `timeout` 前缀（任务书约束 #5）。  
- 最小修法：放行者自己跑一遍并归档原始输出；后续 run 用 `timeout <n>` 包裹并记录外层命令。不影响代码验收。

## 二、两轴

### 规格轴：未做多、未做少、未做偏
- 白名单：`git diff --name-only 98370ec..271851c` 共 15 个文件，全部落在第 4 节白名单；无 `app/` 其他文件、无 `tauri-app`、无 `migrations`、无构建产物。`git show --stat` 与报告一致（472+/3-）。
- 新包/依赖：`Cargo.toml:8` 加入成员；`crates/biliup-relay/Cargo.toml:4-9` 为 edition 2024、`version.workspace`、`rusqlite 0.32.1`（bundled/backup/hooks）、`rustls`（ring）；`crates/biliup-cli/Cargo.toml:19` 引入。
- TLS：`crates/biliup-relay/src/lib.rs:132-134` 幂等安装 ring；`crates/biliup-cli/src/main.rs:6`、`crates/biliup-cli/src/lib.rs:110` 三入口覆盖；Tauri 经 `tauri-app/src-tauri/src/lib.rs:198 → entry.rs:318 → serve_on`。`Cargo.lock:5551-5568` 证实 rustls 0.23.41 同时编入 aws-lc-rs 与 ring，拆雷对象真实。
- RelayService：`crates/biliup-relay/src/lib.rs:17-32` 配置默认 `data/relay`、无 `current_exe`（grep 无命中）；`:72-130` 生命周期；`:83-87` 不占盘；`:89-108` 真实建目录、建表、写入、读回；`:110-119` 快照；`:121-129` 幂等 shutdown。
- ServiceRegister：`service_register.rs:55` 字段；`:69` 保持 4 参 `new`；`:121` 默认未占盘；`:147` cleanup 调 shutdown；`streamers.rs:217` fixture 补齐。
- serve_on 启动：`crates/biliup-cli/src/lib.rs:192-208` 在 `ApplicationController::serve`（`:219`）之前启动，健康快照不会在 serving 后才 ready。
- 路由/权限/前端：`router.rs:372` 注册 `GET /v1/relay/health`；`api/relay.rs:6-8` 返回真实 health；`api/mod.rs:44-45` 导出；`permissions.rs:120-127` 4 个权限点、`:131-151` ALL、`:34-55` 矩阵（Admin 全有；Operator RelayView+RelayControl；Viewer RelayView；RelayConfig/RelayCluster 仅 Admin）、`:162` GET→RelayView；`use-me.ts:26-29` union、`:57-60` 中文标签。矩阵测试 `permissions.rs:515-545`、路由分类 `:471-513`、前后端契约 `:695` 均覆盖。
- 测试：`crates/biliup-relay/src/lib.rs:151-159`、`:180-214`；`relay_foundation.rs:85-107` 真实 `serve_on` + tempdir：200 且 `state:ready`/`storage_ready:true`、真实 SQLite 文件、`--auth` 401、优雅关闭后端口释放。不是假测试。
- 依赖/锁：`Cargo.lock:3371-3378` 仅 1 个 `libsqlite3-sys 0.30.1`（`cc` 表明 bundled 生效）；`native-tls`/`openssl-sys` 各 0 条；`rustls` 单版本 0.23.41；新增项均为新 crate 的传递依赖，无既有包版本升级。`hashlink 0.9.1/0.10.0` 并存属 rusqlite 传递依赖，不违反冻结门禁。

### 标准轴：已逐项核对
- 错误处理：`RelayError` 区分目录/存储/读回不一致；`start` 失败路径不修改 `Inner`；`cleanup` 先停 relay；`config.read().unwrap()` 与既有 `lib.rs:180-181` 同模式，不是新风险。
- 边界：fresh、失败 start、重复 start、重复 shutdown 都有覆盖；TOCTOU 见 P2-1，busy timeout 见 P2-2。
- 并发：`MutexGuard` 没有跨 `.await`；`health` 只短暂持锁；当前无并发 start/shutdown 调用。
- 安全：未读凭据——集成测试的 `COOKIE_FILE` 是 12 字符相对文件名（非绝对路径），`repositories.rs:285` 的 `is_file()` 为 false 直接返回 None；SQL 全静态且用绑定参数；默认拒绝由 `policy.rs:80-82` 保证；未新增 native-tls/openssl-sys、无 `unsafe`、无 `current_exe`。`data_dir` 暴露是任务书要求的字段，按 `RelayView` 放行。
- 性能：启动期一次同步探活（P2-2）；health 只做锁+字符串克隆，可忽略。

### 打假 3 问
1. 真实路径没有写死常量/样例数据顶替：health 来自 `services.relay.health()`；`storage_ready` 来自真实 `Connection`；DB 文件与 `relay_probe` 行由测试实际创建/读回。
2. 操作真的落盘/发请求：`serve_on` 真启动、测试真发 HTTP、`relay.start` 真建目录/建表/写入；没有“只改内存假状态”。
3. 声称已实现/已测试的条目都在核心路径：上述 path:line 均指向真实调用链，不是旁路或测试专用分支。

## 三、条件模式
- **决策一致性：通过。** 提交父提交就是 base `98370ec`（`git rev-parse 271851c^`），分支 `task/phase0/P0-01`，未 push（`git branch -r --contains` 为空）；`data/relay`、4 个 `relay.*` 权限点、Admin/Operator/Viewer 矩阵、rusqlite 方案 A、ring provider 均与冻结任务书一致；未迁入 bilistream 业务逻辑。
- **证据真实性：基本通过，有两处未验证。** 我独立核对了 diff、白名单、锁文件、父提交、分支、工作树干净；`rustls` 双 provider、`libsqlite3-sys` 唯一、无 native-tls/openssl-sys 均已实测。建造者原始日志文本没有内嵌 SHA，无法仅凭日志绑定；报告、worktree HEAD、diff 三者同为 `271851c`，未发现矛盾。省略的 108 行 INFO 与“命令是否 timeout”无法核对，已在 P2-9 记录，最终以放行者原始输出为准。

## 四、建造者主动提出的 2 点
- `api/mod.rs` 的 `///`：同文件已有大量同风格模块注释（`:43` 等），新增 `:44-45` 一致；不影响编译、测试或权限扫描，可保留。
- `relay.start` 失败仅 warn：与 `RelayHealthSnapshot` 自洽，失败时不会误报 `ready`/`storage_ready:true`；唯一风险是生产静默降级，属 Phase 1 产品取舍，见 P2-4。

## 五、审查指纹与绑定
- 审查开始与收尾的 `git diff 98370ec..271851c | sha256sum` 均为 `7021ba57881e18bbc8b036df32ac9973db786acbc6157f26c3c226fb4cb05aec`，一致，无 drift，未触发 `review_voided`。
- 当前 worktree：HEAD `271851c4cc81fd7ae85c3b9136a0bb3c21281417`，`git status --porcelain --untracked-files=all` 为空；detached，未改任何文件。
- SHA 绑定：报告/HEAD/diff 同一 SHA；建造者日志本身未内嵌 SHA，未发现 `sha_mismatch` 证据。

## 需要你
1. **放行者**在建造者 worktree 原样跑冻结命令；若换 worktree/机器，先 `npm ci && npm run build`（否则 `cargo check` 会因 gitignored 的 `out/` 与 `export-runtime.js` 失败，见 P2-8）。
2. **Phase 1 决策**：`relay.start` 失败继续 warn，还是 fail-fast/在 health 里带错误（P2-4）。不阻塞本提交。
3. 是否在 Phase 1 前顺手修 P2-1（持锁幂等）、P2-2（busy timeout/spawn_blocking）、P2-6（JSON 断言+权限映射单测）；均为小改动，不阻塞。

**可能改变结论的事**：放行者冻结命令失败；建造者省略的 108 行日志若含失败；换 worktree 未 build 前端导致 `cargo check` 失败。以上均未在本轮验证。
