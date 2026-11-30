VERDICT: NO_BLOCK

# P3-00 r1 只读审查（commit `eec6c71f`）

## 0. 双锚点核验（审前 / 审后各一次，结果完全一致）

| 项 | 期望 | 审前 | 审后 |
|---|---|---|---|
| `HEAD` | `eec6c71fd97639a8e9c5e31dd41300d30771a633` | ✅ | ✅ |
| `HEAD^1` | `2a23793f3ea6d7121e8c6f007addc471f810fa3f` | ✅ | ✅ |
| `HEAD^{tree}` | `0326b2dac5c60282dafd61c8379b9c92e0bb57ff` | ✅ | ✅ |
| myers diff sha256 | `ef5002330f94a082c9e5139dc949c1d8a855090583ffed64b998b82b21cf47ca` | ✅ | ✅ |
| `git status --porcelain` | 空 | ✅ 空 | ✅ 空 |
| `git diff --check` | exit 0 | ✅ 0 | ✅ 0 |

- 单提交：`git rev-list --parents -n1` 只有一对父子（父数=1），父= P2-05 锚点。
- 署名：Author/Committer 均为 `YAYOIの夢 <111715843+yayoinoyume@users.noreply.github.com>`。
- 远端：`master=98370ec`、`feat/relay-integration=2a23793`、`task/phase2/P2-05=2a23793`、`task/phase3/P3-00=eec6c71`，全部一致。
- 白名单：diff 只有 7 个文件；`Cargo.toml` / `Cargo.lock` / `app/**` / `tauri-app/**` / `fleet*.rs` 命中数为 0。
- 无漂移，本轮审查有效。分支已按系统要求从 `session/41f603c8` 改名为 `review/P3-00-r1`，`checkout --detach` 到目标 SHA，全程未写任何文件，未跑编译/验收。

> 说明：本会话没有收到建造者的 verify 原始日志文本，只收到 SHA 与任务书。代码侧 SHA/diff 已对齐；“日志与同一 SHA 绑定”这一条我无法核对，见文末复核提示（不据此判 BLOCK）。

## 1. 七项逐条实证（规格轴）

1. **密钥隔离** ✅ `crates/biliup-cli/tests/serve_on_listener.rs:86-89` 用独立 `tempdir` + `BILISTREAM_KEY_FILE`（守卫 `:11-30`，`Drop` 在 unwind 时还原）；键路径确由环境变量决定：`crates/biliup-relay/src/storage/paths.rs:12-14`（优先读 env）→ `storage/mod.rs:709-715`；生产侧 `crates/biliup-cli/src/lib.rs:201-208` 传 `key_file: None`，所以这正是真实路径。`:135` 断言密钥真落盘，`:136-141` 断言 HOME 目录零新增。`$HOME/.config/bilistream/keys` 不存在时 `read_dir(...).into_iter().flatten().flatten()`（`:56-62`）不 panic ✅。
2. **relay_foundation 断言/超时** ✅ restore 断言改为 `400`（`relay_foundation.rs:566-575`），因果链真实：路由 48MiB 限制 `crates/biliup-cli/src/server/api/relay.rs:162-165` → 处理器 `webui/api/…storage…:176-196` → `crypto.rs:94-100`（长度/魔数不符 → `invalid()` = `InvalidData`）→ `storage_response` 映射 400。不是 413/500，证明请求进了处理器。connect/写头/`writing` 三处 10s 超时齐备（`:110-121`、`:123-126`、`:162`）。`seed_min_areas` 见 P2-1/P2-2。
3. **SSE 开区间** ✅ `server/api/relay.rs:303` `(100..30_000)`；单测覆盖 `99/100/29999/30000/30001/""/slow`（`:339-348`），与任务书一致，`30000` 及宿主同拍被忽略。
4. **WebSub 端口登记** ✅ 登记前移到 `lib.rs:113-115`，早于 `relay.start()`（`:201-208`）；`app.rs` 去重后只剩日志用 `addr`（`:98-99`），未留未用变量；`shutdown()` 复位 `biliup-relay/src/lib.rs:421-422`，单测 `:664-686`。`:0` 场景取 `local_addr()`（`entry.rs:305-318`），是真实端口 ✅。其他入口排查：生产侧 `ServiceRegister::new` 只有 `crates/biliup-cli/src/lib.rs:186`；tauri → `entry::serve` → `serve_on`（`tauri-app/src-tauri/src/lib.rs:198`），无漏登记入口。
5. **niconico 守卫** ✅ `Handle::try_current()` 先于置位（`niconico_session.rs:233`），`ArmedGuard`（`:220-228`）在 panic 时回滚，正常路径 `mem::forget`（`:247`），`SessionWorker::drop` 复位（`:215-221`）；锁死路径在结构上被堵住。测试强度问题见 P2-3。
6. **`shutdown()`/`start()` ready 窗口** ✅ `ready=false`/`state=stopped`/`workers.take()` 同一临界区（`lib.rs:412-417`），`workers.stop()` 在锁外（`:418-420`），终局 `if inner.ready { return; }` 在取 storage 的同一锁内（`:456-462`），无锁序反转（`set_webui_port` 是原子量，`storage::shutdown` 在锁外）。残余窗口见 P2-4。
7. **风格/风险** ✅ diff 内无 `dbg!`/`println!`/`todo!`，新增 `#[allow(...)]` = 0；`/v1/relay/stop` 的 `200|500` 与代码一致（`webui/api/stream_control.rs:69-76` 外呼失败即 500），诚实。

