VERDICT: NO_BLOCK

---

## 1. 审前 / 审后双核验表

隔离 worktree：`worktrees/4629238b-…`（已 `git checkout --detach cda17ea`，分支改名为 `review/p2-03-r3`，未产生任何文件改动）

| 核验项 | 预期 | 审前实测 | 审后实测 | 结论 |
|---|---|---|---|---|
| `HEAD` | `cda17ea…` | `cda17eaf9103a9e4b2d9f87b8c1ff03b93126079` | 同 | ✅ |
| `HEAD^1` | `2a7acc5…`（无 amend/force） | `2a7acc5885ee08f042df69364d8ac61159f546fd` | 同 | ✅ |
| 全量 diff 指纹 | `7cf547f1…` | `7cf547f1ffb05080294332a41a4b128051b8525d2aa9acad34e47d2e98a54079` | 同 | ✅ |
| 全量 diff 规模 | 25 文件 +6395/−665 | `25 files changed, 6395 insertions(+), 665 deletions(-)` | 同 | ✅ |
| 增量 diff 指纹 | `9159893f…` | `9159893fcbb67a9f1dde246e98b2afaf90cfc585e4a32f552550779200335666` | 同 | ✅ |
| 增量 diff 规模 | 4 文件 +160/−33 | `4 files changed, 160 insertions(+), 33 deletions(-)` | 同 | ✅ |
| `git status --porcelain` | 空 | 空 | 空 | ✅ |
| `git diff --check base..head` | exit 0 | `check_exit=0` | `check_exit=0` | ✅ |
| 路径白名单 | 仅 `crates/biliup-relay/src/**` | 全量 25 文件全在该前缀内；增量 4 文件亦在 | — | ✅ |
| 零依赖变动 | `Cargo.toml`(根/子)、`Cargo.lock`、`crates/biliup-cli/**`、`app/**` | 均未出现在 `--name-status` 中 | — | ✅ |
| `webui/state.rs` 在 r2→r3 | 未触碰 | `grep -c` = `0` | — | ✅ |
| 署名 | 双 noreply | `author=…+yayoinoyume@users.noreply.github.com` / `committer=` 同 | — | ✅ |

增量逐文件：`app_state.rs 2/2`、`history/relay_tests.rs 22/5`、`webui/api/logs.rs 109/26`、`webui/api/stream_control.rs 27/0`。

两次指纹一致，本轮审查有效（无 `review_voided(drift)`）；diff 侧与 SHA 绑定一致。

---

## 2. r2 打回项 / 顺手修项逐条闭合核验

