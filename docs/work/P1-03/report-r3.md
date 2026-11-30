## 返工完成（r3）— 新增 1 个增量提交，15/15 并行加压全绿

### 1. 提交信息
| 项 | 值 |
|---|---|
| 分支 | `task/phase1/P1-03`（未 amend / 未 force / 未 push） |
| base SHA | `24e48cf5a5473955365780d16c450e13d79b980a` |
| 上一提交（r2） | `b070dd0a675d3b73cecd91c499e0ff7c068ab8db` |
| **新提交 SHA** | **`991efb133b7d3156e19910b0a1a03338bd8afeb3`** |
| merge-base | `24e48cf5a5473955365780d16c450e13d79b980a`（= base ✔） |
| `git status --porcelain` | 0 行（干净） |
| `.work/` | absent |

### 2. `git diff --stat b070dd0..HEAD`（r3 增量，仅 1 个文件）
```
 crates/biliup-relay/src/plugins/youtube_websub.rs | 79 ++++++++++++++++-------
 1 file changed, 55 insertions(+), 24 deletions(-)
```
`git diff --name-only b070dd0..HEAD` 输出仅 `crates/biliup-relay/src/plugins/youtube_websub.rs` ✔（生产代码零改动、零新依赖、测试数仍 407）

### 3. 修法（只改这一个测试函数 + 1 个极简辅助函数）
- 新增 `async fn port_taken(port: u16) -> bool`：`TcpListener::bind((Ipv4Addr::LOCALHOST, port))` 成功→`false`（并立即释放），`Err(AddrInUse)`→`true`，其它 `Err`→`assert_eq!` panic（不把异常错误当并发）。
- `listener_retries_after_bind_failure_and_finished_task` 主体包进 `for _ in 0..8` 有界重试：
  1. 保留：`occupied` 占着端口时 `!reconcile_listener(port)` + `listener.is_none()` + `!healthy()`；
  2. 保留：`drop(occupied)` 后 `reconcile_listener(port)` 必须 `true`；若返回 `false` → **先探针** `assert!(port_taken(port).await, "端口 {port} 空闲但 reconcile_listener 返回 false")`（端口真空闲就立刻 panic 暴露缺陷），确认为抢占才换新临时端口重跑；
  3. 保留：`abort()` + 等 `is_finished()` 后二次 `reconcile_listener(port)` 必须 `true` 且新任务未结束；同样按上面探针规则重试或 panic（消息区分“未能替换死任务”）；
  4. 保留：`drop(worker)` + 等任务结束后端口可重新绑定；遇 `AddrInUse` 按剩余次数重试整轮；8 轮耗尽 `panic!("8 轮重试后临时端口仍被并发测试占用，监听验证未完成")`。
- 4 项核心断言语义一条未删、一条未放宽；无 `#[ignore]`、无 `sleep` 掩盖。

**同类隐患核查**：全仓 `bind("127.0.0.1:0")` 共 5 处——`holodex.rs:386`、`http.rs:80`、`bilibili.rs:1737`、`youtube_discovery/rss.rs:698` 均**保持监听不放**（无释放-重绑窗口），`youtube_websub.rs` 是本卡唯一“释放 :0 再重绑同端口”的用例，故按“若无则只改这 1 个函数”执行，未动其它文件。

### 4. 冻结验收（原样串行，已提交干净树上，耗时 1m6.8s）
```
    Finished `test` profile [unoptimized + debuginfo] target(s) in 1.61s
running 407 tests
test result: ok. 407 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 10.42s
   Doc-tests biliup_relay
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
    Finished `test` profile [unoptimized + debuginfo] target(s) in 19.40s
running 1 test
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.36s
    Finished `test` profile [unoptimized + debuginfo] target(s) in 2.46s
running 1 test
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.17s
    Finished `test` profile [unoptimized + debuginfo] target(s) in 16.57s
running 12 tests
test result: ok. 12 passed; 0 failed; 0 ignored; 0 measured; 1240 filtered out; finished in 1.45s
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 13.63s
FROZEN_EXIT=0
```
段序：`biliup-relay`(407) → `relay_foundation`(1) → `serve_on_listener`(1) → `permissions`(12) → `cargo check --locked --workspace --all-targets`(0 error) → `libsqlite3-sys`=1 → `native-tls|openssl-sys`=0。**退出码 `0`**。

### 5. 并行加压复测：15/15 全绿
`for i in $(seq 1 15); do timeout 180 cargo test --locked -p biliup-relay --lib || exit 1; done`（总耗时 2m39s）
```
RUN 1   407 passed; 0 failed; 0 ignored   (11.10s)
RUN 2   407 passed; 0 failed; 0 ignored   (11.01s)
RUN 3   407 passed; 0 failed; 0 ignored   (10.46s)
RUN 4   407 passed; 0 failed; 0 ignored   (10.39s)
RUN 5   407 passed; 0 failed; 0 ignored   (10.45s)
RUN 6   407 passed; 0 failed; 0 ignored   (10.66s)
RUN 7   407 passed; 0 failed; 0 ignored   (10.34s)
RUN 8   407 passed; 0 failed; 0 ignored   (10.39s)
RUN 9   407 passed; 0 failed; 0 ignored   (10.36s)
RUN 10  407 passed; 0 failed; 0 ignored   (10.41s)
RUN 11  407 passed; 0 failed; 0 ignored   (10.35s)
RUN 12  407 passed; 0 failed; 0 ignored   (10.17s)
RUN 13  407 passed; 0 failed; 0 ignored   (10.33s)
RUN 14  407 passed; 0 failed; 0 ignored   (10.19s)
RUN 15  407 passed; 0 failed; 0 ignored   (10.22s)
STRESS_EXIT=0
```
另：单测精确过滤连跑 3 次均 `1 passed; 406 filtered out`（0.03–0.04s）。

### 6. 其它自检
- `cargo check --locked -p biliup-relay --all-targets`（touch lib.rs 强制重编译）：仅 `Checking biliup-relay` + `Finished`，**0 warning / 0 error**。
- 全卡汇总 `git diff --stat 24e48cf..HEAD`：**31 files changed, 14135 insertions(+), 228 deletions(-)**（文件集与前两轮完全一致，仅 websub 测试体行数变化）。
