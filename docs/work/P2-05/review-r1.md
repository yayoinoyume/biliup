VERDICT: NO_BLOCK

## 一、双锚点与合规核验

| 项 | 审查开始 | 审查结束 | 结论 |
|---|---|---|---|
| `HEAD` | 3121b7d802684cc0832c4be33f44759079d6231a | 同左 | ✅ |
| `HEAD^1` | 3a8191c37e13a8b881b4e950eb9d7cafa2bf228f | 同左 | ✅ |
| `HEAD^{tree}` | 6c993c958f1b861894a3648b0839d0ea05e4a9eb | 同左 | ✅ |
| diff 指纹 | 426a41ee0569…5983 | 426a41ee0569…5983 | ✅ 未漂移，不作废 |
| `git status --porcelain` | 空 | 空 | ✅ |
| `git diff --check` | exit 0 | exit 0 | ✅ |

**指纹口径说明（必须留档）**：本机全局 `diff.algorithm=histogram`，直接 `git diff` 得 `4af7045b…`，与任务书的 `426a41ee…` 不同；`git -c diff.algorithm=myers diff` 与 `git diff-tree -p` 均得 `426a41ee…`，三次输出内容一致、仅 hunk 切分不同。因此**不是 sha_mismatch**，diff 内容零漂移。

- 白名单：18 个文件全部落入 8 条白名单；无 `Cargo.toml`/`Cargo.lock`/`app/**`/`tauri-app/**`/`fleet*.rs`。✅
- 署名：Author 与 Committer 均 `111715843+yayoinoyume@users.noreply.github.com`。✅
- 远端：`feat/relay-integration`=3a8191c、`task/phase2/P2-04`=3a8191c、`task/phase2/P2-05`=3121b7d、`master`=98370ec 未动。✅
- 输入未附建造者 verify 原始命令日志，本轮无法做 “verify 输出 SHA 与 diff SHA 绑定” 核验；不影响 diff 侧结论，放行者需自行绑定。

## 二、五大专项结论

### 专项 A：SSE 撤销断流（最高优先级）

1. **写法**：复用宿主 `AuthSession` / `Backend`，`caller.revoked()` 与自建 `watch_session` 并联（`relay.rs:241-297`），没有另建用户表或平行会话模型。
2. **未设 `BILISTREAM_SSE_RECHECK_MS` 时**：`sse_recheck_interval()` 回退 `access::RECHECK_INTERVAL`（30s，`access.rs:21`）。`/v1/relay/events` 的路由要求恰为 `RelayView`，`SessionWatch::still_valid`（`access.rs:81-99`）与 `watch_session` 的判定逐条等价。即每条 SSE 连接平白多一条 30s `get_user` 轮询，**双倍查库**，且默认并不“更短”。→ P2-1
3. **解析与钳制**：`0`、负数、非数字都被 `parse::<u64>` + `>0` 过滤，安全回退默认；`1` 无下限钳制，可造成每连接 1ms 的 SQLite 紧循环（仅在运维设置该 env 时）。→ P2-2
4. **`--auth` 关闭**：`auth_layer` 在 `app.rs:92` 无条件挂载，`AuthSession` extractor 可用；未登录时 `user=None`，`session_revocation` 直接返回 pending 的 host，无 panic、正常不断流。但若客户端带着模式切换前遗留的有效 cookie，`user` 会是 `Some`，该 watch 不检查 `caller.subject.auth_enabled`，用户被删/降权后会误断流。→ P2-3
5. **失效判定一致性**：改密/删除/停用/降权 → `get_user` 返回 None 或 hash 变或 `RelayView` 不满足，与 `SessionWatch::still_valid` 完全一致（同一 `Subject::user(...).can(...)`）。断流后 `take_until` 结束，broadcast receiver、keep-alive、`watch_session` future 随 body 一起 drop，无残留任务。
6. **裁决**：**非阻塞 P2**，不需要把 `access.rs` 纳入返工白名单。可在 `api/relay.rs` 内无害修复（见 P2-1/2/3）。

### 专项 B：64 条路由、权限矩阵与 Axum 0.8

1. **`GET /v1/relay/config` 实际是 `RelayView`**：`permissions.rs:477`（`if get` 分支）与 `:799-814` 测试断言；`POST` 才是 `RelayConfig`（`:518`，`if write`）。建造者报告第 3 节把它写成 “RelayConfig(GET+POST)” 是**报告笔误，代码与测试正确**。→ P2-10（文档）
   全部双方法/多方法路由逐条核对：`config`、`banned-keywords`、`player-filter`、`manage/areas`、`manage/channels` 均 GET=View / 写=Config；`niconico*` GET=View、POST=Control；`youtube*` 三方法=Config。无顺序遮蔽、无越权、无误拦。
