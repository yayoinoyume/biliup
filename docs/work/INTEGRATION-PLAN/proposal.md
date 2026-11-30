# bilistream 整合进 biliup 全面分析与落地方案

> **调研基准**
> - `bilistream`：`yayoinoyume/bilistream` @ `9fcf7cf6`（12.6 万行 Rust + 1.7 万行原生 JS + 119 条 API + 1,392 个 Rust 测试）— 详见 [INV-01/evidence.md](../INV-01/evidence.md)
> - `biliup`：`yayoinoyume/biliup` @ `98370ec7`（20.0 万行 Rust + Next.js 16 / Semi Design + 152+ 条 API + Tauri 2 + 1,602 个 Rust 测试）— 详见 [INV-02/evidence.md](../INV-02/evidence.md)
> - 本方案所有结论均基于两份代码级证据包，无猜测项；当前阶段未修改任何仓库代码。

---

## 一、30 秒看懂结论（大白话版）

这两个仓库**高度互补**，非常适合合并，但**绝不能粗暴复制粘贴代码**：

- **`biliup` 擅长**：多平台录播下载、弹幕录制、切片剪辑、自动投稿 B 站、完整的多用户权限后台、Next.js 现代网页界面、Tauri 桌面端、Docker 打包。**但它完全没有「把别人直播实时转推到自己 B 站直播间」的能力**（连开播/关播/改直播间标题的接口都没有）。
- **`bilistream` 擅长**：一套打磨极深的「跨平台无人值守转播引擎」——包括 YouTube/Twitch/Niconico 智能监控（Holodex + Data API + RSS + WebSub）、自动开播/换封面/改标题/改分区/防撞车、人脸认证与临时封禁处理、FFmpeg 直推与时移缓存与画面裁剪、直播间弹幕指令换台、收到 B 站违规警告秒停播、推流统计、公开状态页、QQ 机器人通知、多节点推流容灾。

### 推荐总路线：**「新子包内聚 + 单程序一体 + 原生统一界面」**

1. **后端**：在 `biliup` 仓库新建一个独立 Rust 子包 `crates/biliup-relay`，把 `bilistream` 的全部转播核心能力装进去，挂到 `biliup` 的主程序 `biliup-cli` 中，**编译成一个二进制、共用一个 Web 端口和一套登录账号**。
2. **数据**：在 `biliup` 的 `data/` 目录下新增 `data/relay/`，保留 `bilistream` 原有的加密存储库（`relay.db`）和统计库（`history.sqlite`），**让旧版 `bilistream` 的加密备份文件可以直接导入恢复，不丢加密保护也不污染 `biliup` 主库 60 多张表**。
3. **前端**：在 `biliup` 的 Next.js + Semi Design 左侧导航栏新增「**直播转播**」板块，用同一套界面风格逐页承接 `bilistream` 的全部功能，淘汰 `bilistream` 独立的原生 JS 网页和重复的 Tauri 壳。
4. **开发方式**：拆成 **6 个可独立运行、独立验收的阶段**推进，每完成一阶段就能用起来，避免一次性大爆炸重构。

---

## 二、目标架构全景图

