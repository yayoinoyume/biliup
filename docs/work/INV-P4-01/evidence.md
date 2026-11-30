## 结论

在「空目录 + 存储已初始化但缺 `config.json`」的未配置态，`/v1/relay/*` 里共 **12 条 GET 会回 500**（`config`/`channels`/`areas`/`banned-keywords`/`niconico…/status`/`history` 5 条/`crop/{platform}`/`ffmpeg-cache/{platform}`）；根因只有两条：`config::load_config()` 与 `storage::read_document()` 把「文档不存在」当普通错误，handler 一律 `.map_err(|_| 500)`。`status`、`setup-status`、`manage/*`、`storage`、`player-filter` 等已容错，回 200。Dockerfile 完全没有 `deno`，`deps/status` 也不探测它；deno 只通过配置项 `youtube.deno_path` → yt-dlp `--js-runtimes deno:<path>` 生效，留空靠 PATH。文档站没有 Relay 页面，且 README 里 "relay" 一词已被 Fleet 内嵌 relay 占用。

---

## 块 A：未配置态 500 根因与前后端契约

### A.1 会 5xx 的 GET 完整清单（12 条）

路由表：`crates/biliup-cli/src/server/api/relay.rs:32`（`pub fn router`），挂载点在 `crates/biliup-cli/src/server/app.rs:88`（合并进 `protected_routes`）。

| # | 路由（relay.rs 行号） | handler | 500 触发点 |
|---|---|---|---|
| 1 | `GET /v1/relay/config`（42） | `api::config::get_config` | `load_config()` → 500 |
| 2 | `GET /v1/relay/channels`（61） | `api::stream_control::get_channels` | `read_document("channels.json")` |
| 3 | `GET /v1/relay/areas`（66） | `api::stream_control::get_areas` | `read_document("areas.json")` |
| 4 | `GET /v1/relay/banned-keywords`（69） | `api::stream_control::get_banned_keywords` | `read_document("areas.json")` |
| 5 | `GET /v1/relay/niconico/session`（131） | `api::status::niconico_session_status` | `load_config()` → 500 |
| 6 | `GET /v1/relay/history/status`（139） | `api::history::status` | `load_config()` → 500 |
| 7 | `GET /v1/relay/history/summary`（143） | `api::history::summary` | 同上（经 `handle_admitted`） |
| 8 | `GET /v1/relay/history/sessions`（147） | `api::history::sessions` | 同上 |
| 9 | `GET /v1/relay/history/events`（151） | `api::history::events` | 同上 |
| 10 | `GET /v1/relay/history/stats`（154） | `api::history::stats` | 同上 |
| 11 | `GET /v1/relay/crop/{platform}`（206） | `api::crop::get_crop` | `load_config()` → 500 |
| 12 | `GET /v1/relay/ffmpeg-cache/{platform}`（217） | `api::crop::get_ffmpeg_cache` | `load_config()` → 500 |

**不会 500 的 GET（已容错，全部 200）**：

- `/health`（34）、`/version`（35）、`/logs`（39）、`/deps/status`（40）、`/network-status`（38）、`/events`（37）——不读配置。
- `/status`（36）：`crates/biliup-relay/src/webui/api/status.rs:363`，`load_config()` 失败仍回 **200 + `success:false`**（`:374-400`），文案 `配置加载失败：{e}`；注意 `is_not_found` 判断的是 `"No such file"`（`:380`），而实际错误是中文「尚未配置，请完成设置向导」，所以走不到「配置文件不存在，请完成首次设置」那句。
- `/setup-status`（73）：`setup.rs:26`，用 `store.revision()` 判存在，回 `needs_setup/missing_files`；存储故障也回 200 + `storage_error`。
- `/setup/login-status`（82 区）：`setup.rs:478`，`storage::contains`，200。
- `/setup/qrcode`（86）、`/setup/bili-room`（88）：`resolve_bili_room` 用 `load_config().ok()`（`setup.rs:550-558`），200。
- `/holodex/streams`（102 区）、`/holodex/auth/status`（106 区）、`/youtube/keys`、`/refresh/*`：失败包成 200 `success:false`。
- `/storage`（156）：`storage_status`，200 `configured:false`。
- `/player-filter`（172）：首次建库会 INSERT 默认空文档（`storage/mod.rs:355-366`），200。
- `/manage/areas`（176）、`/manage/channels`（182）：`manage.rs:167/202`，Err 包成 200 `success:false`。

