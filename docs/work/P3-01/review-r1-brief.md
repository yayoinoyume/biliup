# P3-01 独立只读审查任务书（r1：Phase 3 前端底座 63 路由契约、SSE、共享组件与导航权限闸）

你是独立只读审查者（**严禁**修改任何仓库文件，**严禁**提交/推送，**严禁**安装依赖或跑重型构建；最终回复正文第一行必须是 `VERDICT: NO_BLOCK` 或 `VERDICT: BLOCK`，由编排者归档至 `docs/work/P3-01/review-r1.md`）。

## 0. 审前/审后双锚点与合规硬核验（统一用 myers 口径）
1. 进入仓库后执行 `git fetch origin && git checkout --detach 98c1eeaf37f6e1a4f37928eb841aeda362ad0e68`；审前与审后各核验一次以下全部指纹，必须严格一致：
   - `HEAD == 98c1eeaf37f6e1a4f37928eb841aeda362ad0e68`
   - `HEAD^1 == 2a23793f3ea6d7121e8c6f007addc471f810fa3f`（单提交，直连 Phase 2 放行锚点）
   - `git rev-parse HEAD^{tree} == 7583aa8ee14d64756af09e1e8f47d972e778d862`
   - `git -c diff.algorithm=myers diff 2a23793f3ea6d7121e8c6f007addc471f810fa3f..98c1eeaf37f6e1a4f37928eb841aeda362ad0e68 | sha256sum == 7cc7d37a3a088a133f4b1b7c1ca50bb71e6f6b320aedb4fe1f2c7175ff76991f`
   - `git status --porcelain` 空；`git diff --check 2a23793f3ea6d7121e8c6f007addc471f810fa3f..98c1eeaf37f6e1a4f37928eb841aeda362ad0e68` exit=0
2. 白名单与零依赖核验：
   - 仅含 15 个文件：`app/(app)/layout.tsx`、`app/lib/relay.ts`、`app/lib/relay-events.ts`、`app/lib/relay-format.ts`、`app/ui/relay/{PermissionGate.tsx,RelayError.tsx,MaskedSecretInput.tsx,AreaCatalogPicker.tsx,relay.module.scss}`、`app/(app)/relay/{page,setup/page,manage/page,settings/page,analytics/page,logs/page}.tsx`；
   - 零改动 `package.json`、`package-lock.json`、`Cargo.toml`、`Cargo.lock`、`crates/**`、`tauri-app/**`、`next.config.*`、`tsconfig.json`、`eslint.config.*`。
