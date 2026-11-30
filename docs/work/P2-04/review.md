# P2-04 独立只读审查报告（r1，归档自 session <SESSION_ID>）

VERDICT: BLOCK

# P2-04 独立只读审查（r1）

受审：`453c816c144715a91cee3f88522ffd715ce41ffd`，父 `cda17eaf9103a9e4b2d9f87b8c1ff03b93126079`，11 文件 +4184/-2。方法：源码级审查 + 上游 `yayoinoyume/bilistream@9fcf7cf6` 逐文件对照（/tmp 浅克隆，审完已删）。**未编译、未跑测试**（本机无 cargo/rustc，worktree 无 target）。

## 1. 锚点核对（审前/审后各一次，无漂移）

| 项 | 期望 | 实测 | 结论 |
| --- | --- | --- | --- |
| HEAD | 453c816…ffd | 453c816…ffd | ✅ |
| HEAD^1 | cda17ea…079 | cda17ea…079 | ✅ |
| tree | 922380d…835 | 922380d…835 | ✅ |
| diff SHA256 | 0c680bb…ac7 | 0c680bb…ac7（前后一致） | ✅ 无 drift |
| 规模 | 11 文件 +4184/-2 | 同 | ✅ |
| 白名单 | 仅 `crates/biliup-relay/src/**` | 11 文件全在 `src/{compat,webui/api}`；Cargo 三件套 / biliup-cli / app / `webui/state.rs` 0 改动 | ✅ |
| 署名 | noreply | author=committer=`111715843+yayoinoyume@users.noreply.github.com` | ✅ |
| `diff --check` | exit 0 | exit 0 | ✅ |
| `ls-remote` | relay-integration=cda17ea、P2-04=453c816、master 未推 | 一致（master 98370ec，本地=远端） | ✅ |

`git status --porcelain` 审前审后均空；未改任何文件。环境说明：文件列表层把存储模块显示成 `storage.rs`，`ls | od -c` 与 `git ls-tree` 证明磁盘/仓库文件是 **`storage.rs`**（同一文件的显示别名，`mod.rs:15 pub mod storage;` 正常解析，无 E0583）。`review.md` 写在主项目根 `docs/work/P2-04/review.md`（新建该目录，仅此一个文件）。

## 2. 两轴

**规格轴：达标，但有一处"少做"。** 脱敏读端、46 字段局部更新、`expected` 三方校验、14 敏感字段 `expected_secret_revision` CAS→409、`cookies_file` 改走 `storage::global().data_dir()`（config.rs:614-620）、复用 `pub(super)` 拒绝响应（stream_control.rs:786）、扫码 3 端点本地 SVG+4096 上限、`apply_setup_documents` 单事务回滚、收藏夹过期前本地拒绝、分区目录归一化+拒空、子进程 `Stdio::null`+`configure_no_window`+kill/wait、裁切校验与 `1..=60` clamp、未知平台拒绝、48 MiB 预检先于解码、`no-store`、恢复后广播 CONFIG、filter 1 MiB/禁 `\0`/CAS——逐条核对为真。唯一"少做"=P1-1。

**标准轴：与项目规范一致，除"同步存储调用落在 async worker"的既存问题。** `#[allow(dead_code)]` 均项级（setup.rs:267、egunts.at:189）；模块级 `#![allow(dead_code)]` 在 BASE 已存于 `compat/cluster.rs:1`，非本卡引入。无死锁路径（`PERSISTENCE_LOCK` 只在 spawn_blocking 内持有）。

**打假 3 问**：① `storage_status` 的 `"schema":1`、capabilities 的 `config_sync:2` 是协议常量，上游同源，不构成顶替；② 除 P1-1，其余操作都真落盘/真起进程；③ 32 条测试（8 模块 29 + mod.rs 3）均在 `#[cfg(test)]`，断言返回值/HTTP 状态/存储快照/`/proc` 进程状态，0 `#[ignore]`、0 外网、0 真实密钥目录。

## 3. 问题清单

### P1（阻塞）

