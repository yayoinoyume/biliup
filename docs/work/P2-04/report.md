# P2-04 建造者施工报告（r1，归档自 session <SESSION_ID>）

已完成并推送。以下为完整施工报告（完整版已写入 `docs/work/P2-04/report.md`，运行记录在 `.work/runs/P2-04.builder.1.json`）。

## 1. 提交指纹

| 项 | 值 |
| --- | --- |
| 分支 | `task/phase2/P2-04`（worktree 由 `session/03d9a44d` 改名） |
| HEAD | `453c816c144715a91cee3f88522ffd715ce41ffd` |
| HEAD^1 | `cda17eaf9103a9e4b2d9f87b8c1ff03b93126079` ✅ |
| tree | `922380d320756c43058f937fda83d01108307835` |
| `git diff BASE..HEAD \| sha256sum` | `0c680bbf3c33df6db02b6c17b734560287ab1774597b3d5d2ed52fa4c9909ac7` |
| 规模 | 11 文件，+4184 / −2 |
| 白名单 | 越界命中 `NONE`（全部在 `crates/biliup-relay/src/**`） |
| 零依赖 | `Cargo.lock` / 根 `Cargo.toml` / relay `Cargo.toml` / `biliup-cli` / `app` 改动文件数 = 0 |
| 署名 | author 与 committer 均 `YAYOIの夢 <111715843+yayoinoyume@users.noreply.github.com>`（`%ae`/`%ce` 的 sha256 与基线提交逐字节一致） |
| 工作树 | `git status --porcelain` 空；`git diff --check BASE..HEAD` exit 0 |

文件：`config.rs`(1408) `setup.rs`(722) `crop.rs`(566) `setup_data.rs`(490) `storage`(372) `manage.rs`(360) `mod.rs`(+97) `holodex_auth.rs`(96) `compat/cluster.rs`(+44/−1) `youtube_api_status.rs`(28) `stream_control.rs`(1/−1)。

## 2. 迁移 / 裁剪对照（要点）

- **config.rs**：60+ 键读端（凭据只出 `*_mask`/`*_configured` + `secret_revision`）、46 个 `Option<T>` 写端、`expected` 三方校验、14 个敏感字段 `expected_secret_revision` CAS→409、`priority-channel`、`HistoryPatch`、豁免三件套校验。相对 `cookies_file` 改按 `storage::global().data_dir()` 解析，无 `current_exe()`。
- **manage.rs**：`areas.json`/`channels.json` 读写 + 单事务变更 + 错误映射，保留 `remap_after_areas_change()`。
- **setup.rs / setup_data.rs**：`check_setup`、`save_setup_config`、扫码 3 端点（本地 SVG + 4096 字节上限）、`resolve_bili_room`、`preview_setup_favorites`（过期前本地拒绝）、`get_area_catalog`、`resolve_youtube_channel`、`apply_setup_documents` 原子事务。**剔除**：`panel_password`、`AuthState`/`HeaderMap`/`ConnectInfo`/`SET_COOKIE`/`PasswordMutation`/`Sessions`、`updater`（含 `process::exit`）、bat/screen 重启脚本、`is_tauri`、`crate::deps`。
- **crop.rs**：4 端点 + 2 个按平台读函数 + `crop_config_from_update` + `ffmpeg_cache` clamp。子进程统一走 `subprocess::command_output_with_timeout`（deadline/kill/wait/`Stdio::null`），或 `youtube_cookies::run`；命令名用 `executable_command`。
- **storage（storage.rs）**：`rusqlite::version()` 状态、Cookie CAS、`player-filter`（1 MiB + 禁 NUL + CAS）、备份导出/恢复（**48 MiB base64 预检在解码前**、PBKDF2 600k 直传、恢复后 `publish(CONFIG)` + 状态刷新）、`storage_sync_capabilities` 去 `AuthState`。所有同步 `storage::global()` 均在 `spawn_blocking`。
- **holodex_auth.rs / youtube_api_status.rs**：只读迁入，对接既有插件。
- **compat/cluster.rs 新增薄桩**（均标 `// Phase 3 集群迁入后替换`）：`ClusterLifecycle`、`membership::current_lifecycle`、`fence_cluster_edit`、`shared_settings_version`、`push_cluster_settings_to_peers`、`push_monitored_config_to_peers`、`apply_danmaku_command_runtime_state`、`membership_fencing_capability`。
- 单路由挂载等 P2-05 才用到的 `save_setup_config` / `storage_sync_capabilities` 用**项级** `#[allow(dead_code)]`，未用模块级 allow。