3. Git 署名：Author 与 Committer 邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`。
4. 远端分支：`master=98370ec7cdfbc12003f945f3d529b3e173b1f9e2`、`feat/relay-integration=2a23793f3ea6d7121e8c6f007addc471f810fa3f`、`task/phase3/P3-00=eec6c71fd97639a8e9c5e31dd41300d30771a633`、`task/phase3/P3-01=98c1eeaf37f6e1a4f37928eb841aeda362ad0e68`。

## 1. 五大专项精审清单（必对照仓库内 Rust 源码给出文件:行号实证）

### 专项 1：`app/lib/relay.ts` 与后端 63 条受保护 `/v1/relay/*` 逐条契约对齐（最高优先级）
- 对照 `crates/biliup-cli/src/server/api/relay.rs` 与 `crates/biliup-relay/src/webui/api/*.rs`、`crates/biliup-relay/src/history/query.rs` 原文核验：
  1. 所有 63 条受保护路由的 HTTP Method 与 URL 路径字面量（特别是含参数路径、`/v1/relay/niconico*`、`/v1/relay/youtube*`、`/v1/relay/storage/*`、`encodeURIComponent`）是否一字不差，绝无拼错或脱敏占位符残留！
  2. 四类响应信封解析是否正确：
     - 裸对象端点（`/health`、`/deps/status`、GET `/config`、GET `/channels`、GET `/areas`、GET `/banned-keywords`）；
     - `{success, data, message}` 信封（特别是 `/status`、`/holodex/streams` 的 HTTP 200 + `success:false` 处理，以及 `/crop/capture/{platform}` 从 `message` 解包 `data:image`）；
     - ETag / 304 统计端点（`If-None-Match`、`304` 不报错不重复解析 JSON、`413` 过大提示）；
     - 二进制与大请求端点（`/storage/backup` `blob()` 下载、`/storage/restore` JSON+base64 的精确字段名与 32MiB 上限校验）；
  3. 写配置契约：`config_response` 读模型与 `UpdateConfigRequest`（`expected` + `expected_secret_revision` + `keep_*` / `clear_*`）字段名是否与 `crates/biliup-relay/src/webui/api/config.rs` 完全对齐，不会触发 `EDIT_INVALID` 或反序列化失败；
  4. 401/403/409/413/422/500 及空 body、非 JSON text/plain 响应的错误处理是否与 `app/lib/api-streamer.ts` 兼容且不吞错、不漏跳转登录/刷新权限。

### 专项 2：`app/(app)/layout.tsx` 导航与权限守卫防踩坑
- 对照 `crates/biliup-cli/src/server/infrastructure/permissions.rs` 与 `app/lib/use-me.ts`：
  1. 新增「直播转播」分组位置与 5 项（`/relay`、`/relay/manage`、`/relay/settings`、`/relay/analytics`、`/relay/logs`）的 `perm` 绑定是否准确；
  2. `EXTRA_PAGE_PERMS` 是否按最具体前缀前置了 `/relay/settings`（`relay.config`）与 `/relay/setup`（`relay.config`），确保 `pagePermission` 对 Viewer/Operator 访问设置页/向导页时真正拦截而不是被 `/relay`（`relay.view`）抢先匹配！
  3. 图标与折叠态/移动端抽屉行为是否与既有分组一致。

### 专项 3：`app/lib/relay-events.ts` SSE 订阅与撤权自愈
- 对照 `crates/biliup-relay/src/webui/ui_events.rs` & `events.rs`、`app/lib/danmaku-feed.ts`：
  1. 订阅路径、事件名常量与后端是否一字不差；
  2. 是否设置 `withCredentials: true`、断流/error 时调用 `revalidateMe()` 并指数退避重连、组件卸载/禁用时彻底清理 `EventSource` 与 timer（无泄漏/无风暴重连）；
  3. 当用户无 `relay.view` 权限或未就绪时是否支持 `enabled: false` 不瞎连。

### 专项 4：`app/lib/relay-format.ts` 与共享 UI 组件/样式表
- 核查三套时间格式（unix 秒 / ISO / 时长）无秒毫秒混用；
- 核查 `fileToBase64` 分块编码无大数组栈溢出且严格限制 ≤ 32MiB；
- 核查 `PermissionGate`、`RelayError`、`MaskedSecretInput`、`AreaCatalogPicker`、`relay.module.scss`：是否违反 `eslint.config.mjs`（禁直接 import `Modal`/`SideSheet`）、是否全走 `--semi-color-*` 变量兼容深浅主题、是否为后续 `P3-02~P3-05` 提供了干净稳定的接口。

### 专项 5：6 个静态导出页面骨架与口径核实
- 核查 6 个页面全部 `'use client'`、无动态 `[id]` 目录、权限守卫正确、无假数据冒充真实数据；
- 顺便核实建造者披露的「原仓 `npm run lint` 基线自带 84 errors」与「`.gitignore:57` 忽略 `logs/`」两项事实（确认本提交 15 个文件本身无 lint 错误，且 `.gitignore` 补放行可顺延至 `P3-05` 处理）。

## 2. 输出要求
- 首行必须精确输出 `VERDICT: NO_BLOCK` 或 `VERDICT: BLOCK`。
- 附审前/审后双锚点表、五大专项逐条文件:行号代码实证、P0/P1/P2 分级问题清单（若有 P0/P1 必给精确文件:行号与最小修法）以及给放行者的复核提示。
