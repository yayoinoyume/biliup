**状态：代码已提交并推送，但冻结验收命令在给定基线上本身跑不通（非本次改动造成），请按第 3 条裁决。**

## 1. 分支与提交

| 项 | 值 |
|---|---|
| 分支 | `task/phase3/P3-01`（由 `session/15185fc1` 改名） |
| HEAD | `98c1eeaf37f6e1a4f37928eb841aeda362ad0e68` |
| HEAD^1 | `2a23793f3ea6d7121e8c6f007addc471f810fa3f` ✓ 等于指定基线 |
| HEAD^{tree} | `7583aa8ee14d64756af09e1e8f47d972e778d862` |
| diff sha256（myers，BASE..HEAD） | `7cc7d37a3a088a133f4b1b7c1ca50bb71e6f6b320aedb4fe1f2c7175ff76991f` |
| `git status --porcelain` | 空（0 行） |
| `git diff --check BASE..HEAD` | exit 0 |
| Author / Committer | 均 `yayoinoyume <111715843+yayoinoyume@users.noreply.github.com>`（`git log -1 --format=fuller` 已核） |

`git ls-remote --heads origin`：`master 98370ec`、`feat/relay-integration 2a23793`、`task/phase3/P3-00 eec6c71`、`task/phase3/P3-01 98c1eea` — 只新增自己的分支，未动其它 ref，无 `--force`。

## 2. 文件清单（15 个，全在白名单内）

```
M  app/(app)/layout.tsx                      +49 行：直播转播导航组 + EXTRA_PAGE_PERMS 三条前缀
A  app/lib/relay.ts                          1785 行：63 条路由的类型与请求函数
A  app/lib/relay-events.ts                    170 行：SSE 订阅 hook
A  app/lib/relay-format.ts                    146 行：格式化/掩码/base64
A  app/ui/relay/PermissionGate.tsx             权限闸
A  app/ui/relay/RelayError.tsx                 错误横幅 + 空态
A  app/ui/relay/MaskedSecretInput.tsx          掩码密钥/代理输入
A  app/ui/relay/AreaCatalogPicker.tsx          分区二级联动
A  app/ui/relay/relay.module.scss              Phase 3 唯一共享样式表
A  app/(app)/relay/{page,setup/manage/settings/analytics/logs}/page.tsx   6 个骨架页
```
零依赖：`package.json`、`package-lock.json`、`Cargo.toml`、`Cargo.lock`、`crates/**`、`tauri-app/**`、`next.config.js`、`tsconfig.json`、`eslint.config.mjs` 全部 0 改动（grep 该集合返回 1 = 无命中）。

## 3. 冻结验收命令实测：**exit=1，卡在第一步 lint**

命令体字节与摘要先核对通过：**242 字节**，SHA256 `367892bfd84ab7a37806997177087ddd09b2acbc6648cfa127391b9dcfe8a4f1`（无尾换行；带换行是 243 字节 `c80a4689…`）。

实测（`timeout 300`，HEAD 状态）：

```
frozen_cmd_exit=1  elapsed=63s
✖ 154 problems (84 errors, 70 warnings)
```

逐段定位：

| 步骤 | 结果 |
|---|---|
| `npm run lint` | **exit 1**，84 errors / 70 warnings，全部落在既有文件（`app/ui/outputs/Outputs.tsx`、`app/(app)/upload-queue/page.tsx`、`app/ui/runtime/LogViewer.tsx` 等），日志里 `relay` 命中 0 次 |
| `npx tsc --noEmit` | exit 0（24s，零输出） |
| `npm run build` | exit 0，38 个静态页，含 `/relay` `/relay/setup` `/relay/manage` `/relay/settings` `/relay/analytics` `/relay/logs` |
| 6 个 `test -f out/*.html` | 全 OK |

**这不是我改坏的**：把基线 `2a23793` 用 `git archive` 导出到临时目录、软链同一份 `node_modules` 后跑 `npx eslint .`，得到 **完全相同的 154 problems (84 errors, 70 warnings)**；HEAD 与基线计数逐位一致。根因在已提交的锁文件里：`eslint-plugin-react-hooks@7.1.1`（`package-lock.json:5079`，随上游 `ba5e9aa` 引入）与 `eslint-config-next 16.3.5` 一起启用了 `react-hooks/set-state-in-effect`、`react-hooks/refs` 等新规则，把既有代码判成 error。

我自己的白名单文件是干净的：`npx eslint 'app/(app)/layout.tsx' app/lib/relay*.ts app/ui/relay 'app/(app)/relay'` → **0 errors**，唯一 1 条 warning 是 `layout.tsx:450` 既有的 `window.location.assign`。修 84 条要动白名单外文件或改 eslint 配置/锁文件，两条都被任务书禁止，所以我没有动。

**另外一处白名单与仓库规则冲突**：`.gitignore:57` 的 `logs/` 规则会忽略 `app/(app)/relay/logs/page.tsx`（只放行了 `app/(app)/runtime/logs/`）。我用 `git add -f` 强制入库，文件已在提交里；要在 `.gitignore` 补 `!/app/(app)/relay/logs/`，需要另派给能改 `.gitignore` 的单元。

## 4. 需要你决定的事