| r2 项 | 核验点 | 实测证据（`path:line`） | 结论 |
|---|---|---|---|
| **P1-1** ffmpeg 版本开关 | `probe/probe_with` 收 `args: &[&str]`；ffmpeg=`&["-version"]`，yt-dlp/streamlink=`&["--version"]` | `logs.rs:19` `FFMPEG_VERSION_ARGS = &["-version"]`；`logs.rs:20` `TOOL_VERSION_ARGS = &["--version"]`；`logs.rs:62` `fn probe_with(program, args: &[&str], timeout)`；`logs.rs:97-99` 三个工具各自传参 | ✅ 闭合 |
| 同上·本机真实退出码 | 与代码参数一致 | 我跑的只读实测：`ffmpeg -version`→`exit 0`；`ffmpeg --version`→`exit 8`；`yt-dlp --version`→`exit 0`（`/usr/bin/ffmpeg`、`/usr/bin/yt-dlp` 存在） | ✅ 注释 `logs.rs:18` 的“exit 8”属实 |
| 同上·注入接缝 | 生产路径不绕过 `deps_status_with`，非死代码 | `logs.rs:108-113` `deps_status()` 仅以 `Path::new("ffmpeg"/"yt-dlp"/"streamlink")` 调 `deps_status_with`；`logs.rs:116-119` `get_deps_status` 走 `spawn_blocking(deps_status)`。无第二条取值路径、无常量顶替 | ✅ |
| 同上·新测试不假绿 | 必须用模拟 `-version⇒0 / --version⇒8` 验证生产路径 | `logs.rs:206-228`：fake ffmpeg `[ "$1" = "-version" ] && exit 0; exit 8`，fake yt-dlp 反向 `--version⇒0 / else 2`，再断言 `status.ffmpeg/yt_dlp/ready` 全真。若生产传错开关，`deps_status_with`→`probe`→`probe_with` 返回 false，断言必红——判别力真实 | ✅ |
| 同上·真实 ffmpeg 测试 | 无 `#[ignore]`、不联网 | `logs.rs:231-241`，`#[cfg(unix)]#[test]`，无 `ignore`（增量 `grep` 计数 `0`），无网络调用；本机 ffmpeg 在 PATH，该测试在本机会真跑而非跳过 | ✅ |
| **P2-9** `try_wait()` 错误分支 | 独立分支 + `tracing::debug!` + kill/wait 无泄漏、无二次等待 | `logs.rs:75-79` 超时分支（`Ok(None)`) 与 `logs.rs:82-87` 错误分支（`Err(error)`，`tracing::debug!("依赖探测等待失败：{error}")` + `kill` + `wait` + `return`）已拆分；每分支 `return false` 前只 wait 一次，循环中无第二处 wait | ✅ 闭合 |
| **P2-2** `monitor_target_reload_needed…` 6 组断言 | 全部迁入且对应生产函数 | 测试 `stream_control.rs:1085-1105`，6 条断言与生产函数 `stream_control.rs:794-805` 逐条对得上：(T,T,同名)→false、(T,F)→true、(F,T)→true、(T,T,名变)→true、(T,T,id变)→true、(F,F,名/id 变)→false。覆盖 `pe≠ce`、`ce&&name变`、`ce&&id变`、`ce==false` 四条判定链，无重复无遗漏 | ✅ 闭合 |
| 同上·是否在核心路径 | 生产路径真的调用 | `stream_control.rs:494-496`（批量保存）与 `stream_switch.rs:273 / 363 / 436`（切换）都调用包壳函数，包壳直调该 fn。非仅测试使用的死代码 | ✅ |
| **P2-5** 慢命令超时测试 | 改 `exec sleep 30`，`/proc` 断言无假阴/假阳 | `logs.rs:246-287`：脚本 `echo $$ > pid` + `exec sleep 30`，`$$` 与 `exec` 后 sleep 同 pid → kill/wait 失败时残留进程会被看到；断言 `!Z`（`logs.rs:280`）与 `!S`（`logs.rs:284`）。`exec` 使“孤儿 sleep 换了 pid 查不到”的旧盲点消失——这正是 r2 该条的实质 | ✅ 闭合（残留 P2-2 见下） |
| **P2-6** SSE 归集用例收尾 | 失败路径先 `guard.finish`→`shutdown`→`drop(harness)` 再 panic，且仍持全局锁 | `relay_tests.rs:272` `let _store = storage::lock_test_global();`；`relay_tests.rs:279-314` 失败只写 `failure`，不 panic；`316-319` `guard.finish`→`relay.shutdown().await`→`drop(harness)`→`if let Some(failure){panic!}`。`Harness` 持有 `tempfile::TempDir`（`relay_tests.rs:16`），故临时库也随 drop 清掉 | ✅ 闭合 |
| **P2-7** `AppState::publish` 注释 | 注释与代码行为一致 | 代码 `app_state.rs:166-171`：`inner.events.send(kind)` + `crate::ui_events::publish(kind)`。`inner.events` 由 `webui/events.rs:89` `state.subscribe_events()` 消费，归属陈述正确（旧注释“SSE 只订阅 ui_events”这条硬错误已消失） | ⚠️ 主体闭合，后半句仍不准（见 P2-1） |