### A.2 错误链路（精确到行）

**链路一（缺 config.json）**

1. `config.rs:973` `load_config()` → `read_config()`（`config.rs:1000`）
2. `config.rs:1003-1005`：
   ```rust
   let config = snapshot
       .get("config.json")
       .ok_or("尚未配置，请完成设置向导")?;
   ```
   返回 `Err(Box<dyn Error>)`，文案 **`尚未配置，请完成设置向导`**。
3. handler 吞掉具体错误：
   - `config.rs:20-23` `get_config`：`.map_err(|_| StatusCode::INTERNAL_SERVER_ERROR)?`
   - `status.rs:590-593` `niconico_session_status`：同款
   - `crop.rs:371-378` `get_crop`、`crop.rs:444-450` `get_ffmpeg_cache`：同款
   - `history.rs:609/666/778`：`Err(_) => return fail(StatusCode::INTERNAL_SERVER_ERROR, "读取配置失败")`
4. 响应体（history 系）：`history.rs:119-125`
   ```rust
   fn fail(status: StatusCode, message: &str) -> Response {
       (status, Json(json!({ "success": false, "message": message })))
   ```
   即 `500 {"success":false,"message":"读取配置失败"}`；其余 handler 是**空 body 500**。

**链路二（缺 channels.json / areas.json）**

1. `storage/mod.rs:818-822`：
   ```rust
   pub fn read_document<T>(name: &str) -> io::Result<T> {
       let doc = global()?.read(name)?
           .ok_or_else(|| io::Error::new(io::ErrorKind::NotFound, format!("尚未配置 {name}")))?;
   ```
2. handler 映射：
   - `stream_control.rs:533-537` `get_channels` → `map_err(|_| 500)`
   - `stream_control.rs:539-543` `get_areas` → 500
   - `stream_control.rs:551-556` `get_banned_keywords` → 500

**注意**：`manage.rs:76-84` 的 `read_managed_document` 用 `map_err(|e| e.to_string())`，所以同样的 `尚未配置 areas.json` 在那里变成 **200 `success:false`**，不是 500。同一份文档、两种 HTTP 语义，这是本次改动最容易被漏掉的分叉点。

### A.3 `biliup-relay` 三个模块的未配置态返回类型

| 模块 | 接口 | 返回类型 | 缺文档时 |
|---|---|---|---|
| `config` | `load_config()` `config.rs:973` | `Result<Config, Box<dyn Error>>` | `Err("尚未配置，请完成设置向导")`（`config.rs:1005`） |
| `config` | `read_config()` `config.rs:1000` | 同上 | 同上（`snapshot.get(...)` 为 `None`） |
| `storage` | `read_document<T>()` `storage/mod.rs:818` | `io::Result<T>` | `Err(io::ErrorKind::NotFound, "尚未配置 {name}")` |
| `storage` | `read_many()` `storage/mod.rs:418` | `io::Result<HashMap<..>>` | **静默跳过缺失项**，不报错 |
| `storage` | `revision()` `storage/mod.rs:409` | `io::Result<Option<u64>>` | `Ok(None)` |
| `history` | `status_value(&cfg)` `history.rs:757` | 纯函数，入参已带 `&Config` | 无「未配置」变体；未配置在进函数前就 500 |
| `history` | `fail()` `history.rs:119` | `Response` | 固定 `{success:false,message}` |

### A.4 前端 6 个页面在 `needs_setup: true` 时的请求

请求封装：`app/lib/relay.ts:87-111`（`relayRequest`）、`118-120`（`relayGetJson`）、`140-157`（`unwrapData`/`refused`）。
错误语义：
- 非 2xx → 抛 `RelayApiError(status, code)`；空 body 500 用 `relay-format.ts:103` 的中文兜底 **「转播服务内部错误，请查看实时日志」**。
- 200 + `success:false` → `unwrapData` 抛 `RelayApiError(200,'refused')`，文案取后端 `message`（`relay.ts:140-149`）。

