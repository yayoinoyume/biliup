## 施工报告：P3-04（Phase 3 转播设置 + 加密备份恢复 + 账号与风控运维）

**状态：完成。** 分支 `task/phase3/P3-04` 已推送到 `origin`，工作树干净，冻结验收命令实测 `exit=0`。

### 1. Git 事实（可逐条核对）

| 项 | 值 |
|---|---|
| 分支 | `task/phase3/P3-04` |
| `HEAD` | `7d8841b9cbbc5723dcd7710d5abe91ff7d503891` |
| `HEAD^1` | `6a2953ac5e2d477f43252515e1b656236e265926` ✅ 等于任务基线 |
| `HEAD^{tree}` | `3510da86d48e906ef44991e785e03a5e3508f6ff` |
| `git -c diff.algorithm=myers diff BASE..HEAD \| sha256sum` | `24d39adfb00e21e43555649b7ec3244a8a180d74b28af5bc27bb18b07eb3d313` |
| diff 规模 | 18 files changed, 3334 insertions(+), 79 deletions(-) |
| `git status --porcelain` | 0 行（空） |
| `git diff --check BASE..HEAD` | exit 0 |
| Author / Committer | `YAYOI27 <111715843+yayoinoyume@users.noreply.github.com>`，两者一致（`git log -1 --format=fuller` 已核） |

`git diff --name-only BASE..HEAD` 的 18 个文件全部落在白名单 `app/(app)/relay/settings/**`：

```
app/(app)/relay/settings/{page.tsx, BaseSettings.tsx, PlatformSettings.tsx,
 ProxySettings.tsx, ProviderCredentials.tsx, ApiKeysPanel.tsx, YoutubeCookies.tsx,
 NiconicoSession.tsx, BiliAccountPanel.tsx, BannedKeywords.tsx, PlayerFilter.tsx,
 AntiCollision.tsx, WarningExempt.tsx, StoragePanel.tsx, shared.tsx,
 config-expected.ts, save-queue.ts, settings.module.scss}
```

未触碰 `package.json`、`package-lock.json`、`Cargo.*`、`crates/**`、`tauri-app/**`、`app/lib/relay*.ts`、`app/ui/relay/**`、`app/(app)/layout.tsx`、`next.config.*`、`tsconfig.json`、`eslint.config.*`。

`git ls-remote --heads origin master feat/relay-integration task/phase3/P3-01 task/phase3/P3-04`：

```
2a23793f3ea6d7121e8c6f007addc471f810fa3f  refs/heads/feat/relay-integration
98370ec7cdfbc12003f945f3d529b3e173b1f9e2  refs/heads/master
6a2953ac5e2d477f43252515e1b656236e265926  refs/heads/task/phase3/P3-01
7d8841b9cbbc5723dcd7710d5abe91ff7d503891  refs/heads/task/phase3/P3-04
```

master / feat/relay-integration / P3-01 均未被改动；未使用 `--force`。

### 2. 文件改动摘要

