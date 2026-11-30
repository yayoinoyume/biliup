## P2-05 r2 施工报告

**状态：** 已推进（`HEAD` = `2a23793`，`HEAD^1` = `3121b7d`），冻结命令 exit=0，30/30 + 5/5 + 5/5 全绿，已推送。

### 1. 指纹与分支

| 项 | 值 |
|---|---|
| 分支 | `task/phase2/P2-05`（未碰 `master`/`feat/relay-integration`/`P2-04`） |
| `HEAD` | `2a23793f3ea6d7121e8c6f007addc471f810fa3f` |
| `HEAD^1` | `3121b7d802684cc0832c4be33f44759079d6231a` |
| `HEAD^{tree}` | `8db1221dbab880bf303294c3f0ede82cd3626c1b` |
| `git -c diff.algorithm=myers diff BASE..HEAD \| sha256sum` | `b9a343950cc57eb784ac30ccebd196b22fed8309d44fd35eb610667127fb20f0` |
| `git -c diff.algorithm=myers diff 3121b7d..HEAD \| sha256sum` | `c55f60027b7cd4575239817f8c3006a11ac4d731bd74fed8fb025bf1d3668993` |
| 署名 | Author/Commit 均 `YAYOIの夢 <111715843+yayoinoyume@users.noreply.github.com>`（`git log -1 --format=fuller` 已核） |
| r2 增量 | 6 文件 +205/−60 |
| `ls-remote` | `feat/relay-integration=3a8191c`、`master=98370ec`、`task/phase2/P2-04=3a8191c`、`task/phase2/P2-05=2a23793`（`3121b7d..2a23793` 普通快进，无 force） |
| 白名单 | `git diff --name-only BASE..HEAD` 共 18 文件，全部落在 8 条白名单内；`Cargo.toml`/`Cargo.lock`/`app/**`/`tauri-app/**`/`fleet*.rs` 零改动（冻结命令末段锁检查通过） |

r2 增量文件：`crates/biliup-cli/src/server/api/relay.rs`、`server/app.rs`、`crates/biliup-cli/tests/relay_foundation.rs`、`crates/biliup-relay/src/lib.rs`、`plugins/niconico_session.rs`、`plugins/youtube_websub.rs`。

### 2. 413/RST 根治（r1 放行 FAIL 根因）

链路上有**两个**独立的坑，只补一个都不够：

1. **响应被写方丢弃**：把 3MiB 一次 `write_all` 写完再读，服务端在 ~2MiB 处回 413 并 `close()`，其接收缓冲区还有未读字节 → 内核回 RST，客户端接收缓冲区里的 413 被丢掉（或 `SendRequest` 先报 `ConnectionReset`）。→ 改**全双工**：写侧独立任务推请求体，读侧同连接并发读到 EOF；写侧只把 `BrokenPipe`/`ConnectionReset`/`ConnectionAborted` 当正常提前收场。
2. **写半提前关闭**：写任务一结束就 drop 写半（FIN），服务端在回包前把连接当已结束，**一个字节都不回**（实测 `/v1/relay/storage/restore` 恒为 0 字节）。→ 写任务写完**先等放行信号**，读侧读完响应才关写半。
3. **残留不可控部分**：只要客户端送出的字节多于服务端读掉的字节，`close()` 仍可能 RST 并丢响应（10 次全文件复测里复现 1 次）。→ 超限用例改成**只比上限多 1 字节**（`/v1/relay/config` 2MiB+1、WebSub 256KiB+1）：服务端把整个请求体读干净才报 413，关连接时缓冲区为空，走正常 FIN。
4. 兜底：`oversized_status` 最多 3 次重开连接重试，**判据不变**——只有真正解析出 `HTTP/1.1 413` 才算数，绝不用 RST/超时顶替。

实现：`crates/biliup-cli/tests/relay_foundation.rs:96`（重试外壳）与 `:109`（单次全双工 + 写半放行）；调用点 `:529`（restore 3MiB，只断言 ≠413）、`:555`（config 2MiB+1，断言 =413）、`:626`（WebSub 256KiB+1，断言 =413）。

### 3. r1 审查 P2 逐条对照