| 页面 | 进入即发的 `/v1/relay/*` | 未配置态结果 |
|---|---|---|
| `/relay`（`app/(app)/relay/page.tsx:48-50`） | `/status`、`/setup-status`；`PriorityCard.tsx:38-39` 再发 **`/config`、`/channels`**；`NetworkPanel.tsx:27-31` 发 `/network-status`、`/deps/status`；`StreamList.tsx:46-56` 发 `/holodex/streams`×2、`/holodex/auth/status`；SSE `/events` | `/config`、`/channels` **500**；`/status` 200 但被当成错误横幅 |
| `/relay/setup`（`Wizard.tsx:124-128`） | `/setup-status`、`/setup/login-status`、分区目录：`AreaCatalogPicker.tsx:73-90` 先拉官方目录，失败回退 **`/areas`** | `/areas` **500**，页面显示「分区列表暂不可用」 |
| `/relay/manage`（`manage/page.tsx:55`，Tabs **无** `keepDOM`） | 默认 `channels` → `/manage/channels`；切 `areas` → `/manage/areas`；切 `crop` → **`/crop/{platform}`、`/ffmpeg-cache/{platform}`**（`CropPanel.tsx:33`、`HlsCacheEditor.tsx:24`） | manage 两个 200；crop 两个 **500** |
| `/relay/settings`（`settings/page.tsx:62`，`Tabs keepDOM` `:84-85`） | `/config`；**所有面板同时挂载并发**：`AntiCollision.tsx:48` `/areas`、`:193` `/manage/channels`；`BannedKeywords.tsx:121` `/banned-keywords`；`NiconicoSession.tsx:47` `/niconico…`；`ApiKeysPanel.tsx:42` `/youtube/keys`；`YoutubeCookies.tsx:20`、`StoragePanel.tsx:23`、`PlayerFilter.tsx:87`、`BiliAccountPanel.tsx:24-28` | `/config`、`/areas`、`/banned-keywords`、`/niconico…` **500**；`youtube/keys`、`storage`、`player-filter`、`setup-*` 200 |
| `/relay/analytics`（`analytics/useHistory.ts:317-325,350-360`） | `/history/status`、`/history/summary`、`/history/stats`、`/history/sessions`、`/history/events` | **5 条全 500**；页面无 `needs_setup` 分支，直接显示 5 个 `RelayError` |
| `/relay/logs`（`logs/page.tsx:72`） | `/logs` | 200 |

补充：总览页有 `setup.data?.needs_setup` 分支（`page.tsx:108`），但它**只加一条 Banner**，不阻止下面 `PriorityCard`/`StatusCards` 继续渲染并发请求；settings 页 config 失败也只替换为 `ConfigUnavailable`（`settings/page.tsx:36-57`），不卸载 `keepDOM` 的其余面板。

### A.5 现有测试对当前语义的依赖

- **无任何测试断言「未配置态 GET 返回 500」**（`crates/biliup-relay/src/`、`crates/biliup-cli/tests/` 全查过）。
- 唯一强依赖在注释里：`crates/biliup-cli/tests/relay_foundation.rs:243-244`
  > `manage/*` 的写端点要读 areas.json：缺文档时一律 500（数据不存在）。补一份最小的合法文档，写入路径才是真的可写、而不是靠 500 蒙过去。
- 同文件 `:220-243` 的 `seed_min_config`/`seed_min_areas` 就是为绕开 500 而写的；
- `:508-512` 允许 `POST /v1/relay/stop` 回 `200|500`（外呼失败）；
- `:542-556` 断言超管访问 `/storage`、`/setup/login-status`、`/player-filter`、`/config` 等**不得**是 `401|403|404|405|500`（该测试已 seed 配置，与未配置态无关）。
- `history` 的错误体形状被前端 `relay.ts:69-86` 的 `readErrorBody` 依赖（JSON `message`）。

---

## 块 B：Dockerfile 补齐 `deno` 依赖摸底

