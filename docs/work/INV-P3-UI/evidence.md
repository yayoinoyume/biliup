# INV-P3-UI 证据包

取证对象：`yayoinoyume/biliup`，HEAD = `2a23793f3ea6d7121e8c6f007addc471f810fa3f`（实测一致，`git status --porcelain` 为空）。
说明：本次只读，未改动任何文件；仅按系统要求在本地把会话分支 `session/c4ac609d` 改名为 `inv-p3-ui`，HEAD 未变。

## 结论

前端是 **Next 16 静态导出（`output: 'export'`）+ 零动态路由**，产物 `out/` 由 `rust-embed` 编进 `biliup-cli`，`/xxx` 只映射 `xxx.html`、找不到就 404（无 SPA rewrite）；侧栏是 `app/(app)/layout.tsx` 里的静态 `NAV_GROUPS`（5 组 13 项）按 `/v1/me` 下发的 `permissions` 过滤，`relay.view`/`relay.control`/`relay.config` 三个字符串**前端已存在**但**没有任何 relay 页面或请求代码**；后端 `/v1/relay/*` 已全量挂载，B 站账号是两套独立存储，转播侧“复用 biliup 账号”的桥接代码未被生产路径调用。

---

## 1. 前端框架与静态导出约束

**事实**

- 技术栈：Next `16.3.5`、React `19.3`、Semi `2.103.0`、SWR `2.5.1`、uPlot `1.6.32` — `package.json:25-30`，`package-lock.json:460-463`、`:10021-10024`。
- 静态导出：`next.config.js:4` `output: 'export'`；`:5-7` `images.unoptimized`。整个 `next.config.js` 共 14 行，**没有** `basePath` / `assetPrefix` / `trailingSlash` / `rewrites`。
- 动态路由禁忌有代码级佐证：
  - `app/(app)/live/page.tsx:12`：“静态导出不支持动态路由，直播间走查询串：`/live?streamer=<id>`”
  - `app/ui/LivePreview.tsx:404` 同义注释。
  - 全仓库 `find app -type d -name '*[*]*'` 返回空：当前 **0 个动态段目录**。
- 前端产物服务不在 `router.rs`，在 `app.rs` 的 fallback：
  - `crates/biliup-cli/src/server/app.rs:95` `.fallback(static_handler)`
  - `crates/biliup-cli/src/server/api/spa.rs:9-11` `#[derive(Embed)] #[folder = "../../out/"]`（相对 `crates/biliup-cli/`，即仓库根 `out/`）
  - `spa.rs:14-40`：`/` 或 `/index.html` → 首页；否则先试 `path + ".html"`（`:23-26`），再试原路径静态资源（`:29-33`），最后 404（`:35-38`）。
  - 结论：`/dashboard` → `out/dashboard.html`；`/dashboard/`、未知路径 → 404；**没有**回退 `index.html`。
- 容易混淆的 `/static/{path}` 不是前端资源：`crates/biliup-cli/src/server/router.rs:371` + `:386-402` + `:409-430`，只允许 media 扩展名（`router.rs:49`）与 3 个日志文件，明确拒绝 `/` 与 `\`。前端 JS/CSS 走 `/_next/...`，由 `static_handler` 直接命中资源分支。
- 环境变量：`.env.development:1` `NEXT_PUBLIC_API_SERVER=http://localhost:19159`；`.env.production:1` 为空（同源）。前端读取在 `app/lib/api-streamer.ts:5`。
- 开发跨源只放行 `http://localhost:3000` 且带凭据：`app.rs:143-160`。
- 构建顺序是硬约束：`README.md:382`（`app`/`public` → `npm run build` → `out/` 内嵌）、`README.md:405`（“`cargo build` / `cargo test` 之前必须先 `npm run build`，否则编译会因 `out/` 不存在而失败”）；`out`/`.next` 被忽略：`.gitignore:45-46`。
- 校验命令现状：`package.json:7` `build`、`:9` `lint`（= `eslint .`）、无 `typecheck` 脚本；`tsconfig.json:11-12` `strict`+`noEmit`。CI 用 Node 20、`npm install` 后直接 `npm run build`，不跑 lint/tsc：`.github/workflows/test.yml:20-26`。
- 构建会先写生成物（均已 gitignore）：`package.json:12` `prebuild` → `scripts/prepare-editor.mjs`（写 `app/lib/editor/core/timeline/builtin-modules.ts`、`public/editor-workers/`、`resources/editor/export-runtime.js`）与 `scripts/prepare-jassub.mjs`（写 `public/jassub/`）；忽略规则 `.gitignore:60-64`。
- Prettier 只有配置没有依赖：`.prettierrc.toml` 存在（单引号、无分号、行宽 100），但 `package.json` devDependencies 里没有 `prettier`，也没有格式化脚本。