```mermaid
flowchart TB
    subgraph Client["统一入口（WebUI / Tauri 桌面端 / CLI）"]
        UI["biliup Next.js + Semi Design 前端<br/>原有录播/剪辑/投稿 + 新增「直播转播」分组"]
        PUB["可选独立只读端口（默认 23234）<br/>公开直播状态页（免登录）"]
    end

    subgraph Binary["单一 biliup 二进制（crates/biliup-cli）"]
        AXUM["统一 Axum 0.8 Web 服务（默认 19159）<br/>统一 axum-login 登录 + permissions.rs 权限矩阵"]
        SR["ServiceRegister 生命周期管理器"]

        subgraph Old["biliup 原有核心"]
            REC["21平台录播 / 下载器 / 弹幕录制 / 剪辑 / 投稿"]
            FLEET["biliup Fleet / HA（录播集群）"]
            BILI["crates/biliup（B站登录与投稿客户端）"]
        end

        subgraph New["新增 crates/biliup-relay（来自 bilistream）"]
            BLIVE["B站直播间控制模块<br/>开播/关播/标题/分区/封面/发弹幕/WBI/风控"]
            DISC["上游发现与调度引擎<br/>YouTube(Holodex/API/RSS/WebSub) / Twitch / Niconico<br/>优先频道 / 防撞车 / 违规词 / LoL检查"]
            PUSH["推流与监督引擎<br/>FFmpeg 直推 / HLS时移缓存 / 画面裁剪 / 断流重连"]
            DM["主播直播间弹幕控制与风控<br/>%查询 / %转播 / WARNING&CUT_OFF 秒停播 / 豁免"]
            EXT["生态模块<br/>推流统计 / QQ通知 / 公开状态页 / 推流故障转移集群"]
        end
    end

    subgraph Storage["统一数据目录 data/"]
        DB1["data/data.sqlite3（biliup 原主库）"]
        DB2["data/fleet.sqlite3（biliup 录播集群库）"]
        DB3["data/relay/relay.db（AES-256-GCM 加密转播配置与凭据）"]
        DB4["data/relay/history.sqlite（推流场次/质量/事件统计）"]
    end

    UI --> AXUM
    PUB --> EXT
    AXUM --> SR
    SR --> REC
    SR --> FLEET
    SR --> New
    BLIVE -.复用/同步B站凭据.-> BILI
    REC --> DB1
    FLEET --> DB2
    New --> DB3
    New --> DB4
```

---

## 三、bilistream 全部功能 100% 映射表（一个不漏）

