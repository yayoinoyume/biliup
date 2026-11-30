已完成：任务分支 `task/phase3/P3-02` 已从 `6a2953ac5e2d477f43252515e1b656236e265926` 切出、提交并推送到远端，工作树干净。

## 1. 提交与分支

| 项 | 值 |
| --- | --- |
| 分支 | `task/phase3/P3-02`（由 `session/8e80c76f` 改名） |
| HEAD | `0667984f9d6469da4799feb9c85581f95ba6b2aa` |
| HEAD^1 | `6a2953ac5e2d477f43252515e1b656236e265926`（符合任务书起点） |
| HEAD^{tree} | `ca9b510dfe8f11ed53737c2a246401aa3aff528b` |
| diff（myers, BASE..HEAD）sha256 | `8a2000a36031d3f18ff315afbbc3f0e8782229eafc2861a93e65386ee186bbed` |
| Author / Committer | `YAYOI27 <111715843+yayoinoyume@users.noreply.github.com>`（两者一致） |
| 本地 upstream | `origin/task/phase3/P3-02` |

## 2. 文件清单与白名单核对

`git diff --name-only 6a2953a..HEAD` 共 12 个，全部落在白名单：

- `app/(app)/relay/page.tsx`（改）
- `app/(app)/relay/setup/page.tsx`（改）
- `app/(app)/relay/setup/Wizard.tsx`（新）
- `app/(app)/relay/components/StatusCards.tsx`（新）
- `app/(app)/relay/components/PriorityCard.tsx`（新）
- `app/(app)/relay/components/NetworkPanel.tsx`（新）
- `app/(app)/relay/components/StreamList.tsx`（新）
- `app/(app)/relay/components/FaceAuthModal.tsx`（新）
- `app/(app)/relay/components/HolodexLoginModal.tsx`（新）
- `app/(app)/relay/components/keys.ts`（新）
- `app/(app)/relay/components/ui.tsx`（新）
- `app/(app)/relay/components/relay-overview.module.scss`（新）

未改 `package.json`、`package-lock.json`、`Cargo.*`、`crates/**`、`tauri-app/**`、`app/lib/relay*.ts`、`app/ui/relay/**`、`app/(app)/layout.tsx`、`next.config.*`、`tsconfig.json`、`eslint.config.*`。新增文件均为新路径，无需备份。

## 3. 功能与权限对照

### `/relay`（`PermissionGate perm="relay.view"`）

| 要求 | 落点 |
| --- | --- |
| SSE 实时事件 + 自动 mutate + 页头连接徽章 | `page.tsx`：`useRelayEvents({ enabled: can('relay.view') })`，`keys.ts` 事件→SWR 键映射，`connecting/open/reconnecting/offline` 徽章 |
| 首次检测 setup-status，未初始化给 `relay.config` 用户横幅跳向导；无权限提示联系管理员 | `page.tsx`：`relaySetupStatus` + `Banner`/链接 |
| B 站卡片：开播状态/房间号/分区/标题行内编辑/分区行内选择/弹幕指令/封禁倒计时与原因说明/开播/停播/重启/手动刷新 | `StatusCards.tsx` |
| YouTube/Twitch/Niconico：开播状态/当前频道/监控开关/手动刷新/`/relay/manage` 快捷跳转/告警跳过解除 | `StatusCards.tsx` |
| 优先频道：状态、开关/频道/分区/自动重启配置、手动刷新 | `PriorityCard.tsx`（配置保存走 `relayUpdatePriorityChannel`，带 `expected`） |
| 网络与推流：上行/缓存码率、帧率、已推时长、缓存进度、HLS、ffmpeg/yt-dlp/streamlink | `NetworkPanel.tsx` |
| 直播与预告：来源筛选、刷新、Holodex 收藏状态、建议分区直切、无建议时 `FormDialog` + `AreaCatalogPicker` | `StreamList.tsx` |
| 人脸认证：`requires_face_auth` → `FormDialog` + `QRCodeSVG(qr_url)` + 链接复制 + 重新检查 | `FaceAuthModal.tsx` + `page.tsx` 重试开播 |
| Holodex 登录/状态说明 + 跳 `/relay/settings` | `HolodexLoginModal.tsx` |
| 严格不做：集群卡片、QQ 通知、自动更新 | 未实现 |

### `/relay/setup`（`PermissionGate perm="relay.config"`）

- 3 步 `Steps` 向导：① `relaySetupQrCode` → 2s 轮询 `relaySetupPollLogin` → `relaySetupBiliRoom` 预填房间号，含 `/relay/settings` 备份恢复入口；② 检测间隔、自动封面、弹幕指令、防撞车、LOL 监控、Holodex API Key/JWT、YouTube/Twitch 代理，上游面板密码块已删除并替换为“宿主账号统一管理”提示；③ `AreaCatalogPicker`（`relayAreaCatalog` 优先）、`relayResolveYoutubeChannel`、`relayPreviewSetupFavorites`，最后 `relaySaveSetupConfig` 全字段提交，6 个必填字段（`room/auto_cover/enable_danmaku_command/interval/anti_collision/enable_lol_monitor`）全部传齐。
- 密钥输入复用 `MaskedSecretInput`，弹窗/抽屉全部走 `@/app/ui/shell`，样式复用 `relay.module.scss` + 局部 scss（仅 `--semi-color-*` 变量）。