**当前工作树实测**

```
ls: cannot access 'out': No such file or directory
ls: cannot access 'node_modules': No such file or directory
```

## 2. 全局布局与侧栏导航

**事实**

- 根布局 `app/layout.tsx:1-27`：`'use client'`；`:3-4` 必须先 `import '@douyinfe/semi-ui/react19-adapter'`；`:10-19` head 内联脚本预置 `theme-mode`；`:19-26` 再把 `theme-mode` 同步到 `body`。
- 应用壳 `app/(app)/layout.tsx`（600 行）：
  - `:23` 注释“导航信息架构:5 组 10 项”——**与现状不符，实际 5 组 13 项**。
  - `:25-32` 图标是内联 SVG `Ic`（stroke 1.8），侧栏**不用** `@douyinfe/semi-icons`；`semi-icons` 只出现在页面内部（例 `app/(app)/users/page.tsx:15`）。
  - `:45` `NAV_GROUPS`，分组与条目（行号为条目起点）：

| 组 | 条目 | href | perm | 行 |
|---|---|---|---|---|
| 总览 | 概览 | `/` | streamer.view | 50 |
| 总览 | 监控大屏 | `/monitor` | preview.view | 56 |
| 录制 | 直播管理 | `/streamers` | streamer.view | 67 |
| 录制 | 直播场次 | `/sessions` | file.view | 73 |
| 录制 | 剪辑台 | `/workbench`（activeOn `/replay`） | file.view | 79-82 |
| 录制 | 压制与导出 | `/outputs`（activeOn `/renders`） | file.view | 86-89 |
| 投稿 | 投稿管理 | `/upload-manager` | streamer.view | 98 |
| 投稿 | 上传队列 | `/upload-queue` | file.view | 104 |
| 投稿 | B站稿件 | `/archives` | account.manage | 110 |
| 设置 | 运行状态 | `/runtime` | streamer.view | 120 |
| 设置 | 空间配置 | `/dashboard` | config.view | 122 |
| 系统 | 任务平台 | `/status`（activeOn `/nodes`） | streamer.view | 133-136 |
| 系统 | 用户管理 | `/users` | user.manage | 140 |

- 路径高亮：`layout.tsx:167-168` 前缀匹配（`/` 只精确匹配）+ `:371-372` `isActive` 叠加 `activeOn`；选中态样式 `app/(app)/layout.module.scss:173-194`（primary 底 + 左侧 3px 指示条）。
- 权限过滤：`:376-386`，`me` 未加载时先显示全部（只藏 `user.manage`），加载后按 `can(item.perm)` 过滤；`/runtime` 有 `log.view` 特例，会改写 href 为 `/runtime/logs`。
- 页面级守卫不是组件，是布局内联逻辑：`pagePermission` `:170-179`（先查 `EXTRA_PAGE_PERMS` `:154-165`，再按 `NAV_GROUPS` 顺序取第一个前缀匹配）；`requiredPerm`/`denied`/`pending` `:387-391`；渲染分支 `:575-586`（Spin → `NoAccess` → children）。`NoAccess` 本体 `:181-199`。
- 移动端：
  - 断点 `app/lib/useIsMobile.ts:11-17` 默认 `640`；`layout.tsx:239` 又用 `window.innerWidth <= 640` 清理抽屉状态。
  - 汉堡按钮/遮罩 `layout.tsx:411-431`；焦点陷阱与 Esc `:267-345`；点导航项关抽屉 `:494`。
  - 样式：`layout.module.scss:310-324`（fixed 抽屉 `translateX(-102%)` / `.open` 归零）、`:326-349`（汉堡，z-index 990/1001）、`:356-360`（遮罩 999）。
