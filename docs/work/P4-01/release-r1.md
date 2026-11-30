VERDICT: PASS

```jsonl
{"task_id":"P4-01","round":"r1","verdict":"PASS","sha":"3feace0996f5a3b633aef435e86bfeec0147d1f9","base":"bc285ad5efcc4663160871277dec4c523d7f6698","tree":"5eb21f81395f6d0fabd9cdca2a29094c7be29521","diff_sha256":"899b5d2bf6e48cfb83036bde876aaaa56493ff38198ed16007698b32b7173f93","fe_cmd_sha256":"78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d","fe_exit":0,"fe_duration_sec":39.2,"be_cmd_sha256":"662e3c8eca40c520597ed5226cc0c3898527fd8fcc60ab22cb290e93a23a9685","be_exit":0,"be_duration_sec":442,"e2e_unconfigured_412":12,"e2e_configured_5xx":0,"deno_selftest_exit":0,"toml_check_exit":0,"hygiene_keys_delta":0,"hygiene_tmp_delta":0,"at":"2026-11-25T13:43:14Z"}
```

结论：全部冻结门禁在干净 detached HEAD `3feace0996f5a3b633aef435e86bfeec0147d1f9` 上原样通过，验前/验后双锚点无漂移，PASS 绑定该 SHA。

## 环境与验前锚点

| 项 | 值 |
|---|---|
| 机器 | WSL2 Ubuntu-26.04 x86_64，32 核 / 46GB |
| node / npm | v26.13.1 / 12.2.2 |
| package-lock.json | `65c49b278339071a4b5c8c60a319bacae71009b6fb3dc4fdd010077052a7a603`（`npm ci` 前后一致） |
| cargo / rustc | 1.100.0 / 1.100.0 |
| rg / python3 | 15.2.0 / 3.14.6 |
| 浏览器 | Chrome for Testing 158.0.8127.18（`chrome-headless-shell`，来自 `~/.cache/ms-playwright`） |
| 工作树 | detached HEAD，`git status --porcelain` 空 |

验前 / 验后锚点（验后含清理 target 之后）：

| 锚点 | 期望 | 验前 | 验后 |
|---|---|---|---|
| HEAD | 3feace0…47d1f9 | 一致 | 一致 |
| HEAD^1 | bc285ad…7f6698 | 一致 | 一致 |
| HEAD^{tree} | 5eb21f8…7e29521 | 一致 | 一致 |
| diff(myers) sha256 | 899b5d2…7173f93 | 一致 | 一致 |
| 变更文件数 | 16 | 16（与你给的清单逐项一致，零越界，无禁令文件） | 16 |
| Author/Committer | noreply 邮箱 | 两者均 `111715843+yayoinoyume@users.noreply.github.com` | 同 |
| `git diff --check` | exit 0 | 0 | 0 |
| `git status --porcelain` | 空 | 空 | 空 |
| `ls-remote` 3 分支 | master 98370ec / feat  bc285ad / task 3feace0 | 一致 | 一致 |

## 门禁 A（前端，exit 0 / 39.2s）

命令正文无尾换行 `wc -c = 310`、`sha256 = 78cbe4e3…f98b7d`（与冻结值一致）。先 `timeout 300 npm ci`：exit 0、12.1s、锁文件 sha256 前后相同 → 再原样执行冻结命令：

```bash
npm run build && npx tsc --noEmit && npx eslint --max-warnings=0 "app/lib/relay*.ts" "app/ui/relay" "app/(app)/relay" && test -f out/relay.html && test -f out/relay/setup.html && test -f out/relay/manage.html && test -f out/relay/settings.html && test -f out/relay/analytics.html && test -f out/relay/logs.html
```

exit=0；6 个 HTML 全部非空：relay.html 37862 / setup 38448 / manage 39923 / settings 38654 / analytics 38655 / logs 38174 字节。输出中唯一命中 "warning" 的是 npm notice 回显的命令名本身（`--max-warnings=0`），0 error / 0 warning。

## 门禁 B（Rust，exit 0 / 442s）

命令正文无尾换行 `wc -c = 437`、`sha256 = 662e3c8e…a3a9685`（一致）；`export PATH="$HOME/.cargo/bin:$PATH"` 后 `timeout 1200` 原样执行，exit=0。逐段 `test result`：