| 序号 | bilistream 原有功能 | 证据位置（INV-01） | 整合策略 | 落地位置（biliup） |
| --- | --- | --- | --- | --- |
| 1 | **B站直播间控制**（开播/关播/改标题/改分区/传封面/发弹幕/WBI签名/人脸认证60024·60043/封禁60031/下播统计） | `src/plugins/bilibili.rs`、`wbi.rs` | **完整迁入并复用/互通 B站账号** | `crates/biliup-relay/src/bilibili/`（可下沉公共接口到 `crates/biliup`） |
| 2 | **YouTube 深度发现与拉流**（Holodex + Data API多Key配额 + RSS + WebSub 3151 + 开播时段学习 + yt-dlp + Deno + Cookies.txt/浏览器Cookie） | `src/plugins/youtube*.rs`、`holodex.rs` | **完整保留迁入**（不可用 biliup 普通录播插件替代，否则丢低延迟发现与风控保护） | `crates/biliup-relay/src/sources/youtube/` |
| 3 | **Twitch & Niconico 探测与拉流**（Twitch GraphQL + streamlink 多地区代理；Niconico 频道解析 + streamlink 管道 + 会话检测） | `src/plugins/twitch.rs`、`niconico.rs` | **完整保留迁入** | `crates/biliup-relay/src/sources/{twitch,niconico}.rs` |
| 4 | **FFmpeg 推流核心**（FLV 直推、HLS 时移缓存、画面裁剪+截图取帧、卡死/低速/冻结检测、断流重连状态机、进程组强杀） | `src/plugins/ffmpeg.rs`、`runtime.rs:2370-2558` | **完整保留迁入**，ffmpeg 路径定位优先复用 `biliup-cli/src/tools.rs` | `crates/biliup-relay/src/push/` |
| 5 | **自动化转播策略**（优先频道自动切流、防撞车、违规词跳过、LoL Riot ID检查、自动停播延迟策略、换台/结束弹幕公告） | `src/runtime.rs:2727-3260`、`riot.rs` | **完整保留迁入** | `crates/biliup-relay/src/engine/` |
| 6 | **直播间弹幕指令 & 违规秒停播**（`%查询`、`%转播`、主播UID鉴权、WARNING/CUT_OFF/遮罩秒停播、警告追踪与豁免冷却） | `src/plugins/danmaku*.rs`、`warning_exempt.rs` | **完整保留迁入**（`biliup` 的 `crates/danmaku` 只收不发且无风控停播，不可直接硬替） | `crates/biliup-relay/src/danmaku/` |
| 7 | **推流统计与历史分析**（独立 `history.sqlite`：场次/时长/观众/推流质量/可靠性/开播日历/节点对比/事件流） | `src/history/*` | **完整迁入**，前端复用 `biliup` 已有的 `uplot` 图表库 | `crates/biliup-relay/src/history/` + `app/(app)/relay/analytics/` |
| 8 | **加密存储与备份恢复**（AES-256-GCM 文档库、外部主密钥/DPAPI、PBKDF2 加密导出/导入、并发编辑三方合并 409） | `src/storage/*` | **完整保留迁入**，支持直接恢复旧版 `bilistream` 备份 | `crates/biliup-relay/src/storage/`（数据落 `data/relay/`） |
| 9 | **QQ 机器人 C2C 通知**（6位配对码绑定、管理员指令 `status/event/quota/help`、冷却/静默时段、最多50频道开播关注） | `src/notify/*` | **完整迁入** | `crates/biliup-relay/src/notify/` + `app/(app)/relay/notify/` |
| 10 | **独立公开状态页**（独立只读端口 23234、缩略图/头像缓存、零写路由） | `src/webui/public/*` | **完整迁入**（作为可选独立监听服务，由配置开关控制） | `crates/biliup-relay/src/public_status/` |
| 11 | **多节点推流故障转移集群**（Ed25519 签名握手、租约心跳、自动/手动切主、配置与历史同步、共享 YT 索引） | `src/cluster/*` | **独立保留为可选高级模块**（后期再评估与 `biliup` Fleet 打通） | `crates/biliup-relay/src/cluster/` |
| 12 | **WebUI 认证与单密码面板**（`bilistream_session`、`--password`、`--reset-panel-password`） | `src/webui/listen.rs` | **合并淘汰，统一改用 `biliup` 认证与 RBAC 权限体系** | 接入 `biliup-cli` 的 `axum-login` + `permissions.rs`（新增 `relay.*` 权限） |
| 13 | **Tauri 壳 & 系统托盘**（`src-tauri/`、`ksni`、`trayicon`） | `src-tauri/`、`src/tray.rs` | **合并淘汰，统一使用 `biliup` 的 `tauri-app`**（可给 `tauri-app` 补托盘最小化） | `tauri-app/src-tauri/` |
| 14 | **screen 进程重启 & 独立自更新器**（`/api/server/restart`、`src/updater.rs`） | `src/updater.rs`、`restart.rs` | **淘汰替换**，进程管理与更新交给 `biliup` 原生分发（Docker / systemd / Tauri / npm） | 不迁入（保留流级「重启推流」`/v1/relay/restart`） |

---

## 四、必须提前拆除的 5 个核心技术雷区

根据两份代码取证，以下 5 个硬核冲突若不先拆雷，整合一定会编译失败或运行时崩溃：

### 雷区 1：TLS 底层加密库冲突 & 依赖版本分裂（高危）
- **实证**：
  - `bilistream` 用 `reqwest 0.13`（`rustls-no-provider`）+ `rustls 0.23(ring)`，要求进程启动最早期必须调用 `CryptoProvider::install_default(ring)`（`bilistream/src/lib.rs:31-42`），否则建 HTTP 客户端直接 panic。
  - `biliup` 的 `Cargo.lock` 里同时存在 `aws-lc-rs 1.17.1`（`crates/danmaku/src/client.rs:777` 显式构造）和 `ring 0.17.14`（`iroh` / `biliup-cli`），且全仓未调用 `install_default`；此外同时存在 `reqwest 0.12.28` 与 `0.13.4`、`tokio-tungstenite 0.29` 与 `bilistream` 的 `0.30`。
