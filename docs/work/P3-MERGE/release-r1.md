VERDICT: PASS

```jsonl
{"task_id":"P3-MERGE","round":"r1","verdict":"PASS","sha":"bc285ad5efcc4663160871277dec4c523d7f6698","base":"2a23793f3ea6d7121e8c6f007addc471f810fa3f","tree":"7b940bd76d850518a185a7e593fdd3ffd9f07d7b","diff_sha256":"7af4a9795d6c7276c757f908ad095b6150997d14867ef066a142c1dfdd42ff83","verify_hash":{"fe":"78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d","be":"662e3c8eca40c520597ed5226cc0c3898527fd8fcc60ab22cb290e93a23a9685"},"fe_cmd_sha256":"78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d","fe_exit":0,"fe_duration_sec":37,"be_cmd_sha256":"662e3c8eca40c520597ed5226cc0c3898527fd8fcc60ab22cb290e93a23a9685","be_exit":0,"be_duration_sec":379,"e2e_pages_matched":"6/6","e2e_configured_5xx":0,"e2e_browser_errors":0,"hygiene_delta":{"keys_new":0,"tmp_bilistream_delta":0,"residual_processes":0},"disk_cleaned":true,"unverified_boundaries":["浏览器仅核 console error/pageerror/5xx 与文本渲染，未核视觉与交互细节","setup-status 仍 needs_setup=true（缺 cookies.json），未核 B 站扫码登录链","未配置态 /v1/relay/config、/v1/relay/channels 各 1 条 500（任务书声明为上游既有行为，仅记录）","未逐条归因 7 条 rustc unreachable_code 警告（exit=0 已满足冻结标准）","SSE 仅核握手 200 与 content-type，未核事件内容","未核真实推流/录制链路（需真实平台与网络）","npm ci 时 4 个包 install script 被 allowScripts 拦截（与 P3-04 相同），构建仍通过","仅核 git 邮箱，未核 GPG 签名"],"environment":"WSL2 Linux 6.18.58.1-microsoft-standard-WSL2; node v26.13.1; npm 12.2.2; cargo/rustc 1.100.0; git 2.53.0; Chrome for Testing 155.0.8059.79 (headless, 临时 profile); worktree /home/<user>/.lody/repos/github---yayoinoyume---biliup/worktrees/<SESSION_ID>（本地分支 verify-p3-merge-r1，detached HEAD）；验前验后 git status --porcelain 均为空","command":"npm run build && npx tsc --noEmit && npx eslint --max-warnings=0 \"app/lib/relay*.ts\" \"app/ui/relay\" \"app/(app)/relay\" && test -f out/relay.html && test -f out/relay/setup.html && test -f out/relay/manage.html && test -f out/relay/settings.html && test -f out/relay/analytics.html && test -f out/relay/logs.html  &&  cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo test --locked -p biliup-cli --lib access && cargo check --locked --workspace --all-targets && test \"$(rg -c '^name = \"libsqlite3-sys\"$' Cargo.lock)\" = \"1\" && ! rg -q '^name = \"(native-tls|openssl-sys)\"$' Cargo.lock","output":"/tmp/p3merge-audit/fe.log, /tmp/p3merge-audit/be.log, /tmp/p3merge-audit/build.log, /tmp/p3merge-audit/probe_unconfigured.json, /tmp/p3merge-audit/probe_configured.json, /tmp/p3merge-audit/server.log","expected_matched":true,"at":"2026-11-25T11:17:41.000Z"}
```

结论：`bc285ad5efcc4663160871277dec4c523d7f6698` 上三门前禁全过（exit=0 且输出符合预期），PASS 绑定该提交与上述双哈希。

---

## 一、锚点核验（验前 / 验后各一次，全部一致）

| 锚点 | 期望 | 验前 | 验后 |
|---|---|---|---|
| HEAD | `bc285ad5…98` | ✅ | ✅ |
| HEAD^1 | `00353bf2…ee` | ✅ | ✅ |
| HEAD^2 | `261b359c…9f` | ✅ | ✅ |
| `HEAD^{tree}` | `7b940bd7…7b` | ✅ | ✅ |
| `diff 2a23793..bc285ad`（myers）sha256 | `7af4a979…83` | ✅ | ✅ |
| 变更规模 | 73 文件 | ✅ 73 | ✅ 73 |
| Cargo.toml/lock、package.json/lock 是否在变更内 | 不在 | ✅ 无 | ✅ 无 |
| 16 提交 Author/Committer 邮箱 | 全 `111715843+yayoinoyume@users.noreply.github.com` | ✅ 16/16 | ✅ 16/16 |
| `git diff --check` | exit=0 | ✅ 0 | ✅ 0 |
| `git status --porcelain` | 空 | ✅ 空 | ✅ 空 |
| 8 远端分支 ls-remote | 与任务书精确一致 | ✅ 全一致 | ✅ 全一致 |

工作区：先 `git branch -m session/cd87df64 verify-p3-merge-r1`，再 `git fetch origin` 8 分支 + `git checkout --detach bc285ad`。全程未改任何代码。

## 二、门禁 A：前端合体构建（310B，`78cbe4e3…`）

原样命令（310 字节，sha256 `78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d`，外层 `timeout 300`）：

```bash
npm run build && npx tsc --noEmit && npx eslint --max-warnings=0 "app/lib/relay*.ts" "app/ui/relay" "app/(app)/relay" && test -f out/relay.html && test -f out/relay/setup.html && test -f out/relay/manage.html && test -f out/relay/settings.html && test -f out/relay/analytics.html && test -f out/relay/logs.html
```

