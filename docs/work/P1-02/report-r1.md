**状态：done**（已提交 `task/phase1/P1-02`，工作树干净，冻结验收退出码 0）

## 交付元数据

| 项 | 值 |
|---|---|
| 工作分支 | `task/phase1/P1-02` |
| base SHA | `6e7276aa4e7ff955df39b862d7b456d43995a2aa` |
| commit SHA | `ab6ca43660d6f656fcfb38c983e737e1aaa2b78e` |
| merge-base | `6e7276aa4e7ff955df39b862d7b456d43995a2aa`（等于 base） |
| 工作树 | `git status --porcelain` 为空 |
| diff | 29 files changed, **8856 insertions(+)**, 67 deletions(-) |
| 测试 | `biliup-relay` **209 passed / 0 failed / 0 ignored**（P1-01 119 + B 组 86 + 新增 4） |
| 依赖红线 | `libsqlite3-sys` = 1；`native-tls` / `openssl-sys` = 0 |

### 变动文件清单（`git diff --name-status BASE..HEAD`）

```
M Cargo.lock
M crates/biliup-cli/tests/relay_foundation.rs
M crates/biliup-relay/Cargo.toml
M crates/biliup-relay/src/app_state.rs
D crates/biliup-relay/src/compat/bilibili.rs
M crates/biliup-relay/src/compat/cluster.rs
A crates/biliup-relay/src/compat/history.rs
M crates/biliup-relay/src/compat/mod.rs
A crates/biliup-relay/src/compat/notify.rs
A crates/biliup-relay/src/compat/sources.rs
M crates/biliup-relay/src/compat/webui.rs
M crates/biliup-relay/src/compat/youtube_cookies.rs
M crates/biliup-relay/src/config.rs
M crates/biliup-relay/src/credential_bridge.rs
M crates/biliup-relay/src/events/event.rs
M crates/biliup-relay/src/events/tests.rs
A crates/biliup-relay/src/history/fixtures/stoplivedata_live_session.json
A crates/biliup-relay/src/history/fixtures/stoplivedata_unknown_key.json
M crates/biliup-relay/src/lib.rs
M crates/biliup-relay/src/logging.rs
A crates/biliup-relay/src/plugins/bilibili.rs          (2012 行)
A crates/biliup-relay/src/plugins/danmaku.rs           (2135 行)
A crates/biliup-relay/src/plugins/danmaku/warning.rs   (972 行)
A crates/biliup-relay/src/plugins/danmaku_client.rs     (2936 行)
M crates/biliup-relay/src/plugins/mod.rs
M crates/biliup-relay/src/plugins/source_status.rs
M crates/biliup-relay/src/plugins/stream_item.rs
M crates/biliup-relay/src/storage/mod.rs
M crates/biliup-relay/src/storage/tests.rs
```

## 6 项 P1-01 硬门槛逐条结果

1. **同进程释放/重启**：`storage::GLOBAL`/`REGISTERED` 由 `OnceLock` 改为 `RwLock<Option<...>>`，新增 `storage::shutdown()`（take 全局句柄 → drop 关闭 worker、SQLite 连接、`instance.lock`）；`RelayService::shutdown()` 在释放 Inner 后调用它。同路径 `init` 复用句柄，不同路径先释放旧句柄再打开。新增 `store_can_be_shutdown_and_reopened_in_the_same_process`，lib 测试扩展为 `start → shutdown → shutdown → start` 并验证文档仍可读：**pass**。
2. **测试污染 `$HOME`**：`lib.rs` 测试改为显式 `key_file: Some(tempdir/keys/master.key)` 并断言密钥在 data_dir 外；`relay_foundation` 用 `BILISTREAM_KEY_FILE` 指向临时密钥，启动前后对 `$HOME/.config/bilistream/keys` 取快照并断言无新增；两个实例（含 `--auth`）顺序启动均成功，日志无单例 `WARN`：**pass**。
3. **软链绕过校验**：`Store::open` 与 `init` 共用 `validate_key_location`，先词法比较，再对已存在路径/父目录 `canonicalize` 比较；新增 `a_symlinked_key_parent_cannot_bypass_the_data_dir_check`（`outside/link -> data_dir`，`outside/link/master.key` 被拒）：**pass**。
4. **旧 `bilistream.db` 迁移测试**：新增 `a_legacy_bilistream_database_is_renamed_in_place_and_remains_readable`，构造含 documents 的旧库 + `-wal`，断言旧库/旧 wal 消失、`relay.db` 出现、文档内容可读：**pass**。
5. **`StandaloneEncrypted` 分支测试**：`credential_bridge` 新增 `standalone_encrypted_source_reads_through_the_process_store`，走 `storage::init` → 写 `cookies.json` → `load_credentials(StandaloneEncrypted)` 真路径：**pass**。
6. **墙钟抗抖动**：`events/tests.rs` 阈值 50ms → **500ms**，1µs → **20µs**，丢弃计数与非阻塞断言保留：**pass**。

## B 组与适配层

