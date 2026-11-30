# INV-P2-B 任务书：biliup 宿主服务端 API/权限/生命周期接入点与 biliup-relay@574db234 现状摸底

- **角色**：调查员（只读取证，严禁修改任何文件、严禁提交、严禁写文件、严禁提主观设计方案）
- **目标仓库**：`yayoinoyume/biliup`（执行机 `LAPTOP-PP66IJ89-WSL2`，隔离 worktree，先执行 `timeout 30 git checkout --detach 574db234c41f341301f4297125ebe18394bcc3de` 并确认 `git rev-parse HEAD == 574db234c41f341301f4297125ebe18394bcc3de`）
- **产出方式**：在最终回复中输出完整的结构化证据包（由编排者归档至 `docs/work/INV-P2-B/evidence.md`），每条结论必须附确切 `文件:行号` 与源码证据，无法确认项一律标 `UNKNOWN`。

## 调查问题清单
1. **`crates/biliup-cli/src/server/**` 路由与 API 规范摸底**：
   - 路由装配入口（`app.rs` / `router.rs` / `api/**`）：如何挂载 `/v1/*` 路由、Axum 版本与 `State`/`Extension` 注入方式；
   - 项目中现有 SSE / 流式接口 / WebSocket 范例（如有，给出文件:行号）；
   - 现有错误处理类型、统一 JSON 响应格式、日志/tracing 惯例、是否使用 `utoipa` 或其他 API schema 注解；
   - 前端静态资源与 SPA fallback 路由如何与 `/v1/*` 共存（避免路由冲突）。
2. **`permissions.rs` 与 `--auth` 认证授权机制摸底**：
   - `crates/biliup-cli/src/server/infrastructure/permissions.rs` 及关联中间件完整结构（权限点定义、角色/用户映射、路由到权限点的匹配逻辑、401 vs 403 返回格式）；
   - 现有 12 个 `permissions` 单测及 `tests/relay_foundation.rs` / `tests/serve_on_listener.rs` 的测试写法与断言；
   - 在 `--auth` 开启与关闭两种模式下，`/v1/relay/*` 现有路由（如有）和新增路由如何受控。
3. **`RelayService` 在 `biliup-cli` 中的当前接线摸底**：
   - `service_register.rs` / `app.rs` / `main.rs` 如何构造、启动、注入和关闭 `RelayService`；
   - 当前 `data/relay/` 目录路径、密钥文件路径、进程优雅停机信号处理位置。
4. **`biliup-relay@574db234c41f341301f4297125ebe18394bcc3de` 当前接口与 Phase 1 审查遗留债务精确定位**：
   - 核对 `crates/biliup-relay/src/{lib.rs,compat/history.rs,compat/webui.rs,storage/mod.rs,plugins/ffmpeg.rs}` 的当前公开/内部接口行号；
   - 核对 P1-05 r2 审查记下的 9 条 P2（`P2-A`~ `P2-G`、`P2-3`、`P2-5`）在当前代码中的精确位置；
   - 核对根 `Cargo.toml`、`crates/biliup-cli/Cargo.toml`、`crates/biliup-relay/Cargo.toml`、`Cargo.lock` 中 `axum` / `tower-http` / `tokio-stream` / `rusqlite` / `serde` / `futures` 等已有依赖与特性，标出哪些 crate 已经存在于 workspace 无需新增依赖。
