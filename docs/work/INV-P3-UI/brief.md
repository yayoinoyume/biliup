# INV-P3-UI 调查员任务书（全面彻查 biliup 原生前端架构与 Phase 3 接入规范）

你是只读调查员（**严禁**修改任何仓库文件，不得提交/推送）。请基于 `yayoinoyume/biliup` 提交 `2a23793f3ea6d7121e8c6f007addc471f810fa3f`（进入仓库后先 `git fetch origin && git checkout --detach 2a23793f3ea6d7121e8c6f007addc471f810fa3f` 核对 `HEAD == 2a23793f3ea6d7121e8c6f007addc471f810fa3f`），深入彻查 `biliup` 原生 Next.js + Semi Design 前端与 `biliup-cli` 静态嵌入机制，最终回复正文直接输出完整证据包（带精确文件:行号与代码实证，由编排者归档至 `docs/work/INV-P3-UI/evidence.md`）。

## 必须查清的 7 个维度
1. **前端框架与静态导出约束**：读 `package.json`、`next.config.*`、`tsconfig.json`、ESLint/Prettier 配置与 `crates/biliup-cli/src/server/router.rs`（嵌入式 `out/` 静态资源服务与 SPA fallback 规则）；明确动态路由禁忌、静态资源路径前缀、`npm run lint` / `npm run build` / TypeScript 校验命令。
2. **全局布局与侧栏导航**：读 `app/layout.tsx`、`app/(app)/layout.tsx` 及侧栏导航组件，完整列出当前菜单分组、图标用法（`@douyinfe/semi-icons` 等）、路径高亮、移动端折叠行为，给出新增「**直播转播**」分组的精确插入点与子菜单设计建议。
3. **认证与权限前端接入**：对照后端 `crates/biliup-cli/src/server/infrastructure/permissions.rs`（特别是 `RelayView` / `RelayControl` / `RelayConfig` 枚举序列化格式）和前端 `app/lib/use-me.ts` 及权限守卫组件，明确前端如何判断用户是否拥有 `relay.view` / `relay.control` / `relay.config`（确认精确字符串！），包括 `--auth` 关闭时的默认行为、401 跳转与 403 提示方式。
4. **API 请求封装与 SSE 模式**：核查 `app/lib/` 下现有 HTTP 客户端（`fetch`/`swr`/base URL/credentials/错误处理/Toast 提示）、文件上传/下载（备份导出与 48MiB 恢复上传）及现有实时流（SSE/WebSocket/日志页，若有）的编写规范。
5. **UI 组件、图表与视觉语言**：核查 `Semi Design` 版本与常用组件（Card/Table/Form/Modal/Tabs/Banner/Tag/Switch/Select）、`uplot` 在现有页面中的复用方式（文件:行号）、深色/浅色主题 token、中文文案与日期时间格式化惯例。
6. **B 站账号与设置页联动**：核查现有 B 站登录账号/Cookie 在前端的展示与获取 API（例如 `users` / `cookies` 相关接口），确认 Phase 3 转播设置页如何让用户一键选择或复用 `biliup` 已有 B 站账号。
7. **Phase 3 前端验证与构建门禁建议**：给出清晰可复现的冻结前端验收命令（如 `npm run lint`、`npx tsc --noEmit`、`npm run build` 检查 `out/` 产物存在新页面 HTML 等）及注意事项。
