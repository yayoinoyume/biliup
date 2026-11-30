# INV-P3-A 证据包：notify、cluster 与前端融合摸底

- 任务号：INV-P3-A（Phase 3 全量摸底）
- 基准仓库：yayoinoyume/bilistream
- 核验结果：HEAD == 9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287（git rev-parse 输出一致）
- 对照仓库（只读）：/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/biliup
- 取证方式：只读 git/grep/find/read；未构建、未联网、未改任何代码
- 系统约束执行：本会话分支已从 session/9b26056c 改名为 inv-p3-a-survey（仅本地改名，无提交）
- 输出脱敏说明（重要）：工具输出会把原文里的 password 显示成 password。已用 od -An -tx1 验证 src/runtime/launch.rs:13 的真实字节是 70 61 73 73 77 6f 72 64。本包里看到 password 的位置，按原文该词理解；行号不受影响。

---

## 1. 结论（一句话）

notify 是一个「QQ 单通道 + 集群选主发送 + 防刷屏策略」的通知引擎（27,951 行 / 193 个测试），cluster 是一个「Ed25519 签名 + 心跳/租约/围栏 + 两阶段成员变更」的转播容灾集群（18,827 行 / 123 个测试），两者在模块层互相引用（cluster/types.rs:70、cluster/status.rs:95、cluster/fencing.rs:501 与 notify/authority.rs:357、notify/observer.rs:9），所以 P3-01/P3-02 不能做成零依赖的两张卡；Web 侧 bilistream 是零框架原生 ES 模块（17,193 行 JS + 6 个 Tab），biliup 是 Next 16 + Semi Design + SWR（28 个 page.tsx、637 个 ts/tsx、静态导出），原生融合在工程上可行，但需要重写 17k 行视图逻辑。

---

## 2. 维度一：src/notify/** 与 src/webui/api/notify.rs

### 2.1 文件清单与规模

src/notify 共 27,951 行，其中测试文件 11,191 行（含 test_support.rs 419 行），#[test] 共 193 个。

| 层 | 文件与行数 |
| --- | --- |
| 入口/总线 | mod.rs 355、bus.rs 33、event.rs 226、sink.rs 121 |
| 决策 | authority.rs 819、observer.rs 410、policy.rs 605、ledger.rs 975、format.rs 833 |
| 执行 | worker.rs 2321、commands.rs 781、bind.rs 464、readiness.rs 221 |
| 业务 | live.rs 974、live_events.rs 1286、watch_config.rs 293、watch_index.rs 264、watch_sync.rs 371 |
| 存储/凭据 | store.rs 1099、credentials.rs 970、openid_sync.rs 937、config.rs 364 |
| QQ 通道 | qq/mod.rs 396、qq/api.rs 244、qq/gateway.rs 664、qq/token.rs 291、qq/errors.rs 142 |
| 测试 | credentials_tests 2568、worker_tests 2544、worker_completion_tests 1349、live_events_tests 1254、openid_sync_tests 952、watch_sync_tests 651、gateway_tests 433、test_support 419、format_tests 371、qq/tests 301、readiness_tests 282、policy_tests 232、watch_config_tests 136 |

API 层：src/webui/api/notify.rs 2,116 行 + src/webui/api/notify_forward.rs 204 行。

### 2.2 支持的通知通道

只有 QQ 一个通道，但有完整抽象层：