### B.1 代码里 deno 的全部出现（Rust 侧）

| 位置 | 事实 |
|---|---|
| `crates/biliup-relay/src/config.rs:674` | `pub deno_path: Option<String>`，`#[serde(default)]`，属于 `Youtube` 结构 |
| `crates/biliup-relay/src/config.rs:708` | `Debug` 实现直接打印 `deno_path`（不脱敏） |
| `crates/biliup-relay/src/plugins/youtube.rs:786` | `let deno_path = &cfg.youtube.deno_path;` |
| `youtube.rs:878` / `:917` | 传入 `get_status_with_yt_dlp(...)` |
| `youtube.rs:984-1000` | **唯一消费者**：<br>`if let Some(deno) = deno_path { if !deno.is_empty() { command.arg("--js-runtimes"); command.arg(format!("deno:{}", deno)); } }` |
| `crates/biliup-relay/src/webui/api/config.rs:162/266/395/909-913` | 读模型/补丁字段 `youtube_deno_path`，空字符串→`None` |
| `crates/biliup-relay/src/webui/api/setup.rs:414` | 向导落盘时 `deno_path: None` |
| `app/(app)/relay/settings/ProxySettings.tsx:200` | 提示原文：「yt-dlp 需要 Deno 时填绝对路径；留空用系统 PATH。」 |

**`deps/status` 与 deno 无关**：`crates/biliup-relay/src/webui/api/logs.rs:59-67` 的 `DepsStatus` 只有 `ffmpeg / yt_dlp / streamlink / ready`；`:100-107` 用 `Path::new("ffmpeg"/"yt-dlp"/"streamlink")`，靠 `Command::new` 走 PATH，超时 2s（`:15`）。**没有 deno 探测、没有版本号解析、没有任何最低/推荐版本提示**（全仓 `grep -i deno` 只有前端提示那一句）。

**yt-dlp 调用路径**：`youtube.rs:22-23` → `executable_command("yt-dlp.exe","yt-dlp")`（`plugins/subprocess.rs:27-41`）；Unix 恒返回 `"yt-dlp"`，即依赖 PATH。`add_youtube_extractor_args`（`youtube.rs:28-32`）只加 `--extractor-args youtube:formats=duplicate;player-client=default,web_embedded`，与 deno 无关。

### B.2 Dockerfile / compose / workflow 现状

**运行阶段**（`Dockerfile:30`）：`FROM python:3.13-slim-trixie AS biliup`（Debian trixie）。

| 项 | 事实 | 行号 |
|---|---|---|
| yt-dlp / streamlink | `pip3 install --no-cache-dir "yt-dlp>=2025.7.21" "streamlink>=7.5.0"`（**浮动版本**） | `Dockerfile:32` |
| 基础包 | `ca-certificates libssl3t64 libva-drm2`；amd64 额外 `intel-media-va-driver-non-free` | `:38-46` |
| 工具包 | `wget curl xz-utils`；amd64 额外 `intel-gpu-tools` | `:57-59` |
| 架构 | `arch="$(dpkg --print-architecture)"`；`amd64`/`arm64` 走固定 FFmpeg，其余 `useApt=true` 装发行版 ffmpeg | `:76-92` |
| 固定版本 + SHA-256 惯例 | `url='...autobuild-2026-08-31-13-27/ffmpeg-n8.1.2-50-g1a748fe2cd-'`；amd64 sha `c733b4…4d2b`、arm64 sha `ae5da4…bd66e`；`wget -O ffmpeg.tar.xz` → `echo "$sha256  ffmpeg.tar.xz" \| sha256sum -c -` → `tar -xJf … /usr/local` | `:74-97` |
| 字体（同样的 curl+sha256sum -c 手法） | `curl -fsSL --retry 3 -o …`；`echo "<sha>  <path>" \| sha256sum -c -` | `:27` |
| 入口 | `ENTRYPOINT ["biliup"]`；`CMD ["server","--bind","0.0.0.0","--auth"]` | `:121-124` |
| deno | **零出现** | — |