- 前置：无 `node_modules` → `timeout 300 npm ci`，exit=0、11s，`package-lock.json` sha256 前后一致（`65c49b27…03`）；4 个包 install script 被 allowScripts 拦截（@parcel/watcher、esbuild、lfa-ponyfill、unrs-resolver），构建不受影响。
- 结果：**exit=0，耗时 37s**；日志 `grep -ic error` = 0、`grep -ic warn(ing)` = 0；`✓ Compiled successfully in 5.8s`。
- 6 个 HTML 均非空：relay.html 37862B、setup 38448B、manage 39923B、settings 38654B、analytics 38655B、logs 38174B。

## 三、门禁 B：Rust 后端（437B，`662e3c8e…`）

原样命令（437 字节，sha256 `662e3c8eca40c520597ed5226cc0c3898527fd8fcc60ab22cb290e93a23a9685`，外层 `timeout 1200`）：

```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo test --locked -p biliup-cli --lib access && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```

- 结果：**exit=0，耗时 379s**（冷编译）。
- `test result: ok` 共 7 组：748 / 6 / 0(doc) / 4 / 1 / 13 / 7，**0 failed、0 ignored-error、无 panic**。
- `cargo check --workspace --all-targets` 通过；`libsqlite3-sys` 仅 1 条；`native-tls`/`openssl-sys` 均不存在。
- 观察（不构成门禁失败）：rustc 报 `biliup-cli` 7 条 `unreachable_code` 警告（clips.rs、editor.rs 等），属既有代码；`danmaku` manifest 1 条 unused_dependencies 警告。
- `timeout 300 cargo build --locked -p biliup-cli --bin biliup`：exit=0，产出 `target/debug/biliup`（1,271,825,336 B），`biliup-cli 1.3.5`。

## 四、门禁 C：真实嵌入式联调（隔离 HOME，无污染）

启动（独立 cwd、隔离 `HOME`/`XDG_CONFIG_HOME`/`XDG_DATA_HOME`/`BILISTREAM_KEY_FILE`、随机端口 38101）：
`target/debug/biliup server --bind 127.0.0.1 --port 38101 --relay-listen off --relay-url http://127.0.0.1:38101/relay`

1. **6 个页面路由**：`/relay`、`/relay/setup`、`/relay/manage`、`/relay/settings`、`/relay/analytics`、`/relay/logs` 全部 **HTTP 200、content-type: text/html**，响应体 sha256 与 `out/*.html` **逐一完全相同（6/6）**。
2. **SSE** `/v1/relay/events`：HTTP 200、`content-type: text/event-stream`、`transfer-encoding: chunked`（curl 超时退出属正常保活）。
3. **未配置态浏览器**（本机 Chrome for Testing 155 headless，临时 user-data-dir，未安装任何软件）：打开 `/relay`，正常渲染首次配置引导（“首次配置还没有完成 缺少：config.json、cookies.json… 打开首次配置向导”），`location.pathname` 仍为 `/relay`；**0 console error、0 pageerror**；观察到 2 条 500（`/v1/relay/config`、`/v1/relay/channels`），按任务书属上游既有行为，仅记录。
4. **写最小配置** `POST /v1/relay/setup/save-config` → **HTTP 200**，`{"success":true,"data":null,"message":"配置已保存"}`。
5. **已配置态只读 GET（实测 12 条，含任务书 10 条）**：health / version / status / config / channels / areas / logs / setup-status / history/status / history/stats / network-status / deps/status —— **全部 200、全部有效 JSON、0 个 500**。
6. **已配置态浏览器 6 页**：全部正常渲染真实 UI 文案；**console error 0、pageerror 0、5xx 0**。
7. **优雅停止**：`SIGTERM` 后 2 秒退出，日志含 `Cleanup complete` / `exit download manager` / `Deletion task cancelled on shutdown` / `RoomsHandle killed`；无残留 `biliup` 进程；`$TMP_E2E`（17M）与临时脚本已删除。

## 五、卫生硬门禁（delta 严格 == 0）

| 项 | 验前 | 验后 | delta |
|---|---|---|---|
| `~/.config/bilistream/keys` 文件数 | 55 | 55 | **0** |
| 同上列表 sha256 | `a03b9d4f…1c` | `a03b9d4f…1c` | 一致 |
| `/tmp/bilistream-*` 数量 | 2176 | 2176 | **0** |
| `/tmp/p3-merge-rel-*` | 0 | 0（已删） | 0 |
| biliup 服务进程 | 0 | 0 | 0 |
| 新增 chrome 进程 | — | 0（基线 13，验后无新增；临时实例已杀） | 0 |

## 六、验后清理

`rm -rf target`：释放 **22G**（`du -sh target` = 22G）。`df -h .`：`62G used → 40G used`，`/dev/sdc 1007G 40G 917G 5%`；清理后 `git status --porcelain` 仍为空。`node_modules`(869M)/`out`(19M) 按任务书要求保留。

## 七、归档

- verdict 单行 JSONL 已写入主项目根：`/home/<user>/.lody/repos/github---yayoinoyume---biliup/docs/work/P3-MERGE/verdict.jsonl`（1 行，JSON 校验通过；主项目根原本没有该目录，已新建）。编排者直接归档 `release-r1.md` 即可，**请勿重复追加 verdict 行**。
- 证据留存：`/tmp/p3merge-audit/`（fe.log、be.log、build.log、server.log、probe_*.json、pages/、gets/、sse_headers.txt）。

---

跳过项：未核前端视觉/交互细节、B 站扫码登录链、真实推流链路；2 条未配置态 500 与 7 条 rustc 警告仅如实记录未归因。风险：`out/` 与 `node_modules/` 仍留在 worktree（按任务书只清 target），若需彻底瘦身需另行处理。