### 三级权限

| 角色 | 实际渲染 |
| --- | --- |
| Viewer（`relay.view`） | 查看所有卡片与列表；B 站只保留只读“刷新”；平台卡片显示“监控：开启/关闭（只读）”；不渲染切台、监控开关、`refresh/*`、标题/分区编辑、优先频道编辑/刷新/解除；无向导入口；`/relay/setup` 命中权限闸提示 |
| Operator（`+ relay.control`） | 开播/停播/重启、标题/分区行内编辑、平台监控开关、`refresh/*`、Holodex 切台、告警解除；不渲染优先频道编辑、向导入口 |
| Admin（`+ relay.config`） | 全部功能 + 优先频道配置 + 首次向导（未初始化横幅链接） |

## 4. 冻结验收命令与实测

命令逐字节核对：

```
310 .work/accept-command.txt
78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d
```

与任务书一致。外层 `timeout 300` 执行（提交后重跑）：

```text
EXIT=0 ELAPSED=21
✓ Compiled successfully
Finished TypeScript
✓ Generating static pages (38/38)
```

`test -f` 六个产物全部存在：`out/relay.html`、`out/relay/setup.html`、`out/relay/manage.html`、`out/relay/settings.html`、`out/relay/analytics.html`、`out/relay/logs.html`。

额外核对：

```text
npx tsc --noEmit                          EXIT=0（无输出）
npx eslint --max-warnings=0 "app/lib/relay*.ts" "app/ui/relay" "app/(app)/relay"  EXIT=0（无 warning）
git status --porcelain                    0 行
git diff --check 6a2953a..HEAD            EXIT=0
```

`npm ci`：609 packages，exit=0；有 4 个 install scripts 被 allowScripts 拦截的 warning（与 P3-00 报告一致），不影响构建。

`ls-remote` 核对：

```text
2a23793f...  refs/heads/feat/relay-integration   （未动）
98370ec7...  refs/heads/master                   （未动，任务书指定值）
eec6c71f...  refs/heads/task/phase3/P3-00        （未动）
6a2953ac...  refs/heads/task/phase3/P3-01        （未动）
0667984f...  refs/heads/task/phase3/P3-02        （本任务 HEAD）
```

## 5. 未覆盖边界 / 契约缺口

1. **B 站封禁“原因”无字段**：`BiliStatus` 只有 `room_locked`/`lock_till`，页面展示解封时间、倒计时与“原因由 B 站判定”说明，无法展示具体原因。
2. **人脸认证 `qr_image`**：`RelayStartStreamData` 只有 `requires_face_auth`/`qr_url`，开播响应没有 `qr_image`；当前按 `qr_url` 用 `QRCodeSVG` 本地渲染（`/relay/setup/qrcode` 的 `qr_image` 也未使用，向导同样本地渲染）。
3. **向导的 YouTube API Key**：`RelaySetupConfigRequest` 没有 `youtube_api_key` 字段，向导不提交该项，页面明确提示去 `/relay/settings` 配置。
4. **向导重跑语义**：`needs_setup=false` 时仍可保存，会覆盖房间号/间隔/平台开关；已加“首次配置已完成”警告，但未禁用保存（未擅自改后端语义）。
5. **未做真实后端联调**：当前环境没有运行的 biliup 宿主/relay 服务，未验证真实扫码、开播、人脸验证、切台、告警解除、SSE 断线重连；未验证浅色/深色实际视觉效果与 640px 以下窄屏表现（只做了变量与断点）。
6. **优先频道保存**：`expected` 基线取 `/v1/relay/config`；备用节点上 `status` 的 `enabled` 可能被后端强制为 false，保存仍受集群 `monitor_toggle_enable_rejected_response` 限制。
7. **StreamList 平台识别**：Twitch/Niconico 依赖列表项的 `external_link` 让 `switch_stream` 推断平台；无 link 时按后端默认 YouTube 路径处理。
8. **未跑 Rust 侧测试**（白名单外）；`cargo fmt --check` 未在本单元重跑。

## 6. 需要编排者裁决

1. 人脸认证是否需要在后续单元扩展 `relay.ts` 契约以支持 `qr_image` 优先展示（当前白名单不允许改 `app/lib/relay.ts`）。
2. 首次向导如何处理“已初始化后重跑”：保持当前警告 + 可保存，还是改为预填现有配置/禁用保存。
3. 向导缺 YouTube API Key 字段是否接受“跳设置页”方案，或由设置页（后续单元）承担。
4. B 站封禁原因是否接受通用说明，或需要后端补字段。

未自判 PASS；以上证据供编排者归档与独立验收。