- 折叠：`localStorage` 键 `biliup_sider_collapsed`（`layout.tsx:209`、`:350`），折叠后只留图标并隐藏组标题（`:481`、`:492` 区域），不影响权限过滤。
- 唯一的“复杂子导航”是剪辑台：`app/ui/WorkbenchNavigation.tsx:1-70`，它把 `/workbench` 一项替换成“按钮 + 最近 5 个工程 + 更多”，其余分组都是平铺 `Link`（`layout.tsx:478-500`）。

**插入点（事实 + 建议，非事实）**

- 精确锚点二选一：
  - 放在“录制”之后：`layout.tsx:93`（录制组对象结束）与 `:94`（投稿组开始）之间。
  - 放在“投稿”之后：`:116` 与 `:117`（设置组开始）之间。
- 建议（明确是建议）：新增一个同构的 `{ title: '直播转播', items: [...] }`，子项平铺即可，不需要新组件；组标题样式已有 `.groupTitle`（11px/600/uppercase，`layout.module.scss:121-130`）。
- 子项权限要与后端矩阵对齐：状态页 `relay.view`，启停/改标题等按钮 `relay.control`，配置页 `relay.config`（依据见第 3 节）。
- **顺序陷阱（事实）**：`pagePermission` 返回**第一个**前缀匹配（`layout.tsx:170-177`，`matches` 在 `:167-168`）。若同时有 `/relay`（relay.view）与 `/relay/settings`（relay.config），且 `/relay` 在前，则 `/relay/settings` 会被 `relay.view` 守卫。规避方式已存在：把更具体的 `{prefix:'/relay/settings', perm:'relay.config'}` 放进 `EXTRA_PAGE_PERMS`（`:154-165`，优先于 NAV），或让设置页路径不落在 `/relay` 前缀下。

## 3. 认证与权限前端接入

**精确字符串（已双向核对）**

- 前端联合类型：`app/lib/use-me.ts:10` `export type Permission`，`:26-29` `'relay.view' | 'relay.control' | 'relay.config' | 'relay.cluster'`；中文名 `:57-60`。
- 后端 serde：`crates/biliup-cli/src/server/infrastructure/permissions.rs:120-127`，`#[serde(rename = "relay.view")] RelayView` 等，一字不差。
- 契约测试会**读前端源码**核对：`permissions.rs:938-951`（`include_str!("../../../../../app/lib/use-me.ts")`，`assert_eq!(frontend, backend, "use-me.ts 的 Permission 与后端不一致")`）。新增权限点必须同步改前端。

**角色矩阵**

- `permissions.rs:30-57`：Admin = `Permission::ALL`（`:33`）；Operator 含 `RelayView`、`RelayControl`（`:45-46`）；Viewer 只有 `RelayView`（`:54`）。
- `permissions.rs:450-457` 注释明确三级矩阵；`:458-553` 逐路由映射：
  - GET 读：`relay.view`（含 `/v1/relay/events`、`/config`、`/history/*`、`/manage/*`、`/setup-status`）。
  - POST 控制：`relay.control`（`start`/`stop`/`restart`/`danmaku`/`cover`/`area`/`title`/`channel`/`holodex/switch`/`history/clean`/`crop/capture`）+ GET `refresh/*`（`:512-519` 区域）。
  - 写配置：`relay.config`（`config`、`storage/backup|restore`、`player-filter`、`manage/*`、`setup/save-config`、`setup/poll-login` 等）。
  - 特例：GET `/v1/relay/storage`、`/v1/relay/setup/login-status`、`/v1/relay/setup/qrcode` 也是 `relay.config`（`permissions.rs:538-542`），**不是** `relay.view`。
  - `RelayCluster` 只定义未挂路由（`permissions.rs:126-127`；集成测试明确未挂载 `relay/cluster/*` 必须 404：`crates/biliup-cli/tests/relay_foundation.rs:534-539`）。

