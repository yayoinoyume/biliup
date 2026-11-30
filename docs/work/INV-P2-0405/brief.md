# INV-P2-0405 只读取证任务书：P2-04 与 P2-05 施工前源码级精查

你是**只读调查员**。你的唯一目标是**只读取证**，填补 `INV-P2-0304` 未能看到 `crates/biliup-relay` 及最新宿主侧代码留下的源码级缺口，为即将立刻派发的 `P2-04`（业务 API 第二批）与 `P2-05`（宿主 `/v1/relay/*` 挂载、权限统一与生命周期收官）提供精确到 `文件:行号` 的施工事实。

## 一、取证对象与铁律
1. **目标仓库（当前工作区）**：`yayoinoyume/biliup`，分支 `task/phase2/P2-03`（含 P2-01 + P2-02 + P2-03 最新完整源码）。请开场先记录 `git rev-parse HEAD` 与 `git status --porcelain`。
2. **上游参考仓库（只读）**：`/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/bilistream`（应为 `HEAD = 9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`，请核验）。
3. **严格只读铁律**：
   - 严禁修改任何仓库文件、严禁 git commit / push / branch 变更、严禁运行 `cargo` / `npm` 构建或测试；
   - 所有 shell 命令必须带严格 `timeout`（如 `timeout 20 ...`）；
   - 未知项明确标 `UNKNOWN`，禁止猜测；不要提大段设计方案，只给可验证的源码事实、精确文件行号、符号签名与冲突点；
   - 将完整证据包直接输出在最终回复正文中（编排者负责归档到 `docs/work/INV-P2-0405/evidence.md`）。

## 二、维度 A：P2-04（业务 API 第二批）源码级施工取证

针对上游 `bilistream/src/webui/api/` 中的 8 个目标文件：
`config.rs`、`manage.rs`、`setup.rs`、`setup_data.rs`、`crop.rs`、`storage.rs`、`holodex_auth.rs`、`youtube_api_status.rs`（以及 `api/mod.rs` 中属于它们的共享辅助函数/验证函数/测试）：

1. **现有依赖与外部 crate 精确核对**：
   - 核查这 8 个文件（含 `qr_code_data_url`、`validate_websub`、`crop` 校验、`rusqlite::version()`、压缩/编码/图像/multipart 等）import 的全部外部 crate，并逐一对照当前 `biliup/Cargo.lock` 与 `biliup/crates/biliup-relay/Cargo.toml`；
   - 重点查清：**`P2-04` 是否可以零新增依赖完成，或者到底缺哪些 crate（如 `qrcode`？）**；如缺，检查 `biliup/Cargo.lock` 里是否已存在，是否会触碰 `libsqlite3-sys` / `native-tls` / `openssl-sys`。
2. **与 `biliup-relay` 现有模块的真实接口对齐**：
   - 逐一检查 `crates/biliup-relay/src/` 现有代码（`webui/`、`storage/`、`plugins/`、`bilibili/`、`config/`、`compat/`），列出这 8 个文件调用的**已存在符号（精确路径与签名）**与**缺失或签名有差异的符号**（如 `plugins::holodex_account`、`plugins::youtube_cookies`、`bilibili::login`/`get_login_qrcode`/`poll_login_status`、`storage::global()` 备份恢复导出 API、`config::*` 等）。
3. **淘汰项与 Phase 3 占位清单**：
   - 精确列出 `setup.rs` / `config.rs` / `manage.rs` 中涉及**淘汰功能**（单密码登录/改密、自更新 `updater`、`deps` 安装）和**Phase 3 集群功能**（如 `schedule_managed_document_sync_after_change`、`cluster` 节点同步/转发）的精确行号与最小剥离/no-op 边界。
4. **P2-04 全部原生测试清单（零遗漏）**：
   - 统计上述 8 个文件 + `api/mod.rs` 属于 P2-04 的 3 条延后测试（`websub_settings_accept_only_http_urls_and_real_ports`、`qr_images_are_local_svg_and_oversized_payloads_fail`、`crop_update_validation_rejects_incomplete_or_zero_size`）的全部非 `#[ignore]` 测试名称、所在文件与行号，标注哪些需替换/剥离（如涉及单密码或 updater 的测试）。
5. **敏感路径约束事实**：
   - 列出 48MiB 备份恢复体检查、加密备份导出/恢复二次密码校验、YouTube Cookies CAS 写入、`player-filter` 1MiB+禁 NUL、凭据脱敏与 `secret_revision` CAS 的上游精确行号与在 `biliup-relay` 中对应底层函数。

## 三、维度 B：P2-05（宿主挂载、权限与生命周期收官）源码级取证

在当前 `biliup`（`task/phase2/P2-03`）源码中实读并给出精确行号与代码事实：
1. **宿主侧现状**：
   - 实读 `crates/biliup-cli/src/server/app.rs`、`router.rs`（或路由注册处）、`api/relay.rs`（如有）、`infrastructure/permissions.rs`、`infrastructure/service_register.rs`、`api/access.rs`、`app/lib/use-me.ts`、`crates/biliup-cli/tests/relay_foundation.rs`、`serve_on_listener.rs`；
   - 精确列出已存在的 `Permission::Relay*` 变体、serde 名称、角色矩阵映射、`app/lib/use-me.ts` 同步断言测试、以及路由全覆盖扫描测试（如 `every_registered_route_is_classified`）的精确扫描规则（扫描哪些文件？如何识别嵌套/merge 路由？）。
2. **鉴权层、SSE 撤销断流与免鉴权路径边界**：
   - 查明 `app.rs` 中 `with_optional_auth` / `route_layer` 的精确挂载顺序，确认 `/v1/relay/*` 必须挂在哪一行之前才能被鉴权保护与路由扫描覆盖；
   - 查明 `biliup-cli` 现有长连接/SSE 撤销信号（如 `auth_revocation` 或类似 `watch::Receiver`）类型与获取路径，与 `biliup-relay::webui::events::sse_stream` 签名的精确衔接方式；
   - 查明 `POST /v1/relay/storage/restore` 的 48MiB `DefaultBodyLimit` 如何局部挂在单路由上（不放宽全局 body limit）；
   - 查明 WebSub 回调路径（`/websub` 或 `/v1/relay/websub`）及公开状态页路由在当前架构下的位置与鉴权边界。
3. **`P2-G` 临时出口与后台 worker 生命周期接线清单**：
   - 搜索 `crates/biliup-relay/src/**` 中所有 `#[doc(hidden)]`、`compat::` 残余、以及 `start_status_refresh_worker` / `start_stream_list_worker` 的定义和当前调用点；
   - 核查 `RelayService`（`crates/biliup-relay/src/service.rs` 或 `lib.rs`）的 `start()` / `shutdown()` 生命周期结构，列出 P2-05 统一拉起并优雅停机所有后台 worker 的精确接线点。
4. **P2-03 + P2-04 路由全表汇总（供 P2-05 挂载与权限定级）**：
   - 汇总 P2-03（已迁入 `crates/biliup-relay/src/webui/api/`）与 P2-04（待迁入）全部待挂载 HTTP/SSE 路由的方法、建议 `/v1/relay/*` 路径、对应 handler 符号、以及建议归属的现有 `Permission::Relay*` 权限级别。

## 四、输出格式
按「0. 取证前置（双仓 HEAD/状态）→ 1. 一句话总结 → 2. 维度 A（P2-04 源码级清单）→ 3. 维度 B（P2-05 源码级清单）→ 4. 风险与前置决策点（纯事实）→ 5. UNKNOWN 项」结构输出，确保每条事实都有 `文件:行号`。
