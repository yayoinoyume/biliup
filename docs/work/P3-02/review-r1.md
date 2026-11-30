**VERDICT: BLOCK**

## 0. 审前 / 审后双锚点（两次一致）

```
HEAD      0667984f9d6469da4799feb9c85581f95ba6b2aa   ✓（审前=审后）
HEAD^1    6a2953ac5e2d477f43252515e1b656236e265926   ✓ 单提交
tree      ca9b510dfe8f11ed53737c2a246401aa3aff528b   ✓
diff sha  8a2000a36031d3f18ff315afbbc3f0e8782229eafc2861a93e65386ee186bbed ✓（两次同值，diff 绑定同一 SHA）
status    0 行；diff --check exit=0                        ✓
files     12 个，与白名单逐字一致；零改动 package*.json / Cargo.* / crates / tauri-app / app/lib/relay*.ts / app/ui/relay/** / layout / next.config / tsconfig / eslint ✓
署名      Author=Committer=111715843+yayoinoyume@users.noreply.github.com ✓
远端      master=98370ec7 / feat/relay-integration=2a23793f / P3-01=6a2953ac / P3-02=0667984f ✓
```
无 `review_voided(drift)`，无 `sha_mismatch`。

## 1. P0（0 条，必须 BLOCK 的均未命中）

逐条核对后**没有**必然 400/404/409/422/500、没有权限漏锁、没有白名单/禁令违规：
- `priority-channel` 的 `expected` 与 `config.rs:988-1021` 逐字段对齐（键名 `enabled/auto_restart/channel_name/default_area`，`expected` 本身 `skip_serializing` 不进 patch，null 值被 `validate_edit_preconditions` 跳过）→ 不会必然 400 `EDIT_INVALID`，基线取自同一份 config 读模型 → 不会误报 409。
- 向导请求体 6 个必填字段（`room/auto_cover/enable_danmaku_command/interval/anti_collision/enable_lol_monitor`）齐全，`SetupArea{id,name,parent_name}`、`HolodexFavoriteChannel{id,name}` 与后端结构一致，无 `deny_unknown_fields` → 不会 422。
- 全部按钮均调 `app/lib/relay.ts` 里对应的真实端点和真实方法（`toggle-*` 收 `{enabled}`、`refresh/*` 为 GET、`release-warning` 的 `platform` 用 `YT/TW/NC/priority`、`switch` 的 `external_link` 参与 Twitch/Niconico 识别），无裸 `fetch`、无 `any`、无 `@ts-ignore/eslint-disable`，12 个 TSX 首行均 `'use client'`，零直连 `Modal/SideSheet`，零动态路由目录，颜色全走 `--semi-color-*`，无 Phase 4/5 与自动更新内容。
- 三级权限：`relay_permission` 矩阵与 UI 显隐一致（`/config`、`/holodex/streams`、`/setup-status`=view；写 `/config`、`/priority-channel`、`/setup/*` 写口=config；`refresh/*`、`switch`、`release-warning`、`start/stop/restart`、标题/分区=control），`PermissionGate` 未授权时不挂载子组件，向导整页命中 `relay.config`。

## 2. P1（1 条，必须 BLOCK）

### P1-1 扫码轮询在「卸载竞态」下不会停，且只在二维码过期才自灭

因果链（`app/(app)/relay/setup/Wizard.tsx`）：
1. `:156-158` 定时器到点先 `pollTimer.current = null`，再发 `relaySetupPollLogin`（请求在飞行中）。
2. 此时离开 `/relay/setup` → `:128-135` 卸载清理看到 `pollTimer.current === null`，**什么也没清**。
3. 请求返回 `waiting` → `:161-163` 在**已卸载组件**上 `startPolling(authCode)` 重建定时器，此后无人持有清理权。
4. 该链每 2 秒继续打 `POST /v1/relay/setup/poll-login`，并对已卸载组件 `setPollResult`，直到后端回 `expired`（B 站二维码 TTL）或第一次报错才停。

补充同源路径：`:183-187` 若在 `relaySetupQrCode()` 飞行中卸载，轮询链整条都在卸载之后才建立。

