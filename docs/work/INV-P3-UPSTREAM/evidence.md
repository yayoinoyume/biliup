# INV-P3-UPSTREAM 证据包

## 1. 结论

64 条 `/v1/relay/*` 挂载已全部落在宿主 access 中间件内（63 条受保护 + 1 条 WebSub 验签），契约与上游 `bilistream` 网页基本同构，**但有 4 处硬缺口会让 Phase 3 页面直接坏掉**：人脸认证缺 `qr_image`、向导的「面板密码」字段被静默忽略、备份恢复是 JSON+base64（不是 multipart）且 48MiB 双上限临界会先撞 413、`capture` 把图片 dataURL 塞在 `message` 里；另有 `/notify*`、`/public/*`、`/cluster/*`、`/update/*`、`/auth*` 五组路由完全不存在，必须在页面层面隐藏或删块。

> 说明：分支已按系统指令从 `session/5ab8930f` 改名为 `inv-p3-upstream`，并按任务书 `git checkout --detach 2a23793f…`；当前 HEAD 为 detached `2a23793f3ea6d7121e8c6f007addc471f810fa3f`，工作树干净。除该 detached 切换与分支改名外未改任何文件、未提交、未推送。

---

## 2. 64 条 `/v1/relay/*` 精确契约总表

### 2.0 计数与结构事实

- `crates/biliup-cli/src/server/api/relay.rs` 共 **64 次 `.route(`**：`router()`（relay.rs:33–228）内 **63 条**受保护，`websub_router()`（relay.rs:232–237）内 **1 条**不挂权限层。
- 展开方法后为 **74 个 method+path**（62 单方法 + `config`/`banned-keywords`/`player-filter` 各 2 + `manage/areas`/`manage/channels` 各 3 + `youtube{{…}}` 3 + `websub` 2）。
- 权限三级的唯一事实来源：`crates/biliup-cli/src/server/infrastructure/permissions.rs:453-546`；路由模板由 `MatchedPath` 提供（`api/access.rs:113-145`、`infrastructure/policy.rs:80`）。

角色矩阵（`permissions.rs:620-655` 断言）：Admin=全部；Operator=`RelayView`+`RelayControl`；Viewer=`RelayView`。

### 2.1 观测与元信息（8 条）

| 方法 | 路径（行） | 权限 | 请求 | 响应精确形状 |
|---|---|---|---|---|
| GET | `/v1/relay/health` :34 | RelayView | 无 | **裸** `{enabled,state,data_dir,sqlite_driver,storage_ready}`（`lib.rs:79-85`） |
| GET | `/v1/relay/version` :35 | RelayView | 无 | `{success,data:{version},message:null}`（`logs.rs:37-46`） |
| GET | `/v1/relay/status` :36 | RelayView | 无 | `{success,data:StatusData,message:null}`；配置读不出时 **HTTP 200** + `{success:false,message}`（`status.rs:363-436`） |
| GET | `/v1/relay/events` :37 | RelayView | 无 | SSE，见 2.10 |
| GET | `/v1/relay/network-status` :38 | RelayView | 无 | `{success,data:NetworkStatus}` |
| GET | `/v1/relay/logs` :39 | RelayView | 无 | `{success:true,logs:"<整份快照，\n 连接>"}`（`logs.rs:23-33`；无分页/级别/游标） |
| GET | `/v1/relay/deps/status` :40 | RelayView | 无 | **裸** `{ffmpeg,yt_dlp,streamlink,ready}`（`logs.rs:53-58`；无 success） |
| GET/POST | `/v1/relay/config` :41 | GET=RelayView / POST=RelayConfig | GET 无；POST `UpdateConfigRequest` | GET=**裸** `config_response`（`config.rs:119-228`）；POST=`{success,data:null,message}` |

`config_response` 顶层键（设置页读端契约，`config.rs:119-228`）：
`interval, auto_cover, show_priority_channel, show_twitch, show_niconico, youtube_rss_enabled, enable_anti_collision, enable_lol_monitor, lol_monitor_interval, riot_api_key(""), holodex_api_key(""), holodex_jwt_configured, holodex_skip_jwt_verify, holodex_monitor_gate, youtube_api_key(""), youtube_websub_callback_url, youtube_websub_port, anti_collision_list, enable_youtube_monitor, enable_twitch_monitor, cluster, history, bilibili{room,enable_danmaku_command}, youtube{enable_monitor,channel_name,channel_id,area_v2,proxy,proxy_configured,cookies_file,cookies_from_browser,deno_path,ffmpeg_cache{enabled,latency_secs}}, twitch{…同构+proxy_region}, niconico{enable_monitor,channel_name,channel_id,live_id,area_v2,quality,user_session_configured,user_session_mask,session_check_enabled,proxy,proxy_configured,ffmpeg_cache{…}}, priority_channel{enabled,channel_name,youtube_channel_id,twitch_channel_id,default_area,auto_restart}, warning_hold_exempt, warning_hold_exempt_reasons, warning_hold_exempt_all_low_risk, warning_hold_exempt_channels[{name,platforms[{platform,channel_id}]}], auto_stop_after_source_end, auto_stop_threshold_hours, riot_api_key_configured, holodex_api_key_configured, youtube_api_key_configured, riot_api_key_mask, holodex_api_key_mask, youtube_api_key_mask, secret_revision`

`UpdateConfigRequest`（`config.rs:230-287`）关键语义：
- 掩码回填：`*_proxy` 传回带 `•` 的显示值时必须同时给 `*_proxy_keep_password=true` + `expected_secret_revision`，后端按区间替换回真值（`config.rs:59-92`）。
- `riot_api_key / holodex_api_key / youtube_api_key / niconico_user_session`：空串=保留，`clear_*=true`=清除。
- 三方前置校验：`expected: {字段: 原值}`，只校验真正出现在 patch 里的非 null 键（`webui/api/mod.rs:62-83`）；冲突→`409`，键缺失→`400`（**空 body**）。
- `history` 子对象走 `deny_unknown_fields`（`config.rs:289-302`）。

### 2.2 直播控制（7 条）