**前端判定与降级**

- `useMe`：`use-me.ts:137-147`，SWR 读 `/v1/me`，`can = permissions?.includes(p) ?? false`（未加载一律 false）。
- `/v1/me` 响应：`crates/biliup-cli/src/server/api/web_users.rs:52-65`（`id/username/role/permissions/auth_enabled/fleet_controller`…）；`me()` 未登录 401（`:71-80`）。
- `--auth` 关闭：`app.rs:168-176` 走 `access::unrestricted` + `unrestricted_me_router`；主体 `Subject::unrestricted()` = Admin 且 `auth_enabled:false`（`policy.rs:31-38`），唯一被扣掉的是 `user.manage`（`policy.rs:40-46`）。前端表现：`me.auth_enabled === false`（`layout.tsx:404`）→ 不显示用户菜单；`/users` 显示“未开启登录认证”特例（`layout.tsx:580-585`）。测试佐证 `web_users.rs:439-446`。
- 401：`app/lib/api-streamer.ts:62-73`，`window.location.href = '/login?next=<当前路径>'` 后抛错。登录页解析 `next` 并校验同源：`app/(auth)/login/page.jsx:69-77` + `app/lib/login-redirect.ts:1-8`。
- 403：`api-streamer.ts:75-87`，`revalidateMe()` + `Toast.warning({id:'forbidden', content: message})` + 抛错；后端 403 体是 `{"message":"没有权限执行此操作"}`（`crates/biliup-cli/src/server/api/access.rs:104-111`）。
- 长连接失权：宿主每 30s 复查并截断无长度响应（`access.rs:21`、`:155-170`）；relay SSE 额外复查 `crates/biliup-cli/src/server/api/relay.rs:255-303`。
- 后端路由默认拒绝：未在 `required_permission` 登记的路由只有超管能过（`permissions.rs:154-158`），并有扫描测试 `permissions.rs:572-590`（源文件清单包含 `../api/relay.rs`，`:580`）。

## 4. API 封装、SSE/WS 与上传下载

**统一客户端**

- `app/lib/api-streamer.ts:5` `API_BASE = process.env.NEXT_PUBLIC_API_SERVER ?? ''`；`:8-9` `apiFetch = fetch(API_BASE + input, { credentials:'include', ...init })`。
- 读写封装：`sendRequest`（POST JSON，`:21-29`）、`fetcher`（`:31-35`）、`proxy`（返回 Response，`:37-41`）、`requestDelete`（`:43-47`）、`put`（`:49-57`）。**没有 PATCH helper**，全前端也没有 PATCH 调用（`rg "method: 'PATCH'" app` 为空）。
- 读页面范式：`useSWR(can('x') ? '/v1/...' : null, fetcher, {...})`（例 `app/lib/use-streamers.ts:28`）；命令式调用是 `apiFetch + handleResponse + res.json()`（例 `app/lib/files.ts:18-25`）。
- 错误提示：全局走 `handleResponse`；表单失败另用 `Notification.error`（`app/ui/UserList.tsx:99-106`、`app/(app)/upload-manager/page.tsx:105-108`）。

**上传 / 下载**

- 现有二进制上传＝**裸 body + Content-Type**，不用 `FormData`（全仓库无 `new FormData`）：
  - `app/lib/publish.ts:231-240`（封面 `PUT`，`body: file`）
  - `app/lib/renders.ts:99-103`（素材 `POST`，`body: file`）
