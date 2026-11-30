# P4-01 独立放行验收任务书（r1：未配置态 412 规范化 + Dockerfile 内置 Deno + 直播转播文档）

你是独立放行者（运行于 WSL2 隔离工作树，**严禁**修改任何代码、**严禁**提交/推送/合并/删除分支）。
`P4-01` 已通过独立审查者只读审查（`VERDICT: NO_BLOCK`，P0=0 / P1=0）。请基于干净 detached HEAD 独立执行全部验收门禁，最终回复第 1 行必须精确输出 `VERDICT: PASS` 或 `VERDICT: FAIL`，紧跟单行 `jsonl` verdict 代码块（由编排者归档至 `docs/work/P4-01/verdict.jsonl`）与完整中文验收报告（归档至 `docs/work/P4-01/release-r1.md`）。

## 0. 环境准备与验前/验后双锚点核验
1. 环境：命令前务必 `export PATH="$HOME/.cargo/bin:$PATH"`，所有命令必须设置严格 `timeout`。
2. 隔离检出：
   `timeout 45 git fetch origin master feat/relay-integration task/phase4/P4-01 && git checkout --detach 3feace0996f5a3b633aef435e86bfeec0147d1f9`
3. **验前与验后**各核验一次以下全部锚点（统一使用 `git -c diff.algorithm=myers diff`），任意漂移即判 `FAIL`：
   - `HEAD == 3feace0996f5a3b633aef435e86bfeec0147d1f9`
   - `HEAD^1 == bc285ad5efcc4663160871277dec4c523d7f6698`（单提交，直连已放行 `feat/relay-integration` 基线）
   - `git rev-parse HEAD^{tree} == 5eb21f81395f6d0fabd9cdca2a29094c7be29521`
   - `git -c diff.algorithm=myers diff bc285ad5efcc4663160871277dec4c523d7f6698..3feace0996f5a3b633aef435e86bfeec0147d1f9 | sha256sum == 899b5d2bf6e48cfb83036bde876aaaa56493ff38198ed16007698b32b7173f93`
   - `git diff --name-only bc285ad5efcc4663160871277dec4c523d7f6698..3feace0996f5a3b633aef435e86bfeec0147d1f9` 精确等于以下 16 个文件（不多不少、零越界）：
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
   - 禁令文件零改动：`Cargo.toml`、`Cargo.lock`、`package.json`、`package-lock.json`、`docs/config.toml`、`docs/themes/**`、`docs/sass/**`、`docs/static/**`、`docs/content/docs/help/**`、`docs/content/docs/contributing/**`、`tauri-app/**`、`.github/**` 均不在变更清单内。
   - Git 署名：Author 与 Committer 邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`；
   - `git diff --check bc285ad5efcc4663160871277dec4c523d7f6698..3feace0996f5a3b633aef435e86bfeec0147d1f9` exit=0；`git status --porcelain` 空；
   - `git ls-remote --heads origin master feat/relay-integration task/phase4/P4-01` 3 分支精确一致：
     - `master` = `98370ec7cdfbc12003f945f3d529b3e173b1f9e2`
     - `feat/relay-integration` = `bc285ad5efcc4663160871277dec4c523d7f6698`
     - `task/phase4/P4-01` = `3feace0996f5a3b633aef435e86bfeec0147d1f9`

## 1. 卫生硬门禁（delta 必须严格 == 0）
- 验前记录 `~/.config/bilistream/keys` 文件数量与列表 SHA256、`/tmp/bilistream-*` 数量、现有 `biliup`/headless chromium 进程。
- 验后（完成全部 A/B/C 门禁后）对比：**`~/.config/bilistream/keys` 新增数严格 == 0**、`/tmp/bilistream-*` delta == 0、无残留测试/服务/浏览器进程；若单测在 `/tmp` 下产生本次新建的 `relay-unit-store-*` 目录，记录并按名清理，确保无新增残留。

## 2. 门禁 A：前端静态导出 + 类型与 Lint（310B，无尾换行 SHA256 `78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d`）
1. 若缺 `node_modules`，执行 `timeout 300 npm ci`（记录 `package-lock.json` sha256 前后一致）。
2. 核验以下命令正文（无尾换行）`wc -c == 310` 且 `sha256sum == 78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d`，外层 `timeout 300` 执行（必须 exit=0、0 error / 0 warning、6 个 HTML 非空）：
```bash
npm run build && npx tsc --noEmit && npx eslint --max-warnings=0 "app/lib/relay*.ts" "app/ui/relay" "app/(app)/relay" && test -f out/relay.html && test -f out/relay/setup.html && test -f out/relay/manage.html && test -f out/relay/settings.html && test -f out/relay/analytics.html && test -f out/relay/logs.html
```

## 3. 门禁 B：Rust 后端全量冻结验收（437B，无尾换行 SHA256 `662e3c8eca40c520597ed5226cc0c3898527fd8fcc60ab22cb290e93a23a9685`）
1. 前置 `export PATH="$HOME/.cargo/bin:$PATH"`。
2. 核验以下命令正文（无尾换行）`wc -c == 437` 且 `sha256sum == 662e3c8eca40c520597ed5226cc0c3898527fd8fcc60ab22cb290e93a23a9685`，外层 `timeout 1200` 执行（必须 exit=0，且确认 `relay_foundation` 中新增的未配置态 12 条 GET→412 集成测试与 `biliup-relay` 新增单元测试全部 `ok`）：
```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo test --locked -p biliup-cli --lib access && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```

## 4. 门禁 C：专项实测与真实 `biliup` 未配置态/已配置态端到端冒烟
1. **真实 `biliup` 独立进程端到端验证**（使用临时目录 `TMP_E2E=$(mktemp -d)`、临时空闲端口、独立 `BILISTREAM_KEY_FILE="$TMP_E2E/relay.key"`，严禁污染宿主机 `~/.config/bilistream/keys`）：
   - 启动编译出的 `target/debug/biliup server --no-auth`（或等效参数，cwd 指向 `$TMP_E2E`）；
   - **未配置态**：逐条请求全部 12 条 GET 端点（`/v1/relay/config`、`/v1/relay/channels`、`/v1/relay/areas`、`/v1/relay/banned-keywords`、`/v1/relay/niconico/default`、`/v1/relay/history/status`、`/v1/relay/history/summary`、`/v1/relay/history/sessions`、`/v1/relay/history/events`、`/v1/relay/history/stats`、`/v1/relay/crop/youtube`、`/v1/relay/ffmpeg-cache/youtube`），核实**全部返回 HTTP 412** 且 JSON 含 `"success":false` 与 `"code":"not_configured"`，**0 个 500**；
   - 请求 `GET /v1/relay/status`，核实返回 HTTP 200 且 `"success":false` 含首次配置中文提示；
   - **已配置态**：调用 `POST /v1/relay/setup/save-config` 写入最小合法配置（返回 200）后，复测上述只读 GET（特别包含 `history/{summary,sessions,events,stats}` 及 `config`/`channels`/`areas`/`banned-keywords`/`status`/`history/status`），核实**全部返回 HTTP 200 且 0 个 500 / 0 个 412**；
   - 若本机已有 Headless Chromium，分别在未配置态与已配置态快速加载 `/relay` 与 `/relay/settings`，确认 0 console error / 0 pageerror / 0 个 5xx（若本机无浏览器，明确写入「未核边界」）；
   - 发送 `SIGTERM` 优雅退出 `biliup`，确认 0 残留进程，删除 `$TMP_E2E`。
2. **`Dockerfile` Deno `v2.9.8` 独立实测**：
   - 在独立临时目录 `/tmp/deno-rel-$$` 按 `Dockerfile` 同等逻辑实测 x86_64 下载、zip SHA-256 校验、`python3 -m zipfile`/`zipfile` 单文件提取 `deno`、二进制 SHA-256 校验与 `deno --version`（必须输出 `deno 2.9.8`），随后删除临时目录并断言 `test ! -e /tmp/deno-rel-$$`；
   - 静态复核 `Dockerfile` 中 `amd64`/`arm64` 两套 URL 与双 SHA-256 字面值无截断/拼写错误，且 POSIX `sh -n` / `bash -n` 通过。
3. **文档与 CHANGELOG 校验**：
   - 用 `python3` `tomllib` 解析验证 `docs/content/docs/tutorials/live-relay.md` 的 `+++ ... +++` TOML front matter 合法且 `weight = 140`；
   - 确认 `docs/content/docs/guide/CHANGELOG.md` 仅在 `## 未发布` 段追加内容，历史版本条目零改动。