2. **上游字节核验**：浅克隆 `yayoinoyume/bilistream@9fcf7cf6`（核完已删）。迁移的 64 条路由均能在上游找到对应（唯一新增 `/websub/youtube`），方法集合零差异；`niconico*`/`youtube*` 路径去掉前缀后 SHA-256 与上游逐条相等，无拼写错误。源码中显示的 `{{PASSWORD_*}}` 是工具输出脱敏层，文件字节一致。
3. **Axum 0.8 模板**：`relay.rs` 注册字符串、`permissions.rs` match 模式、矩阵测试三处的 `{id}/{name}/{platform}` 完全一致；`MatchedPath` 返回模板路径，能命中 `relay_permission`；无旧 `:param` 残留。
4. **扫描与挂载**：`every_registered_route_is_classified` 已纳入 `api/relay.rs`（`permissions.rs:581`）。`api::relay::router()` 在 `with_optional_auth` 之内（`app.rs:82→87`），但**先于 `fleet.guard` merge**（`app.rs:86`），形式上经过了 fleet 三层中间件；实测三条中间件对 `/v1/relay/*` 都是路径过滤后的 no-op（`guard.rs:169-173`、`capture.rs:22-29`、`revoked.rs:341-347`），当前无功能影响。→ P2-5
   `/v1/relay/health` 仅 `relay.rs:32` 一处；`websub_router` 仅一条且在 `with_optional_auth` 之外（`app.rs:89`）；48MiB 仅 `storage/restore`（`relay.rs:160-165`）；`/cluster/*`、`/update/*`、`/setup/login`、旧登录/登出均未挂载（脚本比对）；`use-me.ts:26-28,57-59` 权限名契约未破。

### 专项 C：WebSub 公开入口

`youtube_websub.rs` 仅把 `get/post` 抽成 `callback_method_router()`，`verify_token`、`X-Hub-Signature` 常量时间 HMAC、256KiB `DefaultBodyLimit` 全部保留在同一 MethodRouter 上，未削弱。偏差 #3 的证明链**成立**：登录墙存在时 GET 会 401 而非 404；300KiB POST 若被登录墙拦截会是 401，而全局默认 2MiB 不会拦 300KiB，得到 413 只能来自 WebSub 自己的 256KiB 层；无签名 POST 401 直接证明 HMAC 生效。

### 专项 D：8 个 Worker 与停机

- **偏差 #1 判定：干净等价**。`RelayInitConfig` 是 pub 结构体字面量，加字段会破坏白名单外的 `tests/phase1_lifecycle.rs`；builder flag 只影响是否启动 worker。生产唯一启用点 `service_register.rs:121`；`streamers.rs:217` 是测试 fixture，不提供面板。
- 8 个 worker 全部在 `lib.rs:165-192` 接入；`shutdown` 顺序为 workers → monitor → history → storage（`lib.rs:407-463`），满足“worker/monitor 先于 history/storage”；`take()` 幂等，重复 `shutdown` 安全；`start→shutdown→start→shutdown` 有单测（`lib.rs:632-654`），每个句柄 Drop 都 abort 并复位标志。
- 空配置零外网：8 个 worker 都先 `load_config()`，空配置因缺 `config.json` 返回 Err（`config.rs:1001-1008`），各自 debug + sleep，无请求。`ServiceRegister::new` 只设 bool，无 `block_on`/spawn，无嵌套 panic 风险。
- `niconico_session` / `SessionStatus` 提升 pub 安全：字段私有、仅 Serialize，无凭据字段。
- P2：`start_session_worker()` 没有 `STARTED` 单例守卫，与其余 7 个 worker 语义不一致；同进程第二个启用实例会多一个 60s 轮询（空配置不联网）。→ P2-6

### 专项 E：P2-04 r2 遗留清理与测试真实性

