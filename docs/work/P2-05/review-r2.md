VERDICT: NO_BLOCK

## 0. 双锚点与合规核验（审前 / 审后）

| 核验项 | 期望值 | 审前实测 | 审后实测 | 结论 |
|---|---|---|---|---|
| `HEAD` | `2a23793f3ea6d7121e8c6f007addc471f810fa3f` | 一致 | 一致 | 通过 |
| `HEAD^1` | `3121b7d802684cc0832c4be33f44759079d6231a` | 一致 | 一致 | 通过 |
| `HEAD^1^1` | `3a8191c37e13a8b881b4e950eb9d7cafa2bf228f` | 一致 | 一致 | 通过 |
| tree | `8db1221dbab880bf303294c3f0ede82cd3626c1b` | 一致 | 一致 | 通过 |
| 全量 diff（myers，base..HEAD） | `b9a343950cc57eb784ac30ccebd196b22fed8309d44fd35eb610667127fb20f0` | 一致 | 一致 | 通过 |
| 增量 diff（myers，r1..HEAD） | `c55f60027b7cd4575239817f8c3006a11ac4d731bd74fed8fb025bf1d3668993` | 一致 | 一致 | 通过 |
| `git status --porcelain` | 空 | 空，exit 0 | 空，exit 0 | 通过 |
| `git diff --check base..HEAD` | exit 0 | exit 0 | exit 0 | 通过 |
| 全量白名单 | 8 条白名单 | 18 文件全部落入 `crates/biliup-relay/src/**` 或允许的 cli 文件 | 同左 | 通过 |
| 增量文件数 | 仅 6 文件 | 6 文件，名称与任务书一致 | 同左 | 通过 |
| 禁止改动 | `Cargo.toml`、`Cargo.lock`、`app/**`、`tauri-app/**`、`fleet*.rs` | 零改动 | 零改动 | 通过 |
| Git 署名 | Author/Committer 均为 `111715843+yayoinoyume@users.noreply.github.com` | 一致 | 一致 | 通过 |
| 远端分支 | master `98370ec...`；feat/P2-04 `3a8191c...`；P2-05 `2a23793...` | 一致 | 未变更 | 通过 |
| review drift | 无 | 无 | 无 | 未触发 `review_voided(drift)` |

说明：本会话未收到建造者 verify 的原始命令日志，因此无法完成“verify 输出与 SHA 绑定”的证据核对；本报告只对上述 Git 锚点、真实 diff 和源码路径负责，不把建造者自测结论当证据。未见 SHA 不一致证据，因此不记 `BLOCK(sha_mismatch)`。

## 1. 双轴结论

### 规格轴

r2 的核心目标均有真实代码落点：

- 413/RST：`relay_foundation.rs:96-165` 改为真实 HTTP 状态行解析、全双工读写、有限重试，未把 RST/空读当 413。
- SSE：`api/relay.rs:255-277` 在 `--auth` 关闭时直接返回宿主 future；未显式设置 `BILISTREAM_SSE_RECHECK_MS` 时不再并联额外的 `watch_session`；宿主撤销通道保留。
- Axum merge：`server/app.rs:82-89` 把 relay 路由移到 `fleet.guard` 之后、`with_optional_auth` 之前，relay 绕过 fleet 中间件但仍经过 access。
- 端口登记：`server/app.rs:99-100` 使用 `listener.local_addr()` 的真实端口；`youtube_websub.rs:63-69,688` 有 0 值过滤和同端口判断。
- Worker 单例与停机：`niconico_session.rs:209-235`、`lib.rs:171,185,410-412` 完成守卫、`Drop` 复位、锁外 `stop()`。
- 集成测试：`EnvVarGuard`、`seed_min_config`、404 路径与 2xx 断言均按 r1 P2 方向调整。

未发现“做多”或“做偏”的新功能；未发现 P0/P1 级规格偏离。存在若干测试证明力不足，见 P2。

### 标准轴

错误处理、边界、并发、安全、性能逐项核对后，未发现新的 P0/P1：

