# P4-01 独立只读审查任务书（r1：未配置态 412 规范化 + Dockerfile 内置 Deno + 直播转播文档）

你是独立只读审查者（**严禁**修改任何仓库文件，**严禁**提交/推送，**严禁**安装依赖或跑重型构建；最终回复正文第一行必须是 `VERDICT: NO_BLOCK` 或 `VERDICT: BLOCK`，由编排者归档至 `docs/work/P4-01/review-r1.md`）。

## 0. 审前/审后双锚点与合规硬核验（统一用 myers 口径）
1. 进入仓库后执行 `git fetch origin task/phase4/P4-01 feat/relay-integration master && git checkout --detach 3feace0996f5a3b633aef435e86bfeec0147d1f9`；审前与审后各核验一次以下全部指纹，必须严格一致：
   - `HEAD == 3feace0996f5a3b633aef435e86bfeec0147d1f9`
   - `HEAD^1 == bc285ad5efcc4663160871277dec4c523d7f6698`（单提交，直连已放行 `feat/relay-integration` 基线）
   - `git rev-parse HEAD^{tree} == 5eb21f81395f6d0fabd9cdca2a29094c7be29521`
   - `git -c diff.algorithm=myers diff bc285ad5efcc4663160871277dec4c523d7f6698..3feace0996f5a3b633aef435e86bfeec0147d1f9 | sha256sum == 899b5d2bf6e48cfb83036bde876aaaa56493ff38198ed16007698b32b7173f93`
   - `git status --porcelain` 空；`git diff --check bc285ad5efcc4663160871277dec4c523d7f6698..3feace0996f5a3b633aef435e86bfeec0147d1f9` exit=0
2. 白名单与零越界核验：
   - `git diff --name-only bc285ad5efcc4663160871277dec4c523d7f6698..3feace0996f5a3b633aef435e86bfeec0147d1f9` 仅包含以下 16 个文件（不多不少、零越界）：
     - `Dockerfile`
     - `README.md`
     - `app/lib/relay.ts`
     - `app/lib/relay-format.ts`
     - `crates/biliup-cli/tests/relay_foundation.rs`
     - `crates/biliup-relay/src/config.rs`
     - `crates/biliup-relay/src/webui/api/mod.rs`
     - `crates/biliup-relay/src/webui/api/config.rs`
     - `crates/biliup-relay/src/webui/api/stream_control.rs`
     - `crates/biliup-relay/src/webui/api/status.rs`
     - `crates/biliup-relay/src/webui/api/history.rs`
     - `crates/biliup-relay/src/webui/api/crop.rs`
     - `docs/README.md`
     - `docs/content/docs/tutorials/_index.md`
     - `docs/content/docs/tutorials/live-relay.md`
     - `docs/content/docs/guide/CHANGELOG.md`
   - 零改动 `Cargo.toml`、`Cargo.lock`、`package.json`、`package-lock.json`、`docs/config.toml`、`docs/themes/**`、`docs/sass/**`、`docs/static/**`、`docs/content/docs/help/**`、`docs/content/docs/contributing/**`、`tauri-app/**`、`.github/**`。