- danmaku 全局锁：唯一操作弹幕全局状态的测试已加 `lock_test_global`（`danmaku.rs:1930`），Drop 复位在锁内。✅
- `compat/cluster.rs`：`else if` 分支补日志、Phase 3 注释、离线单测断言“门闸翻转 + 停止信号”，测试拿同一把全局锁。✅
- `config.rs::mutate_document`：只把 `storage::global()` 移入 `spawn_blocking`，真正的读写本来就在 `mutate_stored_document` 的 `spawn_blocking` 内，无嵌套、无新增阻塞。✅
- `setup::check_login_status`：`spawn_blocking` + JoinError/IO 错误均 500，只回 bool 与固定文案，不泄露凭据；单测覆盖未登录→写入→已登录。✅
- `#[allow(dead_code)]`：拆了 3 个函数级标记，但 `niconico_session.rs:1`、`youtube_websub.rs:1` 仍是文件级 allow，掩盖死代码。→ P2-8
- 集成测试：全离线（只连 127.0.0.1）、密钥落 tempdir 并对比真实 `$HOME` 前后一致、无 `#[ignore]`；413/401/404/断流都是语义断言。但矩阵断言用 `!=401 && !=403`，404/500 也会过；未挂载用例路径不精确；48MiB 只测了 3MiB。→ P2-9

## 三、问题清单（全部 P2，不阻塞）

| 编号 | 位置 | 事实 | 最小修法 |
|---|---|---|---|
| P2-1 | `relay.rs:252-297`；`access.rs:89-99,155-166` | 未设 env 时与宿主 `SessionWatch` 完全同频同判定的第二条 30s 轮询，每条 SSE 双倍查库；注释所称“更短复查”默认不成立 | 未设置 env 时直接返回 `caller.revoked()`；或删除 `watch_session`，仅保留 `sse_stream_until(..., caller.revoked())` |
| P2-2 | `relay.rs:284-291` | `1` 会变成 1ms 紧循环查库；0/负数/非数字已安全回退 | `.filter(|ms| (100..=30_000).contains(ms))`，上下限写进注释 |
| P2-3 | `relay.rs:253-256` | `--auth` 关闭时若带旧有效 cookie，`user` 可能 Some，watch 会在该用户删/降权后误断流；未检查 `auth_enabled` | `if !caller.subject.auth_enabled { return host; }` |
| P2-4 | `permissions.rs:608-613` | 扫描器用 `any(is_some)`，多方法路由其余方法漏登记会静默落 AdminOnly（更严格、非越权），测试不报警 | 对每个注册方法断言 `is_some()`，或复用 relay 矩阵测试的逐方法断言 |
| P2-5 | `app.rs:82,86`；`guard.rs:169-173`、`capture.rs:22-29`、`revoked.rs:341-347` | relay router 在 `fleet.guard` 之前 merge，形式上经过三层 fleet 中间件；当前均为路径过滤 no-op | 把 `merge(relay::router(...))` 移到 `fleet.guard(...)` 之后、`with_optional_auth` 之前 |
| P2-6 | `niconico_session.rs:215` | `start_session_worker()` 无 `STARTED` 守卫，与另外 7 个 worker 不一致；多实例会重复轮询 | 加 `static STARTED: AtomicBool` + Drop 复位，返回 `Option<SessionWorker>` |
| P2-7 | `lib.rs:409-412` | `if let Some(workers) = lock(...).take()` 的 guard 存活到 if-let 结束，`workers.stop()` 在持锁期间执行；当前 worker Drop 不取该锁，无死锁 | 先 `let workers = { lock(&self.inner).workers.take() };` 再 stop |
| P2-8 | `niconico_session.rs:1`、`youtube_websub.rs:1` | 已全量挂载的模块仍保留文件级 `#![allow(dead_code)]`，掩盖未使用告警 | 移除文件级 allow，按需局部标注 |
| P2-9 | `relay_foundation.rs:366,391,420,426,438,460-483` | 角色断言 `!=401 && !=403`，404/500 也过；未挂载用例 `/v1/relay/cluster/v1/history` 少 `/clean`；48MiB 只测 3MiB；env 失败时不清理 | 矩阵内断言 2xx；用上游真实路径；补 47/49MiB 边界；env 用 Drop 守卫 |
| P2-10 | 建造者报告第 3 节 | 把 `/config` 写进 RelayConfig(GET+POST)，与代码不符 | 改为“GET=RelayView，POST=RelayConfig” |

## 四、未覆盖边界

- 改密、停用、删用户、Admin→Viewer / Operator→Viewer 降权后的 SSE 断流（只测了 `logout-all`）。
- `--auth` 关闭时的 SSE 建流与断流行为。
- `/v1/relay/youtube*`、`PUT/DELETE /manage/*` 的三角色实际请求；`/setup/login`、`/cluster/*`、`/update/*` 全部 404。
- 48MiB 上边界与 49MiB 拒绝。
- 真实联网转播/推流、10 秒停机超时真实等待分支、非 Linux 目标编译（P2-05 范围外）。
- 真实浏览器下 `use-me` 权限点与前端按钮联动。

**结论：NO_BLOCK。P0=0，P1=0，P2=10；无阻塞项。**