## 5. 验后清理（必须执行，释放 WSL2 磁盘）
- 验后双锚点与卫生核验全部完成后，执行 `rm -rf target` 释放构建产物，汇报释放体积与 `df -h .`。

## 6. 输出格式
- 第 1 行精确输出：`VERDICT: PASS` 或 `VERDICT: FAIL`。
- 紧跟单行 `jsonl` verdict 代码块，字段包含：
  `{"task_id":"P4-01","round":"r1","verdict":"PASS|FAIL","sha":"3feace0996f5a3b633aef435e86bfeec0147d1f9","base":"bc285ad5efcc4663160871277dec4c523d7f6698","tree":"5eb21f81395f6d0fabd9cdca2a29094c7be29521","diff_sha256":"899b5d2bf6e48cfb83036bde876aaaa56493ff38198ed16007698b32b7173f93","fe_cmd_sha256":"78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d","fe_exit":0,"fe_duration_sec":0,"be_cmd_sha256":"662e3c8eca40c520597ed5226cc0c3898527fd8fcc60ab22cb290e93a23a9685","be_exit":0,"be_duration_sec":0,"e2e_unconfigured_412":12,"e2e_configured_5xx":0,"deno_selftest_exit":0,"toml_check_exit":0,"hygiene_keys_delta":0,"hygiene_tmp_delta":0,"at":"<ISO-8601>"}`
- 随后给出完整中文验收报告（环境版本、双锚点验前/验后表、门禁 A/B/C 实测数据、卫生核对表、磁盘清理记录与「未核边界」）。
