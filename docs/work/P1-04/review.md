VERDICT: NO_BLOCK

# P1-04 审查报告（只读）

## 0. 基线与指纹

执行机为 `LAPTOP-PP66IJ89-WSL2`，已通过 `timeout 30 git checkout --detach f694b99dfd1f4153fa1e8d034bcd34d95def3e39` 检出目标提交。

| 检查项 | 结果 |
|---|---|
| `git rev-parse HEAD` | `f694b99dfd1f4153fa1e8d034bcd34d95def3e39` |
| `git merge-base 991efb1… f694b99…` | `991efb133b7d3156e19910b0a1a03338bd8afeb3` |
| 父提交 | `f694b99` 的唯一父提交就是 `991efb1` |
| `git diff --name-only` | 5 个文件全部命中白名单 |
| `Cargo.toml` / `Cargo.lock` | 0 处改动 |
| `git status --porcelain` | 空（开审、收尾均空） |
| `.work/` 残留 | 无 |
| diff 指纹（开审） | `868602a8cb5468c61511e40482a0ed4a7e0a3e5552148590152af94cfba854a5` |
| diff 指纹（收尾） | `868602a8cb5468c61511e40482a0ed4a7e0a3e5552148590152af94cfba854a5` |
| 分支 `task/phase1/P1-04` | 指向 `f694b99`（未被本会话改动） |

两次指纹一致，无漂移，因此本轮审查有效。源仓库 `bilistream@9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287` 已浅克隆至 `/tmp/review-p104-bs` 做对照，收尾已删除。审查期间未修改目标仓库任何文件。

## 1. 规格轴（是否做对、做满、没多做）

### 1.1 逐字节语义保真：通过

- `plugins/ffmpeg.rs`：目标 4753 行 / 源 4752 行；`tail -n +2` 后 sha256 与源完全一致（`6affb3e3b3871988f7f1bc6643c1aea8e9b37b55c1953ca1ce6f22aa67ebc759`）。
- `plugins/priority.rs`：目标 617 行 / 源 616 行；`tail -n +2` 后 sha256 与源完全一致（`8a0a7b6a7212033fe712869a4653ed089b531ece5651e0250734e97039efeb17`）。
- `diff -u` 唯一差异是首行新增 `#![allow(dead_code)]`（两个文件各 +1 行），与任务书允许范围一致。

### 1.2 测试计数：通过

| 文件 | `#[test]` | `#[tokio::test]` | 合计 |
|---|---|---|---|
| `plugins/ffmpeg.rs` | 36 | 1 | 37 |
| `plugins/priority.rs` | 9 | 0 | 9 |

全 `crates/biliup-relay/src` 无 `#[ignore`（`rg '#\[ignore'` 无输出）。总数 46，与任务书 37 + 9 相符。

### 1.3 compat 薄适配：通过

- `compat/webui.rs:21` 新增 `pub mod api`，`:29 current_network_status` 读取真实状态：`is_ffmpeg_running()`（`plugins/ffmpeg.rs:905`）、`is_ffmpeg_hls_cache_active()`（`:965`）、`get_ffmpeg_network_stats()`（`:981`），没有任何写死常量。
- `NetworkStatus`（`compat/webui.rs:85`）字段名、类型、serde 属性与源 `webui/state.rs` 的 `NetworkStatus` 逐项一致；与 `FfmpegNetworkStats` 字段类型逐一匹配（`Option<f32>/Option<u64>/Option<u32>/Vec<f32>`）。
- 与源 `webui/api/status.rs` 的逻辑差异仅是把源内已 import 的 `is_ffmpeg_hls_cache_active()` 写成全限定 `crate::plugins::…`，语义等价。
- `compat/history.rs` 未改动，但其 `pub use crate::events::event::EventKind`、`emit_at(at, kind)` 已存在；`EventKind::FfmpegStuck { seq, run, reason }` 定义与源 `events/event.rs:258-262` 完全一致，满足“确认/补齐”。

### 1.4 接线：通过

- `plugins/mod.rs:16` 声明 `pub mod priority;`，`:38/:41` 补 `pub use ffmpeg::*` / `priority::*`，与源 `mod.rs` 对齐。
- `lib.rs:5` 增加 `history` 到 compat 再导出；注释同步更新。
- `plugins/niconico.rs:11` `use super::ffmpeg::PipedIngest`，`:195` 返回类型，`:213` 以 `program`/`args` 构造，与 `ffmpeg.rs:82-85` 的字段完全匹配。
- 全 crate 扫描 glob 再导出模块的顶层 `pub fn/struct/enum/const/static/type/trait` 标识符，无重名，未发现 `ambiguous_glob_reexports` 来源。
- `plugins/ffmpeg.rs` 的外部符号（`crate::cluster::local_monitoring_allowed`、`crate::config::load_config/config_is_current`、`crate::history::EventKind/emit_at`、`crate::logging::*`、`crate::storage::now`、`danmaku::warning::*`、`subprocess::{configure_tokio_no_window, executable_command}`、YouTube/Twitch 函数）在目标仓库中均存在且签名与源一致（逐个核对过 `YoutubeChannelStatus`、`TwitchGqlStatus`、`SourceStatus`、`Config.priority_channel/twitch.proxy` 等）。

