VERDICT: BLOCK

## 1. 审前 / 审后校验（同一 SHA，无漂移）

| 项 | 审前 | 审后 |
|---|---|---|
| `HEAD` | `2a7acc5885ee08f042df69364d8ac61159f546fd` | 同 |
| `HEAD^1` | `353a8872c7bccea494af44948fb3e1f141acced6` | 同 |
| 全量 diff SHA256 | `4b90f6484595733bfafd058a14e35d44af209515e577a3b2eda296545551c0ee` | 同 |
| 增量 diff SHA256 | `ed6d0aadde8aa350bd0c64bb26ede87e5eda63b11c57926cc4b6edc7ad73b74c` | 同 |
| `git status --porcelain` | 空 | 空 |
| `git diff --check BASE..HEAD` | exit=0 | exit=0 |
| 白名单 | 25 文件全部在 `crates/biliup-relay/src/**`，越界 0 | 同 |
| `Cargo.toml` / `Cargo.lock` | 零改动 | 同 |
| 作者 / 提交者 | 均 `111715843+yayoinoyume@users.noreply.github.com` | 同 |

增量 4 文件、+162/−9，与任务书指纹一致。未执行任何 `cargo` / `npm` 命令（验收归放行者）。仅做过只读探测命令（`git`、`rg`、`ffmpeg --version`、`yt-dlp --version`）。临时比对文件写在 `/tmp`（越出本项目目录，属流程瑕疵），已删除。

## 2. r1 打回项闭合核验表

| 项 | 结论 | 证据 |
|---|---|---|
| **P1-1** 历史写入 → SSE 断链 | **已闭合** | `history/mod.rs:770` 改为 `webui::events::publish(HISTORY)`；`app_state.rs:166-171` 先 `inner.events.send` 再转发 `ui_events::publish(kind)`，SSE 订阅者与旧 `ui_events` 订阅者都收到；新测试 `history/relay_tests.rs:266-307` 走 `SessionGuard → 写入线程 → AppState::publish → SSE body`，且 `storage::lock_test_global()`、TempDir、10s 截止；`last_pub=0`（`history/mod.rs:678`）使首次提交立即发布，无 5s 空等 |
| **P1-2** `get_deps_status` 阻塞 worker / 子进程回收 | **机制已闭合，但探测参数错误（见 P1）** | `logs.rs:99` `spawn_blocking`；`:61-63` 三个 `Stdio::null()`；`:66-69` 超时 `kill()`+`wait()` 回收；spawn 失败 `:60-62` 返回 false。缺陷不在机制，在 `:59 .arg("--version")` |
| **P2-4** watch 通道关闭忙循环 | **已闭合** | `events.rs:114-121` `changed.changed()` 返回 `Err` 立即 `return None`；`sse_stream` 签名未变（`:88-96`）；新测试 `events.rs:276-299` 用真实 `sse_stream_with` + 真实 watch sender drop，1s 内断流 |
| **P2-9** 测试对照表 5/22 与 17 条去向 | **数量对、去向有错漏** | 上游 `api/mod.rs` 22 条，本仓 5 条，缺 17 条，逐条比对无静默删测、无新增 `#[ignore]`。但 ① `monitor_target_reload_needed_only_for_enable_or_enabled_channel_change` 的被测函数已在本卡 `stream_control.rs:794`，却被归到 P2-04；② `stream_control` 缺 3 条路由测试未列明；③ `history` 缺 2 条未列明（详见 P2-2/P2-3/P2-4） |
| 合规 | 通过 | 白名单、Cargo 零改动、署名、`webui/state.rs` 未改（r2 4 文件不含它） |

## 3. 规格轴

- 目标（迁入第一批 API/worker、SSE、流列表、历史、日志）基本达成；r2 三处修复方向正确。
- 做少/偏：`stream_control` 11 条原生测试只迁 7 条（缺 3 条路由测试）；`history` 9 条只迁 7 条（缺 2 条）。缺的 5 条延后理由成立（依赖 P2-05 鉴权中间件 / Phase 3 peer 路由），但**报告未逐条列明去向**，违反任务书「绝不静默丢弃」。
- 归类错位：`monitor_target_reload_needed` 已在本卡核心路径，其单测被推给 P2-04。

## 4. 标准轴

### P0：0

### P1：1

**P1-1 `get_deps_status` 对 ffmpeg 永久误报不可用，`ready` 恒 false**

- 位置：`crates/biliup-relay/src/webui/api/logs.rs:59`（`.arg("--version")`）、`:86`（`probe(Path::new("ffmpeg"))`）、`:93`（`ready: ffmpeg && (...)`）。
- 我跑出的证据（本机已装 ffmpeg 9.0.2）：

```
$ ffmpeg --version >/dev/null 2>&1; echo exit=$?      → exit=8
$ ffmpeg -version   >/dev/null 2>&1; echo exit=$?      → exit=0
$ yt-dlp --version  >/dev/null 2>&1; echo exit=$?      → exit=0
```

