# 任务书：P4-01（Phase 4 精简收尾：未配置态 500 修复 + Dockerfile 补 Deno + 转播文档）

## 1. 目标与背景
用户已明确裁决阶段 4 精简收尾范围（**不做** QQ 机器人通知、独立只读公开状态页、Tauri 系统托盘及 Phase 5 多节点推流集群），仅在一个内聚任务 `P4-01` 中完成三项收尾：
1. **根治未配置态 HTTP 500**：全新安装尚未完成配置向导（缺少 `config.json` / `channels.json` / `areas.json`）时，`/v1/relay/*` 全部 12 条受影响只读 GET 接口不再返回 500，而是精确区分「未配置」与「真正内部故障」——未配置统一返回 HTTP `412 Precondition Failed` + 结构化 JSON `{"success":false,"code":"not_configured","message":"..."}`，真正内部故障仍返回 500；同步修正 `/v1/relay/status` 未配置文案匹配与前端 `412` 语义映射；
2. **更新 `Dockerfile` 补齐 `deno`**：在运行阶段镜像（`python:3.13-slim-trixie`）中按仓库既有多架构（`amd64`/`arm64`）+ 固定版本 + SHA-256 校验规范安装 Deno `v2.9.8` 到 `/usr/local/bin/deno`（在 `PATH` 中供 `yt-dlp` 与 `biliup-relay` 使用）；
3. **补充用户文档**：在 `README.md` 与 Zola 文档站（`docs/`）补充直播转播（Relay）功能介绍、首次配置向导入口、依赖说明（含 `deno`）与 `CHANGELOG.md` 未发布条目。

所有前置代码事实来自只读证据包 `INV-P4-01`（基准提交 `bc285ad5efcc4663160871277dec4c523d7f6698`）。

## 2. 基线锚点、分支与硬红线
- 仓库：`yayoinoyume/biliup`
- 基线分支与精确提交：`origin/feat/relay-integration` = `bc285ad5efcc4663160871277dec4c523d7f6698`（`tree` = `7b940bd76d850518a185a7e593fdd3ffd9f07d7b`）
- 任务分支：先核验 `origin/feat/relay-integration` 精确为 `bc285ad5efcc4663160871277dec4c523d7f6698`，然后基于该提交创建本地分支 `task/phase4/P4-01` 开发；完成后提交并**仅推送 `origin task/phase4/P4-01`**（**严禁**推送 `feat/relay-integration`，**严禁**触碰 `master`，**严禁** merge/rebase/amend/force-push/打 tag）。
- Git 署名：所有 commit 的 Author 与 Committer 邮箱必须为 `111715843+yayoinoyume@users.noreply.github.com`（注意检查并覆盖可能注入的环境变量 `GIT_AUTHOR_EMAIL` / `GIT_COMMITTER_EMAIL`）。
- 依赖与锁文件红线：**严禁修改** `Cargo.toml`、`Cargo.lock`、`package.json`、`package-lock.json`；禁止新增外部依赖。
- 命令超时与卫生：所有命令必须加外层 `timeout`；严禁在 `~/.config/bilistream/keys` 或 `/tmp/bilistream-*` 留存新增文件（测试中凡触发存储的必须显式隔离 `BILISTREAM_KEY_FILE` / 临时目录并在测试后自动清理）；验收自测完成后清理 `target/` 以释放 WSL 磁盘空间（保留干净工作树）。

## 3. 允许修改的路径白名单（严格越界即打回）
仅允许修改或新增以下路径：
- 后端（`crates/biliup-relay`）：
  - `crates/biliup-relay/src/config.rs`
  - `crates/biliup-relay/src/webui/api/mod.rs`（如需放公共未配置响应/判断辅助函数）
  - `crates/biliup-relay/src/webui/api/config.rs`
  - `crates/biliup-relay/src/webui/api/stream_control.rs`
  - `crates/biliup-relay/src/webui/api/status.rs`
  - `crates/biliup-relay/src/webui/api/history.rs`
  - `crates/biliup-relay/src/webui/api/crop.rs`
- 集成测试（`crates/biliup-cli`）：
  - `crates/biliup-cli/tests/relay_foundation.rs`
- 前端（`app/lib`）：
  - `app/lib/relay.ts`
  - `app/lib/relay-format.ts`
- 容器镜像：
  - `Dockerfile`
- 文档：
  - `README.md`
  - `docs/README.md`
  - `docs/content/docs/tutorials/_index.md`
  - `docs/content/docs/tutorials/live-relay.md`（新建）
  - `docs/content/docs/guide/CHANGELOG.md`（仅修改 `## 未发布` 段，严禁修改下方已发布历史条目）

