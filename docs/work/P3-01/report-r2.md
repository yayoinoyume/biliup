## 状态：r2 修复已提交并推送，冻结验收命令 exit=0（347B / SHA256 匹配）。未自判 PASS，等 r2 独立审查。

## 1. 提交与指标

| 项 | 值 |
|---|---|
| 分支 | `task/phase3/P3-01`（线性追加，无 amend / 无 rebase / 无 force） |
| 新 HEAD | `6a2953ac5e2d477f43252515e1b656236e265926` |
| HEAD^1 | `98c1eeaf37f6e1a4f37928eb841aeda362ad0e68` ✓ |
| HEAD^{tree} | `027554a1699acff73309e93547087a95e16d2de7` |
| 全量 myers diff `2a23793..HEAD` sha256 | `f0fb969f4e673b4254cffcff5fb14a9f073f1f977bb7b418c2faf45d729dade1` |
| 增量 myers diff `98c1eea..HEAD` sha256 | `b1c83913531b5327d52eecabf15bfd70bf635198dfdfa6158a32edc3839ec19f` |
| `git diff --check BASE..HEAD` | exit 0 |
| `git status --porcelain` | 空 |
| Author / Committer | 均 `yayoinoyume <111715843+yayoinoyume@users.noreply.github.com>`（`--format=fuller` 已核） |
| 推送 | `98c1eea..6a2953a  HEAD -> task/phase3/P3-01`，fast-forward |

`ls-remote`：`master 98370ec`、`feat/relay-integration 2a23793`、`task/phase3/P3-00 eec6c71`、`task/phase3/P3-01 6a2953a` — 其余三支一字未动。

增量提交只碰 2 个文件：`app/lib/relay.ts`（+30/−13）、`app/(app)/layout.tsx`（+1）。全量 15 个文件仍是原白名单，`package.json`/`package-lock.json`/`Cargo.*`/`crates/**`/`.gitignore`/`next.config.js`/`tsconfig.json`/`eslint.config.mjs` 零命中（grep 集合返回 1）。

## 2. 63 条路由集合自动化比对（0 缺失）

脚本（只读、不入库）先从 `relay.rs` 的 `protected` 段取全部字面量，再从 `relay.ts` + `relay-events.ts` 把 `${RELAY}` 展开后抽取候选路径，两侧都做「模板插值 / axum 参数 → `{}`」归一化后求差集：

```
rust_protected_routes = 63
ts_unique_paths       = 66
missing_in_ts         = 0
ts_extra_paths        = 3
-- 63 条逐条核对（OK = 两侧逐字节一致） --
OK /v1/relay/area            OK /v1/relay/holodex/streams      OK /v1/relay/setup/poll-login
OK /v1/relay/areas           OK /v1/relay/holodex/switch       OK /v1/relay/setup/qrcode
OK /v1/relay/areas/catalog   OK /v1/relay/logs                 OK /v1/relay/setup/save-config
OK /v1/relay/banned-keywords OK /v1/relay/manage/areas         OK /v1/relay/start
OK /v1/relay/channel         OK /v1/relay/manage/areas/{}      OK /v1/relay/status
OK /v1/relay/channels        OK /v1/relay/manage/channels      OK /v1/relay/stop
OK /v1/relay/channels/resolve-youtube  OK /v1/relay/manage/channels/{}   OK /v1/relay/storage
OK /v1/relay/config          OK /v1/relay/network-status       OK /v1/relay/storage/backup
OK /v1/relay/cover           OK /v1/relay/niconico/session        OK /v1/relay/storage/restore
OK /v1/relay/crop/capture/{} OK /v1/relay/niconico/session/check  OK /v1/relay/title
OK /v1/relay/crop/update     OK /v1/relay/player-filter        OK /v1/relay/toggle-niconico-monitor
OK /v1/relay/crop/{}         OK /v1/relay/priority-channel     OK /v1/relay/toggle-twitch-monitor
OK /v1/relay/danmaku         OK /v1/relay/priority-channel/release-warning  OK /v1/relay/toggle-youtube-monitor
OK /v1/relay/deps/status     OK /v1/relay/refresh/niconico     OK /v1/relay/version
OK /v1/relay/events          OK /v1/relay/refresh/priority-channel  OK /v1/relay/youtube/cookies
OK /v1/relay/ffmpeg-cache/update  OK /v1/relay/refresh/twitch  OK /v1/relay/youtube/keys
OK /v1/relay/ffmpeg-cache/{} OK /v1/relay/refresh/youtube      OK /v1/relay/restart
OK /v1/relay/health          OK /v1/relay/setup-status         OK /v1/relay/setup/bili-room
OK /v1/relay/history/{clean,events,sessions,stats,status,summary}  OK /v1/relay/setup/holodex-favorites
OK /v1/relay/holodex/auth/status  OK /v1/relay/setup/login-status
-- 仅出现在 TS 侧的碎片（不是路由） --
EXTRA /v1/relay/
EXTRA /v1/relay/crop/{}/capture
EXTRA /v1/relay/holodex/streams{}
```