- 4 文件原样迁入，测试计数 16 + 16 + 12 + 42 = **86**，`#[ignore]` 总数 **0**。
- `plugins/mod.rs` 导出 `bilibili`、`danmaku`、`danmaku_client` 及 `pub use`，`config.rs` 调用点切到真实 `crate::plugins::bilibili`，`compat/bilibili.rs` 已删除。
- `plugins::warning::canonical_channel_id` 保留源实现（与 `channel_id::canonical_channel_id` 行为字节级一致）。
- `compat/history.rs`：事件 re-export、`STOCK_FALLBACKS`、`VIOLATION_WINDOW_SECS`、`bili`/`capture` 无副作用桩、`enrich` 与源仓库逐字节等价（含 `FETCH_TIMEOUT`、`FetchResult`、`fetch_with_retry_guarded`、`parse_live_key`、`parse_room_live_key`、`redact_room_info`）；`schema::open_rw` + `writer::Writer` 为最小真实内存 SQLite（sessions / samples_raw），保证 `decoded_counts_keep_observation_identity...` 原样通过。
- `compat/notify.rs`、`webui`（`update_status_cache_with` + `public::snapshot::invalidate_public_status_snapshot`）、`cluster`（版本 0 / 同步 no-op / 单机允许）、`sources`（C 组 4 处）均带中文阶段注释；网络函数返回明确 `Err`，不发外网请求。
- 依赖：新增 anyhow/brotli 8/byteorder/flate2/futures-util/qrcode 0.14/reqwest-middleware 0.5(form,json)/reqwest-retry 0.9/serde_urlencoded/tokio-tungstenite 0.29（`default-features=false`，rustls-webpki-roots）；`Cargo.lock` 无新包，仅依赖引用与 webpki-roots 0.26.11（已在 lock）。
- 代码洁净：移除 crate 级 `#![allow(dead_code)]`，改为各未接消费模块的局部 `#![allow(dead_code)]`；`RelayBiliCredentials` 移除 `Serialize`（无调用方，保留 `Deserialize`）；`cargo check -p biliup-relay --all-targets` **0 warning**。

## 冻结验收（在提交后的干净工作树原样执行）

命令（SHA256 与任务书一致，未改）：

```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```

原始结果（`NO_COLOR=1`，`timeout 1800`）：

```
FROZEN_EXIT=0

running 209 tests
test result: ok. 209 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 10.18s

running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

running 1 test
test relay_health_is_ready_behind_optional_auth ... ok
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.35s

running 1 test
test serves_on_prebound_listener_until_host_shutdown ... ok
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.17s

running 12 tests
test result: ok. 12 passed; 0 failed; 0 ignored; 0 measured; 1240 filtered out; finished in 1.32s

cargo check --locked --workspace --all-targets:
warning: `biliup-cli` (lib) generated 7 warnings   (既有 unreachable_code，白名单外)
warning: `biliup-cli` (lib test) generated 7 warnings (7 duplicates)
warning: unused dependency `nom` ... crates/danmaku/Cargo.toml:26
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 59.63s

libsqlite3-sys 计数 = 1
native-tls/openssl-sys 计数 = 0
```

> 说明：`cargo check` 的 300 余行依赖 `Checking/Compiling` 进度行已在上面折叠为 `Finished`，其中无 `error` 行；两次完整运行（amend 前后）退出码均为 0，测试计数一致。`git status --porcelain` 在验收后仍为空。

## 跳过项与风险

1. **白名单外的 `serve_on_listener` 仍污染 `$HOME`**：它调用 `serve_on` → `RelayInitConfig { key_file: None }`，会写一个 `~/.config/bilistream/keys/<hash>.key`（本次 08:22 产生 1 个）。修复点位于 `crates/biliup-cli/src/lib.rs`，任务禁止改动；`relay_foundation` 已按任务要求加 `BILISTREAM_KEY_FILE` 与 HOME 快照断言并通过。若要彻底清零，需另开任务改 cli 源码或该测试。
2. **历史遗留孤儿 key**：修复前的两次 `relay_foundation` 运行（00:38/00:42）已在真实 HOME 留下 2 个 key 文件，未删除（HOME 不在工作区范围）。
3. **C 组薄桩的行为边界**：`twitch::get_twitch_status`、`youtube::{get_youtube_status, get_youtube_area_topic}`、`niconico::niconico_cover_thumbnail_url` 返回 `Err`/`None`，不发网络请求；因此 B 组中“弹幕命令校验 YT/TW 是否在播”“Niconico 封面下载”要等 P1-03 才真正可用。原生测试不覆盖真实网络，均已通过。
4. **`compat/history` 的 Writer 只是测试用最小实现**（sessions / samples_raw 两表），不是完整统计 schema；Phase 2 迁入时必须替换，勿在别处复用。
5. **未验证项**：未在 Windows 上编译；未运行真实 B 站接口/扫码登录；`qrcode` 仅编译覆盖，无真实二维码渲染测试。
6. **临时目录**：`.work/`（含参考克隆与备份）已在提交前删除，`git status` 干净。
