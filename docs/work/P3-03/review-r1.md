VERDICT: BLOCK

结论：**P0 = 0，P1 = 1，P2 = 10**。按任务书「P0==0 且 P1==0 才 NO_BLOCK」，本轮 **BLOCK**。唯一 P1 是 HLS 时移缓存的草稿状态跨平台不重置，会把上一平台的值写到新平台。

## 问题清单

### P1-1（必须修，BLOCK 依据）HLS 草稿跨平台不重置，保存会写错平台

证据（我自己跑的）：

```text
$ rg -n 'useEffect|key=\{' 'app/(app)/relay/manage/'
app/(app)/relay/manage/CropPanel.tsx:137:          key={platform}     ← 只给 CropModal，不是 HlsCacheEditor
（HlsCacheEditor 全文无 useEffect / 无 key）
```

精确因果链：
- `HlsCacheEditor.tsx:27` `const [draft, setDraft] = useState<CacheDraft | null>(null)`
- `HlsCacheEditor.tsx:34` `const value = draft ?? server`
- `CropPanel.tsx:132` `<HlsCacheEditor platform={platform} />`，没有 `key`
- 平台切换只改 `platform` prop，React 不重挂组件，`draft` 原样保留
- `HlsCacheEditor.tsx:91` / `:105` 的 `setDraft` 写的是旧平台的开关/延迟

复现步骤：
1. 打开 `?tab=crop&platform=youtube`，把「启用」关掉（或改延迟为 5）。
2. 点 Twitch 平台按钮，地址栏变成 `?tab=crop&platform=twitch`。
3. 页面仍显示 YouTube 的草稿（关闭 / 5 秒），盖住了 Twitch 的服务端值。
4. 点「保存时移缓存」→ `relayUpdateFfmpegCache({ platform: 'twitch', enabled: false, latency_secs: 5 })`，Twitch 缓存被误关。

这正属于任务书点名的「切换平台竞态覆盖」类 P1。

最小修法：`CropPanel.tsx:132` 改成 `<HlsCacheEditor key={platform} platform={platform} />`；或在 HlsCacheEditor 内用 `useEffect` 监听 `platform`，变化时 `setDraft(null)`。加一条回归：切换平台后草稿必须等于新平台服务端值。

### P2（不阻塞，建议后续打磨）