| 目标 | 结果 |
|---|---|
| `biliup-relay` lib | 752 passed / 0 failed（12.76s） |
| biliup-relay `tests/phase1_lifecycle.rs` | 6 passed |
| doc-tests biliup_relay | 0 |
| biliup-cli `tests/relay_foundation.rs` | 5 passed（含 `relay_read_endpoints_answer_412_before_the_wizard_ran`，源内 `UNCONFIGURED_READ_ROUTES` 正是 12 条，逐条断言 412 + `success:false` + `code:"not_configured"` + message 非空，并在写入配置后断言不再 412） |
| `tests/serve_on_listener.rs` | 1 passed |
| `--lib permissions` | 13 passed |
| `--lib access` | 7 passed |

新增未配置态单元测试均 `ok`：`config::tests::a_fresh_store_reports_not_configured_instead_of_a_failure`、`credential_bridge::tests::a_store_without_cookies_reports_not_configured`、`webui::api::tests::real_config_failures_stay_500_while_a_missing_document_is_412`、`webui::api::tests::unconfigured_reads_answer_412_with_the_wizard_code`。尾部 `cargo check --workspace --all-targets` Finished。日志中 7 条 `unreachable call` 警告来自 `crates/biliup-cli/src/server/api/renders.rs`（不在本次 16 文件 diff 内，属预存），门禁只要求 exit 0，不构成 FAIL。

## 门禁 C（专项实测）

**C-1 真实 `biliup` 独立进程 E2E**（`mktemp -d`、临时空闲端口、`BILISTREAM_KEY_FILE=$TMP/relay.key`、cwd=$TMP、`server --bind 127.0.0.1 --port <port>`，未加 `--auth` 即无鉴权等效）：

- 未配置态 12 条 GET：`config / channels / areas / banned-keywords / niconico/default / history/status / history/summary / history/sessions / history/events / history/stats / crop/youtube / ffmpeg-cache/youtube` → **12/12 = HTTP 412**，JSON 均含 `"success":false` 与 `"code":"not_configured"` 且 message 非空，**0 个 500**。
- `GET /v1/relay/status` → **200**，体为 `{"success":false,...,"message":"配置文件不存在，请完成首次设置"}`。
- `POST /v1/relay/setup/save-config`（最小合法配置）→ **200** `{"success":true,...,"message":"配置已保存"}`。
- 已配置态复测上述 12 条 + `/v1/relay/status`（含 `history/{summary,sessions,events,stats}`）→ **13/13 = HTTP 200，0 个 412，0 个 5xx**；服务日志 0 条 ERROR。
- `SIGTERM` → 进程 exit 0、无残留、临时目录已删除。
- 附带探测（非任务书项）：`/v1/relay/setup/check` → 404，实际路由是 `/v1/relay/setup-status`，故 404 属预期，不计偏差。

**C-1b 浏览器（本机有 headless chromium，故做了）**：未配置态与已配置态各加载 `/relay`、`/relay/settings`，共 4 次：

| 状态 / 页面 | console 行 | Uncaught(pageerror) | netlog 5xx | DOM 关键标记 |
|---|---|---|---|---|
| 未配置 /relay | 0 | 0 | 0 | rc=124（常驻 SSE 导致 dump-dom 超时，netlog 已记录 9 条 API） |
| 未配置 /relay/settings | 0 | 0 | 0 | 出现「尚未配置，请完成设置向导」+ Tag:未配置 |
| 已配置 /relay | 0 | 0 | 0 | rc=124（同上），9 条 API，无 5xx |
| 已配置 /relay/settings | 0 | 0 | 0 | 「尚未配置，请完成设置向导」已消失，仅剩字段级「未配置 user_session」 |

「0 console」不是空跑：先做了对照实验（`data:` 页 `console.error` + 抛异常），stderr 能正确输出 `CONSOLE: "probe-error-xyz"` 与 `CONSOLE: "Uncaught Error: probe-pageerror-xyz"`，证明该采集手段有效。