- **确定解法**：
  1. 在 `biliup-cli` 进程初始化最顶部（以及集成测试入口）统一安装默认 `ring` provider（`let _ = rustls::crypto::ring::default_provider().install_default();`），而 `crates/danmaku` 继续保留它显式传入 `aws_lc_rs` 的独立 `ClientConfig`，互不打架。
  2. `crates/biliup-relay` 对齐 `biliup` workspace 的 `reqwest = { workspace = true }`（0.13.4）、`tokio-tungstenite`、`axum 0.8`、`chrono`、`tracing`、`ring 0.17.14`，不引入第二套 `native-tls` / OpenSSL。
  3. 数据库驱动：`biliup-relay` 保留 `rusqlite`（bundled SQLite）读写它自己独立的 `data/relay/relay.db` 与 `history.sqlite`，或者确认 `libsqlite3-sys` 与 `sqlx 0.8.6` 的 `bundled` 版本不冲突（**Phase 0 首个编译验证任务即验证 `sqlx + rusqlite` 共存，若符号版本冲突则将 `relay.db` / `history.sqlite` 迁移到 `sqlx`，零风险兜底**）。

### 雷区 2：`bilistream` 20+ 处全局单例与可执行文件目录强耦合（高危）
- **实证**：
  - `bilistream` 有 20 处进程级 `OnceLock` / `lazy_static`（`PROCESS`、`GLOBAL Store`、`FFMPEG_SUPERVISOR`、`DANMAKU_RUNNING`、`LISTEN`、`BUS` 等，见 `INV-01` 10.1 节）。
  - 路径默认拼在 `current_exe()` 同级（`data/`、`.wbi_cache`、`webui/`，见 `INV-01` 10.2 节），而 `biliup` 一切数据都在当前工作目录的 `data/` 下（Tauri 启动时会 `set_current_dir(data_dir)`，见 `INV-02` 第 8 节）。
- **确定解法**：
  1. **Phase 0 先改路径注入**：在 `biliup-relay` 入口接受显式 `RelayInitConfig { data_dir: PathBuf, key_file: Option<PathBuf>, ffmpeg_path: Option<PathBuf>, ... }`，彻底摆脱 `current_exe()` 假设，所有文件（`relay.db`、`history.sqlite`、`.wbi_cache`、`runtime/yt-cookie-*`）一律落入 `<biliup_data_dir>/relay/`。
  2. **生命周期封装为 `RelayService`**：提供 `RelayService::start(init_cfg)` 与 `RelayService::shutdown().await`，挂进 `biliup-cli` 的 `ServiceRegister` 字段（`service_register.rs:31-57`），并在 `ServiceRegister::cleanup`（`service_register.rs:144-152`）中优雅停止监控线程、弹幕客户端、FFmpeg 进程组并 flush 统计库。
  3. 单例改造务实推进：先用 `RelayRuntime` 封装启动/停止边界与路径配置，避免为了"纯洁性"把 12 万行里的每个原子统计量全部重写一遍（防止引入大量新 bug）。

### 雷区 3：两套 B 站账号如何共存与互通（中危，涉及凭据需用户批准）
- **实证**：
  - `biliup` 把 B 站账号存在明文 JSON（如 `cookies.json`）并在 `configuration` / `uploadstreamers` 表登记，支持多账号（`INV-02` 第 3 节）。
  - `bilistream` 把 B 站账号加密存在 `bilistream.db` 的 `cookies.json` 文档中，且 `config.json` 里的 `bililive.credentials` 与其联动刷新（`INV-01` 第 6.2 节）。