**多架构发布**：`.github/workflows/docker-publish.yml` 的 build matrix 只有 `linux/amd64`（`ubuntu-24.04`）与 `linux/arm64`（`ubuntu-24.04-arm`），分 digest 后 `merge` 成 manifest；镜像名 `ghcr.io/biliup/caution`。**test job 只 `docker build` + 30 次 curl 探活 + `test -s /opt/ds_update.log`，不检查 deno。**

**compose**：`docker-compose.yml:2-17`，只挂 `${BILIUP_DATA:-./data}:/opt`，无环境变量注入 deno。

### B.3 Deno 官方发布（已实抓，2026-11-25）

`curl -fsSL https://api.github.com/repos/denoland/deno/releases/latest` → `tag_name = v2.9.8`、`prerelease=false`、`immutable=true`。

| 平台 | 资产名 | 大小 | GitHub asset digest | 官方 `.sha256sum` 内容 |
|---|---|---|---|---|
| x86_64-linux | `deno-x86_64-unknown-linux-gnu.zip` | 41,963,064 | `sha256:e890975bc2549807bbcc0b584ffafda72cc7c93349dd99c80483dd784f6c4609` | `368bca08999e02c6911b8f248167b582276b1f547db5712b6e736d7eda1dbda7  deno` |
| aarch64-linux | `deno-aarch64-unknown-linux-gnu.zip` | 40,120,596 | `sha256:d49596c20b9788cf8f5d8ddf644103d4bde56ed239753f0bdb92ba9361d51905` | `b484f780e5149ca05c673f1f79f7fb466f12a2295933bdad917af4a8a5c020e8  deno` |

下载 URL：
`https://github.com/denoland/deno/releases/download/v2.9.8/deno-x86_64-unknown-linux-gnu.zip`（aarch64 同构）。
`.sha256sum` URL 同名替换后缀，内容已抓取（71 字节，单行 `<hash>  deno`）。

**关键差异（推断，基于两个哈希值不同 + 文件名列是 `deno`）**：asset digest 校验的是 **zip 压缩包**，`.sha256sum` 校验的是**解压后的 `deno` 二进制**。两者不可混用。
**UNKNOWN**：zip 内目录结构（是否根目录单文件 `deno`）未展开验证；`deno` 是否可直接在 `python:3.13-slim-trixie`（glibc）运行未实测（官方提供 `-gnu` 变体，理应是 glibc 构建，但未跑）。
**本机旁证**：`/usr/bin/yt-dlp` 版本 `2026.08.19`，`--help` 含 `--js-runtimes RUNTIME[:PATH]`，说明该参数在较新 yt-dlp 上存在；Dockerfile 的 `>=2025.7.21` 是浮动下限，**该下限版本是否支持 `--js-runtimes` 未验证**。

---

## 块 C：文档结构与检查门禁

### C.1 现有结构（Zola）

```
docs/config.toml            # theme=adidoks, base_url="/biliup", build_search_index=true
docs/README.md              # 文档站编写约定 + 教程列表 + 构建检查
docs/content/docs/
├── _index.md               # "Docs"
├── getting-started/ (_index, introduction, quick-start)
├── guide/ (_index, introduction, CHANGELOG)
├── tutorials/ (_index, douyu-cookie-guide, recording-and-masking, post-recording-render)
├── help/ (_index, faq)
└── contributing/ (_index, how-to-contribute, code-of-conduct)
```

事实：
- `docs/content/docs/guide/_index.md:2` 的 `title = "Getting Started"`，而 `getting-started/_index.md:2` 是 `title = "使用指南"`——两个 section 的标题疑似互换（现状，未核对是否有意）。
- **全站没有任何 Relay/直播转播页面**：`grep -rn 'relay\|转播' docs/` 无命中；`README.md` 里的 relay 全指 Fleet 内嵌 relay（`README.md:157`、`:259`、`:326`），与本次「直播转播」同名不同物。
- `docs/content/docs/help/faq.md` 仍是 AdiDoks 主题英文模板（`## What is the AdiDoks?` 等 5 题），无 biliup 内容。
- `docs/content/docs/getting-started/introduction.md`、`quick-start.md` 也是主题模板（英文 lead）。
- 现有教程页 front matter 范例：`tutorials/recording-and-masking.md:1-11`（`title/description/date/updated/draft/weight/sort_by/template="docs/page.html"` + `[extra] lead/toc/top`）。
- 教程索引 `tutorials/_index.md:14-15` 列了两条链接，`:8-12` 是 front matter。

