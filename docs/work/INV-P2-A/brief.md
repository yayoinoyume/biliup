# INV-P2-A 任务书：上游 bilistream 的 history 与 webui 后端全貌摸底

- **角色**：调查员（只读取证，严禁修改任何文件、严禁提交、严禁写文件、严禁提主观设计方案）
- **目标仓库**：`yayoinoyume/bilistream`（先执行 `timeout 30 git checkout --detach 9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287` 并核对 `git rev-parse HEAD == 9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`）
- **产出方式**：在最终回复中输出完整的结构化证据包（由编排者归档至 `docs/work/INV-P2-A/evidence.md`），每条结论必须附确切 `文件:行号` 与源码证据，无法确认项一律标 `UNKNOWN`。

## 调查问题清单
1. **`src/history/**` 全貌清点**：
   - 文件清单、各自代码行数、测试数量与测试名列表；
   - SQLite 数据库名、全部建表 SQL / 索引 / schema 迁移逻辑（标出表名、字段、行号）；
   - 对外公开 API 与 `SessionGuard` 完整签名及行为（重点核对 `live_key`、`live_book`、`run_exited_at`、`refresh_config`、`start/start_with_area/record_ffmpeg_started/record_ffmpeg_exited/finish/Drop`）；
   - 对 `storage` / `config` / `events` / `cluster` / `plugins` / `webui` 的全部跨模块依赖边（给出文件:行号）；
   - 所需外部 crate 依赖清单（对照 `Cargo.toml`）。
2. **`src/webui/**` 后端全貌清点**：
   - 文件清单、各自代码行数、测试数量（区分 Rust 后端与内嵌静态前端资产）；
   - 逐条列出全部 HTTP/SSE 路由表：`Method | Path | Handler 文件:行号 | 读/写/流 | 功能说明 | 归属阶段（Phase 2 核心 / Phase 4 QQ通知或公开状态页 / Phase 5 集群 / 淘汰旧认证）`；
   - 重点核对：状态缓存 `StatusData` / `BiliStatus::apply_network` / `apply_live_status` / `update_status_cache` 的真实实现与刷新链路；
   - 重点核对：实时日志/事件 SSE 接口路径、事件格式、心跳与断连清理逻辑；
   - 重点核对：配置读写、备份导出/导入（含脱敏/加密）、向导、频道/分区 CRUD、Holodex 导入、YouTube Handle 解析、画面裁剪/时移、人脸认证、控制启停/切流等接口的输入输出契约；
   - 所需外部 crate 依赖清单（检查是否用到 `axum`、`tower`、`tokio-stream`、`zip` 等，特别是注意是否有 Phase 1 禁用的依赖）。
3. **事实依赖关系汇总**：列出 `history` 与 `webui` 之间、以及它们对 `notify` / `cluster` 的精确耦合点（行号级），为 Phase 2 拆分任务卡提供客观依据。
