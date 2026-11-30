# 调查任务书：INV-P3-A（Phase 3 全量摸底：`notify`、`cluster` 与 Next.js 前端集成）

## 1. 目标（一句话）
只读摸底 `bilistream@9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287` 的 `src/notify/**`、`src/cluster/**`、`webui/**` 前端，以及 `biliup` 的 Next.js 前端 `app/**`，为 Phase 3（通知引擎、多机集群、Web 前端融合）出具一份带确切文件路径与行号的可拆卡证据包。

## 2. 纪律红线
- **严格只读**：不修改任何仓库文件、不切分支/不写 commit、不跑构建命令。
- **所有结论必须附带确切文件路径与行号**；查不到的标 `UNKNOWN`。
- **参考路径**：当前工作区为 `yayoinoyume/bilistream`（核验 `HEAD == 9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`）；对照 `biliup` 前端与配置时只读查看：
  - `/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/biliup/package.json`
  - `/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/biliup/next.config.*`
  - `/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/biliup/app/`
  - `/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/biliup/Cargo.toml`
- **严禁读取任何凭据/密钥文件**；**所有 shell 命令必须加 `timeout`**。

## 3. 必查 5 大维度
1. **`bilistream/src/notify/**` 与 `src/webui/api/notify.rs` 全貌**：
   - 文件清单、行数、测试数；
   - 支持的通知通道、事件触发点、微信扫码绑定等特殊链路；
   - 对 `config`/`storage`/`events`/`runtime`/`history`/`webui`/`cluster` 的全部引用边；
   - 外部 crate 依赖核查（重点检查是否涉及 `native-tls`/`openssl-sys` 或额外加密/邮件/HTTP 依赖）。
2. **`bilistream/src/cluster/**` 与 `src/webui/api/cluster.rs` 全貌**：
   - 文件清单、行数、测试数；
   - 节点角色、主从/租约/心跳/故障切换、共享状态与安全鉴权机制；
   - 对 `config`/`storage`/`events`/`runtime`/`history`/`webui`/`notify` 的全部引用边；
   - 外部 crate 依赖核查（重点检查网络/TLS/序列化依赖）。
3. **`bilistream/webui/**` 前端全貌**：
   - `webui/src/**` 与 `webui/public-src/**` 的技术栈、页面/Tab 结构、文件清单与总行数、构建方式（`build.mjs`）；
   - 梳理前端调用的全部 `/api/*` 接口与 SSE 事件类型、实时状态轮询/推送机制、交互复杂度最高的模块（如直播状态面板、历史统计图表、配置/向导、裁剪/时移、通知与集群管理）。
4. **`biliup/app/**` Next.js 前端架构摸底**：
   - 框架版本、静态导出配置（`next.config`、`out/` 产出限制）、UI 组件库与样式体系（Tailwind / Radix / Arco / Shadcn 等）；
   - 侧边栏/导航路由结构、权限控制（`use-me.ts` 及 `relay.*` 权限接入方式）、API 请求封装与 SSE/实时刷新范例、现有前端构建/lint/typecheck 命令。
5. **Phase 3 无环拆卡方案建议**：
   - 给出 `P3-01`（`notify`）、`P3-02`（`cluster`）与前端整合（建议按业务域拆分为若干清晰叶子卡，说明全部采用 Next.js 原生融合 vs 过渡方案的工程代价与可行性）的依赖拓扑、预估规模与风险清单。

## 4. 交付要求
- 请将完整结构化证据包直接写入你的最终回复（同时若可写，可保存副本到 `/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INV-P3-A/evidence.md`；无论是否落盘，最终回复必须包含完整正文供编排者归档）。