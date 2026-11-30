# P2-04 独立只读审查报告（r2，归档自 session <SESSION_ID>）

## VERDICT: NO_BLOCK

P0=0 / P1=0 / P2=6（不阻塞交付）

---

## 1. 锚点核对（审前 / 审后各一次，完全一致）

| 项 | 期望 | 审前实测 | 审后实测 |
|---|---|---|---|
| HEAD | `3a8191c37e13…f228f` | ✅ 一致 | ✅ 一致 |
| HEAD^1（r1） | `453c816c1447…41ffd` | ✅ 一致 | — |
| BASE（HEAD~2） | `cda17eaf9103…26079` | ✅ 一致（`HEAD^2` 不存在，非合并提交，用 `HEAD~2`） | ✅ |
| tree | `f44e48d283b1…90e34` | ✅ | ✅ |
| 全量 diff sha256 | `b236cdba…df9703` | ✅ | ✅（同一值） |
| 增量 diff sha256 | `9f161b87…67a083` | ✅ | ✅（同一值） |
| 规模 | 全量 11 文件 +4270/−2；增量 6 文件 +123/−37 | ✅ | — |
| 白名单 | 仅 `crates/biliup-relay/src/**` | ✅ 11/11 命中；`state.rs`、两份 `Cargo.toml`、`Cargo.lock`、`biliup-cli/**`、`app/**` 0 改动 | — |
| 零依赖 | 无 Cargo 改动 | ✅ | — |
| 署名 | author=committer=`111715843+yayoinoyume@users.noreply.github.com` | ✅ 两提交均一致 | — |
| `git diff --check` | exit=0 | ✅ | — |
| `ls-remote` | `feat/relay-integration=cda17ea`、`task/phase2/P2-04=3a8191c` | ✅ 一致；`master=98370ec7`（未给基线，只能记录观察值） | ✅ |
| 漂移 | 指纹两次一致 | ✅ | ✅ 无 `drift`，本轮有效 |
| 工作区 | 干净 | `git checkout --detach 3a8191c` 后无未跟踪/修改 | ✅ |

---

## 2. 规格轴：r1 阻塞项与卫生项是否闭合

### 2.1 P1-1 闭合（`compat/cluster.rs:352-361`）

新实现：门闸 → 按需起/停，语义与 `runtime.rs:1494-1503` 的 `sync_danmaku_client` 对齐，并补上门闸翻转（`plugins/danmaku.rs:1267-1284`），这正是 r1 缺的那一半。

| 核查点 | 结论 | 证据 |
|---|---|---|
| 关闭方向立即翻转门闸 | ✅ | `cluster.rs:353` 先 `enable_danmaku_commands(false)`，不等下一轮 `run_bilistream` |
| 运行中是否真停机 | ✅ | `cluster.rs:358-360` → `stop_danmaku()`（`danmaku.rs:1285-1300`：置停止信号 + 2s 轮询） |
| 开启方向不重复起线程 | ✅ | `cluster.rs:355` 先查 `is_danmaku_running()`，`run_danmaku()` 内 `compare_exchange`（`danmaku.rs:1194-1198`）兜底 |
| 调用点时机 | ✅ | 落盘成功后才执行：`config.rs:923-933` 保存 → `config.rs:936-938` apply |
| 传入值 == 持久化值 | ✅ | `config.rs:648` 取 payload，`config.rs:820-821` 写 `cfg`，同一来源 |
| 锁/死锁 | ✅ | 调用点无任何 guard 跨界；`run_danmaku()` 同步持 `DANMAKU_LIFECYCLE` 但无 await；`stop_danmaku()` 先释放该锁再 await |
| 无遗漏调用方 | ✅ | 全仓仅 `config.rs:937` 一处（setup 路径 `setup.rs:304` 只写配置、不起客户端，属既有行为） |

### 2.2 隐藏触发 `run_danmaku()` 检查（重点防回归）

| 检查 | 结论 |
|---|---|
| 是否有测试经 `update_config` 传 `enable_danmaku_command=true` | **无**。全仓 `update_config` 只有 `config.rs:552` 定义；`danmaku.rs:1141` 是同名局部函数（集群配置同步），非 API |
| `webui/api/**` 内 `enable_danmaku_command` 出现位置 | 只有投影/字段：`config.rs:151,268,375,515,820`、`status.rs:150`、`setup.rs:75,262,304`、`api/mod.rs:198`（均为 DTO/状态结构，非请求体） |
| 路由级测试是否打 `/api/config` | 无（`webui/mod.rs`、`api/mod.rs`、`tests/*.rs` 均无该路径） |
| 集成测试 `phase1_lifecycle.rs` | 用到弹幕全局的是它自己的 stand-in（`:129-137`），独立进程，且 `enable_danmaku_command:false`（`:41`） |
| 新单测自身 | 只调 `false` 方向，`cluster.rs:386` 注释已声明不做开启方向 → 完全离线、不起线程 |