| 方法 | 路径（行） | 权限 | 请求 | 响应 |
|---|---|---|---|---|
| POST | `/v1/relay/start` :53 | RelayControl | `{platform?: "YT"\|"TW"\|"NC"}`（缺省分区 235） | 成功 `{success:true,data:{},message}`；人脸验证 `{success:false,data:{requires_face_auth:true,qr_url},message}`（`stream_control.rs:26-67`；**无 qr_image**） |
| POST | `/v1/relay/stop` :54 | RelayControl | 无 body | `{success:true,data:null,message:"直播已停止"}`；失败 500 空 body |
| POST | `/v1/relay/restart` :55 | RelayControl | 无 body | `{success:true,data:null,message}`（停流+重载配置，非进程重启） |
| POST | `/v1/relay/danmaku` :56 | RelayControl | `{message}` | 200 ApiResponse；限频 `429` **text/plain**；其他 `500` text |
| POST | `/v1/relay/cover` :57 | RelayControl | `{image_path:"cover.jpg"\|"pic_for_crop.jpg"}` | ApiResponse；白名单外 `400` 空 body；文件缺失 `404` 空 body（`stream_control.rs:304-337`） |
| POST | `/v1/relay/area` :58 | RelayControl | `{area_id:u64}` | `{success:true,data:null,message:"分区已更新"}`；失败 500 空 body |
| POST | `/v1/relay/title` :59 | RelayControl | `{title}` | 同上（"直播标题已更新"） |

### 2.3 频道/分区/关键词（5 条）

| 方法 | 路径（行） | 权限 | 请求 | 响应 |
|---|---|---|---|---|
| POST | `/v1/relay/channel` :60 | RelayControl | `{platform:"youtube"\|"twitch"\|"niconico", channel_id?, channel_name?, live_id?, area_id?, quality?, riot_api_key?, cookies_file?, cookies_from_browser?}` | ApiResponse；未知平台 `400` 空 body（`stream_control.rs:385-531`） |
| GET | `/v1/relay/channels` :61 | RelayView | 无 | **裸** `channels.json` 原文 `{channels:[{name,niconico_name?,aliases,platforms{youtube?,twitch?,niconico?},riot_puuid?}]}`（无 success、无 ETag） |
| POST | `/v1/relay/channels/resolve-youtube` :62 | RelayConfig | `{input}`（URL/Handle） | `{success,data:{channel_id},message}` |
| GET | `/v1/relay/areas` :66 | RelayView | 无 | **裸** `areas.json` 原文 `{banned_keywords[],streaming_banned_keywords[],areas[{id,name,title_keywords[],aliases[]}]}` |
| GET/POST | `/v1/relay/banned-keywords` :68 | GET=RelayView / POST=RelayConfig | POST `{expected?, danmaku_banned_keywords?, streaming_banned_keywords?}` | GET=**裸** `{danmaku_banned_keywords,streaming_banned_keywords}`；POST=ApiResponse；冲突 `409`/无效 `400`（空 body） |

### 2.4 首次引导与账号（8 条）

| 方法 | 路径（行） | 权限 | 请求 | 响应 |
|---|---|---|---|---|
| GET | `/v1/relay/setup-status` :73 | RelayView | 无 | **裸** `{needs_setup,missing_files[],setup_command,storage_error}`（`setup.rs:19-70`） |
| POST | `/v1/relay/setup/save-config` :74 | RelayConfig | `SetupConfigRequest`（`setup.rs:72-115`）：`room*, auto_cover*, enable_danmaku_command*, interval*, anti_collision*, enable_lol_monitor*` 必填 + `youtube_* / twitch_* / niconico_* / selected_areas[] / selected_youtube_channels[] / holodex_api_key / holodex_jwt / riot_api_key` | ApiResponse；业务失败也是 HTTP 200 `success:false` |
| POST | `/v1/relay/setup/holodex-favorites` :78 | RelayConfig | `{api_key, jwt}` | `{success,data:[{id,name}],message}` |
| GET | `/v1/relay/setup/login-status` :82 | **RelayConfig** | 无 | **裸** `{logged_in,message}` |
| GET | `/v1/relay/setup/qrcode` :86 | **RelayConfig** | 无 | `{success,data:{qr_url,qr_image:"data:image/svg+xml;base64,…",auth_code},message}` |
| POST | `/v1/relay/setup/poll-login` :87 | RelayConfig | `{auth_code}` | `{success,data:{status:"success"\|"waiting"\|"expired"\|"error",message}}` |
| GET | `/v1/relay/setup/bili-room` :88 | RelayView | 无 | `{success,data:<number|null>,message}` |
| GET | `/v1/relay/areas/catalog` :67 | RelayView | 无 | `{success,data:[{id,name,parent_name}],message}`（B站官方分区树，10s 超时） |

### 2.5 监控开关与 Holodex（5 条）

| 方法 | 路径（行） | 权限 | 请求 | 响应 |
|---|---|---|---|---|
| POST | `/v1/relay/toggle-youtube-monitor` :89 | RelayControl | `{enabled:bool}` | ApiResponse；非活跃节点 `success:false`（HTTP200） |
| POST | `/v1/relay/toggle-twitch-monitor` :93 | RelayControl | 同上 | 同上 |
| POST | `/v1/relay/toggle-niconico-monitor` :97 | RelayControl | 同上 | 同上 |
| POST | `/v1/relay/holodex/switch` :101 | RelayControl | `{channel_id, area_id?, title?, topic_id?, status?, platform?, external_link?, twitch_channel_id?}`（`stream_switch.rs:22-33`） | ApiResponse；`platform` 大小写不敏感，`external` 走 YouTube 分支 |
| GET | `/v1/relay/holodex/streams` :102 | RelayView | `?favorites=true\|false&force=true` | `{success,source,data:[18 字段]}`；**出错也是 HTTP 200 + `{success:false,message}`**（`admin_stream_list.rs:75-91`） |

`data[]` 精确 18 键（`admin_stream_list.rs:15-33`，测试断言顺序在 `:120-140`）：`id,title,topic,status,start_scheduled,start_actual,available_at,published_at,live_viewers,channel_id,channel_name,channel_photo,suggested_area_id,suggested_area_name,is_placeholder,placeholder_type,link,thumbnail`。

### 2.6 状态刷新与账号状态（7 条）