冻结裁决遵守情况：`webui/state.rs` 零改动 ✅；`stream_control`/`history`/`api/mod.rs` 的延后项未被本次改动“偷跑”或改动 ✅。

---

## 3. 新发现问题分级清单

### P0
无。

### P1
无。

### P2（不阻塞交付）

**P2-1 `app_state.rs` 注释仍在声明一个不存在的订阅方**
- 位置：`crates/biliup-relay/src/app_state.rs:167-169`
- 证据：全仓 `grep -rn "ui_events" --include=*.rs .` 只有 5 处——`lib.rs:14` 声明、`app_state.rs:170` 发送、`relay_tests.rs:247/256` 测试订阅、`webui/events.rs:19` 仅 `pub use` 常量。**生产代码里 `ui_events` 的订阅者数量为 0**，注释所说“给 Phase 1/2 遗留订阅者复用”在本仓库不存在。
- 影响：仅文档失真。运行时双发无副作用（无接收端 `send` 静默失败），但会误导下一个改动者以为有一条活跃的旧总线。
- 最小修法：把这句改成事实——`// inner.events 驱动面板 SSE；ui_events 目前只有归集/SSE 测试订阅（历史发布可观察性），Phase 3 统一总线后可删。`

**P2-2 慢命令测试的后置断言在健康路径上恒真，且 PID 复用会假阳性**
- 位置：`crates/biliup-relay/src/webui/api/logs.rs:273-287`
- 证据：`let stat = read_to_string("/proc/{pid}/stat").ok();` → `probe_with` 已 `kill+wait` 回收，正常路径下该文件必然不存在，`state` 为 `None`，`is_none_or(...)` 两条断言**都直接通过**；两条断言只在“泄漏”时才可能触发。反向风险：若该 pid 在 wait 回收后被内核复用，`/proc/{pid}/stat` 会存在且状态多为 `S`，断言会误报失败。
- 影响：断言方向与实际风险相反——健康路径不校验“已退出”，异常路径（pid 复用）可能假红。不影响产品代码。
- 最小修法：解析 `/proc/{pid}/stat` 的第 4 字段 `ppid`，仅在 `ppid == std::process::id()`（确属己方子进程、未被复用）时断言 `!Z && !S`；或直接补回 `assert!(std::fs::metadata(format!("/proc/{pid}")).is_err())` 放在 read pid 之后、且放在“文件存在但 ppid 不符”的排除分支之外。

**P2-3 `on_path` 不校验可执行位，环境异常时假红**
- 位置：`crates/biliup-relay/src/webui/api/logs.rs:136-141`
- 证据：判据只有 `dir.join(name).is_file()`；`logs.rs:233-240` 据此决定是否断言。若 PATH 某目录里存在**不可执行**的同名普通文件 `ffmpeg`，测试会进入断言分支，`spawn` 失败 → `probe_with` 返回 false → 测试失败，而被测代码其实正确。
- 影响：CI/他机上的低概率假失败。本机不触发。
- 最小修法：`on_path` 内加 `mode & 0o111 != 0` 判断（`#[cfg(unix)]` 已有），或在断言处把 `spawn` 失败当作 skip。

**P2-4 `streamlink` 的 `--version` 只有静态证据，无脚本级覆盖**
- 位置：`crates/biliup-relay/src/webui/api/logs.rs:209-228`（测试）对 `logs.rs:98-99`（生产）
- 证据：fake 脚本只覆盖 ffmpeg（`-version`）与 yt-dlp（`--version`）；第三个工具 `streamlink` 在本机不存在（`command -v streamlink` 空），既没有 fake 覆盖，也没有真机实测，只有“两者共用同一常量 `TOOL_VERSION_ARGS`”这一静态依据。
- 影响：若将来有人给 streamlink 单独分支或改常量，回归无测试兜底。
- 最小修法：加第三个 fake 脚本 `[ "$1" = "--version" ] && exit 0; exit 2`，断言 `status.streamlink` 为真（把现有 `no-streamlink` 那行的否定断言移到第四个不存在的路径上）。