- **确定解法（最稳妥、不破坏两边）**：
  - **推荐「桥接共存 + 一键选用」**：转播模块允许在设置里选择：
    1. **复用 `biliup` 已有 B 站账号**（下拉选一个已在 `biliup` 登录的账号，自动读取其 `SESSDATA / bili_jct / DedeUserID` 及 token 刷新，用户不用扫两次码）；
    2. **或保留转播独立加密账号**（兼容从旧 `bilistream` 加密备份恢复的场景，以及希望"录播投稿号"和"转播直播间号"分开隔离的用户）。

### 雷区 4：路由权限矩阵与安全模型对齐（中危）
- **实证**：
  - `biliup` 的 `permissions.rs:141` 是**默认拒绝**的集中权限映射表，任何未登记的新路由在 `--auth` 模式下都会直接 403；而 `bilistream` 的 119 条路由只有单一会话 Cookie 校验，且通用写路由未逐请求校验 Origin。
- **确定解法**：
  - 所有转播后端路由统一挂在 `/v1/relay/*`（使用 `app.rs:80-86` 同 `fleet.router()` 相同的子路由挂载模式）。
  - 在 `permissions.rs` 新增细粒度权限点（如 `RelayView`、`RelayControl`、`RelayConfig`、`RelayCluster`），按角色分配默认权限（Admin 全开、Operator 可看可控、Viewer 只读）。
  - 节点间集群通信路由（`/v1/relay/cluster/v1/*`）继续保留 `bilistream` 原有的 Ed25519 签名 + nonce 重放保护中间件，独立于浏览器 Cookie 鉴权。
  - **注意**：所有涉及凭据/认证/权限变更的任务，按规范在动工前均需获得用户明确批准。

### 雷区 5：外部工具与多端打包对齐（低-中危）
- **实证**：
  - `biliup` 的 `Dockerfile` 已经装了 `ffmpeg`、`yt-dlp`、`streamlink`（`INV-02` 第 9 节），只缺 `bilistream` 的可选 `deno`（YouTube JS 解析）和 `streamlink-ttvlol`（Twitch 代理插件）。
  - `biliup` 的 `tauri-app` 已经能进程内起后端并打开 WebView，只差系统托盘与「关窗最小化到托盘」开关。
- **确定解法**：
  - `Dockerfile` 在运行镜像中补装 `deno`（和可选 `streamlink-ttvlol`）。
  - 复用 `biliup-cli/src/tools.rs` 定位 `ffmpeg`，`yt-dlp` / `streamlink` / `deno` 保留环境变量与配置项覆盖。

---

## 五、分阶段落地路线图（6 个 Phase，步步可验证）

> 说明：以下每一阶段在进入实施时，都严格按编排流程拆分为「建造者 → 审查者 → 放行者」流水线，并在基于 `biliup` 生产分支（`master`）切出的 `feat/relay-integration` 分支上推进。