- 413 解析只接受真实状态行；网络错误只会导致 `None` 或重试，不会变成 413。
- 写半在读完响应后才关闭，正常路径无死锁；读侧有 30s 超时。
- relay 绕过 `fleet.guard` 后，`with_optional_auth` 的 `route_layer` 仍包裹 relay；`auth_layer`、CORS、默认 body limit 仍在外层。
- `set_webui_port` 使用 bind 后的实际端口，不会把 `:0` 传给 WebSub。
- `niconico_session` 的 `Drop` 在正常停机、重复启动、`shutdown` 后重启路径都能复位；并发 `start/shutdown` 存在低风险窗口，见 P2-9。
- `shutdown()` 的 `workers.take()` 与 `stop()` 已拆到锁外；未发现锁顺序反转。

### 打假 3 问

1. **是否用写死常量或样例数据顶替真实数据？**  
   生产路径没有。`set_webui_port(addr.port())` 使用真实 listener 端口；`seed_min_config` 只存在于测试，写入的是最小真实配置文档，不是生产数据替代。

2. **按钮/操作是否真的发请求或落盘？**  
   是。`oversized_status` 用真实 `TcpStream`；`seed_min_config` 通过 `storage::write_document` 真写文档；角色矩阵走真实 HTTP 和真实鉴权中间件。没有发现只在内存改假状态的用例。

3. **声称“已实现/已测试”的条目是否在核心路径上？**  
   多数在：SSE、merge、worker、端口、413 断言均有核心路径。例外是 restore 的 `assert_ne!(413)` 不能证明请求到达了 restore 处理器（P2-1），以及 config/manage 的弱断言允许 500（P2-2）。

### 条件模式

- **决策一致性：已触发。** 核对任务书的既定决策：relay 绕过 `fleet.guard`、仍经过 access；SSE 默认保留宿主撤销；restore 48MiB 局部放开；WebSub 256KiB 独立限流。核心实现未偏离。仅发现两处文档/实现不一致：SSE 默认仍有两个 30s 宿主轮询（P2-5）；`seed_min_config` 的“不触发后台刷新”不成立（P2-3）。
- **证据真实性：已触发。** 本轮不依赖外部网页或第三方数字；核对的是原始 diff 与源码。建造者 verify 原始日志未提供，无法作为已证实证据；放行者需以同一 SHA 重跑。

## 2. 六大专项逐项实证

### 专项 1：413/RST 竞态与测试真实性

**代码证据：**

- `crates/biliup-cli/tests/relay_foundation.rs:96-107`：`oversized_status` 最多 3 次尝试；只有 `oversized_status_once` 返回 `None` 才重试；第三次仍无状态行则 panic。
- `relay_foundation.rs:109-165`：
  - `TcpStream` 建连、写请求头，然后 `into_split()`。
  - 写任务在独立任务中分块写；写完等待 `finished` 信号后才 `drop(writer)`，避免提前关闭写半。
  - 读侧在 30s 超时内并发读，读到 EOF 或错误后结束。
  - `BrokenPipe` / `ConnectionReset` / `ConnectionAborted` 被视为写侧正常提前收场；其它写错误 panic。
  - 最终只解析第一行状态码；空读、RST、超时都不会被当作 413。
- 体量：
  - restore：`relay_foundation.rs:542-547`，3MiB，断言 `!= 413`。
  - config：`relay_foundation.rs:551-557`，2MiB+1，断言 `== 413`。
  - WebSub：`relay_foundation.rs:626-630`，256KiB+1，断言 `== 413`。
- 服务端限流：`api/relay.rs:24,162-164` restore 48MiB；`youtube_websub.rs:50,425` WebSub 256KiB；其余走 Axum 默认 2MiB。

**结论：**

- 防作弊底线通过：没有 `ConnectionReset`/`BrokenPipe`/空读 → 413 的路径。
- 全双工与写半放行同步设计在正常路径无死锁；失败路径由 30s 读超时和测试 runtime 收尾。
- 3 次重试只针对“没有拿到状态行”的连接级事故；服务端稳定返回错误码时第一次就会失败，不会掩盖稳定回归。
- 2MiB+1 与 256KiB+1 把“超出量”压到 1 字节，显著降低未读内核缓冲区，但**不等于接收缓冲区必为空**：服务端读到 limit 后即报错，最后 1 字节仍可能未读；3 次重试是兜底而非机制根治。该点记 P2-4。
- restore 只断言 `!= 413`，404/401/403/500 都会通过，不能证明 restore 处理器真的接收了 3MiB；3MiB 也远小于 48MiB。该点记 P2-1。