**P2-5 `app_state.rs` 模块级 `#![allow(dead_code)]` 掩盖未接线/死代码**
- 位置：`crates/biliup-relay/src/app_state.rs:1`
- 证据：整模块关闭 dead-code 告警；正因如此，“`ui_events` 转发无生产消费者”“部分 API 尚未挂路由”这类事实编译器不再提示（延后到 P2-05 挂载路由是既定事实，但告警开关不该长期留）。
- 影响：审查侧失去一道路由接线完整性信号，P2-05 之后易遗留死代码。
- 最小修法：删除模块级 `#![allow(dead_code)]`，改为对确属“等 P2-05 接线”的少数项逐条 `#[allow(dead_code)]`，并在注释里写明 P2-05 拆除。

---

## 4. 两轴总结与结论

**规格轴**：r3 是极小修复提交，范围与任务书完全对齐——只改 4 个文件、不动 `webui/state.rs`、不动任何依赖清单、不动 `cli`/`app`。r2 的 P1-1 与 P2-2/5/6/7/9 逐条有落地代码，无“做多”（无新功能、无新端点、无 schema 变更）也无“做少”（6 项全部有对应改动）。打假 3 问复核：版本开关与依赖探测走真实 `Command` 探测（非硬编码样例）；`deps_status` 为只读端点，无“假状态”问题；`monitor_target_reload_needed` 测试直击 `stream_control.rs:794` 的生产函数、且该函数在 `stream_control.rs:494-496` / `stream_switch.rs:273,363,436` 的真实路径上。

**标准轴**：子进程清理（kill+wait）无双等待、无泄漏；`exec` 修正了 pid 语义；跨平台用 `#[cfg(unix)]` / `#[cfg(target_os = "linux")]` + `let _ = pid;` 处理干净，无新增 unused/平台告警面；无新增锁、无共享状态、无竞态面扩大；SSE 用例失败路径的收尾顺序符合现有测试卫生约定。遗留问题全部落在注释/测试健壮性层面（5 条 P2），无功能缺陷。

**条件模式**：
- 决策一致性：本轮未改公共接口、未改数据模型，未偏离冻结裁决（`state.rs` 零改动、延后项未动）→ 无偏离。
- 证据真实性：已触发。关键结论依赖外部二进制的真实行为，我独立实测：`ffmpeg -version`=0 / `ffmpeg --version`=8 / `yt-dlp --version`=0，与 `logs.rs:18-20` 注释和代码参数一致，r2 的 P1 判据成立且已被修复。

**未核事项（交给放行者，不作为我的 BLOCK 依据）**
1. 本会话未收到建造者的 verify 原始命令日志，**diff 与 verify 的 SHA 绑定我无法独立核对**（我被禁止跑 `cargo`）。放行者须自行确认 verify 日志绑定 `cda17eaf9103a9e4b2d9f87b8c1ff03b93126079`、基线 `275fd8a2…`。
2. `streamlink --version`：本机无该二进制，只有静态证据（P2-4）。
3. 提交标题写“闭合 r3 四小项”，实际闭合 6 项（P1-1 + P2-2/5/6/7/9）——仅提交信息计数口径问题，非代码缺陷，供归档时校正。
4. 真实联网转播/推流、10 秒停机超时真实等待分支、非 Linux 目标编译：沿用前轮未核状态，不属本卡。

**结论：VERDICT: NO_BLOCK**（P0=0，P1=0，P2=5）。放行与否由放行者裁定，我不出 PASS。

> 报告本体按 r3 任务书要求直接放在本回复正文（`docs/work/P2-03/` 不存在于该 worktree，且我按任务书“严禁修改任何文件”未落盘任何文件），由编排者归档为 `docs/work/P2-03/review-r3.md`。