结论：在静态可证范围内，改动没有做多、没有做少、没有做偏。

## 2. 标准轴（规范与缺陷）

### 2.1 跨平台：通过

`ffmpeg.rs` 全部条件编译点：`:735/:748`（unix 进程组/信号）、`:755`（Windows `taskkill`）、`:791/:798`（`process_group(0)` 与 no-op）、`:3179`（Linux `renice`）、`:3201`（Windows `wmic`）、`:3224`（macOS `renice`）、测试侧 `:4086/:4184/:4279/:4364/:4369/:4376/:4441/:4484`。

- Windows 生产分支只用 `std`/`tokio` 已声明能力：`taskkill` 参数为独立 `"/F","/T","/PID",pid`，`wmic` 为独立参数；全 crate `rg -i 'winapi|windows[-_]sys'` 无输出。
- 测试中唯一的 Unix 专用 API 是 `std::os::unix::process::ExitStatusExt`（`ffmpeg.rs:4187`），已被 `:4184 #[cfg(unix)]` 包住；依赖 `sh`/`sleep`/`/proc` 的测试均在 `#[cfg(target_os = "linux")]` 下。
- `libc` 依赖无条件声明，`libc::` 只在 `#[cfg(unix)]` 块内使用，Windows 构建不会引用。

### 2.2 Unix 进程组强杀边界：通过（无 kill(0)/kill(-1) 风险）

- `IngestProcess` 只在 `ffmpeg.rs:839`（生产）与 `:4409`（Linux 测试）构造；生产构造来自 `spawn_piped_ingest`，该函数在 spawn 前调用 `configure_ingest_process_group`（`:809`）→ `cmd.process_group(0)`（`:793`），子进程成为自己进程组的组长。
- 两处 `libc::kill(-(pid as i32), SIGKILL)`（`:740`、`:752`）都在 `self.0.id()` 返回 `Some(pid)` 之后执行，pid 由内核分配且非 0；`-(pid)` 只指向该子进程组，不可能是 `kill(0)`（要求 pid==0）或 `kill(-1)`（要求传入 -1，即 pid==1 且被 `id()` 过滤为 0 才可能，实际不会）。Linux `pid_max` 上限远小于 `i32::MAX`，`as i32` 不会回绕成负组号。
- 强杀发生在 `child.kill().await`/`wait()` 回收之前，pid 不会被复用；`kill_on_drop(true)` 兜底直接子进程。

### 2.3 命令拼接、注入、密钥与日志：通过

- 全部外部命令用 `Command::new(program).args(...)` 逐个传参，无 `sh -c` 拼接（唯一 `sh -c` 在测试 `:4086`/`:4384`），无注入面。
- RTMP 地址与推流码只在 `:2941 format!("{rtmp_url}{rtmp_key}")` 中合并后作为 `cmd.arg(...)` 传给 ffmpeg；`FfmpegRequest`、`SpawnRequest` 均未派生 `Debug`，全文件无 `{:?}` 打印命令/请求；`tracing::*` 中没有任何 url/key/args 输出。
- 进程输出统一经 `safe_diagnostic`/`has_sensitive_data`/`safe_text` 脱敏（`:2199`、`:2374` 等），并有专门测试覆盖合成凭据。
- `ffmpeg.rs`/`priority.rs` 无 `current_exe()`、无 `global_paths()`、无 `$HOME` 硬编码、无宿主机绝对路径（`rg '/home/|/Users/'` 无输出）；HLS 缓存用 `std::env::temp_dir()`（`:1954`）。`current_exe()` 仅存在于未改动的共享 `subprocess.rs:29`（Windows 同目录优先查找），不违反任务书对两个迁移文件的冻结检查。

### 2.4 测试并发静态核查：未发现可证的抖动源

- 触碰 `FFMPEG_SUPERVISOR`、`FFMPEG_*` 计数器、`WarningTracker` 全局的测试都经 `run_supervisor_test`（`:4295`）持 `FFMPEG_COUNTER_TEST_LOCK`；两个直接改计数器的测试（`:4643`、`:4658`）也显式持同一把锁。
- 唯一不持锁的全局状态测试 `restart_request_bumps_generation_and_clearing_does_not_rewind_it`（`:4086`）只做单调递增断言（`:4092` `after > before`、`:4096 >= after`），其他测试只会继续加一，不会让它失败。
- 无外网依赖、无真实 ffmpeg/ffprobe 依赖；时间相关只有 1s/5s 超时等待，不是紧阈值断言。