**明确禁止修改**：`Cargo.toml`、`Cargo.lock`、`package.json`、`package-lock.json`、`docs/config.toml`、`docs/themes/**`、`docs/sass/**`、`docs/static/**`、`docs/content/docs/help/**`、`docs/content/docs/contributing/**`、`tauri-app/**`、`.github/**`、以及任何白名单之外的文件。

## 4. 详细实现要求

### 4.1 根治未配置态 500（12 条 GET + `/status` 匹配修复 + 前端 412 映射）
1. **精确区分「未配置」与「真正内部错误」**：
   - 在 `crates/biliup-relay/src/config.rs` 提供明确且无歧义的判别机制（例如结构化错误类型或 `pub(crate) fn is_not_configured_error(err: &(dyn std::error::Error + 'static)) -> bool`，切勿靠脆弱的英文字符串 `"No such file"` 盲匹配，建议为未配置错误定义专门类型如 `NotConfiguredError` 或通过 `downcast_ref` 精确判定，同时保留对外显示文案 `"尚未配置，请完成设置向导"` 不破坏现有行为）。
   - 对于 `storage::read_document` 返回的 `io::Error`，仅当 `err.kind() == io::ErrorKind::NotFound` 时判为未配置；其他 `io::ErrorKind`（如权限拒绝、加密损坏、数据库失败、反序列化失败）**必须继续返回 HTTP 500**。
2. **统一未配置响应格式**：
   - 新增简洁的公共辅助函数（如在 `crates/biliup-relay/src/webui/api/mod.rs`），返回：
     - HTTP 状态码：`StatusCode::PRECONDITION_FAILED`（`412`）
     - 响应体 JSON：`{"success": false, "code": "not_configured", "message": "<中文提示>"}`
   - 覆盖全部 **12 条 GET handler**（缺对应配置/文档时返回上述 `412`，真实内部故障继续返回 `500`）：
     1. `GET /v1/relay/config`（`api/config.rs` `get_config`）
     2. `GET /v1/relay/channels`（`api/stream_control.rs` `get_channels`）
     3. `GET /v1/relay/areas`（`api/stream_control.rs` `get_areas`）
     4. `GET /v1/relay/banned-keywords`（`api/stream_control.rs` `get_banned_keywords`）
     5. `GET /v1/relay/niconico/.../status`（`api/status.rs` `niconico_session_status`）
     6. `GET /v1/relay/history/status`（`api/history.rs` `status`）
     7. `GET /v1/relay/history/summary`（`api/history.rs` `summary` / `handle_admitted`）
     8. `GET /v1/relay/history/sessions`（`api/history.rs` `sessions` / `handle_admitted`）
     9. `GET /v1/relay/history/events`（`api/history.rs` `events` / `handle_admitted`）
     10. `GET /v1/relay/history/stats`（`api/history.rs` `stats` / `handle_admitted`）
     11. `GET /v1/relay/crop/{platform}`（`api/crop.rs` `get_crop`）
     12. `GET /v1/relay/ffmpeg-cache/{platform}`（`api/crop.rs` `get_ffmpeg_cache`）
   - **保持已配置态 100% 不变**：上述 12 条接口在配置完成后响应状态码与 JSON 结构必须与修改前完全一致。
3. **顺手修复 `/v1/relay/status` 未配置文案匹配**：
   - `crates/biliup-relay/src/webui/api/status.rs:380` 处原判断 `err.contains("No such file")` 永远匹不到中文错误；改为复用上述未配置判定，使其在未配置态下正确返回原有的「配置文件不存在，请完成首次设置」分支（保持 HTTP 200 + `success: false` 语义不变）。
4. **前端 `412` 语义映射**：
   - `app/lib/relay.ts` 的 `STATUS_ERROR_CODES` 新增 `412: 'not_configured'`；
   - `app/lib/relay-format.ts` 的 `HTTP_STATUS_TEXT` 新增 `412: '尚未完成首次配置，请先完成设置向导'`；
   - 确保 `relayRequest` 在收到 `412 + {"success":false,"code":"not_configured","message":"..."}` 时能正确透出 `code === 'not_configured'` 与中文 `message`，且不破坏 `settings/page.tsx` 自动切换「存储与备份」和 `AreaCatalogPicker` 回退行为。
