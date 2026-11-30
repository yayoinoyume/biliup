VERDICT: BLOCK

# P3-01 r1 独立只读审查（审查者）

## 0. 审前/审后双锚点（全部由本人命令实测，收尾复测一致）

| 指纹 | 审前 | 审后 |
|---|---|---|
| `HEAD` | `98c1eeaf37f6e1a4f37928eb841aeda362ad0e68` | 同 |
| `HEAD^1` | `2a23793f3ea6d7121e8c6f007addc471f810fa3f` | 同 |
| `HEAD^{tree}` | `7583aa8ee14d64756af09e1e8f47d972e778d862` | 同 |
| `diff base..head \| sha256sum`（myers） | `7cc7d37a3a088a133f4b1b7c1ca50bb71e6f6b320aedb4fe1f2c7175ff76991f` | 同 |
| `git status --porcelain` | 0 行 | 0 行 |
| `git diff --check base..head` | exit=0 | exit=0 |

- 单提交，直连 Phase 2 锚点；`git rev-list --count base..head`=1。
- 白名单：恰 15 个文件（1 改 + 14 新增，+3482/-0），**零改动** `package.json`/`package-lock.json`/`Cargo.toml`/`Cargo.lock`/`crates/**`/`tauri-app/**`/`next.config.*`/`tsconfig.json`/`eslint.config.*`。
- 署名：Author=Committer=`111715843+yayoinoyume@users.noreply.github.com`。
- 远端：`master=98370ec…`、`feat/relay-integration=2a23793f…`、`task/phase3/P3-00=eec6c71f…`、`task/phase3/P3-01=98c1eeaf…` 全部一致。
- 本轮审查未改任何文件、未跑验收命令、未装依赖。

> 说明：我这一侧看到的工具输出存在显示层脱敏，因此下列路径结论都已用 `od -c` 逐字节 / `grep -c` 计数二次核实，不依赖文本渲染。

## 1. 五大专项逐条结论

### 专项 1：`app/lib/relay.ts` vs 63 条 `/v1/relay/*` —— **不通过（2 处路径字面量不符）**

覆盖率：`relay.rs` 路由字面量 64 条 = 63 受保护 + 1 未鉴权 `websub/youtube`；TS 导出 72 个请求函数，路由/方法覆盖完整（`/events` 在 `relay-events.ts`，websub 有意不收）。逐条集合比对（去掉脱敏与参数差异后）唯一实质差异是两条：

**P1-1 证据**
```
ts hyphen niconico-session: 3      rs hyphen niconico-session: 0
ts slash  niconico/session: 0    rs slash niconico/session: 2
```
- 前端：`app/lib/relay.ts:1051` → `/v1/relay/niconico-session`
- 后端：`crates/biliup-cli/src/server/api/relay.rs:131`、`:135` → `/v1/relay/niconico/…`（`od -c` 字节级确认为 `n i c o n i c o / s e s s i o n`，即斜杠分段）
- 权限表同形：`crates/biliup-cli/src/server/infrastructure/permissions.rs:485,505,719,737`

**P1-2 证据**
```
ts hyphen youtube-cookies: 4      rs hyphen youtube-cookies: 0
ts slash  youtube/cookies: 0     rs slash youtube/cookies: 1
```
- 前端：`app/lib/relay.ts:1053` → `/v1/relay/youtube-cookies`
- 后端：`crates/biliup-cli/src/server/api/relay.rs:167` → `/v1/relay/youtube/…`；`permissions.rs:543,765-767`

其余四类信封全部对齐，实证如下（各给一处代表行）：
- 裸对象：`/health`(ts:1058)、`/deps/status`(ts+logs.rs:116 `DepsStatus`)、`/logs`(logs.rs:28 `LogsResponse{success,logs}` ↔ ts:1066)、`/channels`/`/areas`(`stream_control.rs:533,539` 直出 Value)、`/banned-keywords`(`:551` 裸对象)、`/storage`(`storage.rs:52` 直出)、`/setup-status`(`setup.rs:26` 直出)、`/setup/login-status`(`:478` 直出)。
- 信封：`get_status`(`status.rs:363`) 走 `StatusCode::OK + success:false`；ts `unwrapData` 以 `success` 判定 ✔；`/holodex/streams`(`admin_stream_list.rs:75`) 失败也 200+`success:false` ✔；`/crop/capture/{platform}` 的 `data:image` 在 `message`(`crop.rs:280-283`) ↔ ts:1460-1470 ✔。
- ETag/304：`history.rs:71-116`（`If-None-Match`、304 不写 body、`MAX_RESPONSE_BYTES`=1MiB 超限 413）↔ ts `relayConditional`(1650-1666) ✔。
- 二进制/大请求：`/storage/backup` 走 `blob()`+`Content-Disposition`(`storage.rs:146-175`，头为 `attachment; filename=biliup.backup` 能被 ts:1570 正则取出) ✔；`/storage/restore` 字段 `password`+`backup_base64`(`storage.rs:180-196`) 与 48MiB base64 上限，前端 32MiB 闸门（`relay-format.ts:14`）+分块 `btoa`（`:158-176`）✔。
- 写配置：`config_response` 逐字段(ts:280-370 ↔ `config.rs:120-215`) 一致；`UpdateConfigRequest`(ts:456-505 ↔ `config.rs:220-290`) 含 `expected`/`expected_secret_revision`/`keep_*`/`clear_*` 全量一致（`keep_password` 是仓内既有字段名，非占位符残留，见 `config.rs:63`）。
- 错误处理：401→跳登录、403→Toast+`revalidateMe`（`api-streamer.ts:60-92`）与 `relayRequest`(ts:88-103) 兼容；`send_danmaku` 的 `(StatusCode, String)` 纯文本体被 `readErrorBody` 兜住 ✔。

