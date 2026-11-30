VERDICT: BLOCK

## 1. 绑定信息

- 受审 SHA：`5a3f4665f25b4b1a22587e4cbbe14e71ea0a73a3`
- 基准 SHA：`f694b99dfd1f4153fa1e8d034bcd34d95def3e39`
- `git merge-base`：`f694b99dfd1f4153fa1e8d034bcd34d95def3e39`，符合
- 审前 diff 指纹：`281308d5da4020bd8c38511af1d42166ddcda5744722897a60c425cd13a7ac31`
- 审后 diff 指纹：`281308d5da4020bd8c38511af1d42166ddcda5744722897a60c425cd13a7ac31`，一致，无 drift
- `git status --porcelain`：空；`git diff --check`：退出码 0
- 审查方式：只读静态审查，未运行 `cargo`/测试，未修改仓库。建造者的 verify 原始日志未出现在本 worktree，故本报告不引用任何测试数字或警告数字。

## 2. 问题计数

- P0：0
- P1：2
- P2：6
- 结论：`BLOCK`

## 3. 规格轴

### P1-1 `shutdown()` 的条件停机丢失引擎所有权

文件：`crates/biliup-relay/src/lib.rs:175-183`、`crates/biliup-relay/src/lib.rs:190-195`

因果链：

1. `stop_monitor_loop()` 从 `Inner` 中 `take()` 掉 `monitor`，只发送停止信号并等待线程，返回 `true`；它本身不调用 `stop_danmaku()` / `graceful_shutdown()`。
2. `shutdown()` 只有在**本次调用**的 `stop_monitor_loop()` 返回 `true` 时才执行这两项清理。
3. 因此，如果 Phase 2 按任务书提供的显式入口先调用 `stop_monitor_loop()`，再调用 `shutdown()`，第二次 `stop_monitor_loop()` 返回 `false`，`stop_danmaku()` 和 `graceful_shutdown()` 都被跳过。
4. `RelayService` 没有 `Drop`；`Monitor` 也没有 `Drop`。在监控循环运行期间直接 drop `RelayService` 时，`JoinHandle` 被 detach，`watch::Sender` 被丢弃，监控线程会在 `lib.rs:161-162` 的 `_ = stopped.changed() => {}` 分支退出，但 `lib.rs:149-170` 的闭包内没有任何引擎清理，弹幕线程和 ffmpeg 子进程可能继续存在。

这违反任务书第 3.3 条“通知并等待可选监控任务停止（如有）→ `stop_danmaku().await` → `graceful_shutdown().await` → 释放存储句柄”的顺序语义。

最小修法：把 `stop_danmaku().await` 和 `graceful_shutdown().await` 放进监控线程 `select!` 结束后的同一闭包内（上游 `launch.rs:433-434` 的做法），或在 `Inner` 中保留不可被 `stop_monitor_loop()` 清掉的 `engine_owned` 标志，让 `shutdown()` 按该标志清理；同时为 `RelayService`/`Monitor` 增加 drop 兜底，至少发送停止信号并保证清理闭包执行。

### P1-2 集成测试声称验证停机，但实际没有启动引擎

文件：`crates/biliup-relay/tests/phase1_lifecycle.rs:63-64`、`:104-110`、`crates/biliup-relay/src/lib.rs:191-195`

因果链：

1. 测试只调用 `RelayService::start()`，从未调用 `spawn_monitor_loop()`，所以 `Inner.monitor` 始终是 `None`。
2. 第 104 行调用 `shutdown()`；`lib.rs:191` 的 `stop_monitor_loop()` 返回 `false`，第 192-195 行的清理分支不会进入。
3. 第 109-110 行断言 `!is_ffmpeg_running()`、`!is_danmaku_running()`，但这两个条件在“从未启动引擎”的测试进程里天然为真，无法证明 `shutdown()` 真的停止了任何东西。
4. 测试文件第 103 行注释和任务书第 3.3 条声称验证“停弹幕、停推流”，实际是空验证。

最小修法：用测试专用的可控监控/假 ffmpeg 会话，让测试先启动一个可观测的引擎，再调用 `shutdown()`；或者如果 Phase 1 无法在不触网的前提下启动真实引擎，就不要在该测试中声称覆盖停机，应明确标注未覆盖并另设可注入的测试入口。

### 规格轴其余检查

- 白名单：全部改动均在 `crates/biliup-relay/src/**` 与 `crates/biliup-relay/tests/**`；`Cargo.lock`、根 `Cargo.toml`、`crates/biliup-relay/Cargo.toml`、`biliup-cli`、`app`、`tauri-app` 零改动。
- `compat/priority.rs` 已删除；`config.rs:1092` 已切到 `crate::plugins::priority::clear_prefetched_playable_stream()`，全仓无旧桩引用。
- `runtime.rs` 与上游 `bilistream@9fcf7cf6` 的差异仅 81 行：去掉 `launch.rs`、调整可见性、空 `init_logger`、`wrap_display_width` 替换；53 个测试与上游数量一致，未发现测试删减或断言弱化。
- 全 `crates/biliup-relay` 零 `textwrap`、零 `winapi`/`windows-sys`、零 `#[ignore]`；`runtime.rs` 零 `current_exe()`/`global_paths()`；`lib.rs` 无 crate 级 `#![allow]`。
- `wrap_display_width` 不会死循环或 panic：`max_width` 先 `max(1)`，循环按 `chars()` 前进。但 `max_width == 1` 时单个 CJK/emoji 字符仍会让该行显示宽度达到 2；这是排版溢出，不是死循环，见 P2-4。