5. **补齐自动化测试**：
   - 在 `crates/biliup-relay` 新增单元测试：验证未配置错误判定（未配置 → `412` + `not_configured`；其他错误 → `500`；`/status` 未配置命中预期文案）。
   - 在 `crates/biliup-cli/tests/relay_foundation.rs`：
     - 同步更新 `:243-244` 处关于「缺文档 → 500」的旧注释；
     - 新增集成测试，在全新隔离的空数据目录（不写 `config.json` / `channels.json` / `areas.json`，且显式设置独立 `BILISTREAM_KEY_FILE` 防止污染宿主 `~/.config/bilistream/keys`）下，依次请求上述 **全部 12 条 GET 路由**（注意为 `{platform}` 传入合法平台如 `youtube`），逐条断言：
       - HTTP 状态码严格为 `412`（绝非 `500`）；
       - 响应 JSON 满足 `success == false`、`code == "not_configured"`、`message` 非空；
     - 并验证 `GET /v1/relay/status` 返回 `200` 且命中未配置提示；同时验证在写入最小配置后受检接口恢复正常（不再 412）。

### 4.2 更新 `Dockerfile` 补齐 `deno`
1. 在运行阶段（`FROM python:3.13-slim-trixie AS biliup`）中，参照该文件现有的 FFmpeg 多架构 + 固定版本 + SHA-256 校验规范，安装 **Deno `v2.9.8`** 至 `/usr/local/bin/deno`：
   - 架构映射：
     - `amd64` → `https://github.com/denoland/deno/releases/download/v2.9.8/deno-x86_64-unknown-linux-gnu.zip`
       - zip SHA-256：`e890975bc2549807bbcc0b584ffafda72cc7c93349dd99c80483dd784f6c4609`
       - 解压后 `deno` 二进制官方 SHA-256：`368bca08999e02c6911b8f248167b582276b1f547db5712b6e736d7eda1dbda7`
     - `arm64` → `https://github.com/denoland/deno/releases/download/v2.9.8/deno-aarch64-unknown-linux-gnu.zip`
       - zip SHA-256：`d49596c20b9788cf8f5d8ddf644103d4bde56ed239753f0bdb92ba9361d51905`
       - 解压后 `deno` 二进制官方 SHA-256：`b484f780e5149ca05c673f1f79f7fb466f12a2295933bdad917af4a8a5c020e8`
     - 其他架构：输出清晰提示并跳过（不导致镜像构建失败）。
   - 解压方式：使用容器内置 `python3` 的 `zipfile` 提取 `deno` 文件到临时目录并校验解压后的 `deno` 二进制 SHA-256，再 `install -m 0755 <tmp>/deno /usr/local/bin/deno`（无需额外安装 `unzip` 包，且严格只提取 `deno` 单文件防止 zip 内其他文件落入 `/usr/local/bin`）；最后运行 `/usr/local/bin/deno --version` 校验可执行性并删除临时文件。
   - **不修改** `pip3 install` 行、`ENTRYPOINT`、`CMD` 或 FFmpeg/字体下载逻辑。
2. 建造者在自测中，需在独立临时目录（不写入仓库、不污染系统）按与 `Dockerfile` 一致的逻辑实测本机架构（x86_64）的下载、zip SHA-256 校验、Python zipfile 解压、二进制 SHA-256 校验及 `./deno --version` 输出，并在完成后删除该临时目录（如本机无外网访问 GitHub 则如实汇报为受限并说明）。

### 4.3 更新项目文档
1. `README.md`：
   - 在 `## 🛠️ 功能` 列表补充 1 条「**直播转播（Relay）**」（明确用「直播转播」，与 Fleet 内嵌 relay 区分，不混用）。
   - 在与「🎬 预览、回看与切片 / 🖧 多机录制 Fleet / 🤖 自动切片 / 📤 边录边传」平级处新增简洁清晰的「**📡 直播转播**」一节：涵盖支持平台（YouTube / Twitch / Niconico → B 站直播间）、核心能力（无人值守监控与自动开播、直推/时移缓存/画面裁剪、弹幕指令与违规停播、加密存储与旧 `bilistream` 备份恢复、推流统计与实时日志）、WebUI 入口（`/relay` 与首次配置向导 `/relay/setup`）、依赖要求（`ffmpeg`、`yt-dlp`、`streamlink` 及 YouTube 抓流所需的 `deno`，注明 Docker 镜像已内置）。
   - 在 `## 📚 文档与更新日志` 增加直播转播教程链接（遵循该节既有相对/站内 URL 风格）。
   - 严禁修改「🧑‍💻开发 / 架构概览 / 目录结构」段。