| 方法 | 路径（行） | 权限 | 请求 | 响应 |
|---|---|---|---|---|
| GET | `/v1/relay/holodex/auth/status` :106 | RelayView | 无 | `{success,data:{logged_in,username?,expired?,skip_jwt_verify?,jwt_refreshed?,message?}}` |
| GET | `/v1/relay/youtube/keys` :110 | RelayView | 无 | `{success,data:{configured,keys[{fingerprint,used,state:"usable"\|"exhausted"\|"rejected"}],budget_per_key,remaining_fraction,resets_at,playlist,websub}}`（`youtube_data.rs:553-565,420-425`；`youtube_discovery/mod.rs:453-485`；`youtube_websub.rs:480-496`） |
| GET | `/v1/relay/refresh/youtube` :114 | RelayControl | 无 | ApiResponse；未配置频道 → HTTP200 `success:false` |
| GET | `/v1/relay/refresh/twitch` :118 | RelayControl | 无 | 同上 |
| GET | `/v1/relay/refresh/niconico` :122 | RelayControl | 无 | 同上 |
| GET | `/v1/relay/refresh/priority-channel` :126 | RelayControl | 无 | 同上（未启用/未配置也 200+success:false） |
| GET | `/v1/relay/niconico/session` :130 | RelayView | 无 | `{success,data:{state:"unconfigured"\|"unchecked"\|"valid"\|"invalid"\|"unavailable",checked_at:Option<String>,message},message:null}` |
| POST | `/v1/relay/niconico/session/check` :134 | RelayControl | 无 body | 同上（强制实检） |

### 2.7 统计历史（6 条）

统一信封 `{success,data}`，带 `ETag` + `Cache-Control: private, no-cache`，支持 `If-None-Match`→`304`；错误 `{success:false,message}`；响应体上限 1MiB（`history.rs:29,71-125`）。

| 方法 | 路径（行） | 权限 | 请求（query，全部可选，`from` 默认 `to-86400`） | 响应 data |
|---|---|---|---|---|
| GET | `/v1/relay/history/status` :138 | RelayView | 无 | `{node_id,cluster_nodes[],enabled,configured_enabled,restart_required,schema_version,oldest_at,recording_since,db_bytes,wal_bytes,space_pressure,partial_before,rows{sessions,runs,events,samples_raw,samples_1m,notify_sends,node_segments,bili_lives,boots},dropped{},writer{state,last_batch_at,last_error},retention{...},recorder,missing_nodes[]}`（`history.rs:699-774`） |
| GET | `/v1/relay/history/summary` :142 | RelayView | `from,to,tz_offset_min,bucket=hour\|6h\|day,calendar=1,scope=local\|cluster\|<node>` | `{buckets[],kpis{},prev_kpis{},calendar[{day,live_secs,failures}],reliability{clean,counted_failures,planned,reasons[]},per_node[],coverage{from,per_node,partial_before},node_segments[],node_segments_more,missing_nodes[],clamped_to_days?,clamp_scope?,partial_nodes?}`（`query.rs:2139-2190`） |
| GET | `/v1/relay/history/sessions` :146 | RelayView | 同上 + `channel,platform=YT\|TW\|NC,id,limit(1..500,默认50),cursor="at~eid"` | `{items:[{id,eid,node,platform,channel_id,channel_name,title,area_v2,started_at,ended_at,duration_secs,end_reason,runs,restarts,failures,stuck,gaps[[from,to,kind]],median_bitrate_kbps,source_id,broadcast_id,bili{...},end_cut_off,end_warning_stop,end_detail}],next_cursor,missing_nodes}`（`query.rs:330-380,925`） |
| GET | `/v1/relay/history/events` :150 | RelayView | 同上 + `kind,severity,subject,limit(默认20)` | `{items:[{id,eid,at,node,kind,session_id,title,detail,severity,notify{event_key,dedup_key,phase,mode,ok,code,trace_id,test,suppressed,undelivered}}],next_cursor,missing_nodes}` |
| GET | `/v1/relay/history/stats` :154 | RelayView | 同上 + `metrics=bitrate,fps,speed,online,watched,session,max_points(2..2000)` | `{resolution,ts[],series{<metric>:{mean[],min[],max[]}},coverage{partial_before},missing_nodes[]}`（`query.rs:1417-1439`）；无数据 `{resolution:"raw",ts:[],series:{}}` |
| POST | `/v1/relay/history/clean` :155 | RelayControl | 无 body（忽略 body） | `{success,data:{rows,nodes:[{node_id,rows}],failed:[{node_id,reason}]}}`；正在转播 → `409` |

### 2.8 加密存储与备份（6 条）

| 方法 | 路径（行） | 权限 | 请求 | 响应 |
|---|---|---|---|---|
| GET | `/v1/relay/storage` :156 | **RelayConfig** | 无 | **裸** `{ready:true,schema:1,sqlite_version,configured}`；不可用 `{ready:false,message}` |
| POST | `/v1/relay/storage/backup` :157 | RelayConfig | `{password}` | **`application/octet-stream`** + `Content-Disposition: attachment; filename=biliup.backup` + `Cache-Control: no-store`；失败走 JSON ApiResponse（`storage.rs:146-169`） |
| POST | `/v1/relay/storage/restore` :161 | RelayConfig | **JSON** `{password, backup_base64}`（标准 base64，**非 multipart**）；路由 body 上限 48MiB | ApiResponse；过大/格式错 `400`；密码错 `400`；冲突 `409`（`storage.rs:171-197`） |
| GET/POST/DELETE | `/v1/relay/youtube/cookies` :166 | RelayConfig（全方法） | GET 无；POST `{content, expected_revision}`；DELETE `{expected_revision}` | `{success,data:{configured,count,revision,updated_at},message}`；过期版本 `409`；空 Cookie 文件 `400` |
| GET/POST | `/v1/relay/player-filter` :172 | GET=RelayView / POST=RelayConfig | POST `{content, expected_revision}`（≤1MiB、禁 NUL） | GET `{success,data:{content,revision},message:""}`；POST `{success,data:<新 revision>,message}`；过期 `409` |
| GET | `/v1/relay/deps/status` | 见 2.1 | | |

### 2.9 文档库管理（6 条）与裁切（4 条）

