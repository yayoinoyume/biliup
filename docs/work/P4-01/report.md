任务完成。完整报告如下（编排者可直接归档为 `docs/work/P4-01/report.md`）。

## 1. 分支 / SHA / 指纹 / 改动清单

| 项 | 值 |
|---|---|
| 任务分支 | `task/phase4/P4-01`（worktree 原名 `session/35a3aae5`，已 `git branch -m` 改名；已推送 `origin`） |
| `HEAD` | `3feace0996f5a3b633aef435e86bfeec0147d1f9` |
| `HEAD^{tree}` | `5eb21f81395f6d0fabd9cdca2a29094c7be29521` |
| `base` | `bc285ad5efcc4663160871277dec4c523d7f6698`（tree `7b940bd76d850518a185a7e593fdd3ffd9f07d7b`） |
| diff 指纹 | `git diff --diff-algorithm=myers bc285ad..HEAD \| sha256sum` = `899b5d2bf6e48cfb83036bde876aaaa56493ff38198ed16007698b32b7173f93` |
| 提交 | 1 个：`fix(relay): 未配置态只读接口统一 412，Dockerfile 内置 deno，补直播转播文档` |
| 署名 | `YAYOIの夢 <111715843+yayoinoyume@users.noreply.github.com>`（Author + Committer；环境注入了 `GIT_AUTHOR_EMAIL/COMMITTER_EMAIL=yayoi13@yayoi.uk`，提交时显式覆盖） |
| 远端 | `origin/task/phase4/P4-01` = 同一 SHA；`origin/feat/relay-integration` 仍为 `bc285ad`（未触碰）、`master` 未触碰 |

改动文件（`git diff --numstat base..HEAD`，16 个，共 +380 / −31）：

| 文件 | +/− |
|---|---|
| `Dockerfile` | 27 / 0 |
| `README.md` | 14 / 0 |
| `app/lib/relay.ts` | 1 / 0 |
| `app/lib/relay-format.ts` | 1 / 0 |
| `crates/biliup-cli/tests/relay_foundation.rs` | 95 / 2 |
| `crates/biliup-relay/src/config.rs` | 52 / 1 |
| `crates/biliup-relay/src/webui/api/mod.rs` | 63 / 0 |
| `crates/biliup-relay/src/webui/api/config.rs` | 8 / 6 |
| `crates/biliup-relay/src/webui/api/stream_control.rs` | 8 / 6 |
| `crates/biliup-relay/src/webui/api/status.rs` | 7 / 8 |
| `crates/biliup-relay/src/webui/api/crop.rs` | 6 / 8 |
| `crates/biliup-relay/src/webui/api/history.rs` | 3 / 0 |
| `docs/README.md` | 1 / 0 |
| `docs/content/docs/tutorials/_index.md` | 1 / 0 |
| `docs/content/docs/tutorials/live-relay.md`（新建） | 89 / 0 |
| `docs/content/docs/guide/CHANGELOG.md` | 4 / 0 |

## 2. 未配置态修复点对照表

公共机制（未配置判定 = 专有 `NotConfiguredError`，或 `io::ErrorKind::NotFound`；其余 io 错误 / 序列化错误一律真实故障）：

- `crates/biliup-relay/src/config.rs:981` `struct NotConfiguredError`
- `crates/biliup-relay/src/config.rs:993` `pub(crate) fn is_not_configured_error`（先 `error.is::<NotConfiguredError>()`，再精确 `downcast_ref::<io::Error>()` + `kind() == NotFound`）
- `crates/biliup-relay/src/config.rs:1029` `read_config` 的 `.ok_or(NotConfiguredError("尚未配置，请完成设置向导"))`（对外文案不变）
- `crates/biliup-relay/src/webui/api/mod.rs:46/49` `NOT_CONFIGURED_CODE` + `not_configured_response()` → `412` + `{"success":false,"code":"not_configured","message":"尚未配置，请完成设置向导"}`
- `crates/biliup-relay/src/webui/api/mod.rs:62` `config_read_response()` → 未配置 412，其余 `500` 且 `tracing::error!` 脱敏记一条