- 下载＝`URL.createObjectURL` + `<a download>`：`app/ui/editor/capture/recovery.ts:63-64`；导出字幕同法（编辑器主模块内）。
- 转播备份（后端已就绪，前端零实现）：
  - 导出：`POST /v1/relay/storage/backup`，JSON 口令 → 返回 `application/octet-stream` + `attachment; filename=biliup.backup` + `no-store`（`crates/biliup-relay/src/webui/api/` 的 storage 模块：146-168 行）。
  - 恢复：`POST /v1/relay/storage/restore`，JSON `{ 口令字段, backup_base64 }`；base64 长度上限 `48*1024*1024`（同文件 18、170-194 行）；路由级 body 上限 `STORAGE_RESTORE_BODY_LIMIT = 48MiB`（`crates/biliup-cli/src/server/api/relay.rs:24`、`:161-165`）。
  - 集成测试守住这条边界：`relay_foundation.rs:542-557`（3MiB 放行、超限路由仍 413）。
  - 前端现状：`rg '/v1/relay' app` 为空；没有 base64→API 的上传封装（`readAsDataURL` 只用于本地背景图 `app/(app)/components/BackgroundSetter.tsx:60` 和编辑器附件）。

**实时流**

- SSE 范式：`app/lib/danmaku-feed.ts:63-84`，`new EventSource(url,{withCredentials:true})`，按 `kind` 注册 listen，`readyState === CLOSED` 时 `revalidateMe()`（401/403 后浏览器不再重连）。
- 转播 SSE 契约：`GET /v1/relay/events` → `event: <kind>`、`data: changed`；kind = `status/config/cluster/holodex/history`（`crates/biliup-relay/src/webui/events.rs:151-158`；`crates/biliup-relay/src/ui_events.rs:11-19`）。语义是“变了，去重取”，不是增量数据。
- WebSocket 两种 URL 推导并存：
  - 日志页：`app/ui/runtime/LogViewer.tsx:100-108`（按 `NODE_ENV==='development'` 决定是否用 `NEXT_PUBLIC_API_SERVER`）
  - 码率：`app/lib/use-live-rates.ts:177-183`（按 `API_BASE` 是否为空）；`:6-19` 明确解释“WS 优先是为了不占满 HTTP/1.1 六连接”，并带 GET 轮询回退。

## 5. UI 组件、图表与视觉语言

- Semi 版本与入口：`package.json:16-17`（`^2.103.0`），实际锁定 2.103.0（`package-lock.json:460-463`）；React 19 适配器必须最先导入（`app/layout.tsx:3-5`）。
- 常用组件既有用法（每组一例）：
  - Card：`app/(app)/changelog/page.tsx:3`
  - Table：`app/ui/MosaicEditor.tsx:3`
  - Form：`app/ui/FormSnapshot.tsx`、`app/ui/OverrideModal.tsx`
  - Tabs/TabPane：`app/ui/runtime/LogViewer.tsx:4`
  - Banner：`app/ui/FleetRevokedBanner.tsx:4`
  - Tag：`app/ui/upload-queue/UploadTaskList.tsx:6`
  - Switch：`app/ui/plugins/youtube.tsx:44`（`Form.Switch`）
  - Select：`app/ui/OverrideModal.tsx:5`、`app/ui/TemplateFields.tsx:215`
- 弹窗/抽屉有硬规则：`eslint.config.mjs:9-25` 禁止在 `app/**`（除 `app/ui/shell/**`）直接 import `Modal`/`SideSheet`；归属规则与三档宽度写在 `app/ui/shell/sizes.ts:1-31`；统一入口 `app/ui/shell/index.ts:1-5`（`FormDialog`/`FormSheet`/`FormPage`）。实现上 `FormDialog.tsx:2` 确实用 `Modal`，`FormSheet.tsx:2` 用 `SideSheet`。
- 页面头部统一 `app/(app)/components/PageHeader.tsx`（title/description/icon/actions/breadcrumbs，注释要求“所有业务页面都应以 PageHeader 开头”）。
- uPlot 复用方式：
  - `app/ui/RateChart.tsx:3-4` 引入 + CSS；`:44-50` 每次绘制时读 Semi CSS 变量（`--semi-green-5` 是 `r,g,b` 三元组，用来拼 `rgba()`）；`:81-145` 配置；`:224` 默认导出。
  - `app/ui/SystemChart.tsx:3-4`；`:33-42` 读 `--semi-blue-5/--semi-cyan-5/--semi-violet-5`。
  - 懒加载（`next/dynamic`，`ssr:false`）：`app/ui/LiveRateChart.tsx:14`、`app/ui/SystemStatsPanel.tsx:21`；原因写在 `RateChart.tsx:9-13`（uPlot 约 22KB gzip 不进首屏）。