1. **空名可落盘**：`ChannelsPanel.tsx:74` 只在提交时 `name.trim()`，`:119` 的 `required` 不拦纯空格；`AreasPanel.tsx:83` / `:138` 同样。后端 `manage.rs:254-261` 直接 `name: payload.name` 入库，没有非空校验。项目已有反例写法：`StreamerEditor.tsx:46` 提交前显式 `trim()` 判空。最小修法：validate 后补 `if (!values.name.trim()) { setError('name', …); return }`。
2. **HLS 延迟的边界处理**：`HlsCacheEditor.tsx:103-106` 对小数直接 `Math.round`（10.4 变 10），空值/非数字直接 `return`（保留旧值静默提交）；`:32` 加载前用 `LATENCY_MIN=1` 顶替，后端默认是 8（`config.rs:546`）；旧配置 `latency_secs=0` 时 `:35-36` 判非法且 `:102` 输入框禁用，用户必须先开开关再改。最小修法：校验原始输入并提示，加载中不要用假默认值，0 按 8 处理或允许直接修改。
3. **Viewer 仍渲染抓帧按钮**：`CropModal.tsx:290-299` 对 `!canCapture` 渲染了 `disabled` 的「抓取当前画面」；`:301-303` 的「选择本地静帧」对 Viewer/Operator 也始终可点。专项 4.3 字面要求「绝不渲染」。没有越权（按钮禁用 + 后端 `RelayControl`），但属规格偏差。最小修法：`canCapture ? <Button …/> : null`；本地静帧按 `canEdit` 隐藏或明确标为只读预览。
4. **YouTube 名称推断取最后一段路径**：`YoutubeResolver.tsx:13-23`，粘贴 `@handle/videos` 会把名称填成 `videos`，粘贴 `/channel/UC…` 会填成 UC ID（后端测试明确接受 `@handle/videos`，见 `youtube_channel.rs:104-105`）。最小修法：优先取 `@handle` 或 `/channel/<UC…>`；末段是 `videos/featured/streams/shorts/about` 时取上一段；UC ID 不填名称。
5. **本地静帧无大小/类型上限**：`CropModal.tsx:301-304` 只靠 `accept`，`:137-151` FileReader 直接读全文件。超大图（几十 MB）会卡住页面。最小修法：`pickFile` 里校验 `file.type.startsWith('image/')` 与大小上限（例如 10 MiB），超限给 Banner 提示。
6. **加载态会闪出假状态**：`HlsCacheEditor.tsx:30-36`、`CropPanel.tsx:98-100` 的标签、`CropModal.tsx:85-90` 的 `enabled` 在 SWR 加载完成前都用默认值；手快可在加载完成前按错误状态保存。最小修法：用 `isLoading` 渲染骨架/禁用保存，加载完成后再启用表单。
7. **频道编辑用 8 字段居中弹窗，违反项目容器规范**：`ChannelsPanel.tsx:92-144`；`app/ui/shell/sizes.ts:5-7` 明确「对象编辑用右侧抽屉」「居中弹窗不超过 5 个输入」。最小修法：改用 `FormSheet`，或在评审记录里作为例外说明。
8. **分区目录选择器状态不同步**：`AreasPanel.tsx:56-63` 的 `picked` 只在选目录时更新；用户手动改 ID 后 picker 仍显示旧分区。`applyCatalog` 还会直接覆盖已填名称。最小修法：picker 的 `value` 从表单当前 ID 派生，或在手动改 ID 时 `setPicked(null)`；名称只在空值时回填。
9. **保存成功标记不随编辑失效**：`CropModal.tsx:240-252` 保存后 `saved=true`，之后继续改开关/坐标仍显示「已保存，重启后生效」。最小修法：在 `updateRect` 和开关变更时 `setSaved(false)`。
10. **编辑频道会丢掉未知平台键**：`ChannelsPanel.tsx:62-76` 只重建 youtube/twitch/niconico 三个键，`manage.rs:285-297` 整体替换 `platforms`；若 channels.json 里已有其他键，会在编辑时被静默删除。最小修法：把原 `channel.platforms` 中的未知键合并进 payload，或在 UI 明确说明只支持三平台。

其他小项（同属 P2，不展开）：`CropModal.tsx:174-190` 的 `onPointerCancel` 复用 `endDrag`，取消时可能用 (0,0) 落一个矩形；`AreasPanel.tsx:201` 用关键词当 React key，重复关键词会告警；`ChannelsPanel` 以 name 作 rowKey，坏数据重名会告警；后端重复/未找到消息是英文（`manage.rs:252`、`:293`）；`page.tsx:45-52` 切回 crop 时平台会重置为 youtube；HLS 保存/解析没有显式 `if (busy) return` 的二次防抖（目前靠 Semi loading）。

## 规格轴