1. **冻结命令怎么处理**：是（a）另开一个修基线 lint 的单元后再复核本分支，还是（b）把验收标准改成「白名单内 0 errors + tsc/build/6 页通过」，还是（c）确认基线 lint 本来就红、本单元按「零新增 findings」放行。
2. **`.gitignore` 的 `logs/`**：是否派给后续单元补 `!/app/(app)/relay/logs/`（现在靠 `-f` 入库可用，但 `git add -A` 不会再收新文件）。
3. **未核项确认**：SSE 真连、各端点真实响应体、页面在浏览器里的渲染，都未联调（本机没有跑起来的转播后端）；类型只对着 Rust 源码逐字核过，没有跑过真实请求。

## 5. 给 P3-02~P3-05 的共享导入速查

```ts
// 类型与请求：app/lib/relay.ts
import {
  relayHealth, relayDepsStatus, relayLogs, relayChannels, relayAreas,
  relayBannedKeywords, relayStorageStatus, relaySetupStatus,
  relayVersion, relayStatus, relayNetworkStatus,
  relayGetConfig, relayUpdateConfig, relayUpdatePriorityChannel,
  relayReleasePriorityWarning, relayStartStream, relayStopStream, relayRestartStream,
  relaySendDanmaku, relayUpdateCover, relayUpdateArea, relayUpdateTitle,
  relayUpdateChannel, relayResolveYoutubeChannel, relayAreaCatalog,
  relayUpdateBannedKeywords, relaySaveSetupConfig, relayPreviewSetupFavorites,
  relaySetupQrCode, relaySetupPollLogin, relaySetupBiliRoom,
  relayToggleYoutubeMonitor, relayToggleTwitchMonitor, relayToggleNiconicoMonitor,
  relaySwitchStream, relayHolodexStreams, relayHolodexAuthStatus, relayYoutubeKeys,
  relayRefreshYoutube, relayRefreshTwitch, relayRefreshNiconico, relayRefreshPriorityChannel,
  relayNiconicoSessionStatus, relayCheckNiconicoSession,
  relayGetCrop, relayCaptureCropFrame, relayUpdateCrop,
  relayGetFfmpegCache, relayUpdateFfmpegCache,
  relayYoutubeCookieStatus, relayImportYoutubeCookies, relayClearYoutubeCookies,
  relayGetPlayerFilter, relaySavePlayerFilter, relayStorageBackup, relayStorageRestore,
  relayManageAreas, relayAddArea, relayUpdateAreaManage, relayDeleteArea,
  relayManageChannels, relayAddChannel, relayUpdateChannelManage, relayDeleteChannel,
  relayHistoryQueryString, relayHistoryStatus, relayHistorySummary,
  relayHistorySessions, relayHistoryEvents, relayHistoryStats, relayHistoryClean,
  RelayApiError, isRelayApiError,
} from '@/app/lib/relay'

// 事件流：app/lib/relay-events.ts
import { useRelayEvents, RELAY_EVENT_KINDS, RELAY_EVENT_LABELS } from '@/app/lib/relay-events'
import type { RelayEvent, RelayEventKind, RelayConnectionState } from '@/app/lib/relay-events'

// 格式化与安全阀：app/lib/relay-format.ts
import {
  formatUnixSec, formatIsoDateTime, formatDurationSec, formatBytes,
  isMaskedOrBlank, relaySecretPatch, describeHttpStatus,
  fileToBase64, base64ToBytes, RELAY_MAX_RESTORE_BYTES, RELAY_MASK_CHAR,
} from '@/app/lib/relay-format'

// 组件与样式
import PermissionGate from '@/app/ui/relay/PermissionGate'
import RelayError, { RelayEmptyState, relayErrorMessage } from '@/app/ui/relay/RelayError'
import MaskedSecretInput from '@/app/ui/relay/MaskedSecretInput'
import AreaCatalogPicker, {
  loadRelayAreaGroups, RELAY_AREA_GROUPS_KEY,
} from '@/app/ui/relay/AreaCatalogPicker'
import type { RelayAreaGroup } from '@/app/ui/relay/AreaCatalogPicker'
import styles from '@/app/ui/relay/relay.module.scss'   // .content .card .grid .split .statGrid
```

复用要点：
- **信封必须按 `success` 判**：`/status`、`/holodex/streams` 失败也回 HTTP 200。函数已在内部抛 `RelayApiError`，页面只接 `isRelayApiError`。
- **ETag 端点**返回 `{ notModified, etag, data }`，`notModified` 为真时保留旧数据；304 不会经过 `handleResponse`，401/403 仍走 `api-streamer` 的统一处理。413 会变成 `code: 'too_large'`。
- **409 文案**已内置（`配置已被其他操作修改，请重新加载后再保存`）；改配置请把读模型的 `secret_revision` 放进 `expected_secret_revision`，被编辑键的旧值放进 `expected`。
- **密钥留空语义**：`relaySecretPatch(input, configured)` 给出 `{ secret }` 或 `{ keep: true }`；`MaskedSecretInput` 已接好这套语义与 `clear_*` 勾选。
- **样式只用 `relay.module.scss`**，颜色全走 `--semi-color-*`，640px 以下自动单列；`PageHeader` 继续用 `app/(app)/components/PageHeader`。
- **静态导出**：不要加 `[id]` 目录，路由参数一律走查询串，否则 `spa.rs` 的 `path + ".html"` 找不到文件。