### 专项 2：`app/(app)/layout.tsx` 导航与权限闸 —— 通过
- 5 项 perm 绑定：`/relay`(121-123)、`/relay/manage`(132-134)、`/relay/settings`(139-141)、`/relay/analytics`(150-152)、`/relay/logs`(155-157)，`relay.view`/`relay.config` 与后端矩阵（`permissions.rs:459-560`）一致。
- `EXTRA_PAGE_PERMS` 顺序正确：`/relay/settings`→`/relay/setup`→`/relay`（layout:202-204），且 `pagePermission` 用 `find` 先命中（layout:219-229），不会被 `/relay` 抢先；`denied` 时不渲染 children（layout:437,628-635），无「先发一串 403」。
- 图标用既有 `Ic`/`extra`（layout:25-32，旧代码已用 8 处）；移动端抽屉复用既有 `onClick` 关闭逻辑（:545）。

### 专项 3：`relay-events.ts` SSE —— 契约通过，但无真实调用路径
- 路径 `/v1/relay/events`（`relay.rs:41`）✔；事件名 `status/cluster/config/holodex/history/refresh` 与 `ui_events.rs:11-19` + `events.rs:152-155` 一字不差 ✔；`withCredentials:true`(ts:137) ✔；error→`close()`+`revalidateMe()`+指数退避 1s→30s(ts:60-67,120-135,147-154) ✔；卸载清 `EventSource`/两个 timer(ts:157-165) ✔；`enabled:false` 不连(ts:100-103) ✔。
- **P2-5**：`grep -rn 'useRelayEvents' app --include=*.tsx | wc -l` = **0**，本提交内 SSE 无任何真实路径。

### 专项 4：`relay-format.ts` + 共享组件/样式 —— 通过（1 条 P2）
- 三种时间函数单位隔离（formatUnixSec 只吃秒 36-46，formatIsoDateTime 只吃 ISO 49-60，formatDurationSec 只吃秒 63-72），页面用法对（analytics 用 `oldest_at` 秒、settings 用 `interval` 秒）。
- `fileToBase64` 32KiB 分片+先判 32MiB(150-176)，无 `fromCharCode(...bigArray)` 爆栈。
- 组件无 `Modal`/`SideSheet` 直引（符合 `eslint.config.mjs:12-18`）；SCSS 只用 `--semi-color-*`/`--semi-font-family-mono`，无裸色值（`rg '#[0-9a-f]{3,6}|rgba\('` 无命中），深色走 `:global([theme-mode='dark'])`；`styles.*` 引用与 `.module.scss` 定义集合完全吻合（无悬空类名）。

### 专项 5：6 页骨架与两项披露事实 —— 通过（2 条 P2）
- 6 页全部首行 `'use client'`；`git ls-tree` 确认无 `[id]` 动态目录；页面数据全部来自 SWR/真实端点，无样例数据顶替、无假按钮（唯一操作是 `mutate()` 重试）；权限闸与 layout 双层一致。
- **P2-4 已核实**：`.gitignore:57` 的 `logs/` 确实吃掉新目录 —— `git add --dry-run 'app/(app)/relay/logs/page.tsx'` → `The following paths are ignored…`（exit=1），该文件是 `-f` 进去的；当前已被跟踪（`git ls-files` 命中），故本提交不受影响。
- **P2-7 未核**：`npm run lint` 基线 84 errors 无法核实（`node_modules` 不存在，按纪律不装依赖）；我对 15 个文件做了静态抽查（import 路径 `../components/PageHeader`/`../../components/PageHeader` 均存在、SCSS 类名闭合、Modal/SideSheet 禁令、`Permission` 联合类型已含 `relay.*`），未发现必然报错，但「本提交 15 文件无 lint 错误」仍属未核项。

## 2. 问题清单

### P1（阻塞）
**P1-1 `relay.ts:1051` 路由字面量写错（斜杠→连字符），Niconico 会话 2 条端点全部 404**
- 因果链：`relayNiconicoSessionStatus`(1415) / `relayCheckNiconicoSession`(1423) 都用 `RELAY_NICONICO_SESSION`；`relay.rs` 只注册 `/v1/relay/niconico/…`(131,135)，前端拼出 `/v1/relay/niconico-session` → 命中不到 route → 404 → `describeHttpStatus(404)`「接口或数据不存在」。P3-02 接 Niconico 设置时会表现为「后端没实现」而不是「前端拼错」。
- 最小修法：`const RELAY_NICONICO_SESSION = \`${RELAY}/niconico-session\``→ 改为后端字面量的斜杠形式；同步修正注释 1414、1422。

