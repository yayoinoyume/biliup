# Phase 2 实施路线图（后端 API、SSE、统计与权限统一）

基于双路只读摸底证据 `docs/work/INV-P2-A/evidence.md` 与 `docs/work/INV-P2-B/evidence.md` 拆分为 5 张单向依赖叶子任务卡（基准提交 `574db234c41f341301f4297125ebe18394bcc3de`）：

1. **P2-01（Phase 2 底座加固与状态/事件总线就绪）**
   - 清理 Phase 1 r2 审查遗留的前置债务（P2-A Drop 释放 store、P2-B 并发 spawn/stop epoch、P2-C stop 超时后 cleanup_pending、P2-D MonitorStopOutcome 枚举、P2-E Linux 平台门、P2-F track_local_publisher_for_test 判重）；
   - 补齐真实进程内 `StatusData` 状态缓存（含 `BiliStatus::apply_network`、`update_status_cache_with`、`status_snapshot`、`request_status_refresh`、`refresh_status_cache_config_from`，闭合 P2-3）与轻量无环 UI 变更广播总线 `ui_events`（`STATUS`/`CONFIG`/`HOLODEX`/`HISTORY`/`CLUSTER`，彻底斩断 `history -> webui` 循环依赖）；
   - 零外部依赖变动，纯 `crates/biliup-relay/**`。
2. **P2-02（`history.sqlite` 统计引擎全量迁入）**
   - 迁入 `bilistream/src/history/**`（schema v8 10 表 / 17 索引 / 1 视图 / 10 触发器、单写线程、query、live_book、bili、maintain、enrich、capture + 全部原生非 ignore 测试）；
   - 删除 `compat/history.rs`，切到真实 `crate::history`（闭合 P2-5 `SessionGuard`），writer 通知直连 `ui_events::publish(HISTORY)`，接入 `RelayService` 启停（`events::seal()` 前启动、`shutdown()` 时 flush）。
3. **P2-03（业务 API 处理器层 — 第一批：状态/SSE/控制/切流/预告/历史/日志）**
   - 迁入 `status`（含后台状态刷新 worker）、SSE 变更流（适配 `biliup-cli` 撤销断流）、`stream_control`、`stream_switch`、`stream_list`/`admin_stream_list`、`history` API（ETag + 1MiB 限制 + clean）、`logs`/`deps`/`version`。
4. **P2-04（业务 API 处理器层 — 第二批：配置/管理/向导/裁剪时移/存储备份恢复）**
   - 迁入 `config`（脱敏 GET + `secret_revision` CAS POST + 优先频道）、`manage`（频道/分区 CRUD）、`setup`/`setup_data`（向导/Holodex 收藏/YouTube Handle/B站扫码登录/房间号，剔除淘汰单密码与自更新）、`crop`（抓帧裁剪/时移）、`storage`（备份/48MiB 恢复/YouTube Cookies/player-filter）、`holodex_auth`/`youtube_api_status`。
5. **P2-05（`biliup-cli` `/v1/relay/*` 全量挂载、`permissions.rs` 权限统一与 `--auth` 审计收官）**
   - 挂载全部 `/v1/relay/*` 路由（含 SSE 撤销断流与 WebSub 回调评估）；
   - 收敛 `P2-G` 临时 `#[doc(hidden)]` 测试入口；
   - `permissions.rs` 完整分类 + 路由扫描纳入 `api/relay.rs` + `access.rs` 角色矩阵测试 + `--auth` 下 401/403/200 端到端集成测试。