- 主题 token：`theme-mode` 同时写 `html` 与 `body`（`app/lib/utils/index.tsx:128-138`，注释说明 Semi 变量绑在 `body[theme-mode]`）；无闪烁脚本 `app/layout.tsx:10-26`；样式一律用 `var(--semi-color-*)`（例 `app/(app)/layout.module.scss:10-32`、`:174-194`）。
- 中文与时间惯例：界面全中文；时间统一 `toLocaleString('zh-CN', {hour12:false})`，公共函数 `app/lib/utils/index.tsx:48-59`（`humDate`，`/`→`-`）；另见 `app/ui/upload-queue/UploadTaskList.tsx:16`、`app/ui/EventTimeline.tsx:8-9`（Intl 分段）。
- **异常（事实）**：`app/styles/globals.css:1` 是唯一 `@import '~@douyinfe/semi-ui/dist/css/semi.min.css'` 的地方，但全仓库没有任何文件 import 这个 `styles/globals.css`（`grep -rn "globals.css"` 只有 `app/layout.tsx:5 import './globals.css'`，指向另一个 `app/globals.css`）。Semi 基础样式当前引用链是断的；运行时是否另有加载路径未验证（见 UNKNOWN）。

## 6. B 站账号与设置页联动

- 账号列表 API：`GET /v1/users` 需要 `template.edit`；`POST`/`DELETE` 需要 `account.manage`（`permissions.rs:342-345`）。
- 响应与脱敏：`crates/biliup-cli/src/server/api/endpoints.rs:597-618`，读 `configuration` 表 `key='bilibili-cookies'`；有 `account.manage` 时 `name/value` 是 Cookie 文件路径，否则 `name="账号 #id"`、`value="account:{id}"`（`:609-614`）。
- 前端取账号：`app/lib/use-streamers.ts:25-61` —— `useSWR(can('template.edit') ? '/v1/users' : null)`，再逐个 `GET /v1/users/{id}` 取 `name/face`（`:35-43`），失败回落“Cookie已失效”/`/noface.jpg`。
- 账号选择器既有范式：`app/(app)/dashboard/page.tsx:126-136`（`value: item.value` + Avatar 头像）与 `app/ui/TemplateFields.tsx:159-176`（`account:current` 表示“保留当前账号”）、`:214-222`（`Form.Select field="user_cookie"`）。
- 增删账号：`app/ui/UserList.tsx:89-95`（`/v1/users` + `sendRequest`/`requestDelete`），抽屉/弹窗结构 `:52-83`、`:134-172`；扫码添加：`app/ui/QRcode.tsx:26-44`（`/v1/get_qrcode` → `POST /v1/login_by_qrcode`）。
- biliup 自身账号配置入口：`app/ui/plugins/bilibili.tsx:109`（`user.bili_cookie` 文本）、`:134`（`user.bili_cookie_file` 选择器，选项同样来自 `useBiliUsers`）；文案说明文件仅支持 biliup-rs 生成（`:142`）。
- 转播侧账号是**另一套存储**：
  - 生产读取只读自己的加密库 `cookies.json`：`crates/biliup-relay/src/config.rs:970-974`。
  - 扫码登录写入自己的库：`crates/biliup-relay/src/plugins/bilibili.rs:1414`、`:1488`；登录态判定只看自己的库：`crates/biliup-relay/src/webui/api/setup.rs:479-481`。
  - 桥接能力已写好但未接线：`crates/biliup-relay/src/credential_bridge.rs:16-24`（`StandaloneEncrypted` / `BiliupCookieFile { path }`）、`:139-150`（`load_credentials`）；全仓库生产代码无调用者，仅 `lib.rs:27-28` 再导出与测试（`:284`、`:296`、`:323-335`）。
- 因此“一键选择 biliup 已有账号给转播用”在**当前 API 与前端都不存在**；现有可复用的是“前端账号列表 UI 范式”，不是后端凭据通路。