## 4. 标准轴

### P2-1 `spawn_monitor_loop` 是一次性启动，早期退出后无法重启

文件：`crates/biliup-relay/src/lib.rs:143-171`

`run_bilistream()` 开头在 `runtime.rs:2767` 调用 `refresh_credentials()`；如果配置/凭据尚未就绪，它会立刻返回错误。当前闭包只记录警告并结束线程，`Inner.monitor` 仍然是 `Some`；之后再次调用 `spawn_monitor_loop()` 会在 `lib.rs:145-147` 直接返回，监控不会恢复。上游 `launch.rs:404-437` 有 `wait_until_config_ready()` 和失败后 5 秒重试循环，这里没有迁入。

最小修法：在闭包内增加就绪等待/重试，或在 `run_bilistream` 提前退出时清除 `monitor` 并允许重新启动；Phase 2 若暂不处理，需在 API 文档中明确“一次性”语义。

### P2-2 `stop_monitor_loop` 没有超时，shutdown 可能永久等待

文件：`crates/biliup-relay/src/lib.rs:181`

`monitor.task.await` 没有超时。`run_bilistream` 内部虽然大多是 async，但配置读取、存储读取和部分插件路径可能阻塞；一旦监控线程卡住，`shutdown()` 会一直等待，后面的弹幕/ffmpeg/存储释放都无法执行。

最小修法：对 `monitor.task.await` 加 `tokio::time::timeout`，超时记录错误并继续执行后续清理；不要静默吞掉超时。

### P2-3 `StatusData` 的网络/房间字段没有真实填充

文件：`crates/biliup-relay/src/compat/webui.rs:132-164`、`:259-267`；`crates/biliup-relay/src/runtime.rs:2837-2843`

上游 `BiliStatus` 有 `apply_network()`，会把 `ffmpeg_running`、码率、帧数等写入状态缓存；当前 compat 没有该方法，runtime 的 `publish_webui_status()` 只调用 `apply_live_status()`，因此 `StatusData.bilibili.ffmpeg_running` 长期为默认 `false`，`room` 也没有赋值。`current_network_status()` 本身是真实的，但 `StatusData` 是它的另一条消费路径，当前数据不完整。

最小修法：补上 `apply_network()` 并在状态刷新路径调用，或暂不公开这些未填充字段；Phase 2 接入 WebUI 前必须补齐。

### P2-4 `wrap_display_width` 没有边界测试，窄宽度排版会溢出

文件：`crates/biliup-relay/src/runtime.rs:50-76`、`:3531`

- `max_width == 0`：被 `max(1)` 接住，不会死循环。
- 空字符串：返回空 `Vec`，与 `textwrap::fill("").lines()` 等价。
- 含 `\n`：按行拆分，尾部空行被删除；与上游 `textwrap` 的细节不完全一致，但不影响测试。
- CJK/emoji 宽度 2 在 `max_width == 1` 时会单行超过 1；调用点实际最小值是 10，所以当前状态框不会触发，但辅助函数本身没有测试保护。
- 制表符/零宽字符按宽度 0 处理，可能造成对齐错位。

最小修法：给 `wrap_display_width` 加 `max_width=0`、CJK 宽度 2、空串、多行、制表符的单元测试；明确“单个宽字符允许超过极窄宽度”的语义。

### P2-5 `compat/history::SessionGuard` 仍缺少上游的部分会话语义

文件：`crates/biliup-relay/src/compat/history.rs:376-386`

`SessionStarted` 固定 `live_key: None`，没有上游的 `live_book` 查询；`run_exited_at()` 也未提供。当前没有真实 history 消费者，且任务书允许 Phase 2 再迁入 `history.sqlite`，所以不作为阻塞项；但 Phase 2 接入统计前不能把当前事件当作完整语义。

最小修法：在 Phase 2 迁移时补齐 `live_key`、`run_exited_at` 和 `refresh_config()`；如果本阶段就要给其他消费者使用，至少不要宣称与上游事件语义完全等价。

### P2-6 `compat::webui` 整体公开，API 面过大

文件：`crates/biliup-relay/src/compat/mod.rs:13`、`crates/biliup-relay/src/lib.rs:26-29`

为了集成测试访问 `compat::webui::api::current_network_status()`，把整个 `compat::webui` 从 `pub(crate)` 提升为 `pub`，同时公开导出了 `StatusData`、`BiliStatus`、`update_status_cache` 等内部兼容层类型。测试目标可以达到，但把 Phase 2 会删除的临时 compat API 变成了公共契约，后续删除会产生破坏性变更。

最小修法：只公开测试真正需要的最小入口（例如一个 `pub` 的只读状态函数），其余保持 `pub(crate)`；或给这些类型加 `#[doc(hidden)]` 并注明阶段临时性。

## 5. 条件模式

- **决策一致性：触发。** 任务书第 3.3 条的停机顺序与 `shutdown()` 的条件清理不一致；D1 的“仅在有监控循环时清理”改变了引擎所有权语义，结论是 P1。
- **证据真实性：未触发。** 本审查没有依赖第三方数据或用户提供的数字；测试/警告数字因缺少原始 verify 日志未采信。

## 6. 收尾

- 审前/审后 diff 指纹一致：`281308d5da4020bd8c38511af1d42166ddcda5744722897a60c425cd13a7ac31`
- 工作树干净：`git status --porcelain` 为空
- 未写入 `review.md` 或其他文件；本报告供编排者归档至 `docs/work/P1-05/review.md`。