| 阶段 | 名称 | 核心交付内容 | 冻结验收方式（示例） |
| --- | --- | --- | --- |
| **Phase 0** | 底座搭建与依赖拆雷 | 1. 在 `biliup` 新增 `crates/biliup-relay` 加入 workspace（edition 2024 对齐）<br/>2. 解决 TLS provider（`ring`/`aws-lc-rs`）与 `sqlx`/`rusqlite` 共存编译<br/>3. 定义 `RelayService` 接入 `ServiceRegister` 与 `cleanup`、`data/relay/` 路径注入 | `cargo test --locked --workspace` 全绿；启动 `biliup server` 健康检查通过且优雅 Ctrl-C 退出无泄漏 |
| **Phase 1** | 核心转播引擎迁入 | 1. 迁入加密存储（`relay.db`）与备份导入/导出<br/>2. 迁入 B 站直播控制（开播/关播/标题/分区/封面/发弹幕/WBI/人脸与封禁码）与账号桥接<br/>3. 迁入 YouTube/Twitch/Niconico 发现与拉流、FFmpeg 直推/HLS缓存/裁剪/断流重连<br/>4. 迁入弹幕指令（`%查询`/`%转播`）与违规秒停播/豁免、优先频道/防撞车/LoL检查 | `crates/biliup-relay` 迁移过来的 Rust 单元测试全绿；mock 环境下跑通「探测→开播→推流→断流重连→违规停播→关播」链路测试 |
| **Phase 2** | 后端 API、SSE、统计与权限统一 | 1. 挂载 `/v1/relay/*` 全部路由（状态/控制/频道/分区/配置/向导/裁剪/日志/备份/统计）<br/>2. 迁入 `history.sqlite` 统计引擎<br/>3. 接入 `biliup` 的 `permissions.rs` 权限矩阵与审计测试 | `biliup-cli` 权限矩阵测试 + API 集成测试全绿；`--auth` 模式下越权访问返回 403、授权访问返回 200 |
| **Phase 3** | Next.js + Semi Design 原生前端 | 在 `biliup` 侧栏新增「**直播转播**」分组：<br/>- 转播总览（B站/YT/TW/NC/优先频道卡片 + 直播预告列表 + 人脸认证弹窗 + 首次向导）<br/>- 频道与分区管理（含 Holodex 收藏导入、YouTube Handle 解析）<br/>- 画面裁剪与时移缓存弹窗<br/>- 转播设置（含安全/备份恢复/Cookie导入）<br/>- 推流统计与开播日历（复用 `uplot`）<br/>- 转播实时日志 | `npm run lint && npm run build` 静态导出成功；嵌入 `biliup` 二进制后 Playwright/手工端到端验证全部页面无 404/报错 |
| **Phase 4** | 生态能力与多端打通 | 1. 迁入 QQ 机器人 C2C 通知与开播关注（API + 前端页）<br/>2. 迁入独立只读公开状态页（可选端口 23234）<br/>3. `tauri-app` 补齐系统托盘与关窗隐藏到托盘<br/>4. 更新 `Dockerfile`（补 `deno` 等）与项目文档 | 通知 mock 测试全绿；公开状态页只读端口实测可访且拒写；Docker 与 Tauri 构建通过 |
| **Phase 5** | 多节点推流故障转移集群（可选） | 迁入 `bilistream` 的 Ed25519 多节点推流集群（心跳/租约/自动与手动故障转移/共享 YT 索引/配置与历史同步）及前端集群卡片 | 迁入的 71 个集群单元测试 + 双实例本地故障转移集成测试全绿 |

---

## 六、动工前需要你拍板的关键决定

在开始写第一行代码前，只需要你确认下面 3 个方向（我已标出推荐默认项）：

1. **【最核心】前端整合方式 & 功能范围怎么选？**
   - **选项 A（推荐）**：完全融入 `biliup` 原生 Next.js + Semi Design 界面，在左侧栏新增「直播转播」分组，按 Phase 0 → 5 稳步交付全部功能（包括统计、QQ 通知、公开状态页、多节点推流容灾）。
   - **选项 B（先快后美）**：Phase 0–2 后端迁完后，先临时把 `bilistream` 原生网页挂到子路径（如 `/relay-ui/`）立即可用，后续再逐步改写成 Semi Design。
   - **选项 C（精简范围）**：如果你不需要某些重量级外围模块（比如 **QQ 通知** 或 **bilistream 多节点集群** 或 **公开状态页**），可以在动工前直接砍掉，能省 30%–40% 的工作量和复杂度。

2. **B 站账号与敏感配置安全审批**（编排门禁要求）：
   - 本次整合会涉及 **B 站账号凭据桥接、Web 权限点新增（`relay.*`）、数据库目录新增（`data/relay/`）**。动工前需要你明确同意按本方案的隔离方式执行。

3. **`biliup` 生产分支确认**（规范要求）：
   - 已查明 `biliup` 当前基线分支为 `master`（`98370ec7`）。请确认 `master` 即为生产分支，之后我会基于 `master` 创建 `feat/relay-integration` 分支开展开发，绝不直接改 `master`。