- **专项 1（频道/分区/解析）**：请求合同与后端对齐。`relay.ts:1614-1686` 的增删改查、`manage.rs:183-360` 的 `AddAreaRequest` / `AddChannelRequest`、`relay.rs:176-195` 的路由与方法一致；编辑态禁用频道名符合后端「按 name 查」的语义；`niconico_name` / `riot_puuid` 空串转 null 与后端 `nonempty_optional` 一致；删除按 id/name 匹配。`AreaCatalogPicker` 回填 ID/名称，不改关键词/别名。问题集中在 P2-1、P2-4、P2-8。
- **专项 2（裁剪）**：数据流与抓帧解包正确（`relay.ts:1453-1500`、`CropModal.tsx:100-151`）；按平台的 SWR key（`CropPanel.tsx:33`、`CropModal.tsx:76`）和 `CropModal key={platform}`（`CropPanel.tsx:137`）避免了裁剪配置的跨平台覆盖；`clampInt` / `clampRect` / `rectBetween` / `pointOf` 对 0 宽高、NaN、越界都有保护，`percent` 用 `Math.max(1,total)` 防除零；手动输入越界时保存前会由 `clampRect` 收口（`CropModal.tsx:222-229`），`enabled:false` 只发 platform+enabled、`enabled:true` 四个坐标都 ≥1，严格满足 `crop.rs:333-373` 的校验；重启按钮分别由 `CropPanel.tsx:119` 和 `CropModal.tsx:421` 按 `relay.control` 控制。未发现 P0/P1；P2 为加载态、本地静帧大小、取消拖拽。
- **专项 3（HLS）**：读/写合同对齐（`crop.rs:405-462`）；1..60 整数由 `HlsCacheEditor.tsx:35-36` + 保存前复查兜住；但 **P1-1 的跨平台草稿** 违反「切换平台时表单状态同步重置」，是本次唯一 P1。
- **专项 4（查询串/确认/权限）**：`page.tsx:36-52` 解析与 `router.replace`、`:66-82` 的 `Suspense` 符合项目既有 `nodes/page.tsx:150-157` 写法；非法/缺失回退默认值，无死循环；`ConfirmDialog.tsx:8-35` 使用 `FormDialog`，`ShellFooter.tsx:44-49` 的 busy 会禁用并防双击。权限矩阵与后端一致：读 `RelayView`、写 `RelayConfig`、抓帧/重启 `RelayControl`（`permissions.rs:479-533`；Admin 含全部权限 `:44`，Operator 含 `RelayControl` `:45-46`，Viewer 只有 `RelayView` `:54`）。前端逐按钮用 `can('relay.config')` / `can('relay.control')` 控制；Admin 的抓帧/重启也单独判 `relay.control`。唯一偏差是 P2-3 的「渲染但禁用」。
- **专项 5（架构红线）**：8 个 TSX 首行全部 `'use client'`；无 `Modal`/`SideSheet` 直接 import；无裸 `fetch`、无 `any`、无 `@ts-ignore`/`@ts-expect-error`/`eslint-disable`；无动态路由目录；无十六进制颜色，`manage.module.scss` 只用 `var(--semi-color-*)` + 项目已有 `color-mix` 写法。

## 标准轴

- 复用了项目既有组件与约定：`FormDialog`/`ShellFooter`、`PermissionGate`、`useMe`、`AreaCatalogPicker`、`RelayError`、`relay.module.scss`；没有另造一套。
- 错误处理总体清晰：加载失败有 `RelayError`/Banner，增删改保存有 Toast，SWR key 与 mutate 基本正确；缺口是空名校验（P2-1）、加载态（P2-6）。
- 边界：裁剪坐标收口较好；HLS 延迟限制有效；本地静帧大小无上限（P2-5）。
- 并发：裁剪配置按平台隔离；**HLS 草稿是唯一跨平台泄漏（P1-1）**；保存双击由 `ShellFooter` 的 busy 兜住。
- 安全：无 XSS 入口（数据 URL 无引号注入面，React 转义文本）；权限由后端强制；无凭据读取/写入。
- 性能：大图 data URL 直接放 CSS background，且无大小上限；列表无分页，超大名单会一次性渲染（P2 级）。
- **打假 3 问**：① 真实路径没有样例数据顶替，`PLATFORM_LABELS`/`EMPTY_RECT` 只是 UI 常量；唯一可疑的是 HLS 加载前的 1 秒默认值（P2-6）。② 所有按钮都走真实 fetcher：`relayAddArea`/`relayUpdateAreaManage`/`relayDeleteArea`/`relayAddChannel`/`relayUpdateChannelManage`/`relayDeleteChannel`/`relayGetCrop`/`relayCaptureCropFrame`/`relayUpdateCrop`/`relayGetFfmpegCache`/`relayUpdateFfmpegCache`/`relayRestartStream`/`relayResolveYoutubeChannel`，没有只改内存假状态。③ 报告声称的入口都在核心路径：上述函数是页面实际调用的函数，`path:line` 均在已挂载的 TabPane 子组件里。

## 双锚点、白名单与签名

审前/审后各跑一次，结果完全一致（无 drift，未触发 `review_voided`）：