## 7. 验证与构建门禁（可复现命令）

```bash
# 0) 基线
git rev-parse HEAD            # 期望 2a23793f3ea6d7121e8c6f007addc471f810fa3f
git status --porcelain        # 期望空

# 1) 依赖（lock 在，冻结安装）
npm ci
node --version                # CI 用 20；本机 26.13.1

# 2) 静态检查
npm run lint                  # package.json:9 = eslint .
npx tsc --noEmit              # 无 typecheck 脚本；tsconfig strict+noEmit

# 3) 构建（prebuild 会写 gitignored 生成物，见 .gitignore:60-64）
npm run build

# 4) 产物断言（页面路径按实际路由替换）
test -f out/index.html
test -d out/_next/static
ls -l out/relay.html out/relay/settings.html 2>/dev/null

# 5) 后端（必须在上一步之后；README:405）
cargo build -p biliup-cli
cargo test -p biliup-cli --test relay_foundation
cargo test -p biliup-cli --lib permissions     # 名字过滤
```

注意：

- `npm run build` 不只是编译，还会跑 `prepare:editor`/`prepare:jassub`（`package.json:12`），并改写编辑器生成文件——验收时不要把工作树脏读成“功能改动”。
- 后端两道门禁与前端直接相关：
  - `permissions.rs:572-590` 会扫描 `api/relay.rs` 里每条 `.route("...")`，未登记权限的路由会让非超管一律被拒（默认拒绝），测试失败。
  - `permissions.rs:938-951` 读 `app/lib/use-me.ts` 比对权限/角色字符串。
- 集成测试 `relay_foundation.rs:430-561` 守住三级角色矩阵、未挂载路径 404、48MiB 恢复体上限与 413 行为。
- 本次**没有执行**上述 npm/cargo 命令（只读取证；且 `node_modules`、`out/` 都不存在），所以“能否一次通过”属于 UNKNOWN。

---

## 数据流 / 调用链

1. **页面**：浏览器 `GET /relay` → `app.rs:95` fallback → `api/spa.rs:14-40` → `Assets::get("relay.html")`（`rust-embed` 读 `out/`）→ HTML。
2. **权限**：`app/(app)/layout.tsx` 挂载 → `useMe()`（`use-me.ts:137`）→ `fetcher('/v1/me')` → `apiFetch`（带 cookie）→ `web_users::me` → `Subject::permissions()`（`policy.rs:48-55`）→ 前端 `can()` → 侧栏过滤 + `pagePermission` 守卫。
3. **普通请求**：组件 → `apiFetch`/`fetcher` → `handleResponse`（401 跳登录、403 Toast+刷新 `me`）→ SWR 缓存。
4. **转播请求**：UI（待建）→ `/v1/relay/*` → `access::require_permission`（`permissions.rs:158-163` 先分流到 `relay_permission`）→ `biliup_relay::webui::api::*`（`api/relay.rs:31-190`）→ JSON。
5. **转播事件**：`EventSource('/v1/relay/events')` → `api/relay.rs:events`（`:236-253`）→ `sse_stream_until`（`webui/events.rs:94-110`）→ 事件名 `status/config/...`；会话失效由 `session_revocation`（`api/relay.rs:255-303`）+ 宿主 30s 复查截断。
6. **备份恢复**（如做）：`File` → base64 → `POST /v1/relay/storage/restore` → 48MiB 路由限流（`api/relay.rs:161-165`）→ `restore_storage_backup` 解码并恢复（storage 模块 170-194）。

## 风险点