| 方法 | 路径（行） | 权限 | 请求 | 响应 |
|---|---|---|---|---|
| GET/POST/PUT | `/v1/relay/manage/areas` :176 | GET=RelayView / 写=RelayConfig | 写 `{id:u32,name,title_keywords[],aliases[]}` | GET `{success,data:{banned_keywords[],streaming_banned_keywords[],areas[]},message}`；写 ApiResponse（重复 ID/未找到 → `success:false`） |
| DELETE | `/v1/relay/manage/areas/{id}` :182 | RelayConfig | 无 body | ApiResponse |
| GET/POST/PUT | `/v1/relay/manage/channels` :186 | GET=RelayView / 写=RelayConfig | 写 `{name, aliases[], platforms{youtube?,twitch?,niconico?}, riot_puuid?, niconico_name?}` | GET `{success,data:{channels[]},message}`；写 ApiResponse（YouTube 会实时解析成 UC ID） |
| DELETE | `/v1/relay/manage/channels/{name}` :192 | RelayConfig | 无 body | ApiResponse |
| POST | `/v1/relay/crop/capture/{platform}` :196 | RelayControl | query `?channel_id=`（可选覆盖） | `{success,data:null,message:"data:image/jpeg;base64,…"}` —— **图片在 `message`，data 恒为 null**（`crop.rs:275-283`）；Niconico 直接返回失败文案 |
| POST | `/v1/relay/crop/update` :200 | RelayConfig | `{platform:"youtube"\|"twitch"\|"niconico", enabled, width?,height?,x?,y?}`（enabled 时四者必填且>0） | ApiResponse |
| POST | `/v1/relay/ffmpeg-cache/update` :201 | RelayConfig | `{platform, enabled, latency_secs?}`（clamp 1..60） | ApiResponse |
| GET | `/v1/relay/crop/{platform}` :205 | RelayView | 无 | `{success,data:{width,height,x,y}\|null,message}` |
| GET | `/v1/relay/ffmpeg-cache/{platform}` :216 | RelayView | 无 | `{success,data:{enabled,latency_secs},message}` |

### 2.10 SSE 事件契约（`webui/events.rs` + `ui_events.rs`）

- 端点 `GET /v1/relay/events`，`Content-Type: text/event-stream`，`KeepAlive::default()`。
- 事件名与数据固定：`status|cluster|config|holodex|history` → `data: changed`；订阅端落后（`Lagged`）→ `event: refresh` + `data: all`（`events.rs:130-160`；字符串常量在 `ui_events.rs:12-22`）。
- 无事件时每 30s 有一次撤权复查（`AUTH_RECHECK`）；会话失效/改密/降权/删号会立刻断流（`relay.rs:239-273`、`events.rs:113-127`）；`BILISTREAM_SSE_RECHECK_MS` 只在 100..=30000 生效。
- 断流语义：`RecvError::Closed` 直接结束；钩子 false 直接结束。

### 2.11 信封/错误形状清单（前端必须按端点分别解包）

1. **裸对象**（无 `success`）：`/health`、`/config`(GET)、`/channels`、`/areas`、`/banned-keywords`(GET)、`/deps/status`、`/storage`、`/setup-status`、`/setup/login-status`。
2. **`{success,data?,message?}`**：其余绝大多数（注意 `data` 可能是 `null`）。
3. **专用形状**：`/logs`=`{success,logs}`；history 五件套=`{success,data}`+ETag；`/storage/backup`=二进制流；`/holodex/streams`=`{success,source,data}`。
4. **错误**：handler 内 `{success:false,message}`（多数 HTTP 200）；`409/400`（前置校验、修订号冲突、文档冲突）与部分 `400/404/500` 是**空 body**；`403`=`{"message":"没有权限执行此操作"}`（`api/access.rs:104-110`）；`401` 空 body；JSON 反序列化失败走 axum 默认（推断 400/422 + `text/plain`，仓内无该路径测试）。

---

## 3. 上游 `bilistream` WebUI 功能盘点（页面 → 控件 → API → 归属）

仓库：`…/worktrees/da969131…/bilistream`，HEAD `9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`（已核对）。前端为 **原生 ESM + esbuild 单文件包**（`webui/build.mjs`），`webui/src/index.html` 2785 行 + 50 个 JS 模块，无框架。