**P1-2 `relay.ts:1053` 同类错误，YouTube Cookie 3 条端点全部 404**
- 因果链：`relayYoutubeCookieStatus`(1500)、`relayImportYoutubeCookies`(1508)、`relayClearYoutubeCookies`(1521) 共用常量；后端只有 `relay.rs:167` 的斜杠形式。P3-04 的 Cookie 导入/清除会整体失效。
- 最小修法：同上，把 `youtube-cookies` 改成后端斜杠形式；同步修正注释 1499、1507、1520。
- 两条同一处修法，建议一次改完并在文件头（1-19 行）那句「路径与字段名逐个对照过这些源码」后补一条「改路径必须重跑逐条比对」的提示。

### P2（不阻塞交付）
1. **`relay.ts:100-102` 空 body 错误直出英文状态**：`config.rs:593,664` 用 `Err(StatusCode::CONFLICT)`（空 body），`api-streamer.ts:92` 抛 `Error('HTTP 409')`，被 `shared` 抢在 `describeHttpStatus` 前面 → 用户看到「HTTP 409」。修法：`const shared = /^HTTP \d{3}$/.test(msg) ? null : msg`。
2. **`relay.ts:239` `RelayTwStatus extends RelayYtStatus` 带了后端没有的 `topic`**（`state.rs:157-173` 无 `topic`），读 `twitch.topic` 类型是 `string|null`、运行时 `undefined`。修法：Twitch 独立接口，去掉 `topic`。
3. **`relay.ts:1057` 注释称 `/health`「不需要任何权限」**，但 `permissions.rs:456-486` 把它归入 `RelayView`。修注释即可（运行期无影响，layout 已按 `relay.view` 拦）。
4. **`.gitignore:57` 的 `logs/` 会静默忽略 `app/(app)/relay/logs/`**（实测 `git add --dry-run` exit=1）。本文件已被跟踪不受影响，但 P3-05 往该目录新增文件会被悄悄漏提交。修法：在 `.gitignore:58` 旁补 `!/app/(app)/relay/logs/`。（任务书允许顺延到 P3-05，故不阻塞，但必须留痕。）
5. **`relay-events.ts` 零调用方**（`useRelayEvents` 在 `.tsx` 中命中 0 次），SSE 与撤权自愈在本提交内无真实路径可验。修法：P3-03 首次挂载时在 `/relay` 页挂一次 `useRelayEvents({ enabled: can('relay.view') })`。
6. **`/relay/setup` 无侧栏高亮**：layout 的 `/relay` 项没写 `activeOn: ['/relay/setup']`（对照既有 `:82,:89,:181` 用法）。修法：给 `/relay` 项补 `activeOn`。
7. **lint 基线 84 errors 未核**（`node_modules` 缺失，未装依赖）。属证据缺口，不是代码缺陷；放行者若跑 lint 需先区分基线噪声与本提交新增。
8. **`relay.ts:1364,1453` 用 `URLSearchParams.size` 判空**（较新 API）。Tauri/WebKitGTK 旧版下 `undefined > 0 === false`，会静默丢掉 `favorites`/`force`/`channel_id` 查询参数。修法：`const qs = search.toString(); const suffix = qs ? \`?${qs}\` : ''`。

### P0
无。

## 3. 条件模式

- **证据真实性：已触发**。本审查的关键结论（63 条契约是否一字不差）不采信任何自述，逐条回到 `relay.rs`/`permissions.rs`/`webui/api/*.rs`/`history/query.rs` 原文比对，并用 `od -c` 与 `grep -c` 排除显示层脱敏干扰 —— 结果查出 2 处真实不符。
- **决策一致性：未触发**。本提交不新增/修改公共接口与数据模型，只以前端常量复述既有后端契约；无跨决策点可对照。
- 未收到建造者的 verify 原始日志（本会话只拿到任务书 + diff + SHA），故本报告全部结论只建立在本人命令输出上，未引用任何自测结论。

## 4. 给放行者的复核提示

1. 先复核 P1-1/P1-2 的两行常量是否改成斜杠形式，并顺手确认 5 处注释同步；改完必须重跑「TS 路径集合 vs `relay.rs` 路由集合」的逐条比对，别再只靠人眼。
2. 放行者跑验收时，请把这两条端点纳入「真实请求能 200」的冒烟：`GET /v1/relay/niconico…`、`GET/POST/DELETE /v1/relay/youtube…`（P3-02/P3-04 之前也可用 curl 带 cookie 直接打）。
3. lint 结论请以放行者自己跑的原始输出为准；基线噪声与本提交新增要分开统计。
4. `.gitignore` 放行（P2-4）确认按任务书顺延到 P3-05，并在 `docs/work/P3-05` 的待办里落一条，避免「新增文件静默漏提交」。

（补充：本会话已按系统要求把工作分支由 `session/f9ce3f4f` 改名为 `review/p3-01-r1`；仓库文件零改动，worktree 保持 `git status` 干净。）