### 专项 2：SSE 撤销断流收口

**代码证据：**

- `api/relay.rs:255-277`：
  - `!caller.subject.auth_enabled` 时直接 `return host`（`:258-260`）。
  - 无 `auth_session.user` 时 `return host`（`:262-264`）。
  - `sse_recheck_override()` 为 `None` 时 `return host`（`:266-268`）；默认不再并联第二条 `watch_session`。
  - 显式 override 时 `select!` 宿主 future 与 `watch_session`。
- `api/relay.rs:296-304`：
  - 空串、非数字、负数、0、99、30001、溢出值 → `None`。
  - 100 与 30000 → `Some`。
  - 文档下限 100ms、上限 30s 与代码一致。
- `access.rs:21`：生产 `RECHECK_INTERVAL = 30s`；`:51-56` 宿主 `revoked()`；`:89-103` 每 30s 复查；`:155-164` 访问层 `cut_off_when_revoked` 也会对无 `Content-Length` 的成功流调用 `caller.revoked()`。

**结论：**

- `--auth` 关闭时不再无意义轮询，正确。
- 默认只保留宿主 `caller.revoked()`，宿主撤销断流能力保留；但访问层 `cut_off_when_revoked` 还持有一条独立的 30s `caller.revoked()`，同一条 SSE 默认仍有两条独立查库（P2-5）。r2 消掉的是原来的第三条。
- 边界值处理安全；30000 与宿主同为 30s，仍会并联双查，属于无收益配置（P2-6）。

### 专项 3：Axum 0.8 路由 merge 与中间件顺序

**代码证据：**

- `server/app.rs:82-89`：
  - 先构建主路由与 `/v1/ws/logs`。
  - `fleet.router()` 合并后，`fleet.guard(protected_routes)` 应用 fleet 中间件。
  - 之后才 `merge(server::api::relay::router(...))`。
  - 最后 `with_optional_auth(protected_routes, enable_login_guard)`。
- `server/fleet/mod.rs:197-214`：`guard()` 使用 `router.layer(...)`；layer 只作用于调用时已存在的路由，因此之后 merge 的 relay 不受 fleet guard 影响。
- `server/app.rs:168-180`：`with_optional_auth` 对现有路由 `route_layer(require_permission/unrestricted)`；relay 已在其中，所以仍严格经过 access。
- `server/app.rs:90-95`：`websub_router()` 在 `with_optional_auth` 之后 merge，不走 access；之后统一 `.layer(auth_layer)`、`.layer(development_cors())`、`.fallback(static_handler)`。

**结论：**

- relay 确实绕过 `fleet.guard`，但仍经过认证/鉴权 `require_permission`（或 auth 关闭时的 `unrestricted`）。
- CORS、auth session 层、默认 body limit 仍覆盖 relay；WebSub 仍独立于登录墙并由 HMAC 自鉴权。
- 未发现主站既有路由被移出 guard，也未发现安全边界被打开。

### 专项 4：面板端口登记与 `#![allow(dead_code)]` 移除

**代码证据：**

- `server/app.rs:99-100`：`let addr = listener.local_addr()?;` 后 `set_webui_port(addr.port())`。
- `youtube_websub.rs:57-69`：`WEBUI_PORT` 初始 0；`webui_port()` 过滤 0；`set_webui_port` 存真实端口。
- `youtube_websub.rs:688-690`：回调端口等于 WebUI 端口时直接返回错误“与 Web UI 端口相同”，不会抢端口。
- `youtube_websub.rs:50,425`：WebSub 自有 256KiB body limit。
- `niconico_session.rs` 移除文件级 `allow(dead_code)` 后，`SessionState`/`SessionStatus`/`status`/`check`/`SessionWorker`/`start_session_worker` 均在真实路径或测试中使用。
- `youtube_websub.rs` 的 `webui_port`、`pushed`、`healthy`、`status`、`callback_router` 等均有调用点。

**结论：**