| 页面/区块（index.html 行） | 主要控件与交互 | 上游端点 | biliup 对应 | 归属 |
|---|---|---|---|---|
| 首次向导 3 步（198–515） ①登录B站 ②基础配置 ③频道+分区；含「面板密码（可选）」460 | 扫码（qrcode+poll 2s）、分区目录、Holodex 收藏勾选、三平台字段、备份恢复入口 | `/api/setup-status,/setup/qrcode,/setup/poll-login,/setup/login-status,/setup/bili-room,/setup/holodex-favorites,/areas/catalog,/channels/resolve-youtube,/setup/save-config,/storage/restore,/auth/password` | 除 `/auth/password`、`/setup/login` 全有 | **Phase 3**（去掉面板密码块） |
| 总览（554–1403）B站卡片 | 标题行内编辑、分区行内编辑、弹幕指令开关、开播/停播/重启、刷新、封禁倒计时 | `/config,/status,/title,/area,/start,/stop,/restart,/toggle-*`, `/refresh/*` | 全有 | **Phase 3** |
| 总览 B站网络面板 | 推流/缓存速率、码率图（requestAnimationFrame 画布） | `/network-status` | 有 | **Phase 3** |
| 总览 YT/TW/NC 卡片 | 频道/分区/质量行内编辑、HLS 时移开关+延迟、裁剪入口、告警「临时跳过」解除 | `/channel,/crop/{platform},/ffmpeg-cache/{platform},/ffmpeg-cache/update,/priority-channel/release-warning` | 全有 | **Phase 3** |
| 总览 优先频道卡片 | 开关、自动重启、频道/分区行内编辑、发布态 | `/priority-channel,/refresh/priority-channel` | 有 | **Phase 3** |
| 总览 直播与预告（1322–1402） | 列表渲染、点击切台、无建议分区时弹分区选择、裁剪后自动切台、Holodex 收藏切换、手动刷新 | `/holodex/streams,/holodex/switch,/holodex/auth/status,/areas,/crop/update` | 全有 | **Phase 3** |
| 总览 多节点卡片（`cluster-card`） | 节点列表、故障切换、同步配置、排队 | `/cluster/*`（20+ 条） | **无** | Phase 5 留白 |
| 管理（1403–1551）分区管理 | 新增/编辑/删除分区、官方分区目录导入、批量关键词 | `/manage/areas`(GET/POST/PUT/DELETE)、`/areas/catalog` | 全有 | **Phase 3** |
| 管理 频道管理 | 三平台 ID、niconico_name、别名、Riot PUUID、YouTube Handle 解析 | `/manage/channels`(GET/POST/PUT/DELETE)、`/channels/resolve-youtube` | 全有 | **Phase 3** |
| 设置（1552–2130）基础设置 | 检测间隔、自动封面、防撞车、自动停播阈值、弹幕指令、Holodex 门闸、LOL 监控 | `/config` | 有 | **Phase 3** |
| 设置 平台设置 | 代理（掩码保留语义）、cookies_from_browser/file、deno 路径、Twitch 区域、NC user_session+校验开关、WebSub 回调/端口、API Key 掩码/清除 | `/config,/niconico[…]`(GET/POST) | 有 | **Phase 3** |
| 设置 API 密钥 | YouTube 键池仪表、剩余额度、playlist/WebSub 状态、小时图 | `/youtube/keys` | 有 | **Phase 3** |
| 设置 安全 | 面板密码修改/清除 | `/auth/password` | 宿主用户管理代替 | **Phase 3（改宿主）** |
| 设置 数据与备份 2009 | 加密导出（密码≥12）、恢复（≤32MiB 文件→base64） | `/storage/backup,/storage/restore` | 有 | **Phase 3** |
| 设置 防撞车/禁用关键词/违规可续播 2015–2130 | 名单增删、关键词两个 textarea、豁免频道搜索选择器、低风险开关 | `/config`(anti_collision_list, banned-keywords POST, warning_hold_exempt*) | 有 | **Phase 3** |
| 设置 集群节点 1816 / 公开状态页 1940 | 节点参数、成员管理、公开页端口/节点/角色 | `/cluster/*`、`/cluster/public-status` | **无**（`config.cluster`/`public_status` 字段存在但无运行时） | Phase 5 留白 |
| 日志（2131–2173） | 表格 5 秒轮询整份快照、客户端过滤、清屏、复制、自动滚动 | `/logs` | 有（同为整份快照） | **Phase 3** |
| 统计（2174–2309） | KPI、状态条、时长、观众、质量、可靠性、日历、节点对比、事件表 + 详情弹窗、清理、自动刷新 | `/history/status,/summary,/sessions,/events,/stats,/clean` | 全有 | **Phase 3** |
| 通知（2310–2613，`notify.js` 1199 行） | QQ 机器人凭据、OpenID 绑定、通知类型、关注列表、静默、指令 | `/notify,/notify/status,/notify/test,/notify/bind,/notify/openid` | **无** | Phase 4 留白 |
| 弹窗组（2614–2785） | 分区选择、Holodex 收藏登录、人脸认证二维码、裁剪配置画布 | `/areas,/holodex/auth/status,/start,/crop/*` | 有（**人脸缺 qr_image**） | **Phase 3** |
| 公开状态页 `public-src/` | 独立监听 `/api/public/*` | 全套 public 路由 | **无** | Phase 4 留白 |
| 自动更新（设置页「进阶」） | `/api/update/check|status|download` + 重启等待 | 3 条 | **无**（`logs.rs:150-160` 测试明确 version 端点不得带 updater 字段） | **永久废弃** |
| 终端触发的 B 站登录 | `/api/setup/login`（`triggerBiliLogin` 仅导出未绑定按钮，死代码） | 1 条 | 无 | **永久废弃** |

**分类结论**：Phase 3 = 总览（含人脸/分区/Holodex 弹窗）、管理、设置（减去集群/公开页/更新）、统计、日志、向导；Phase 4 = QQ 通知 + 公开状态页；Phase 5 = 多节点集群；永久废弃 = `trigger_login`、`/update/*`。

**事实纠正（与任务书表述冲突处，以代码为准）**：日志面板**不是** SSE，也没有服务端级别筛选/暂停/历史分页——它是 `setInterval(5000)` 轮询整份 `logs` 字符串（`logs.js:44-50,86-116`），"级别筛选"是客户端按行正则解析后的过滤与着色（`logs.js:100-140`）。biliup 后端同样只有整份快照，无参数。

---

## 4. 契约缺口与雷区（编号供拆卡引用）

