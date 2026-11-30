# 任务书：INV-02（全面深入彻查 biliup 仓库）

- 主项目根绝对路径：`/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>`
- 任务号：`INV-02`
- 目标仓库：`yayoinoyume/biliup`（本地路径：`/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/biliup`）
- 基准 SHA：`98370ec7cdfbc12003f945f3d529b3e173b1f9e2`
- 允许写入路径白名单（仅产物）：
  - `docs/work/INV-02/evidence.md`
- 产物落点：`/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INV-02/evidence.md`
- 冻结验收命令（SHA256: `3dcb35560c7f5536892e0a3d3f20281179d39e038179e8acd1dc76a446eaf378`）：
  ```bash
  test -s "/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INV-02/evidence.md" && rg -n "^## " "/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INV-02/evidence.md"
  ```

## 1. 目标
全面深入彻查 `biliup` 仓库的 Rust Workspace、全部 crates、WebUI 前端、Tauri 桌面端、数据库/配置、B站认证、录播下载/弹幕/上传引擎及依赖树，产出一份带精确文件路径与行号的完整事实证据包，为把 `bilistream` 全部功能整合进 `biliup` 提供精准的代码级底座事实。

## 2. 证据
- 仓库顶层结构包含：`Cargo.toml`（workspace 成员：`crates/biliup`、`crates/biliup-cli`、`crates/stream-gears`、`crates/danmaku`、`crates/danmaku-factory`，version `1.3.5`，resolver `3`）、`app/`（Next.js）、`tauri-app/`、`schemas/`、`docs/`、`Dockerfile`、`docker-compose.yml`、`package.json`。
- 根 `Cargo.toml` 已观测公共依赖：`tokio 1`、`reqwest 0.13.4`、`serde 1.0`、`serde_json 1.0`、`serde_yaml 0.9.34`、`toml 0.8`、`chrono 0.4`、`time 0.3`、`regex 1.11.1`、`tracing 0.1`、`thiserror 2`、`error-stack 0.6.0`。

## 3. 做什么
按以下 10 个维度逐一彻查代码，每条结论必须附 `文件路径:行号`（无法确认标 `UNKNOWN`）：
1. **Workspace 与 5 个 crate 全景职责**：逐一盘点 `crates/biliup`、`crates/biliup-cli`、`crates/stream-gears`、`crates/danmaku`、`crates/danmaku-factory` 的 `Cargo.toml` 依赖、模块树与核心职责边界（以及是否已有 Python 绑定或纯 Rust 实现）。
2. **启动入口、运行模式与生命周期**：彻查 `biliup-cli` 的全部子命令（如 `server`、`upload`、`login`、`download` 等）、Server 启动流程、后台任务调度器（worker/manager/actor/tokio task）、优雅停机与信号处理。
3. **B站认证、凭据管理与 API 客户端**：彻查 `crates/biliup` 中已有的 B 站客户端能力（扫码登录、短信/密码登录、Cookie/Token 刷新、凭据存储格式与路径、多账号支持、是否已有直播间控制/推流相关接口或仅有投稿/基础接口）。
4. **直播监控与下载引擎（已有插件/拉流能力）**：彻查 `biliup` 当前如何监控直播间、支持哪些平台（YouTube/Twitch/B站/其他？）、是否已有拉流/转封装/FFmpeg/streamlink/yt-dlp 调用、如何管理录播任务状态机与并发控制。
5. **弹幕模块能力盘点**：彻查 `crates/danmaku` 与 `crates/danmaku-factory` 的实现（是否已包含 B 站直播弹幕 WebSocket 客户端？协议解析能力与 `bilistream` 的关系？）。
6. **数据库、配置与持久化体系**：彻查 `biliup` 使用的数据库引擎（SQLite/SQLx/SeaORM/其他）、表结构与迁移目录/机制、配置文件格式与加载优先级、数据目录约定。
7. **后端 HTTP/WebSocket API 与安全机制**：彻查 Web 服务器框架（Axum/Actix/其他）、全部 API 路由分组、中间件（认证、CORS、静态资源嵌入方式）、实时推送机制（SSE/WS/轮询）。
8. **前端 WebUI 与 Tauri 桌面端架构**：彻查 `app/`（Next.js 版本、UI 组件库、状态管理、API 调用方式、页面路由、国际化、静态导出配置）以及 `tauri-app/`（Tauri 版本、Rust 侧命令、如何拉起或集成后端服务）。
9. **构建、打包、测试与外部依赖**：盘点全仓 Rust edition/MSRV、关键依赖版本与 TLS 后端（`reqwest` / `rustls` / `native-tls` / `aws-lc-rs` / `ring`，重点排查与 `bilistream` 可能冲突的 crate 特性）、Docker 镜像基础环境与打包工具、CI workflow 与现有测试套件。
10. **扩展点与架构约束（纯事实）**：列出 `biliup` 中注册新后台服务、新数据库表/迁移、新 API 路由、新 CLI 子命令、新前端页面、新 crate 的真实代码入口位置。

## 4. 不许碰
- 严禁修改 `biliup` 或 `bilistream` 仓库中的任何文件。
- **严禁读取 `.env`、`.env.development`、`.env.production` 或任何包含凭据/密钥的文件**（注意仓库根存在 `.env*`，绝对不要读取其内容）。
- 不提出整合设计方案或架构建议（只给客观事实证据）。

## 5. 约束
- 先核实当前仓库 HEAD 是否为 `98370ec7cdfbc12003f945f3d529b3e173b1f9e2`；如工作副本不同，以 `/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/biliup` 为准。
- 所有命令行操作必须设置超时（如 `timeout 30`）。
- 结论必须有精确 `相对路径:行号` 支撑；查不到的标 `UNKNOWN`，禁止猜测。
- 请将完整证据包以清晰 Markdown（使用 `## ` 二级标题对应上述 10 个维度）写入 `/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INV-02/evidence.md`；如果因角色权限无法写盘，请在最终回复中完整输出全部内容。

## 6. 验收标准
- 运行冻结验收命令 `test -s "/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INV-02/evidence.md" && rg -n "^## " "/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INV-02/evidence.md"` 退出码为 0，且输出包含全部 10 个维度的 `## ` 章节标题。
- 每个 crate、API 路由组、数据表、认证机制、前端页面与依赖/TLS 特征均附具体文件路径与行号。