**P1-1 弹幕指令开关的运行时副作用被空桩吞掉，注释与实现相反**
- `compat/cluster.rs:351-352`：注释"单机直接改本地开关"，实现是 `pub async fn apply_danmaku_command_runtime_state(_enabled: bool) {}`。
- 调用方 `webui/api/config.rs:928-929`（保存 `enable_danmaku_command` 后唯一生效点）。
- 本仓库已有完整本地语义：`plugins/danmaku.rs:1267/35/1192/1285`（经 `plugins/mod.rs:36 pub use danmaku::*` 可达），同逻辑 `runtime.rs:1494-1503`；上游 `cluster/sync.rs:203-212` 确实做本地生效。
- 影响：门闸 `is_danmaku_commands_enabled` 与客户端启停都不立即生效，只能等 `run_bilistream` 顶部 `sync_danmaku_client`（runtime.rs:2829）；而纯弹幕改动不会调用 `set_config_updated()`（config.rs 仅在 `monitor_reload_needed` 时置位），等待上界 = `cfg.interval`，且写端对 `interval` 无上限校验 → 关闭弹幕指令后室内指令仍可执行到下一轮。用户可见开关"假生效"。
- 最小修法：
```rust
pub async fn apply_danmaku_command_runtime_state(enabled: bool) {
    crate::plugins::enable_danmaku_commands(enabled);
    if enabled {
        if !crate::plugins::is_danmaku_running() { crate::plugins::run_danmaku(); }
    } else if crate::plugins::is_danmaku_running() {
        crate::plugins::stop_danmaku().await;
    }
}
```

### P2（不阻塞）

1. `config.rs:90-92` `load_channels()` 同步 SQLite 读在 async worker（经 `get_config`→config_response:206、`update_config`:842）；同文件 cookie 导入已正确进 spawn_blocking（:614-620）。修法：整段搬进 `spawn_blocking`。
2. `manage.rs:73-74,159,194` 同步文档读在 async handler；且 `mutate_document` 把 io 错误压成 String（config.rs:1267-1276），写锁冲突只回 200+success=false，拿不到 409。修法：读包 spawn_blocking；保留 `WouldBlock` 再映射。
3. `setup.rs:26-55` `check_setup` 两次 `revision()` 在 spawn_blocking 之外（上游同源）。修法：并入同一闭包。
4. `setup.rs:274` `storage::contains()` 同步调用在 async fn。同法包起来。
5. `egunts.at:52-58` `storage_status` 只在 spawn_blocking 取句柄，`revision("config.json")` 仍在 async 线程（上游同源）。修法：`configured` 计算移进闭包。
6. `crop.rs:229-241` ffmpeg 的 `-http_proxy` 追加在输出文件之后（输入侧 option 须在 `-i` 前）→ 代理对 HLS 输入不生效；上游同源，非本卡引入。修法：移到 `-i` 之前。
7. `egunts.at:168-180` 48 MiB 预检在 axum 默认 2 MiB body limit 下不可达：**P2-05 挂载 restore 路由必须放开 `DefaultBodyLimit`**，否则恢复恒 413。
8. `cluster.rs:326-333` `fence_cluster_edit` 无条件 `Ok`：单机可落盘 `cluster.enabled=true`（上游 `settings_sync.rs:130-137` 会拒）。修法：拒绝 enabled/peers 变更。
9. `crop.rs:466` 测试名 `capture_frame_tool_times_out...` 实际只测 `run_tool`，未覆盖 `capture_frame` 参数拼装；断言真实，仅命名夸大。
10. egunts 三个测试末尾显式 `storage::shutdown()`（:213/262/300），断言失败即跳过 → 全局句柄指向已删临时目录（锁由 Drop 释放，不死锁）。建议加 Drop 守卫。

## 4. 模块结论

