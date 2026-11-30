# P2-04 建造者修复报告（r2，归档自 session <SESSION_ID>）

## R1. 提交指纹

| 项 | 值 |
| --- | --- |
| HEAD | `3a8191c37e13a8b881b4e950eb9d7cafa2bf228f` |
| HEAD^1 | `453c816c144715a91cee3f88522ffd715ce41ffd` |
| BASE | `cda17eaf9103a9e4b2d9f87b8c1ff03b93126079` |
| tree | `f44e48d283b1edbc55e9267f15de685854790e34` |
| 全量 diff 指纹（BASE..HEAD） | `b236cdba3ddcab2edcd568a0ed71fbd26ffa863548ca30bd5703c34044df9703` |
| 增量 diff 指纹（r1..HEAD） | `9f161b87804dbffcba42887836cd6bfad9d45e56985e8cd755fb95876f67a083` |
| r2 规模 | 6 文件 +123 / -37（全量 11 文件 +4270 / -2） |
| 署名 | author & committer = `YAYOIの夢 <111715843+yayoinoyume@users.noreply.github.com>` |
| 历史操作 | 无 amend / 无 reset / 无 force push；`git status` 空 |

r2 改动文件：`compat/cluster.rs` (+57/-2)、webui/api storage 模块 (+24/-10)、`setup.rs` (+17/-17)、`manage.rs` (+13/-4)、`config.rs` (+11/-3)、`crop.rs` (+1/-1)。白名单越界 NONE；Cargo 三件套 / `biliup-cli` / `app` / `webui/state.rs` 改动 0。

## R2. P1-1 闭合（RED -> GREEN）
- 修法：`apply_danmaku_command_runtime_state(enabled)` 调用 `enable_danmaku_commands(enabled)` -> 开启且未运行时 `run_danmaku()` -> 关闭且运行中时 `stop_danmaku().await`。
- RED：先写测试后改实现，`compat/cluster.rs:390` 断言失败（0 passed; 1 failed）。
- GREEN：`apply_danmaku_command_runtime_state_flips_the_gate_and_stops_cleanly_offline ... ok`（1 passed; 0 failed）。
- 测试持 `storage::lock_test_global()` + `GateReset` Drop 复位门闸位/运行位/停止信号；仅测关闭方向（开启方向会真起线程连 B 站，单测刻意不触发并在注释写明）。
- 无联网/无泄漏核查（5 轮复测后）：`bilistream-danmaku` 进程/线程=0、`biliup|bilistream` 可执行进程=0、zombies=0、`sleep 30`=0。

## R3. P2 卫生项逐项
- P2-1：`get_config` 将 `config_response`（含 `load_channels`）整段移入 `spawn_blocking`。
- P2-2：`update_config` 豁免名单读取改 `spawn_blocking`。
- P2-3：`manage::read_managed_document` 改 async + `spawn_blocking`，两处调用加 `.await`；`mutate_document` 契约/状态码未动。
- P2-4：`check_setup` 两次 `revision()` 并入同一阻塞闭包（保留 storage_error 与 500 语义）；`save_setup_config` 的 `contains` 移入 `spawn_blocking`。
- P2-5：`storage_status` 的 `global()` + `revision` 收进同一阻塞闭包。
- P2-9：`capture_frame_tool_times_out...` 重命名为 `run_tool_times_out_and_reaps_child_process`。
- P2-10：storage 3 个测试新增 `StoreShutdown` Drop 守卫调 `storage::shutdown()`，删除 3 处末尾显式调用。
- 按令未动：ffmpeg 参数顺序、manage 冲突状态码、`fence_cluster_edit`、`check_login_status`/`trigger_login`、`biliup-cli`。

## R4. 验收实测
- 冻结命令 exit=0（221s）：`biliup-relay` lib 742 passed / 0 failed / 0 ignored；cli 四项 6/0/1/1/12 passed；`libsqlite3-sys`=1；`native-tls`/`openssl-sys`=0。
- 0 warning：`touch lib.rs && cargo check --all-targets` 0 warning。
- 5 次并发复测：5/5 exit=0，742/0/0（13/14/13/13/13s）。
- 卫生：`keys delta=0`、`tmp delta=0`、zombies=0、无残留弹幕进程/线程。
- 推送：`453c816..3a8191c HEAD -> task/phase2/P2-04`；`ls-remote`：`feat/relay-integration=cda17ea`、`task/phase2/P2-04=3a8191c`、`master=98370ec7` 未动。
- 未测/保留项：开启方向运行时副作用（会真实联网）、真实抓帧/转播、非 Linux 编译、restore 路由 48MiB limit 与 `validate_websub` 端口冲突留 P2-05。