## 3. 测试去向（32 条，lib 741）

| 文件 | 条数 | 说明 |
| --- | --- | --- |
| `config.rs` | 11 | 全部原样迁入 |
| `setup.rs` | 6 | 全部原样迁入 |
| `setup_data.rs` | 5 | 4 原样 + 1 重写（`apply_setup_documents_commits_or_rolls_back_the_whole_bundle`，验证三文档全成功或全回滚） |
| `manage.rs` | 1 | 原样 |
| `api/mod.rs` | 3 | websub / qr / crop 校验（上游同名） |
| `storage` | 4 | 48 MiB 预检、备份往返（正确密码成功+广播 CONFIG+`no-store`，错误密码拒绝）、player-filter（>1 MiB/NUL/CAS 409）、Cookie 导入与清除双向 CAS 409 |
| `crop.rs` | 2 | clamp(1..=60)+未知平台拒绝；`exec sleep` 假脚本超时 `TimedOut` 且 `/proc` 非 Z 非 S |

## 4. 验收实测

```
test result: ok. 741 passed; 0 failed; 0 ignored  (lib)
relay_foundation 6 / serve_on_listener 0 / permissions 1 / permissions(lib) 1 / cli-lib 12  全 ok
REAL_EXIT=0   (冷编译 273s，缓存后 16s)
libsqlite3-sys count=1 ; native-tls/openssl-sys matches=0
```
- 0 warning：`touch lib.rs && cargo check --locked -p biliup-relay --all-targets` → `Finished … 7.61s`，无 warning 行，随后 `git checkout -- lib.rs`。
- 5 次复测：`exit=0`，741/0/0，用时 12/13/13/13/13s，5/5 全绿。
- 卫生：`keys delta=0 (53→53)`、`/tmp/bilistream-* delta=0 (2176→2176)`、僵尸 0、孤儿 `sleep` 0、`git status` 0。
- 推送：`* [new branch] HEAD -> task/phase2/P2-04`（无 `--force`）；`ls-remote` 核对 `feat/relay-integration=cda17ea`、`task/phase2/P2-04=453c816`、`master=98370ec7`（未动）。

## 5. 未测项 / P2-05 待办

真实联网抓帧与转播、分区目录/Holodex/频道解析/扫码的联网路径、非 Linux 交叉编译均未测；`/storage/restore` 的路由级 `DefaultBodyLimit::max(48MiB)` 需 P2-05 单路由配置；`validate_websub` 的「不得与 Web UI 端口相同」因宿主暂无监听端口而延后（已在函数文档标注）；P2-05 挂载清单见 report §5.6。

## 需要你裁决的三点

1. `setup_command` 由 `./bilistream` 改为 `./biliup`（对齐宿主二进制）——是否保留？
2. `trigger_login` / `check_login_status` 未迁入（不在“必须迁入”清单，`trigger_login` 依赖交互式 CLI 登录）。若 P2-05 要挂 `/setup/login-status`，需补迁。
3. 首次提交 `ec2c276` 因宿主预设 `GIT_AUTHOR_EMAIL` 覆盖了 `-c` 而署名错误，**未推送**即用 `git reset --soft` 重做为 `453c816`；全程未 `amend`、未 `force push`。若你认为流程上仍须另开说明，请示下。

跳过项：未做真实联网联调与非 Linux 交叉编译；风险是抓帧/备份恢复在真机上的行为仍需 P2-05 接线后回归。
