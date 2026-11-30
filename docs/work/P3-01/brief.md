# P3-01 建造者任务书（Phase 3 前端底座：64 条 API 类型/客户端、SSE 订阅、共享组件/样式、侧栏导航与权限闸）

## 0. 起点、分支与红线硬约束
1. **分支准备**：把当前会话分支改名/切换到 `task/phase3/P3-01`，确保起点严格等于 `2a23793f3ea6d7121e8c6f007addc471f810fa3f`（即已放行并同步至 `origin/feat/relay-integration` 的 Phase 2 收官锚点）。
2. **只推任务分支**：全部提交建立在 `2a23793f3ea6d7121e8c6f007addc471f810fa3f` 之上，推送至 `origin/task/phase3/P3-01`；**严禁**触碰或推送 `master`（`98370ec7cdfbc12003f945f3d529b3e173b1f9e2`）、`feat/relay-integration`、`task/phase2/*`、`task/phase3/P3-00`；严禁 `--force`。
3. **Git 署名规范**：Author 与 Committer 邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`（提交前显式设置环境变量，提交后用 `git log -1 --format=fuller` 核验）。
4. **零新增外部依赖 & 零 Rust 改动**：**严禁**修改 `package.json`、`package-lock.json`、`Cargo.toml`、`crates/**`、`tauri-app/**`、`next.config.*`、`tsconfig.json`、`eslint.config.*`。复用现有依赖（`react`、`next`、`@douyinfe/semi-ui`、`@douyinfe/semi-icons`、`swr`、`uplot`、`qrcode.react`）。
5. **关键源码核验原则（严禁瞎猜路径或字段名）**：任务书摘要里的接口路径与字段名**务必直接对照本仓库 Rust 源码原文**（`crates/biliup-cli/src/server/api/relay.rs`、`crates/biliup-cli/src/server/infrastructure/permissions.rs`、`crates/biliup-relay/src/webui/api/*.rs`、`crates/biliup-relay/src/webui/events.rs`、`crates/biliup-relay/src/history/query.rs`）逐字核实，绝不靠记忆猜测！

## 1. 改动文件白名单（越界即判违规）
只允许修改/新建以下文件（为与后端 `P3-00` 及后续 `P3-02~P3-05` 零冲突并行，严格限定在 `app/` 指定路径）：
1. `app/(app)/layout.tsx`（仅新增「直播转播」导航组 + `EXTRA_PAGE_PERMS` 精确前缀映射）
2. `app/lib/relay.ts`（新建：全部已挂载 `/v1/relay/*` 接口的精确 TS 类型与请求函数）
3. `app/lib/relay-events.ts`（新建：`/v1/relay/events` SSE 订阅 hook，含撤权断流 `revalidateMe` 自愈与事件分发）
4. `app/lib/relay-format.ts`（新建：三套时间格式化、掩码/留空判断、HTTP 状态码错误兜底、`File -> base64` 编解码与 32MiB 上限校验）
5. `app/ui/relay/PermissionGate.tsx`（新建：按 `relay.view` / `relay.control` / `relay.config` 渲染、隐藏或展示无权限提示）
6. `app/ui/relay/RelayError.tsx`（新建：统一错误横幅与重试/空态提示）
7. `app/ui/relay/MaskedSecretInput.tsx`（新建：敏感密钥/代理输入框，支持已配置掩码占位、留空不覆盖与 `keep_*` 语义）
8. `app/ui/relay/AreaCatalogPicker.tsx`（新建：复用 `/v1/relay/areas` 的 B 站分区二级联动选择器，供后续 P3-02 与 P3-03 共用）
9. `app/ui/relay/relay.module.scss`（新建：Phase 3 唯一共享样式表，兼容浅色/深色主题变量与移动端响应式布局，供 P3-02~P3-05 直接复用）
10. 6 个极简合规静态路由页（确保侧栏入口零 404 且 `npm run build` 完整导出 6 个 HTML，后续由 P3-02~P3-05 各自独立替换正文）：
    - `app/(app)/relay/page.tsx`
    - `app/(app)/relay/setup/page.tsx`
    - `app/(app)/relay/manage/page.tsx`
    - `app/(app)/relay/settings/page.tsx`
    - `app/(app)/relay/analytics/page.tsx`
    - `app/(app)/relay/logs/page.tsx`

## 2. 必须遵守的架构与代码规范（来自 INV-P3-UI 与 INV-P3-UPSTREAM 实证）
1. **静态导出与零动态路由**：`next.config.js` 使用 `output: "export"`，后端 `crates/biliup-cli/src/server/api/spa.rs` 仅映射 `path + ".html"`（无 SPA fallback）。严禁任何 `[id]` 动态目录，所有路由参数一律走查询串。
2. **ESLint 硬约束**：`eslint.config.mjs:9-25` 禁止直接从 `@douyinfe/semi-ui` import `Modal` / `SideSheet`，弹窗/抽屉必须从 `app/ui/shell` 导入！
3. **侧栏导航与权限守卫防踩坑（`app/(app)/layout.tsx`）**：
   - 在 `NAV_GROUPS` 的「投稿」组之后、「设置」组之前，新增 `{ title: "直播转播", items: [...] }`，使用与其他分组一致的内联 SVG `Ic` 图标风格，包含 5 项：
     - `转播总览` -> `/relay`（`perm: "relay.view"`）
     - `频道与分区` -> `/relay/manage`（`perm: "relay.view"`）
     - `转播设置` -> `/relay/settings`（`perm: "relay.config"`）
     - `推流统计` -> `/relay/analytics`（`perm: "relay.view"`）
     - `实时日志` -> `/relay/logs`（`perm: "relay.view"`）
   - **必须**在 `EXTRA_PAGE_PERMS` 中按最具体前缀在前登记：
     - `{ prefix: "/relay/settings", perm: "relay.config" }`
     - `{ prefix: "/relay/setup", perm: "relay.config" }`
     - `{ prefix: "/relay", perm: "relay.view" }`
     防止 `pagePermission` 先匹配 `/relay` 导致 Viewer/Operator 误入设置页或向导页满屏 403！
   - 不要修改 `app/lib/use-me.ts`（`relay.view`/`relay.control`/`relay.config`/`relay.cluster` 已经存在且受后端契约单测保护）。
4. **`app/lib/relay.ts` 精确契约封装（严格核对 Rust 源码）**：
   - 复用 `app/lib/api-streamer.ts` 的 `API_BASE`、`apiFetch`、`revalidateMe`、401 跳转与 403 Toast 体系（检查 `api-streamer.ts` 导出项，如需最小复用则仅读调用，不改 `api-streamer.ts`）。
   - 严格区分 4 类后端响应形状，绝不用单一泛型胡乱解包：
     1. **裸对象端点**：`/v1/relay/health`、`/v1/relay/deps/status`、`/v1/relay/config`（GET）、`/v1/relay/channels`（GET）、`/v1/relay/areas`（GET）、`/v1/relay/banned-keywords`（GET）；
     2. **信封端点**：`{ success, data?, message? }`（注意 `/v1/relay/status`、`/v1/relay/holodex/streams` 出错也可能返回 HTTP 200 + `success: false`，必须按 `success` 判定；`/v1/relay/crop/capture/{platform}` 的图片 dataURL 在 `message` 字段里，需提供专用解包 helper）；
     3. **ETag / 304 统计端点**：`/v1/relay/history/summary|stats|sessions|events|status`（支持传 `If-None-Match` 并妥善处理 304 与 413 统计结果过大提示）；
     4. **二进制/大请求端点**：`/v1/relay/storage/backup`（POST JSON -> `response.blob()` 下载）与 `/v1/relay/storage/restore`（POST JSON 含 base64，前端校验原始文件 ≤ 32MiB）。
   - 全部 63 条受保护 `/v1/relay/*` 路由（对照 `crates/biliup-cli/src/server/api/relay.rs:33-228`）均提供类型完备、零 `any` 的导出函数和精确 TS interface/type（包括 `config_response` 读模型与 `UpdateConfigRequest` + `expected` + `expected_secret_revision` 写模型分离，避免 `EDIT_INVALID`；包括 `expected_revision` 并发乐观锁 409 兜底文案）。
   - 空 body 错误（409/400/413/422/500）与非 JSON text/plain 响应提供清晰中文错误类 `RelayApiError`（含 `status`、`code`、`message`）。
5. **`app/lib/relay-events.ts` SSE 订阅 hook**：
   - 参考 `app/lib/danmaku-feed.ts` 的 `EventSource`（带 `withCredentials: true`）写法，订阅 `${API_BASE}/v1/relay/events`；
   - 监听 `crates/biliup-relay/src/webui/ui_events.rs` & `events.rs` 中定义的全部真实事件名，提供节流/防抖触发回调；
   - 断流/error 时按指数退避重连，并调用 `revalidateMe()` 校验会话是否被撤权（对照 `danmaku-feed.ts:78-84`）。
6. **`app/lib/relay-format.ts`**：
   - 明确分三组时间格式化函数：`formatUnixSec`（unix 秒）、`formatIsoDateTime`（RFC3339 / ISO）、`formatDurationSec`（时长），禁止把秒和毫秒混用；
   - 提供 `fileToBase64(file, maxBytes = 32 * 1024 * 1024)` 分块转换（避免大数组 `String.fromCharCode(...bytes)` 栈溢出！）。
7. **6 个骨架页面**：使用 `'use client'`、Semi Design 基础排版组件和 `PermissionGate`（按页面所需权限），展示清晰的页面标题、健康/连接状态预览（例如 `/relay` 可直接挂载轻量只读的 `/v1/relay/health` 或状态骨架验证链路），确保零 lint 警告、零 TS 错误、零运行时报错。

## 3. 冻结验收命令与自测要求
- 若本机工作树缺少 `node_modules`，先运行 `timeout 300 npm ci`（严禁改动 `package-lock.json`）。
- **冻结验收命令（242 字节，SHA256 `367892bfd84ab7a37806997177087ddd09b2acbc6648cfa127391b9dcfe8a4f1`）**：
```bash
npm run lint && npx tsc --noEmit && npm run build && test -f out/relay.html && test -f out/relay/setup.html && test -f out/relay/manage.html && test -f out/relay/settings.html && test -f out/relay/analytics.html && test -f out/relay/logs.html
```
- 必跑自测：
  1. 校验冻结命令字节数（242）与 SHA256（367892bfd84ab7a37806997177087ddd09b2acbc6648cfa127391b9dcfe8a4f1），外层 `timeout 300` 完整跑通（exit=0）；
  2. 核验 `git status --porcelain` 为空（`node_modules/`、`out/`、`.next/` 等均在 `.gitignore` 内）；
  3. 核验 `git diff --check 2a23793f3ea6d7121e8c6f007addc471f810fa3f..HEAD` 退出码 0；
  4. 核验 `git diff --name-only 2a23793f3ea6d7121e8c6f007addc471f810fa3f..HEAD` 全部落入白名单、零修改 `package.json`/`package-lock.json`/`crates/**`；
  5. 推送 `timeout 90 git push origin HEAD:refs/heads/task/phase3/P3-01`，并用 `git ls-remote --heads origin master feat/relay-integration task/phase3/P3-01` 核对。

## 4. 汇报要求
最终回复直接输出完整施工报告（由编排者归档至 `docs/work/P3-01/report.md`），必含：`HEAD`、`HEAD^1`（须为 `2a23793f3ea6d7121e8c6f007addc471f810fa3f`）、`HEAD^{tree}`、`git -c diff.algorithm=myers diff 2a23793f3ea6d7121e8c6f007addc471f810fa3f..HEAD | sha256sum`、文件清单、白名单与零依赖核对、noreply 署名核对、`ls-remote` 核对、冻结验收命令实测输出与耗时、以及给后续 `P3-02~P3-05` 建造者的共享导入接口速查清单！
