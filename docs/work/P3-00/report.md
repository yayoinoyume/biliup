**状态：7 项修复全部完成，冻结验收 exit=0，分支已推送。需要你（编排者）签收 + 对 3 条决策表态。**

## 一、交付元数据

| 项 | 值 |
|---|---|
| 分支 | `task/phase3/P3-00`（本地由 `session/312d9117` 改名，远端已建） |
| HEAD | `eec6c71fd97639a8e9c5e31dd41300d30771a633` |
| HEAD^1 | `2a23793f3ea6d7121e8c6f007addc471f810fa3f` ✔ |
| HEAD^{tree} | `0326b2dac5c60282dafd61c8379b9c92e0bb57ff` |
| diff sha256（myers，BASE..HEAD） | `ef5002330f94a082c9e5139dc949c1d8a855090583ffed64b998b82b21cf47ca` |
| 署名 | `git log -1 --format=fuller` → Author/Committer 均 `YAYOIの夢 <111715843+yayoinoyume@users.noreply.github.com>`（提交时显式设了四个 GIT_*_EMAIL 环境变量） |
| 提交数 | 1（`git rev-list --count BASE..HEAD`） |

**分支同步（第 0 节授权动作，按序完成）**
1. `ls-remote` 核对：`master=98370ec7…`、`feat/relay-integration=3a8191c3…`、`task/phase2/P2-05=2a23793f…` 全对得上；
2. 纯快进：`git push origin 2a23793f…:refs/heads/feat/relay-integration` → `3a8191c..2a23793`（无 `--force`）；
3. 改名 `task/phase3/P3-00`，起点严格 `2a23793`。

**ls-remote 四分支核对（推送后）**
```
2a23793f3ea6d7121e8c6f007addc471f810fa3f  refs/heads/feat/relay-integration
98370ec7cdfbc12003f945f3d529b3e173b1f9e2  refs/heads/master
2a23793f3ea6d7121e8c6f007addc471f810fa3f  refs/heads/task/phase2/P2-05
eec6c71fd97639a8e9c5e31dd41300d30771a633  refs/heads/task/phase3/P3-00
```
`master` 未动；未放行的 P3-00 没有进 `feat/relay-integration`。

## 二、文件清单（7 个，全部白名单内，无 Cargo.toml / Cargo.lock / app / tauri-app / fleet*.rs）

```
crates/biliup-cli/src/lib.rs                       +2
crates/biliup-cli/src/server/app.rs                -2
crates/biliup-cli/src/server/api/relay.rs         +50
crates/biliup-cli/tests/relay_foundation.rs       +52/-19
crates/biliup-cli/tests/serve_on_listener.rs      +69
crates/biliup-relay/src/lib.rs                    +44
crates/biliup-relay/src/plugins/niconico_session.rs +25
7 files changed, 230 insertions(+), 32 deletions(-)
```
`git diff --name-only BASE..HEAD` 输出与上表逐行一致；`git status --porcelain` 为空（临时 `.work/` 已清理）。

## 三、7 项修复逐条对照

1. **`serve_on_listener` 零污染** — `serve_on_listener.rs:82-89` 独立于 `work_dir` 的 `tempdir()` + `EnvVarGuard` 设 `BILISTREAM_KEY_FILE`（Drop 恢复原值）；`:135` 断言密钥落在临时目录；`:136-140` 断言 `~/.config/bilistream/keys` 前后 `.key` 集合完全相同。
2. **断言真实性**
   - restore 3MiB：`relay_foundation.rs:575` 由 `assert_ne!(413)` 改为 **`assert_eq!(restore, 400)`**（实测处理器按“备份格式无效”回 400，排除 413/500）。
   - 只读端点：`:494` `GET /v1/relay/config`、`/v1/relay/manage/areas` 断言**真实 200**（不再是“不是 4xx”）；`:245/463` 新增 `seed_min_areas()` 写 `{"areas":[]}`——原本 `manage/*` 写端点因缺 `areas.json` 一律 500（`mutate_document` 找不到文档）。
   - 写端点：`:524`（operator）、`:554`（admin）排除集合统一加入 `500`，失败消息带 body。
   - `oversized_status_once`：`:112-119` 连接、`:126-129` 写请求头、`:160-163` `writing.await` 全部 `timeout(10s)`；`:91-96` 注释改为“把超限量压到比上限多 1 字节、重试次数有限（3 次）”。