## 2. 两轴结论

**规格轴**：7 项全部落地，文件范围严格在白名单内，无做偏、无越界实现。做少的地方集中在第 2 项内部（见 P2-1/P2-2），属测试有效性，不是产品缺口。

**标准轴**：错误处理、边界、安全（密钥落盘与 HOME 零污染）、性能（无新增热路径）均无缺陷。并发上有一个不可达但真实的残余窗口（P2-4）。打假 3 问：①没有用常量顶替真实端口/数据（用的是 `local_addr()`）；②密钥是真落盘（`:135` 断言文件存在）；③两条“已测”声明不在核心路径上（P2-1/P2-2）。

## 3. 问题清单

**P0 = 0，P1 = 0。** 以下 P2 不阻塞交付。

**P2-1｜`/v1/relay/manage/areas` 的“只读 200”是空断言**
- `relay_foundation.rs:491-495` 对 config 与 manage/areas 一律断言 `status==200`；但 `crates/biliup-relay/src/webui/api/manage.rs:167-179` 的 `get_areas_manage()` 返回 `Json<ApiResponse<AreasData>>`，读失败（`storage/mod.rs:818-822` NotFound）也照样是 HTTP 200 + `success:false`。所以 `seed_min_areas()`（`:243-248`，调用点 `:463`）对这条断言没有任何影响，注释“seed 之后这两个端点有东西可读”只对 `/config` 成立（`webui/api/config.rs:20-23` 缺文档才 500）。
- 最小修法：在该循环里对 manage/areas 追加正文断言，例如 `assert!(reply.body.contains("\"success\":true"))`，或直接删掉 `seed_min_areas()` 并改注释。

**P2-2｜“`manage/*` 缺 areas.json 返回 500”与代码不符，“写入路径真的可写”未成立**
- GET 恒 200（`manage.rs:167-179`）；写路径缺文档是 `NotFound → managed_json_error`（`config.rs:1256-1262` → `manage.rs:217-226` → `:99-105`），仍是 200 + `success:false`。没有 500。
- 管理端写矩阵发的是 `"{}"`（`relay_foundation.rs:546`），`Json<AddAreaRequest>`（`manage.rs:183`）在提取器阶段就 422，压根不进 `mutate_managed_document`，所以 `:243-244` 注释“写入路径才是真的可写”不成立。
- 最小修法：改注释与披露口径；若要真验写入，给一条合法 body（`{"id":1,"name":"a","title_keywords":[],"aliases":[]}`）并断言 `success:true`。

