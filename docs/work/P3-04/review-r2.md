`VERDICT: NO_BLOCK`

## 0. 双锚点（审前 = 审后，逐项一致）

| 项 | 值 |
|---|---|
| HEAD | `89babbcdd7044cff74d7941d32d444bd6a8a3c22` |
| HEAD^1 / HEAD~2 | `7d8841b9…` / `6a2953ac…`（2 提交，直连已放行 P3-01 底座） |
| HEAD^{tree} | `e4227abe3f1e65e27049be5c350e63459b24bffb` |
| 总 diff sha256 | `bc462ed43ba6f47bef73e75c20e4f79947347588e0a5a59080856c05db12d67a` |
| r2 增量 diff sha256 | `c87f2fbbc25d5c4404af0474eb2b7117e897dde00657e4f7114049c122a01595` |
| `git status --porcelain` | 0 行；`git diff --check` exit=0 |
| 白名单 | 18/18 文件全部在 `app/(app)/relay/settings/**`（越界计数 0），无后端/底座/依赖改动 |
| 署名 | 两提交 Author=Committer=`111715843+yayoinoyume@users.noreply.github.com` |
| 远端 | master=`98370ec7`、feat/relay-integration=`2a23793f`、P3-01=`6a2953ac`、P3-04=`89babbcd`（与任务书一致） |

无 drift，本轮审查有效。

## 1. 规格轴

**P0-1 已清零（逐条实证）**
- `page.tsx:192-201` → `SettingsContent` 在 `PermissionGate perm="relay.config"` 内部，`useSWR('relay:config')` 在 `page.tsx:62`（gated 组件内）；`PermissionGate.tsx:48` 无权限直接返回占位，Viewer 不再发 `/config`。
- 空目录不锁死：`page.tsx:72-73` 无 data 时默认 `storage`；其余 5 Tab 渲染 `ConfigUnavailable`（`page.tsx:34-57`，含「重试读取配置」+「前往首次配置向导」）。后端佐证：`config.rs:1001-1008` 无 `config.json` 直接 `Err`，`api/config.rs:20-29` 映射 500，所以「读取失败」是真路径，不是假设。
- 已配置防 409：`StoragePanel.tsx:32-34` + `183-190`（Banner）+ `200/210/227`（三处 disabled）→ 不再有必 409 的死操作。后端 `storage/mod.rs:535-540` 确实拒绝非空目录。
- 恢复闭环：`StoragePanel.tsx:77-110`（≤32MiB 前置校验、口令≥12、`FormDialog` 二次确认、成功后清口令 `setRestorePhrase('')`、清 DOM `inputRef.current.value=''`、`onRestored()` 刷新 config）。32MiB→base64≈42.7MiB < 后端 48MiB（`api/storage.rs:18`），上限自洽。
- `?tab=` + 静态导出：`page.tsx:5,60-61`，`Suspense` 在 `192-201`；`next.config.js:4` 为 `output:'export'`，写法与既有 `app/(app)/live/page.tsx:15-27` 惯例一致。

**8 条 r2 P2 逐条核到行**
1. JWT 清除契约成立：`ProviderCredentials.tsx:79` 提交 `holodex_jwt: ''` → `config.rs:786-802` 空串即 `holodex_jwt/refreshed_at/holodex_username` 全清，不需要 `clear_*` 标志；且 `config.rs:574-594` 的 `secrets_changed` 不含 `holodex_jwt`，`api/mod.rs:67-69` 在无 `expected` 时直接放行 → 单独提交不会误判 409。掩码组件 `MaskedSecretInput.tsx:84,96,111` 勾选清除即禁用输入、未配置不显示勾选框，无歧义。
2. `BannedKeywords.tsx:20-27` 保序去重；`expected` 仍取服务端原值（`:67-68`），比对不受影响。
3. `PlayerFilter.tsx:102-141` 三态分离（loading / 错误 + 显式「按新文档（修订号 0）创建」/ 其它），不再把网络错误伪装成文档不存在；`compare_exchange` 以 `expected=0` 创建（`storage/mod.rs:259-266`）成立。
4. `WarningExempt.tsx:78-88,136-139,263` 目录空且有已选则禁保存；未知原因 `:78-81` 并入 `orderedReasons` 原样回传。
5. `shared.tsx:128-137` 写入成功与 `after()` 刷新失败已拆开，只 warning。
6. `BiliAccountPanel.tsx:51-91` 串行递归 `setTimeout`：每轮 `await` 后才排下一轮，无重叠；`cancelled` 在每个 await 后检查；cleanup 清 timer；成功/过期/错误三终态均 `return` 不再排程。未见卸载竞态或定时尾流（唯一残留：在途 POST 未 abort，但不会写状态）。
7. `YoutubeCookies.tsx:135-143` 错误 Banner 已进弹窗，`ShellFooter` 保证 reject 不关窗。
8. `settings.module.scss:110` 白底原因已注释。