| 模块 | 规格轴 | 标准轴 | 结论 |
| --- | --- | --- | --- |
| config.rs | 脱敏/46 字段/三方校验/14 敏感字段 CAS/`data_dir`/复用拒绝响应 全符合 | 2 处同步 `load_channels()`（P2-1） | 通过（P2） |
| manage.rs | 单事务、`remap_after_areas_change()`、同步薄桩 符合 | 同步读（P2-2）、冲突不映射 409 | 通过（P2） |
| setup.rs | 无 AuthState/HeaderMap/ConnectInfo/SET_COOKIE/PasswordMutation/Sessions/密码分支、无 updater/`exit`/bat·screen/is_tauri/deps（grep 全清）；扫码 3 端点本地 SVG+4096 | `check_setup`/`contains` 同步读（P2-3/4） | 通过（P2） |
| setup_data.rs | 原子事务+回滚（有测试）、过期前本地拒绝、目录归一化+拒空 | 无 | 通过 |
| crop.rs | 子进程全走监督者、裁切校验、clamp 1..=60、未知平台拒绝 | `-http_proxy` 位置（P2-6，上游同源）、测试命名（P2-9） | 通过（P2） |
| egunts.at | 基本全 spawn_blocking、48 MiB 先于解码、PBKDF2 600k、no-store、恢复广播+刷新、filter/Cookie CAS、无 AuthState | `storage_status` 一处（P2-5）、body limit（P2-7）、清理（P2-10） | 通过（P2） |
| holodex_auth.rs / youtube_api_status.rs | 上游同构；密钥仅指纹（`youtube_data.rs:399-416`） | 无 | 通过 |
| mod.rs / cluster.rs | 声明齐全；8 薄桩多有 Phase 3 注释 | **P1-1**；`fence_cluster_edit`（P2-8） | **BLOCK** |
| 测试 32 条 | 0 ignore / 0 外网 / 0 真实密钥目录；备份、filter、Cookie 覆盖失败与 409 | 回收断言真实 | 通过（P2） |

## 5. 三个专项边界

1. **`./bilistream`→`./biliup`：合理且必要。** `crates/biliup-cli/Cargo.toml:10-12` `[[bin]] name = "biliup"`；Windows 同步改 `biliup.exe`（setup.rs:59-63）。不改反而给出错误启动命令。不阻塞。
2. **`trigger_login`/`check_login_status` 未迁：P2-04 边界内允许，不构成 P1。** 上游 `setup.rs:499-525`；`check_login_status` 仅 `storage::contains("cookies.json")`+文案，`trigger_login` 是 `bilibili::login()` 一次性登录（已被扫码取代）。二者不在验收的 3 个扫码端点内，仓库内无调用方（`app/**` 是 biliup 自己的面板，未引用）。P2-05 挂路由前建议补迁 `check_login_status`（3 行），`trigger_login` 可永久弃用（会绕过扫码流）。
3. **`reset --soft` 重做：干净合规。** `cda17ea..HEAD` 只 1 个 commit，author=committer=noreply；远端只有 453c816，无被推过的旧 SHA；`feat/relay-integration`、`master` 未推动；本地 reflog 仅 `reset: moving to HEAD`，无错误署名提交残留。

## 6. 条件模式

- **决策一致性：触发。** 跨 8 模块、改公共错误码与配置写接口、新增 8 个 compat 接口。对照上游逐函数核对：去 AuthState/去面板单密码/去 updater·deps/去 `current_exe`/加超时与 spawn_blocking 都按既定决策执行，无接口改名或语义重写；**唯一偏离 = P1-1**。
- **证据真实性：未触发。** 无第三方数据依赖；建造者 verify 日志未在本会话提供，故未采信任何自述，结论全部来自源码与 git 对象。

## 7. 未覆盖

未编译/未跑测试（编译级正确性、clippy、测试通过率由放行者验证）；未做真实联网（抓帧、B 站扫码、Holodex、HLS、备份恢复跨机）；未验证路由挂载/鉴权/`DefaultBodyLimit`/SSE（P2-05）；Windows 分支未在 Windows 实测。

---

**需要你决定/知道的：**

1. P1-1 是否按上面 4 行修法让建造者补（我判 BLOCK 的唯一硬阻塞项）。
2. P2-7 是否写进 P2-05 任务书（restore 路由的 body limit 不放，恢复功能不可用）。
3. 审查报告已落盘 `docs/work/P2-04/review.md`（主项目根，新建目录）；如需别的绝对路径告诉我，我改。
4. 按只读纪律我**没有**把 `session/0329b1f6` 重命名（避免动被审仓库的分支引用）；如需重命名请下指令。
5. 结论依据源码与 git 对象；编译与测试仍须放行者自跑——P1-1 不依赖编译即可证明，其余 P2 均为代码级观察。