| # | 接口（GET） | 修复位置 | 方式 |
|---|---|---|---|
| 1 | `/v1/relay/config` | `webui/api/config.rs:24-25` | `load_config().map_err(\|e\| config_read_response(&*e))`，返回类型改 `Result<Json,_ , Response>` |
| 2 | `/v1/relay/channels` | `stream_control.rs:535-538` | `read_document` 错误走 `config_read_response` |
| 3 | `/v1/relay/areas` | `stream_control.rs:541-544` | 同上 |
| 4 | `/v1/relay/banned-keywords` | `stream_control.rs:553-555` | 同上 |
| 5 | `/v1/relay/niconico{session}` | `status.rs:591-594` | `load_config()` 错误走 `config_read_response` |
| 6 | `/v1/relay/history/status` | `history.rs:777-782`（守卫 `:780`） | `Err(e) if is_not_configured_error(&*e) => not_configured_response()`，其余仍 `fail(500,"读取配置失败")` |
| 7 | `/v1/relay/history/summary` | `history.rs:603 handle_admitted`（守卫 `:610`） | 同上，`summary` 经 `handle("summary",…)` |
| 8 | `/v1/relay/history/sessions` | 同上（`:636` 起 handler → `handle_admitted`） | 同上 |
| 9 | `/v1/relay/history/events` | 同上 | 同上 |
| 10 | `/v1/relay/history/stats` | 同上 | 同上 |
| 11 | `/v1/relay/crop/{platform}` | `crop.rs:373-376` | `load_config()` 错误走 `config_read_response` |
| 12 | `/v1/relay/ffmpeg-cache/{platform}` | `crop.rs:444-447` | 同上 |
| — | `GET /v1/relay/status` 文案修复 | `status.rs:374`（原 `err.contains("No such file")`）→ `is_not_configured_error(&*e)`，命中分支 `status.rs:382` 「配置文件不存在，请完成首次设置」，HTTP 仍 200 + `success:false` | 语义不变，仅判定换实现 |
| — | 前端 412 映射 | `app/lib/relay.ts:31` `412: 'not_configured'`；`app/lib/relay-format.ts:100` `412: '尚未完成首次配置，请先完成设置向导'` | `relayRequest` 已有的 `body.code ?? errorCodeFor(status)` 会原样透出 `not_configured` 与后端中文 `message`；未触碰 `settings/page.tsx` / `AreaCatalogPicker` |

新增测试：

- 单元（`crates/biliup-relay`）：`config.rs:1417` 空存储 → 判定为未配置且文案为「尚未配置，请完成设置向导」；`config.rs:1429` PermissionDenied / InvalidData / `io::Error::other` / serde 错误 → 都不算未配置；`webui/api/mod.rs:115` 412 + `code=not_configured` + 非空 message；`webui/api/mod.rs:133` 未配置 412 / 其它 500。
- 集成（`crates/biliup-cli/tests/relay_foundation.rs`）：`:673` 12 条路由常量表（`{platform}` 用 `youtube`）、`:688` `seed_min_channels`、`:694` 测试体——空数据目录（独立 `BILISTREAM_KEY_FILE`）逐条断言 `412` + `success==false` + `code=="not_configured"` + 非空 message；`/v1/relay/status` 断言 `200` + `"success":false` + 命中「配置文件不存在，请完成首次设置」；写入最小 config/channels/areas 后 12 条全部 `≠412`，其中 8 条只依赖这三份文档的断言 `200`；`:243` 旧注释（缺文档 → 500）已改为「写端点被拒、只读 GET 是 412」。

## 3. 门禁真实执行结果

**前置**：`timeout 300 npm ci` → 退出 0，12.1s；`git status --porcelain -- package.json package-lock.json` 输出为空（锁文件零改动）。

**门禁 A**（37.6s，退出 0）
```bash
timeout 1200 bash -c 'npm run build && npx tsc --noEmit && npx eslint --max-warnings=0 "app/lib/relay*.ts" "app/ui/relay" "app/(app)/relay" && test -f out/relay.html && test -f out/relay/setup.html && test -f out/relay/manage.html && test -f out/relay/settings.html && test -f out/relay/analytics.html && test -f out/relay/logs.html'
```
关键输出：Next 静态导出列出 `○ /relay`、`○ /relay/analytics`、`○ /relay/logs`、`○ /relay/manage`、`○ /relay/settings`、`○ /relay/setup`；`tsc --noEmit` 与 `eslint --max-warnings=0` 无输出；`GATE_A_EXIT=0`。

**门禁 B**（211.9s，退出 0；`export PATH="$HOME/.cargo/bin:$PATH"`，外层 `timeout 1200`）
```bash
timeout 1200 bash -c 'cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo test --locked -p biliup-cli --lib access && cargo check --locked --workspace --all-targets && test "$(rg -c '"'"'^name = "libsqlite3-sys"$'"'"' Cargo.lock)" = "1" && ! rg -q '"'"'^name = "(native-tls|openssl-sys)"$'"'"' Cargo.lock'
```
输出摘要：`GATE_B_EXIT=0`；`biliup-relay` 752 passed / 0 failed（doc-tests 6 passed），`relay_foundation` 5 passed（含新测试，`grep -c 'relay_read_endpoints_answer_412_before_the_wizard_ran \.\.\. ok'` = 1），`serve_on_listener` 1 passed，`--lib permissions` 13 passed，`--lib access` 7 passed；`cargo check --workspace --all-targets` 通过；两条锁文件红线断言通过。
（说明：首次执行因我新增测试里 `\"success\"` 转义在使用写文件工具链时被吞掉导致编译错，修正为 raw string `r#""success":false"#` 后重跑即上面这条全绿结果。）

**门禁 C**