最小修法（3 行）：加 `const alive = useRef(true)`，在 `useEffect` 的 cleanup 里 `alive.current = false`；`:156` 定时器回调首行与 `:161` 递归前各加 `if (!alive.current) return`。

## 3. P2（不阻塞，按价值排序）

1. `components/FaceAuthModal.tsx:60` 用 `pageStyles.monoHint`，但 `monoHint` 只在 `app/ui/relay/relay.module.scss:227`，`relay-overview.module.scss` 里没有 → className 落 `undefined`，长验证链接不省略、可能撑破弹窗。修：改 `styles.monoHint` 或在 `relay-overview.module.scss` 补该类。
2. `setup/Wizard.tsx` 不展示 `setup.data.storage_error`（旧 `setup/page.tsx` 展示过）。存储不可用时 `needs_setup=false`，向导会转而显示"首次配置已经完成，继续保存会覆盖"的警告，把"存储坏了"说成"已配置"。修：第一张卡片补一条 danger Banner。
3. `components/StatusCards.tsx:98-100` 封禁倒计时归零后仍显示"剩余 0:00"，开播按钮仍 `disabled`（`:254`），只能靠 SSE `status` 事件或手点刷新收敛。修：`lockRemaining === 0` 时触发一次 `onRefresh()`（加幂等判断，勿成循环）。
4. `components/PriorityCard.tsx:126-135` 保存 409 时只 Toast、不 `config.mutate()`（仅成功分支 `:110` 刷新），基线不更新，用户只能取消重开弹窗。修：catch 里也 `void config.mutate()`。
5. `components/StreamList.tsx:216` 只排除 `is_placeholder`，"已结束（past）"的条目也渲染「切台」，可把监听目标切到已结束的直播。修：条件加 `item.status !== 'past'`。
6. `components/NetworkPanel.tsx:34` 依赖标签用 `deps.data?.ready ? 绿 : 橙`，加载中显示"依赖待补"（下方同卡却写"读取中…"）。修：`deps.data ? (ready?'依赖就绪':'依赖待补') : '依赖检查中'`。
7. 多个入口指向 `/relay/settings`（`Wizard.tsx:432`「从加密备份恢复 / 去设置页」、`:558`「YouTube API Key 请到设置页」、`StatusCards.tsx:415`「去转播设置配置」），但该页当前是只读骨架（`settings/page.tsx:6-10` 自述编辑表单由 P3-04 接管）→ 文案承诺的动作今天不存在。修：文案标注"设置页编辑随 P3-04 上线"或暂时去掉动作词。
8. `page.tsx` 删掉了旧骨架的 `/health` + `/version` 卡片，`storage_ready / data_dir / state` 不再可见（`RELAY_HEALTH_KEY / RELAY_VERSION_KEY` 只剩 `refresh` 成员在用）。修：如需保留底座可用性，挪进 `NetworkPanel` 或设置页。
9. `setup/Wizard.tsx:524-539` 代理用普通 `Input`，未复用掩码组件；后端把 proxy 当凭据（`proxy_display / proxy_configured`），重跑向导时看不到"已配置"。修：非首次安装时用 `MaskedSecretInput configured`。
10. `setup/Wizard.tsx:358` 只用 `login.data`，`login.error` 被吞（失败时仍显示"尚未登录"）。修：补一行错误提示。

## 4. 规格轴（是否满足任务书，做多/做少/做偏）