- `addr.port()` 是 bind 后的实际端口，不会误传 0；IPv6/域名 bind 也通过 `SocketAddr::port()` 取值。
- 移除 `allow(dead_code)` 未发现悬空逻辑。
- 端口登记发生在 `RelayService::start`（WebSub worker 已启动）之后，且 `WEBUI_PORT` 不在停机时复位；首次 tick 可能先撞面板端口，或跨测试留下旧端口。按 P2-7 处理。

### 专项 5：Worker 单例守卫与 `shutdown()` 锁外停机

**代码证据：**

- `niconico_session.rs:209-235`：
  - `SESSION_WORKER_STARTED` 用 `swap(true)` 抢占；已启动时返回 `None`。
  - `SessionWorker::Drop` 执行 `abort()` 并 `store(false)`。
  - `start_session_worker()` 返回 `Option<SessionWorker>`。
- `lib.rs:171,185`：`Workers.niconico_session: Option<...>`；`Workers::start()` 直接接收 `start_session_worker()`。
- `lib.rs:193-202`：`Workers::stop()` 逐字段 drop，`niconico_session` 的 Drop 会复位守卫。
- `lib.rs:410-412`：`shutdown()` 在锁内 `take()`，锁外 `workers.stop()`。
- `lib.rs:466-469`：`RelayService::drop` 也会 `take()` 并 `stop()`。
- `stop_monitor_loop_inner`（`lib.rs:366-395`）的 `take` 与 `cleanup_pending` 同锁完成，未见锁顺序反转。

**结论：**

- 正常停机、重复启动、`start -> shutdown -> start` 路径守卫可复位，不会永久无法重启。
- worker 内部 panic 后若服务不关机，守卫仍为 true、不会自动重建；直到 shutdown/drop 复位。这是与其余 7 个 worker 一致的行为。
- `tokio::spawn` 在 swap 之后，若 spawn 本身 panic，会留下 true 且无 Drop 复位（P2-8）。
- 并发 `start()` 在 `shutdown()` 已 take workers 但尚未置 `ready=false` 的窗口会提前返回 Ok，误以为启动成功（P2-9）。非 r2 新引入，但属于该专项应记录的竞态。

### 专项 6：集成测试健壮性与零外网隔离

**代码证据：**

- `EnvVarGuard`：`relay_foundation.rs:329-352`；`Drop` 恢复原值。
- 全部 4 个测试都获取 `SERIAL`：`:387,431,565,605`；测试内修改 `BILISTREAM_KEY_FILE` / `BILISTREAM_SSE_RECHECK_MS` 不会与同文件其它测试并发串值。
- `seed_min_config`：`relay_foundation.rs:209-231`，只调用 `storage::write_document`，本身无网络。
- 但 seed 的 `twitch: {}`、`youtube: {}` 使用默认 `enable_monitor = true`（`config.rs:633-657`），且顶层 `enable_youtube_monitor` / `enable_twitch_monitor` 默认 true（`config.rs:194-196`）。
- `status.rs:61-68` 启动状态 worker；`:84-89` 每次配置可读后无条件调用 `refresh_bilibili_status_cache_with_config`。因此 seed 之后该 worker 仍可能访问 B 站。
- 只读断言：`:459-470` 三个端点必须 2xx；`:472-478` config/manage areas 只排除 401/403/404/405；admin/operator 循环同样允许 500（`:493-537`）。
- 404 路径：`:531-538` 对 `/v1/relay/cluster/v1/history/clean` 与 `/v1/relay/update/check` 断言 404。

**结论：**

- 当前 4 个测试都受 `SERIAL` 保护，`EnvVarGuard` 不会与同进程其它测试并发串值；若新增测试忘记拿 `SERIAL`，风险仍在（P2-10）。
- `seed_min_config` 函数本身零外网；但 seed 后状态 worker 可能访问 B 站，“测试必须离线”的注释不成立（P2-3）。
- config/manage/areas 的弱断言允许 500，不能证明端点健康（P2-2）。
- 404 断言本身合理，未挂载路径确实 404。

## 3. 问题清单

- P0：0
- P1：0
- P2：以下均不阻塞交付，但建议放行者复核。

### P2-1 restore 用例存在假绿路径