1. 未配置态 12 条 GET 集成测试 + 4 个单元测试全部通过（即门禁 B 中的记录）。
2. Dockerfile Deno 自测（独立 `/tmp/deno`，5.2s，退出 0）——按 Dockerfile 同等逻辑在 x86_64 实测：`curl` 下载 `deno-x86_64-unknown-linux-gnu.zip` → `e890975b…4609 /tmp/deno/deno.zip: OK` → `python3 -c "import zipfile; …extract('deno', …)"` → `368bca08…bda7 /tmp/deno/deno: OK` → `install -m 0755` → `deno 2.9.8 (stable, release, x86_64-unknown-linux-gnu)`，随后 `rm -rf /tmp/deno`，`test ! -e /tmp/deno` 通过，打印 `LOCAL_DENO_SELFTEST_OK`。
3. `python3 -c "import tomllib; tomllib.loads(front_matter)"` → `TOML OK 直播转播（Relay） 140 ['lead', 'toc', 'top']`。
4. `git diff --name-only bc285ad..HEAD` = 16 个文件，全部命中白名单（脚本断言「outside whitelist: []」，且白名单 16 项无遗漏）；`git diff --check bc285ad..HEAD` 退出 0；`Cargo.toml / Cargo.lock / package.json / package-lock.json` 零改动；提交署名邮箱断言通过。
5. 卫生：见下表。

## 4. 卫生核对表

| 项 | 验前 | 验后 | delta |
|---|---|---|---|
| `~/.config/bilistream/keys` 文件数 | 55（无 4 小时内新文件） | 55（`find -newermt '-4 hours'` = 0） | 0 |
| `/tmp/bilistream-*` | 2176（最新 mtime 为 11-25 00:08，均早于本会话） | 2176（`-newermt '-4 hours'` = 0） | 0 |
| 本 crate 单测自建 `/tmp/relay-unit-store-*` | — | 本会话新增 5 个（来自 `cargo test`），已按名删除 | 已清理，剩余新文件 0 |
| 残留进程 | — | 无 `biliup` 服务进程（`pgrep -af` 仅命中会话自身/ryugi-hook） | 0 |
| `target/` | 23G/24.4GiB | `cargo clean` → `Removed 17348 files, 24.4GiB` | 已清空 |
| `df -h /` | 45G used / 912G avail | 39G used / 918G avail | 释放约 6G 净增可用 |
| `git status --porcelain` | — | 0 行（`.work/` 临时目录已删除） | 干净 |

## 5. 与任务书的偏差 / 决策（供编排者确认）

1. **niconico 路由实际路径是 `GET /v1/relay/niconico{session}`**（`crates/biliup-cli/src/server/api/relay.rs:131`，hexdump 核实为 `"/v1/relay/niconico{session}"`），不是任务书写的 `/v1/relay/niconico/.../status`。测试按真实路径请求。
2. **`/status` 未配置文案的断言放在集成测试**（全新进程 + 空数据目录 + `200` + 文案命中），单元测试只覆盖「未配置判定 + 412 响应体」。原因：`get_status()` 先读进程级 `STATUS_CACHE`，`crates/biliup-relay/src/webui/state.rs` 的单测会 `update_status_cache(StatusData::default())`，同进程内直接对 `get_status()` 断言会随执行顺序 flaky。
3. **文档里的权限名以 `permissions.rs` 为准**：实际是 `relay.view` / `relay.control` / `relay.config` / `relay.cluster`（没有 `relay.manage`）。`relay.cluster` 当前无任何路由使用，文档只按 `use-me.ts` 的既有文案写「管理转播集群」。
4. **数据路径按代码核实**：存储 `data_dir` = `data/relay`（健康检查测试断言 `data/relay/relay.db`），因此 `history.sqlite` 落在 `data/relay/history.sqlite`，与任务书一致；文档即按这两条写。
5. 文档 `weight = 140`（现有 100 / 110 / 115，无冲突）。

## 6. 未核边界与风险

- **未执行 `docker build`**：只按 Dockerfile 同等逻辑（x86_64/amd64）实测下载 + zip SHA-256 + Python zipfile 单文件提取 + 二进制 SHA-256 + `deno --version`；**arm64 的 URL/SHA-256 未实测**（本机 x86_64），是任务书给定值，真机构建前不会被验证；镜像整体构建（node/rust 两个 builder 阶段）也未在本机跑。
- **未跑 `zola build`**：本机 `zola: absent`，文档只做了 TOML front matter 解析校验与人工通读，站内链接（`@/docs/tutorials/live-relay.md`）未经 Zola 解析验证。
- **未做真实外呼验证**：未实际抓取 YouTube/Twitch/Niconico 流、未真实开播；只验证了未配置态/已配置态的 HTTP 契约与既有全量测试（离线用例）。
- 已配置态「100% 不变」的证据是：既有 752 个 `biliup-relay` 单测、5 个 `relay_foundation` 集成测试（含角色矩阵与 `/config`、`/manage/areas` 必须 200 的断言）全部通过 + 新增测试里「写入最小配置后 8 条端点断言 200」；未逐字段比对 JSON schema 快照。
- 我自判：**PASS 与否由独立放行人裁决**，本文只给证据。