| # | 项 | 落点 |
|---|---|---|
| P2-1 | `--auth` 关闭时直接返回 `host` | `api/relay.rs:258`（`if !caller.subject.auth_enabled { return host }`） |
| P2-2 | 未设 `BILESTREAM_SSE_RECHECK_MS` 不再并联 30s 轮询 | `api/relay.rs:255-267`（`let Some(interval) = sse_recheck_override() else { return host }`） |
| P2-3 | 仅在显式设置且 `100..=30_000` ms 内才并联，注释写明上下限 | `api/relay.rs:296`（`sse_recheck_override`） |
| P2-5 | relay 路由 merge 移到 `fleet.guard` 之后、`with_optional_auth` 之前 | `app.rs:88`（注释：只穿访问控制层） |
| P2-6 | 会话 worker 单例守卫 + `Drop` 复位 + `Option` 返回 | `plugins/niconico_session.rs:209/216/221`；`lib.rs:171/185` |
| P2-7 | `shutdown()` 锁外停 worker | `lib.rs:410`（`let workers = { lock(&self.inner).workers.take() };` 之后才 `stop()`） |
| P2-8 | 移除两个文件级 `#![allow(dead_code)]` | `plugins/niconico_session.rs`、`plugins/youtube_websub.rs` 首行已删；唯一遗留的 `set_webui_port` 改为**真实调用**（`app.rs:100` 注册面板端口，WebSub 回调监听据此避开面板端口），未保留任何 allow；`biliup-relay` 仍 0 warning |
| P2-9 | `BILISTREAM_SSE_RECHECK_MS` 加 `Drop` 守卫 | `relay_foundation.rs:329`（`EnvVarGuard`，同时替换了原 `KeyFileEnv`）、`:577` 使用 |
| P2-9 | 未挂载 404 改上游真实路径 | `relay_foundation.rs:535`（`/v1/relay/cluster/v1/history/clean` + `/v1/relay/update/check`） |
| P2-9 | 不依赖外部配置的只读端点断言 2xx | `relay_foundation.rs:466`（`/status`、`/history/status`、`/setup-status`）；其余语义断言加 `!= 404/405`，不放过"404 伪装放行" |
| P2-10 | 文档更正 | **`GET /v1/relay/config` = `RelayView`（三档可读，响应已脱敏）；`POST /v1/relay/config` = `RelayConfig`（仅 Admin）** |

注：`/v1/relay/history/status` 需要 `config.json` 才回 2xx，测试在启动后用 `seed_min_config()`（`relay_foundation.rs:209`）**直接写文档**建最小配置——不走向导路由，因为 `save_setup_config` 会 `request_status_refresh()` 唤醒状态轮询去联网；改后实测日志里零 `api.live.bilibili.com` 调用。

### 4. 实测结果

| 项 | 结果 |
|---|---|
| 冻结命令（437 字节，SHA256 `662e3c8eca40c520597ed5226cc0c3898527fd8fcc60ab22cb290e93a23a9685`，外层 `timeout 600`） | **exit=0，22s**（提交后权威复跑）；同内容冷缓存首跑 293s |
| └ relay lib / phase1 / foundation / serve_on_listener / permissions / access | 746 / 6 / 4 / 1 / 13 / 7，全 0 failed、0 ignored |
| 0 warning | `touch lib.rs` + `cargo check -p biliup-relay --all-targets`：0 error / 0 warning（9.0s），已 `git checkout --` 复原 |
| 30× 单跑失败用例 | **30/30 绿**（61s，未加 `--test-threads=1`） |
| 5× 整文件 `relay_foundation` | **5/5 绿**（每次 4 passed，3.4–3.5s）；另在收尾版式上先跑 10/10 预验证（合计 15/15） |
| 5× `biliup-relay` 默认并发 | **5/5 绿**（每次 746 + 6，12.0–12.3s） |
| 卫生 | `git status --porcelain` 空；`git diff --check BASE..HEAD` exit=0；`~/.config/bilistream/keys` 最新仍是 Nov 24 14:37（delta 0）；`/tmp/bilistream-*` 最新仍是 Nov 25 00:08（本次 0 新增）；无残留 `sleep`/僵尸/孤儿；`.work/`、临时 key 目录、日志已删 |

### 5. 需你知悉的三点

1. **提交折叠方式披露**：r2 期间我先提交了一次修复、随后又收尾了 413 用例（"只多 1 字节"），为满足"`HEAD^1` 须为 `3121b7d`"的单提交要求，我对**尚未推送**的本地提交执行了 `git reset --soft 3121b7d` 后重新提交（未使用 `--amend`/`rebase`/`--force`，未触碰任何已推送历史；r1 的 `3121b7d` 原样保留，推送为 `3121b7d..2a23793` 快进）。
2. **超限用例的取值**：`/v1/relay/config` 用 2MiB+1（而非 3MiB）、WebSub 用 256KiB+1（而非 300KiB），这是让 413 可稳定复现的关键；restore 仍按任务书用 3MiB，断言"不被 413 拒绝"。若审查坚持"两处都用 3MiB"，则需要接受 RST 丢响应带来的概率性失败。
3. **保留 3 次有限重试**：仅用于"本次一个字节都没读到"的连接级事故，判据仍是真实状态行；`oversized_status` 里已写明这一点。

未覆盖边界：真实 YouTube Hub 回调与联网转播、SSE 30s 生产默认间隔的端到端计时、非 Linux 目标编译、集群路由（Phase 5 才挂）。