`crates/biliup-cli/tests/relay_foundation.rs:546-547`

```rust
let restore = oversized_status(port, "/v1/relay/storage/restore", &admin, &oversized).await;
assert_ne!(restore, 413, "存储恢复必须放行 48MiB 以内的请求体");
```

`assert_ne!(413)` 会接受 401/403/404/500。若 restore 路由被漏挂、鉴权误伤或处理器 panic，测试仍绿。3MiB 也只证明“不是 413”，不能证明 48MiB 合同。

最小修法：改为断言 `matches!(restore, 200 | 400)`（或至少排除 401/403/404/405/500/413），并在资源允许时补一个 8MiB 或 48MiB-1 的用例，或校验响应体确实来自 `restore_storage_backup`。

### P2-2 弱断言允许 500

`relay_foundation.rs:472-478`、`:493-537`

config / manage areas 只断言“不是 401/403/404/405”；admin/operator 的写操作同样允许 500。seed 后 `GET /v1/relay/config` 应可直接断言 200；`manage/areas` 可断言 200 且 `success` 为 false（缺 areas.json 时）。

最小修法：只读端点断言 200；写端点按预期断言 200/201/400/422，至少统一排除 500；对“允许失败”的端点单独注明预期状态。

### P2-3 seed 后测试并非零外网

`relay_foundation.rs:209-231`（`twitch: {}`、`youtube: {}`）；`config.rs:194-196,633-657`；`status.rs:61-68,84-89`

seed 本身只落盘，但 seed 的配置默认可被后台 worker 读取；`refresh_status_snapshot()` 无条件调用 `refresh_bilibili_status_cache_with_config()`，测试可能访问 B 站。`relay_routes...` 运行时间可能超过状态 worker 的首个周期。

最小修法：给测试提供关闭后台 worker 的入口，或在 seed 中关闭所有监控并不能阻止 B 站刷新——应新增测试专用开关（环境变量/`RelayService::new()` 不带 `with_background_workers`），或明确接受联网并把注释改为“可能联网，失败可降级”。

### P2-4 413 用例仍有残余 RST 风险，注释把“减小未读”写成“读干净”

`relay_foundation.rs:96-165`、`:551-557`、`:626-630`

2MiB+1 / 256KiB+1 只把超限量压到 1 字节；服务端读到 limit 后报错，最后 1 字节仍可能留在内核接收缓冲区，close 仍可能触发 RST。3 次重试是兜底，不是机制根治。`writing.await`（`:152`）没有超时；`connect`（`:110`）和写头（`:121`）也没有重试/超时。

最小修法：给 `writing.await`、写头、建连都加有限超时；记录尝试次数并在失败信息中区分“无状态行/超时/写错误”；把注释改为“把未读量降到 1 字节并用重试兜底”，不要声称接收缓冲区必为空。放行者应重复跑该用例验证稳定性。

### P2-5 SSE 默认仍有两条 30s 宿主轮询

`api/relay.rs:255-277`；`access.rs:155-164`

handler 返回的 `caller.revoked()` 与访问层 `cut_off_when_revoked` 的 `caller.revoked()` 是两条独立 future，默认都按 30s 查库。r2 只去掉了原先的第三条 `watch_session`，没有真正“消除双倍查库”。

最小修法：SSE 路由只保留一条撤销通道——例如让 handler 只返回 `pending` 并依赖访问层 `cut_off_when_revoked`，或让访问层跳过 SSE 并由 handler 统一处理；至少更新注释，避免“默认只等宿主通道”造成误解。

### P2-6 `30000` 边界仍会并联双查

`api/relay.rs:302`；`access.rs:21`

`100..=30_000` 包含 30000；此时 override 与宿主 `RECHECK_INTERVAL` 同为 30s，仍会双查且无任何加速收益。

最小修法：改为 `100..30_000`（或 `100..=RECHECK_INTERVAL.as_millis() - 1`），保留 100..29999 的有效区间；文档注明“严格快于宿主才启用”。

### P2-7 `set_webui_port` 注册晚于 WebSub worker 启动，且全局值不在停机复位

`server/app.rs:99-100`；`crates/biliup-cli/src/lib.rs:198-208,219`；`youtube_websub.rs:57-69,688`