| 文件 | 内容 |
|---|---|
| `page.tsx` | 重写为六个 Tab 的设置页（基础 / 平台与代理 / 密钥池与 Cookie / 账号与会话 / 风控与过滤 / 存储与备份），`PermissionGate perm="relay.config"`，`relayGetConfig` SWR 初始化，保存后按 `secret_revision` 重建各面板 |
| `config-expected.ts` | 与 `config_form_values` 对齐的 38 个写键 + `expectedConfigValues`；代理掩码解析（`proxyPasswordSpan`/`buildProxyPatch`），只允许合法键进 `expected` |
| `save-queue.ts` | 页面级串行保存队列（模块级 promise 链）+ 409 判定 |
| `shared.tsx` | `SettingsCard` / `SettingsField` / `SaveRow` / `SaveErrorBanner`（409 时给「重新加载配置」）/ `useSettingsSave` |
| `BaseSettings.tsx` | interval、自动停播阈值、自动封面、弹幕命令、Holodex 闸门、LOL 监控、面板显示开关；只提交改动键 + 原始值 |
| `PlatformSettings.tsx` | YouTube / Twitch / Niconico 目标（频道 ID、名称、直播 ID、分区）→ `relayUpdateChannel`；监听开关 → `relayToggle*Monitor`；YouTube 频道解析按钮 → `relayResolveYoutubeChannel` |
| `ProxySettings.tsx` | 三平台代理（掩码可见 + `keep_*` 保留旧密码）、Twitch proxy_region、Cookie 来源浏览器、Deno 路径、WebSub 地址/端口、Niconico 定时校验开关 |
| `ProviderCredentials.tsx` | Holodex / Riot API Key（`MaskedSecretInput` + `relaySecretPatch` + `clear_*`）；Holodex JWT 单独提交 |
| `ApiKeysPanel.tsx` | YouTube 密钥池：`relayYoutubeKeys` 配额仪表（Progress、每 key 配额/已用/剩余、状态、`resets_at` 用 `formatIsoDateTime`）+ YouTube API Key 编辑 |
| `YoutubeCookies.tsx` | 状态（count/revision/updated_at）、Netscape 文本导入、带修订号清除 + 二次确认 |
| `NiconicoSession.tsx` | 五态展示（含 unavailable）、`checked_at`、一键 `relayCheckNiconicoSession`、`user_session` 更新/清除 |
| `BiliAccountPanel.tsx` | `relaySetupStatus` / `relaySetupLoginStatus` / `relaySetupBiliRoom` + 扫码（`relaySetupQrCode` + 2s 轮询 `relaySetupPollLogin`），并说明与宿主 biliup 账号是两套凭据 |
| `BannedKeywords.tsx` | 两套禁用词读写，`expected` 只带改动键 |
| `PlayerFilter.tsx` | `relayGetPlayerFilter` / `relaySavePlayerFilter`，严格带 `expected_revision` + 409 提示 |
| `AntiCollision.tsx` | 开关 + 频道/分区增删名单，写回 `enable_anti_collision` / `anti_collision_list` |
| `WarningExempt.tsx` | 5 个内建违规原因（低/中/高标签）、全频道低风险开关（依赖 idle_recording）、可搜索频道身份勾选、目录外选择可见可移除；写回三个豁免键 |
| `StoragePanel.tsx` | 存储状态、≥12 位口令导出加密备份并下载（ObjectURL 延时释放）、≤32MiB 文件校验 + `FormDialog` 二次确认后 `relayStorageRestore` |
| `settings.module.scss` | 局部布局样式，颜色全部 `--semi-color-*` |

### 3. 冻结验收（310 字节 / SHA256 已复核）

```
wc -c accept.txt      → 310
sha256sum             → 78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d ✅
```

命令（原样执行，外层 `timeout 300`）：

```
npm run build && npx tsc --noEmit && npx eslint --max-warnings=0 "app/lib/relay*.ts" "app/ui/relay" "app/(app)/relay" && test -f out/relay.html && test -f out/relay/setup.html && test -f out/relay/manage.html && test -f out/relay/settings.html && test -f out/relay/analytics.html && test -f out/relay/logs.html
```

实测：**exit=0，21.998s**（`real 0m21.998s`）。分项：`npm run build` 静态导出成功；`npx tsc --noEmit` 0 error；`npx eslint --max-warnings=0` 0 error / 0 warning；6 个 HTML 非空：

```
37113 out/relay/settings.html
36556 out/relay/manage.html
36509 out/relay/setup.html
36552 out/relay/logs.html
36004 out/relay.html
36561 out/relay/analytics.html
```

环境准备：`npm ci` 用时 34.674s（未改 lockfile；仍存在 4 个 allowScripts 拦截 postinstall 的既有告警，与 P3-00 记录一致）。

### 4. 功能与权限对照