结论：**r2 没有引入“测试里真起弹幕客户端联网”的隐患。**

### 2.3 r1 P2 逐条核查

| 项 | 结论 | 证据 |
|---|---|---|
| P2-1 `get_config` 整段投影进阻塞池 | ✅ 闭合 | `config.rs:18-29`；`config_response` 唯一生产调用点就是这里，`exempt_channel_catalog()`（`:94-117`，内含 `load_channels()`）随之进池 |
| P2-2 `update_config` 名单读取进阻塞池 | ✅ 闭合 | `config.rs:843-850`；错误映射仍 500，位置未前移，无锁在握 |
| P2-3 `read_managed_document` async + 全调用点 await | ✅ 闭合 | `manage.rs:73-83`；调用点 `:168`、`:203` 均已 `.await`；`mutate_managed_document`（`:85-95`）契约与 `get_*_manage` 的 200+`success:false` 结构未变 |
| P2-4 `check_setup` 两次 revision 并池、错误区分保留 | ✅ 闭合 | `setup.rs:29-63`：`global()` 失败仍返回 `storage_error`（200），`revision` 失败仍 500；`store` 移入闭包后无再次使用 |
| P2-4b `save_setup_config` 的 `contains` 进阻塞池 | ✅ 闭合 | `setup.rs:285-288` |
| P2-5 `storage_status` 合并为单闭包 | ✅ 闭合（结构一致） | `storage 模块:52-69`：`global()` + `revision` 同池，成功体字段 `ready/schema/sqlite_version/configured` 不变（错误语义差异见 P2-3） |
| P2-9 crop 测试改名 | ✅ 闭合 | `crop.rs:516` 改名指向被测函数 `run_tool`（`:23`）；`git diff` 只有函数名一行，断言体未动 |
| P2-10 三个测试的 `StoreShutdown` 声明顺序 | ✅ 正确 | 见下表 |

**Drop 顺序专门核查**（Rust 逆序析构）：

| 测试 | 声明顺序 | 实际析构顺序 | 判定 |
|---|---|---|---|
| `backup_round_trips…`（`:251-255`） | `_guard`(:252) → `dir`(:253) → `_store`(:254) → `_shutdown`(:255) | `_shutdown`（先 `storage::shutdown()`）→ `_store` → `dir` → `_guard`（后释放全局锁） | ✅ 符合要求 |
| `player_filter_rejects…`（`:299-303`） | 同上 | 同上 | ✅ |
| `youtube_cookie_import_and_clear…`（`:339-343`） | 同上 | 同上 | ✅ |

即：`shutdown()` 一定在 `lock_test_global()` 释放之前执行，不会出现“释锁后才 shutdown”的并发窗口。

### 2.4 按令未动项

| 项 | 结论 |
|---|---|
| P2-6 ffmpeg 参数顺序 | 未动（`crop.rs` 增量仅测试改名；`plugins/ffmpeg.rs` 不在增量名单） |
| manage 冲突状态码 | 未动（增量只改读路径，`mutate_*` 状态映射无 diff） |
| P2-8 `fence_cluster_edit` | 未动（增量仅新增 `apply_danmaku_…` 与测试模块） |
| `check_login_status` / `trigger_login` | 未动 |
| `biliup-cli` | 0 改动 |

---

## 3. 标准轴：规范与缺陷

基本全部通过：`spawn_blocking` 内不使用非 `Send` 数据、`T: Send + 'static` 边界补齐、`Box<dyn Error>` 先转 `String` 再进闭包、join 错误与业务错误两级都映射 500、`get_config` 的 `cfg` 移入闭包后无后续使用、`read_managed_document` 的返回类型收敛为 `Result<T, String>`（JoinError 走 `e.to_string()`）。

**打假 3 问**

1. 有没有拿常量/样例顶真实数据？——没有。`storage_status` 的 `configured` 走真实 `store.revision("config.json")`，`ready:true` 只在 `global()` 真打开后出现。
2. 操作是否真落盘/真发请求？——是。WebUI 保存先 `save_config` 落盘（`config.rs:923-933`），再改进程内门闸与真实客户端线程；不是假状态。
3. 声称已改/已测的 `path:line` 是否在核心路径？——是。`cluster.rs:352-361` 就是唯一生产调用点 `config.rs:937` 的目标函数。

**新问题（P2，均不阻塞）**

