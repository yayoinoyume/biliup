## 施工报告：P3-04 r2（修复 r1 P0-1 + 8 条高价值 P2）

**状态：完成。** 在 `task/phase3/P3-04` 上追加修复提交 `89babbc`，已正常推送（fast-forward，无 `--force`、无 rebase/amend），工作树干净，冻结验收 `exit=0`。

### 1. Git 事实

| 项 | 值 |
|---|---|
| 分支 | `task/phase3/P3-04` |
| 新 `HEAD` | `89babbcdd7044cff74d7941d32d444bd6a8a3c22` |
| `HEAD^1` | `7d8841b9cbbc5723dcd7710d5abe91ff7d503891` ✅ |
| `HEAD^{tree}` | `e4227abe3f1e65e27049be5c350e63459b24bffb` |
| 总 diff 指纹（`6a2953a..HEAD`，myers） | `bc462ed43ba6f47bef73e75c20e4f79947347588e0a5a59080856c05db12d67a` |
| r2 增量指纹（`7d8841b..HEAD`，myers） | `c87f2fbbc25d5c4404af0474eb2b7117e897dde00657e4f7114049c122a01595` |
| r2 规模 | 16 files changed, 423 insertions(+), 253 deletions(-) |
| `git status --porcelain` | 0 行 |
| `git diff --check 6a2953a..HEAD` | exit 0 |
| 白名单 | `git diff --name-only` 18 个文件，100% 在 `app/(app)/relay/settings/**` |
| 署名 | Author/Committer 均 `YAYOI27 <111715843+yayoinoyume@users.noreply.github.com>` |

### 2. 逐条修复对照

**P0-1：解密 `relayGetConfig` 依赖 + 空目录恢复闭环**

| 修复 | 位置 |
|---|---|
| `useSWR` 移入 `PermissionGate` 内部的 `SettingsContent`（P2-14 一并解决） | `page.tsx:59`（`SettingsContent`）、`page.tsx:193-201`（Gate + Suspense） |
| `?tab=` 查询串支持，`useSearchParams` 包在 `Suspense` 内 | `page.tsx:5,60,193` |
| 配置缺失/读取失败时不再锁死整页：默认 `storage` Tab，其余 Tab 显示「尚未完成初始化」+ 重试 + 「前往首次配置向导」 | `page.tsx:72-73`（fallback）、`page.tsx:34-56`（`ConfigUnavailable`）、`page.tsx:101/115/129/144/159` |
| 存储 Tab 始终渲染，恢复后 `onRestored` 刷新 config | `page.tsx:181-187`、`StoragePanel.tsx:95-102` |
| `configured === true`：禁用上传/口令/提交，展示「当前实例已存在配置…」Banner | `StoragePanel.tsx:34`（`restoreAllowed`）、`StoragePanel.tsx:183-191`（Banner）、`:200/:210/:227`（disabled 三处） |
| `configured === false`：完整恢复（≤32MiB、口令 ≥12、`FormDialog` 二次确认、成功清空口令并重置 file input DOM value、刷新 storage + config） | `StoragePanel.tsx:24`（ref）、`:63-76`（取文件）、`:78-105`（恢复与复位）、`:195`（ref 绑定） |

**P2 逐条**

| # | 修复 | 位置 |
|---|---|---|
| 1 | Holodex JWT 清除能力：接入 `clearRequested/onClearChange`，清除时提交 `holodex_jwt: ""` | `ProviderCredentials.tsx:29,56,79,154` |
| 2 | 关键词保存前保序去重 | `BannedKeywords.tsx:21`（`[...new Set(...)]`） |
| 3 | PlayerFilter 加载中不渲染表单；GET 失败显示错误 + 显式「按新文档（修订号 0）创建」 | `PlayerFilter.tsx:88,105,113,117,126-129` |
| 4 | 目录为空且已选非空时禁止保存并提示；未知违规原因原样回传 | `WarningExempt.tsx:87-88,136-139,203-211,263`、`:78-81`（unknown 保留） |
| 5 | 保存与刷新拆开：刷新失败只 warning Toast | `shared.tsx:121-135`（`after` 参数） |
| 6 | `setInterval(async)` → 串行递归 `setTimeout` + 取消守卫；文案去内部标识 | `BiliAccountPanel.tsx:52-92`、`:161` |
| 7 | 清除弹窗内展示 409/错误 Banner | `YoutubeCookies.tsx:135-142`、`:53` |
| 8 | 二维码纯白底注释 | `settings.module.scss:110` |

### 3. 冻结验收

```
wc -c accept.txt   → 310
sha256sum          → 78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d ✅
```

原命令（外层 `timeout 300`）：**exit=0，25.530s**（`real 0m25.530s`）。分项：`npm run build` 成功；`tsc --noEmit` 0 error；`eslint --max-warnings=0` 0 error / 0 warning；6 个 HTML 非空：

```
37405 out/relay/settings.html
36848 out/relay/manage.html
36801 out/relay/setup.html
36844 out/relay/logs.html
36296 out/relay.html
36853 out/relay/analytics.html
```

### 4. 远程核对

推送：`7d8841b..89babbc  HEAD -> task/phase3/P3-04`（`push_exit=0`）

`git ls-remote --heads origin master feat/relay-integration task/phase3/P3-01 task/phase3/P3-04`：

```
2a23793f3ea6d7121e8c6f007addc471f810fa3f  refs/heads/feat/relay-integration
98370ec7cdfbc12003f945f3d529b3e173b1f9e2  refs/heads/master
6a2953ac5e2d477f43252515e1b656236e265926  refs/heads/task/phase3/P3-01
89babbcdd7044cff74d7941d32d444bd6a8a3c22  refs/heads/task/phase3/P3-04
```

master / feat/relay-integration / P3-01 未变。

### 5. 未覆盖边界与风险

1. **仍未连真实后端**：空目录 `relayGetConfig` 返回 500、`storage.configured` 的 true/false 分支、恢复成功后的 `config.mutate` 均为静态对照 Rust 源码，无 E2E。
2. **后端恢复闸门按 `config.json` 与 `cookies.json` 双文件判空**，而前端 `restoreAllowed` 只依据 `status.configured`（仅看 `config.json`）。极端情况：只有 `cookies.json` 存在时前端会开放恢复，后端仍返回 409 —— 此时弹窗/Toast 会显示后端中文错误，不会静默失败。若要求前端也精确到双文件，需要 `relaySetupStatus` 的 `missing_files` 参与判断（当前未接入）。
3. **未知违规原因原样回传**：后端 `validated_exempt_reasons` 会拒绝未知 id，因此含未知原因的配置保存会得到明确 400 文案而非静默丢数据（按审查要求保留）。
4. 二维码渲染、扫码轮询、备份下载/恢复仍无真实环境验证。

### 6. 待你裁决

1. 是否接受上述第 5.2 条的双文件闸门差异（前端按 `configured`、后端按双文件），或要求前端再接 `missing_files` 做更严格的前置提示。
2. r1 P0-1 的验收标准是否需要一条「空数据目录实测」证据（需另一个干净数据目录/实例，超出本 worktree 权限）。