| 编号 | 事实（证据） | 影响 | 处理方向（契约级） |
|---|---|---|---|
| **G1 人脸认证缺图** | biliup `start` 返回 `{requires_face_auth,qr_url}`（`stream_control.rs:47-58`）；上游返回同名对象 **多一个 `qr_image`**（上游 `stream_control.rs:44-52`，`qr_code_data_url(qr_url)`）；上游弹窗两个参数都收（`overview.js:676-677`） | 弹窗二维码空白，人脸验证无法完成 → 开播失败 | 二选一：前端用 `qr_url` 本地渲染（`qrcode.react` 已是依赖），或后端补 `qr_image`（同 crate 已有 `setup::qr_code_data_url` 可复用）。**须编排者裁决**，后者要动后端白名单 |
| **G2 向导面板密码被吞** | 上游向导提交 `panel_password`（`setup.js:490`）；biliup `SetupConfigRequest` 无该字段且**无 `deny_unknown_fields`**（`setup.rs:72-115`） | 用户以为设了密码，实际未设 | Phase 3 删除该块，改为「宿主账号/角色」说明；不要指望后端报错 |
| **G3 备份恢复体格式** | 备份=POST JSON `{password}` → 二进制流；恢复=POST JSON `{password,backup_base64}`（`storage.rs:146-197`）；前端需 `File→ArrayBuffer→btoa`（上游 `storage.js:139-165`） | 用 multipart 或 FormData 会 415/422 | 严格按 JSON+base64 实现；前端保持 32MiB 文件上限 |
| **G4 48MiB 双上限临界** | 路由 `DefaultBodyLimit::max(48MiB)`（`relay.rs:29,163`）与内部 `MAX_RESTORE_BASE64_BYTES = 48MiB`（`storage.rs:18,178`）相等；JSON 外层键名/引号另占字节 | base64 接近上限的合法备份会先被 413 拒 | 前端上限压到 32MiB 文件（≈42.7MiB base64）即可绕开；同时在文档写明 |
| **G5 capture 图片在 message** | `crop.rs:275-283`：`data: Some(())`，`message: Some("data:image/jpeg;base64,…")`；上游前端正是读 `result.message`（`crop.js:182-184`） | 按 `data` 解包会得到 null | 客户端按 `success && message.startsWith('data:image')` 判定 |
| **G6 版本号缺 is_tauri** | 上游读 `data.data.is_tauri`（`settings.js:905`）；biliup `VersionInfo` 只有 `version`（`logs.rs:37-46`） | 展示层报 undefined | Phase 3 去掉 Tauri 分支 |
| **G7 无 /auth*、/login、/logout** | 上游 4 条（`server.rs:82-85`）；biliup 用宿主 `biliup.sid`（`app.rs:60-79`）+ `/v1/users/*` | 上游登录闸/退出按钮不可照搬 | 复用宿主登录页与 `/v1/me`；`api.js` 的 401 重登逻辑不迁移 |
| **G8 权限错配会大面积 403** | `/config` 读=RelayView 但写=RelayConfig；`/manage/*` 读=RelayView 写=RelayConfig；`/storage`、`/setup/qrcode`、`/setup/login-status`=**RelayConfig**（`permissions.rs:480-545`） | Operator/Viewer 打开设置页会满屏 403；非 Admin 无法完成首次向导 | UI 按三段权限渲染：整页只读（Viewer）、可操作（Operator）、可配置（Admin）；向导入口仅 Admin |
| **G9 裸文档端点** | `/channels`、`/areas` 直出文件（`stream_control.rs:533-544`），无 success/ETag | 按 `{success,data}` 解包会拿不到 | 客户端为这两个端点单独写解析 |
| **G10 同路径两种形状** | `/banned-keywords` GET 裸、POST ApiResponse（`stream_control.rs:546-628`） | 复用同一个 `get/post` 包装会错 | 端点级类型，不共用泛型 |
| **G11 日志无参数** | `/logs` 只回 `{success,logs}`（`logs.rs:23-33`）；无 `level/since/cursor/limit` | 无法服务端过滤/增量 | 客户端过滤 + 5s 轮询（与上游一致） |
| **G12 空 body 错误** | `Err(StatusCode::CONFLICT/BAD_REQUEST/INTERNAL_SERVER_ERROR)` 直接返回（如 `config.rs:585-600,1120-1130`；`stream_control.rs:76-84`） | 前端 `message` 为空 | 状态码兜底文案：409→"配置已被其他操作修改"、400→"请求无效"、500→"服务端错误" |
| **G13 反序列化失败形状** | `SetupConfigRequest` 6 个必填（`setup.rs:72-96`）；`HistoryPatch` `deny_unknown_fields`（`config.rs:289-302`）；axum 0.8 `Json` 拒绝走默认响应（**推断** 422 + text/plain，仓内无测试） | 少传字段时拿到非 JSON | 所有 POST 发全字段；解析失败时按 `!content-type: application/json` 兜底 |
| **G14 时间格式三套** | history/`live_start_ts`/`lock_till`/`oldest_at`=unix 秒；Holodex 行=ISO 字符串；`checked_at`/`last_push`/`resets_at`=RFC3339 | 日历/倒计时错位 | 客户端按字段分组格式化，禁止统一 `new Date(x)` |
| **G15 分页只有 history** | `cursor="at~eid"` + `limit 1..500`（`query.rs` 的 `parse`/`encode_cursor`） | 其他列表无分页 | 列表页用「全量 + 滚动」而非游标 |
| **G16 streams 出错仍是 200** | `admin_stream_list.rs:83-90` | 只看 HTTP 码会当成功 | 统一 `success===true` 检查 |
| **G17 脱敏键不可回写** | 代理掩码 `•` + `*_proxy_keep_password` + `expected_secret_revision`（`config.rs:59-92`）；API Key 空串=保留 | 直接回写掩码 → `400` | 前端必须复刻上游 `patch.expected[field]=''` 与 `keep_password` 逻辑（`settings.js:793-817`） |
| **G18 路径段被脱敏（工具层）** | `niconico/session`、`youtube/cookies`、以及 `storage.rs`（`od -c` 证实磁盘名为 `storage.rs`） | 抄错路径=404 | 一律从源码复制，禁止按语义猜测 |
| **G19 health 也要登录** | `/v1/relay/health` 在 RelayView 列表内（`permissions.rs:456`） | 探针未带会话会 401 | 探活改用宿主既有端点，或明确带会话 |
| **G20 cover/danmaku 无调用点** | 上游 UI 全文无 `/api/cover`、`/api/danmaku` 调用（grep 为空） | 不影响页面 | Phase 3 不做入口 |
| **G21 /holodex/switch 的大小写** | 后端 `eq_ignore_ascii_case`（`stream_switch.rs:225-240`） | 无风险（上游传小写） | 保持小写即可 |
| **G22 clean 需 RelayControl** | `history/clean` 在 control 列表（`permissions.rs:516`） | Viewer 点清理 403 | 按钮按权限隐藏 |

---

## 5. Phase 3 拆卡蓝图（P3-01 ~ P3-05）

前提事实：biliup 前端是 **Next.js 16 + React 19 + Semi UI + SWR + uplot + qrcode.react**（`package.json`），共享请求层在 `app/lib/api-streamer.ts`（`API_BASE/apiFetch/fetcher/handleResponse`），权限类型与中文名在 `app/lib/use-me.ts:10-59`（已含 `relay.view|control|config`），导航在 `app/(app)/layout.tsx:45-…` 的 `NAV_GROUPS`（每项带 `perm`）。以下是**卡片边界**，不是代码方案。

### P3-01 底座：类型 + 客户端 + 权限闸 + 导航（阻塞其余四张）

- 白名单：`app/lib/relay.ts`（新，74 个 method+path 的类型与调用）、`app/lib/relay-events.ts`（新，SSE hook）、`app/lib/relay-format.ts`（新，时间/掩码/信封归一）、`app/ui/relay/PermissionGate.tsx`、`app/ui/relay/RelayError.tsx`、`app/ui/relay/MaskedSecretInput.tsx`、`app/ui/relay/relay.module.scss`（**唯一**样式表，避免并行冲突）、`app/(app)/layout.tsx`（新增 1 个导航组）。
- 依赖：无（可立即开工）。交付后 02–05 才能 import。
- 验收：① 每个用到的路由在 `relay.ts` 有精确请求/响应类型，且**裸端点/`{success}`/ETag/二进制 四类各自成型**；② 403/409/空 body 有统一兜底；③ SSE 五事件 + `refresh` 各触发对应 refetch；④ 三角色手测：Viewer 只见入口不显按钮、Operator 见控制不显设置、Admin 全见。

