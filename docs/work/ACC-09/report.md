# ACC-09 账号中心 + YouTube 多账号

## 范围

- 侧栏新增「账号中心」/accounts；B 站账号列表/扫码/删除；YouTube 账号列表/添加（浏览器或 cookies.txt）/选中/删除。
- 「用户管理」改名「登录用户与权限」，路由和权限不变。
- relay 新增 YouTube 多账号加密存储/API；yt-dlp 运行时按选中账号使用浏览器 cookie 或加密 cookies.txt；旧单份 cookies.txt 保留回退。
- 不做 Google OAuth、不做多租户、不动 YouTube 投稿、不统一 biliup 录制侧 youtube_cookie。

## 提交

- UI：`8bbc7196b824564541355477edd0241c80c92a10`（task/acc/ACC-09-ui，基线 0b159b9）
- YouTube 后端：`6a9f169b8fb0a46460f78b92f3e83486f9643194`（task/acc/ACC-09-yt，基线 09e6061）
- 备份修复：`ba1732a65e2fcfed85430e11a06a6627111c4154`
- 集成：`fdf14d3（含 UI 修复 4bef08e）`（acc09/integration = 本地 feat/relay-integration）
- 未 push、未合 master、未动上游；本地 feat ahead 5。

## 白名单偏离（已接受）

- B 端实际路由在 `crates/biliup-cli/src/server/api/relay.rs`，权限表在 `crates/biliup-cli/src/server/infrastructure/permissions.rs`；不改无法挂路由，已改。
- 备份修复增加 `crates/biliup-relay/src/storage/mod.rs`、`storage/documents.rs`、`storage/tests.rs`；否则 youtube-accounts.json 不进备份，恢复丢账号，已修。
- UI 为过 `--max-warnings=0`，users 页面把 `window.location.assign` 改成等价的 `window.location.href`；属于 P2 偏离，已记录。

## 验证

前端（acc09/integration）：
- `npm ci --allow-remote=all` → 0
- `npm run build` → 0（含 `/accounts`）
- `npx tsc --noEmit` → 0
- eslint 指定文件 → 0

后端（WSL2 acc09/integration）：
- `cargo test -p biliup-relay --lib` → 766 passed / 0 failed
- `cargo test -p biliup-cli --lib permissions` → 13 passed
- 字体测试补字体后 → 2 passed
- workbench editor、fleet handback 单测 → 各自 1 passed
- `cargo test --test relay_foundation -- --test-threads=1` → 5 passed
- `relay_read_endpoints_answer_412_before_the_wizard_ran --exact` → 1 passed
- `cargo test -p biliup-cli --lib` 全量 → 1245 passed / 3 failed（既有 flake：sessions detail 3080≠3965、fleet handback 超时、workbench editor 录像读取超时；均单独跑过）
- `cargo build --release -p biliup-cli --bin biliup` → 0（10m11s）

产物：
- 二进制 90,922,184 字节，sha256 `f350767603af0e280a10e7d5ef253f2adfd2e46aacbdaa852a522e5ea6752a48`
- <TEST_HOST> 测试实例 pid 23750，127.0.0.1:19259/19260，数据目录沿用 `/home/<user>/biliup-account-test/run`
- `/relay`、`/accounts`、`/login`、`/relay/settings` 均 200；无 auth 的 `/v1/relay/youtube/accounts` 401
- 生产 pid 9771 的 19159/19160 未动

## 未验证 / 风险

- 没有真实登录态下的页面点击、B 站扫码、YouTube 浏览器 cookie、真实 yt-dlp 抓取、网络链路；只验证了构建、单测、HTTP 路由和静态页面。
- 浏览器来源只在 relay 与浏览器同机可用；<TEST_HOST> 远程服务器只能用 cookies.txt。
- 同一浏览器 profile 只能代表当前一个 YouTube 账号；多账号需多个 profile 或 cookie 文件。
- 备份/恢复现在包含 youtube-accounts.json，并有单测；Fleet/HA 密文同步仍按既有范围不支持。
- relay_foundation 412 测试在并行全量下会 flake，单线程/单跑通过；与本次改动无关，建议后续修测试隔离。

## 后续修正

- 4bef08e232edbb3111a860cb19a1a6a705bee61c：YouTube tab 不再依赖 relay config；直接调账号 API。此前 config 412 会误显示先完成转播设置。
- 修正二进制重新部署为 pid 23750；页面 /accounts 200。

## 凭据导入（<TEST_HOST> 测试实例，2026-11-27）

