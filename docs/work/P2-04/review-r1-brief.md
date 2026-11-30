# P2-04 独立只读审查任务书（r1）

你是一名独立的只读代码审查者（Reviewer），请对任务 `P2-04`（WebUI 业务 API 第二批 8 个模块 + `api/mod.rs` + `compat/cluster.rs` + 测试）的建造提交执行严格、客观、源码级的只读审查。

## 1. 铁律与只读边界
- **严格只读**：严禁修改仓库任何文件、严禁创建/修改 git 提交或分支、严禁写用户真实密钥目录 `~/.config/bilistream/keys` 或残留临时文件。
- **命令超时**：所有命令必须设置严格 `timeout`（如 `timeout 30`）。
- **不代替放行者做重型全量编译**：本次重点是源码级正确性、安全边界、子进程回收、并发/阻塞风险、测试真实性与任务书契约合规核查；如需参考上游 `yayoinoyume/bilistream`（`9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`）做对照，请在 `/tmp` 临时目录浅克隆只读查看，审完立即删除该临时目录。

## 2. 受验对象锚点（审前与审后各核验一次，必须完全一致）
- 仓库与分支：`yayoinoyume/biliup` 分支 `task/phase2/P2-04`（若当前不在该提交，只读 `git checkout --detach 453c816c144715a91cee3f88522ffd715ce41ffd` 检查）
- 期望 `HEAD`：`453c816c144715a91cee3f88522ffd715ce41ffd`
- 期望 `HEAD^1`（== `BASE`）：`cda17eaf9103a9e4b2d9f87b8c1ff03b93126079`
- 期望 `tree`：`922380d320756c43058f937fda83d01108307835`
- 期望全量 diff 指纹：`git diff cda17eaf9103a9e4b2d9f87b8c1ff03b93126079..453c816c144715a91cee3f88522ffd715ce41ffd | sha256sum` == `0c680bbf3c33df6db02b6c17b734560287ab1774597b3d5d2ed52fa4c9909ac7`
- 期望改动规模：11 文件，`+4184 / -2`
- **严格白名单**：全部改动必须仅位于 `crates/biliup-relay/src/**`；`Cargo.toml`、`crates/biliup-relay/Cargo.toml`、`Cargo.lock`、`crates/biliup-cli/**`、`app/**`、`crates/biliup-relay/src/webui/state.rs` 必须 **0 改动**。
- **署名与空白卫生**：作者与提交者邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`；`git diff --check cda17eaf9103a9e4b2d9f87b8c1ff03b93126079..453c816c144715a91cee3f88522ffd715ce41ffd` 退出码 0；只读 `git ls-remote --heads origin` 核对 `feat/relay-integration == cda17eaf9103a9e4b2d9f87b8c1ff03b93126079`、`task/phase2/P2-04 == 453c816c144715a91cee3f88522ffd715ce41ffd`、`master` 未被推动。

## 3. 逐模块与安全红线深审清单
1. **`crates/biliup-relay/src/webui/api/config.rs`**：
   - 核对读端 `config_response` 是否对所有凭据/密钥/代理密码/cookies 严格脱敏（只返回 `*_mask`/`*_configured` 与 `secret_revision`，绝无明文泄露）；
   - 核对写端 46 字段局部更新、`expected` 三方冲突前置校验、14 敏感字段变更检测与 `expected_secret_revision` CAS 冲突返回 409 的完整性与边界条件；
   - 核对相对 `cookies_file` 路径解析是否已改用 `storage::global().data_dir()`，确保零 `current_exe()`/`executable_dir()`/`global_paths()`；
   - 核对是否复用 `stream_control::monitor_toggle_enable_rejected_response`（`pub(super)`），无复制粘贴；
   - 核对所有同步 `storage::global()` 调用是否在 `spawn_blocking` 内执行，无阻塞 tokio async worker 或死锁风险。
2. **`crates/biliup-relay/src/webui/api/manage.rs`**：
   - 核对 `areas.json`/`channels.json` 读写、单事务变更、冲突错误映射、`remap_after_areas_change()` 与集群同步薄桩；核对同步存储调用是否均在 `spawn_blocking`。
3. **`crates/biliup-relay/src/webui/api/setup.rs` 与 `setup_data.rs`**：
   - **彻底剔除核查**：确认完全无单密码/会话残留（`AuthState`/`HeaderMap`/`ConnectInfo`/`SET_COOKIE`/`PasswordMutation`/`Sessions`/密码写分支）、零 `updater` 与 `std::process::exit`、零 bat/screen 重启脚本、零 `is_tauri` 与 `crate::deps` 重复实现；
   - 核对 B 站扫码 3 端点：本地 `qrcode` 生成 SVG、4096 字节载荷上限检查、无第三方外部二维码服务调用；
   - 核对 `apply_setup_documents` 原子事务与失败回滚、`preview_setup_favorites` 过期前本地拒绝、`parse_area_catalog` 归一化与拒空。
4. **`crates/biliup-relay/src/webui/api/crop.rs`（子进程与命令安全重点）**：
   - 逐行审查 `capture_frame` 及全部外部子进程调用（`yt-dlp`/`streamlink`/`ffmpeg`）：
     - 是否统一走 `spawn_blocking` / `subprocess::command_output_with_timeout` 且不阻塞 tokio async worker；
     - 是否配置 `Stdio::null()` 与 `configure_no_window`；
     - 超时路径是否真正 `kill()` + `wait()` 彻底回收，无僵尸/孤儿进程隐患；
     - 命令参数是否存在选项注入/路径穿越/参数误用（如 `ffmpeg` 版本探测严禁 `--version`，截帧参数需真实合法）；
   - 核对裁切矩形校验、`update_ffmpeg_cache` clamp `1..=60` 与未知平台拒绝逻辑。
5. **`crates/biliup-relay/src/webui/api/storage.rs`（加密存储与敏感路径重点）**：
   - 所有 `storage::global()` 同步调用是否全部包在 `spawn_blocking` 中；
   - `restore` 是否在 base64 解码与底层 128MiB 检查之前先做 **48 MiB base64 长度预检**；
   - 导出/恢复是否保留二次密码直传 `crypto::export`/`crypto::restore`（PBKDF2 600k），导出响应是否设置 `Cache-Control: no-store`，恢复成功后是否广播 `webui::events::publish(CONFIG)` 并触发状态刷新；
   - `player-filter` 是否严格校验 `1 MiB` 上限 + 禁 `\0` + `expected_revision` CAS；
   - YouTube Cookies 导入与清除是否均严格执行 `expected_revision` CAS；
   - `storage_sync_capabilities` 是否已彻底去除 `AuthState` 依赖。
6. **`holodex_auth.rs`、`youtube_api_status.rs`、`api/mod.rs`、`compat/cluster.rs`**：
   - 核对 `compat/cluster.rs` 新增 8 个薄桩是否均为单机安全最小语义且标明 `// Phase 3 集群迁入后替换`；
   - 核对无模块级 `#![allow(dead_code)]` 滥用（仅允许精准项级 allow）；
   - 核对全部新增与修改文件命名、模块导出、错误码与日志无异常。

