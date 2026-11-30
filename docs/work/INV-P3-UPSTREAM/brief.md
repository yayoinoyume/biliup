# INV-P3-UPSTREAM 调查员任务书（对比 bilistream 原网页与 biliup 已挂 64 条 `/v1/relay/*` API，产出精确契约映射与 Phase 3 拆卡蓝图）

你是只读调查员（**严禁**修改任何仓库文件，不得提交/推送）。请基于：
- 当前后端基线：本工作树 `yayoinoyume/biliup`（先 `git fetch origin && git checkout --detach 2a23793f3ea6d7121e8c6f007addc471f810fa3f`，确认 `HEAD == 2a23793f3ea6d7121e8c6f007addc471f810fa3f`）
- 上游参考仓库：本机只读路径 `/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/bilistream`（`HEAD == 9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`，只读查阅严禁改动）
最终回复正文直接输出完整证据包与 Phase 3 拆卡建议（由编排者归档至 `docs/work/INV-P3-UPSTREAM/evidence.md`）。

## 必须查清的 4 个核心模块
1. **64 条 `/v1/relay/*` 精确契约总表（零猜测，全部核对 `biliup` 当前 Rust 代码）**：
   - 逐条读取 `crates/biliup-cli/src/server/api/relay.rs` 与 `crates/biliup-relay/src/webui/api/*.rs`；
   - 按功能分组列出全部 64 条路由的：HTTP Method、完整路径（含 `/v1/relay` 前缀）、所需权限（`RelayView`/`RelayControl`/`RelayConfig`）、Request Query/JSON/Body 类型与精确字段名、Response JSON 精确字段名（含 `Content-Type` 如下载流/SSE）；
   - 详细列出 `GET /v1/relay/events` SSE 推送的所有事件类型与 JSON payload 结构（对照 `crates/biliup-relay/src/webui/events.rs`）。
2. **上游 `bilistream` WebUI 全功能页面与交互盘点**：
   - 读取 `/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/bilistream` 中前端源码（HTML/JS/CSS），按页面/区块梳理完整功能清单：
     - 总览与控制（B站直播间/YT/TW/NC/优先频道状态卡片、开播/关播/强制刷新/防撞车状态、直播预告列表、人脸认证二维码/状态弹窗、首次配置向导 Wizard）；
     - 频道与分区管理（三平台频道增删改、优先级、自定义标题/分区/裁剪、Holodex 收藏导入、YouTube Handle/URL 解析、B 站分区树选择、弹幕豁免名单）；
     - 画面裁剪与时移缓存弹窗（实时抓帧预览、拖拽/坐标裁剪参数、HLS 时移开关与缓冲配置）；
     - 转播设置与安全运维（通用/风控/弹幕指令/FFmpeg/WebSub/代理设置、B 站账号/Cookie 导入与桥接、Niconico Session 状态与校验、加密备份导出与 48MiB 恢复上传）；
     - 推流统计与开播日历（汇总指标、趋势图表、日历视图、明细表格与 CSV/清理操作）；
     - 实时日志面板（SSE 实时流、级别筛选、暂停/清屏/历史加载）；
   - 明确划出「Phase 3 实现」vs「Phase 4 留白（QQ 通知、公开状态页）」vs「Phase 5 留白（多节点集群）」vs「永久废弃（`trigger_login`、`/update/*`）」。
3. **前后端契约缺口与潜在雷区检查**：
   - 检查 64 条后端接口是否已完整支撑 Phase 3 全部页面，有无字段脱敏导致编辑回填异常（如密码/密钥/Cookie 留空不覆盖的语义）、时间格式、分页参数、multipart/octet-stream 备份恢复请求体格式（与 `restore_storage_backup` 精确对齐！）、错误响应结构不统一等问题，给出明确处理方案。
4. **Phase 3 拆卡蓝图（P3-01 ~ P3-0N）**：
   - 拆分为 4~5 张职责清晰、边界干净、尽可能支持并行或短链推进的实施卡片（例如：共享类型+API客户端+导航权限底座、总览+向导+人脸认证、频道分区+裁剪/时移弹窗、设置+备份恢复+账号桥接、统计日历+实时日志）；
   - 每张卡给出明确的文件白名单、依赖关系与验收要点。