**C-2 Dockerfile Deno v2.9.8**：`/tmp/deno-rel-$$` 按 Dockerfile 同等逻辑（URL/两条 SHA 均从 Dockerfile 原文提取，不手工转写）实测 amd64：下载 OK、zip SHA-256 `e890975b…6c4609` OK、`zipfile.extract('deno')` OK、二进制 SHA-256 `368bca08…1dbda7` OK、`deno --version` = `deno 2.9.8 (stable, release, x86_64-unknown-linux-gnu)`、`deno eval` 通过、删除后 `test ! -e` 通过。额外交叉验证 arm64：真下载 `deno-aarch64-unknown-linux-gnu.zip`，zip SHA `d49596c2…d51905` 与二进制 SHA `b484f780…5c020e8` 均 OK（`ELF 64-bit ARM aarch64`）。静态复核：2 条 URL（x86_64/aarch64）无截断，4 条 SHA 字面值均为 64 位小写十六进制；抽出 deno 段 RUN 块后 `sh -n` exit 0、`bash -n` exit 0。

**C-3 文档**：`docs/content/docs/tutorials/live-relay.md` 的 `+++ … +++` front matter 用 `tomllib` 解析成功，`title="直播转播（Relay）"`、`weight = 140`，正文 4510 字节。`docs/content/docs/guide/CHANGELOG.md` diff：0 行删除 / 3 行新增，插入位置在 `## 未发布`（第 22 行）与 `## 1.2.1`（第 48 行）之间，历史版本条目零改动。

## 卫生核对

| 项 | 验前 | 验后 | delta |
|---|---|---|---|
| `~/.config/bilistream/keys` 文件数 | 55 | 55 | 0 |
| 同上列表 sha256 | `a03b9d4f…5a4021c` | `a03b9d4f…5a4021c` | 一致 |
| `/tmp/bilistream-*` 数量 | 2176 | 2176 | 0 |
| 残留 `biliup server` 进程 | 0 | 0 | 0 |
| 残留 headless chromium | 0 | 0 | 0 |
| `/tmp/relay-unit-store-*` | 545（历史） | 544 | 本次单测新建 `relay-unit-store-1068713`（21:23，gate B 期间）已按名清理 |

## 磁盘清理

`rm -rf target` 前 22G，删除后可用空间 +22316MB；`df -h .`：`/dev/sdc 1007G 62G→40G used，895G→917G avail（7%→5%）`。本次自建临时产物（`/tmp/p401_*`、`/tmp/deno-rel-*`、`/tmp/p401-arm64-*`、`/tmp/p401-chrome-ctl-*`、E2E 临时目录）全部清理，剩余 0。

## 未核边界

1. 未跑 `docker build`（22G 构建产物已按任务书释放），Deno 只按 Dockerfile 同等逻辑在本机实测 + 静态语法复核；容器内 `install -m 0755`、`rm -rf /tmp/deno` 未在真容器执行。
2. 未跑 `zola build` 渲染文档站；只校验 front matter TOML 合法与 CHANGELOG 段位。
3. 浏览器检查基于 `chrome-headless-shell` 的 stderr CONSOLE 行 + netlog，未用 CDP 逐事件订阅；`/relay` 因常驻 SSE 使 `--dump-dom` 超时（rc=124），该页以 netlog（9 条 API、0 个 5xx）+ 服务端 0 ERROR 双证间接覆盖。
4. 已配置态用最小合法配置（`room=1`、无频道）验证读写路径，未覆盖真实 B 站外呼 / 实际开播 / ffmpeg 抓流。
5. 未审代码语义与设计（审查者 `NO_BLOCK` 仅作参考），未审 GPG 签名。
6. `docs/work/P4-01/verdict.jsonl` **未写**：本机仓库主根是 `.../slyafq/bare.git`（bare，无工作树、无 `docs/work`），另一个工作树 `worktrees/35a3aae5…` 属其它会话（分支 `task/phase4/P4-01`），按「不改主工作树」不写入，请编排者按本会话回复归档为 `docs/work/P4-01/verdict.jsonl` 与 `release-r1.md`。

跳过未做：docker build / zola 渲染 / CDP 级事件订阅——前两项成本过高且任务书只要求同等逻辑实测与静态复核；风险是容器内实际 Deno 安装路径与文档站渲染仍未经端到端证实。
