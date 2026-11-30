# 任务书：INV-P4-01（Phase 4 精简收尾前置只读调查）

## 1. 背景与目标
用户已明确裁决 Phase 4 范围：**暂不做** QQ 机器人通知、独立只读公开状态页、Tauri 系统托盘及 Phase 5 多节点推流集群；**只做**一个精简收尾任务（`P4-01`），包含三项：
1. 修复全新安装未完成配置向导（未配置态）时，`/v1/relay/*` 只读接口返回 HTTP 500 的问题；
2. 更新 `biliup` 现有 `Dockerfile`，补齐转播抓 YouTube 直播所需的 `deno` 依赖（遵循仓库既有固定版本 + SHA-256 校验与多架构惯例）；
3. 更新 `biliup` 现有用户文档，补充直播转播（Relay）功能说明与依赖说明。

本任务（`INV-P4-01`）为**纯只读调查取证**，禁止修改任何仓库代码、禁止写任何文件或提交，仅输出带精确文件路径、行号与源码引用的证据包，供编排者编写 `P4-01` 建造者任务书。

## 2. 强制代码锚点与只读纪律
- 目标仓库：`yayoinoyume/biliup`
- 目标分支与提交：`origin/feat/relay-integration` = `bc285ad5efcc4663160871277dec4c523d7f6698`（`tree` = `7b940bd76d850518a185a7e593fdd3ffd9f07d7b`）
- 开始调查前先核对 `git rev-parse HEAD` 是否为 `bc285ad5efcc4663160871277dec4c523d7f6698`（若不是，先 `git fetch origin feat/relay-integration && git checkout --detach bc285ad5efcc4663160871277dec4c523d7f6698`）；不要碰 `master`，不要修改、提交或推送任何文件。
- 所有命令设置超时；禁止编造或猜测，未查证项一律标 `UNKNOWN`。

## 3. 调查清单（必须逐项给出精确文件路径 + 行号 + 关键代码事实）

### 块 A：未配置态 500 根因与前后端契约全盘排查
1. 通读 `crates/biliup-cli/src/server/api/relay.rs` 路由表及所有 `/v1/relay/*` GET（及只读）handler，找出所有在「全新空目录、未完成配置向导（缺少 `config.json` / `cookies.json`）」下会返回 500（或任何 5xx）的接口完整清单（包括但不限于此前实测发现的 `config`、`channels`、`areas`、`history/status`，检查还有没有其他漏网 GET 接口）。
2. 对每一条会报 500 的接口，给出完整错误链路：从 handler → `biliup-relay` 内部调用 → 抛出的错误类型/文案（例如 `尚未配置，请完成设置向导`）→ HTTP 状态码映射位置（精确到文件与行号）。
3. 检查 `crates/biliup-relay` 中 `storage` / `config` / `history` 在未配置态下的读取接口，确认它们当前返回值类型（`Option` / `Result` / 默认值）及错误变体。
4. 检查所有前端代码 `app/lib/relay.ts`、`app/lib/relay-events.ts`、`app/ui/relay/**`、`app/(app)/relay/**`：
   - 进入 `/relay` 以及 `/relay/setup`、`/relay/manage`、`/relay/settings`、`/relay/analytics`、`/relay/logs` 这 6 个页面时，在未配置态（`needs_setup: true` / `config_exists: false`）会各自触发哪些 `/v1/relay/*` 请求？
   - 前端 `RelayError` / 请求封装 / 各页面组件目前如何处理这些接口返回 200（带空值/默认结构）vs 非 2xx（如 404/412/500）？尤其查清：哪些页面在 `needs_setup: true` 时还会并发发 `/config`、`/channels`、`/areas`、`/history/*` 请求？
5. 搜索 `crates/biliup-cli/tests/`、`crates/biliup-cli/src/`、`crates/biliup-relay/` 中所有测试，列出**任何明确断言未配置态返回 500 或依赖当前错误文案/状态码的现有测试**（精确文件与行号）。

### 块 B：Dockerfile 补齐 `deno` 依赖摸底
1. 搜索 `crates/biliup-relay` 与 `crates/biliup-cli` 中所有提及 `deno` 或 `deps/status` 的代码，精确列出：
   - `deps/status` 如何查找 `deno`（检查 `PATH`、配置项还是环境变量）？如何解析版本号？有没有最低版本要求或推荐版本提示？
   - 抓流 / `yt-dlp` 调用处是否传递 `deno` 路径或依赖 `PATH` 中的 `deno`？
2. 完整阅读 `Dockerfile`、`docker-compose.yml`、`.github/workflows/docker-publish.yml`，列出：
   - 运行阶段镜像基底（Debian 版本、已安装工具如 `curl`/`wget`/`unzip`/`xz-utils`）、支持的 CPU 架构（`amd64`/`arm64` 等）以及 `Dockerfile` 安装外部二进制（如 `ffmpeg`、字体）的固定版本 + SHA-256 校验规范。
   - `Dockerfile` 里的 `yt-dlp` 版本要求是否对 `deno` 有特殊要求（如 `--js-runtimes deno` 或默认发现 `/usr/local/bin/deno`）。
3. 尝试只读查询一次 Deno GitHub Releases 最新稳定版（v2.x）中 Linux `x86_64-unknown-linux-gnu` 和 `aarch64-unknown-linux-gnu` 的正式发布压缩包文件名、下载 URL 和官方 `.sha256sum`（用 `curl -fsSL --max-time 15` 查 GitHub API `https://api.github.com/repos/denoland/deno/releases/latest`，禁止下载大包或执行脚本；如无网或超时则如实标 `UNKNOWN`）。

### 块 C：项目文档结构与检查门禁摸底
1. 检查 `README.md`、`docs/README.md`、`docs/config.toml`、`docs/content/` 的完整目录树与现有功能章节布局。
2. 检查 `.github/workflows/docs-publish.yml`（及其他 workflow），确认文档站使用什么构建工具（如 Zola）、是否有链接/格式校验命令。
3. 列出所有适合补充「直播转播（Relay）」简介、入口路径、核心依赖（含 `deno`）与配置说明的精确文档文件路径与插入位置，且确认哪些文件**不应改动**（如历史 changelog、翻译模板若未动则说明现状）。

## 4. 汇报要求
- 纯只读调查：不要提设计方案拍板，也不要修改任何文件；把证据按 块 A / 块 B / 块 C 结构化完整直接返回在你的最终回复中（由编排者归档到 `docs/work/INV-P4-01/evidence.md`）。
- 汇报结尾确认 `git status --porcelain` 为空、`HEAD` 仍为 `bc285ad5efcc4663160871277dec4c523d7f6698`。