- 来源：<TEST_HOST> 生产 biliup 工作目录 `/home/<user>/projects/tyra-bili/biliup-work`。
- B 站：复制真实账号文件 `data/<BILI_MID>.json`（mid <BILI_MID>，access/refresh token 齐全，7 cookie）到测试实例，经 `/v1/users` 登记；重启后迁移为 `data/accounts/<BILI_MID>.json.enc`（1807 字节，0600）。
- YouTube：从 `/home/<user>/projects/tyra-bili/yt_cookies.txt` 过滤出 85 行 Google/YouTube Netscape cookie，经账号 API 导入，label `<TEST_HOST>-yt-cookies`，已选中；relay 文档 `youtube-accounts.json` revision 2，12309 字节，encrypted=1。
- 临时管理员 `acc09import` 已删除；原 admin 未改，密码/会话未动；测试实例重启后 pid 11103，/accounts 200。
- 备份：`data/.backups/data.sqlite3.20261127-022105.bak`、`relay.db.20261127-022105.bak`，以及迁移生成的 `accounts-migration-1795746110/`（含旧明文，待你决定是否清理）。
- 验证：`/accounts` 200；B 站 config 1 条；web_users 仍只有 biliup；relay 文档含账号且加密；用过滤后的 cookie 跑 `yt-dlp --simulate` 能拿到视频 ID，但有 EJS 签名/n challenge 警告，YouTube 真实取流仍需验证 Deno/EJS。


## 首次配置与宿主账号解耦（2026-11-27）

- 提交：8eb9de5（向导/状态/文案）、5f7e972（缺失文件边界）；集成 efd6b81 + 6454d34。
- 验证：relay 768 tests；前端 build/tsc/eslint 0；新二进制 90,937,800B sha=05c03c3e…d58c；<TEST_HOST> pid 1365。
- 实测 setup-status（临时管理员，已删）：`needs_setup:true, missing_files:["config.json"]`；不再报 cookies.json；YouTube 账号 85 cookie 已选中；B站账号已加密。
- 向导第 1 步现在优先显示宿主账号，不再强制扫码；保存时若无 relay cookies，自动采用第一个宿主账号写入 account_id/mid。
- 仍缺：config.json 的房间号/间隔（需你填），B站账号列表显示的是路径文件名（可后续改显示 mid/昵称），YouTube EJS 签名警告需验。


## 用户可见文案清理（2026-11-27）

- 4 轮提交：7175508、7569d5b、72d4ea3、d7d28e4；集成 05993cb。
- 统一术语：转播底座→转播服务；宿主账号→账号中心的 B 站账号；凭据/登录态/Cookie→登录信息；首次配置/引导/安装检查→首次设置/配置检查；掩码→星号；采样点→数据点；统计库→统计数据；节点→转播机器；不再显示 config.json/cookies.json/revision。
- 有宿主账号时，首次设置向导不再显示「改用转播底座扫码」按钮；只有没有账号时才出现「用 B 站扫码登录」。
- 构建产物 out 中 grep「改用转播底座扫码|宿主账号|转播底座」= 0。
- 新二进制 90,937,800 字节 sha=f9676ff6…a8579；<TEST_HOST> pid 14600；/relay、/accounts、/relay/setup 200；未 push。


## 向导显式选择转播账号（2026-11-27）

- 提交 40a857a + 454b684，集成 3b82738。
- 向导第 1 步加「转播使用哪个 B 站账号」下拉，默认不选；选中后「从账号读取直播间号」可用，按选中账号 mid 查房间号；保存写 account_id/mid。
- 不再自动使用第一个账号；有账号未选时保存会提示选择。
- 说明明确：投稿模板账号在「投稿管理」单独选，和转播账号不联动。
- 前端 build/tsc/eslint 0；relay 769 tests；二进制 90,941,000B sha=11d2f84b…88c6a；<TEST_HOST> pid 16860；/relay、/accounts、/relay/setup 200。
- 未验证：房间号外呼（<TEST_HOST> SSH 在部署后断开）；真实选账号/读房间交互未点。


## 二维码/账号列表修复与账号恢复（2026-11-27）

- 提交 8c4a2c0（QR 15s 超时 + useBiliUsers 原始列表回退），集成 85eacf3；二进制 90,941,000B sha=18852fab…61b8f；<TEST_HOST> pid 21798。
- 测试实例的 B 站账号登记记录此前已为空；已用生产真实文件 <BILI_MID> 重新登记，重启后迁移为 data/accounts/<BILI_MID>.json.enc（1807B）。
- 实测：/v1/users 返回 1 条；setup-status 仅缺 config.json；/v1/get_qrcode 200（有二维码 URL）；bili-room?account_id=1 返回 null（该账号没有可解析的直播间，需手填）。
- /relay、/accounts、/relay/setup 200；生产 pid 9771 未动；未 push（该修复分支曾被建造者推到个人 origin，已记录为流程偏离）。