- 因果链：`probe_with` 只认 0 退出（`:65`）→ `ffmpeg --version` 恒非 0 → `ffmpeg=false` → `ready=false`。即使 ffmpeg 已安装，面板永远显示依赖未就绪。
- 现有测试抓不到：`deps_probe_is_read_only_and_reports_executables_only`（`:130-162`）只用自建 `probe-ok.sh` 验证通用逻辑，从未验证 ffmpeg 的真实参数。
- 后果：任务书 3.4.7「只读探测 ffmpeg/yt-dlp/streamlink 是否可执行」未达成；建造者「deps 探测已测试」的自述不成立。
- 最小修法：`probe_with(program, args: &[&str], timeout)`；ffmpeg 传 `["-version"]`，yt-dlp/streamlink 传 `["--version"]`；补一条真实 ffmpeg 探测断言（可用 `if 有 ffmpeg` 条件分支，不引入 `#[ignore]`）。

### P2（不阻塞，但需处理）

1. **`get_deps_status` 无缓存/节流**（`logs.rs:85-99`）：最坏 3×2s=6s 占 1 个 blocking 线程，每次请求都重探测，并发洪水可耗尽 blocking 池。评级依据：当前无任何 router 挂载（grep `get_deps_status` 仅定义与测试命中），P2-05 接线前不可达；接线后若公网暴露须先加 60s 缓存或单飞。**修法**：`OnceLock<Mutex<(Instant, DepsStatus)>>` 60s 缓存。
2. **`monitor_target_reload_needed` 零覆盖 + 归属错位**：函数已在本卡 `stream_control.rs:794`，被 `:809`/`:820` 调用；上游单测（`mod.rs:304`）被 r2 归入 P2-04，但 P2-04 是 config/crop/qr，函数却在本卡。**修法**：本卡补 6 组断言单测，或报告明确写「P2-04 补测」并在此卡加最小断言。
3. **`stream_control` 3 条路由测试未列明**：缺 `priority_release_route_requires_browser_auth_and_same_origin`、`priority_release_has_no_public_route`、`priority_release_router_success_and_stale_credentials_are_isolated`（依赖 `auth.browser_mutation_allowed`，属 P2-05）。**修法**：报告补列「→ P2-05，带上游行号」。
4. **`history` 2 条测试未列明**：缺 `cluster_clean_route_is_members_only_and_post_only`、`clean_reason_speaks_the_dashboard_wording`（依赖 `PeerCallError`/peer 路由，属 Phase 3）。**修法**：报告补列「→ Phase 3」。
5. **超时测试可能留孤儿孙进程**（`logs.rs:164-207`）：脚本 `/bin/sh` 里 `sleep 30`；若 `/bin/sh` 是 bash，`kill()` 只杀 shell，`sleep 30` 变孤儿存活约 30s；测试只校验 `$$` 无法发现。**修法**：脚本改 `exec sleep 30`。
6. **新 SSE 测试失败路径泄漏后台任务**（`relay_tests.rs:266-307`）：断言 panic 前未 `relay.shutdown()`，失败时在共享进程留下 `history-writer` 线程与临时库，可能污染后续用例。**修法**：先 shutdown 再断言，或用 Drop 兜底。
7. **`AppState::publish` 注释说反**（`app_state.rs:167-169`）：「P2-03 的 SSE 只订阅 ui_events」与事实相反（SSE 订阅 `inner.events`，ui_events 是遗留总线）。**修法**：改正注释。
8. **两个后台 worker 无生产调用方**：`start_status_refresh_worker`（`status.rs:61`）、`start_stream_list_worker`（`stream_list/mod.rs:437`）只有定义与 Drop，无 `RelayService` 接线、无启动/停止测试；任务书 3.5.2 要求可被安全启动。**修法**：接线并持有句柄，或在报告标为后续接线项。
9. **`probe_with` 把 `try_wait` 的 `Err` 并入超时分支**（`logs.rs:66-69`）：`EINTR` 等瞬时错误会直接杀进程判 false。**修法**：拆 `Err(error)` 分支并 `tracing::debug!`。

## 5. 条件模式

- **证据真实性：已触发。** 建造者自述「deps 探测与无自更新已测试」，我核对代码与真实 ffmpeg 后，探测对 ffmpeg 不成立（P1-1）。结论：自述的「已测试」不能作为该端点正确的证据。
- **决策一致性：未触发**（r2 未改公共接口/数据模型；4 文件改动均为内部实现与测试）。

## 6. 两轴总结

规格轴：主体达成，测试迁移有 5 条未列明去向、1 条归属错位（P2）。
标准轴：1 条 P1（ffmpeg 探测永久误报），其余 9 条 P2；r1 两条 P1 中 P1-1 已闭合、P1-2 机制闭合但参数错误，P2-4 已闭合。

**结论：BLOCK。** 最小放行条件：修掉 P1-1（ffmpeg 用 `-version` 并补真实断言），其余 P2 可登记不阻塞。