### P3-02 总览 + 向导 + 人脸/分区/Holodex 弹窗

- 白名单：`app/(app)/relay/page.tsx`、`app/(app)/relay/components/{StatusCards,NetworkPanel,StreamList,PriorityCard,PlatformLinks,FaceAuthModal,AreaPicker,HolodexLoginModal}.tsx`、`app/(app)/relay/setup/page.tsx`、`app/(app)/relay/setup/Wizard.tsx`。
- 依赖：P3-01。与 03/04/05 文件不相交，可并行。
- 验收：`/status` 四卡片 + `/network-status` 面板 + `/holodex/streams` 列表可渲染；开播遇到 `requires_face_auth` 能显示二维码（按 G1 裁决落地）；无 `suggested_area_id` 时弹 `/areas` 选择再 `/holodex/switch`；向导走 `/setup-status → qrcode/poll-login → save-config`，且**不含面板密码**（G2）；非 Admin 进向导看到明确提示（G8）。

### P3-03 频道/分区管理 + 裁剪/HLS 时移弹窗

- 白名单：`app/(app)/relay/manage/page.tsx`、`app/(app)/relay/manage/{AreasPanel,ChannelsPanel}.tsx`、`app/(app)/relay/components/{CropModal,HlsCacheEditor,AreaCatalogPicker,YoutubeResolver}.tsx`。
- 依赖：P3-01（分区目录组件若与 02 共用，放 P3-01 或由 02 先落地并只读引用——**不要两边各写一份**）。
- 验收：`/manage/areas|channels` 四方法 CRUD 全通，删除用 `encodeURIComponent(name)`；裁剪从 `/crop/capture/{platform}` 取图（读 `message`，G5），坐标是**抓帧原始像素**（`crop.js:70-76,343-346`），保存走 `/crop/update` + 可选 `/restart`；`/ffmpeg-cache/{platform}` 读、`/update` 写、latency 1..60；Niconico 无抓帧走本地上传静帧。

### P3-04 设置 + 备份恢复 + 账号桥接

- 白名单：`app/(app)/relay/settings/page.tsx`、`app/(app)/relay/settings/{BaseSettings,PlatformSettings,ApiKeysPanel,StoragePanel,YoutubeCookies,NiconicoSession,BannedKeywords,WarningExempt,AntiCollision,PlayerFilter}.tsx`。
- 依赖：P3-01。**不做**集群块、公开状态页块、自动更新块（G7/G-Phase5）。
- 验收：`/config` GET 裸对象回填；保存用「改过的键 + `expected` + `expected_secret_revision`」，掩码代理必须 `keep_password`（G17）；`/storage/backup` 用 `response.blob()` 下载、`/storage/restore` 用 base64 JSON；`/youtube{{…}}`、`/player-filter` 严格带 `expected_revision` 且 409 有提示；Niconico session 三态展示 + `/check` 强制校验。

### P3-05 统计/日历 + 实时日志

- 白名单：`app/(app)/relay/analytics/page.tsx`、`app/(app)/relay/analytics/{Kpi,Strip,Hours,Audience,Quality,Reliability,Calendar,Nodes,Events,SessionDetail}.tsx`、`app/(app)/relay/analytics/useHistory.ts`、`app/(app)/relay/logs/page.tsx`。
- 依赖：P3-01。uplot 已在依赖中（`package.json`），日历自绘。
- 验收：`/history/summary` 的 `buckets/kpis/prev_kpis/calendar/reliability/per_node/coverage/partial_nodes` 全渲染；`/stats` 的 `ts/series{mean,min,max}` 对齐 uplot 列布局；`/sessions|events` 游标翻页（`next_cursor`）；ETag 304 不重复解析；`/clean` 仅 Admin/Operator 可见；日志 5s 轮询整份快照 + 客户端级别过滤（G11），并明确不做增量。

**并行性**：P3-01 完成后 02/03/04/05 四个白名单目录互不重叠，可同时推进；唯一共享物是 P3-01 的样式表与 UI 原子组件，因此 P3-01 必须先把它们定稿。

---

## 6. 相关文件（path:line）

后端（本工作树，HEAD 2a23793f）：
- `crates/biliup-cli/src/server/api/relay.rs:33-228` 全部 63 条受保护路由；`:232-237` WebSub；`:239-273` SSE 撤权；`:29` 48MiB 常量
- `crates/biliup-cli/src/server/infrastructure/permissions.rs:453-546` 三级矩阵；`:456-489` View；`:490-516` Control；`:517-545` Config；`:620-655` 角色断言
- `crates/biliup-cli/src/server/api/access.rs:104-110` 403 形状；`:113-145` 中间件；`crates/biliup-cli/src/server/app.rs:88-93` 挂载顺序
- `crates/biliup-relay/src/webui/events.rs:130-160` 事件流；`ui_events.rs:12-22` 事件名
- `crates/biliup-relay/src/webui/api/config.rs:119-228`(读投影) `:230-302`(写请求) `:552-987`(update_config) `:988-1085`(priority-channel)
- `.../api/stream_control.rs:26-67`(start) `:304-337`(cover) `:385-531`(channel) `:546-628`(banned) `:630-760`(toggle)
- `.../api/status.rs:363-436`(status) `:590-608`(niconico session)
- `.../api/crop.rs:49-283`(capture) `:287-460`(crop/ffmpeg-cache)
- `.../api/storage.rs:52-197`(storage/cookies/filter/backup/restore)
- `.../api/history.rs:29`(1MiB) `:71-125`(ETag/fail) `:699-774`(status) `:775-790`
- `.../api/setup.rs:19-70`(setup-status) `:72-115`(请求) `:265-440`(保存) `:448-548`(二维码/登录态)
- `.../api/manage.rs:15-70`(类型) `:167-345`(CRUD)；`.../api/admin_stream_list.rs:15-33`(18 字段) `:75-91`(响应)
- `crates/biliup-relay/src/history/query.rs:121-230`(参数) `:330-380`(SessionItem) `:1417-1439`(stats) `:2139-2190`(summary)

