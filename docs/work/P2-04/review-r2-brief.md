# P2-04 独立只读审查任务书（r2 增量与全量复审）

你是一名全新独立会话的只读代码审查者（Reviewer），请对任务 `P2-04` 的 r2 修复提交执行严格、客观、源码级的只读复审。

## 1. 铁律与只读边界
- **严格只读**：严禁修改仓库任何文件、严禁创建/修改 git 提交或分支、严禁写用户真实密钥目录 `~/.config/bilistream/keys` 或残留临时文件。
- **命令超时**：所有命令设严格 `timeout`（如 `timeout 30`）。
- **不代替放行者做重型全量编译**：重点验证 r1 唯一阻塞项 P1-1 与顺手清理的 P2 卫生项是否彻底闭合且未引入新问题/回归/隐藏联网风险。

## 2. 受验对象锚点（审前与审后各核验一次，必须完全一致）
- 仓库与分支：`yayoinoyume/biliup` 分支 `task/phase2/P2-04`（若当前不在目标提交，只读 `git checkout --detach 3a8191c37e13a8b881b4e950eb9d7cafa2bf228f` 检查）
- 期望 `HEAD`：`3a8191c37e13a8b881b4e950eb9d7cafa2bf228f`
- 期望 `HEAD^1`（== r1 提交）：`453c816c144715a91cee3f88522ffd715ce41ffd`（确认 r2 是新增第 2 个 commit，无 amend/reset/force）
- 期望 `HEAD^2` 或 `HEAD~2`（== `BASE`）：`cda17eaf9103a9e4b2d9f87b8c1ff03b93126079`
- 期望 `tree`：`f44e48d283b1edbc55e9267f15de685854790e34`
- 期望全量 diff 指纹：`git diff cda17eaf9103a9e4b2d9f87b8c1ff03b93126079..3a8191c37e13a8b881b4e950eb9d7cafa2bf228f | sha256sum` == `b236cdba3ddcab2edcd568a0ed71fbd26ffa863548ca30bd5703c34044df9703`
- 期望增量 diff 指纹：`git diff 453c816c144715a91cee3f88522ffd715ce41ffd..3a8191c37e13a8b881b4e950eb9d7cafa2bf228f | sha256sum` == `9f161b87804dbffcba42887836cd6bfad9d45e56985e8cd755fb95876f67a083`
- 期望规模：增量 6 文件 `+123 / -37`；全量 11 文件 `+4270 / -2`
- **严格白名单**：全部改动仅位于 `crates/biliup-relay/src/**`；`Cargo.toml`、`crates/biliup-relay/Cargo.toml`、`Cargo.lock`、`crates/biliup-cli/**`、`app/**`、`crates/biliup-relay/src/webui/state.rs` 必须 **0 改动**。
- **署名与空白卫生**：`git log --format="%H %ae %ce" cda17eaf9103a9e4b2d9f87b8c1ff03b93126079..3a8191c37e13a8b881b4e950eb9d7cafa2bf228f` 全部提交的 author 与 committer 均为 `111715843+yayoinoyume@users.noreply.github.com`；`git diff --check cda17eaf9103a9e4b2d9f87b8c1ff03b93126079..3a8191c37e13a8b881b4e950eb9d7cafa2bf228f` exit=0；`git ls-remote --heads origin` 核对 `feat/relay-integration == cda17eaf9103a9e4b2d9f87b8c1ff03b93126079`、`task/phase2/P2-04 == 3a8191c37e13a8b881b4e950eb9d7cafa2bf228f`、`master` 未被推动。

## 3. r2 重点深审清单
1. **r1 唯一阻塞项 P1-1 闭合核查（`crates/biliup-relay/src/compat/cluster.rs`）**：
   - 核查 `apply_danmaku_command_runtime_state(enabled)` 实现是否与 `runtime.rs::sync_danmaku_client`、`plugins/danmaku.rs` 及调用方 `webui/api/config.rs:928-929` 语义完全一致，无竞态/死锁/遗漏；
   - **重点防回归核查**：检查 `webui/api/config.rs` 中所有现有 11 条测试以及整个 `crates/biliup-relay/src/webui/api/**` 测试，是否存在某个测试调用 `update_config` 将 `enable_danmaku_command` 设为 `true` 从而在新实现下意外触发 `run_danmaku()`（起后台线程或发起真实外网连接）的隐患！
   - 核查新增单测 `apply_danmaku_command_runtime_state_flips_the_gate_and_stops_cleanly_offline`：是否持有 `storage::lock_test_global()`、是否有 `Drop` 复位守卫、断言是否真实严格（非假断言）、且是否完全离线不留后台任务。
2. **r1 P2 卫生项逐条核查（增量 6 文件逐行读完）**：
   - **P2-1 & P2-2**：`webui/api/config.rs` 中 `get_config`/`config_response` 与 `update_config` 的 `load_channels` 是否已彻底移入 `spawn_blocking`，且不改变错误映射/响应结构/锁顺序；
   - **P2-3**：`webui/api/manage.rs` 中 `read_managed_document` 改 async + `spawn_blocking` 后所有调用点均已 `.await`，且 `mutate_document` 对外契约与状态码未意外改动；
   - **P2-4**：`webui/api/setup.rs` 中 `check_setup` 两次 `revision()` 并入同一阻塞闭包后，是否精准保留“存储不可用 vs revision 读取失败”的原有错误区分语义；`save_setup_config` 的 `contains` 是否已进 `spawn_blocking`；
   - **P2-5**：`webui/api/` 下 `storage` 模块（`pub mod storage;`）中 `storage_status` 的 `global()` + `revision` 是否合并进同一阻塞闭包，返回结构一致；
   - **P2-9**：`webui/api/crop.rs` 测试重命名为 `run_tool_times_out_and_reaps_child_process`，内容与断言未退化；
   - **P2-10**：`webui/api/` 下 `storage` 模块 3 个测试的 `StoreShutdown` Drop 守卫是否在锁变量之后声明（确保先 `storage::shutdown()` 再释放 `lock_test_global()`！Rust 按声明逆序 Drop——**请专门核查变量声明顺序！**若守卫声明在锁之前则会在释锁后才 shutdown，反而引发并发竞争！）。
3. **按令未动项核查**：确认 ffmpeg 参数顺序（P2-6）、manage 冲突状态码、`fence_cluster_edit`（P2-8）、`check_login_status`/`trigger_login`、`biliup-cli` 未被私自改动。

## 4. 输出格式（正文直接输出完整复审报告，不修改仓库文件）
- 开头第一行必须明确给出：`VERDICT: NO_BLOCK` 或 `VERDICT: BLOCK`；
- 审前/审后锚点核对表（HEAD / HEAD^1 / BASE / tree / 全量 diff / 增量 diff / 白名单 / 零依赖 / 署名 / `diff --check` / `ls-remote`）；
- P1-1 + 隐藏触发 `run_danmaku()` 检查 + P2-1/2/3/4/5/9/10 + `StoreShutdown` Drop 声明顺序核查结论表；
- 如有新问题，按 `P0`/`P1`（阻塞）与 `P2`（不阻塞）分级，给 `文件:行号` + 源码证据 + 影响 + 最小修法；
- 明确列出本次只读复审未覆盖的边界（如未跑编译/全量测试/开启方向真机联网）。