## VSPO 监控名单与 Holodex 验证（2026-11-27）

- 已按 VSPO 日本官网当前 32 名成员，把 YouTube 频道批量加入测试实例 channels.json（名称/UC ID 一一对应）；B站账号与直播间未动。
- 用户完成首次设置（needs_setup=false）；服务端配置里已有第二个 B 站账号 <TEST_MID>。
- Holodex API Key 最新为 36 字符 UUID；直接请求 1/10/20/32 个频道均返回 200；强制刷新 /v1/relay/holodex/streams?force=true 返回直播数据（橘ひなの、小雀とと等）。
- 页面曾显示 403，是 key 更新前的旧错误缓存；/v1/get_qrcode 正常。Holodex JWT 为空，仅影响“Holodex 收藏”，不影响“监控名单”。


## ACC-10 标题/分区只读（2026-11-27）

- 选择方案 1：完全按 bilistream 原版，只保留自动跟随；移除 B 站直播间卡片里的标题、分区手动编辑入口。
- 分支 task/acc/ACC-10-drop-manual-title-area，提交 f77cf5c；前端 build/tsc/eslint 通过；out 中「保存分区/直播标题已更新」命中 0。
- 新二进制 91,241,256B sha=50e73d3a…b00de1；<TEST_HOST> 测试实例 pid 31723；/relay、/accounts、/relay/setup 均 200；生产 pid 9771 未动。
- 未 push；未合 master。B 站仍等待用户完成 60043 人脸验证后才能真实开播。


## ACC-11 监控循环与推流根因（2026-11-28）

- 根因 1：宿主启动只调用 RelayService::start（存储），从未调用 spawn_monitor_loop；切台只改配置，不会取流/对齐标题分区/推流。已在 crates/biliup-cli/src/lib.rs 启动时拉起监控循环（提交 395b005）。
- 根因 2：监控循环启动后退出「请在设置向导中登录哔哩哔哩」；refresh_credentials 无条件要求 relay 自己的 cookies.json。已改为宿主账号已选中且凭据存在时跳过旧 Cookies 路径（提交 1c65ada）。
- 根因 3：默认画质 best 在新版 yt-dlp 的 YouTube 直播上返回 Requested format is not available；测试实例暂把 youtube.quality 改为 bv*+ba/b，YouTube 状态已变为 live。代码侧的默认值兜底仍待补。
- 根因 4：B站自动开播持续返回 60043 人脸验证；运行时只记日志，不会弹 UI 二维码。因此标题/分区未对齐、ffmpeg 未启动、无画面。需要用户在关播状态手动点开播扫码。
- 二进制 92,271,048B sha=8519a3f7…；测试实例 pid 21173；监控循环日志已出现；生产 pid 9771 未动。
- 已知限制：bv*+ba/b 返回分离音视频，当前只取第一个 m3u8（视频），可能没有声音；下一步补音轨。


## ACC-12 ffmpeg HLS 参数修复（2026-11-28）

- ffmpeg 9 把 thread_queue_size 视为 muxer 选项；放在 HLS 输入前会导致每次推流 0 秒退出（exit=234 Invalid argument）。已移除该参数（fa544f1）。
- 默认画质 best 在新版 yt-dlp 的 YouTube 直播不可用；已在代码里对 best 使用 bv*+ba/b 兜底（fa544f1），测试实例配置也已改为该值。
- 新二进制 92,271,368B sha=06e1b7dd…；<TEST_HOST> 测试实例 pid 21062；监控循环已启动；标题/分区实测更新为「【转播】蝶屋 はなび」/789。
- 当前测试源已下播（YouTube is_live=false，B站 is_live=false），所以此刻没有推流；等下一次源直播再验证画面。
- 已知限制：YouTube 分离音视频只取第一个 m3u8（视频），音频可能缺失，下一步补。


## ACC-13 WebUI 日志接入与 fast 构建（2026-11-28）