## 3. 打假三问

1. **是否用写死常量/样例数据顶替真实数据？** 否。`compat/webui.rs` 的指标全部来自 `plugins::ffmpeg` 的原子量读取；`NetworkStatus::default()` 只在“本地没有 ffmpeg 在跑”时返回。
2. **操作是否真发请求/落盘？** 本卡不涉及按钮；`current_network_status` 每次调用都实时查 supervisor 锁与原子指标，并有测试 `stale_session_cannot_register_a_worker_for_replacement`（`:4234`）真实走该 API 断言 `ffmpeg_running` 由 true 变 false。
3. **声称“已实现/已测试”的路径是否在核心路径上？** 46 个测试均在 `#[cfg(test)] mod tests` 内，测试函数体真实调用被测函数；`ffmpeg()` 当前无外部调用者（模块按任务书处于“尚未接入 runtime”状态），因此 `#![allow(dead_code)]` 的使用符合任务书，而非掩盖未接线。

## 4. 条件模式

- **决策一致性**：未触发。本卡不改公共接口（全部为新增模块/新增 re-export）、不改数据模型（`EventKind` 变体在 P1-03 已存在），没有可偏离的既有决策点。
- **证据真实性**：触发（建造者报告中的行数、测试数、逐字节一致等数字）。核对结果：4725/4753、616/617、36+1+9 等数字与源仓库和实际文件一致；**但建造者声称的“5 次全绿 / 0 warning”没有任何原始运行日志进入本会话，我不采信、也未复跑**，这部分留给放行者的冻结命令。

## 5. 问题清单

### P0：0
### P1：0

### P2（不阻塞）

**P2-1 优先频道真实现的清空入口尚未接线（阶段预期，但存在后续漏接风险）**
- 证据：`plugins/priority.rs:130 clear_prefetched_playable_stream()` 操作真实的 `PREFETCHED_PLAYABLE_STREAM`；但配置重载仍调用桩 `config.rs:1092 crate::compat::priority::clear_prefetched_playable_stream()`，该桩（`compat/priority.rs`）是空函数。
- 当前影响：无。本阶段没有任何代码调用 `store_prefetched_playable_stream`（`priority.rs:135`），真实槽位始终为空。
- 最小修法：Phase 2 接线的同一张卡里把 `config.rs:1092` 改为调用 `crate::plugins::priority::clear_prefetched_playable_stream()`，并删除 `compat/priority.rs`；本卡不必改。

**P2-2 Windows 注释与实现不符，Drop-only 路径可能漏杀 muxer 孙进程（继承自源仓库）**
- 证据：`ffmpeg.rs:796-797` 注释称 ingest 子进程由 `configure_tokio_no_window` 创建的 job object 停止；实际 `subprocess.rs:53-55` 只设置 `CREATE_NO_WINDOW | DETACHED_PROCESS`，没有 job object。`IngestProcess::Drop`（`:735-743`）在 Windows 上为空，只剩 tokio 的 `kill_on_drop` 杀直接子进程（streamlink），其 muxer 孙进程不在 `taskkill /T` 路径上。
- 当前影响：无。模块尚未接入 runtime，且本提交与源仓库该文件逐字节一致，不是本次迁移引入的回归。
- 最小修法：先改注释与事实一致；若后续接入 Windows 生产，另开卡在 Drop 路径补 `taskkill /T` 或真正的 Job Object（属上游行为修正，不应塞进本卡）。

> 口径备注（不计入问题）：任务书字面写 Windows `taskkill` “仅用 `std::process::Command`”，实现用的是已声明的 `tokio::process::Command`（`ffmpeg.rs:759`）。约束意图是零 `winapi`/`windows-sys`，该意图满足，且改回 `std` 反而会破坏与源文件的逐字节保真。

## 6. 结论

**NO_BLOCK**：P0 = 0，P1 = 0；两条 P2 均不阻塞。

残余风险（放行者必须自行确认，不构成本轮 P1）：
1. 我按职责未运行任何 `cargo check/test`，也未运行冻结验收命令；“0 warning / 453+ passed / 5 次并发全绿”只能由放行者跑冻结命令证明；本会话未收到建造者的原始 verify 日志。
2. P2-2 的 Windows 子进程树行为只在 Linux 上做了静态审计，未在 `x86_64-pc-windows-msvc` 上编译或运行验证。
3. 审查期间目标工作树保持 detached HEAD 且 `git status` 为空；`/tmp/review-p104-bs` 已删除，未在仓库内留下任何产物。