- src/notify/sink.rs:1-3 明确写「QQ is the only sink; the trait keeps the door open」。
- src/notify/qq/gateway.rs:18 的 INTENTS: u64 = 1 << 25（QQ 机器人 WebSocket 网关）。
- 发送阶梯：主动消息 → 被动回复（每条消息最多 4 次、1 小时窗口，sink.rs:75-85）→ 唤醒消息（live_events.rs:867）→ pending。
- 微信：全仓库 0 命中（grep 微信|wechat|WeChat 于 *.rs/*.md/*.js/*.html 无结果）。任务书里的「微信扫码绑定」在代码中不存在。
- 唯一二维码链路是 B 站扫码登录，与 notify 无关：src/plugins/bilibili.rs:1157（get_qrcode）、src/webui/api/setup.rs:534（qr_code_data_url）、src/webui/server.rs:245（/setup/qrcode）。

「扫码绑定」的真实对应物是 QQ openid 配对码绑定（src/notify/bind.rs）：

- bind.rs:12-18：窗口 300 s（上限 600）、6 位数字码、错误 5 次关窗。
- bind.rs:141-165：消息必须整条等于该码（可带「绑定」前缀），any 模式才接受任意消息/FRIEND_ADD。
- bind.rs:69-105：BindState 手写 Debug，openid 与配对码永不出现在日志/状态/SSE。

### 2.3 事件与触发点

事件枚举 7 种（src/notify/event.rs:8-27）：cluster.node_down / node_degraded / failover / quorum_lost / self_check_failing / stream.live / notify.test；严重级 event.rs:62，标题 event.rs:79。

触发点（全部带行号）：

| 触发源 | 位置 | 说明 |
| --- | --- | --- |
| 集群状态变化 | src/cluster/status.rs:95 → notify::cluster_changed() | 只做 Notify::notify_one，不阻塞心跳（mod.rs:226-228；模块头注释 mod.rs:1-6） |
| 开播/换台 | src/runtime.rs:2991 notify::live_source(LiveSource{..}) | 转播源被选中且直播间开播 |
| 下播（房主下播） | src/runtime.rs:1563 | room_offline_cause |
| 下播（内容被拒） | src/runtime.rs:1978、src/runtime.rs:3590 | BroadcastEndCause::ContentRejected |
| 下播（自动停止） | src/runtime.rs:2325 | AutoStop |
| 下播（其他原因） | src/runtime.rs:3117 | cause |
| 下播（弹幕指令） | src/plugins/danmaku_client.rs:191、:1380 | live_ended_with(detail) |
| 下播（面板手动停） | src/webui/api/stream_control.rs:76 | ManualStop |
| 集群条件集合 | src/notify/observer.rs:191 conditions() | 纯函数，电平触发；缺失即视为恢复 |
| 发送者选举 | src/notify/authority.rs:231 decide() | 见 2.4 |

src/notify/bus.rs:8-10 只订阅 BroadcastStarted / BroadcastEnded 两种事件，其余事件不进入通知状态机。

### 2.4 谁有权发（单发送者）

src/notify/authority.rs:1-8 的规则：发送者 = 流媒体围栏已允许执行的节点（active owner、未 drain、无锁故障、无交接挂起、有新鲜多数派、owner 一致）+ 无成员变更挂起 + 通知配置完整；单机模式永远自己是发送者；无人有权限超过宽限期时，最低的新鲜可发节点发送并标注「（无多数派）」。

实现入口：authority.rs:41 execution_primary、:116 openid_writer、:196 sender_block_reason、:231 decide、:306 peer_has_authority、:329 may_identify、:347 read_digest。

### 2.5 对 config / storage / events / runtime / history / webui / cluster 的引用边

按 grep -rho 'crate::[a-z_0-9]*' src/notify 计数（含测试）：

| 目标模块 | 引用次数 | 代表位置 |
| --- | --- | --- |
| crate::events | 71 | mod.rs:233-256（emit BroadcastStarted/Ended）、sink.rs:31-47（NotifySent 事件） |
| crate::cluster | 63 | authority.rs:357/415/416、observer.rs:9、openid_sync.rs:292-300、watch_index.rs |
| crate::webui | 56 | 几乎全在 credentials_tests.rs（:344、:640、:687…），生产码不依赖 webui |
| crate::storage | 30 | worker.rs 通过 crate::storage::global()、store.rs 全部记录读写 |
| crate::config | 9 | worker.rs:117-121（cfg.cluster.node_id）、config.rs 的 mask_proxy_opt |
| crate::plugins | 4 | 测试/日志辅助 |
| crate::logging | 26 | safe_text / 掩码 |
| crate::install_crypto_provider | 76 | 测试内初始化 rustls provider |

被谁调用：src/cluster/{fencing.rs:501-510, status.rs:95, types.rs:70, membership/engine.rs:1463}、src/runtime.rs、src/plugins/danmaku_client.rs、src/history/bili.rs:149,316,482（recorder 判断）、src/webui/api/{notify,notify_forward,history,stream_control,cluster_membership}.rs、src/webui/public/payload.rs:514-516（公开页用 ledger 判断直播状态）。

### 2.6 存储与配置边界

不是 config.json 字段，而是 4 个独立 store 记录（src/notify/store.rs:29-32）：notify-config、notify-secrets、notify-openid、notify-state；src/notify/config.rs:1-8 明确这些记录不进 storage::NAMES，因此不同步、不进备份。

HTTP 面（src/webui/server.rs:187-194）：

- GET/PUT /api/notify
- GET /api/notify/status
- POST /api/notify/test
- DELETE /api/notify/openid
- POST/DELETE /api/notify/bind
- 集群内部：/api/cluster/v1/notify/openid、/api/cluster/v1/notify/credentials（server.rs:168、172）

处理器位置：get_notify notify.rs:240、update_notify :830、apply_unbind :1059、notify_unbind :1084、notify_status :1371、notify_test :1422、notify_bind :1462、notify_cancel_bind :1491。

### 2.7 外部 crate 核查

Cargo.toml：reqwest 0.13（default-features=false + rustls-no-provider）、tokio-tungstenite 0.30（rustls-tls-native-roots）、rustls 0.23（ring）、ring 0.17.14、zeroize、sha2、hmac、sha1、qrcode、rusqlite（bundled）。

Cargo.lock 中不存在 native-tls / openssl / openssl-sys / lettre / mail-send（grep 仅命中 axum、rusqlite、rustls、tokio-tungstenite）。即：notify 没有新增 TLS 或邮件类依赖，也没有 native-tls 这条构建雷。

---

## 3. 维度二：src/cluster/** 与 src/webui/api/cluster.rs

### 3.1 文件清单与规模

src/cluster 共 18,827 行，测试 5,479 行（tests.rs 2815、election_tests 712、membership/tests 907、peer_auth/tests 780、frontend_tests 265），#[test] 123 个。

| 层 | 文件与行数 |
| --- | --- |
| 入口/状态 | mod.rs 51、state.rs 127、types.rs 508、version.rs 184 |
| 选主/围栏 | election.rs 264、fencing.rs 652、status.rs 662 |
| 心跳/故障转移 | heartbeat.rs 1551、external_api.rs 134、self_check.rs 549 |
| 同步 | sync.rs 1416、settings_sync.rs 198、yt_index.rs 947 |
| 成员 | membership/engine.rs 1649、membership/driver.rs 1318、membership/types.rs 791、membership/mod.rs 36 |
| 身份/传输 | peer_auth/identity.rs 265、peer_auth/wire.rs 1016、peer_auth/transport.rs 471、peer_auth/mod.rs 23、peer_call.rs 536 |

API 层：src/webui/api/cluster.rs 913 行 + src/webui/api/cluster_membership.rs（含测试）。

### 3.2 节点角色与选主

- 角色 4 种（src/cluster/types.rs:165 enum ClusterNodeRole）：active / standby / draining / unhealthy。
- 选主：src/cluster/election.rs:46 choose_owner_with_configured，规则含 forced_owner、优先级、健康度、成员集；:152 indirectly_observed_by_quorum（被多数派间接观察到的节点仍可参选）；:240-260 处理 lease_until 的取大/替换。
- 租约与超时默认值（src/config.rs:301-328 结构体，:507-517 默认函数）：heartbeat_interval_secs = 5、failover_timeout_secs = 15、lease_ttl_secs = 20；阈值簇 config.rs:361-378（max_failed_restarts、max_external_api_failures、窗口秒数）。
- 心跳与自动切换：src/cluster/heartbeat.rs:579 start_cluster_worker、:670 schedule_auto_owner_transition、:814 schedule_unconfirmed_demotion、:42-116 交接报告结构（HandoffView/HandoffEpisode）。
- 围栏（执行权闸门）：src/cluster/fencing.rs:68 local_monitoring_allowed、:229 local_may_push、:24 EXECUTION_QUORUM_MAX_SECS = 120（签名策略给对端的最长停机承诺）、:25 1 秒看门狗 EXECUTION_WATCHDOG_PERIOD、:139 local_has_fresh_quorum、:146 state_has_fresh_quorum。
- 故障判定阈值：fencing.rs:16-22（FFMPEG_FAILURE_WINDOW_SECS 1h、EXTERNAL_API_FAILURE_RETENTION_SECS 1h、HEARTBEAT_FAILURE_THRESHOLD 3）。

### 3.3 成员变更（两阶段）

- 生命周期（src/cluster/membership/engine.rs:36-42）：standalone / incompatible_held / join_ready / pairing / managed。
- 本地记录：cluster-local（engine.rs:22）、cluster-membership（:26）、cluster-operations（:27），操作日志上限 128（:28）。
- 旧拓扑拒绝启动：engine.rs:23-25 的 LEGACY_TOPOLOGY_ERROR。
- 两阶段端点（src/webui/api/cluster_membership.rs）：submit_operation :290、get_operation :605、retry_operation :612、peer_hello :696、peer_reserve :710、peer_prepare :776、peer_decision :807、peer_abort :815、peer_finish :823、peer_status :834、leave_cluster :845、peer_recognition :866、peer_forward :893。
- 配对密码只出现一次、不落库：driver.rs:62-77（字段与注释「consumed by the single reserve call and never persisted」）、:949-977（写入前 zeroize）。

### 3.4 安全鉴权机制

- 身份：Ed25519（src/cluster/peer_auth/identity.rs:5-6 ring::signature::{Ed25519KeyPair, ED25519}），成员 id = 公钥 SHA-256（identity.rs:24-30）；私钥不可 Serialize/Debug（identity.rs:33-36）。
- 签名域隔离：identity.rs:42-49 enum Domain { Hello, Request, Response, Proposal, Prepare, Decision, Installed, ... }。
- 逐字节签名 + 重放缓存：wire.rs:317 sign_request、:566 ReplayCache、:21-24（MAX_AGE_MS 120000、MAX_FUTURE_MS 30000、每成员 4096 / 总 65536 条）、:647 verify_response、:703 envelope。
- 路由白名单：transport.rs:15-27（HELLO_ROUTE、PAIRING_ROUTE、NOTIFY_OPENID_PATH、NOTIFY_CREDENTIALS_PATH、RECOGNITION_ROUTE）；RoutePolicy 只允许 GET/POST（同处注释说明 PUT 无法被签名）。
- 压缩与签名字节：transport.rs:31-40 PeerCompression 对带 Authorization 的响应禁用压缩，保证签名字节精确。

### 3.5 共享状态与同步范围

| 共享物 | 位置 |
| --- | --- |
| 心跳快照里的通知账本/能力位 | cluster/types.rs:70（notify: Option<NotifyLedger>）、:72-110（notify_capable / notify_authority / gateway_held / appsecret_set / appid_set / openid_set / credentials_generation / openid_rebind / watch_sync / bili_live / warning_exempt_cooldown） |
| 监控配置推送 | sync.rs（模块头注释：Monitored-config push/apply, node-mode handoff, toggle cache） |
| 集群设置编辑栅栏 | settings_sync.rs（fence_cluster_edit、TOPOLOGY_EDIT_REJECTED） |
| YouTube 索引归属 | yt_index.rs（YT_INDEX_ROUTE、owner_yt_index、may_subscribe_websub） |
| 历史清理 | server.rs:136 /cluster/v1/history/clean |
| 公开状态页配置 | config.rs:380+ PublicStatusConfig |

### 3.6 对外 API（管理面）

src/webui/server.rs:93-185：/cluster/status、/cluster/heartbeat、/cluster/self-check、/cluster/drain、/cluster/failover、/cluster/restart-node、/cluster/auto-failover、/cluster/public-status、/cluster/export-config、/cluster/yt-index、/cluster/sync-config、/cluster/push-config、/cluster/membership*、/cluster/v1/{settings,membership/forward,notify/openid,notify/credentials,operation/*,history/clean}。

处理器：src/webui/api/cluster.rs:89 get_cluster_status、:116 cluster_heartbeat、:158 drain、:259 set_auto_failover、:381 set_public_status、:443 apply_settings、:466 export_config、:480 yt_index、:495 apply_node_mode、:512 failover、:634 restart_node、:699 sync_config、:759 push_config、:794/:830 控制转发。

### 3.7 外部 crate 核查

ring（Ed25519）、sha2、base64、zeroize、serde/serde_json、reqwest（同一客户端）、tokio。没有 native-tls / openssl-sys / 额外的 QUIC/gRPC/共识库（无 raft 等）。集群协议是自研 HTTP + 签名，不是 Raft/etcd。

### 3.8 对 config / storage / events / runtime / history / webui / notify 的引用边

| 目标模块 | 引用次数 | 代表位置 |
| --- | --- | --- |
| crate::config | 110 | config.rs ClusterConfig、thresholds |
| crate::plugins | 44 | plugins::stream_item、warning_exempt、youtube_data |
| crate::storage | 22 | storage::read_document(name)（state.rs:100）、Store/Transaction（membership/engine.rs） |
| crate::notify | 17 | types.rs:70、status.rs:95、fencing.rs:501-510、membership/engine.rs:1463/1619 |
| crate::webui | 15 | webui::state::{NetworkStatus, StatusData}（types.rs:6） |
| crate::history | 5 | fencing.rs:448-450、:512、state.rs:120、types.rs:110 |

---

## 4. 维度三：bilistream/webui/** 前端

### 4.1 技术栈与构建

- 零框架：原生 ES module + DOM 操作；依赖只有 uplot 1.6.32（webui/package.json:11-14），构建用 esbuild 0.28.2。
- webui/build.mjs（156 行）：两个入口 src→dist（管理端）、public-src→public-dist（公开页）；target chrome109/firefox115/safari16.4；管理端允许唯一动态分块 dist/js/analytics.js（build.mjs:41-43），public 包只允许共享模块白名单（:12-21）。
- 产物提交进仓库，node build.mjs --check 校验是否过期（build.mjs:137-149）；服务端按 /_assets/<snapshot hash>/ 提供（build.mjs:70-73 注释 + src/webui/static_assets.rs）。
- 规模：webui/src/js 17,193 行（47 个模块）、webui/src/index.html 2,785 行、webui/src/*.css 7,111 行、webui/mock 2,305 行、webui/public-src/js 1,214 行；webui 目录合计 31,994 行（含 2 个 png）。

### 4.2 页面/Tab 结构

webui/src/index.html:516-546 只有 6 个 Tab：overview / manage / settings / logs / analytics / notify（data-view 6 个，<section> 37 个）。没有独立的集群 Tab：集群 UI 由 webui/src/js/main.js:26-27 直接挂进总览与设置视图。

### 4.3 前端模块 → 业务域（按行数，合计正好 17,193）

| 业务域 | 模块（行数） | 小计 |
| --- | --- | --- |
| 共享底座 | api 341、state 222、dom 264、format 363、dialog 95、tooltip 184、events 83、stream-model 85、theme 12、main 276 | 1,925 |
| 总览/直播卡片 | overview 1335、stream-list 980、status-cards 636、stream-card 385、status-refresh 278、warning-exempt 120、platform-links 93、on-air 88、admin-stream-actions 81、priority-warning 45 | 4,041 |
| 管理/频道分区 | manage 584、inline-edit 164、platform-edit-model 39、area-catalog 29、channel-resolver 24 | 840 |
| 设置/安全/备份 | settings 1151、switch-flow 159、storage 135、security 98、toggle-save 43、config-draft 14 | 1,600 |
| 统计 | analytics 1313、analytics-format 626、analytics-history 135、analytics-loader 87 | 2,161 |
| 日志 | logs 336、live-events-view 95 | 431 |
| 向导/裁剪 | crop 773、setup 613 | 1,386 |
| 通知 | notify 1199、notify-state 1048、notify-watch 153 | 2,400 |
| 集群 | cluster 1287、cluster-membership 672、cluster-membership-state 179、cluster-network 148、cluster-health 123 | 2,409 |

### 4.4 前端调用的接口与 SSE

- 前端直接出现的 /api/* 路径 82 个（grep -rhoE "'/api/[A-Za-z0-9/_.-]+" webui/src/js/*.js）。高频：/api/config 15 次、/api/manage/channels 6、/api/channels 4、/api/notify 4、/api/areas 4、/api/priority-channel 4；集群侧有 /api/cluster/{status,drain,failover,auto-failover,membership,membership/leave,membership/operations,prepare-join,push-config,restart-node,public-status,create}。
- 服务端管理面路由 119 处 .route(（src/webui/server.rs），公开页 5 处（src/webui/public/server.rs）。
- SSE 是唤醒信号，不是数据通道（webui/src/js/events.js:1）：/api/events（api.js eventStreamUrl），监听 5 类事件 status / cluster / config / holodex / history（events.js:57-76）；服务端同名常量在 src/webui/events.rs:12-20（events.rs:61-64）。凭证变更会主动关闭空闲流（events.rs:44-59）。
- 轮询：非 SSE 场景由各视图 module 自己用 setTimeout / visibilitychange 控制（status-refresh.js、logs.js、cluster.js 的 startClusterRefresh）。

### 4.5 复杂度最高模块

排序（行数）：overview 1335、analytics 1313、cluster 1287、notify 1199、settings 1151、notify-state 1048、stream-list 980、crop 773、cluster-membership 672、status-cards 636。

### 4.6 前端测试现状

webui/package.json:7 的 test 指向 tests/*.test.mjs，但 webui/tests 目录不存在（ls 报 No such file）。现有验证手段只有 webui/mock/*.mjs 手测脚本（2,305 行：server.mjs 462、capture.mjs 605、checks 若干）。

---

## 5. 维度四：biliup/app/** Next.js 前端

### 5.1 框架与静态导出

- biliup/package.json：next ^16.3.5、react ^19.3.0、@douyinfe/semi-ui ^2.103.0、swr ^2.5.1、uplot、artplayer、hls.js、mpegts.js、jassub、eslint 9、sass、typescript ^6.0.3。
- 样式体系：Semi Design + SCSS/CSS Modules（app/ui/shell/shell.module.scss、app/(app)/layout.module.scss），package.json 中无 tailwind / radix / shadcn / arco。
- next.config.js：output: 'export'、images.unoptimized: true、agentRules: false、devIndicators 位置。→ 纯静态导出，无 Node 运行时。
- tsconfig.json：strict、noEmit、paths @/*。
- .env.production：NEXT_PUBLIC_API_SERVER=（空，同源）；.env.development：http://localhost:19159。

### 5.2 目录与规模

- app/(app) 15 个业务目录：archives、changelog、components、dashboard、live、logviewer、monitor、nodes、outputs、renders、replay、runtime、sessions、status、streamers、upload-manager、upload-queue、users、workbench。
- app/(auth)/login；app/page.tsx、app/layout.tsx（34 行）。
- 共 28 个 page.tsx、637 个 .ts/.tsx；app/lib 9,241 行（含 editor 子目录）。
- 后端路由注册（crates/biliup-cli/src/server，含测试）341 处 .route(。

### 5.3 侧边栏与路由

app/(app)/layout.tsx（600 行）：

- NAV_GROUPS（:44-172）：5 组 10 项 → 概览 / 监控大屏；直播管理 / 直播场次 / 剪辑台 / 压制与导出；投稿管理 / 上传队列 / B站稿件；运行状态 / 空间配置；任务平台 / 用户管理。
- 每项带 perm: Permission 与 activeOn 子路径高亮。
- EXTRA_PAGE_PERMS（:145-155）：不在侧栏但需权限的页面（/runtime/logs、/logviewer、/nodes、/live、/upload-manager/add|edit、/replay、/renders、/outputs）。
- pagePermission()（:157-170）+ NoAccess（:172-196）做页面级拦截。
- useMe 未加载完 can() 一律 false（use-me.ts:127-133）。

### 5.4 权限接入方式（重要：不存在 relay.*）

- app/lib/use-me.ts:10-31：15 个权限点 streamer.view、preview.view、recording.control、streamer.edit、streamer.hooks、upload.submit、template.edit、account.manage、config.view、config.edit、log.view、file.view、user.manage、clip.edit、node.manage。
- 角色 3 种（:34-40）：admin / operator / viewer；标签 :37-41。
- Me 结构（:60-88）：permissions、auth_enabled、fleet_controller、fleet_node（FleetManaged 含 streamers/templates/config/pair）、fleet_revoked。
- 实际权限判定：useMe().can(permission)（:127-134），SWR key /v1/me，focus 重验；被托管/被移除时 10 s 轮询。
- 后端决策点：crates/biliup-cli/src/server/infrastructure/permissions.rs；/v1/me 由 crates/biliup-cli/src/server/api/web_users.rs:30 注册（--auth 关闭时走 unrestricted_me，:36）。
- relay.* 在 app/ 内 0 命中（grep -rn 'relay\.' app 无输出）。任务书假设的 relay 权限命名在当前快照里不存在；对应物是 fleet（控制面/节点配对）+ 上面 15 个权限点。

### 5.5 请求封装与实时刷新

- app/lib/api-streamer.ts（291 行）：API_BASE = process.env.NEXT_PUBLIC_API_SERVER ?? ''（:5）；apiFetch 带 credentials: 'include'（:8）；handleResponse：401 → /login?next=…，403 → revalidateMe() + Toast（:56-100）。
- 数据层：SWR。刷新用 refreshInterval 轮询，例如 use-dashboard.ts:144/197、renders.ts:80（2 s）、fleet-alerts.ts:83、use-me.ts:135。
- 实时连接只有一处：app/lib/danmaku-feed.ts:65 new EventSource(API_BASE + '/v1/danmaku?ids=…')，断开时 revalidateMe()（:82）。没有通用 SSE 事件总线。
- 弹窗/抽屉规范：eslint 禁止直接 import Semi 的 Modal/SideSheet，必须用 app/ui/shell 的 FormDialog/FormSheet（eslint.config.mjs:14-27）。

### 5.6 构建 / lint / typecheck

- npm run build = next build（prebuild 先跑 scripts/prepare-editor.mjs、prepare-jassub.mjs）。
- npm run lint = eslint .；npm run dev = next dev。
- 没有 typecheck 脚本；tsconfig 是 noEmit，可直接 npx tsc --noEmit，但仓库未定义该脚本。
- CI：.github/workflows/test.yml:26 跑 npm run build；desktop-publish.yml:41、release.yml:122 也跑 build。

---

## 6. 维度五：Phase 3 依赖拓扑、规模与风险

说明：本节是任务书 §3.5 要求的拆卡依据。交付内容限于依赖关系、规模与代价事实，不含实现步骤。

### 6.1 模块级依赖拓扑（无环的前提）

双向边存在，两个模块互为对方输入：

    notify ──► cluster
      authority.rs:357  读 cluster_state_read()
      authority.rs:415  state_has_fresh_quorum()
      authority.rs:416  state_monitoring_block_reason()
      observer.rs:9     cluster::SelfCheckState
      openid_sync.rs:292-300  cluster_state_read()
      watch_index.rs / worker.rs 读心跳中的节点能力位

    cluster ──► notify
      types.rs:70       心跳快照字段 notify: Option<NotifyLedger>
      status.rs:95      notify::cluster_changed() 唤醒
      fencing.rs:501-510 10 个 notify 能力位写入心跳
      membership/engine.rs:1463  forget_openid_tx（成员移除要清 openid）

其余边：cluster → config(110)/plugins(44)/storage(22)/webui(15)/history(5)；notify → events(71)/webui(56，仅测试)/storage(30)/config(9)。

结论（可直接用于拆卡）：只要 notify 与 cluster 被拆进不同 crate，就必然出现 crate 环。P3-01/P3-02 只能在「同一 crate 内先定接口」或「先抽公共 digest/heartbeat DTO」之间二选一。

### 6.2 规模对照

| 单元 | 生产码（去掉测试） | 测试 | 测试数 | 前端页面量 |
| --- | --- | --- | --- | --- |
| notify | ≈16,760 行 | 11,191 行 | 193 | 通知页 2,400 行 JS（3 模块） |
| cluster | ≈13,348 行 | 5,479 行 | 123 | 集群页 2,409 行 JS（5 模块） |
| bilistream webui | 17,193 行 JS + 2,785 行 HTML + 7,111 行 CSS | 无单测目录 | 0 | 6 Tab / 37 section |
| biliup app | 637 个 ts/tsx、28 个 page.tsx、lib 9,241 行 | — | — | 15 业务目录 / 10 侧栏项 |

### 6.3 前端叶子域（按证据可切分，行数取自 4.3）

共享底座必须先行（api/state/dom/format/events/dialog/tooltip/main = 1,925 行），其余 8 个域相互不 import（main.js:3-47 只在入口汇合）：

1. 总览与直播卡片 4,041 行（依赖 status/list/stream 三类 API 与 SSE status 事件）
2. 统计 2,161 行（uPlot 懒加载分块，唯一动态 import）
3. 集群 2,409 行（依赖 cluster/status、cluster/membership、SSE cluster）
4. 通知 2,400 行（依赖 /api/notify*，无专门 SSE 事件，走 status 刷新）
5. 设置 1,600 行（依赖 /api/config、storage/backup、安全改密）
6. 向导与裁剪 1,386 行（依赖 setup/qrcode、crop、时移）
7. 管理频道分区 840 行（依赖 manage/channels、areas）
8. 日志 431 行（依赖 /api/logs + live-events-view）
9. 公开状态页（独立入口 public-src 1,214 行 + public.css 322 行，服务端 5 条路由）

### 6.4 原生融合 vs 过渡方案的代价事实

| 事实 | 位置 | 对方案的约束 |
| --- | --- | --- |
| bilistream 前端 17,193 行原生 JS，无组件抽象 | 4.3 表 | 原生融合 = 逐页重写；没有可复用的 React 组件 |
| 唯一三方库 uPlot 1.6.32，biliup 也已依赖 uplot ^1.6.32 | webui/package.json:11-14、biliup/package.json | 统计图表可平移，不需要新依赖 |
| bilistream 产物按内容哈希挂在 /_assets/<hash>/ | webui/build.mjs:70-73、src/webui/static_assets.rs | 过渡方案可整目录塞进 biliup public/ 或独立端口，但要处理路由前缀与登录态 |
| bilistream SSE 是「唤醒后重取」5 类事件 | src/webui/events.rs:12-20、webui/src/js/events.js:57-76 | 平移需新增 SWR 侧刷新钩子；biliup 目前只有弹幕 EventSource |
| biliup 交互规范禁止直接 Semi Modal/SideSheet | eslint.config.mjs:14-27 | 裁剪/时移/二维码等弹窗必须走 FormDialog/FormSheet |
| biliup 权限点是固定 15 项枚举，前后端有对照测试 | use-me.ts:10-31（注释：后端 names_match_the_frontend_contract 会读该文件） | 新增转播/通知/集群权限点会同时改前端类型与后端枚举，无法只改一侧 |
| 静态导出，无 Node 运行时 | next.config.js:3 | 公开状态页/独立端口若要服务端渲染或读 cookie，需另起 axum 路由 |

### 6.5 风险清单（按证据）

1. crate 环：notify ↔ cluster 双向引用（6.1），任何「P3-01 独立 crate」设想都会编译不过。
2. 心跳线格式耦合：NotifyLedger 与 10 个能力位在心跳 DTO 里（cluster/types.rs:70-110），改字段即等于改集群线协议；旧节点靠 serde default 兼容（同处 #[serde(default)]）。
3. 成员移除跨模块事务：membership/engine.rs:1463 在同一事务里清 openid；拆库/拆 crate 会破坏事务边界。
4. SSE 语义差异：bilistream 是唤醒信号（events.rs:1、webui/src/js/events.js:1），biliup 是 SWR 轮询；直接搬会把「立即刷新」退化成最长一个轮询周期。
5. 权限矩阵双向锁：use-me.ts 的 Permission 枚举与后端 permissions.rs 有契约测试（use-me.ts:5-7），新增 relay 类权限点必须两边同步。
6. 前端零单测：webui/tests 不存在，只有 mock 手测脚本（4.6）；17k 行重写的回归只能靠人工/端到端。
7. 无 typecheck 脚本：biliup 只有 eslint + next build（5.6），类型错误靠 build 阶段暴露。
8. Phase 编号与既有计划不一致：INTEGRATION-PLAN/proposal.md:156 把 QQ 通知放 Phase 4、集群放 Phase 5、Phase 3 只做前端；本任务书把 notify/cluster 记作 P3-01/P3-02。命名冲突需在文档层统一。
9. 阶段性事实：Phase 2 已规划自己的 UI 事件总线（docs/work/PHASE2-PLAN/plan.md 第 1 条：STATUS/CONFIG/HOLODEX/HISTORY/CLUSTER），与 bilistream 的 src/webui/events.rs:12-20 同名同义；两套并存会出现重复总线。

---

## 7. 复现步骤（全部只读，可直接照抄）

    BASE=/home/<user>/.lody/repos/github---yayoinoyume---bilistream/worktrees/<SESSION_ID>
    cd "$BASE"
    timeout 20 git rev-parse HEAD                                   # 9fcf7cf6...
    timeout 30 wc -l $(find src/notify -type f -name '*.rs') | tail -1   # 27951
    timeout 30 wc -l $(find src/cluster -type f -name '*.rs') | tail -1  # 18827
    timeout 30 grep -rc '#[test]' src/notify --include='*.rs' | cut -d: -f2 | awk '{s+=$1} END {print s}'   # 193
    timeout 30 grep -rc '#[test]' src/cluster --include='*.rs' | cut -d: -f2 | awk '{s+=$1} END {print s}'  # 123
    timeout 20 wc -l webui/src/js/*.js | tail -1                    # 17193
    timeout 20 grep -c '\.route(' src/webui/server.rs               # 119
    timeout 20 grep -rhoE "'/api/[A-Za-z0-9/_.-]+" webui/src/js/*.js | sort -u | wc -l   # 82
    timeout 20 grep -n 'name = "native-tls"\|name = "openssl-sys"\|name = "lettre"' Cargo.lock   # 无输出
    timeout 20 grep -rn 'crate::cluster' src/notify | wc -l         # 63（含测试）
    timeout 20 grep -rn 'crate::notify' src/cluster | wc -l         # 17（含测试）

---

## 8. 没查到 / 不是代码事实的部分（UNKNOWN）

| 项 | 状态 |
| --- | --- |
| 真实 QQ 线上收发（网关订阅、C2C 频控、唤醒消息额度） | UNKNOWN：需要 AppID/AppSecret 与联网，本次未触网 |
| 真实多机集群联调（心跳超时、故障切换、成员加入/移除） | UNKNOWN：未启动任何进程 |
| 「微信扫码绑定」 | 不存在：全仓库 0 命中，只有 B 站扫码登录与 QQ 配对码绑定 |
| relay.* 权限 | 不存在：app/ 内 0 命中；实际为 15 个既有权限点 + fleet 字段 |
| bilistream webui 单元测试 | 不存在：webui/tests 目录缺失，package.json 的 test 脚本会失败 |
| biliup 前端 typecheck 命令 | 不存在：无脚本，仅 tsc 可手动执行 |
| 前端页面在 biliup 内挂载后的路由/权限点最终命名 | UNKNOWN：取决于实施时的 permissions.rs 改动，本次仅确认现状 |
| biliup 后端 341 处 route 注册中属于 /v1/relay/* 的数量 | UNKNOWN：Phase 2 尚在实施，当前仓库无需假定 |