3. Git 署名与远端分支核验：
   - Author 与 Committer 邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`；
   - `git ls-remote --heads origin master feat/relay-integration task/phase4/P4-01` 确认：
     - `master == 98370ec7cdfbc12003f945f3d529b3e173b1f9e2`
     - `feat/relay-integration == bc285ad5efcc4663160871277dec4c523d7f6698`
     - `task/phase4/P4-01 == 3feace0996f5a3b633aef435e86bfeec0147d1f9`

## 1. 四大专项精审清单（须逐项给出文件:行号实证）

### 专项 1：未配置态 412 与真实内部故障 500 精确区分（12 条 GET + `/status` + 测试）
对照 `crates/biliup-relay/src/config.rs`、`crates/biliup-relay/src/storage/**`、`crates/biliup-relay/src/webui/api/{mod,config,stream_control,status,history,crop}.rs`、`crates/biliup-cli/src/server/api/relay.rs` 及 `crates/biliup-cli/tests/relay_foundation.rs` 逐项核查：
1. **错误判别精确性（`NotConfiguredError` 与 `is_not_configured_error`）**：
   - 检查 `read_config` / `load_config` / `storage::read_document` 的真实返回错误链：`is_not_configured_error` 是否既能准确命中缺失 `config.json`/`channels.json`/`areas.json`（含可能的 `source()` 错误链包装情况），又**绝不**把真实内部故障（权限拒绝 `PermissionDenied`、数据库/加密损坏、JSON 反序列化失败、无效数据、其他 `io::ErrorKind`）误判成 412？
   - 检查对外文案是否仍保留 `"尚未配置，请完成设置向导"` 不破坏既有契约。
2. **12 条 GET 端点逐条核验**：
   - `GET /v1/relay/config`
   - `GET /v1/relay/channels`
   - `GET /v1/relay/areas`
   - `GET /v1/relay/banned-keywords`
   - `GET /v1/relay/niconico{session}`（同时核实建造者说明：路由在 `crates/biliup-cli/src/server/api/relay.rs` 确实为 `/v1/relay/niconico{session}` 而非 `/v1/relay/niconico/.../status`）
   - `GET /v1/relay/history/status`
   - `GET /v1/relay/history/summary`
   - `GET /v1/relay/history/sessions`
   - `GET /v1/relay/history/events`
   - `GET /v1/relay/history/stats`
   - `GET /v1/relay/crop/{platform}`（重点核查：传入非法 `{platform}` 时是否仍先校验参数返回 400，而不是被未配置态 412 抢先掩盖？已配置态响应是否 100% 不变？）
   - `GET /v1/relay/ffmpeg-cache/{platform}`（同上）
   - 扫描全部 `/v1/relay/*` GET 路由，确认无第 13 条未配置会 500 的漏网只读端点。
3. **响应体与日志安全**：
   - 统一响应严格为 `StatusCode::PRECONDITION_FAILED`（412）+ `{"success":false,"code":"not_configured","message":"..."}`；
   - `config_read_response()`（及 `history.rs` 的 500 分支）记录日志时是否安全脱敏，绝不泄漏密码/Cookie/加密密钥等敏感信息。
4. **`GET /v1/relay/status` 修复**：
   - 原 `err.contains("No such file")` 替换为 `is_not_configured_error` 后，未配置时是否准确命中「配置文件不存在，请完成首次设置」且保持 HTTP 200 + `success:false`？已配置态及缓存命中路径是否 100% 不变？
5. **单元测试与集成测试质量**：
   - 检查 `crates/biliup-relay` 新增单测和 `crates/biliup-cli/tests/relay_foundation.rs` 新增集成测试：是否真正测试了全部 12 条 GET 返回 412 + 结构化 JSON、`/status` 返回 200 + 预期文案、写入最小配置后恢复非 412（且 8 条只依赖三文档的断言 200）？
   - 检查 `relay_foundation.rs` 是否严格隔离 `BILISTREAM_KEY_FILE` 与临时目录（无污染宿主 `~/.config/bilistream/keys` 或 `/tmp/bilistream-*` 风险），旧注释更新是否准确，是否存在潜在 flaky/竞态。

### 专项 2：前端 412 语义映射与 6 页面未配置态行为
对照 `app/lib/relay.ts`、`app/lib/relay-format.ts` 及 `app/(app)/relay/**`、`app/ui/relay/**` 核查：
1. `STATUS_ERROR_CODES` 新增 `412: 'not_configured'` 与 `HTTP_STATUS_TEXT` 新增 `412: '尚未完成首次配置，请先完成设置向导'` 的类型与风格是否与既有代码一致；
2. 追踪 `relayRequest` 收到 `412 + {"success":false,"code":"not_configured","message":"..."}` 后的错误对象字段，确认 `settings/page.tsx` 自动切换「存储与备份」、`AreaCatalogPicker` 回退以及其余页面（`/relay`、`/relay/setup`、`/relay/manage`、`/relay/analytics`、`/relay/logs`）在未配置态下不会出现逻辑破坏、误判为 401/403 或崩溃。

### 专项 3：`Dockerfile` 多架构 Deno `v2.9.8` 安装审查
对照 `Dockerfile` 全文核查：
1. **POSIX `/bin/sh` 兼容性（极易踩坑，必查！）**：Docker `RUN` 默认用 Debian `/bin/sh`（`dash`）执行，逐行检查新增 `RUN` 指令是否存在任何 bashism（如 `set -o pipefail`、`[[ ... ]]`、数组、`local` 非标用法等导致 `docker build` 直接报错的写法）；
2. **架构映射与双 SHA-256 精确核对**：
   - `amd64`：`https://github.com/denoland/deno/releases/download/v2.9.8/deno-x86_64-unknown-linux-gnu.zip`
     - zip SHA-256：`e890975bc2549807bbcc0b584ffafda72cc7c93349dd99c80483dd784f6c4609`
     - 二进制 SHA-256：`368bca08999e02c6911b8f248167b582276b1f547db5712b6e736d7eda1dbda7`
   - `arm64`：`https://github.com/denoland/deno/releases/download/v2.9.8/deno-aarch64-unknown-linux-gnu.zip`
     - zip SHA-256：`d49596c20b9788cf8f5d8ddf644103d4bde56ed239753f0bdb92ba9361d51905`
     - 二进制 SHA-256：`b484f780e5149ca05c673f1f79f7fb466f12a2295933bdad917af4a8a5c020e8`
   - 其他架构：输出清晰提示并优雅跳过（退出 0 不中断构建）；
3. **提取与清理安全性**：
   - 是否使用镜像自带 `python3` 的 `zipfile` 仅提取 `deno` 单文件到临时目录、校验解压后二进制 SHA-256、`install -m 0755` 到 `/usr/local/bin/deno`、运行 `/usr/local/bin/deno --version`、并彻底删除临时目录（含失败时不遗留多余文件或 `rm -rf` 风险）；
   - 是否确认基础镜像阶段确实已安装 `curl`、`ca-certificates`、`python3`、`sha256sum`、`install`，且 `ARG TARGETARCH` 在该 `FROM` 阶段已正确声明在作用域内！（注意 Docker 多阶段构建中 `ARG TARGETARCH` 必须在 `FROM ... AS biliup` 之后声明才生效！）
   - 确认 `pip3 install`、`ENTRYPOINT`、`CMD` 与原有 FFmpeg/字体下载层零改动。

### 专项 4：文档准确性、Zola 格式与红线审查
逐个检查 `README.md`、`docs/README.md`、`docs/content/docs/tutorials/_index.md`、`docs/content/docs/tutorials/live-relay.md`、`docs/content/docs/guide/CHANGELOG.md`：
1. `README.md`：未改动「🧑💻开发 / 架构概览 / 目录结构」段；术语明确为「直播转播（Relay）」不与 Fleet 内嵌 relay 混淆；链接格式与既有章节一致；
2. `docs/content/docs/tutorials/live-relay.md`：
   - 用 `timeout 15 python3` + `tomllib` 实测校验 `+++ ... +++` TOML front matter 合法；核对 `weight = 140` 与现有教程无冲突；
   - 核对站内链接（`@/docs/...`）语法与相邻教程一致；
   - 对照仓库真实源码核验：6 个路由路径、依赖（`ffmpeg`/`yt-dlp`/`streamlink`/`deno`）、权限名（对照 `crates/biliup-cli/src/server/infrastructure/permissions.rs` 与 `app/lib/use-me.ts` 验证 `relay.view`/`relay.control`/`relay.config`/`relay.cluster`）、数据路径（验证 `data/relay/relay.db` 与 `data/relay/history.sqlite`），绝无编造或事实错误；
3. `docs/content/docs/tutorials/_index.md` 与 `docs/README.md`：列表登记格式与相邻条目一致；
4. `docs/content/docs/guide/CHANGELOG.md`：仅修改 `## 未发布` 段，下方已发布历史条目零改动。

## 2. 严重度分级与输出格式
- **P0（必须 BLOCK）**：`Dockerfile` 在标准 `/bin/sh`(dash) 或多阶段 `ARG TARGETARCH` 作用域下会构建失败、URL/SHA 错误、未配置态仍有漏网 500 或把真实故障吞成 412、破坏已配置态契约、前端 412 引发崩溃/逻辑破损、文档严重事实错误或损坏 Zola front matter、白名单/禁令/署名违规；
- **P1（必须 BLOCK）**：明显边界缺陷（如 `crop/{platform}` 非法参数被 412 抢先掩盖、`is_not_configured_error` 漏掉错误链包装、测试未真正隔离宿主机 key/tmp 路径、日志泄漏敏感信息）；
- **P2（不阻塞，记录供后续打磨）**：轻量文案、注释、代码结构优化建议。
- 仅当 `P0 == 0 && P1 == 0` 且全部双锚点/白名单/禁令核验通过时，正文第一行输出 `VERDICT: NO_BLOCK`；否则第一行输出 `VERDICT: BLOCK` 并给出精确 `文件:行号`、复现推理与最小修复方案。
- 输出末尾列出「未核边界」。