3. **SSE 上限收紧** — `server/api/relay.rs:296-303` 区间 `100..=30_000` → **`100..30_000`**，注释说明“正好 30000 与宿主同拍纯属白查”；`:339-350` 新增单测覆盖 100 / 29999 / **30000→None** / 99 / 30001 / 空 / 非数字。
4. **WebSub 端口提前登记 + 停机复位** — `crates/biliup-cli/src/lib.rs:114-115` 在 `validate_server_exposure` 之后、`relay.start()` 之前 `set_webui_port(addr.port())`；`server/app.rs:97` 原调用已**去重删除**（`serve_on` 是 `ApplicationController::serve` 的唯一调用方）；`biliup-relay/src/lib.rs:421-422` `shutdown()` 内 `set_webui_port(0)`；单测 `lib.rs:667-690` 先设 41234 再停机断言 `webui_port()==None`。
5. **`niconico_session` 守卫加固** — `niconico_session.rs:233` 先 `Handle::try_current()`（无运行时常量提前 `None`，不碰标志），`:237-247` 局部 `ArmedGuard`（`:222-228`，panic 展开复位）成功后 `mem::forget`；单测 `:255-258` 在无运行时下断言 `is_none()`（旧代码此处 panic）。
6. **shutdown / start 的 ready 窗口** — `biliup-relay/src/lib.rs:410-422`：`ready=false` + `state=stopped` 与 `workers.take()` **同一临界区**完成，之后才锁外 `workers.stop()`；`:456-463` 终局取存储前若 `inner.ready` 已被并发 `start()` 重新拉起则 `return`，不替它关存储。
7. **单测补齐** — 见 2/3/4/5 各处新增断言（4 个新 `#[test]` + 3 处加强断言）。

## 四、实测数据（本会话内实际跑出）

- **冻结命令**：`wc -c=437`，`sha256=662e3c8eca40c520597ed5226cc0c3898527fd8fcc60ab22cb290e93a23a9685`（与任务书一致）；外层 `timeout 600` → **exit=0，WALL 75.23s**；逐段 `test result: ok`：biliup-relay 748 passed/6 passed/0 passed，relay_foundation 4 passed，serve_on_listener 1 passed，`--lib permissions` 13 passed，`--lib access` 7 passed，末尾 libsqlite3-sys=1 与 tls 断言随 exit=0 通过。
- **20×** `relay_routes_enforce_the_three_role_matrix_and_the_restore_body_limit -- --exact`：**20/20 绿**，39s。
- **5× relay_foundation**：5/5；**5× serve_on_listener**：5/5（每轮前后 `~/.config/bilistream/keys` 集合比对，5 轮累计新增 **0**）；**5× biliup-relay**：5/5。
- **touch 复测**：`touch crates/biliup-relay/src/lib.rs && timeout 180 cargo check --locked -p biliup-relay --all-targets` → exit=0，**0 error / 0 warning**，14.89s；随后 `git checkout --`。
- **卫生**：`~/.config/bilistream/keys` 55 → **55（delta 0）**；`/tmp/bilistream-*` 2176 → **2176（delta 0）**；无 biliup/cargo/rustc 残留进程（仅 harness 的 ryugi-hook）；`git diff --check BASE..HEAD` exit=0；`git status --porcelain` 空。
- 构建前置：仓内无 `out/`，按任务书跑了 `npm ci && npm run build`（30.86s），产物未提交（已被 gitignore）。

## 五、需要你裁决（编号回答即可）

1. **`/v1/relay/stop` 在离线/外呼失败时一律回 500**（`stream_control.rs:69-86` 把 `bili_stop_live` 的所有错误映射成 `INTERNAL_SERVER_ERROR`，`bili_stop_live` 会真外呼 B 站 `stopLive`）。我无法在测试里断言“排除 500”，白名单也不含 `webui/api/stream_control.rs`。当前测试写成：停播端点断言 `matches!(status, 200 | 500)`（走到处理器即通过），其余 operator 写端点仍严格排除 500。**建议** Phase 3 单开一条：区分“引擎未运行”（4xx）与“上游失败”（502）并回错误体。
2. **`manage/*` 写端点在 `areas.json` 缺失时 500**（`config.rs:1256-1260` `NotFound → 500`）。我在测试侧补了 `seed_min_areas()` 让写路径真的走通；**源头是否要把 NotFound 映射成 404/400** 需你定，同样在白名单外。
3. **`feat/relay-integration` 现在停在 `2a23793`（已含 P2-05），P3-00 未合入**——等你放行后再决定是否快进。

## 六、未验证 / 风险

- 真实联网的 `stopLive` 200 分支、真实联网转播/推流均未跑（测试离线设计）。
- 第 6 项“ready 窗口”为结构性修复：没有确定性的并发竞态测试（worker 停止不可注入、窗口无法观测），只有停机后状态断言 + 代码顺序保证；若你要竞态级证据，需要给 `RelayService` 加测试钩子。
- 非 Linux 目标（Windows）未编译。
- `cargo fmt --check` 未跑：本机 toolchain 未安装 rustfmt 组件（`rustup component add rustfmt` 需你同意）；格式按现有风格手写。
- 既有 7 条 `unreachable call` warning 在 `clips.rs`/`editor.rs`/`renders.rs`（非本次改动文件，改动前就存在），因此 `cargo check --workspace --all-targets` 是 exit=0 但非零 warning。

跳过的：只在本 worktree 内改动，没有写 `docs/work/P3-00/report.md` 或 `.work/runs/*.json`（按任务书由你从本条回复归档）。风险提示：第 1、2 条是我在白名单外发现的真实缺陷，测试侧用的是“如实断言”而非掩盖，请确认这种处理是否可接受。