**P2-3｜niconico“无 runtime”单测可能空过**
- `niconico_session.rs:252-258` 只断言 `is_none()`。同二进制里 `crates/biliup-relay/src/lib.rs:650-662` 会拉起 worker 并短暂置位单例，若并发命中，函数因 `swap` 已为 true 而返回 `None`，根本没走新加的 `try_current` 分支。不会误报失败，但可能证明不了修复。
- 最小修法：测试开头加 `assert!(!SESSION_WORKER_STARTED.load(Ordering::SeqCst))`（同模块可访问），或与 worker 生命周期测试共用一把串行锁。

**P2-4｜`start()`/`shutdown()` 仍有残余竞态窗口（当前不可达）**
- `start()` 在 `lib.rs:235-237` 通过 ready 检查后进入 `storage::init`/`history::start`；若此时 `shutdown()` 跑完 `storage::shutdown()`（`storage/mod.rs:790-794`），`start()` 随后在 `lib.rs:250-255` 置 `ready=true` 并挂上一个已被注销的 store 克隆 → 健康快照 `storage_ready=true` 而 `global()` 报“尚未初始化”。
- 触发路径：`RelayService::start` 全仓只有启动期 `crates/biliup-cli/src/lib.rs:201` 一处（另有测试），无运行时重启入口，故记 P2 而非 P1。
- 最小修法：`RelayService` 内加一把 `tokio::sync::Mutex<()>` 生命周期锁，`start`/`shutdown` 全程持有；或在 `start` 赋值后再校验一次 `storage::global()`，失败则回落到 stopped。

**P2-5｜注释小漂移（可选）**
- `relay_foundation.rs:94-97` 写“调用方把超限量压到比上限多 1 字节”，但同一 helper 也用于*未超限*的 3MiB restore（`:570`）。改一行注释即可。

**非阻塞备注（非本卡 diff）**：`shutdown()` 的 `set_webui_port(0)`（`lib.rs:422`）是无条件全局复位，同进程多实例场景会顺手清掉别人的登记；生产单实例，不影响本卡。

## 4. 条件模式

- **决策一致性：已触发（结论：一致）**。跨了 4 个决策点：SSE 上限开区间、密钥必须落 data 外、端口登记责任归属、单例守卫。改动没有偏离既有决策：`set_webui_port` 现在只在 `serve_on`（唯一生产入口）登记，早于 `relay.start()`；密钥走既有 `paths.rs` 的 env 优先链。
- **证据真实性：已触发（结论：一条不成立）**。`/v1/relay/stop` 离线 500 与代码一致；`manage/*` 缺 `areas.json` 500 **不成立**（实为 200 + `success:false`，见 P2-2）。另：本机快照里 `crates/biliup-relay/src/webui/api/` 的存储 API 文件名显示为 `storage.rs`（base 与 HEAD 相同，`mod.rs:15` 声明的是 `pub mod storage`），同文件里还有 `{{SECRET_…}}` 一类占位符——判断为本机快照的命名/脱敏替换，与本卡 diff 无关，但请放行者在真机确认该文件名正常。

## 5. 给放行者的复核提示

1. 归档的 verify 日志必须自证 `HEAD=eec6c71fd97639a8e9c5e31dd41300d30771a633` 且 `git diff` 指纹为 `ef500233…47ca`；不一致按 `BLOCK(sha_mismatch)` 处理（本轮我未拿到日志原文）。
2. 建议至少跑一次 `cargo test -p biliup-cli --test relay_foundation`（本卡唯一改了断言强度的集成测试）与 `-p biliup-relay --lib`，确认 P2-1/P2-3 所指断言在真机同样通过。
3. `POST /v1/relay/stop` 的 `200|500` 是诚实的宽松断言，别在后续卡里被误读成“stop 一定成功”。
4. 未核项（与建造者披露一致，且本卡未涉及）：非 Linux 编译、真实联网转播、真实 10s 停机超时分支。

**结论：`BLOCK` 条件均不成立 → `VERDICT: NO_BLOCK`**（P0=0、P1=0、P2=5，均可延后修）。