`serve_on` 先 `RelayService::start()`（拉起 WebSub worker），后 `ApplicationController::serve()` 才登记面板端口。若 `youtube_websub_port` 恰好等于面板端口，worker 首次 tick 会先得到 EADDRINUSE，之后才看到“与 Web UI 端口相同”。测试进程多次启动 server 时，`WEBUI_PORT` 还可能保留上一轮端口。

最小修法：在 `serve_on` 拿到 listener 后、`relay.start()` 之前调用 `set_webui_port(listener.local_addr()?.port())`；停机时复位 `WEBUI_PORT`；`reconcile_listener` 对“同端口”和“EADDRINUSE”分别记录。

### P2-8 `start_session_worker` 在 spawn 前置位，spawn panic 会永久卡住守卫

`niconico_session.rs:221-235`

`SESSION_WORKER_STARTED.swap(true)` 在 `tokio::spawn` 之前；若 spawn 因 runtime 不可用等原因 panic，没有 `SessionWorker` 被创建，`Drop` 不会执行，标志永久为 true。

最小修法：先构造/校验 runtime，再置位；或用局部 `Drop` 守卫在 spawn 失败时复位；或使用 `Handle::try_current()` 提前判断。

### P2-9 `shutdown()` 与并发 `start()` 的 ready 窗口

`lib.rs:410-412`；`lib.rs:235-237`

`shutdown()` 在锁内 `take()` workers 后释放锁，但 `ready` 仍为 true；并发 `start()` 看到 `ready` 为 true 直接返回 Ok，不会重建 workers；随后 shutdown 把 `ready` 置 false，调用者误以为启动成功。

最小修法：在 take workers 的同一临界区设置 `ready=false` 或独立的 `stopping` 状态；`start()` 看到 stopping 时等待/拒绝；或使用生命周期互斥量。

### P2-10 `EnvVarGuard` 仍依赖全局 `SERIAL`

`relay_foundation.rs:329-352`；当前测试 `:387,431,565,605`

当前 4 个测试都拿 `SERIAL`，没有实际串值；但 `EnvVarGuard` 修改的是进程全局环境变量，未来新增测试若忘记 `SERIAL` 就会 flaky。

最小修法：保留 `SERIAL` 并在测试文件顶部写强制说明；或引入 `serial_test`/集中式 `TestGlobalGuard`，让环境变量与工作目录操作必须经过同一把锁。

## 4. 最终结论

**NO_BLOCK。**

未发现 P0/P1；r2 的 413/RST 测试、SSE 收口、Axum merge、端口登记、worker 守卫/锁外停机均有真实代码落点，未发现新回归或假 413。  
P2 主要集中在“测试证明力”和“残余测试隔离风险”，不阻塞本轮审查，但放行者应关注 restore 假绿、seed 后联网、413 残余 RST。

## 5. 给放行者的复核提示

1. **必须用同一 SHA 重跑建造者 verify**：本会话没有收到原始 verify 日志，无法绑定 `2a23793...` 与实际测试输出；请以该 SHA 重跑并保存完整命令、退出码、原始输出。
2. **重复跑 `relay_foundation`，重点 `relay_routes...`**：至少 20 次，观察 413/RST 是否仍偶发；当前 2MiB+1 仍有最后 1 字节未读的可能，3 次重试是兜底。
3. **单独验证 restore 用例不会因 404/500 假绿**：当前 `assert_ne!(413)` 不足以证明 restore 处理器接收了 3MiB；建议先补断言再放行。
4. **无网环境跑一次**：seed 后状态 worker 可能访问 B 站；若 CI 无网，确认测试不会因后台任务超时而 flaky。
5. **观察 SSE 数据库查询频率**：默认每条 SSE 仍有两条 30s `caller.revoked()`；若连接数多，确认数据库压力可接受。
6. **检查多实例/多次启动场景**：`WEBUI_PORT` 和 `SESSION_WORKER_STARTED` 是进程级静态；同进程多 server 不是支持场景，但测试重启序列要确认不复用旧端口/旧守卫。
7. **本轮未改任何文件**：只做 Git 锚点、diff 和源码只读检查；审查结束后未在 worktree 写产物。