## 4. 测试真实性与卫生审查
- 逐条核对本卡 32 条测试（上游 28 条归属中 2 已存在 + 25 原样 + 1 事务重写，及新增敏感路径与子进程超时测试）：
  - 确认 0 个 `#[ignore]`、0 个真实外网请求、0 个写入真实 `$HOME/.config/bilistream/keys` 的路径；
  - 检查 `crop.rs` 超时测试是否可靠、并发安全、且真正验证进程回收而非脆弱 sleep；
  - 检查加密备份/恢复、player-filter、Cookie CAS 测试是否实质覆盖了失败/拒绝/409 分支，不存在只测 happy path 或假断言；
  - 检查共享全局状态测试的锁顺序与失败收尾清理（如持有全局 `storage` 测试锁，断言失败时不得污染后续并发测试）。

## 5. 专项评估建造者附注的 3 个边界问题
请在报告中单独给出一节，基于真实源码与上游对照逐条给出明确技术结论（是否构成 P1 阻塞，或可接受/留 P2-05 处理）：
1. `setup_command` 从 `./bilistream` 改为 `./biliup`：核查精确位置与调用方预期，判断是否合理；
2. `trigger_login` / `check_login_status` 未迁入：对照上游 `setup.rs` 核查两函数具体职责，判断在 P2-04 边界内是否允许未迁、以及 `P2-05` 挂载路由前是否需要补迁其中之一；
3. 首次提交因环境变量导致署名错误、在未推送前 `git reset --soft` 重做为 `453c816c144715a91cee3f88522ffd715ce41ffd`：核验远端与提交历史是否完全干净合规。

## 6. 输出格式（正文直接输出完整审查报告，供编排者归档）
- 开头第一行必须明确给出：`VERDICT: NO_BLOCK` 或 `VERDICT: BLOCK`；
- 审前/审后锚点核对表（HEAD / HEAD^1 / tree / diff SHA256 / 文件白名单 / 零依赖 / 署名 / `git diff --check` / `ls-remote`）；
- 问题清单按 `P0` / `P1`（阻塞）与 `P2`（不阻塞建议）严格分级，每条必含 `文件:行号` + 源码证据 + 风险/影响 + 最小修法；
- 8 个模块 + 测试审查结论表；
- 3 个专项边界问题的逐条技术评估；
- 明确列出本次只读审查未覆盖的边界（如未跑全量编译/真实联网）。