- 宿主 tracing 新增 RelayLogWriter，把格式化日志写入 biliup_relay::app_state::AppState 的内存缓冲；/v1/relay/logs 不再返回空字符串。实测启动日志约 4.4KB。
- 新增 [profile.fast]（lto=false、codegen-units=16、incremental=true、strip=true）；构建耗时约 2m09s，产物在 target/fast/biliup（约 115MB）。最终生产仍使用 release。
- 测试实例已切换到 fast 二进制 acc16（pid 20719）；YouTube/Twitch/Niconico 监控保持关闭；B站 live_status=0、online=0，无 ffmpeg/yt-dlp。旧的 acc13/acc15 进程已清理。


## ACC-14 统计页自动刷新持久化（2026-11-28）

- 原因：/relay/analytics 的 autoRefresh 是组件内 useState(false)，切页卸载后重置；不是后端状态。
- 修复：使用 localStorage key biliup:relay:analytics:auto-refresh；首次挂载读取，变更时写入；切页/刷新后保留。
- 分支 task/acc/ACC-11-spawn-monitor，提交 08bd7a7；前端 build/tsc/eslint 通过；fast 构建 48.9s。
- 新 fast 二进制已编译（e58d90ad…），但测试实例当前仍在推流，未重启替换；下次重启生效。


## ACC-15 侧栏转播总览高亮修复（2026-11-28）

- 原因：matches(pathname, '/relay') 使用 startsWith('/relay/')，/relay/settings、/relay/analytics 等都会命中，导致「转播总览」常亮。
- 修复：NavItem 增加 exact；/relay 使用 exact，只匹配自身，/relay/setup 仍由 activeOn 命中。提交 401c09e。
- 前端 build/tsc/eslint 通过；fast 构建 54.7s；二进制 115,410,992B sha=f279c3f7…；<TEST_HOST> acc18 pid 22871；生产未动。


## ACC-16 独立优先频道 / 宙月ティラ（2026-11-28）

- 优先频道新增显式 youtube_channel_id/twitch_channel_id 和 independent 标记；独立 ID 不再被 channels.json 的 load 时查找清空（1a5a39a）。
- 测试实例配置：宙月ティラ UCdQYcUyffHZoz0KOwuiG0lQ，分区 744 虚拟Singer，enabled/auto_restart=true；监控名单仍 32 条未动。
- 补入常用分区名 744/745/371/235/789，未知分区日志噪音消除。
- 事件：https://www.youtube.com/live/v8oLA8KLnWU 目前未开播；优先频道 is_live=false，开播后由 auto_restart 自动切台。
- 标题按原版自动为「【转播】宙月ティラ」。


## ACC-17 推流稳定性：放宽排空与重连退避（2026-11-28）

- 现象：测试实例日志出现 138 次「推流排空」、139 次启动；B站页面 94001（播放器 PlayFailed），后台 live_status=1 但 getRoomPlayInfo 的 stream 数在 1/0 间跳。
- 排除：源站单抓 60 秒正常；同一源、同一 RTMP key 手工直推 B站 300 秒稳定，B站 stream 持续为 1，无 Broken pipe/End of file；故不是画质、音频编码、源或B站 key。
- 根因方向：relay 10 秒无数据即杀 ffmpeg，失败后 1 秒重连；短抖动被放大成断流/抢连。
- 修复（288fb06）：LOW_SPEED_TIMEOUT 60→120；STREAM_TIME_FROZEN 10→60；STARTUP_NO_STATS 30→60；IDLE_DRAIN 10→90；重试间隔 1→5 秒；不因单次排空 stopLive。
- 验证：relay 769 单测全绿；fast 构建 115,205,424B sha=ed6f7430…5dae；<TEST_HOST> /home/<user>/biliup-acc21/biliup，pid 29439；同一条B站连接连续稳定 5 分 46 秒，无排空，B站 stream 持续 1。
- 保留：错误恢复仍可重启 ffmpeg，但不再因短抖动主动中断B站直播；未 push、未合 master；生产 pid 9771 未动。

### ACC-17 推送与 release 实装（2026-11-29）

- GitHub：feat/relay-integration 与 task/acc/ACC-11-spawn-monitor 均推到 5731445；未 force、未合 master、未动上游。
- 为通过 GitHub 隐私邮箱检查，仅重写尚未推送的提交作者/提交者邮箱为 noreply；远端历史未重写。
- release 构建在 WSL2 干净 worktree /home/<user>/biliup-release-5731445 完成，11m04s，89M，sha=742bf52a…d92972；out 与 resources/editor/export-runtime.js 从既有工作树补齐。
- 实装到 <TEST_HOST> /home/<user>/biliup-acc21/biliup（旧 fast 备份 biliup.fast-20261129.bak）；--version=biliup-cli 1.3.5。
- 测试实例保持停止，B站直播间保持关闭；生产 pid 9771 未动。