```text
HEAD                         588a752c66c36026225e6c7204d8c8f98a5172db
HEAD^1                       6a2953ac5e2d477f43252515e1b656236e265926
HEAD^{tree}                  f7b076358cb0f4624460c9032a23ab8e552b83d6
6a2953a..588a752 myers diff  sha256 b4983546e65d35cddfad55f4e9963454bb9c6ea43591de281d5a3030da0d1578
git status --porcelain       0 行
git diff --check             exit=0
rev-list --count              1（单提交，直连 P3-01）
Author/Committer             both 111715843+yayoinoyume@users.noreply.github.com
```

远端头一致：

```text
master                 98370ec7cdfbc12003f945f3d529b3e173b1f9e2
feat/relay-integration 2a23793f3ea6d7121e8c6f007addc471f810fa3f
task/phase3/P3-01      6a2953ac5e2d477f43252515e1b656236e265926
task/phase3/P3-03      588a752c66c36026225e6c7204d8c8f98a5172db
```

差异文件恰好 10 个，100% 在 `app/(app)/relay/manage/**`：

```text
page.tsx  ChannelsPanel.tsx  AreasPanel.tsx  CropPanel.tsx  CropModal.tsx
HlsCacheEditor.tsx  YoutubeResolver.tsx  ConfirmDialog.tsx  form-values.ts
manage.module.scss
```

`package.json`、lock、`Cargo.*`、`crates/**`、`tauri-app/**`、`app/lib/relay*.ts`、`app/ui/relay/**`、`layout.tsx`、`next.config.*`、`tsconfig.json`、`eslint.config.*` 均无改动。工作区只读，未写文件、未提交、未推送、未装依赖、未跑重型构建。

## 条件模式

- **决策一致性**：本任务跨页面契约与三级权限决策点，按该模式对照了 P3-01 既有 `relay.ts` 契约与 `permissions.rs` 矩阵；未发现偏离（唯一偏差是 P2-3 的渲染语义，不是权限判定偏离）。
- **证据真实性**：未触发。本报告结论只依赖仓库源码与 git 锚点；SHA/远端用 `git` 实测，未引用第三方数据或建造者结论。建造者的 verify 原始日志未在本会话提供，我没有拿它当证据。

## 未核边界

- 未跑 `tsc` / ESLint / `next build`：仓库无 `node_modules`，按任务禁令不安装依赖、不跑重型构建。
- 未在浏览器里实际拖拽、抓帧、保存、重启；坐标换算和交互是按源码推演。
- 未连真实 relay/ffmpeg/yt-dlp/streamlink，未发真实请求；接口契约只按 Rust 源码与 `app/lib/relay.ts` 对照。
- 未执行验收命令（放行者职责）；未核运行时 403 的实际拦截。
- 未核 Semi 组件运行时细节（如 Button `loading` 是否完全阻断点击、InputNumber 清空时的精确回调）；按组件契约推断。
- 未核超大图片、超长频道/分区名单的真实性能。
- 未核 WebKit/Tauri 下 `aspect-ratio`、`color-mix` 的兼容性；项目中已有 `color-mix` 用法。
- 未核 `channels.json` / `areas.json` 缺失时的实际页面表现（推演为错误横幅，未运行）。
- 建造者 verify 日志若存在且其 SHA 不是 `588a752…`，应按 `BLOCK(sha_mismatch)` 处理；本会话未获得该日志，无法替编排者绑定。

## 需要编排者处理

1. **本轮不可放行**：先让建造者修 P1-1（`CropPanel.tsx:132` 加 `key={platform}`，或 HlsCacheEditor 内重置 draft），推送新 SHA 后重新审查。
2. P2 取舍：建议至少同批修 P2-1（空名）、P2-3（Viewer 抓帧按钮）、P2-4（名称推断）、P2-5（静帧大小）、P2-6（加载态）；其余可排队。
3. 若建造者的 verify 日志存在，请核对其中 SHA / diff 指纹；与 `588a752…` / `b4983546…` 不一致即按 `sha_mismatch` 处理。
4. 归档：本会话未写 `docs/work/P3-03/`（主工作树无该目录，且本会话只读），请由编排者把本回复归档为 `review-r1.md`。