### C.2 构建与门禁

- `.github/workflows/docs-publish.yml`：`shalzz/zola-deploy-action@v0.18.0`，`BUILD_DIR: docs`，PR 用 `BUILD_ONLY: true` + `BUILD_FLAGS: --drafts`；master 推送 `gh-pages`。
- **没有链接检查、没有格式/lint 步骤**（`grep 'markdown|mdlint|lychee' .github/workflows/*.yml` 无命中）。
- `docs/README.md:26-32` 要求本地 `cd docs && zola build --drafts`。
- **UNKNOWN**：本机未安装 `zola`（`command -v zola` 空），无法本地验证构建；只能依赖 CI。

### C.3 可插入位置（事实清单，不含方案）

| 文件 | 现状与可用锚点 | 备注 |
|---|---|---|
| `README.md:19-27` | 「## 🛠️ 功能」6 条 bullet（`:21-27`） | 现有功能列表，无 Relay 条目 |
| `README.md:142` / `:153` / `:162` / `:171` | 「🎬 预览、回看与切片」/「🖧 多机录制 Fleet」/「🤖 自动切片」/「📤 边录边传」章节 | Relay 与这四节平级 |
| `README.md:302-306` | 「📚 文档与更新日志」三个外链 | 新增文档页后需要指路 |
| `docs/README.md:7-12` | 目录/命名/链接约定 | 新增页须遵守 |
| `docs/README.md:14-16` | 「## 当前教程」两条链接 | 新增教程页要在此登记 |
| `docs/content/docs/tutorials/_index.md:14-15` | 教程链接列表 | 同上 |
| `docs/content/docs/guide/introduction.md:30-40` | 「## INSTALLATION」+ 依赖提示（Python/斗鱼插件/HEVC） | 已有「依赖说明」先例 |
| `docs/content/docs/guide/CHANGELOG.md:22` | 「## 未发布」段 | 历史条目在下方，不可回改 |
| `docs/content/docs/help/faq.md` | 仍是主题英文模板 | 未被项目内容使用 |

**不应改动（或改动前须另行确认）**：
- `docs/content/docs/guide/CHANGELOG.md` 22 行以下的已发布历史条目。
- `docs/config.toml`（主题/搜索/语言配置）。
- `docs/themes/`、`docs/sass/`、`docs/static/`（主题资产）。
- `docs/content/docs/contributing/code-of-conduct.md` 等与本功能无关的模板页。
- `README.md` 的「🧑‍💻开发 / 架构概览 / 目录结构」段（`:310-422`）——与用户文档不同受众。

---

## 数据流 / 调用链

```
HTTP GET /v1/relay/config
  → axum Router            crates/biliup-cli/src/server/api/relay.rs:32
  → app.rs:88              protected_routes.merge(relay::router(..))
  → app.rs:169             route_layer(from_fn(access::require_permission))
  → biliup_relay::webui::api::config::get_config   api/config.rs:20
      → config::load_config()                       config.rs:973
          → read_config()                           config.rs:1000
              → storage::global().read_many([config.json, cookies.json])   storage/mod.rs:418
              → .ok_or("尚未配置，请完成设置向导")   config.rs:1005
      → .map_err(|_| StatusCode::INTERNAL_SERVER_ERROR)   config.rs:21-23
  → 500（空 body）

HTTP GET /v1/relay/history/status
  → relay.rs:139 → history::status                    api/history.rs:775
      → load_config() Err → fail(500, "读取配置失败")  history.rs:778
  → 500 {"success":false,"message":"读取配置失败"}

HTTP GET /v1/relay/channels
  → relay.rs:61 → stream_control::get_channels        api/stream_control.rs:533
      → storage::read_document("channels.json")       storage/mod.rs:818
          → Err(NotFound, "尚未配置 channels.json")   storage/mod.rs:821
      → map_err(|_| 500)                              stream_control.rs:536
  → 500（空 body）

前端
  relayGetJson → relayRequest (relay.ts:87)
     非 2xx → RelayApiError(status, code, message)
     200+success:false → unwrapData → refused() (relay.ts:140)
  → RelayError 横幅 / ConfigUnavailable / RelayError 多个
```