- **`pagePermission` 先匹配者生效**：`/relay` 与 `/relay/settings` 同时入侧栏时，设置页可能被 `relay.view` 守卫（`layout.tsx:167-177`）。只影响前端外壳，接口仍会 403，但体验是“能进页面、满屏报错”。
- **权限选错会让入口整组消失**：`visibleGroups` 用 `can(item.perm)` 过滤后若组内为空就整组删除（`layout.tsx:377-386`）。用 `relay.config` 做组级入口会让 Viewer/Operator 完全看不到“直播转播”。
- **新增 `/v1/relay/*` 路由必须登记权限**，否则默认只有超管可用，且 `every_registered_route_is_classified` 测试失败（`permissions.rs:572-590`）。
- **新增权限字符串必须同步前端**，否则 `names_match_the_frontend_contract` 失败（`permissions.rs:938-951`）。
- **静态导出**：任何 `[id]` 目录都会破坏导出；参数必须走查询串（`live/page.tsx:12`）。`/xxx/` 尾斜杠与未知路径都 404（`spa.rs:23-38`）。
- **`out/` 是编译前置条件**：没有它，`cargo build`/`cargo test` 直接失败（`README.md:405`）；release 是否把资源编进二进制、debug 是否运行时读盘，取决于 `rust-embed` 特性，本次未核对。
- **48MiB 是 base64 文本长度**（`storage` 模块 18 行），原始备份文件上限约 3/4；超限 413，且只有这一条路由放宽（`api/relay.rs:24`、`:161-165`）。
- **账号列表权限错配**：`GET /v1/users` 要 `template.edit`（`permissions.rs:342`），转播配置页若要“选账号”，只给 `relay.config` 的超管可用，但 Operator 有 template.edit、Viewer 没有；无 `account.manage` 时 `value` 是 `account:{id}` 占位（`endpoints.rs:612-614`），不能当作 Cookie 路径提交。
- **两套账号库**：转播只读自己的加密 `cookies.json`（`config.rs:970-974`），biliup 的账号列表/`cookies.json` 不会自动生效；桥接枚举无生产调用者。
- **Semi 样式引用链断开**（`app/styles/globals.css:1` 无 importer）：若确实未加载，新页面所有 Semi 组件都会“裸奔”。
- **直接 import Modal/SideSheet 会 lint 失败**（`eslint.config.mjs:9-25`），必须走 `app/ui/shell`。
- **开发跨源写死**：CORS 只允许 `http://localhost:3000`（`app.rs:153`），换端口即登录态丢失。
- **SSE 不能带自定义头**：只能靠 cookie；会话被撤时流会被宿主截断（`access.rs:155-170`），前端需要 `revalidateMe` 兜底（`danmaku-feed.ts:78-84`）。

## UNKNOWN（没查到 / 未验证）

1. `rust-embed` 在 debug 构建下是否运行时读 `out/`、release 是否完全内嵌——未读 crate 源码，未构建验证。
2. `out/` 实际产物命名（`relay.html` vs `relay/index.html`）——工作树无 `out/`，未构建；仅由 `spa.rs:23-26` 与 Next 导出惯例推断。
3. Semi 基础 CSS 在运行时到底由谁加载——`app/styles/globals.css` 无引用者，但未安装依赖/未构建，无法确认是否另有加载路径。
4. 未登录访问 `/login` 是否确实绕过鉴权层——按 axum `fallback`/`layer` 语义推断为“绕过”，但仓库无对应测试（`grep static_handler` 只有 `app.rs`、`fleet_ha.rs`、`fleet/revoked.rs`）。
5. “转播复用 biliup 已有 B 站账号”的后续接线计划——后端有 `RelayBiliAccountSource`，但无生产调用、无配置字段、无 API；是否 Phase 3 计划接入未见文档。
6. `RelayCluster` 的 `/v1/relay/cluster/*`——定义存在但路由未挂载（集成测试要求 404），能力表注释写“Phase 5”。
7. 恢复请求里口令字段的**精确 JSON key**——本次读取输出被本机脱敏（显示为占位），未以原文核对。
8. 构建耗时、`npm run lint`/`tsc --noEmit` 当前是否零告警——`node_modules` 不存在，未安装、未运行。
9. 是否有反向代理改写路径/前缀——仓库内未见部署配置，属部署侧未知。
10. 任务书提到的“`router.rs` 里的嵌入式 out 静态服务与 SPA fallback”——实际实现位于 `api/spa.rs` + `app.rs:95`；`router.rs:371` 的 `/static/{path}` 只服务媒体与日志（已核实），不存在第二套前端静态路由。