2. `docs/content/docs/tutorials/live-relay.md`（新建）：
   - 严格参照 `docs/README.md` 与 `docs/content/docs/tutorials/recording-and-masking.md` 的 Zola TOML front matter 格式（注意 `weight` 与现有教程协调，如 `weight = 140`），内容简洁直白、结构清晰：
     - 功能简介与 6 个网页页面总览（`/relay`、`/relay/setup`、`/relay/manage`、`/relay/settings`、`/relay/analytics`、`/relay/logs`）
     - 首次配置向导与从旧版 `bilistream` 导入加密备份步骤
     - 运行依赖说明（`ffmpeg` / `yt-dlp` / `streamlink` / `deno` 及 Docker 已内置说明）
     - 权限点概览（`relay.view` / `relay.control` / `relay.config` / `relay.manage` 等，须严格对照仓库 `permissions.rs` 实际权限名，不得编造！）
     - 数据存储位置（`data/relay/relay.db` 与 `data/relay/history.sqlite`）
3. `docs/content/docs/tutorials/_index.md` 与 `docs/README.md`：
   - 按现有列表格式登记 `live-relay.md`。
4. `docs/content/docs/guide/CHANGELOG.md`：
   - 仅在 `## 未发布` 下追加简明条目（记录新增直播转播整合、未配置态 412 规范化、Docker 内置 Deno）；严禁触碰历史已发布版本条目。

## 5. 冻结验收标准（不可修改，供自测与独立放行复跑）
1. **门禁 A（前端静态导出 + 类型与 Lint，310 字节，SHA-256 = `78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d`）**：
   ```bash
   npm run build && npx tsc --noEmit && npx eslint --max-warnings=0 "app/lib/relay*.ts" "app/ui/relay" "app/(app)/relay" && test -f out/relay.html && test -f out/relay/setup.html && test -f out/relay/manage.html && test -f out/relay/settings.html && test -f out/relay/analytics.html && test -f out/relay/logs.html
   ```
   （若无 `node_modules`，先执行 `timeout 300 npm ci` 并校验 `package-lock.json` 未变。）
2. **门禁 B（后端全量测试 + 编译 + 依赖红线，437 字节，SHA-256 = `662e3c8eca40c520597ed5226cc0c3898527fd8fcc60ab22cb290e93a23a9685`）**：
   ```bash
   cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo test --locked -p biliup-cli --lib access && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
   ```
   （外层 `timeout 1200`，前置 `export PATH="$HOME/.cargo/bin:$PATH"`。）
3. **门禁 C（专项自检）**：
   - 校验新增的未配置态 12 条 GET → `412` 集成测试与单元测试全部通过；
   - 在临时目录实测 `Dockerfile` 中 Deno `v2.9.8` 下载 + 双 SHA-256 校验 + Python zipfile 提取 + `deno --version`（完成后删除临时目录）；
   - 用 `python3` `tomllib` 解析校验 `docs/content/docs/tutorials/live-relay.md` 的 `+++ ... +++` TOML front matter 合法；
   - 确认 `git diff --name-only bc285ad5efcc4663160871277dec4c523d7f6698..HEAD` 全部落在第 3 节白名单内、`git diff --check` 退出码 0、锁文件零改动、所有新增提交署名邮箱为 `111715843+yayoinoyume@users.noreply.github.com`；
   - 卫生与磁盘检查：验前验后记录 `~/.config/bilistream/keys` 与 `/tmp/bilistream-*` 数量确认 `delta == 0`；自测结束后 `rm -rf target` 释放磁盘空间，确认 `git status --porcelain` 为空。

## 6. 交付与汇报要求
- 仅推送 `origin task/phase4/P4-01`，严禁触碰 `feat/relay-integration` 或 `master`，严禁自判 PASS。
- 最终回复直接提供完整报告（由编排者归档至 `docs/work/P4-01/report.md`，你不要向其他工作区写文件），包含：
  1. 分支名、`HEAD` SHA、`HEAD^{tree}` SHA、`base` SHA、`git diff --diff-algorithm=myers bc285ad5..HEAD | sha256sum` 指纹、完整改动文件清单（含增删行数）；
  2. 全部 12 条 GET + `/status` 未配置态修复点对照表（精确文件与行号）；
  3. 门禁 A / 门禁 B / 门禁 C 的真实命令、退出码、耗时与关键输出摘要；
  4. 卫生核对表（keys / tmp / 残留进程 / target 清理后 `df -h`）及未核边界/风险说明。