---

## 风险点（改动可能波及）

1. **同文档两种语义**：`/areas`（500）与 `/manage/areas`（200 `success:false`）读同一份 `areas.json`。统一语义会同时改变 `AreaCatalogPicker.tsx:73-90` 的回退路径（它先 catch 官方目录失败，再 `relayAreas()`；若 `/areas` 改为 200 空结构，`local` 为空数组、不再抛错，UI 从「分区列表暂不可用」变成「空列表」）。
2. **前端错误判定依赖状态码**：`relay.ts:87-111` 只在 `!response.ok` 时读 body；改成 412/404 仍走该分支，改成 200+`success:false` 则走 `unwrapData`，文案与 `code`（`refused` vs `not_found`）都会变。
3. **`status` 文案分支**：`status.rs:380` 判 `"No such file"`，与实际中文错误永不匹配；改 `config.rs` 错误文案会改变这段行为（目前恒走 else，回 `配置加载失败：…`）。
4. **测试注释契约**：`relay_foundation.rs:243-244` 明确把「缺文档 → 500」当作既有语义写在注释里；若改状态码，需要同步该注释与 `seed_min_*` 的必要性。
5. **history 响应体形状**：`relay.ts:69-86` 依赖 JSON `{message}`；`history.rs:119` 是唯一来源。改成空 body 会退回「转播服务内部错误」兜底文案。
6. **Dockerfile 加 deno**：镜像 +~40MB（zip）/解压后约 100MB 级；`deps/status` 与 `Dockerfile:32` 的 yt-dlp 浮动版本都不校验 deno，若 yt-dlp 版本过旧 `--js-runtimes` 会直接报错（当前代码只在 `deno_path` 非空时才传参，留空不影响现有部署）。
7. **SHA 校验对象**：官方 `.sha256sum` 校验解压后的 `deno` 二进制，GitHub asset digest 校验 zip；照抄 asset digest 会校验失败。
8. **文档改动面**：`docs/content/docs/guide/_index.md` 与 `getting-started/_index.md` 的 title 疑似互换；新增页若依 `weight` 排序，需与现有 `weight`（教程 110、CHANGELOG 20）协调。

---

## 没查到的东西（UNKNOWN）

1. **未实际启动服务复现状态码**（任务禁止启动服务），全部 500 结论来自源码读证；未跑 `curl` 实测。
2. 未运行 `cargo test`，`relay_foundation.rs` 当前是否全绿未验证（会写 `target/`，属状态变更）。
3. Deno zip 内部结构（是否根目录单文件 `deno`、是否含 LICENSE）未展开验证。
4. `python:3.13-slim-trixie` 上运行官方 `-gnu` deno 未实测。
5. Dockerfile 的 `yt-dlp>=2025.7.21`（浮动）是否支持 `--js-runtimes` 未验证；仅本机 `2026.08.19` 确认支持。
6. `zola` 本机未安装，`docs` 构建与内部链接是否有效未验证。
7. 桌面版（`tauri-app/`、`desktop-publish.yml`）是否需要在安装包内附带 deno：`grep -i deno` 在这些路径无命中，但未逐文件核对打包资源清单。
8. `crates/biliup-relay/src/webui/api/` 下 `storage` 模块在工具文件列表中显示为 `storage.rs`（模块声明 `mod.rs:12 pub mod storage`），这是本会话工具层的文件名遮蔽，未影响内容读取；实际仓库文件名以 `git ls-files` 为准，本次未额外核对。

---

## 收尾核对

```
$ git rev-parse HEAD
bc285ad5efcc4663160871277dec4c523d7f6698
$ git status --porcelain | wc -l
0
$ git branch --show-current
inv-p4-01-readonly-survey   # 由 session/17a5b288 改名，未推送
```

未修改、未新建、未提交任何文件。