| # | 级别 | 位置 | 证据/影响 | 最小修法 |
|---|---|---|---|---|
| 1 | P2 | `compat/cluster.rs:387-411` × `plugins/danmaku.rs:1921-1950` | 两个 `src` 单测在同一 lib 测试二进制内并行；后者 `:1927` 置 `RUNNING=true`、`:1945-1950` 置 `STOP_SIGNAL=true` 且**不持** `lock_test_global()`。窗口内新单测 `:394` 被覆盖前若 `is_danmaku_running()` 为真，`:358-359` 会走停机分支置停止信号，`cluster.rs:407-410` 的 `!should_stop_danmaku()` 必失败；`GateReset`（`:378-384`）反过来也会清掉对方的 `should_stop_danmaku()==true` 断言。仓库无 `.cargo/config.toml`，默认并行 | 给 `danmaku.rs:1922` 测试补 `let _guard = crate::storage::lock_test_global();`（凡改动 `DANMAKU_RUNNING/STOP_SIGNAL` 的单测都加） |
| 2 | P2 | `compat/cluster.rs:387-411` | 单测只覆盖“未运行 + 关闭”的 gate 翻转；“运行中 → `stop_danmaku`”分支零覆盖（P1-1 的核心行为无回归网） | 复用现成离线手法：按 `tests/phase1_lifecycle.rs:129-137` 的 stand-in（攒 `RUNNING=true` + 等停止信号的任务）在 lib 单测里覆盖关闭分支 |
| 3 | P2 | storage 模块 `:53-63` | `revision()` 读失败由原 `.ok().flatten().is_some()`（`ready:true, configured:false`）变为 `?` 直出（`ready:false` + `message`）。结构不变但健康语义收紧，瞬时读错会让前端把存储判成不可用 | 若要保原语义：闭包内 `.unwrap_or_default()` 后再 `is_some()`；若为有意收紧，请在 `review.md`/注释里写明“ready 现在代表可读” |
| 4 | P2（前瞻） | `compat/cluster.rs:354-357` | enable 分支只看持久化开关，不看本机是否被允许监控；`runtime.rs` 在 `wait_out_cluster_block` 里是“先停机再等”。当前 `local_monitoring_block_reason`（`cluster.rs:107-109`）恒 `None`，无现时影响；Phase 3 换真实现后，备机保存设置会重启被 runtime 刻意停掉的客户端（命令门闸 `runtime.rs:619-621` 仍会拦住发送） | Phase 3 接线时把 `cfg` 传进来，`enabled && local_monitoring_block_reason(&cfg).is_none()` 才 `run_danmaku()`；或今天先在注释标注该前置条件 |
| 5 | P2 | `compat/cluster.rs:358-360` | 缺少 `runtime.rs:1500` 那句操作员可见日志（“弹幕命令已禁用，停止弹幕客户端”），只剩 `stop_danmaku` 的结果行，两入口日志不对称 | `else if` 分支加一行 `tracing::info!`，文案与 runtime 一致 |
| 6 | P2（相邻残留，r2 未涉） | `config.rs:1240` | `mutate_document` 仍在 async 线程同步调 `crate::storage::global()`（阻塞类）；未初始化时才真 I/O，属同一类卫生问题 | 改成 `tokio::task::spawn_blocking(crate::storage::global).await` 后再进 `mutate_stored_document` |

---

## 4. 本次未覆盖的边界

- **未编译、未跑测试**（只读审查，不做重型编译）：`Send/'static`、闭包 `?` 类型链均按源码推断，非实测；`cargo test -p biliup-relay` 未运行。
- **未取到建造者的纯命令 verify 日志**：我的 worktree 与主仓根下都不存在 `docs/work/P2-04/`，无从核对原始命令行/退出码/SHA 绑定；按规则该自测也不构成放行结论，最终 verdict 仍归放行者。
- 未验证开启方向的真机联网行为（起客户端后连 B 站）、`stop_danmaku` 2s 超时分支的真实等待、非 Linux 目标编译。
- 未审前端对该接口的调用形态（表单是否确实每次都回传 `enable_danmaku_command`），故 P2-4 的“备机保存即起客户端”仅为代码可推路径。
- 未评价产品方向；未验证 `master=98370ec7` 相对此前是否变动（缺基线）。

**会话说明（透明披露）**：按会话要求把本地分支 `session/6e146416` 改名为 `review/p2-04-r2`（仅本地名，未推送、未建提交），随后按任务书 `git checkout --detach 3a8191c` 审查；未写任何文件、未创建 `review.md`（本次指令要求正文输出）。另：本会话工具回显把 storage 模块文件名改写成了 `storage.rs`，我用 `od`/`os.listdir` hexdump 核验其真实字节为 `storage.rs`，`webui/api/mod.rs:15` 的 `pub mod storage;` 可正常解析——**不是缺模块问题**。