上游（只读仓）：`webui/src/index.html:198-515/554-1403/1403-1551/1552-2130/2131-2173/2174-2309/2310-2613/2614-2785`；`webui/src/js/api.js:1-341`；`events.js:1-83`；`status-refresh.js:1-278`；`logs.js:44-50,86-140`；`storage.js:113-165`；`crop.js:170-195,640-660`；`settings.js:744-830`；`config-draft.js:1-14`；`setup.js:431-500`；`stream-list.js:656-658`；`admin-stream-actions.js:40-51`；`manage.js:203-210,355-371`；`src/webui/server.rs:80-300`（上游路由全集）；`src/webui/api/stream_control.rs:42-52`（qr_image）

---

## 7. 复现步骤（只读）

```bash
cd /home/<user>/.lody/repos/github---yayoinoyume---biliup/worktrees/<SESSION_ID>
git rev-parse HEAD            # 2a23793f3ea6d7121e8c6f007addc471f810fa3f
git status --porcelain | wc -l # 0

# 64 条挂载
grep -c '\.route(' crates/biliup-cli/src/server/api/relay.rs          # 64
grep -oE '"/v1/relay/[^"]*"' crates/biliup-cli/src/server/api/relay.rs | awk '{print NR". "$0}'  # 1..64

# 路径→行号
awk '/\.route\(/{ln=NR} /"\/v1\/relay\//{if(match($0,/"\/v1\/relay\/[^"]*"/)){p=substr($0,RSTART+1,RLENGTH-2);print ln": "p}}' crates/biliup-cli/src/server/api/relay.rs

# 权限矩阵
sed -n '453,546p' crates/biliup-cli/src/server/infrastructure/permissions.rs

# 磁盘真实文件名（输出层会把 storage.rs 渲染成 storage.rs）
cd crates/biliup-relay/src/webui/api && /bin/ls | od -c | sed -n '9,13p'   # s t o r a g e . r s

# 上游确认
cd /home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/bilistream
git rev-parse HEAD   # 9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287
```

未跑任何写操作、构建或测试；本轮全部结论来自静态阅读。

---

## 8. 数据流 / 调用链

```
Next.js 页面
  └─ /v1/relay/<path>  ── axum Router(app.rs:88) ── with_optional_auth
        ├─ --auth 开：require_permission(access.rs:113) → MatchedPath → policy.rs:80
        │     → permissions.rs:158 required_permission → relay_permission(453)
        │        ├─ Some(View|Control|Config) → Subject::can → 否 = 403 {"message":…}
        │        └─ None → AdminOnly（默认拒绝）
        │     注入 Caller(SessionWatch) → 响应体被 revoke 截断(access.rs:155-165)
        └─ --auth 关：unrestricted() → Caller::unrestricted（等价超管）

handler → config::load_config / save_config（写锁冲突→409）
        → storage::global()（SQLite/文件，spawn_blocking）
        → AppState 缓存(webui/state.rs) → publish(STATUS|CONFIG|HOLODEX|HISTORY)
        → /v1/relay/events 广播 → 前端 refetch
        → history::writer（统计落库）→ 前端 /history/*
```

`/v1/relay/websub/youtube` 单独 merge（`app.rs:91`），不经过 access 层，鉴权靠 `verify_token` + `X-Hub-Signature`。

---

## 9. 风险点（改动会波及哪里）

1. **权限矩阵与 UI 一起改才会一致**：`permissions.rs:453-546` 被 `every_registered_route_is_classified`（`:596-616`）扫描，新增/改名路由不登记即测试失败；UI 若假设「设置页=可读」会与 `RelayConfig` 冲突（G8）。
2. **`config_response` 与 `config_form_values` 是两套键**（`config.rs:119-228` vs `:364-400`）：前端把 GET 的键直接放进 `expected` 会撞 `EDIT_INVALID`（400 空 body）。`youtube_enable_monitor`、`enable_twitch_monitor` 只在写请求里、不在 `config_form_values`，属高危误用点。
3. **SSE 撤权是「断流」而不是「下一个事件」**：改密/降权后前端必须能自愈重连（上游 `events.js:39-62` 的 `recheckStreamAccess`），否则面板静默失联。
4. **统计端点有 1MiB 上限与并发槽位**：`history.rs:29` + `MAX_RESPONSE_BYTES`，超限返回 413 `{success:false,message:"统计结果过大…"}`；同一节点只放 2 个查询（`history.rs` 的 `QUERIES/COORDINATORS`），曲线数量按此节流。
5. **重启语义**：`/v1/relay/restart` 只停流重载配置（`stream_control.rs:88-104`），不是进程重启；`/server/restart` 在 biliup 不存在。
6. **写操作与 `set_config_updated`**：多处保存会触发监控重载/集群同步（`config.rs:824-900`），前端连续保存容易触发 `WouldBlock`→409，需要串行化保存。

---

## 10. 没查到的东西（UNKNOWN）

- `UNKNOWN`：两条被脱敏路径段的**真实文本**（`/v1/relay/niconico/session`、`/v1/relay/youtube/cookies`）。工具输出层替换，`od` 只验证了 `storage.rs` 一处；这两段必须从源码原样复制，不得推断。
- `UNKNOWN`：axum 0.8.9 `Json` 拒绝的**确切**状态码/`Content-Type`（仓内无该路径测试，本机亦无 vendored 源码可读）——按 422 + text/plain 记为**推断**。
- `UNKNOWN`：`/v1/relay/websub/youtube` 的 GET/POST 响应体（由 `youtube_websub::callback_method_router()` 内部决定，本轮未逐行读）。
- `UNKNOWN`：`history/summary` 的 `kpis`/`prev_kpis` 全部子键我只核到 `render_kpis` 的 14 个键；`reliability.reasons[].class` 的取值集合未枚举。
- `UNKNOWN`：上游 `analytics.js` 对 `history/status.recorder` / `dropped` 的具体消费字段（只确认端点字段存在）。
- `UNKNOWN`：Phase 3 前端是否复用宿主 `/v1/me` 的 `permissions` 字段做按钮级（而非页面级）渲染——`use-me.ts:10-59` 有类型定义，但我未读到 `/v1/me` 的响应投影与导航过滤实现。
- 未验证：任何浏览器侧行为、真实登录态下的 403/401 表现、备份恢复的真实往返（本轮纯静态取证，未起服务、未跑测试）。