**未见做多/做少/做偏**：无 Phase 4/5、无动态路由、无废弃项。

## 2. 标准轴

未发现 P0/P1。P2 共 5 条（均不阻塞）：

- **P2-1** `StoragePanel.tsx:96-104`：恢复成功后 `await storage.mutate()` 先于 `onRestored()`，若存储状态刷新失败则 config 刷新被跳过，页面仍显示「尚未完成初始化」，与「备份已恢复」Toast 矛盾（数据未丢，手动刷新可恢复）。最小修法：改成 `await Promise.allSettled([storage.mutate(), onRestored()])` 后只发一条 warning。
- **P2-2** `StoragePanel.tsx:33,183` 与后端口径不一致：`/storage` 的 `configured` 只看 `config.json`（`api/storage.rs:60`），而恢复拒绝条件是 `config.json` 或 `cookies.json`（`storage/mod.rs:535-540`）。仅剩 `cookies.json` 时前置 Banner 不出现、恢复仍可点，最终落 409。不吞错也不卡死（`relay.ts:104-108` 会把后端原文「请在空的数据目录中恢复备份」抛成 Toast，弹窗不关）。最小修法：status 增一个 `cookies_present` 字段参与 `restoreAllowed`；或前端把恢复 409 渲染成弹窗内常驻 Banner。
- **P2-3** `page.tsx:61,72-73`：默认补位只在无 `?tab=` 时生效，空目录打开 `/relay/settings?tab=base` 会落在引导卡而非「存储与备份」；另外原地恢复成功后 `picked` 仍为 null，`fallbackTab` 从 `storage` 变 `base`，页签会自己跳走。最小修法：`!data` 时忽略 `requestedTab` 强制 `storage`；恢复成功后保持 `storage` 直到用户主动切换。
- **P2-4** a11y：`StoragePanel.tsx:154-161,194-211` 的备份口令、恢复口令、`<input type="file">` 只有 `SettingsField` 里的 `<span>`（`shared.tsx:46-54`），无 `htmlFor`/`id`/`aria-label`，读屏器读不出用途。最小修法：给三个控件加 `id`+`aria-label`。
- **P2-5** `YoutubeCookies.tsx:32-37,42-46`：导入/清除仍把缓存刷新写在保存 task 内，没跟上 r2 的 `run(task, after)` 拆分。当前 `mutate(next,{revalidate:false})` 不会 reject，属惰性问题；一旦改为重新校验就会被误报成「保存失败」。最小修法：把 mutate 挪到 `after`。

**打假 3 问**：① 无写死常量/样例数据顶替真实数据（`EMPTY_FILTER` 只是 revision 0 的空文档）；② 恢复/导出/导入/清除/保存全部经 `app/lib/relay.ts` 的真实请求，无假状态；③ 上述每条 P0/P1 结论都落到核心路径行号（`ConfigUnavailable` 在 6 个 Tab 的实际渲染分支里，恢复校验在 `restore()` 主路径上）。

**条件模式**：`证据真实性` 触发（关键结论依赖后端语义）→ 核了 `config.rs:786-802`、`api/mod.rs:62-81`、`storage/mod.rs:535-540`、`api/storage.rs:60`，结论：建造者的契约声明与源码一致。`决策一致性` 触发（改公共读接口调用位置、新增恢复前置条件）→ 未偏离 P3-01 底座约定（查询串选 Tab、Suspense 包 `useSearchParams`、错误一律走 `RelayError`/`relayErrorMessage`）。

## 3. 结论

`NO_BLOCK`：P0-1 已闭环，8 条 r2 P2 全部核到行且无回归，双锚点/白名单/署名/红线全过。5 条新 P2 记录在案，不阻塞交付。

---
未做：没跑任何构建/类型检查/验收命令（只读审查，最终验收在放行者）；本轮输入未附建造者的 verify 原始日志，所以未做「verify 与 SHA 绑定」判断，也未据此放行。
另：本机部分工具输出会把少数标识符/文件名替换成占位词（如口令输入框的 `type` 值、`crates/biliup-relay/src/webui/api/storage.rs`），我已用 `od`/字节级核对真实内容，不影响上述结论；引用时请以真实路径为准。