| 区块 | 主要端点 | 后端权限 |
|---|---|---|
| 整页闸门 | — | `relay.config`（任务书指定） |
| 基础设置 | GET/POST `/v1/relay/config` | view / **config** |
| 平台目标 | POST `/v1/relay/channel`、POST `/toggle-{youtube,twitch,niconico}-monitor`、POST `/channels/resolve-youtube` | control / control / config |
| 代理与网络 | POST `/v1/relay/config` | **config** |
| 凭据（API Key / JWT） | POST `/v1/relay/config` | **config** |
| 密钥池 | GET `/youtube/keys` + POST `/config` | view / **config** |
| Cookie | GET/POST/DELETE `/youtube/cookies` | **config** |
| Niconico | GET `/niconico/session`、POST `/niconico/session/check`、POST `/config` | view / control / **config** |
| B 站账号 | GET `/setup-status`、`/setup/bili-room`、`/setup/login-status`、`/setup/qrcode`、POST `/setup/poll-login` | view / **config** |
| 风控 | GET（banned-keywords、player-filter、manage/channels、manage/areas）+ 写 | view / **config** |
| 存储 | GET `/storage`、POST `/storage/backup`、`/storage/restore` | **config** |

`youtube_enable_monitor` / `twitch_enable_monitor` 不在 `config_form_values`，若进入 patch 必触发 400 `EDIT_INVALID`，因此监听开关一律走独立 toggle 端点；已核对 `crates/biliup-relay/src/webui/api/mod.rs::validate_edit_preconditions` 与 `config.rs::config_form_values`。未做集群节点配置、公开状态页配置、QQ 通知、面板密码与自动更新。

### 5. 实现决定（Ruling，请编排者确认）

1. **代理输入未用 `MaskedSecretInput`，而是可见掩码 `Input` + `buildProxyPatch`**（复用 `RELAY_MASK_CHAR`，保持 `keep_*` 语义）。原因：代理需要显示当前值，且后端 `resolve_proxy_input` 要求"回传带空密码位的地址 + `keep_*`"，空值输入无法表达"清空密码位保留旧密码"。API Key / Holodex JWT / Niconico session 仍按任务书用 `MaskedSecretInput` + `relaySecretPatch`。
2. **Holodex JWT 单独提交、不带 `expected`**：`holodex_jwt` 与 `holodex_skip_jwt_verify` 不在 `config_form_values`，带 `expected` 会被判 `EDIT_INVALID`。已带 `expected_secret_revision`，但该键不参与 `secrets_changed` 校验。
3. **未展示/未提交**：`youtube.quality`（读模型无此字段，严禁编造）、`youtube_cookies_file`（写键会让后端读取本地文件，有副作用）、`holodex_skip_jwt_verify`（不在写键清单）。
4. **StoragePanel 只展示 API 实有字段**（`ready`/`schema`/`sqlite_version`/`configured`）；后端 `relayStorageStatus` 没有"文档清单/修订信息"，未编造。
5. **PlayerFilter 在 GET 失败时允许以 `expected_revision: 0` 创建**：`invalid_words.txt` 不存在时后端 GET 返回 500，首次创建只能从 0 开始（`compare_exchange` 对缺失文档按 revision 0）。

### 6. 未覆盖边界（未验证，不声称通过）

- 未连真实 relay 后端与有效登录态，所有写路径（400 `EDIT_INVALID`、409、413、恢复覆盖）只做了 TS 契约与 Rust 源码静态对照，无 E2E。
- 未验证扫码登录、YouTube 配额、备份下载/恢复的真实网络与存储行为。
- 未做窄屏与深色主题的视觉走查（仅复用共享样式与主题变量）。
- 未运行后端测试，未修改任何 Rust 代码。

### 7. 落地选项（由你决定）

1. Squash 进 `6a2953ac5e2d477f43252515e1b656236e265926`
2. Rebase onto 该基线
3. 保留 `task/phase3/P3-04` 分支并开 PR
4. 保持分支现状

潜在影响决定的风险：上面第 6 节的真实后端写路径未验证；第 5 节第 1、4 条是对任务书字面要求的偏离，若你要求严格使用 `MaskedSecretInput` 或补充存储字段，需要在合入前返工。