3 条 EXTRA 都不是可请求路径：一条是 `const RELAY` 前缀本身，一条是 `relay.ts` 文档注释里写的 `/v1/relay/crop/{platform}/capture`（语序与真实路径不同，供人读），一条是 `` `${RELAY}/holodex/streams${suffix}` `` 里 `${suffix}` 被展开成的空片段。脚本 exit=0。

## 3. 逐条修复对照

| 编号 | 位置 | 改动 |
|---|---|---|
| **P1-1** | `app/lib/relay.ts:1068`；注释 `:1432`、`:1440` | `RELAY_NICONICO_SESSION = `` `${RELAY}/niconico/session` ``，与 `relay.rs:131` 字面量逐字节一致（`od -c` 已验：`/ v 1 / r e l a y / n i c o n i c o / s e s s i o n`）；`/check` 走 `${RELAY_NICONICO_SESSION}/check` 对上 `relay.rs:135` |
| **P1-2** | `app/lib/relay.ts:1070`；注释 `:1518`、`:1526`、`:1539` | `RELAY_YOUTUBE_COOKIES = `` `${RELAY}/youtube/cookies` ``，与 `relay.rs:167`、`permissions.rs:543` 逐字节一致（`od -c` 已验） |
| P2-1 | `app/lib/relay.ts:41` + `:101` | 新增 `GENERIC_HTTP_MESSAGE = /^(HTTP \d{3}|Unauthorized)$/`，命中则不采信 `api-streamer` 的泛化英文，改走 `describeHttpStatus` 中文兜底 |
| P2-2 | `app/lib/relay.ts:244` | `RelayTwStatus` 独立定义，字段与 `state.rs:157-173` 一致，去掉 `topic`、保留 `game` |
| P2-3 | `app/lib/relay.ts:1074` | `/health` 注释改为「仍需 relay.view（permissions.rs:456-486 的 RelayView 组）」 |
| P2-6 | `app/(app)/layout.tsx:124` | `/relay` 导航项加 `activeOn: ['/relay/setup']`，进向导页时侧栏仍高亮「转播总览」 |
| P2-8 | `app/lib/relay.ts:1381-1382`、`:1471-1472` | 两处 `search.size > 0` 改为 `const queryString = search.toString(); const suffix = queryString ? ... : ''`，全文件已无 `URLSearchParams.size` |

**r1 漏检原因（供审查归档）**：r1 我用 `wc -c` 量过占位符，得到 16/15 字节就当成「`niconico`+`-session`」，但 `/session` 恰好也是 8 字符 —— 长度探针在等长替换下不可判。r2 改用 `od -c` 逐字节 dump，才看出是真斜杠分段。

## 4. 冻结验收命令实测

命令体：**347 字节**，SHA256 `7e7df368d1e43d360823394f0610a55558070421f014d28a4259470e4c2ac8ff`（与冻结值一致）。

在 HEAD `6a2953a` 上、外层 `timeout 300`：

```
frozen_cmd_exit=0  elapsed=20s
✖ 1 problem (0 errors, 1 warning)      ← 仅 npx eslint "app/(app)/layout.tsx" 那一步的既有 warning
```

逐段：

| 步骤 | 结果 |
|---|---|
| `npx eslint --max-warnings=0 "app/lib/relay*.ts" "app/ui/relay" "app/(app)/relay"` | 静默通过，0 error / 0 warning |
| `npx eslint "app/(app)/layout.tsx"` | 0 error，1 warning（`layout.tsx:451` 既有的 `window.location.assign`，非本次引入；该步未带 `--max-warnings`，exit 0） |
| `npx tsc --noEmit` | 0 error |
| `npm run build` | 成功，38 个静态页含 `/relay` `/relay/setup` `/relay/manage` `/relay/settings` `/relay/analytics` `/relay/logs` |
| 6 个 `test -f out/*.html` | 全 OK |

## 5. 仍未核（与 r1 相同，不因本次修复改变）

1. **运行时联调**：SSE 真连、63 条端点的真实响应体、页面浏览器渲染，均无运行中的转播后端可验；类型只对 Rust 源码逐字核。
2. **`.gitignore` 的 `logs/`**：`app/(app)/relay/logs/page.tsx` 仍靠 `git add -f` 入库，放行规则按任务书留给 P3-05。

需要我继续做的只有一件事：等 r2 独立审查结论；若再开条目，我按同分支线性追加。