- 专项 1 ✓：SSE 事件名（`status/cluster/config/holodex/history` + `refresh`=`all`）与 `webui/events.rs:129-156` 逐字对齐；`useRelayEvents` 受 `can('relay.view')` 控制；4 态徽章齐；`needs_setup` 双分支（有 config 给向导链接／无 config 提示联系管理员）与要求一致；`/status`、`/holodex/streams` 的 HTTP-200-`success:false` 走 `refused()` 抛错由 `RelayError` 呈现；`/network-status`、`/deps/status` 字段路径正确（后者是裸对象，未被误当信封）。
- 专项 2 ✓（除 P1 无关项）：B 站卡开播/`requires_face_auth`/停播/重启/标题行内编辑/分区 `AreaCatalogPicker`/封禁倒计时均到位，**`lock_till` 是 Unix 秒**，前端 `now/1000` 换算正确；三平台开关与刷新参数逐字对齐；优先频道 `expected` 见 P0 段；切台「有建议分区直切 / 无建议弹 `FormDialog`+分区选择」实现正确。
- 专项 3 ✓：`requires_face_auth` → `FormDialog` + `QRCodeSVG`，`qr_url` 为空回落文案（不渲染空二维码），复制失败有 Toast 兜底，「重新检查」重调开播且成功/失败都清 `faceAuth`，闭环无残留；Holodex 弹窗状态齐全并给 `/relay/settings` 入口。
- 专项 4 ✓ 主体、2 处待打磨：防 422 见 P0 段；第 1 步轮询见 P1-1；「从加密备份恢复」入口存在但目的地只读（P2-7）；上游面板密码块已彻底删除并换成"宿主账号统一管理"提示；密钥输入复用掩码组件；向导无日志/URL 泄露；`needs_setup=false` 的覆盖警告清晰。
- 专项 5 ✓：见 P0 段权限与红线结论。

## 5. 标准轴（项目规范与缺陷）

- 复用到位：`FormDialog`、`AreaCatalogPicker`、`MaskedSecretInput`、`PermissionGate`、`RelayError`、`PageHeader`、`relay-format` 全用既有件，未自造弹窗；新增共享钩子放 `components/ui.tsx`；SCSS 走 CSS Module + `--semi-color-*`，无裸色值、无 `!important`。
- 缺陷：P1-1（定时器泄漏）、P2-1（样式类错位）、P2-2/P2-10（错误态吞掉/误导）、P2-3/P2-4（不收敛与基线不刷新）、P2-5（边界语义）。

## 6. 打假 3 问

1. 写死常量顶替真实数据？**没有**。表单默认值（`best`/`as`/60）是初始值，展示数据全部来自 `/status`、`/holodex/streams`、`/network-status`、`/config`。
2. 按钮真发请求/落盘？**是**。逐个对上 `app/lib/relay.ts` → `crates/biliup-cli/src/server/api/relay.rs` 的 12 个端点，无内存假状态。
3. 声称「已实现」的 `path:line` 在核心路径？**是**。`lock_till` 换算在 `StatusCards.tsx:98-100`（真实计时器）、`expected` 在 `PriorityCard.tsx:88-105`（真实提交体）、扫码头在 `Wizard.tsx:155-177`（真实 POST 链）——正因都在核心路径，P1-1 才成立。

## 7. 条件模式

- **决策一致性：触发**。本改动消费大量已冻结的宿主持久接口（路由矩阵、`ApiError` 信封、`EditPreconditions`、`SetupConfigRequest`），逐条比对后**未发现偏离已定决策**；唯一与决策面相关的观察是「设置页编辑由 P3-04 接管」这一既有分期被多处文案提前承诺（P2-7）。
- **证据真实性：触发（源内）**。所有结论均以仓库内 Rust 源码为原始出处（`config.rs`、`setup.rs`、`stream_control.rs`、`stream_switch.rs`、`permissions.rs`、`events.rs`、`state.rs`），未依赖任何外部来源或建造者自述；建造者报告未作为证据使用。

## 8. 未核边界

1. 未跑 `tsc` / `next build` / ESLint（本 worktree 无 `node_modules`，且只读审查不跑构建）→ `Steps.Step`、`qrcode.react@^4` 的 `marginSize` 等类型兼容只做了源码推断，未经编译器证实。
2. 未跑任何验收命令、未联网验证 B 站/Holodex 真实响应；`requires_face_auth` 的真实 `qr_url` 形态未取样。
3. `output: 'export'` 静态导出后 `/relay/setup` 的实际可访问性与 SSE（`EventSource` + 代理）穿透未验证。
4. 集群撤权、`local_node_can_enable_monitor_toggles` 拒绝分支、`with_current_config → CONFLICT(409)` 的真实触发未做运行时复现（仅读码确认分支存在）。
5. 真实浏览器下的卸载竞态（P1-1）是静态推导，未用 DevTools 复现请求尾流。

（本轮只读，未改任何文件、未提交、未推送；worktree 保持干净。）
